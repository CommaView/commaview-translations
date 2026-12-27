---
title: "CommaView'u kurun"
description: "CommaView uygulamasını Google Play'den veya TestFlight'tan yükleyin, comma 3X veya comma four'unuzu hazırlayın ve rehberli kurulumun çalışma ortamını yükleyip comma'nızı eşleştirmesine izin verin."
topic: start
order: 1
kind: walkthrough
lede: "CommaView iki parçadan oluşur: Android telefonunuzdaki, tabletinizdeki veya multimedya ünitenizdeki, iPhone'unuzdaki veya iPad'inizdeki uygulama ve comma'nızdaki küçük çalışma ortamı. Uygulamayı yükleyin; ardından uygulamadaki rehberli kurulum çalışma ortamını comma'nıza yükler, denetler ve eşleştirir. Birkaç dakika sürer; araç P konumunda ve openpilot devre dışıyken yapılır."
parked: true
updated: 2026-12-26
needs:
  - title: "Bir comma 3X veya comma four"
    text: "openpilot ya da [desteklenen bir fork](/tr/guides/forks) ile. comma 3 desteklenmiyor: openpilot sürümü kaynağında dondurulmuş ve ekranını farklı çiziyor, bu yüzden CommaView katmanını gösteremiyor. [comma 3 neden desteklenmiyor](/#faq-comma-3)."
  - title: "Bir telefon ve davetiniz"
    text: "Google Play'li Android 8 veya üstü ya da bir iPhone veya iPad ve davetinizin geldiği e-posta adresi. CommaView beta aşamasında: davet edilen hesapla giriş yaparsınız."
  - title: "Aynı ağ"
    text: "Telefonunuz ve comma aynı yerel ağda: Wi‑Fi'nız, telefonunuzun hotspot'u, comma'nın kendi hotspot'u veya ikisinin de katılabildiği başka bir ağ. Araçta mısınız? [Ev Wi‑Fi'ı olmadan bağlanın](/tr/guides/connect-in-the-car#step-network). comma erişim noktası internet sağlamaz. Bu ağa geçmeden önce comma’nın GitHub anahtarlarınızı almasını bekleyin."
  - title: "Bir GitHub hesabı (Rehberli kurulum)"
    text: "comma, verdiğiniz GitHub kullanıcı adındaki SSH anahtarlarını kabul eder. Anahtarı CommaView oluşturur; siz kurulum sırasında GitHub'a eklersiniz."
howItWorks:
  - title: "Telefonunuz"
    text: "GitHub'a eklediğiniz bir SSH anahtarı oluşturur."
    edge: "SSH"
  - title: "comma'nız"
    text: "Anahtarı GitHub kullanıcı adınızdan alır. CommaView çalışma ortamını fork'unuzun yanına yükler."
    edge: "yerel ağ"
  - title: "CommaView"
    text: "Çalışma ortamının yanıt verdiğini denetler ve comma'nızı kaydeder. Bundan sonra kendiliğinden yeniden bağlanır."
steps:
  - id: get-the-app
    title: "Uygulamayı edinin ve giriş yapın"
    body: |
      Davetinizin geldiği e-postayla [my.commaview.com](https://my.commaview.com) adresinde giriş yapın. **Get the app**, CommaView'u sizin için nereden alacağınızı gösterir: Android'de **Google Play**, iPhone ve iPad'de **TestFlight**.

      - **Android'de** **Get it on Google Play**'e dokunun. Google Play test kullanıcılarını Google hesaplarıyla davet eder: sayfanın adını verdiği hesabı kullanın ya da hesabınızın henüz Google adresi yoksa bir tane ekleyin. Ardından CommaView'u, onu güncel tutan Google Play'den yükleyin.
      - **iPhone veya iPad'de** Apple'ın TestFlight uygulamasını yükleyin, Apple'ın size e-postayla gönderdiği daveti açın ve CommaView'u TestFlight'tan yükleyin.

      Bir davetin gelmesi biraz sürebilir; sayfa, ne zaman katıldığınızı söyler.

      Bildirimi okuyun, bunun resmî olmayan bir yazılım olduğunu ve güvenli kullanımdan sizin sorumlu olduğunuzu anladığınızı işaretleyin ve **Anladım — devam et**'e dokunun.

      **Share feature usage** görünüyorsa oturumunuz açıkken her gün hangi özellikleri kullandığınızı paylaşıp paylaşmayacağınızı ayrıca seçin.

      Tanılama verilerinin paylaşımı varsayılan olarak açıktır. İsterseniz kapatın. Ardından **Devam**’a dokunun. Ardından giriş yapmanızı ister: **Giriş yap**'a dokunun ve davetinizin geldiği e-postayı kullanın. Bundan sonra erişim hakkı geçerli olduğu sürece çevrimdışı çalışır.
    tabs:
      - label: "CommaView'u geliştirmeye yardım edin"
        body: "Çökme raporları ve comma'nızın çalıştırdığı sürüş yazılımı; asla video, sürüşler, yerler veya isimler değil. Bunu istediğiniz zaman Ayarlar › **Gizlilik ve paylaşım**'dan değiştirebilirsiniz. Tanılamayı açtığınızda oturum açıkken gönderilen hata raporları takma bir hesap kimliği içerir. Sentry bu kimlikle cihazlar arasında etkilenen hesapları sayar. Ad veya e-posta adresi gönderilmez."
      - label: "Giriş yap"
        body: "Beta süresince CommaView davet edilen hesabınızı ister. **Giriş yap** tarayıcınızı açar. Android 12 ve sonrasında oturum açtıktan sonra tarayıcıda kalırsanız CommaView’da **Bağlantı ayarlarını aç** düğmesi görünüyorsa dokunun. **Desteklenen bağlantıları aç** seçeneğini etkinleştirip belirtilen alan adını seçin."
        screen: sign-in
        pins:
          - target: sign-in
            text: "Davetinizin geldiği e-postayla **Giriş yap**."
    note: "CommaView'u Aralık 2026'dan önce sitemizden mi yüklemiştiniz? Son bir güncelleme sunar; bu güncelleme onu Google Play'e taşır ve comma'larınızı, ayarlarınızı ve kayıtlarınızı korur. Bir multimedya ünitesine veya aracınızın ekranındaki bir AI box'a mı yüklüyorsunuz? [Araç ekranları](/tr/guides/car-screens) ağını ve comma'nızla eşleştirmeyi anlatır."
  - id: connect
    title: "comma'nızı kurmaya başlayın"
    body: |
      **comma'nızı bağlayın** ekranında **CommaView'u comma'nıza kurun**'a dokunun.
    screen: onboarding-connect
    pins:
      - target: set-up-on-comma
        text: "**CommaView'u comma'nıza kurun**: henüz CommaView çalıştırmayan bir comma için."
      - target: pair-runs
        text: "Başka bir telefondan zaten CommaView mı çalıştırıyor? Bunun yerine **CommaView çalıştıran bir comma eşleştirin**: [Başka bir telefon veya tablet ekleyin](/tr/guides/another-phone)."
  - id: setup-path
    body: |
      12 karakterlik davet kodunuz varsa [comma’nızı eşleştirin](#step-choose-comma) ve şu adıma geçin → [CommaView hazır](#step-ready)
    title: "Bir kurulum yolu seçin"
    tabs:
      - label: "Rehberli kurulum"
        body: "**Rehberli kurulum**'u seçin (Önerilen olarak işaretli) ve **Rehberli kuruluma devam et**'e dokunun. CommaView bir SSH anahtarı oluşturur, bağlantıda size yol gösterir ve comma'nızı denetler. Sonraki adımlar bunu izler."
        screen: setup-choose-method
        pins:
          - target: guided
            text: "**Rehberli kurulum**, Önerilen olarak işaretli."
          - target: continue
            text: "**Rehberli kuruluma devam et**."
      - label: "Manuel kurulum"
        body: "Yalnızca bilgisayarınızdan comma'ya `comma` kullanıcısıyla SSH zaten çalışıyorsa. [Terminalden manuel kurulum](#terminalden-manuel-kurulum)"
        screen: setup-manual-instructions
  - id: ssh-key
    title: "SSH anahtarını GitHub'a ekleyin"
    body: |
      CommaView bu telefon için bir SSH anahtarı oluşturur. **Anahtarı kopyala ve GitHub'ı aç**'a dokunun: açık anahtarı kopyalar ve GitHub'ın yeni SSH anahtarı sayfasını açar.

      GitHub'da anahtarı **Key** alanına yapıştırın, istediğiniz bir başlık verin (CommaView bir tane doldurur), ardından **Add SSH key** ile kaydedin. CommaView'a dönün ve **Devam**'a dokunun.
    screen: setup-ssh-key
    pins:
      - target: copy-key
        text: "**Anahtarı kopyala ve GitHub'ı aç**. “SSH anahtarı kopyalandı. GitHub açılıyor…” der."
      - target: own-key
        text: "**Kendi SSH anahtarımı kullan**, GitHub'da zaten olan bir anahtar çiftini içe aktarır."
      - target: continue
        text: "Anahtar GitHub'a kaydedildikten sonra **Devam**."
    note: "GitHub'da zaten bir anahtar çiftiniz mi var? Bunun yerine **Kendi SSH anahtarımı kullan** onu içe aktarır. Özel anahtar telefonunuzda kalır."
  - id: comma-ssh
    title: "comma'nızda SSH'yi açın"
    body: |
      comma'nın ekranında **Ayarlar → Developer**'a gidin:

      1. comma 3X’te **SSH Keys** yanındaki **ADD** düğmesine, comma four’da **ssh keys** seçeneğine dokunun. Yalnızca kendi GitHub kullanıcı adınızı girin.
      2. comma'nın GitHub anahtarlarınızı almasını bekleyin.
      3. SSH'yi açın.

      Ardından CommaView'a dönün ve **Devam**'a dokunun.
    note: "comma anahtarlarınızı yalnızca bir kez, kullanıcı adını girdiğinizde alır. Anahtarı eklemeden önce mi girdiniz? Kaldırıp yeniden girin; comma anahtarları yeniden alsın."
  - id: choose-comma
    title: "comma'nızı seçin"
    body: |
      CommaView, bu Wi‑Fi ağında zaten CommaView çalıştıran comma'ları listeler; bu yüzden ilk kez kurduğunuz bir comma genellikle henüz orada değildir. **comma'm listede yok**'a dokunun ve IP adresini yazın. Ardından **Devam**'a dokunun. Adres alanı zaten açıksa IP adresini doğrudan yazın.

      IP'yi comma'da **Ayarlar → Ağ** altında bulursunuz: comma four'da Wi‑Fi düğmesindeki ağ adının altında, comma 3X'te **Gelişmiş** altında.

      Kurulumdan veya eşleşmiş bir telefondan alınan 12 karakterli daveti kullanın. Davet yoksa SSH kullanın. Daha yeni ve uyumlu sürüm korunur. [Başka bir telefon veya tablet ekleyin](/tr/guides/another-phone#step-show-invitation)

      **Mevcut kurulumla eşleştir** — comma’nın IP adresini doğrulayın, 12 karakterlik davet kodunu girin ve **comma ekle** düğmesine dokunun. Eşleştirme başarılıysa kurulumu atlayın → [CommaView hazır](#step-ready)
    screen: setup-continue
  - id: safe-install
    title: "Güvenli yüklemeyi başlatın"
    body: |
      **Güvenli yükleme** iletişim kutusu yükleyeceği comma'yı adlandırır. Notu okuyun, ardından kısa geri sayımı bitince **Güvenli yüklemeyi başlat**'a dokunun.
    tabs:
      - label: "Araç P konumunda"
        body: "Araç P konumundaysa ve openpilot devrede değilse CommaView hemen yükler."
        screen: setup-safe-install
        pins:
          - target: start-safe-install
            text: "Geri sayımdan sonra **Güvenli yüklemeyi başlat**."
      - label: "Araç sürülüyor"
        body: "comma yüklemeyi sıraya alır ve araç P konumunda ve openpilot devre dışı olduğunda çalıştırır; böylece bir sürüş asla kesilmez. Kurulum **Yükleme sırada** gösterir: openpilot devre dışıyken vitesi P'ye alın, bir iki dakika bekleyin, ardından **Kurulumu bitir**'e dokunun."
        screen: setup-install-queued
        pins:
          - target: finish-setup
            text: "Araç P konumuna alındıktan sonra **Kurulumu bitir**."
    note: "Ardından CommaView comma'ya SSH ile bağlanır, hangi comma olduğunu denetler ve uygulamanın bu sürümüyle test edilmiş çalışma ortamını yükler. Yüklemenin yanıt verdiğini denetler ve comma'nızı bu telefona kaydeder. İşlem bitene kadar telefonu aynı ağda tutun."
    warn: "Aracı çalışır durumda, P konumunda tutun. Güç kablo demeti yoksa aracı kapatmak comma'yı da kapatır ve yükleme durur."
  - id: ready
    title: "CommaView hazır"
    body: |
      comma'nız yüklendi, eşleştirildi ve bir sonraki açılışında kendiliğinden yeniden bağlanır.
    tabs:
      - label: "CommaView hazır"
        body: "**Bitti**'ye dokunun."
        screen: setup-done
        pins:
          - target: finish
            text: "**Bitti** sizi Ana sayfa'ya götürür."
      - label: "Kurulumu bitirmek için yeniden başlatın"
        body: "Kurulum bazen **Kurulumu bitirmek için yeniden başlatın** der: comma bir yeniden başlatmadan sonra telefonunuza yayın yapar. Araç kapalıyken veya openpilot devre dışıyken P konumunda **comma'yı yeniden başlat ve bitir**'e dokunun. openpilot yeniden başlarken yaklaşık bir dakika durur."
        screen: setup-restart-to-finish
        pins:
          - target: restart
            text: "**comma'yı yeniden başlat ve bitir**."
check: "Sürmeden önce P konumunda deneyin. Ana sayfa aracınızı, comma'sı **Bağlı** olarak, çalışma ortamını ve comma'nın adresini gösterir. [Live View'u Ana sayfa'dan açın](/tr/guides/live-view#step-open) → Yolu gördüğünüzü doğrulayın. Uygulama bir uyarı gösterirse veya onarım isterse, sürmeden önce halledin. Sürerken hiç ilginizi gerektirmeyecek şekilde ayarlayın."
fixes:
  - q: "SSH üzerinden bağlanılamadı"
    a: "[Yarıda kalan bir kurulumu düzeltin](/tr/guides/setup-troubleshooting#fixes)"
  - q: "comma'm listede yok"
    a: "[comma'nızı seçin](#step-choose-comma) · [comma'nın adresini kontrol edin](/tr/guides/setup-troubleshooting#step-address)"
  - q: "Kurulum comma'mın desteklenmediğini söylüyor"
    a: "comma 3'te kurulum durur ve **CommaView'u bir comma 3X veya comma four'a kurun** önerir. CommaView'un görünümünü ekranına ekleyemediği bir fork'ta kurulum bunu söyler ve hiçbir şeyi değiştirmez. [comma'nızın ve fork'unuzun desteklendiğini kontrol edin](/tr/guides/forks)."
  - q: "Eşleştirme kodu çalışmadı"
    a: "[Bir davet gösterin](/tr/guides/another-phone#step-show-invitation) · [Yeni bir kodla eşleştirin](/tr/guides/setup-troubleshooting#step-pair-code)"
  - q: "Bağlı ama video yok"
    a: "[Yüklendi ve eşleştirildi ama video yok](/tr/guides/setup-troubleshooting#step-no-video) · [CommaView comma'nızı bulamıyor](/tr/guides/comma-not-found)"
related: [forks, connect-in-the-car, another-phone, setup-troubleshooting]
---

## Terminalden manuel kurulum

Yalnızca bilgisayarınızdan comma'ya `comma` kullanıcısıyla SSH zaten çalışıyorsa.

1. CommaView'da **Manuel kurulum**'u, ardından **Manuel kuruluma devam et**'i seçin. Uygulama, çalışma ortamının komutunu **Terminalinizden yükleyin** ekranında kopyalanmaya hazır gösterir (**Kopyalamak için dokunun**). Komutu telefonunuzdan kopyalayın. Varsa `--tag` ve sürüm numarasını da ekleyin. Aşağıdaki örnek, uygulamanın herkese açık güncel sürümüne uygun çalışma ortamını ister.

   ```
   curl -fsSL https://commaview.com/commaviewd/install.sh \
     | ssh comma@COMMA_IP bash
   ```

2. Komutu comma'nızla aynı Wi‑Fi ağındaki bir bilgisayardan, `COMMA_IP` yerine comma'nın IP adresini yazarak çalıştırın ([comma'nızı seçin](#step-choose-comma)). Bilgisayarınız yükleyiciyi indirir ve SSH onu comma'da `comma` kullanıcısıyla çalıştırır.
3. Yükleyici bitince CommaView comma'da başlar ve tek kullanımlık bir eşleştirme kodu gösterir. Davet kodunun 12 karakterini de 10 dakika içinde, comma yeniden başlamadan önce girin.
4. CommaView'a dönüp **Komutu çalıştırdım**'a dokunun. **comma'nızı ekleyin** ekranında comma'nızı seçin veya IP'sini girin, eşleştirme kodunu yazın ve **comma ekle**'ye dokunun. Uygulama çalışma ortamını denetler ve comma'yı kaydeder.

Hâlâ takıldınız mı? [CommaView Discord](https://discord.gg/UuMhz9K8ft)'unda sorun veya uygulamadan geri bildirim gönderin. Destek günlük isterse [bir destek paketi gönderin](/tr/guides/support-bundle).
