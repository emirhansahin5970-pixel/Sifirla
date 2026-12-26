# Sıfırla

Borç kapatma planlayıcısı. **Çevrimdışı, sunucusuz, tüm veri cihazda kalır.**
Gizlilik ana ilkedir — pazarlama cümlesi değil, mimari kısıt. Hedef kitle:
Türkiye öncelikli, global ikincil (arayüz TR + EN).

Canlı: **https://sifirla.app** (GitHub Pages, `main` dalı, kökten yayın)

---

## Yapı

```
/                      → tanıtım sitesi (sifirla.app)
├─ index.html            tanıtım sayfası (TR + EN, açık/koyu tema)
├─ gizlilik · privacy · veri-silme · data-deletion · 404
├─ CNAME · .nojekyll · robots.txt · sitemap.xml
├─ assets/               og.png (1200×630) + ekran görüntüsü yer tutucuları
├─ uygulama/           → PWA, sifirla.app/uygulama/
│  ├─ index.html         UYGULAMANIN TAMAMI — tek dosya, ~9000 satır
│  ├─ manifest.webmanifest   start_url "." , scope "./"
│  ├─ sw.js              service worker, scope /uygulama/ (siteyi kapsamaz)
│  └─ icons/             192 · 512 · maskable · apple-touch · favicon · splash
├─ ios/                → Capacitor iOS projesi (Xcode, SPM)
├─ android/            → Capacitor Android projesi (Gradle)
├─ capacitor.config.json   appId app.sifirla · webDir "uygulama"
└─ YAYIN.md            yayın ve DNS rehberi
```

**Uygulama tek dosyadır.** Paketleyici (bundler), derleme adımı, framework yok.
`uygulama/index.html` doğrudan tarayıcıda açılır ve aynı dosya Capacitor ile
native pakete girer. Bu kasıtlıdır; bozmayın.

---

## Mimari — üç katman

`uygulama/index.html` içinde sırayla:

**1. MOTOR (`ENGINE`)** — saf hesaplama. Kartopu/çığ simülasyonu, aylık bileşik
faiz (revolving), taksitli sabit ödeme, KKDF/BSMV, `MAX_AY = 600`. İç faiz
birimi **yıllık nominal %**. DOM'a dokunmaz, depoya dokunmaz.
27 öz-test (25–27: kendi planı `planOdeme`) + `?dev=1` altında 6 senaryoluk elle hesaplanmış bilinen-cevap tablosu.
Hemen ardından `IKIYOL`: motor çıktılarını "sadece asgari / planla" diye
karşılaştıran saf katman (DOM yok, kendi 15 testi). Ardından `HEDEF`:
"şu ayda borçsuz olmak istiyorum" için ters çözüm — `simulatePlan` ile
ikili arama + yukarı yuvarlama + doğrulama (DOM yok, kendi 11 testi).
Sonra üç saf katman daha: `FAIZ` (TCMB tavan tablosu `FAIZ_TABLOSU_VARSAYILAN`,
dilim seçimi, ekstreden oran, `aylikIsle` aylık faiz işleme; 15 test), `HATIRLATMA` (vade, "o dönem
ödendi mi", zil + yerel bildirim planı, `donemDurumu`: gecikti/eksik/bugün/
ödendi, isteğe bağlı vade+1 gecikme hatırlatması, asgari değişince geçmiş dönem eski asgariyle; 19 test), `BUTCE` (Tasarruf Modu:
serbest para, önerilen ekstra, gider senaryoları; 8 test), `SIKISIK` ("bu ay
asgarileri ödeyemiyorum": en az borcu gecikmeye düşüren dağıtım, gecikme faizi
= akdi + 0,30 puan [TCMB], günlük faiz yardımcısı, `gecikmeIslet` günlük gecikme faizi işletme; 12 test), `YAPILANDIRMA`
(seçili borçları tek krediyle kapatma: annüite vs yalnız asgari; 5 test), `SAGLIK`
(borç sağlık puanı 0–100 + kart asgari kuralı: BDDK 1 Ekim 2026, limit ≤ 100.000 TL
→ %20, üstü %40; 6 test).

**2. DEPOLAMA (`DEPO` → `STORAGE`)** — iki katman:
- `DEPO`: senkron yüzlü soyutlama. **Native'de** `@capacitor/preferences`
  (iOS UserDefaults / Android SharedPreferences), **web'de** `localStorage`.
  Preferences asenkron olduğu için açılışta tüm anahtarlar belleğe okunur;
  okumalar senkron döner, yazmalar hem belleğe hem Preferences'a gider.
  Böylece 34 çağrı yerinin hiçbiri değişmedi.
- `STORAGE`: `borcPlanlayici.v1` anahtarı, **`schemaVersion` + `migrate()`**.
  Güncel şema **v6** (palet kalktı, `paraBirimi` eklendi; Orman/Bakır
  seçmiş eski kullanıcı sessizce Gece Mavisi'ne düşer). Eski sürüm yeni şemaya taşınır; bilinmeyen/gelecek
  sürümde veri **SİLİNMEZ** (`.gelecek` / `.bozuk` kopyaları alınır).

**3. ARAYÜZ (`ARAYUZ`)** — DOM, biçimlendirme, olaylar. IIFE değil: native'de
depo hazır olmadan başlamaz (dosya sonundaki açılış sırası).

Yardımcı modüller: `NATIF` (Capacitor köprüsü), `ZEKA` (yapay zeka, 1.0'da kapalı).

---

## Değişmez kurallar

Bunlar tercih değil, kısıt. Değiştirmeden önce sor.

- **Motor mantığı bozulmaz.** Hesaplama değişikliği öz-testlerle birlikte gelir.
  `selfTest()` 27/27 geçmeden hiçbir değişiklik kabul edilmez.
- **Hesap asla yapay zekada yapılmaz.** Model yalnızca (a) kullanıcının yazdığı
  cümleden alan çıkarır, (b) motorun hesapladığı sayıları cümleye döker.
- **Uydurma rakam yok.** Modelin döndürdüğü her sayı girdide geçiyor mu diye
  sınanır; geçmiyorsa alan boş bırakılır. Rapor anlatımında uydurma rakam
  varsa özet atılır, kural tabanlı şablona düşülür.
- **Dış çağrı yok.** Analitik, çerez, izleyici, CDN, dış font — hiçbiri.
  Gizlilik etiketi "Veri Toplanmıyor" olarak kalabilmeli.
- **`?pro=1` ve dev kısayolları canlıda ve native'de çalışmaz.**
  `yerelOrtamMi()` önce `DEPO.NATIVE`'i eler (Capacitor "localhost" hostname'i
  kullandığı için bu şart), sonra tam eşleşen yerel adlara bakar.
- **`prefers-reduced-motion`** her animasyonda gözetilir.
- **Sayı okuma dile göre:** `sayiOku` EN'de "20,000"ü 20000 okur (virgül
  binlik); TR'de "20.000" ve "3,75". Biçimlendirme ile okuma aynı dili izler.
- **`Intl` ile `tr-TR`** (EN'de `en-US`) biçimlendirme; para/tarih elle
  formatlanmaz. Para birimi sabit "TRY" yazılmaz: `PARA.kod` kullanılır.
- **Erişilebilir etiketler** de çevrilir: `data-i18n-title`, `data-i18n-aria`.
- **360px** dar ekranda test edilmeden değişiklik bitmez.
- **Feragatname** her hesaplama yüzeyinde görünür kalır (finansal tavsiye değil).
- **Metin değişikliği TR + EN birlikte** yapılır (`SOZLUK`).
- **Her yayın öncesi** `uygulama/sw.js` içindeki `ONBELLEK` sürümü artırılır
  (şu an `sifirla-v22`), yoksa mevcut kullanıcılar eski dosyada kalır.

---

## Tamamlananlar

- **Motor:** 24 öz-test + 6 bilinen-cevap senaryosu; kartopu/çığ, bileşik faiz,
  taksit, KKDF/BSMV.
- **Sağlamlık:** girdi doğrulama (yumuşak onaylar, ilk hatalı alana odak),
  bozuk/gelecek-sürüm veri yedeklemesi, içe aktarma doğrulaması + geri alma,
  iki adımlı kalıcı sıfırlama, `tutarlilikKontrol()` bekçisi.
- **İki Yol** (`ozellik/iki-yol`): "sadece asgari" vs "planla" tek deneyimde —
  Plan'da kahraman kart (dev tasarruf rakamı, hizalı iki sütun, canlı kaydırıcı,
  iki bakiye eğrisi, hayat karşılığı), ilk plan hesabında bir kez tam ekran
  "gerçek an" (`borcPlanlayici.ikiYolAn`), Genel'de halkanın altında kalıcı satır.
  Hesap `IKIYOL` katmanında (motorun üstünde, saf): A = borç başına
  `minimumOnlyProjection`, B = `simulatePlan`. Kapanmayan borçta tarih/faiz
  uydurulmaz. 15 birim testi (`IKIYOL.selfTest`, konsolda `İki Yol testleri`).
- **Tema + dil + para birimi** (`ozellik/tema-dil`): iki ücretsiz tema —
  **Gece Mavisi** (koyu, varsayılan) ve **Gümüş** (açık, inci/gümüş kartlar) +
  Otomatik; Orman/Bakır kaldırıldı. Onboarding'in başında dil (cihaz diline
  göre önseçili) ve para birimi (TRY/USD/EUR/GBP; EN'de cihaz bölgesine göre)
  ekranı. Para birimi değişince rakam DÖNÜŞTÜRÜLMEZ, yalnızca sembol değişir;
  TL dışında KKDF/BSMV varsayılan kapalı ve "Türkiye'ye özel" etiketli.
  Sözlükteki sabit "₺" etkin sembole çevrilir (`sozlukParaUygula`).
- **Hedef** (`ozellik/hedef`): Plan'da İki Yol'un altında "Hedef koy" kartı
  (ay/yıl seçici; gereken aylık ekstra, toplam aylık ödeme, kurtarılan faiz,
  "şu anki plan → hedef" karşılaştırması, "Bu planı uygula" → `#ekstra`).
  Hedef cihazda (`durum.hedef = {yil, ay}`). Genel'de takip satırı,
  zilde ayda bir durum, ulaşınca kutlama anı. Gerçekçi olmayan hedefte tutar
  yine gösterilir + "asgariler kadar ekstra" ile en erken tarih önerilir.
- **Faiz + bildirim + Tasarruf** (`ozellik/faiz-bildirim-tasarruf`):
  çok adımlı akışlarda (borç ekle, Tasarruf Modu, onboarding) geri tuşu altta
  `.akis-alt` çubuğunda, üstte yalnızca ✕; sol kenardan kaydırma ve Android
  geri tuşu adım geri götürür. Sihirbaza ödeme günü adımı (1–31 / bilmiyorum)
  ve gerekçeli hatırlatma teklifi. Hatırlatmalar 3/1/0 gün + saat ayarlı,
  ödenen dönem iptal; kilit ekranı varsayılan NÖTR (`bildirimAyrinti`).
  Faiz bilinmiyorsa TL'de TCMB dilim tahmini (`faizKaynak: "tcmb"`, tutar
  dilim değiştirince oran güncellenir), ekstreden oran (`"ekstre"`), elle
  (`"elle"`). Alt tür: `altTur: "kart" | "kmh"`. Tasarruf Modu: `durum.butce`,
  `TASARRUF_PRO_GEREKLI = false`.
- **Vade durumu + zor ay + yapılandırma** (31 Ekim 2026): her borçta son ödeme
  durumu (gecikti N gün / ₺X eksik / bugün / ödendi) Genel'in üstünde uyarı
  kartı, Bu Ay listesi, Borçlar rozeti ve zilde; vadeden sonraki ödeme önce
  geçen dönemin eksiğini kapatır. Borçlara `eklenmeMs` eklendi (bilinmiyorsa
  ilk açılış anı) — eklenmeden önceki vadeler "gecikti" sayılmaz. Günü
  girilmemiş borçlar için "Ödeme günlerini ekle" penceresi. Gecikmede günlük
  gecikme faizi tahmini (yalnız TRY'de, revolving), KMH'de "10 gün erken
  yatırırsan" ipucu. Bu Ay'da "asgarilerin hepsini ödeyemiyor musun?" (ücretsiz),
  Plan'da yapılandırma karşılaştırması + taktikler (Pro).
- **Kendi planım + aylık faiz + alt Geri düğmesi** (4 Kasım 2026): Plan'da
  "Kendi planını kur" — her borca kullanıcı tutarı (`b.planTutar` kalıcı,
  `durum.kendiPlan` açıkken `b.planOdeme`; motor `planOdeme`yi aylık ödeme
  sayar, asgari üstü "ekstra" sütununa yazılır). Asgarinin altı uyarılı ve Bu
  Ay'da rozetli. Faizli borçlara her ayın başında tahmini faiz eklenir
  (`b.faizAyi`, `FAIZ.aylikIsle`, en çok 12 ay; bakiye elle değişince sayaç
  sıfırlanır; Ayarlar'da `faizOtomatik` ile kapatılır; Genel'de bilgi satırı).
  Tam ekran pencerelerde (detay, rapor, abone, gün ekle, zil) altta sabit
  "← Geri" düğmesi (`#geriFab`, MutationObserver).
- **Kendi ödemen + faiz görünür + hamleler** (19 Kasım 2026): Plan'da üstte
  "Sıfırla önersin / Kendi tutarlarım" seçimi (`kpKart`, `data-kp-mod`);
  sihirbaza kart/KMH için "ayda ne kadar ödeyeceksin?" adımı (`sbPlan`, girilirse
  kendi planı açılır); borç detayında "Aylık ödemen" düzenleme + "bu ay bu borçta"
  dökümü; Bu Ay'da "Fazlası" sütunu, kısmi ödeme satırı. Faiz ve **gecikme faizi**
  borcun kendi geçmişine yazılır (`b.faizKayit` [{ay, tur: faiz|gecikme, tutar}]);
  gecikme faizi geciken tutara günlük işler (`gecikmeIsle`, `b.gecikmeKayit`; kart/KMH
  akdi+0,30 puan, kredide oran girildiyse akdi×1,30, yoksa tutar uydurulmaz; akdi
  pay `b.gecikmeAkdi` ay sonu faizinden düşülür). Genel'de **"Borcun nasıl
  değişiyor?"** (`degisimCiz`: ay başı → ödeme/faiz/gecikme → şimdi, geçmiş aylar
  `rozetDurum.aylik` + motor tahmini çubuk grafik, büyüme/gecikme/asgari tuzağı
  uyarısı), **"Küçük Değişiklik, Büyük Etki"** (`KD_KALEMLER`: kahve, döner,
  sipariş, sigara, taksi, abonelik; örnek fiyat para birimine göre, kullanıcı
  değiştirir; `durum.kucukDegisim`; "planıma ekle" ekstraya yazar) ve
  "Sana Özel Öneriler" yerine rakamlı **hamle kartları** (`hamleler()`).
- **Harcama + eşitleme + asgari + kumbara + karne + maaş + Ödedim** (19 Kasım 2026):
  kart/KMH'ye "+ Harcama" (`b.harcamalar`), "Ekstreyle eşitle" (`islemOverlay`,
  `b.duzeltmeler`, son ödeme gününe ≤12 gün kala Genel'de soru; asgari/limit girilirse
  `b.payment`, `b.asgariOran`, `b.limit`); kart asgarisi her ay bakiyeye göre
  (`asgariGuncelle`, `ayarlar.asgariOtomatik`, oran faizden ÖNCEKİ bakiyeden türetilir);
  Küçük Değişiklik kartında **kumbara** (`durum.kumbara`, "bugün neyi atladın?",
  `odemeEkleDogrudan` ile borca yatır, geri al); Genel'de **sağlık puanı** halkası
  (`durum.saglikGecmis`), **ay sonu karnesi** (ayın son 2 günü / ilk 7 günü,
  `durum.karneKapali`, son gün 20:00 bildirimi); Bu Ay'da **maaş günü planı**
  (`durum.maasGunu`, maaştan önce gelen vadeler uyarılır, maaş günü bildirimi);
  bildirimde **"Ödedim"** (`NATIF.aksiyonlariKur/aksiyonDinle`, tek borçluk
  bildirimlerde `actionTypeId: SIFIRLA_ODEME`; gerçek iPhone'da denenmedi).
  Genel kısa bildirim: `bilgiToast(metin, geriAl)`.
  Kendi planına giriş her yerde: Genel'de "Ödeme planın" kartı (`opKart`, "Kendi planını
  oluştur" → `kendiPlanaGit`), Bu Ay tablosunun altında aynı düğme (`data-kp-git`).
- **Sadeleştirme** (19 Kasım 2026, `tasarim/SADELESTIRME.md`): her sekme tek soru.
  Genel = tek panel: uyarı şeridi (en önemli 1 + "+N uyarı daha"), halka, "Sıradaki
  adımın" (`tekAdimKart` + içinde ödeme planı satırı `opKart`), "Borcun nasıl
  değişiyor" (döküm kapalı `<details>`, tek uyarı), ay sonu karnesi. Plan: ödeme
  yöntemi, ödeme planı, plan özeti, takvim + **Araçlar** döşeme ızgarası
  (`#aracIzgara`, `#aracAlan > .arac[data-arac]`, `.arac-acik`, `aracAc(id)`,
  `aracIzgaraCiz()`; hidden araç döşemede görünmez). Bu Ay: özet, ödeme listesi,
  kumbara (`#kumbaraKart`), maaş günü, zor ay, check-in. Hatırlatma ayarları Daha'da.
  Geri sayım yalnız widget modunda. Asgari güncellenince geçmiş dönem eski asgariyle
  ölçülür (`b.asgariOnceki {tutar, sonVade}`, `donemDurumu`; HATIRLATMA 19 test).
- **Özellikler:** ödeme kaydı + geçmiş, rehber Plan sekmesi (yöntem seçimi,
  senaryolar, ödeme takvimi), aylık rapor + paylaşılabilir PNG kart, ödeme
  serisi ısı haritası, rozetler, check-in, yedekleme (isteğe bağlı şifreli).
- **PWA:** manifest, service worker (stale-while-revalidate, sürümlü önbellek),
  10 ikon varlığı, safe-area, splash, "ana ekrana ekle" ipucu, çevrimdışı
  tam açılış (gerçek testle doğrulandı).
- **P0 güvenlik:** `?pro=1` açığı kapatıldı, `setPro()` tek yazma kapısı,
  yedek hatırlatma sistemi, "yakında" dili tutarlandı.
- **Yayın:** `sifirla.app` canlı, HTTPS zorunlu, `www` yönlendirmesi,
  `destek@` e-posta yönlendirmesi.
- **Capacitor:** iOS (simülatörde çalıştı, veri UserDefaults'ta doğrulandı) +
  Android (APK derlendi). Yerel bildirimler, haptics, durum çubuğu, Android
  geri tuşu, klavye.
- **Yeni logo** (`ozellik/logo-uygula`): şampanya "0" + ← tuşlu gümüş hap.
  Tek kaynak `tasarim/logo-ciz.js` (uygulamada satır içi kopyası var);
  tüm ikon/splash PNG'leri `node tasarim/ikon-uret.js` ile üretilir (iOS açık/
  koyu/renkli ikon, iOS+Android splash, PWA, favicon, Android uyarlanır ikon).
  Native ve ana ekran PWA'sında soğuk açılışta giriş animasyonu (`GIRIS`):
  splash (`launchAutoHide: false`, zemin `#0C1F3D`, logo = 0.26 × uzun kenar)
  ile piksel aynı ilk kareden başlar; splash ilk kare çizilince kaldırılır.
  Dokunmak atlatır, Hareketi Azalt'ta yalnızca kısa geçiş. Tanıtım sitesi de
  yeni logoya geçti.
- **Yeni site** (26 Kasım 2026, `site-yeni`): video tarzı, açık tema, kaydırmaya bağlı sahneler —
  açılış (kelime kelime netleşen başlık + doğrulan telefon), 3D telefon tüneli, "aynı borç iki yol"
  eriyen çubuklar (Maya örneği, motor rakamları), köşelerden gelen kalemler, gizlilik, ekran şeridi, SSS.
  Ekranlar `node tasarim/site-ekran-uret.js [en]` → `assets/site/{tr,en}/1..6.jpg` (açık tema).
  Akıcılık: ilerleme yumuşatılır, doğrudan transform/opacity yazılır; 3D gövdeye `will-change:opacity`
  KONMAZ (perspektifi düzleştirir). Hareketi Azalt'ta sahneler düz.
- **Site:** gerçek uygulama ekranları (`node tasarim/ekran-uret.js` [en] →
  `assets/ekran-1..4[-en].jpg`, örnek veri uydurma, banka adı yok), "Telefonuna
  ekle" bölümü (Android/iPhone ana ekrana ekleme), og.png yeni logoyla
  (`ikon-uret.js` üretir), Android SSS'si, yatay taşma kapalı.

---

## Kararlar

- **1.0 TAMAMEN ÜCRETSİZ** (karar 19 Kasım 2026 — aşağıdaki 20 Ekim abonelik kararının
  yerini alır): deneme yok, kilit yok, abone ekranı/şeridi yok, uygulama içi satın alma
  yok. `ABONELIK_ACIK = false` → `ABONELIK_ZORUNLU` native'de de false, `tamErisim()`
  hep true; Daha'daki abonelik kartı gizli. Altyapı (ABONELIK, StoreKit köprüsü,
  `Sifirla.storekit`) silinmedi; Pro ileride açılacaksa bayrak true yapılır ve
  gizlilik sayfaları + mağaza bilgileri yeniden güncellenir. Site SSS ve gizlilik
  sayfaları "tamamen ücretsiz" diyor. App Store Connect'te abonelik ürünü AÇILMAZ.
- **1.0 App Store'a yapay zekasız, 30 gün ücretsiz deneme + Sıfırla Pro aylık
  aboneliğiyle çıkacak** (karar 20 Ekim 2026). Deneme kart/onay istemez
  (uygulama içi, `durum.denemeBasMs` + Keychain); sonra Apple aboneliği
  `app.sifirla.pro.aylik` (49,99 TL kademesi, yıllık yok). Abone olmayan
  **yumuşak kilit**: borçlar, temel plan, Bu Ay, ödeme kaydı, yedekleme
  ücretsiz; **ödeme hatırlatmaları da ücretsiz** (karar 19 Kasım 2026, yalnız
  aylık rapor bildirimi Pro); Pro: aylık rapor, İki Yol ayrıntısı,
  Hedef, Tasarruf, senaryolar, dışa aktarma Pro. Tek kapı `tamErisim()`.
  StoreKit 2 köprüsü `ios/App/App/SifirlaAbonelik.swift` (nativePromise),
  JS `ABONELIK` modülü (8 test). Xcode'da `Sifirla.storekit` paylaşılan şemaya
  bağlı (yerel satın alma testi). **Web sürümü şimdilik tamamen açık**
  (`ABONELIK_ZORUNLU = NATIF.VAR`); yerelde `?abone=1` / `?abone=bitti` ile
  kilit denenir. Borç sınırı yok (`PRO_SATIN_ALINABILIR = false` kalır).
  İlk açılışta bir kez "30 gün ücretsiz dene" karşılaması (`#denemeOverlay`,
  `durum.denemeKarsilamaGoruldu`); deneme bitişine 3/1/0 gün kala nötr bildirim
  ("otomatik ücret alınmaz"). Otomatik açılan pencereler `modalAcik()` ile
  yalnız aria-modal pencerelere bakar (zil paneli sayılmaz).
- **Yapay zeka 1.1'de gelecek, hibrit olarak:** cihazda Apple'ın modeli varsa
  (iOS 26+, Apple Intelligence açık, dil destekli) o kullanılır; yoksa güvenli
  bir bulut proxy'sine düşülür. Hibrit tasarımın gizlilik sonuçları 1.1'de
  ayrıca ele alınacak — bulut yolu açılırsa gizlilik politikası ve mağaza
  gizlilik etiketi güncellenmek zorunda.
- **REKLAM YOK, gelir yalnız bağış** (karar 25 Aralık 2026): uygulamaya ve siteye hiçbir zaman reklam
  (AdMob vb.) konmaz — reklam SDK'sı veri toplar, "Veri Toplanmıyor" etiketi ve çevrimdışı mimari biter,
  borç uygulamasında kredi reklamı çıkar. "Reklamsız yap" ücreti de yok. Gelir modeli: yalnız isteğe bağlı
  **bağış** (1.1, "Destek ol"). Abonelik/Plus şimdilik YOK; ileride bulut yapay zeka gibi maliyetli bir
  özellik gelirse ayrıca konuşulur.
- **Jev kullanılmayacak.**

---

## Yarım kalanlar

- **Apple yapay zeka köprüsü** (`aba2ba3`). Swift eklentisi, guided generation
  şeması ve uydurma-rakam doğrulama katmanı yazıldı ve ölçüldü (5 Türkçe
  cümlede uydurma rakam 0). **JS ↔ native köprüsü bağlanmadı:** eklenti
  `Capacitor.Plugins`'te görünmüyor, `registerPlugin` paketleyicisiz uygulamada
  tanımsız. Muhtemel çözüm: eklentiyi yerel npm Capacitor paketine çevirmek.
  **1.1'e kadar gizli kalmalı** — `ZEKA` modülündeki `SURUM_1_0_KAPALI = true`
  bayrağı bunu kasıtlı olarak garanti eder.
- **Gerçek iPhone testi yapılmadı.** Titreşim ve planlı bildirimin gerçekten
  gelmesi hiç doğrulanmadı (simülatörde mümkün değil). Uygulamada bunun için
  "Test bildirimi gönder" düğmesi var (2 dakika sonrasına kurar).
- **Android gerçek cihazda/emulatörde çalıştırılmadı** — yalnızca APK derlendi.
- **Play Store yok:** Android uygulaması mağazada değil. App Store: https://apps.apple.com/app/id6839690795 (sitede bağlı).

---

## Sıradaki işler

1. **Gerçek iPhone testi** — titreşim, bildirim izni, planlı bildirimin
   gelişi, çevrimdışı açılış, veri kalıcılığı, klavye, Dynamic Island.
2. **App Store ekran görüntüleri** (6.9" ve 6.5") + bunlardan 4 tanesi siteye.
   Örnek veri gerçekçi ama uydurma olduğu belli olmalı; gerçek banka adı
   kullanılmaz.
3. ~~App Store 1.0 gönderimi~~ — **ONAYLANDI 2 Aralık 2026** (Apple ID 6839690795). İlk gönderim
   2.1 "bilgi gerekli" aldı: inceleme notlarına amaç/kullanım/dış servis yok/bölge/lisans yazıldı +
   gerçek iPhone ekran kaydı (.mp4) eklendi. Yaş 13+ (Küçük Değişiklik'te "sigara" kalemi yüzünden).
   AB (DSA tacir doğrulaması) incelemede; Çin listeden çıkarıldı.
4. **1.1 — Taksit takibi + destek (bağış)** (plan, 13 Aralık 2026):
   - **Taksitli alışveriş takibi:** kart harcamasına "taksitli" seçeneği (ne aldın, tutar, taksit
     sayısı, hangi kart). Her ay kartın borcunda hangi taksitlerin olduğu ("Kıyafet 3/6, ₺500"),
     biten taksit kendiliğinden düşer; taksit yükü grafiği, "bu ay biten taksitler" bildirimi.
     Mevcut `b.harcamalar` üzerine kurulur.
   - **Destek ol (bağış):** uygulama TAMAMEN ÜCRETSİZ kalır. iPhone'da Apple uygulama içi satın alma
     (tüketilebilir), 3 seçenek: 29 / 79 / 199 TL; teşekkür hediyesi = mevcut temadan türetilmiş özel tema.
     Yerler: Daha sekmesinde sade bölüm + borç bitince kutlama ekranında tek satır. ISRAR YOK (açılışta,
     borç eklerken, gecikme uyarısında gösterilmez). Mevcut StoreKit köprüsü (`SifirlaAbonelik.swift`)
     tüketilebilir ürüne uyarlanır. Apple Small Business Program'a başvurulmalı (%15).
     **YASAK:** uygulama içinden siteye/dış ödemeye yönlendiren buton (Apple 3.1.1 "steering"; Google Play de aynı).
     Site ve web sürümü (`/uygulama/`) Apple kapsamı dışında: orada Buy Me a Coffee/Ko-fi gibi düz bağlantı olabilir
     (kod/izleyici yok, yalnız link; hesabı kullanıcı açar). Site/gizlilik metni "ücretsiz, isteğe bağlı destek" olur.
     Play Store'a geçince Android'de Google Play Billing (aynı ekran, ödeme platforma göre).
   - **"Bu dönemi zaten ödedim"** (25 Aralık 2026 kullanıcı geri bildirimi): kullanıcı uygulamayı ay
     ortasında kurup bu dönemin ödemesini ÖNCEDEN yapmışsa uygulama yine bu dönemi bekliyor (hatırlatma,
     Bu Ay, plan bu aydan). Sebep: `donemDurumu` yalnız `payments` içindeki kayıtlara bakar; "Ödedim"
     ise bakiyeden de düşer (girilen bakiye zaten ödeme sonrası → çift düşüş). Çözüm: sihirbazda, son
     ödeme günü bu dönem içinde yaklaşan borçlarda tek soru — "15 Aralık ödemesini (₺X) zaten yaptın mı?"
     Evet → `payments`'a bakiyeyi DÜŞÜRMEYEN işaretli kayıt (ör. `{tarih, tutar, onceden: true}`); dönem
     "ödendi", hatırlatma iptal, plan sonraki dönemden. Aynı seçenek borç detayında "Bu dönemi zaten
     ödedim" düğmesi (önceden eklenmiş borçlar için). HATIRLATMA testlerine eklenir.
   - **"Kapattığım borçlar":** kurulumdan önce bitirilmiş borç isteğe bağlı eklenir; plana girmez,
     ilerlemeye ("şimdiye kadar ₺X kapattın") sayılır.
   - **Faiz oranı doğruluğu** (25 Aralık 2026): `FAIZ_TABLOSU_VARSAYILAN` ESKİ (Ekim 2026: 3,25/3,75/4,25,
     KMH 4,25). TCMB 1 Aralık 2026'dan itibaren referans oranı 3,11 → 2,94 indirdi: kart 3,08 / 3,58 / 4,08,
     KMH-nakit 4,08 (gecikme 3,38 / 3,88 / 4,38). Dilim sınırları değişmiş olabilir (haberlerde hem 30k/180k
     hem 40k/200k; 18 Aralık 2026 tebliği 2026/14) → güncellemeden önce TCMB sayfasından doğrula.
     Asgari tutardan faiz BULUNAMAZ (asgari = dönem borcunun %20/%40'ı, faizden bağımsız). Yapılacak:
     (1) tabloyu güncelle + uygulamada "TCMB oranı, <ay yıl>" kaynağı göster; (2) "Ekstreyle eşitle"de
     beklenen ile gerçek bakiye farkından örtük oranı hesapla, "bankan %X uyguluyor gibi, güncelleyelim mi?"
     (FAIZ'e saf fonksiyon + test); (3) 1.2'de ekstre SS'inden oranı oku; (4) HEDEF'te gereken aylık tutarı
     yukarı yuvarla (ör. 50 TL) ki küçük oran farkı hedefi kaçırtmasın (HEDEF testleri güncellenir).
   - **"Hızlı kapat" tasarruf hamlesi** (25 Aralık 2026): diğerlerine göre küçük kalan borçları (ör. ₺4.000 +
     ₺3.000) toplayıp hedef ver: "Toplam ₺7.000. Günde ₺234 kenara ayırırsan 30 günde ikisini de kapatırsın;
     sonra bu borçların asgarisi (₺X) büyük borçlarına gider ve ₺Y faizden kurtulursun." `hamleler()`'e yeni kart;
     tutar/gün/faiz MOTORDAN hesaplanır (uydurma rakam yok). Kumbara hedefine bağlanabilir ("bu hedef için
     biriktir" → biriken tutar o borçlara yatırılır). Küçük borç seçimi: bakiyesi en düşük 1–3 borç, toplamı
     diğerlerinin belirgin altında; Tasarruf Modu'nda serbest para biliniyorsa gerçekçi değilse süre uzatılır
     (30/60/90 gün). TR + EN metin.
   - **Günlük / haftalık kenara ayır** (25 Aralık 2026): bu ay ödenmesi gereken TOPLAMI (tüm borçların bu
     dönemki asgari ya da plan tutarı, kendi planı açıksa `planOdeme`) son ödeme günlerine kalan güne böl:
     "Bu ay ödemen gereken ₺12.400. İlk son ödeme gününe 18 gün var → günde ₺689 ya da haftada ₺4.822
     kenara ayırırsan bu ayın bütün ödemelerini rahat yaparsın." Vadeler farklı günlerdeyse her vadeye kadar
     birikmesi gereken tutar sırayla hesaplanır (en yakın vade önce); maaş günü biliniyorsa maaştan önceki
     vadeler ayrıca uyarılır. Günlük/haftalık seçimi kullanıcıda. İki kullanım: (1) TÜM borçlar için bu ayın
     toplamı (Bu Ay sekmesi), (2) "Hızlı kapat" için küçük borçların tamamı (yukarıdaki hamle). Kumbara
     hedefi olarak bağlanır ("bugün ₺689 kenara koydum" → kumbaraya). Rakamlar motordan/`donemDurumu`'ndan,
     ödenmiş dönemler (ve "zaten ödedim") düşülür; uydurma yok. TR + EN.
   - **Kişiselleştirilebilir panel / panel modları** (26 Aralık 2026, kullanıcı fikri): kullanıcı Genel
     panelinin görünümünü kendisi seçsin; 3–4 seçenek (ör. yuvarlak yüzde halkası, ilerleme çubuğu, büyük
     kalan borç rakamı, borçsuzluk gününe geri sayım). Fikir: bu, destek olanlara küçük bir hediye olsun
     (yaklaşık 100 TL: hem destek hem kişiselleştirme). Temel görünüm ve tüm özellikler ücretsiz kalır.
     Apple notu: ödemeyle kalıcı açılan şey **tüketilebilir olamaz** → tek seferlik (non-consumable) uygulama
     içi satın alma + "Satın alımı geri yükle" gerekir (yukarıdaki "teşekkür teması" için de geçerli).
     **Karar (26 Aralık 2026): tek paket, 99,99 TL** ("Destek ol, panelini kişiselleştir"); 29/79/199
     seçenekleri ve tüketilebilir ürün planı bunun yerine kalktı. Site ve gizlilik
     metnindeki "tamamen ücretsiz" ifadesi "ücretsiz, isteğe bağlı destek" olarak güncellenir.
5. **1.2 — Ekran görüntüsünden borç ekleme:** ekstre SS'i → cihaz içi metin tanıma (iOS Vision; fotoğraf
   cihazdan çıkmaz, kaydedilmez) → bankaya göre kural tabanlı ayrıştırma (bakiye, asgari, son ödeme, faiz) →
   kullanıcıya "doğru mu?" onayı; ekranda geçmeyen rakam uydurulmaz. Önce büyük bankalar (Akbank, Garanti,
   Yapı Kredi, İş, Ziraat, QNB); karartılmış örnek SS'ler gerekli. Risk: native köprü (ZEKA köprüsündeki
   `registerPlugin` sorunu) çözülmeli.
6. **Sonra** — yapay zeka (hibrit): cihaz içi Apple modeli ücretsiz; bulut yolu açılırsa ücretli (Premium) ve
   gizlilik politikası + mağaza etiketi güncellenir. Satış düşünülürse: önce 6–12 ay büyüt/gelir; depo private yapılır.

---

## Çalışma alışkanlıkları

```bash
# Yerel sunucu
python3 -m http.server 8642
#   site      → http://localhost:8642/
#   uygulama  → http://localhost:8642/uygulama/
#   dev modu  → http://localhost:8642/uygulama/?dev=1   (bilinen-cevap tablosu)

# Native'e aktar (uygulama/index.html her değişikliğinden sonra)
npx cap sync

# iOS / Android aç
npx cap open ios
npx cap open android
```

- Her değişiklik tarayıcıda **360px dahil** canlı test edilir.
- Motor öz-testleri konsolda: `Sıfırla motor öz-testleri: 24/24 geçti`.
- Service worker `ignoreSearch` kullandığı için yerel testte eski dosya
  servis edilebilir; şüphelenince service worker'ı kaldırıp önbelleği temizle.
- Native tarafta JS konsolu os_log'a köprülenmez; teşhis için Safari Web
  Inspector gerekir.

---

## Test telefonu: Pro anahtarı

Gerçek iPhone'da Pro'yu denemek için `uygulama/test-ayar.js` dosyası
oluşturulur (`.gitignore`'da, depoya ASLA girmez):

```js
window.SIFIRLA_TEST = { pro: true };
```

Deneme bitmiş hâli denemek için `{ denemeBitti: true }` (Pro kapalıyken
kilit + abone ekranı görünür; satın alma Xcode'da `Sifirla.storekit` ile
sahte ödemeyle denenir).

Yalnızca native pakette okunur; açıkken ekranın üstünde kırmızı
**TEST · Pro** etiketi durur. **App Store'a göndermeden önce bu dosya
silinir** ve `npx cap sync ios` çalıştırılır — silinince Pro bir sonraki
açılışta kendiliğinden kapanır.

## Depo kuralları

Bu depo **herkese açık**. Hiçbir dosyaya kişisel e-posta, gerçek ad, token,
şifre, imzalama anahtarı veya özel veri yazılmaz. Tek istisna, kamuya açık
iletişim adresi olan `destek@sifirla.app`'tir.
