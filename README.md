# TB Crypt Assistant


## 📥 Güncel Android APK

[![GÜNCEL APK İNDİR](https://img.shields.io/badge/GÜNCEL_APK-İNDİR-green?style=for-the-badge&logo=android)](https://github.com/kcmz/TBCryptAssistant/releases/latest/download/TBCryptAssistant.apk)

[![Sürüm Geçmişi](https://img.shields.io/github/v/release/kcmz/TBCryptAssistant?label=Son%20Sürüm&color=orange)](https://github.com/kcmz/TBCryptAssistant/releases)

APK otomatik olarak derlenir, imzalanır ve yayınlanır.


**Sürüm:** 0.30 · **Platform:** Android 11+ (API 30) · **Durum:** Deneysel geliştirme

Total Battle oyununda sıradan mahzenlerin bulunması, Carter ve Tengel ile keşif başlatılması ve sefer hızlandırıcılarının kullanılması için geliştirilmiş Android yardımcı uygulaması. Oyunla resmi bir entegrasyonu yoktur; ekran görüntüsü, OCR ve erişilebilirlik dokunuşları kullanır. Oyun kurallarının otomasyona izin verip vermediğini kontrol edin. Hesap yaptırımı ve yanlış işlem riski vardır.

## 1. Amaç ve kapsam

- Seçilen seviyedeki mahzenleri gözetleme kulesinden bulmak.
- Önce harita merkezini, gerektiğinde çevredeki adayları değerlendirmek.
- Carter ve Tengel'i ayrı takip etmek; kahramanı ve Kleopatra'yı otomatik keşfe göndermemek.
- Başka oyuncunun yöneldiği mahzenleri atlamaya çalışmak.
- Seferleri hızlandırmak ve komutanlar döndüğünde yeni hedef aramak.
- Yanlış ekranlardan geri dönmek, reklamları kapatmak ve hata kayıtları oluşturmak.

Bunlar tasarım hedefleridir; cihazda kesintisiz veya hatasız çalışma garantisi değildir. Altın veya gerçek para harcamamak temel güvenlik hedefidir; mevcut sürüm bunu kesin olarak garanti etmez.

## 2. Kurulum ve ilk kullanım

1. GitHub Actions üzerinden üretilen imzalı APK'yı indirin.
2. Android'de APK'yı yükleyin. Güncellemede önceki sürümle aynı imza kullanılmalıdır; uygulamayı kaldırmadan güncellemek ayarların korunmasına yardımcı olur.
3. TB Crypt Assistant uygulamasını açın. **Erişilebilirlik ayarları** üzerinden TB Crypt Assistant hizmetini etkinleştirin. Android kısıtlı ayar uyarısı verirse yalnızca güvendiğiniz APK için uygulama bilgilerini kontrol edin. Play Protect'i kapatmanız gerekmez.
4. Ayarlardan seviyeleri, komutanları ve zamanlamaları seçin. **Kaydet ve kapat** düğmesine basın.
5. Total Battle'ı açıp dünya haritasına geçin. Sefer satırlarının görünür olduğundan emin olun.
6. Paneli genişletin ve yeşil Play düğmesine basın. İlk denemeleri gözetim altında yapın.

Erişilebilirlik izni Android tarafından yönetilir. APK güncellemesinden sonra yeniden etkinleştirme gerekebilir. Uygulama bu izni kendiliğinden açamaz.

## 3. Kontrol paneli

| Kontrol | İşlev |
|---|---|
| Altı noktalı tutamak | Paneli sürükler; bırakıldığında konumu saklar. |
| Yukarı/aşağı ok | Paneli küçültür veya genişletir; otomasyonu durdurmaz. |
| Yeşil Play | Başlatır veya kaldığı yerden devam eder. |
| Turuncu Pause | Otomasyonu duraklatır. |
| Play/Pause 2 saniye uzun basma | Arama durumunu sıfırlar ve yeniden başlatır. |
| Dişli | Otomasyonu duraklatıp ayarları açar. |
| ! | Son hata, son 20 işlem ve varsa rozet ön izlemesini gösterir; metin kopyalanabilir. |
| Kırmızı güç | Otomasyonu durdurur ve paneli kaldırır; erişilebilirlik hizmetini kapatmaz. |

Paneli yeniden göstermek için ana uygulamada **Paneli aç** seçeneğini kullanın. Reset ayarları veya mevcut oyun seferlerini silmez; geçici arama durumunu temizler. Gönderilmiş bir Android dokunuşu anında geri alınamayabilir. Panel hedefin üzerini kapatıyorsa uygulama durur; paneli başka yere taşıyın.

## 4. Mahzen ve komutan ayarları

Minimum ve maksimum seviye seçenekleri: **5, 10, 15, 20, 25, 30, 35**. Varsayılan 25–25. Örneğin 20–30 seçimi 20, 25 ve 30 seviyelerini kapsar. 25–25 seçildiğinde uygun hedef bulunamazsa liste yenilenir; başka seviyeye otomatik geçilmez.

Carter ve Tengel ayrı açılıp kapatılabilir; en az biri seçilmelidir. Hızlandırıcı seçeneği varsayılan olarak açıktır. En yakın mahzen seçeneği arayüzde bulunur; v0.30 kodunda bu tercihin arama sıralamasına etkisi doğrulanmamıştır. Liste sırası kullanılır.

## 5. Zamanlama ayarları

| Ayar | Varsayılan (sn) | Amaç |
|---|---:|---|
| Harita açılışı | 1,5 | Başla sonrası haritanın hazır olması |
| Mahzen detay açılışı | 1,0 | Hedef penceresinin açılması |
| Keşif ekranı | 1,0 | Komutan seçim ekranı |
| Sefer onayı | 1,0 | Gönderim sonrası kontrol |
| Hızlandırma ekranı | 1,5 | Hızlandırma menüsünün açılması |
| Hızlandırıcı kullanımı | 1,0 | Kullanım sonrası kontrol |
| Geri dönüş | 1,5 | Haritaya dönüş |
| Reklam kapatma | 1,0 | Teklif ekranından çıkış |

0,5–5 saniye arasında ondalıklı değer girilebilir (1,1 veya 1.1 gibi). **Varsayılan süreler** alanları sıfırlar; kalıcı olması için kaydedin. Bunlar tarama döngüsünün bekleme değerleridir, kesin toplam işlem süresi değildir; OCR ve ekran görüntüsü işlemleri ek süre alır. Her geri dönüş yolu ayrı zamanlama anahtarını kullanmayabilir.

## 6. Mahzen arama ve doğrulama

1. Dünya haritasında komutanların ve sefer kapasitesinin durumunu oku.
2. Gözetleme kulesini aç; sıradan mahzen sekmesini tanı.
3. Başla düğmesiyle ilişkili satırın seviyesini ve mahzen referans görselini al.
4. Harita açılınca merkezi öncelikli aday olarak değerlendir.
5. Merkez rozeti için `badge25.png` şablonunu kullan; eşleşmezse kırpılmış alanı OCR ile oku.
6. Gerektiğinde çevredeki uygun seviye rozetlerini ve şekil/renk benzerliğini değerlendir.
7. Mahzen detayında Mahzen Mezar, Keşfet ve seviye kontrolü yap. Detay seviyesi okunamazsa doğrulanmış harita rozeti kullanılabilir. Farklı seviye reddedilir.
8. Mavi/kırmızı sefer izini deneysel radyal renk taramasıyla kontrol et; dolu görülen hedefi atla.
9. Keşif ekranında tek uygun komutanı seç, yeşil Keşfet düğmesini doğrula ve gönder.
10. Haritada isimli seferi doğrula; uygun komutan ve hedef aramaya devam et.

### Görüntü tanıma sınırları

25 rozeti için 26×38 piksel referans, sınırlı konum taraması ve RGB farkı eşiği (12) kullanılır. Diğer seviyelerde OCR kullanılır. Şablon bütün rozet çeşitlerini kapsamaz. Sabit oranlı kırpma, çözünürlük, ölçek ve oyun arayüzü değişikliklerinden etkilenebilir. Detay ikon skoru tanısaldır; tek başına hedef kimliğini garanti etmez. Aynı seviyedeki farklı mahzenler karışabilir. Mavi/kırmızı ok algılaması kesin değildir.

## 7. Sefer ve hızlandırma

Carter ve Tengel için aktif sefer, görünmeme sayacı ve hızlandırma durumu ayrı tutulur. Bilinen 4/4 kapasitede yeni gönderim yapılmaz. Kapasite okunamazsa isimli sefer gözlemi kullanılır; bu yöntem hataya açıktır. Komutanın dönüşü, sefer satırının belirli sayıda taramada görünmemesiyle tahmin edilir.

Haritada isimli sefer satırına karşılık gelen Hızlandır düğmesi aranır. Hızlandırma ekranında Sefer hızlandırıcı ve %50 ifadeleri kontrol edilir; uygun görünürse bir dokunuş yapılır ve geri dönülür. Komutan başına `speedDone` ve 20 saniyelik giriş bekleme süresi vardır. Yeni sefer veya algılanan dönüş bu durumu sıfırlayabilir. Hızlandırıcının gerçekten uygulandığı doğrulanmaz; işaret dokunuş öncesinde konur. Bu nedenle tekrar veya atlama riski devam eder. Hızlandırma, aktif mahzen akışının güvenli aşamasında değerlendirilir; kesin anında çalışma garantisi yoktur.

## 8. Ekran güvenliği ve kurtarma

- Ürünler / Bonus Sales algılanırsa sol üst kapatma düğmesine basılır.
- Kahraman ve Komutanlar ekranında Android geri işlemi yapılır.
- Ova, orman, bataklık ve benzeri arazi pencereleri tanınırsa kapatılır veya hedef atlanır.
- Bilinmeyen ekranda en fazla üç geri dönüş girişiminden sonra otomasyon durabilir.
- Oyun paketi dışında otomasyon durdurulur. Desteklenen paket adları `com.totalbattle` ve `com.totalbattle.game`.
- Panel görüntü analizi sırasında siyah maskeyle dışlanır; sürekli gizleme/gösterme kaldırılmaya çalışılmıştır.

Ekran sınıflandırması OCR metinlerine ve koordinatlara dayanır. Satın alma ekranlarının tamamı için kesin bir güvenlik kilidi yoktur. Beklenmeyen altın düşüşü, mağaza açılması veya yanlış dokunuş görülürse otomasyonu durdurun. Gerekirse Android erişilebilirlik ayarından hizmeti kapatın.

## 9. Hata raporu ve sorun giderme

! düğmesi son hata ve son 20 işlem kaydını gösterir. Varsa büyütülmüş rozet ön izlemesi de görünür. Kopyala ile metni paylaşabilirsiniz. Rapor açıkken yeni tarama başlatılmaz; kapatınca çalışan otomasyon devam eder.

| Kayıt / belirti | Anlamı ve öneri |
|---|---|
| `okunan=-1` | Seviye okunamadı; yanlış seviye ile aynı anlamda değildir. Rozet ön izlemesini paylaşın. |
| `Rozet 25 sablon farki` | Küçük fark daha iyi eşleşmedir; mevcut eşik 12. |
| `Detay ikon skoru` | Görsel benzerlik tanısı; tek başına kimlik doğrulaması değildir. |
| `Yanlis pencere` | Yanlış arazi veya pencere açılmış olabilir. |
| `Sefer sonucu belirsiz` | İsimli sefer doğrulanamadı; oyunda kontrol edin. |
| `Ekran dogrulanamadi` | Otomatik kurtarma yetersiz kaldı. Haritaya dönüp yeniden başlatın. |
| Panel hedefi kapatıyor | Paneli taşıyın. |
| Tekrar izin istiyor | Android erişilebilirlik hizmetini kontrol edin. |
| Hızlandırma tekrarlanıyor | Komutan satırı ve dönüş algılaması hatalı olabilir; log gönderin. |

Hata bildirirken sürüm, ekran görüntüsü, son 20 işlem, rozet ön izlemesi, zamanlama değerleri ve beklenen/gerçek davranışı ekleyin. Son hata metni eski bir hatayı gösterebilir; zaman damgalı işlem geçmişiyle birlikte yorumlayın.

## 10. Teknik yapı

```text
TBCryptAssistant/
├── README.md
├── build.gradle
├── settings.gradle
├── gradle.properties
└── app/
    ├── build.gradle
    └── src/main/
        ├── AndroidManifest.xml
        ├── assets/badge25.png
        ├── res/xml/accessibility.xml
        └── java/com/tbcrypt/assistant/
            ├── MainActivity.java
            └── BotService.java
```

- `MainActivity`: ayarlar, izin durumu, paneli yeniden açma, SharedPreferences.
- `BotService`: erişilebilirlik hizmeti, panel, ekran görüntüsü, OCR, durum makinesi, dokunuşlar, sefer ve hata yönetimi.
- `accessibility.xml`: pencere içeriği, ekran görüntüsü ve jest yetenekleri.
- `badge25.png`: 25 seviye rozet referansı.
- Java 17, Android Gradle Plugin 8.7.3, compile/target SDK 35, min SDK 30, ML Kit Text Recognition 16.0.1.
- Paket: `com.tbcrypt.assistant`; versionCode 30, versionName 0.30.

Ekran görüntüleri cihazda işlenir; uygulama manifesti INTERNET iznini kaldırır. Ayarlar ve metin logları yerel SharedPreferences içinde tutulur; rozet ön izlemesi bellektedir. Rapor kopyalandığında metin Android panosuna aktarılır. Erişilebilirlik izni geniş yetkiler sağlar; yalnızca güvenilir derlemeler kullanın.

## 11. GitHub ve APK derleme

Depo: https://github.com/kcmz/TBCryptAssistant

Android telefondan GitHub'a sürümlü ZIP yükleyip Actions üzerinden derlemeyi takip edebilirsiniz. Mevcut proje akışında en yüksek sürüm numaralı ZIP'in seçilmesi amaçlanır. Workflow dosyası v0.30 kaynak ZIP'inde bulunmadığından mevcut depo yapılandırması bu incelemede doğrulanmamıştır.

Yerel veya CI ortamında ZIP'i açın, `TBCryptAssistant` dizinine geçin. Java 17, Android SDK 35 ve uyumlu Gradle (8.9) kurulu olmalıdır. ZIP Gradle wrapper içermediğinden sistem Gradle komutu kullanılır:

```bash
gradle assembleRelease -Pandroid.useAndroidX=true --stacktrace
```

APK beklenen konum: `app/build/outputs/apk/release/app-release.apk`.

İmzalama için Gradle şu ortam değişkenlerini okur: `TB_KEYSTORE`, `TB_STORE_PASSWORD`, `TB_KEY_ALIAS`, `TB_KEY_PASSWORD`. GitHub tarafında önceki kurulumda kullanılan secret adları `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` idi. Workflow bunları uygun ortam değişkenlerine eşlemelidir. Anahtar ve parolaları depoya veya loglara yazmayın. APK'yı `apksigner verify` ile doğrulayın; güncellemelerde aynı anahtarı koruyun.

## 12. Sürüm geçmişi (özet)

| Sürüm | Geliştirme |
|---|---|
| 0.12–0.16 | Sefer onayı, kapasite OCR, liste yenileme, katran doluluk kontrolünün kaldırılması |
| 0.19–0.24 | Harita adayları, görsel sıralama, kompakt panel, hızlandırma denemeleri |
| 0.25 | Merkez önceliği ve deneysel sefer oku kontrolü |
| 0.26 | Uzun basarak Reset, son 20 işlem raporu, detay skorunun tanısal kullanımı |
| 0.27–0.28 | Seviye seçenekleri, varsayılan 25, rozet OCR ve panel kapatma düzenlemeleri |
| 0.29 | 25 rozeti şablonu ve rozet ön izlemesi |
| 0.30 | Zamanlama ayarları, panel maskesi, reklam/yanlış ekran kurtarma, komutan bazlı hızlandırma işareti |

## 13. Bilinen eksiklikler ve geliştirme planı

- K, X, Y koordinatlarıyla kalıcı mahzen rezervasyonu yoktur; aynı mahzen tekrar seçilebilir.
- 25 dışındaki seviyeler için özel şablonlar ve perspektif düzeltmesi yoktur.
- Sefer oku tespiti ve OCR eşikleri cihaz üzerinde kalibre edilmelidir.
- Hızlandırma başarısı kesin olarak doğrulanmaz; kaynak harcama riski tamamen giderilmemiştir.
- Tüm ekranlar için güvenli işlem izin listesi ve satın alma engeli tamamlanmamıştır.
- En yakın mahzen tercihinin gerçek işlevi doğrulanmalıdır.
- Otomatik kurtarma her durumda devam edemez; kullanıcı müdahalesi gerekebilir.

## 14. Kabul testi

- [ ] 25–25 ayarında yalnızca 25 hedefleri kabul ediliyor.
- [ ] 5, 10, 15, 20, 30 ve 35 doğru ayırt ediliyor.
- [ ] Merkez ve merkez dışı hedefler doğru bulunuyor.
- [ ] Mavi/kırmızı ok bulunan hedefler atlanıyor.
- [ ] Carter ve Tengel farklı mahzenlere gönderiliyor.
- [ ] Her yeni seferde hızlandırma bir kez ve doğru komutan için uygulanıyor.
- [ ] Altın veya gerçek para harcanmıyor.
- [ ] Reklam ve yanlış ekranlar güvenli kapanıyor.
- [ ] Panel yanıp sönmüyor; duraklatma, Reset ve kapatma çalışıyor.
- [ ] Zamanlama ayarları güncelleme ve yeniden açma sonrasında korunuyor.
- [ ] Hata raporu ve rozet ön izlemesi doğru gösteriliyor.

Bu README, v0.30 kaynak ZIP'i statik olarak incelenerek hazırlanmıştır. Android derlemesi veya cihaz testi bu dokümantasyon çalışmasında yapılmamıştır. Yukarıdaki kutular test sonuçları değil, doğrulanması gereken kabul kriterleridir.
