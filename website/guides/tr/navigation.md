---
title: "CommaView ile yol tarifi alın"
description: "Kendi Stadia Maps veya Mapbox anahtarınızla rota alın, Live View'da sonraki dönüşü, sesli komutları ve şeritteki okları izleyin, yeri comma'nızın kendi navigasyonuna gönderin."
topic: navigation
order: 1
kind: walkthrough
lede: "**Navigasyon**, Live View'da sizi bir yere yönlendirir. Ana sayfa'da **Nereye?** ile arayın veya Google Maps ya da Apple Maps'ten paylaşın, bir rota seçin ve **Başlat**'a dokunun. Ardından sonraki dönüşü, kendi dilinizdeki sesli komutları ve CommaView'un şeridinize çizdiği okları izleyin; harita videonun yanında veya köşesinde durur. Rotalar, telefonunuzda şifreli kalan kendi anahtarınızla Stadia Maps'ten veya canlı trafikli Mapbox'tan gelir. **comma'ya gönder** yeri fork'unuzun kendi navigasyonuna verir. Yönlendirme yalnızca gösterim içindir ve aracı asla kontrol etmez."
parked: true
updated: 2026-12-26
needs:
  - title: "Giriş yapılmış"
    text: "CommaView 0.0.167 veya üstü, beta hesabınızla giriş yapılmış. Çıkış yapılmışken navigasyon sunulmaz."
  - title: "Bir Stadia Maps anahtarı veya Mapbox belirteci"
    text: "Kendi Stadia Maps veya Mapbox hesabınızdan. Rotalar hesabınız ve koşulları altında istenir."
  - title: "Araç konumu açık"
    text: "Yönlendirme comma'nızın GPS'ini izler. Ana sayfa'da comma'nız için **Araç konumu**'nu açın."
  - title: "Telefonunuzda internet"
    text: "Aramalar ve rotalar için. comma'nın Wi‑Fi'ında internet yoksa mobil veri üzerinden gider."
howItWorks:
  - title: "Nereye?"
    text: "**Açık haritalar** → Photon · Mapbox → Mapbox Search Box"
    edge: "anahtarınız"
  - title: "Stadia Maps veya Mapbox"
    text: "Telefonunuzun anahtarınızla istediği rotaları planlar: Mapbox'ınkiler canlı trafikle. Hiçbir şey CommaView üzerinden geçmez."
  - title: "Live View"
    text: "comma'nızın konumundan sizi yönlendirir: sonraki dönüş, şeridinizdeki oklar, harita ve sesli komutlar."
steps:
  - id: open
    title: "Haritalar ve navigasyon'u açın"
    body: |
      **Ayarlar**'a, ardından **Haritalar ve navigasyon**'a dokunun. Harita düzenlerini karşılaştırmak için örnek sürüşü duraklatın. Bu yalnızca önizlemeyi etkiler.
    screen: support-settings
    pins:
      - target: maps-row
        text: "**Haritalar ve navigasyon**."
  - id: get-key
    title: "Stadia Maps'i veya Mapbox'ı seçin ve bir anahtar alın"
    body: |
      **Harita sağlayıcısı** · Stadia için açık haritaları seçin. Hesabınız ve cihazınız Mapbox destekliyorsa bu seçim haritayı, aramayı ve yol tarifini birlikte değiştirir.
    tabs:
      - label: "Stadia Maps"
        body: |
          **Stadia Maps anahtarınız** altında **API anahtarı** **Eklenmedi** der. **Stadia Maps'ten anahtar alın**'a dokunun: Stadia'nın kayıt sayfasını tarayıcınızda açar. Kaydolun, ardından API anahtarınızı Stadia Maps panelinizden kopyalayın.
      - label: "Mapbox"
        body: |
          account.mapbox.com adresinden genel bir belirteç kopyalayın. **Genel belirteç (pk.)** buradaki rotalar ve comma'nızdaki openpilot ve carrot navigasyonu içindir. İsteğe bağlı gizli belirteç (sk.) yalnızca comma’nızdaki StarPilot navigasyonu için gerekir. Kapsamlarında Directions olmalıdır.
        note: "**Mapbox hesabınız**, belirteçler, kullanım ve faturalandırma için account.mapbox.com'u açar."
  - id: add-key
    title: "Yapıştırın, ardından Denetle ve kaydet"
    body: |
      **Yapıştır** → **Denetle ve kaydet** → •••• e1f0
    tabs:
      - label: "Stadia Maps"
        body: |
          **Stadia Maps anahtarınız** → **Ekle**. **Stadia Maps ile denetleniyor…**, ardından **API anahtarı** anahtarınızı maskeli gösterir. **Trafiğe göre rota hesaplama** · Bu seçenek her rota hesaplamasında ve yeniden hesaplamada ek kredi kullanır. Planınızı kontrol edin.
        screen: stadia-key-dialog
        clip: stadia-key
        pins:
          - target: key-field
            text: "Maskeli **Stadia Maps API anahtarınız**."
          - target: paste
            text: "Panodan **Yapıştır**."
          - target: check-and-save
            text: "**Denetle ve kaydet**."
      - label: "Mapbox"
        body: |
          **Genel belirteç (pk.)** · Yalnızca aramaları, yaklaşık konumu, rotaları ve harita isteklerini Mapbox’a göndermeyi kabul ediyorsanız onaylayın. **Mapbox kullan**. **Otomatik trafik güncellemeleri** · Navigasyon sırasında 5 dakikada bir trafiği ve daha hızlı rotaları kontrol et. Her kontrolde Mapbox Directions’a bir istek gönderilir.
  - id: where-to
    title: "Ana sayfa'da Nereye?'ye dokunun"
    body: |
      Park hâlinde, Ana sayfa'da comma'nızın kartının altındaki **Nereye?**'ye dokunun. Bir yer veya adres yazın ya da uygulamanın dilinde söylemek için mikrofona dokunun: “beni işe götür” çalışır, “take me to work” de. Kaydettikten sonra **Ev** ve **İş** kartta tek dokunuş uzaklıktadır.

      Google Maps'te veya Apple Maps'te bir yeri paylaşın ve **CommaView ile yol tarifi**'ni (iPhone ve iPad'de **CommaView**) seçin. Rota önizlemesi Ana sayfa'da, comma'nızın kartında açılır; konumu olmayan bir adres, Arama'yı adres yazılmış olarak açar. Kısa bağlantılar (maps.app.goo.gl) önce yere kadar izlenir.
    screen: home-where-to
    pins:
      - target: search
        text: "**Nereye?** aramayı açar."
      - target: voice
        text: "**Nereye? (sesle)**."
      - target: home-chip
        text: "Kaydettikten sonra **Ev**."
  - id: pick
    title: "Yeri seçin"
    body: |
      Sonuçlar comma'nızın yakınındadır, her biri adresi ve mesafesiyle; ardından kayıtlı ve son yerleriniz gelir. İstediğinize dokunun.

      Adresi haritadaki işaretle karşılaştırın. Gerekirse haritayı genişletin, süreleri karşılaştırıp bir rota seçin. **Haritayı genişlet**
    note: "Araç hareket ederken yazma kapalıdır: “Araç hareket ederken yazma kapalıdır. Sesi veya kayıtlı bir yeri kullanın.”"
  - id: start
    title: "Bir rota seçin ve Başlat'a dokunun"
    body: |
      **Başlat** → Live View. **Bu yolculuk için haritaları kaydet** · Bu bölümleri Çevrimdışı haritalar bölümünden yönetin.

      Standart aramada **Ev olarak kaydet** ve **İş olarak kaydet**, yeri Ana sayfa'da tek dokunuşla kullanmak için saklar. Mapbox sonuçlarında bu düğmeler yalnızca arama sözcüklerini kaydeder. Bir sonraki sefer yeniden bir sonuç seçin.
  - id: follow
    title: "Live View'da izleyin"
    body: |
      Başlayınca Live View bir sonraki dönüşü gösterir. Hoparlör ayarı sonraki yolculuklarda da geçerlidir. Yanlışlıkla bitirirseniz sekiz saniye içinde devam edebilirsiniz. **Yolculuk bitti** → **Devam et**

      Mavi rotanın tamamını görmek için standart haritaya dokunun. Hedef görünür alandaysa bir iğneyle işaretlenir. Mavi çerçeveli aracı tekrar izlemek için **Ortala** düğmesine dokunun veya on saniye bekleyin.

      Mapbox · **Alternatif rotalar** → **Bu rotayı kullan** / **Koru**. **Durak ekle** → **Durağı yönet** → **Durağı değiştir** / **Durağı kaldır**. Mapbox’ta kehribar renkli kesimler trafiğin yavaşladığı yerleri gösterir. Trafik ayrıntıları ve son tahmin için gecikmeye dokunun. Veri yoksa yolun açık olduğundan emin olamazsınız.

      Hedefe yaklaşırken **Otopark** veya **Şarj** düğmesine dokunarak haritada numaralı yerleri görün. Her arama Mapbox hesabınızdan en fazla yedi istek kullanabilir. Her yere sürüş süresini ve oradan asıl hedefe yürüyüş mesafesini karşılaştırın. Kuş uçuşu mesafe ayrıca belirtilir. Müsaitliği ve soket uyumluluğunu kendiniz kontrol edin.

      Bir yer seçip **Rota: …** ile onaylayarak uygulamadaki sürüş hedefini değiştirin. **Park ettikten sonra** asıl hedefi gösterir. Yönlendirme sırasında **Geri al** ile asıl hedefe dönebilirsiniz. Uygulama geçici yeri kaydetmez veya comma’nıza göndermez.
    tabs:
      - label: "CommaView'un ekranı"
        body: |
          **Sürüş ekranı** CommaView'un kendi ekranındayken oklar yolu şeridinizde ve çıkışta gösterir; **Live View haritası** **Köşede** olduğunda harita videonun köşesinde durur ve yol tam genişlikte kalır.
      - label: "Telefon"
        body: |
          Dikey konumda harita videonun altında, sonraki dönüş haritanın üzerinde görünür.
      - label: "Araç ekranı"
        body: |
          Haritayı boyutlandırmak için ayırıcıyı sürükleyin. Köşedeki yol tarifi sürücü kamerasının yerini alabilir. Paylaşırken kamerayı yeniden açın.
    warn: "Yolculuğu park hâlinde ayarlayın. Sürerken CommaView'da dokunarak gezinmeyin: sonraki dönüş ve ses bunu yapmanıza gerek kalmasın diye var; openpilot'un ve aracınızın kendi uyarıları önce gelir."
  - id: send
    title: "Fork'unuz kabul ediyorsa yeri comma'nıza gönderin"
    body: |
      **Başlat**'ın altında rota önizlemesinde, kendi navigasyonu bir varış noktası kabul eden fork'lar için **comma'ya gönder** bulunur: StarPilot, carrotpilot ve openpilot'un navigasyonu (alfa), ondan gelen sunnypilot'unki ile. Diğer fork'lar bunu göstermez. Geçici Mapbox sonuçları otomatik olarak da gönderilemez.

      Dokunun. CommaView önce sorar ve fork'un şu anki ayarlarıyla sürüşe ne yaptığını söyler; örneğin dönüşler için yavaşlamak. **Gönder**'e dokunun: “comma'nıza gönderildi. StarPilot orada kendi rotasını planlar.” Fork kendi hizmetiyle rota oluşturur; bu yüzden rotası CommaView'unkinden farklı olabilir. **comma'dan sil** onu kaldırır, yolculuğu bitirmek de siler.

      Fork'un henüz rota oluşturacak bir şeyi yoksa **Mapbox anahtarınızı gönderin**, kendi Mapbox belirtecinizi comma'da fork'un okuduğu yere koyar: StarPilot için gizli belirteç (sk.), openpilot ve carrot navigasyonu için genel belirteç (pk.). Siz silene kadar comma'da kalır. openpilot'un navigasyonu (alfa) kapalıysa **Navigasyonu (alfa) aç** onu açar.
    screen: send-to-comma-dialog
    pins:
      - target: send
        text: "**Gönder**."
    note: "comma'ya gönder'in altındaki **Her yolculuğu bu comma'ya gönder**, Başlat'a dokunduğunuzda uygun hedefleri gönderir. Fork'un sürüş ayarları değişirse siz yeniden onaylayana kadar kendiliğinden duraklar."
check: "**Başlat** → Live View · Yönlendirme sesini kapat / Yönlendirme sesini aç"
fixes:
  - q: "Açık haritalarla hedef aramak için Stadia Maps anahtarınızı ekleyin."
    a: "[Stadia Maps'i veya Mapbox'ı seçin ve bir anahtar alın](#step-get-key). Mapbox · Hedef aramak için herkese açık Mapbox belirtecinizi (pk.) ekleyin."
  - q: "“Stadia Maps bu anahtarı kabul etmedi (401). Panelinizden tam olarak kopyalandığını kontrol edin.”"
    a: "Anahtarı Stadia Maps panelinizden eksiksiz olarak yeniden kopyalayın ve bir kez daha yapıştırın."
  - q: "“Bu bir Stadia Maps anahtarı değil.”"
    a: "Yapıştırdığınız şey bir API anahtarı biçiminde değil, bu yüzden hiçbir şey gönderilmedi. API anahtarını Stadia Maps panelinizden kopyalayın: harfler, rakamlar ve tireler."
  - q: "“Stadia Maps bu anahtarı reddetti (403): planı rota hizmetini içermiyor olabilir.”"
    a: "Stadia Maps panelinizde planınızı kontrol edin."
  - q: "“Stadia Maps anahtarınız sınırını aştı (429)”"
    a: "Bu ayın kredileri bitti veya az önce çok sık istekte bulunuldu. Stadia Maps panelinizden kontrol edin. Uygulama beş dakika boyunca onunla yeniden istekte bulunmaz."
  - q: "“Anahtarı denetlemek için Stadia Maps'e ulaşılamadı. İnternet bağlantısını bu telefonda kontrol edip yeniden deneyin.”"
    a: "Telefonunuzda şu anda internet yok. Mobil veriyle veya internete çıkan bir Wi‑Fi ile yeniden deneyin."
  - q: "“Mapbox bu anahtarı kabul etmedi (401). Mapbox hesabınızdan tam kopyalandığını ve kapsamlarında Directions olduğunu kontrol edin.”"
    a: "Belirteci account.mapbox.com'dan eksiksiz olarak yeniden kopyalayın ve kapsamlarında Directions olduğunu kontrol edin."
  - q: "“Bu bir Mapbox erişim belirteci değil.”"
    a: "Mapbox belirteçleri pk. (genel) veya sk. (gizli) ile başlar. Mapbox hesabınızdan bir tane kopyalayın."
  - q: "“Mapbox anahtarınız sınırını aştı (429)”"
    a: "Çok sık istekte bulundu ya da hesabın kullanım hakkı bitti. account.mapbox.com'dan kontrol edin."
  - q: "“StarPilot gizli bir Mapbox belirtecine (sk.) ihtiyaç duyar.”"
    a: "Ayarlar › Haritalar ve navigasyon bölümünde **Mapbox belirteçleri** yanındaki **Değiştir** düğmesine dokunun. Belirteci **Gizli belirteç (sk.), isteğe bağlı** alanına ekleyin, **Denetle ve kaydet** düğmesine ve ardından tekrar **Mapbox anahtarınızı gönderin** düğmesine dokunun."
  - q: "“Mapbox anahtarınız comma'nızda. Kullanmak için comma'yı yeniden başlatın.”"
    a: "Fork anahtarı başlarken okur. comma'yı park hâlinde yeniden başlatın, ardından yeri yeniden gönderin."
  - q: "Ana sayfa'da **Nereye?** yok"
    a: "Navigasyon, CommaView 0.0.167'den itibaren giriş yapmış üyeler içindir. Çıkış yapılmışken veya geçerliliği doğrulanmayan bir erişim hakkıyla sunulmaz. Çin anakarasında kapalıdır."
  - q: "Harita “Araç konumu kapalı” diyor"
    a: "Yönlendirmenin comma'nızın konumuna ihtiyacı var. Ana sayfa'da bu comma için **Araç konumu**'nu açın."
  - q: "Harita “GPS bekleniyor” diyor"
    a: "Yönlendirme comma'nızın ilk konum tespitiyle başlar. Açık gökyüzü altında biraz zaman tanıyın."
  - q: "“Bu, tek bir yolculuk için çok uzak”"
    a: "Navigasyon en fazla 1.500 km (930 mil) uzaktaki yerlere rota planlar. Yol üzerinde bir durak seçin, sonra oradan devam edin."
  - q: "**comma'ya gönder** yok"
    a: "Yalnızca rota önizlemesinde ve yalnızca navigasyonu bir varış noktası kabul eden bir fork için görünür: StarPilot, carrotpilot ya da openpilot'un veya sunnypilot'un navigasyonu (alfa). Geçici Mapbox sonuçları otomatik olarak da gönderilemez."
  - q: "“Bu yolculuğu göndermek için comma'nıza ulaşılamıyor.”"
    a: "Bu telefonu comma'nızla aynı ağa bağlayın, ardından **Yeniden dene**'ye dokunun. [Telefonu ve comma'yı tek bir ağa alın](/tr/guides/connect-in-the-car#step-network)"
  - q: "“openpilot'un navigasyonu (alfa) comma'nızda kapalı.”"
    a: "Park hâlinde **Navigasyonu (alfa) aç**'a dokunun. Her başlangıçta onu kapatan sürüm yapılarında henüz açık tutulamaz."
related: [live-view, car-screens, overlays]
---

## Live View'da harita

**Ayarlar › Haritalar ve navigasyon › Live View haritası** nereye gideceğini seçer:

- **Otomatik** · **Videonun yanında** · **Videonun altında** · **Köşede**. Yükseklik yetersizse videonun yanında. **Harita boyutlarını sıfırla**
- [CommaView](/tr/guides/overlays#step-display) · Yalnızca CommaView ekranı haritayı köşede gösterebilir. **Yerleşim** altında **Köşe haritası boyutu** seçeneğini bulun. **Uyarlanabilir** seçildiğinde dönüşe yaklaşırken harita büyür. **Kompakt** / **Uyarlanabilir** / **Genişletilmiş**
- Kaynakları görmek için köşedeki haritada ⓘ simgesine dokunun. Düğmeye yer yoksa **Ayrıntılar** → **Harita kaynakları** yolunu izleyin.
- **Harita teması**: **Uygulamayla aynı** (varsayılan: CommaView açıkken açık, koyuyken koyu), **Otomatik** (comma'nızın bulunduğu yerde gün doğumundan gün batımına kadar açık), **Telefonla aynı**, **Açık** veya **Koyu**. Her haritaya uygulanır: Live View'unki, Ana sayfa'daki konum kartı, **Araç konumu** ve rota önizlemesi.

## Sesli yönlendirme ve yerleriniz

- **Kendi dilinizde**: sonraki dönüş ve ses uygulamanın dilini izler; Almanca, İspanyolca, Fransızca, Japonca, Korece, Portekizce, Türkçe, Ukraynaca veya Basitleştirilmiş Çince. Rota hizmetlerinde henüz Tayca ve Geleneksel Çince yok, bu yüzden bu dillerde yönlendirme İngilizce kalır. Dil için metin okuma sesi olmayan bir telefon İngilizce sesiyle konuşur; sayfa nasıl ekleneceğini söyler.
- **Yerleriniz**: **Ev** ve **İş** ile **Son yerler**, bu telefonda tutulur. **Temizle** son yerleri kaldırır.

## İndirilenler

**Çevrimdışı haritalar** → **Harita ekle**. Sağlayıcı değiştirdiğinizde indirilen haritalar korunur. Live View seçili sağlayıcının haritalarını kullanır. Arama ve yeni yol tarifleri için internet gerekir. Kaydedilen açık haritalar anahtarsız görüntülenebilir. Yeniden rota hesaplamak için internet gerekir. Arka plandaki indirmeleri sürdürmek için uygulamayı yeniden açın. Mobil veri sınırı her ayın ilk günü sıfırlanır.

- **Açık haritalar** · **Tüm bölge** / **Haritada seç** → **Genel görünüm** / **Sokak ayrıntıları**. Varsa yerel yollar ve etiketler. Büyük bölgeleri indirmek saatler sürebilir. Yeterli alan yok. Daha küçük bir alan seçin veya yer açın.
- Mapbox · Haritayı sürükleyerek taşıyın. Kaydetmek istediğiniz alanı çerçeveye sığdırmak için yakınlaştırın veya uzaklaştırın. Mapbox indirmeleri herkese açık belirtecinizi kullanır ve hesabınızın çevrimdışı kullanım kotasından düşülür. Paylaşılan kaynaklar boyutu etkileyebilir. **Mapbox sınırına ulaşıldı** → **Daha küçük alan seç**
- **Çevrimdışı haritalar** → **Duraklat** / **Devam et** / **Haritayı güncelle** / **Haritayı sil**. **Çevrimdışı hız sınırları** · Bir ülke veya bir ABD eyaleti ekleyin. İndirilen haritalar, comma'nızın konumu etkinken hız sınırlarını otomatik olarak sağlar.
- **Otomatik haritalar** → **Aracınızın yakınında** / **Etkin rota boyunca**. Bu oturumda Canlı Görünüm, araç konumunu kullanarak en fazla altı alan indirir. Yalnızca otomatik haritalar değiştirilir.
- **İndirme tercihleri** → **Yalnızca Wi‑Fi** / **Wi‑Fi veya mobil veri**. **Otomatik haritalar · Aylık mobil veri sınırı** · İki sağlayıcının toplam tahmini. Devam eden aktarımlar ve ağ trafiği kullanımı artırabilir. Sınıra ulaşıldı · Yalnızca Wi-Fi.

## Gizlilik

Stadia Maps anahtarınız ve Mapbox belirteçleriniz bu telefonda, şifreli olarak tutulur ve asla günlüğe yazılmaz veya bir destek paketine konmaz. Rotalar onlarla telefonunuzdan Stadia Maps'e veya Mapbox'a gider; hiçbir şey CommaView'un hesap hizmetine gitmez. Standart arama, comma’nızın yakınında Photon ile arar. **Mapbox** açıkken aramalar Mapbox Search Box’a gider. Mapbox, Search Box için arama metnini ve yakın konumu, ayrıca harita isteklerini alır. **Otopark** ve **Şarj** için kategori ve asıl hedefin koordinatları gönderilir. Sürüş rotası mevcut konum ve önerilen yeri, yürüyüş rotası o yer ve asıl hedefi kullanır. Anahtarınızı temizlemek veya çıkış yapmak onu telefondan kaldırır. comma’ya gönderdiğiniz belirteci ayrıca comma’dan silin.

## Güvenlik

Bir yolculuğu park hâlinde ayarlayın ve sonraki dönüşün ve sesin size yol göstermesine izin verin. Telefondaki navigasyon direksiyonu veya frenleri kontrol etmez. comma’ya hedef gönderirseniz fork dönüşlerden önce yavaşlayabilir. Sürerken CommaView'u kullanmayın: openpilot'un istediği gibi gözünüz yolda, elleriniz direksiyonda olsun.
