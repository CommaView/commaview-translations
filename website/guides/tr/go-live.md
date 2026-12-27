---
title: "YouTube, X, Twitch, Kick, Facebook'ta veya başka bir sunucuda yayına başlayın"
description: "Live View'un gösterdiğini, yolu ve sürüş ekranını, YouTube, X, Twitch, Kick, Facebook'a veya herhangi bir RTMP sunucusuna 720p ya da 1080p yayınlayın."
topic: screens
order: 5
kind: walkthrough
lede: "**Yayına başla**, Live View'un gösterdiğini, yolu ve sürüş ekranını, telefonunuzdan YouTube, X, Twitch, Kick, Facebook'a veya herhangi bir RTMP sunucusuna 720p ya da 1080p olarak yayınlar. Ayarlar'da bir kez kurun, ardından Live View'dan başlatın."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View çalışıyor"
    text: "Android telefonunuzda, iPhone'unuzda veya iPad'inizde, comma'nızla eşleştirilmiş CommaView. Henüz değil mi? [CommaView'u kurun](/tr/guides/setup)."
  - title: "Yayın yapılacak bir yer"
    text: "YouTube ile giriş yapın veya YouTube, X, Twitch, Kick, Facebook ya da başka bir RTMP sunucusundan yayın anahtarı alın."
  - title: "Telefonda internet"
    text: "comma'nın Wi‑Fi'ında internet yoksa yayın telefonunuzun mobil verisini kullanır: 720p'de saatte yaklaşık 1,4 GB."
howItWorks:
  - title: "comma'nız"
    text: "Live View'u her zamanki gibi telefonunuza gönderir."
  - title: "Telefonunuz"
    text: "Live View'un çizdiğini yayınlar: saniyede 20 kare, 720p veya 1080p."
    edge: "internet"
  - title: "YouTube, X, Twitch, Kick, Facebook veya sunucunuz"
    text: "İzlemesine izin verdiğiniz kişilere gösterir."
steps:
  - id: settings
    title: "Ayarlar › Canlı yayın'ı açın"
    body: |
      **Ayarlar**'ı açın ve **Canlı yayın**'a dokunun. Kurana kadar satırı **Kur** der.
    screen: settings-streaming-row
    pins:
      - target: live-streaming-row
        text: "**Canlı yayın**."
  - id: destination
    title: "Nereye yayın yapacağınızı seçin"
    tabs:
      - label: "YouTube ile giriş yap"
        body: |
          **YouTube ile giriş yap**'a dokunun. Google'ın giriş sayfası tarayıcınızda açılır; orada hesabı ve kanalı seçersiniz. Giriş yaptıktan sonra Yayına başla her yayını kanalınızda oluşturur ve YouTube onu kendiliğinden başlatır: yayın anahtarı yok, YouTube Studio'da basılacak bir şey yok. Ardından **Yayın hedefi** kartı kanalınızı **Giriş yapıldı** olarak gösterir.
        screen: settings-live-streaming
        pins:
          - target: destination-row
            text: "YouTube ile giriş yap"
        note: "Google'ın kendi giriş sayfaları gösterilmiyor."
      - label: "Bir yayın anahtarı veya sunucu"
        body: |
          **Yayın anahtarı kullan**'a (veya **Yayın hedefini kur**'a) dokunun, **Platform** olarak **YouTube**, **X**, **Twitch**, **Kick**, **Facebook** ya da **Diğer sunucu**'yu seçin ve yayın anahtarını yapıştırın. YouTube için: YouTube Studio'da Oluştur › Canlı yayına geç › Yayın'a gidin, yayın anahtarını kopyalayın ve her yayının video geldiğinde başlaması için orada Otomatik başlat'ı açın. Başka bir sunucu için `rtmp://` veya `rtmps://` adresini de yapıştırın. **Yayın hedefini kaydet**'e dokunun.

          - **X** — Media Studio Producer’da aynı kaynağın RTMPS URL’sini ve yayın anahtarını kopyalayın. Yayına başla yayın yapmaya başladığında her yayını Media Studio Producer'da başlatın.
          - **Twitch** — Twitch'te Creator Dashboard › Settings › Stream'e gidin, sonra birincil yayın anahtarınızı kopyalayın. Twitch, yayın geldiğinde canlıya geçer.
          - **Kick** — Creator Dashboard’da Stream URL’yi ve yanındaki yayın anahtarını kopyalayın. Kick, yayın geldiğinde canlıya geçer.
          - **Facebook** — Facebook'un Live Producer'ında Streaming software'i seçin, kalıcı bir yayın anahtarı açın ve kopyalayın. Kalıcı anahtar olmadan anahtar her yayından sonra değişir. Yayın oraya ulaştığında Facebook'un Live Producer'ında canlıya geçin.
        screen: settings-live-streaming-destination
        pins:
          - target: platform
            text: "**Platform**."
          - target: stream-key
            text: "Yayın anahtarı. Yalnızca bu telefonda tutulur ve yalnızca ait olduğu sunucuya gönderilir."
          - target: save
            text: "**Yayın hedefini kaydet**."
        note: "`rtmp://` yayın anahtarınızı şifrelemeden gönderir. Sunucunuz sunuyorsa `rtmps://` kullanın."
  - id: choices
    title: "Kimlerin izleyebileceğini, kaliteyi ve sesi kontrol edin"
    body: |
      - **Kimler izleyebilir** (YouTube'a giriş yapılmışsa): **Herkese açık**, **Liste dışı** veya **Gizli**. **Liste dışı** ile başlar. YouTube yayın anahtarıyla bunu YouTube Studio'da seçin. İzleyen herkes nerede sürdüğünüzü görür. X, Twitch veya Kick üzerinde herkes izleyebilir. Orada canlıya geçmeden önce Live Producer'da kimlerin izleyebileceğini seçin.
      - **Başlık ve açıklama** (YouTube'a giriş yapılmışsa): her yayının adı; tarih, araç ve daha fazlası için etiketlerle.
      - **Kalite**: 720p veya 1080p; her birinin saatte yaklaşık ne kadar mobil veri kullandığıyla.
      - **Ses**: comma'nızın veya bu telefonun mikrofonunu seçmedikçe kapalı. Araçtaki herkes, yolcular da duyulur. Yalnızca yayınınıza ve canlı kopyalarınıza gider, asla CommaView'a değil.
      - **Aramalarda mikrofonu kapat** Varsayılan olarak açıktır. Yalnızca bu cihazdaki aramaları algılar ve bazılarını kaçırabilir. Müzik çalmak tek başına mikrofonu kapatmaz.

      **Yayına başlamadan önce** hepsini özetler: veri kullanımı, sürücü kamerası ve yayının ne zaman durduğu.
    screen: settings-live-streaming
    pins:
      - target: sound-row
        text: "**Ses**."
  - id: go
    title: "Live View'da Yayına başla'ya dokunun"
    body: |
      [Live View](/tr/guides/live-view#step-open)'u açın ve **Yayına başla**'ya dokunun. **Başlıyor…** der, ardından ne kadar süredir yayında olduğunuzu gösterir. Yola çıkmadan önce başlatın, sonra kendi hâline bırakın.

      Sayacın yanındaki mikrofon simgesini kontrol edin. Kontrolleri açmak için sayaca dokunun. Özel bir konuşmadan veya başka bir cihazdaki aramadan önce **Sesi kapat** düğmesine dokunun. Aynı anda kaydedilen canlı kopyanın da sesi kesilir. **Sesi kapat**ikrofon otomatik kapandıysa arama bittikten sonra **Sesi aç** düğmesine dokunarak sesi yeniden paylaşın. Küçük ekranlarda [Daha fazla](/tr/guides/live-view#step-controls) bölümüne bakın.
    warn: "**Sürücü kamerası** açık olduğunda yayın sürücü kamerasını gösterir ve **Sürücü kamerası** bu durumda **Canlı** der. Sürücü kamerasını yayının dışında tutmak için **Sürücü kamerası**'nı kapatın."
    screen: phone-live-view-go-live
  - id: share
    title: "İzleme bağlantısını paylaşın"
    body: |
      **Ayrıntılar**'da yayının satırı **Yayında** ve ne kadar süredir olduğunu, gönderdiği hızı, kullanılan veriyi ve ağı gösterir. YouTube'a giriş yapılmışsa altındaki **İzleme bağlantısını paylaş**, yayınınızın `youtu.be` bağlantısını paylaşır.
  - id: stop
    title: "Park ettikten sonra yayını durdurun"
    body: |
      Sayaca dokunun, **Canlı yayını durdur** seçeneğini seçip onaylayın. Yayın, Live View'dan çıktığınızda ve videosu durduktan bir dakika sonra kendiliğinden de durur. Android'de uygulama değiştirdiğinizde veya telefonu kilitlediğinizde devam eder ve bildiriminde **Durdur** vardır. iPhone ve iPad'de önce Ayarlar › Canlı yayın'da **Ekran kapalıyken çalışmaya devam et**'i açın: CommaView yayın yaparken telefonun konumunu kullanır ve böylece ekran kapalıyken veya başka bir uygulama öndeyken çalışmayı sürdürür.
check: "Live View'daki **Yayına başla** canlı renklerde işleyen bir zamanlayıcı gösterir, Ayrıntılar **Yayında** der ve yayınınız YouTube, X, Twitch, Kick, Facebook'ta veya sunucunuzda oynar."
fixes:
  - q: "Live View'da Yayına başla yok"
    a: "Canlı yayın henüz kurulmadı: Ayrıntılar **Buradan yayına başlamak için Ayarlar'da canlı yayını kurun** der. Ya da kontrollerin hepsinin sığmadığı yerde **Daha fazla** içindedir. [Gizli kontrolleri gösterin](/tr/guides/live-view#step-controls)"
  - q: "“Ayarlar › Canlı yayın'dan yayın anahtarınızı ekleyin”"
    a: "Yayına başla'nın yayın yapacağı bir yer yok. **Ayarlar › Canlı yayın**'da YouTube ile giriş yapın veya bir yayın anahtarı ekleyin."
  - q: "YouTube yayını bir yayın anahtarıyla başlamıyor"
    a: "Yayın anahtarıyla her yayını YouTube Studio'da Canlı yayına geç ile başlatın veya orada Otomatik başlat'ı açın. YouTube ile giriş yapılmışsa kendiliğinden başlar."
  - q: "X veya Facebook yayını başlamıyor"
    a: "Yayına başla yayın yapmaya başladığında her yayını Media Studio Producer'da başlatın. Yayın oraya ulaştığında Facebook'un Live Producer'ında canlıya geçin."
  - q: "“Bu anahtarda boşluk var”"
    a: "Anahtarı yayın hizmetinizden yeniden kopyalayın ve yapıştırın."
  - q: "Ses yok"
    a: "Browser View açık kalabilir. Sessiz kaydı veya yayını durdurun, bir mikrofon seçip yeniden başlatın."
  - q: "Yayın kendiliğinden duruyor"
    a: "Yükleme kesilirse yeniden bağlanma girişimini görürsünüz. Bir dakika kamera görüntüsü gelmezse yayın biter. Beklenmedik bir sonlanmada uyarı ekranda kalır."
  - q: "Uygulama çökünce YouTube yayınım sona erdi mi?"
    a: "YouTube oturumu açıksa CommaView başlangıçta ve yeniden bağlanırken YouTube’dan yayın onayı bekler. Otomatik durdurma kapalıdır. Uygulama çökerse süren yayını YouTube Studio’da bitirin. Anahtarla kendi ayarlarınız geçerlidir."
related: [live-view, browser-view, live-copy]
blogPost: commaview-0-0-165-go-live-send-to-commaview
---

## Her yayının bir kopyasını tutun

[MP4 kopyalarını yayın kalitesinde otomatik kaydedin](/tr/guides/live-copy#canlı-yayındayken)

## Yayında ne var, ne yok

- **İçinde:** yol ve üzerine çizilen sürüş ekranı, **Sürücü kamerası** açıkken sürücü kamerası.
- **İçinde değil:** Live View'un kontrolleri, Ayrıntılar ve mesajlar. Navigasyonun haritası yalnızca Ayarlar'ın sunduğu yerde **Yayında harita** açıkken ve yalnızca CommaView'un köşesindeki harita. [Live View'da harita](/tr/guides/navigation#live-viewda-harita)
- Kayıt ve Yayına başla bağımsızdır: bir sürüşü aynı anda kaydedip yayınlayabilirsiniz.

## Güvenlik

Yayına başla'yı park hâlinde kurun ve başlatın, sonra kendi hâline bırakın. Sürerken CommaView'u kullanmayın: openpilot'un istediği gibi gözünüz yolda, elleriniz direksiyonda olsun. İzleyen herkes nerede sürdüğünüzü görür.
