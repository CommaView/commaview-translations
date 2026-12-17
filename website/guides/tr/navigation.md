---
title: "CommaView ile yol tarifi alın"
description: "Kendi Stadia Maps veya Mapbox anahtarınızla rota alın, Live View'da sonraki dönüşü, sesli komutları ve şeritteki okları izleyin, yeri comma'nızın kendi navigasyonuna gönderin."
topic: navigation
order: 1
kind: walkthrough
lede: "**Navigasyon**, Live View'da sizi bir yere yönlendirir. Ana sayfa'da **Nereye?** ile arayın veya Google Maps ya da Apple Maps'ten paylaşın, bir rota seçin ve **Başlat**'a dokunun. Ardından sonraki dönüşü, kendi dilinizdeki sesli komutları ve CommaView'un şeridinize çizdiği okları izleyin; harita videonun yanında veya köşesinde durur. Rotalar, telefonunuzda şifreli kalan kendi anahtarınızla Stadia Maps'ten veya canlı trafikli Mapbox'tan gelir. **comma'ya gönder** yeri fork'unuzun kendi navigasyonuna verir. Yönlendirme yalnızca gösterim içindir ve aracı asla kontrol etmez."
appVersion: "0.0.167"
parked: true
updated: 2026-12-13
needs:
  - title: "Giriş yapılmış"
    text: "CommaView 0.0.167 veya üstü, beta hesabınızla giriş yapılmış. Çıkış yapılmışken navigasyon sunulmaz."
  - title: "Bir Stadia Maps anahtarı veya Mapbox belirteci"
    text: "Kendi Stadia Maps veya Mapbox hesabınızdan. Rotalar hesabınız ve koşulları altında istenir. Mapbox'ın ücretsiz katmanı ayda yaklaşık 100.000 rotayı karşılar."
  - title: "Araç konumu açık"
    text: "Yönlendirme comma'nızın GPS'ini izler. Ana sayfa'da comma'nız için **Araç konumu**'nu açın."
  - title: "Telefonunuzda internet"
    text: "Aramalar ve rotalar için. comma'nın Wi‑Fi'ında internet yoksa mobil veri üzerinden gider."
howItWorks:
  - title: "Nereye?"
    text: "Standart arama, comma’nızın yakınında Photon ile arar. **Mapbox navigasyonu** açıkken aramalar Mapbox Search Box’a gider."
    edge: "anahtarınız"
  - title: "Stadia Maps veya Mapbox"
    text: "Telefonunuzun anahtarınızla istediği rotaları planlar: Mapbox'ınkiler canlı trafikle. Hiçbir şey CommaView üzerinden geçmez."
  - title: "Live View"
    text: "comma'nızın konumundan sizi yönlendirir: sonraki dönüş, şeridinizdeki oklar, harita ve sesli komutlar."
steps:
  - id: open
    title: "Haritalar ve navigasyon'u açın"
    body: |
      **Ayarlar**'a, ardından **Haritalar ve navigasyon**'a dokunun. Giriş yapılmışken eskiden Çevrimdışı haritaların bulunduğu satırdır.
    screen: support-settings
    pins:
      - target: maps-row
        text: "**Haritalar ve navigasyon**."
  - id: get-key
    title: "Stadia Maps'i veya Mapbox'ı seçin ve bir anahtar alın"
    body: |
      Kendi Stadia Maps anahtarınızı veya Mapbox belirtecinizi kullanın. **Mapbox navigasyonu** görünüyorsa Mapbox kurulumuna buradan başlayın. Aksi halde **Rotalar** altında **Mapbox** seçeneğini seçin.
    tabs:
      - label: "Stadia Maps"
        body: |
          **Stadia Maps anahtarınız** altında **API anahtarı** **Eklenmedi** der. **Stadia Maps'ten anahtar alın**'a dokunun: Stadia'nın kayıt sayfasını tarayıcınızda açar. Kaydolun, ardından API anahtarınızı Stadia Maps panelinizden kopyalayın.
        screen: settings-maps-navigation
        pins:
          - target: own-key-panel
            text: "**Stadia Maps anahtarınız**: “Rotalar kendi Stadia Maps anahtarınızı gerektirir…”"
          - target: get-key
            text: "**Stadia Maps'ten anahtar alın**, Stadia'nın kayıt sayfasını açar."
          - target: add-key
            text: "Anahtarınızı kopyaladıktan sonra **Ekle**."
        note: "Stadia'nın sitesi gösterilmiyor: onlara ait. Paneli anahtarınızın kullanımını, planını ve sınırlarını gösterir."
      - label: "Mapbox"
        body: |
          account.mapbox.com adresinden genel bir belirteç kopyalayın. **Genel belirteç (pk.)** buradaki rotalar ve comma'nızdaki openpilot ve carrot navigasyonu içindir. İsteğe bağlı gizli belirteç (sk.) yalnızca comma’nızdaki StarPilot navigasyonu için gerekir. Kapsamlarında Directions olmalıdır.
        screen: settings-maps-navigation-mapbox
        pins:
          - target: get-token
            text: "**Mapbox belirteci alın**"
        note: "**Mapbox hesabınız**, belirteçler, kullanım ve faturalandırma için account.mapbox.com'u açar."
  - id: add-key
    title: "Yapıştırın, ardından Denetle ve kaydet"
    body: |
      CommaView'a dönüp **Ekle**'ye dokunun. Anahtarınızı alana koymak için **Yapıştır**'a, ardından **Denetle ve kaydet**'e dokunun. CommaView, anahtarı denetlemek için sabit iki nokta arasında, size ait hiçbir şey içermeyen kısa bir rota ister. Kabul edildiğinde maskeli görünür, örneğin **•••• e1f0**.
    tabs:
      - label: "Stadia Maps"
        body: |
          **Stadia Maps ile denetleniyor…**, ardından **API anahtarı** anahtarınızı maskeli gösterir.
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
          **Mapbox navigasyonu** yanında veya **Mapbox belirteçleri** / **Genel belirteç (pk.)** yanında **Ekle** düğmesine dokunun. Genel belirteç için **Yapıştır**, ardından **Denetle ve kaydet** düğmesine dokunun. Bu özelliği açtığınızda aramalarınız, yaklaşık konumunuz, rotalarınız ve harita istekleriniz hesabınız üzerinden Mapbox’a gönderilir. Anahtar görünüyorsa ve kabul ediyorsanız kaydettikten sonra **Mapbox navigasyonu** seçeneğini açın.
        screen: mapbox-token-dialog
        pins:
          - target: token-field
            text: "**Genel belirteç (pk.)**"
          - target: paste
            text: "**Yapıştır**"
          - target: check-and-save
            text: "**Denetle ve kaydet**"
    note: "Anahtarlarınız asla bir destek paketinde veya çökme raporunda yer almaz ve asla CommaView'a gitmez."
  - id: where-to
    title: "Ana sayfa'da Nereye?'ye dokunun"
    body: |
      Park hâlinde, Ana sayfa'da comma'nızın kartının altındaki **Nereye?**'ye dokunun. Bir yer veya adres yazın ya da uygulamanın dilinde söylemek için mikrofona dokunun: “beni işe götür” çalışır, “take me to work” de. Kaydettikten sonra **Ev** ve **İş** kartta tek dokunuş uzaklıktadır.

      Google Maps'te veya Apple Maps'te zaten buldunuz mu? Paylaşın ve **CommaView ile yol tarifi**'ni (iPhone ve iPad'de **CommaView**) seçin: rota önizlemesi Ana sayfa'da açılır.
    screen: home-where-to
    clip: navigation-search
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

      Sonuçları haritada görmek ve **Şu an açık** filtresini kullanmak için **Mapbox navigasyonu** seçeneğini açın. Yalnızca arama sözcükleriniz kaydedilir. Her seferinde bir sonuç seçin. Bu sonuçlar comma’ya gönderilemez.
    screen: navigation-search
    pins:
      - target: search-field
        text: "**Yer veya adres arayın**."
      - target: first-result
        text: "comma'nızdan adresi ve mesafesiyle bir sonuç."
    note: "Araç hareket ederken yazma kapalıdır: “Araç hareket ederken yazma kapalıdır. Sesi veya kayıtlı bir yeri kullanın.”"
  - id: start
    title: "Bir rota seçin ve Başlat'a dokunun"
    body: |
      Rota önizlemesi rotayı bir haritada, süreyi, mesafeyi ve ne zaman varacağınızı gösterir. Her rotanın bir etiketi vardır: **En hızlı**, **Rota 2** ve benzeri. **Başlat**'a dokunun: yönlendirme başlar ve Live View açılır.

      Standart aramada **Ev olarak kaydet** ve **İş olarak kaydet**, yeri Ana sayfa'da tek dokunuşla kullanmak için saklar. Mapbox sonuçlarında bu düğmeler yalnızca arama sözcüklerini kaydeder. Bir sonraki sefer yeniden bir sonuç seçin.
    screen: navigation-route-preview
    pins:
      - target: routes
        text: "Rotalar: **En hızlı**, **Rota 2**…"
      - target: start
        text: "**Başlat**."
      - target: save-home
        text: "**Ev olarak kaydet** ve yanında **İş olarak kaydet**."
  - id: follow
    title: "Live View'da izleyin"
    body: |
      Haritanın üstünde sonraki dönüşün oku, mesafesi ve sokak adı görünür. Altta yuvarlak hoparlör ve **Yolculuğu bitir** düğmelerinin yanında varış saati, kalan süre ve mesafe yer alır. Küçük panellerde dönüş tek satırdadır ve kalan mesafe gösterilmez. Her dönüşten yaklaşık 20 saniye önce bir sesli komut, hemen öncesinde bir tane daha ve vardığınızda bir tane gelir; uygulamanın dilinde ve sizin mesafe birimlerinizle.

      Mavi rotanın tamamını görmek için standart haritaya dokunun. Hedef görünür alandaysa bir iğneyle işaretlenir. Mavi çerçeveli aracı tekrar izlemek için **Ortala** düğmesine dokunun veya on saniye bekleyin.

      Mapbox’ta kehribar renkli kesimler trafiğin yavaşladığı yerleri gösterir. Trafik ayrıntıları ve son tahmin için gecikmeye dokunun. Veri yoksa yolun açık olduğundan emin olamazsınız.

      Hedefe yaklaşırken **Otopark** veya **Şarj** düğmesine dokunarak haritada numaralı yerleri görün. Her arama Mapbox hesabınızdan en fazla yedi istek kullanabilir. Her yere sürüş süresini ve oradan asıl hedefe yürüyüş mesafesini karşılaştırın. Kuş uçuşu mesafe ayrıca belirtilir. Müsaitliği ve soket uyumluluğunu kendiniz kontrol edin.

      Bir yer seçip **Rota: …** ile onaylayarak uygulamadaki sürüş hedefini değiştirin. **Park ettikten sonra** asıl hedefi gösterir. Yönlendirme sırasında **Geri al** ile asıl hedefe dönebilirsiniz. Uygulama geçici yeri kaydetmez veya comma’nıza göndermez.

      CommaView'un kendi sürüş ekranında rota doğrudan yola çizilir: şeridinize ve dönüşün çıkışına şerit okları, harita da videonun köşesine harmanlanmış olarak.

      Bir dönüşü kaçırırsanız birkaç saniye içinde yeni bir rota gelir. Yolculuk, vardıktan ve aracı kapattıktan sonra kendiliğinden biter.
    tabs:
      - label: "CommaView'un ekranı"
        body: |
          **Sürüş ekranı** CommaView'un kendi ekranındayken oklar yolu şeridinizde ve çıkışta gösterir; **Live View haritası** **Köşede** olduğunda harita videonun köşesinde durur ve yol tam genişlikte kalır.
        screen: car-live-view-navigation-corner
        pins:
          - target: chevrons
            text: "Şeridinizde ve dönüşün çıkışında oklar."
          - target: map-corner
            text: "Videonun köşesine harmanlanmış harita."
          - target: turn-card
            text: "Dönüş kartı."
      - label: "Telefon"
        body: |
          Dikey konumda harita videonun altında, sonraki dönüş haritanın üzerinde görünür.
        screen: phone-live-view-navigation
        pins:
          - target: turn-card
            text: "Sonraki dönüş."
          - target: end
            text: "**Yolculuğu bitir**"
          - target: mute
            text: "**Yönlendirme sesini kapat**."
          - target: map-button
            text: "**Harita**, yolculuk için haritayı gizler ve geri getirir."
      - label: "Araç ekranı"
        body: |
          Araç ekranında yer varsa harita videonun yanında ayrı bir panelde, sonraki dönüş de haritanın üzerinde görünür. Yer olmadığında CommaView'un ekranı haritayı videonun köşesine harmanlar. Panelin genişliğini değiştirmek için ayırıcıyı sürükleyin.
        screen: car-live-view-navigation
        pins:
          - target: turn-card
            text: "Sonraki dönüş."
          - target: divider
            text: "Haritanın genişliğini değiştirmek için ayırıcı."
          - target: map-button
            text: "**Harita**."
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
check: "**Haritalar ve navigasyon**'da anahtarınız maskeli görünür ve rota önizlemesi **Rota: Stadia Maps** veya **Mapbox ile rota**, ardından **Yönlendirme yalnızca gösterim içindir ve aracı asla kontrol etmez.** der."
fixes:
  - q: "“Rota almak için kendi Stadia Maps veya Mapbox anahtarınızı ekleyin: Ayarlar › Haritalar ve navigasyon.”"
    a: "Henüz bir anahtar saklanmadı. Rota önizlemesinde **Anahtarınızı ekleyin**'e dokunun veya [2. ve 3. adımları](#step-get-key) izleyin. Nereye?, arama ve yerler anahtarsız çalışır."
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
    a: "Bu telefonu comma'nızla aynı ağa bağlayın, ardından **Yeniden dene**'ye dokunun."
  - q: "“openpilot'un navigasyonu (alfa) comma'nızda kapalı.”"
    a: "Park hâlinde **Navigasyonu (alfa) aç**'a dokunun. Her başlangıçta onu kapatan sürüm yapılarında henüz açık tutulamaz."
related: [live-view, car-screens, overlays]
---

## Live View'da harita

**Ayarlar › Haritalar ve navigasyon › Live View haritası** nereye gideceğini seçer:

- **Yerleşim**: **Otomatik** (yer varsa videonun yanında, yoksa köşede), **Videonun yanında** veya **Köşede**. comma 3X, comma four, StarPilot ve Surround ekranları haritayı her zaman videonun yanında gösterir.
- **Videonun yanındaki genişlik**, Live View'da ayırıcıyı sürükleyerek ayarlanır. **Sıfırla** geri getirir.
- **Köşede**, CommaView'un kendi sürüş ekranında haritayı şeridinizdeki okların yanında, videonun köşesine harmanlar.
- **Harita teması**: **Uygulamayla aynı** (varsayılan: CommaView açıkken açık, koyuyken koyu), **Otomatik** (comma'nızın bulunduğu yerde gün doğumundan gün batımına kadar açık), **Telefonla aynı**, **Açık** veya **Koyu**. Her haritaya uygulanır: Live View'unki, Ana sayfa'daki konum kartı, **Araç konumu** ve rota önizlemesi.

## Sesli yönlendirme ve yerleriniz

- **Sesli yönlendirme**, komutları kapatıp açar. Haritanın yanındaki hoparlör **Yönlendirme sesini kapat** aynı ayardır.
- **Kendi dilinizde**: sonraki dönüş ve ses uygulamanın dilini izler; Almanca, İspanyolca, Fransızca, Japonca, Korece, Portekizce, Türkçe, Ukraynaca veya Basitleştirilmiş Çince. Rota hizmetlerinde henüz Tayca ve Geleneksel Çince yok, bu yüzden bu dillerde yönlendirme İngilizce kalır. Dil için metin okuma sesi olmayan bir telefon İngilizce sesiyle konuşur; sayfa nasıl ekleneceğini söyler.
- **Yerleriniz**: **Ev** ve **İş** ile **Son yerler**, bu telefonda tutulur. **Temizle** son yerleri kaldırır.

## Başka bir uygulamadan bir yer

Google Maps'te veya Apple Maps'te bir yeri paylaşın ve **CommaView ile yol tarifi**'ni (iPhone ve iPad'de **CommaView**) seçin. Rota önizlemesi Ana sayfa'da, comma'nızın kartında açılır; konumu olmayan bir adres, Arama'yı adres yazılmış olarak açar. Kısa bağlantılar (maps.app.goo.gl) önce yere kadar izlenir.

## Mapbox

**Mapbox navigasyonu**, kendi Mapbox hesabınızla canlı trafikli rotalar planlar. Belirteçleriniz telefonunuzda şifreli tutulur ve yalnızca Mapbox'a ve kendi comma'nızın navigasyonuna gider, asla CommaView'a gitmez. Kullanımları Mapbox'ın koşulları altında Mapbox hesabınızdan sayılır. **Temizle** iki belirteci de telefondan siler. comma'nıza gönderdiğiniz bir belirteç, siz comma'dan silene kadar orada kalır.

## Gizlilik

Stadia Maps anahtarınız ve Mapbox belirteçleriniz bu telefonda, şifreli olarak tutulur ve asla günlüğe yazılmaz veya bir destek paketine konmaz. Rotalar onlarla telefonunuzdan Stadia Maps'e veya Mapbox'a gider; hiçbir şey CommaView'un hesap hizmetine gitmez. Standart arama, comma’nızın yakınında Photon ile arar. **Mapbox navigasyonu** açıkken aramalar Mapbox Search Box’a gider. Mapbox, Search Box için arama metnini ve yakın konumu, ayrıca harita isteklerini alır. **Otopark** ve **Şarj** için kategori ve asıl hedefin koordinatları gönderilir. Sürüş rotası mevcut konum ve önerilen yeri, yürüyüş rotası o yer ve asıl hedefi kullanır. Anahtarınızı temizlemek veya çıkış yapmak onu telefondan kaldırır.

## Güvenlik

Bir yolculuğu park hâlinde ayarlayın ve sonraki dönüşün ve sesin size yol göstermesine izin verin. Telefondaki navigasyon direksiyonu veya frenleri kontrol etmez. comma’ya hedef gönderirseniz fork dönüşlerden önce yavaşlayabilir. Sürerken CommaView'u kullanmayın: openpilot'un istediği gibi gözünüz yolda, elleriniz direksiyonda olsun.
