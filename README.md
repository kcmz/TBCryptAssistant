# TB Crypt Assistant

Total Battle oynarken mahzen keşiflerini ve malzeme birleştirme işlemlerini otomatikleştiren, oyun topluluğunla bağlantıda kalmanı sağlayan **Android** yardımcısı.

> **Not:** Total Battle'ın resmi uygulaması değildir. Uygulama geliştirme aşamasındadır; otomasyon kullanmadan önce oyunun kullanım koşullarını incele ve ilk denemelerde işlemleri gözlemle.

---

## Temel Özellikler

* **🏰 Otomatik Mahzen Keşfi:** 5–35 seviyeleri arasından hedef aralığı seç; Carter ve isteğe bağlı olarak Tengel ile sıradan mahzenlere sefer düzenle. Gözetleme kulesi filtresi, VIP hızlandırma/bekleme süreleri ve beklenmeyen ekran/reklamlardan kontrollü harita kurtarma içerir.
* **💎 Otomatik Malzeme Birleştirme:** Malzeme adetlerini okuyarak her 4 malzemeden bir üst kalite planlar. Kalite sütunlarını tarar, gerektiğinde kaydırır, en yüksek kaliteyi korur (altın veya toplu birleştirme hedeflemez) ve hızı 50–1000 ms arasında ayarlamana izin verir.
* **💬 Topluluk ve Mesajlaşma:** Google hesabı veya e-posta/şifre ile giriş yap; duyuruları ve canlı sohbeti takip et, mesaj gönder ve aktif oturum/Firebase bağlantısı açıkken Android bildirimlerini al *(uygulama tamamen kapalıyken arka plan push bildirimi henüz desteklenmiyor)*.

---

## Nasıl Kullanılır?

1. Güncel APK dosyasını indir ve Android cihazına kur.
2. Mevcut hesabınla giriş yap (topluluk ve görev erişimi için aktif üyelik gerekir).
3. Görevler için **Android Erişilebilirlik Hizmeti**ni, bildirimler için **Bildirim İzni**ni etkinleştir.
4. **Mahzen** veya **Malzeme Birleştir** görevini seçip ayarlarını yapılandır.
5. **Total Battle**'ı aç; mahzen için haritada, birleştirme için **Malzemeler** ekranında kontrol panelinden görevi başlat.

---

## Kontrol Paneli ve Tuşları

Kayan kontrol paneli açıldığında küçültülmüş başlar; altı noktalı tutamaktan sürüklenerek taşınabilir.

| Tuş / Hareket | İşlevi |
| :--- | :--- |
| `⠿` | Paneli sürükleyerek konumunu değiştirir |
| `⌄` / `⌃` | Kontrol panelini genişletir veya küçültür |
| `▶️` / `⏸️` | Seçili görevi başlatır/devam ettirir veya duraklatır |
| `▶️` / `⏸️` *(2 sn basılı tut)* | Görev akışını sıfırlayıp yeniden başlatır *(devam eden mahzen seferleri iptal edilmez)* |
| `🎮` | Total Battle uygulamasını açar |
| `☷` | Mahzen veya Malzeme Birleştir görevini seçer *(çalışıyorsa önce duraklat)* |
| `⚙️` | Görevi duraklatır ve ayar ekranını açar |
| `❕` | Son hatayı ve son 20 işlem kaydını gösterir; panoya kopyalanabilir |
| `⏻` | Görevi durdurur ve paneli kapatır *(ana ekrandaki **Paneli aç** ile geri gelir)* |

> *Malzeme birleştirme sırasında panel otomatik küçülür; çalışırken genişletilirse görev duraklatılır.*

---

## Ana Ekran ve Ayarlar Özeti

* **Ana Ekran:** Görev seçimi (`Mahzen` / `Malzeme Birleştir`), `Total Battle Aç`, `Paneli aç`, `Ayarlar`, `Duyurular / Mesajlar`, `Gönder`, `Mesaj bildirimleri`, `Güncelleme kontrolü`, `Çıkış yap`, `Kapat / İptal`, `Erişilebilirlik ayarları`, `Uygulama bilgileri` ve `İzinleri tekrar kontrol et`.
* **Ayarlar:**
  * **Genel:** Uygulama ve çalışma bilgileri.
  * **Mahzen:** Min/maks seviye, en yakın mahzen, VIP durumu, komutanlar, hızlandırıcılar ve `0,5–5 sn` (`0,1 sn` adımlı) bekleme süreleri.
  * **Birleştir:** Tıklamalar arası bekleme süresi (`50–1000 ms` kaydırma çubuğu; `100`, `250`, `500 ms` hazır seçenekler).
  * **Alt Kontroller:** `↺ Sıfırla` (sekme ayarlarını varsayılana döndürür), `✓ Kaydet`, `✕` (kaydetmeden kapat).

---

## Gereksinimler ve Güncellemeler

* **Gereksinimler:** Android 11 ve üzeri, sohbet/giriş için internet bağlantısı, ekran okuma ve dokunma/kaydırma otomasyonu için Erişilebilirlik Hizmeti. Ekran çözünürlüğü, OCR okumaları ve oyun güncellemeleri performansı etkileyebilir.
* **İndirme ve Güncellemeler:** APK, GitHub Actions ile derlenip imzalanarak yayınlanır; uygulama ayrıca Firebase üzerinden sürüm bilgilerini kontrol edebilir.
  * [Güncel APK](#) · [Tüm Sürümler](#) · [Sorun ve Öneriler](#)
