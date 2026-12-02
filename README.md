# MuteSpot

**Telefonunuzu doğru yerde ve doğru saatte kendiliğinden sessize alan Android uygulaması.**

Camiye, derse, toplantıya ya da kütüphaneye girerken telefonu sessize almayı unutmak yok; çıkarken açmayı unutmak da yok. MuteSpot, haritada çizdiğiniz alanları ve kurduğunuz saat kurallarını takip eder; telefonun sesini sizin yerinize yönetir ve iş bitince her şeyi eski haline getirir.

> **Durum:** Aktif geliştirmede · Sürüm 0.1 · Android 8.0 ve üzeri · Türkçe arayüz

---

## Özellikler

### 📍 Konuma göre sessiz
- **Alan çizme:** Haritada daire (en az 10 metre yarıçap) ya da serbest çokgen çizin; isterseniz haritadan **binayı seçerek** binanın sınırlarını tek dokunuşla alan yapın.
- **Adres arama** ve **uydu görünümü** ile alanı tam yerine oturtun.
- **Bekleme süresi:** Alanın önünden geçmek yetmez; belirlediğiniz süre içeride kalınca sessize geçer. Böylece yoldan geçerken telefon boş yere sessize girmez.
- **Alana saat koşulu:** "Okul alanı sadece hafta içi 08:00–17:00 arası geçerli" gibi.
- **Bugünlük kapat:** Bir alanı yalnızca bugün için devre dışı bırakın, yarın kendiliğinden geri gelir.
- Her alana **renk ve simge** verilebilir; alan **kopyalanabilir**.

### 🕒 Saate göre sessiz
- **Haftalık kurallar:** Seçtiğiniz günlerde belirli saat aralığında sessiz.
- **Tek seferlik kurallar:** Belirli bir tarih ve saat için.
- **Cuma namazı:** Öğle vakti bulunduğunuz konuma göre her hafta **otomatik hesaplanır** (Diyanet hesaplama yöntemi). Vaktin kaç dakika öncesinden kaç dakika sonrasına kadar süreceğini siz belirlersiniz.
- Kurallar isterseniz yalnızca belirli alanlarda geçerli olabilir.

### 🔕 İki mod
| Mod | Ne yapar |
|---|---|
| **Titreşim** | Zil susar, telefon titrer. Medya sesine dokunulmaz. |
| **Sessiz** | Telefon tamamen sessiz; hoparlörden medya sesi de kısılır. **Seçtiğiniz kişiler** (favori kişileriniz) ve aynı kişiden gelen tekrarlı aramalar yine de titreşimle size ulaşır. |

### 🔔 Bildirim ve kısayollar
- Sessizdeyken kalıcı bildirimde **ne zamana kadar** süreceği ve **neden** sessizde olduğunuz yazar.
- Bildirimden tek dokunuşla: **Sesi aç**, **1 saat duraklat**, **1 saat uzat**.
- **Ana ekran bileşeni** ve **hızlı ayarlar kutucuğu**.
- **Unuttun mu hatırlatıcısı:** Telefonu elle sessize alıp açmayı unutursanız size hatırlatır.
- **Cevapsız arama özeti:** Sessiz süre bitince o sırada kimlerin aradığını tek bildirimde gösterir.

### 🎨 Arayüz
- Material 3 tasarım, **açık / koyu / sistem** teması.
- Ana ekranda küçük harita + aşağı çekince büyüyen harita; alanlar, kurallar ve ayarlar için alt sekmeler.
- Haritada sade yer adları; uydu görünümünde okunaklı yol isimleri.

### 💾 Yedekleme
- Tüm alan ve kuralları **dosyaya yedekleme / geri yükleme**.
- Google Haritalar'dan **KML içe aktarma**.

---

## Nasıl çalışır

```
 Konum servisi ──(alan sınırı: giriş / bekleme / çıkış)──┐
                                                         ├──► Karar motoru ──► Ses / Rahatsız Etmeyin
 Tam zamanlı alarm ──(kural başlangıç / bitiş anı)───────┘         │
                                                                   └──► Bildirim, bileşen, kutucuk
```

- **Pil dostu konum:** Uygulama sürekli GPS açık tutmaz. Android'in yerleşik **coğrafi sınır** (geofence) servisine alanları bir kez bildirir; telefon alana girip çıktığında sistem uygulamayı uyandırır. Ek olarak, başka uygulamaların zaten aldığı konumları **pasif** olarak dinler.
- **Dakikası dakikasına saat kuralları:** Her kural için bir sonraki başlangıç/bitiş anı hesaplanır ve yalnızca **tek bir tam zamanlı alarm** kurulur. Arada uygulama hiç çalışmaz.
- **Karar motoru:** O an geçerli olan tüm sebepleri (alanlar, saat kuralları, duraklatma, bugünlük kapatma) bir araya getirip tek bir sonuç üretir. Birden fazla sebep varsa en güçlü mod kazanır; son sebep bittiğinde telefon **sizin bıraktığınız haline** döner.
- **Saygılı davranış:** Siz sessizdeyken sesi elle açarsanız uygulama inat etmez; sizin kararınıza uyar.
- **Yeniden başlatmaya dayanıklı:** Telefon yeniden açıldığında ya da uygulama arka plandan kapatıldığında kurallar ve alanlar kendiliğinden yeniden kurulur.
- **Üretici ayarları:** Xiaomi / HyperOS gibi pil kısıtlaması sert olan cihazlarda kurulum ekranı gerekli ayarları tek tek gösterir.

---

## Gizlilik

- **Hesap yok, sunucu yok, reklam yok, takip yok.** Tüm alanlar, kurallar ve geçmiş yalnızca telefonunuzda saklanır.
- İnternet yalnızca **harita görüntüleri** (OpenFreeMap, Esri uydu) ve **adres arama** (Android'in yerleşik adres servisi) için kullanılır.
- Konumunuz hiçbir yere gönderilmez.

### İzinler ve neden gerektikleri
| İzin | Neden |
|---|---|
| Konum (her zaman) | Uygulama kapalıyken de alana girip çıktığınızı anlamak için |
| Rahatsız Etmeyin erişimi | Sessiz modu açıp kapatmak için |
| Tam zamanlı alarm | Saat kurallarının tam dakikasında başlaması için |
| Bildirimler | Durum bildirimi ve hatırlatıcılar için |
| Kişiler | Sessizde ulaşabilecek kişileri (favoriler) seçmek için |
| Arama kaydı *(isteğe bağlı)* | Cevapsız arama özeti için; vermezseniz bu özellik kapalı kalır |
| Pil optimizasyonundan muafiyet | Arka planda kapatılmamak için |
| Açılışta başlama | Telefon yeniden açılınca kuralları kurmak için |

---

## İndirme ve kurulum

1. Sağdaki **[Releases](../../releases)** bölümünden en son sürümün `.apk` dosyasını indirin.
2. Dosyayı açın. Telefon *"bilinmeyen kaynak"* izni isterse verin.
3. Google Play Protect uyarı verirse **"Yine de yükle"** deyin. (Uygulama Play Store'da olmadığı için bu uyarı normaldir.)
4. İlk açılışta kurulum ekranı gerekli izinleri adım adım ister.

**Güncellemeler:** Ücretsiz [Obtainium](https://github.com/ImranR98/Obtainium) uygulamasına bu sayfanın linkini eklerseniz yeni sürümler çıktıkça haber alır ve tek dokunuşla güncellersiniz.

Her sürüm aynı anahtarla imzalanır; yeni sürüm eskisinin üzerine verileriniz silinmeden kurulur.

---

## Teknik altyapı

| Katman | Kullanılan |
|---|---|
| Dil | Kotlin |
| Arayüz | Jetpack Compose, Material 3 |
| Harita | MapLibre, OpenFreeMap (açık / koyu), Esri uydu görüntüsü |
| Konum | Google Play Hizmetleri Geofencing + pasif konum |
| Zamanlama | AlarmManager (tam zamanlı alarm), WorkManager |
| Veri | Room (SQLite), DataStore |
| Bağımlılık yönetimi | Hilt |
| Namaz vakti | adhan2 (Diyanet yöntemi) |
| Ses kontrolü | AudioManager + Android Rahatsız Etmeyin kuralları (ZenPolicy) |

- Karar motoru, zamanlama ve geometri hesapları (nokta-çokgen içinde mi, daire mesafesi, KML okuma) Android'den bağımsız **saf Kotlin** modülde yazıldı ve **birim testleriyle** doğrulanır.
- Uygulama Xiaomi HyperOS 3 / Android 16 üzerinde gerçek kullanımla test edilmektedir.

---

## Bilinen sınırlamalar

- Konum servisi kapalıysa konum alanları çalışmaz (saat kuralları çalışmaya devam eder); uygulama bunu bildirimle haber verir.
- Bazı üreticiler (özellikle Xiaomi) arka plan uygulamalarını sert kısıtlar; kurulum ekranındaki adımların tamamlanması önemlidir.
- Çok küçük alanlarda (birkaç metre) konum hassasiyeti nedeniyle gecikme olabilir.

---

Kaynak kodu şu an kapalıdır.
