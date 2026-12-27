---
title: "CommaView'u bir tablette veya araç ekranında kullanın"
description: "CommaView'un Live View'unu daha büyük bir ekranda çalıştırın: Android multimedya ünitesi, aracın ekranında Android AI box veya tutucudaki bir tablet. Yükleme, ağ, eşleştirme ve düzen."
topic: screens
order: 3
kind: walkthrough
lede: "comma 3X'in ve comma four'un ekranları küçüktür. CommaView, comma'nızın Live View'unu daha büyük bir ekranda gösterir: bir Android multimedya ünitesi, aracın kendi ekranındaki bir Android AI box veya tutucudaki bir telefon ya da tablet. Araç ekranı, comma'nızla eşleştirilmiş kendi CommaView kopyasını çalıştırır."
parked: true
updated: 2026-12-26
needs:
  - title: "Android 8 veya üstü ya da bir iPad"
    text: "Android 8 veya üstü çalıştıran ve uygulama yüklemenize izin veren bir multimedya ünitesi, AI box, telefon veya tablet. Tutucudaki bir iPad veya iPhone da olur."
  - title: "Davetiniz"
    text: "my.commaview.com'da ve uygulamada giriş yapmak için CommaView davetinizin geldiği e-posta adresi."
  - title: "Telefonunuzda CommaView"
    text: "En kolayı: önce comma'nızı telefonunuzdan kurun, sonra araç ekranını eşleştirin. [CommaView'u kurun](/tr/guides/setup)."
howItWorks:
  - title: "comma'nız"
    text: "Live View'u internet üzerinden değil, yerel bir ağ üzerinden gönderir."
    edge: "hotspot veya Wi‑Fi"
  - title: "Araç ekranı"
    text: "comma'nızla eşleştirilmiş kendi CommaView'unu çalıştırır."
steps:
  - id: install
    title: "Ekranınızı seçin"
    body: |
      - **Bir Android multimedya ünitesi.** Android 8 veya üstü çalıştıran sonradan takılan bir multimedya ünitesi: CommaView bir telefondaki gibi yüklenir ve sürerken aracın ekranında çalışır.
      - **Bir Android “AI box”.** Aracın kablolu CarPlay veya Android Auto bağlantı noktasına takılan ve orada kendi Android ekranını çizen küçük bir Android bilgisayar. CommaView telefonunuzda değil, kutuda çalışır. [CommaView'u bir Android AI box'ta çalıştırın](/tr/guides/ai-box) sayfasına bakın.
      - **Tutucudaki bir telefon veya tablet.** Görüşünüzü engellemeyen bir torpido veya havalandırma tutucusunda herhangi bir Android telefon veya tablet, bir iPhone ya da bir iPad. En basit yol ve çoğu kişinin kullandığı.
      - [Live View'u aracınızın tarayıcısında gösterin](/tr/guides/browser-view)

      **Neler çalışmaz ve neden**

      - **Telefonunuzdan CarPlay ve Android Auto.** CommaView bir CarPlay veya Android Auto uygulaması değildir. Bu platformlar telefon uygulamalarının araç hareket ederken video göstermesine izin vermez.
      - **Telefonunuzu araca yansıtma.** Bir telefonun ekranını CarPlay veya Android Auto üzerinden yansıtan adaptörler desteklenmez. Bunun yerine CommaView'u kendisi çalıştıran bir Android AI box veya multimedya ünitesi kullanın.
      - **Google built-in (Android Automotive).** Bu araçlar uygulamaları yalnızca CommaView'un bulunmadığı kendi Play Store'larından yükler.

      [Uygulamayı edinin ve giriş yapın](/tr/guides/setup#step-get-the-app)

      Android için Google Play gerekir. comma’nız zaten kuruluysa oturum açtıktan sonra durun.

      Beta süresince erişim hakkını yenilemek için ara sıra internete ihtiyaç duyar; bu yüzden ona arada bir internetli Wi‑Fi verin.
  - id: network
    title: "comma ile aynı ağa alın"
    body: |
      Live View yerel bir ağ üzerinden doğrudan comma'dan araç ekranına gider. Yalnızca aynı ağda olmaları gerekir; araçta bu genellikle bir hotspot'tur. Araçla birlikte kendiliğinden açılanı seçin: genellikle en zahmetsizidir.
    note: "Araç ekranındaki VPN'i kapatın. Bazı hotspot'lar bağlı cihazları birbirinden ayırır: araç ekranı birinde comma'yı bulamazsa başkasını deneyin. Daha fazlası [Araçta bağlanın](/tr/guides/connect-in-the-car#step-network) sayfasında."
  - id: pair
    title: "comma'nızla eşleştirin"
    body: |
      comma'nız telefonunuzdan zaten CommaView çalıştırıyorsa, araç ekranını yeniden kurmak yerine eşleştirin. Kendi anahtarını alır.

      [Telefonunuzda Başka bir telefon eşleştir'i açın](/tr/guides/another-phone#step-device-settings)

      Kamera yoksa comma’nın IP adresini ve 12 karakterlik **Davet kodu** bilgisini girin. Kısa çizgileri atlayabilirsiniz.
  - id: fit
    title: "Ekranınıza sığdırın"
    body: |
      Geniş bir ekranda CommaView, yanda bir gezinme şeridiyle gösterge paneli düzeninde yerleşir. Ünitenin yazı boyutunu bir bakışta okuyabileceğiniz bir boyutta tutun: CommaView o boyutta sahip olduğu alana göre yerleşir.

      Live View'un kontrolleri sürücü tarafındadır. **Otomatik**'te CommaView comma'nızın bildirdiği tarafı izler; kendiniz ayarlamak için **Ayarlar › Ekran › Sürücü konumu**'nu seçin: **Otomatik**, **Soldan direksiyonlu** veya **Sağdan direksiyonlu**. Kontrolleri her ekranda aynalar.
    tabs:
      - label: "Tablet"
        body: "Varsayılan düzende yer varsa ilk satırda iki widget yan yana görünür. Altlarında derece kürsüsü tüm genişliği kaplar."
      - label: "Multimedya ünitesi"
        body: "Yer varsa ana ekranda haftalık toplamların altında her gün katettiğiniz mesafeyi görürsünüz."
        screen: car-home
        pins:
          - target: home-tab
            text: "**Ana sayfa**"
          - target: open-live-view
            text: "**Live View'u aç**."
      - label: "Bir AI box üzerinden"
        body: |
          [Uygulamayı aracın kestiği kenarlardan içeri alın](/tr/guides/ai-box#step-edges)
  - id: live-view
    title: "Live View'u açın ve oynadığını kontrol edin"
    body: |
      Araç açıkken **Live View'u aç**'a dokunun. Kontrolleri yolun yanında, sürücü tarafında bir şeritte durur; kısa bir ekranda kompakt olur.
    tabs:
      - label: "Tablet"
        body: "**Ayrıntılar** videonun yanında bir panelde açılır."
        screen: tablet-live-view
        pins:
          - target: details-pane
            text: "Ayrıntılar, videonun yanında."
          - target: record-button
            text: "**Kayıt**."
          - target: go-live-button
            text: "**Yayına başla**."
      - label: "Multimedya ünitesi"
        body: "Şerit Kayıt'ı, sürüş ekranı anahtarını, Sürücü kamerası'nı, Ayrıntılar'ı ve Çık'ı tutar."
        screen: car-live-view
        pins:
          - target: record-button
            text: "**Kayıt**."
          - target: onroad-screen-button
            text: "Sürüş ekranı anahtarı."
          - target: driver-cam-button
            text: "**Sürücü kamerası**."
          - target: details
            text: "Sürücü kamerası'nın altında **Ayrıntılar**."
          - target: exit
            text: "**Çık**."
  - id: auto
    title: "Kendiliğinden açılmasına izin verin"
    body: |
      **Ayarlar › Ekran**'da, **Live View açılıyor** altında:

      - [Bağlanınca Live View'u aç](/tr/guides/live-view#step-auto), araç açıkken comma'nız bağlandığında Live View'u kendiliğinden açar.
      - **Bu cihaz başladığında CommaView'u aç**, araçla birlikte yeniden başlayan bir multimedya ünitesi için. Bunun yerine uyuyan birinin başlatılacak uygulamalar için kendi listesi olabilir.
      - **Bluetooth bağlandığında CommaView'u aç**: seçtiğiniz cihaz bağlandığında; aracınız veya bir multimedya ünitesinde telefonunuz.

      **Diğer uygulamaların üzerinde göster** izni verildiğinde CommaView kendiliğinden açılır. Aksi hâlde bir bildirim açmayı önerir.

      Son ikisi yalnızca Android'dedir: iOS bir uygulamanın kendiliğinden açılmasına izin vermez. Bir iPad veya iPhone'da onların yerinde **Live View'u Kestirmeler ile aç** ve **Bağlanınca bildir** bulunur.
    screen: settings-display-opening-live-view
    pins:
      - target: opening-live-view
        text: "Bu cihaz başladığında CommaView'u aç · Bluetooth bağlandığında CommaView'u aç"
check: "Araç açıkken araç ekranı Live View'u açar, akış etiketi **Canlı** der ve her kontrol ekranın kenarlarının içindedir."
fixes:
  - q: "Aynı comma ile bir araç ekranı ve telefonumu kullanabilir miyim?"
    a: "Evet: her birini comma ile eşleştirin. Live View aynı anda birinde açıktır; bu yüzden önce diğerinde Live View'dan çıkın. Live View **Live View başka bir cihazda açık** der ve diğerinde Ana sayfa'ya döndüğünüzde kendiliğinden başlar."
  - q: "Araç ekranı comma'yı bulamıyor"
    a: "[comma’nın IP adresini bulun](/tr/guides/comma-not-found#step-address)"
  - q: "Bir çalışma ortamı güncellemesinden sonra araç ekranına video gelmiyor"
    a: "[Önce CommaView'u güncelleyin](/tr/guides/update-runtime#step-app-first) · Ek süre sadece önceden eşleştirilmiş cihazlar için geçerlidir ve erken sona erebilir. [Eski bir CommaView kullanan telefonlar](/tr/guides/another-phone#eski-bir-commaview-kullanan-telefonlar)"
related: [ai-box, browser-view, another-phone, connect-in-the-car]
---

## Test edilen donanım

CommaView ekibinin sürüş yaptığı araç ekranları. CommaView Android 8 veya üstü olan her cihazda çalışmalı, ama kontrol ettiklerimiz bunlar:

| Cihaz | Tür | Ne kontrol ettik |
| --- | --- | --- |
| **Doro multimedya ünitesi** (Qualcomm QCM6125, Android 13, 1280 × 720) | Multimedya ünitesi | Şehir sürüşlerinde Live View (Ekim 2026). |
| **Dasaita 10.2″ multimedya ünitesi** (1280 × 720, 2013–2018 model bir Toyota RAV4'te; [daha fazlası](/blog/android-head-unit-commaview)) | Multimedya ünitesi | Sürerken Live View; park hâlinde kayıt yüklemeleri. |

**Test etmemize yardım edin.** Her araç ekranı farklıdır. CommaView'u bir multimedya ünitesinde veya kutuda çalıştırıyorsanız [nasıl gittiğini bize anlatın](#araç-ekranınızı-bize-anlatın), kontrol ettikten sonra buraya ekleyelim.

## Araç ekranınızı bize anlatın

Raporun modelini ve ekran boyutunu taşıması için araç ekranının kendisinden gönderin:

1. Multimedya ünitesindeki veya kutudaki CommaView'da **Ayarlar › Destek ve tanılama**'yı açın ve **Sorun bildirin veya fikir gönderin**'e dokunun.
2. **Fikir**'i seçin, ardından **Bu cihazdaki tanılama verileri**'ni açın (bir fikirde kapalıdır): markasını, modelini ve ekran boyutunu bize söyler.
3. Notta aracınızı, multimedya ünitesini veya kutuyu (marka ve model), nasıl bağlandığını (kimin hotspot'u veya Wi‑Fi) ve neyin çalışıp neyin çalışmadığını yazın. Ardından **Gönder**'e dokunun.

Gönderdiklerinizi ve yanıtlarımızı [my.commaview.com](https://my.commaview.com/feedback) adresinde Your feedback altında bulursunuz. Henüz beta'da değil misiniz veya uygulama başlamıyor mu? [CommaView Discord](https://discord.gg/UuMhz9K8ft)'unda bize söyleyin.

## Güvenlik

- Yüklemeyi, eşleştirmeyi ve düzeni park hâlinde yapın. Sürmeden önce Live View'un oynadığını kontrol edin.
- Sürerken CommaView'u kullanmayın. openpilot'un istediği gibi gözünüz yolda, elleriniz direksiyonda olsun.
- comma'nızın kendi uyarıları ve aracınızın göstergeleri önce gelir. CommaView yalnızca comma'nın gördüğünü gösterir.
- Bir telefonu veya tableti görüşünüzü ya da bir hava yastığını engellemeyecek bir yere takın ve araçlardaki ekranlarla ilgili yerel kurallara uyun.
