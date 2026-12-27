---
title: "Live View'u aracınızın tarayıcısında gösterin"
description: "Browser View · Telefonunuz Live View görüntüsünü yerel Wi-Fi üzerinden aracın uyumlu tarayıcısına gönderir. Araca kurulum gerekmez."
topic: screens
order: 2
kind: walkthrough
lede: "Telefonunuz Live View görüntüsünü yerel Wi-Fi üzerinden aracın uyumlu tarayıcısına gönderir. Araca kurulum gerekmez."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View çalışıyor"
    text: "Android telefonunuzda, iPhone'unuzda veya iPad'inizde, comma'nızla eşleştirilmiş CommaView. Henüz değil mi? [CommaView'u kurun](/tr/guides/setup)."
  - title: "Araçta bir tarayıcı"
    text: "Bir Tesla, web tarayıcısı olan başka bir araç veya araçtaki bir tablet ya da dizüstü bilgisayar."
  - title: "Tek bir ağ"
    text: "Araç ve comma'nız telefonunuzun hotspot'unda veya üçünün paylaştığı herhangi bir ağda."
howItWorks:
  - title: "comma'nız"
    text: "Live View'u her zamanki gibi telefonunuza gönderir."
  - title: "Telefonunuz"
    text: "Görüntüyü sekiz haneli bir kodun arkasında bir web sayfası olarak sunar."
    edge: "hotspot"
  - title: "Aracın tarayıcısı"
    text: "Sayfayı açar: saniyede 20 kare, 720p veya 1080p, en fazla dört tarayıcı."
steps:
  - id: hotspot
    title: "Tek bir ağ"
    body: |
      Aracın Wi-Fi ayarlarında telefon ve comma ile aynı ağa bağlı olduğunu doğrulayın. [Araçta ev Wi‑Fi'ı olmadan bağlanın](/tr/guides/connect-in-the-car#step-network)
  - id: start
    title: "Browser View'u Live View'un Ayrıntılar'ından başlatın"
    body: |
      [Live View](/tr/guides/live-view#step-details) → **Ayrıntılar** → **Browser View**

      **Ayrıntılar** bölümünde **Browser View** satırına dokunun. Açılan paneldeki kartı okuyup alttaki **Başlat** düğmesine dokunun.
    screen: live-view-browser-view
  - id: vpn
    title: "Kısa bağlantıyı bekleyin"
    body: |
      Telefonun yerel HTTPS sertifikasını ayarlamasını bekleyin. Doğrudan adresleri ve bağlantı durumunu görmek için **Ayrıntılar** bölümünü açın.
    screen: live-view-browser-view-on
  - id: open
    title: "Kısa bağlantıyı aracın tarayıcısına yazın"
    body: |
      Kart, sekiz haneli kodunuzla kısa bir bağlantı gösterir; örneğin `commaview.app/48291374`. Bunu aracın tarayıcısına yazın ve **Aç**'a dokunun. Araç çevrimiçiyken ve CommaView'a giriş yapılmışken sayfa telefonunuzu bulur ve Live View'u güvenli bir bağlantı üzerinden açar.
    warn: "**Araçta internet yok mu?** Kısa bağlantının internete ihtiyacı var. Bunun yerine telefonun kendi adresini kullanın: [Araçta internet yok](#araçta-internet-yok) bölümüne bakın."
    screen: live-view-browser-view-row
  - id: bookmark
    title: "Sayfayı yer imlerine ekleyin"
    body: |
      Sayfanın adresi aynı kalır; bu yüzden bir dahaki sefere, araç çevrimiçiyken, kısa bağlantıyı yazmak yerine yer imini açın. Yeni kod eski yer imini geçersiz kılar.
check: "Görüntünün hareket ettiğini doğrulayın. **Ayrıntılar** bölümünde tarayıcı sayısını ve kare hızını kontrol edin. `Chrome · H.264 over HTTPS via the LAN name · 20 fps`. **Durdur**, Browser View'u sonlandırır."
fixes:
  - q: "“Aracın tarayıcısı bekleniyor” ve hiçbir şey açılmıyor"
    a: "Aracın Wi-Fi ayarlarında telefon ve comma ile aynı ağa bağlı olduğunu doğrulayın. [Araçta ev Wi‑Fi'ı olmadan bağlanın](/tr/guides/connect-in-the-car#step-network)"
  - q: "“Hotspot'u bu telefonda açıp aracı ona bağlayın”"
    a: "Telefon ne Wi‑Fi'da ne de aracın paylaşabileceği bir hotspot'ta. Biri açıldıktan sonra 5 saniye içinde adres görünür."
  - q: "Geçemediğiniz bir uyarı"
    a: "Araç çevrimiçiyken kısa bağlantıyı veya temel görüntüyü kullanın ([Araçta internet yok](#araçta-internet-yok))."
  - q: "Görüntü D konumunda duruyor"
    a: "Araç görüntüyü durdurabilir (`0 fps · hidden`). Rapora araç modelini ve yazılım sürümünü ekleyin. [Destek paketi gönderin](/tr/guides/support-bundle#step-keep-diagnostics)"
related: [car-screens, ai-box, go-live]
blogPost: commaview-0-0-166-languages-browser-view
---

## Araçta internet yok

**Browser View** → **Ayrıntılar**

Yalnızca telefondaki adresleri kullanın. HTTPS sertifika uyarısı gösterebilir. HTTP şifreleme olmadan temel görüntü sunar. Yalnızca güvenilir ağlarda kullanın.

## Karttaki seçenekler

- **Browser View görüntüsü: 720p veya 1080p.** 1080p daha keskindir ve telefondan ve hotspot'tan daha fazlasını alır. Siz seçene kadar 720p.
- **Live View ile başlat.** Browser View, Live View her açıldığında başlar. Durdurursanız Live View yeniden açılana kadar durur.
- **Yeni kod.** Yeni bir sekiz haneli kod oluşturur; böylece başkasının gördüğü bir adres çalışmaz. Yeni adresi araçta açın.
- **Araçtaki kontroller.** Sağ alttaki menüyü sürükleyin. Fit tüm görüntüyü gösterir, Fill kenarları kesebilir. Kontrolleri gizleyin veya geri getirin ve varsa tam ekranı kullanın. Kontroller açıkken bir anı kaydetmek için görüntüye iki kez dokunun. [Live View'dan bir sürüşü kaydedin](/tr/guides/record#step-recording)
- **Sürücü kamerası**, Live View'un **Sürücü kamerası** açıkken araçta da görünür.

## Çalışırken

- **Android'de Browser View, telefon kilitliyken** veya başka bir uygulamadayken devam eder. Bildirimi “Live View, Browser View'da gösteriliyor” der ve **Durdur**'u onu sonlandırır.
- **iPhone ve iPad'de Browser View, CommaView ekrandayken çalışır.** Telefon kilitliyken veya başka bir uygulamadayken de sürmesi için Ayarlar › Canlı yayın'da **Ekran kapalıyken çalışmaya devam et**'i açın: CommaView, Browser View çalışırken telefonun konumunu kullanır.
- **Live View'dan çıkmak onu sonlandırır**; canlı yayını ve canlı kopyaları sonlandırdığı gibi.
- Browser View sessizdir. Yeni yayın veya canlı kopya için seçtiğiniz [mikrofon](/tr/guides/go-live#step-choices) kullanılabilir. [Ses yoksa](/tr/guides/go-live#fixes) Browser View açıkken o yayını veya kopyayı sesli olarak yeniden başlatın.

## Gizlilik ve güvenlik

- Görüntü yalnızca telefonunuzun hotspot'unda veya Wi‑Fi'ında kodu olan tarayıcılara gider. Asla mobil veri üzerinden ve asla CommaView'un sunucuları üzerinden değil.
- Bir cihazdan bir dakikada on yanlış kod, onu bir dakikalığına dışarıda bırakır; zaten izleyen bir cihaz devam eder.
- Browser View çalışırken telefonunuz, kısa bağlantının telefonunuzu bulabilmesi için CommaView'un hesap hizmetine kodunu, portlarını ve hotspot'un veya Wi‑Fi'ın özel adresini gönderir. Kodu olan herkes bunları ve telefonunuzun `commaview.app` adını, Browser View çalışırken ve beklenmedik şekilde durduktan sonra en fazla 2 saat boyunca görebilir; hiçbiri telefonunuzun hotspot'u veya Wi‑Fi'ı olmadan bir şey açmaz. Browser View'un son çalışmasından 30 gün sonra silinirler. Telefonunuzun `commaview.app` adı ve son sertifikasının tarihi hesabınız durdukça kalır. Sertifikalar herkese açıktır, bu yüzden o ad Certificate Transparency günlüklerinde kalır; sizin, aracınız veya comma'nız hakkında hiçbir şey söylemez. Ayrıntılar [gizlilik politikasında](/privacy).

## Sorular

**Bir AI box'a veya yeni bir multimedya ünitesine ihtiyacım var mı?** Hayır. Browser View aracınızda zaten olan tarayıcıyı kullanır. Aracınızda bunun yerine CarPlay veya Android Auto varsa bir [Android AI box](/blog/android-ai-box-commaview), CommaView'u aracın kendi ekranında çalıştırabilir. [CommaView'u bir Android AI box'ta çalıştırın](/tr/guides/ai-box)

**Mobil verimi kullanır mı?** Görüntü kullanmaz: telefondan araca hotspot üzerinden gider. Kısa bağlantının sayfası ve aracın hotspot'u kendi kullanımı kullanır.

## Güvenlik

Browser View'u park hâlinde kurun, sonra kendi hâline bırakın. Sürerken CommaView'u kullanmayın: openpilot'un istediği gibi gözünüz yolda, elleriniz direksiyonda olsun. comma'nızın kendi uyarıları ve aracınızın göstergeleri önce gelir. CommaView yalnızca comma'nın gördüğünü gösterir.
