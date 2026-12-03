# MuteSpot

**Telefonunuzu doğru yerde ve doğru saatte kendiliğinden sessize alan Android uygulaması.**

Camiye, derse, toplantıya ya da kütüphaneye girerken telefonu sessize almayı unutmak yok; çıkarken açmayı unutmak da yok. MuteSpot, haritada çizdiğiniz alanları ve kurduğunuz saat kurallarını takip eder; telefonun sesini sizin yerinize yönetir ve iş bitince her şeyi eski haline getirir.

> **Durum:** Aktif geliştirmede · Sürüm 0.1 · Android 8.0 ve üzeri · 64 ve 32 bit telefonlar · Türkçe arayüz · Xiaomi, Samsung, Oppo, Realme, OnePlus, Huawei, Honor, Vivo, Tecno, Infinix ve diğer Android telefonlar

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

### 🔄 Güncelleme ve hata bildirme
- **Yeni sürüm haberi:** Uygulama günde bir kez bu sayfaya bakar; yeni sürüm çıkınca bildirim gösterir, tek dokunuşla indirme sayfası açılır. Ayarlardan kapatılabilir.
- **Hata bildir:** Ayarlar → Hata bildir ekranı, telefon modelini, Android sürümünü ve izinlerin durumunu içeren hazır bir metinle bu sayfada yeni bir sorun kaydı açar. Gönderilmeden önce metni görüp değiştirebilirsiniz.
- **Çökme kaydı:** Uygulama beklenmedik şekilde kapanırsa hatanın teknik ayrıntısı **yalnızca telefonda** saklanır; bir sonraki açılışta bildirmek isteyip istemediğiniz sorulur. Kendiliğinden hiçbir yere gönderilmez.

---

## Nasıl çalışır

```
 Konum servisi ──(alan sınırı: giriş / bekleme / çıkış)──┐
                                                         ├──► Karar motoru ──► Ses / Rahatsız Etmeyin
 Tam zamanlı alarm ──(kural başlangıç / bitiş anı)───────┘         │
                                                                   └──► Bildirim, bileşen, kutucuk
```

- **Pil dostu konum:** Uygulama sürekli GPS açık tutmaz. Android'in yerleşik **coğrafi sınır** (geofence) servisine alanları bir kez bildirir; telefon alana girip çıktığında sistem uygulamayı uyandırır. Ek olarak, başka uygulamaların zaten aldığı konumları **pasif** olarak dinler.
- **Google hizmeti olmayan telefonlar:** Yeni Huawei modelleri gibi Google Play Hizmetleri bulunmayan cihazlarda uygulama bunu kendisi fark eder ve **yedek konum takibine** geçer: Android'in kendi konum servisinden birkaç dakikada bir pil dostu ağ konumu alır, alana giriş-çıkışı kendisi hesaplar. Bekleme süresi ve çokgen kontrolü aynen çalışır.
- **Dakikası dakikasına saat kuralları:** Her kural için bir sonraki başlangıç/bitiş anı hesaplanır ve yalnızca **tek bir tam zamanlı alarm** kurulur. Arada uygulama hiç çalışmaz.
- **Karar motoru:** O an geçerli olan tüm sebepleri (alanlar, saat kuralları, duraklatma, bugünlük kapatma) bir araya getirip tek bir sonuç üretir. Birden fazla sebep varsa en güçlü mod kazanır; son sebep bittiğinde telefon **sizin bıraktığınız haline** döner.
- **Saygılı davranış:** Siz sessizdeyken sesi elle açarsanız uygulama inat etmez; sizin kararınıza uyar.
- **Yeniden başlatmaya dayanıklı:** Telefon yeniden açıldığında ya da uygulama arka plandan kapatıldığında kurallar ve alanlar kendiliğinden yeniden kurulur.
- **Markaya göre kurulum:** Uygulama telefonun markasını **kendisi algılar**; seçim yapmanız gerekmez. Pil kısıtlaması sert olan cihazlarda kurulum ekranı o markaya özel ayarları (otomatik başlatma, pil tasarrufu, uygulamayı kilitleme) tek tek gösterir ve doğru ayar sayfasını açar.

| Marka | Kurulum ekranında |
|---|---|
| Xiaomi, Redmi, POCO (HyperOS / MIUI) | Otomatik başlatma, pil tasarrufu, son uygulamalarda kilitleme, sessizde titreşim ve medya sesi ayarı |
| Samsung (One UI) | Uyutulan uygulamalardan çıkarma, pil kullanımını kısıtlamasız yapma |
| Oppo, Realme, OnePlus (ColorOS) | Otomatik başlatma, arka plan izni, kilitleme |
| Huawei (EMUI / HarmonyOS) | Uygulama başlatma ayarı, kilitleme |
| Honor (MagicOS) | Uygulama başlatma ayarı, kilitleme |
| Vivo, iQOO (OriginOS / Funtouch) | Otomatik başlatma, yüksek arka plan güç tüketimi |
| Tecno, Infinix, itel (HiOS / XOS) | Otomatik başlatma, pil yöneticisi |
| Diğerleri (Pixel, Motorola, Nokia…) | Yalnızca Android'in standart pil ayarı |

---

## Gizlilik

- **Hesap yok, sunucu yok, reklam yok, takip yok.** Tüm alanlar, kurallar ve geçmiş yalnızca telefonunuzda saklanır.
- İnternet yalnızca **harita görüntüleri** (OpenFreeMap, Esri uydu) ve **adres arama** için kullanılır. Adres arama Android'in yerleşik adres servisiyle yapılır; bu servis olmayan telefonlarda OpenStreetMap (Nominatim) kullanılır ve oraya yalnızca yazdığınız arama metni gider.
- **Güncelleme denetimi** günde bir kez GitHub'ın herkese açık sürüm adresine bakar; bu sırada hiçbir bilginiz gönderilmez. Ayarlardan kapatılabilir.
- Hata raporları yalnızca siz **"GitHub'da bildir"**e basarsanız ve sizin onayınızla gönderilir; konum, alan adları, kişiler ve arama kaydı rapora hiçbir zaman eklenmez.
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
| Konum | Google Play Hizmetleri Geofencing + pasif konum; Google hizmeti yoksa Android LocationManager ile yazılım geofence'i |
| Adres arama | Android Geocoder; yoksa OpenStreetMap Nominatim |
| Zamanlama | AlarmManager (tam zamanlı alarm), WorkManager |
| Veri | Room (SQLite), DataStore |
| Bağımlılık yönetimi | Hilt |
| Güncelleme denetimi | GitHub Releases API (günde bir, WorkManager) |
| Namaz vakti | adhan2 (Diyanet yöntemi) |
| Ses kontrolü | AudioManager + Android Rahatsız Etmeyin kuralları (ZenPolicy) |

- Karar motoru, zamanlama ve geometri hesapları (nokta-çokgen içinde mi, daire mesafesi, KML okuma) Android'den bağımsız **saf Kotlin** modülde yazıldı ve **birim testleriyle** doğrulanır.
- Uygulama Xiaomi HyperOS 3 / Android 16 üzerinde gerçek kullanımla test edilmektedir. Google hizmeti olmayan telefonlardaki yedek konum takibi, Google hizmetsiz Android emülatöründe denenmiştir.

---

## Bilinen sınırlamalar

- Konum servisi kapalıysa konum alanları çalışmaz (saat kuralları çalışmaya devam eder); uygulama bunu bildirimle haber verir.
- Bazı üreticiler (özellikle Xiaomi, Huawei, Oppo, Vivo) arka plan uygulamalarını sert kısıtlar; kurulum ekranındaki adımların tamamlanması önemlidir. Markaya özel ayar sayfaları telefon modeline ve yazılım sürümüne göre değişebilir; sayfa bulunamazsa uygulama bilgileri sayfası açılır.
- Google hizmeti olmayan telefonlarda alana giriş birkaç dakika gecikebilir ve pil kullanımı biraz daha fazla olabilir.
- Çok küçük alanlarda (birkaç metre) konum hassasiyeti nedeniyle gecikme olabilir.

---

## Sorun bildirme

Bir hata bulursanız uygulamadaki **Ayarlar → Hata bildir** ekranını kullanın ya da bu sayfadaki **[Issues](../../issues)** bölümünden yeni bir kayıt açın.

## Lisanslar

Uygulamanın kullandığı açık kaynak yazılımların lisansları ve harita verilerinin kaynakları uygulama içinde **Ayarlar → Hakkında** ekranında yer alır. Harita verileri © [OpenStreetMap katkıda bulunanlar](https://www.openstreetmap.org/copyright).

---

Kaynak kodu şu an kapalıdır.
