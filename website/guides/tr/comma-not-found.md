---
title: "CommaView comma'nızı bulamıyor"
description: "Ana sayfadan veya Live View’dan başlayın. Ağ değiştiğinde eşleştirme korunur. Önce ağı ve IP adresini kontrol edin."
topic: troubleshooting
order: 2
kind: fixes
lede: "Ana sayfadan veya Live View’dan başlayın. Ağ değiştiğinde eşleştirme korunur. Önce ağı ve IP adresini kontrol edin."
parked: true
updated: 2026-12-26
needs:
  - title: "Araç açık"
    text: "Araç kapalıyken comma uyur. Aracı P konumunda çalıştırın."
  - title: "Tek bir ağ"
    text: "Telefonunuz comma ile aynı Wi‑Fi'da veya comma'nın hotspot'unda. Araçta: [araçta bağlanın](/tr/guides/connect-in-the-car#step-network)."
steps:
  - id: home
    title: "Ana sayfa'nın ne dediğine bakın"
    body: |
      Telefonunuz comma'ya ulaşamadığında Ana sayfa onu **Çevrimdışı** olarak, **Yeniden bağlan** ile ve bir **Bağlanamıyor musunuz?** kartıyla gösterir: “telefonunuz comma ile aynı Wi‑Fi'da veya comma'nın hotspot'unda olmalı. Araç kapalıyken comma uyur.”

      İkisini de kontrol edin, ardından **Yeniden bağlan**'a dokunun.
    screen: home-cant-connect
    pins:
      - target: reconnect
        text: "**Yeniden bağlan**."
      - target: cant-connect
        text: "**Bağlanamıyor musunuz?** kartı."
  - id: live-view
    title: "Live View'da: bekleyin veya yeniden deneyin"
    body: |
      Live View neden durduğunu söyler. **Bu comma'ya ulaşılamıyor**, telefonunuzun ağda comma'ya ulaşamadığı anlamına gelir. comma yanıt verdiğinde kendiliğinden yeniden bağlanır; **Yeniden dene** hemen yeniden dener.
    screen: phone-live-view-unreachable
    pins:
      - target: cant-reach
        text: "**Bu comma'ya ulaşılamıyor**: Live View'un neden durduğu."
      - target: retry
        text: "**Yeniden dene**."
  - id: network
    title: "Telefonunuzun ağını kontrol edin"
    body: |
      Telefonunuzun Wi‑Fi ayarlarını açın ve comma'nın bulunduğu ağa bağlı olduğunu kontrol edin: aynı ev Wi‑Fi'ı, comma'nın bağlı olduğu telefon hotspot'unuz veya comma'nın kendi hotspot'u.

      - İnternetsiz bir Wi‑Fi'dan mobil veriye geçen bir telefon comma'ya ulaşamaz. Yeniden katılın.
      - Telefonunuzdaki bir VPN trafiği başka yere gönderebilir. Kapatıp yeniden deneyin.
      - Bazı hotspot'lar bağlı cihazların birbirine ulaşmasını engeller. comma'nın kendi hotspot'u gibi başka bir ağ deneyin.
      - iPhone ve iPad'de iOS, CommaView'un yerel ağınızdaki cihazları bulmasına izin verip vermediğinizi sorar. İzin vermediyseniz Ayarlar uygulamasında CommaView için **Yerel Ağ**'ı açın.
    note: "Telefonunuzun Wi‑Fi ve hotspot ayarları gösterilmiyor: her telefonda farklı görünürler."
  - id: address
    title: "comma'nın adresini kontrol edin"
    body: |
      comma başka bir ağa katıldığında veya yönlendirici ona yeni bir adres verdiğinde yeni bir adres alır. CommaView onu ağda gördüğünde kendiliğinden yeniden bulur; bulamazsa adresini kendiniz kaydedin.

      comma'nın **Cihaz ayarları**'nı, ardından **Ad ve adres**'i açın ve IP adresini düzenleyin. comma'nın kendi hotspot'unda bu **192.168.43.1**'dir (her comma'da aynıdır). Başka herhangi bir ağda, comma'nın **Ayarlar › Ağ** altında gösterdiği adrestir: comma four'da Wi‑Fi düğmesindeki ağ adının altında, comma 3X'te **Gelişmiş** altında. **Kaydet**'e dokunun.
    screen: device-name-address
    pins:
      - target: comma-ip
        text: "comma'nın IP adresi."
      - target: save
        text: "**Kaydet**."
  - id: add
    title: "Bağlantıyı kontrol edin"
    body: |
      Ana sayfa comma'nızı **Bağlı** gösterir ve **Live View'u aç** görüntüyü açar.
    note: "Adresini yazmak işe yarıyor ama comma hiç kendiliğinden görünmüyorsa, ağ CommaView'un bulma özelliğini gizliyordur. Sorun değil: önemli olan adrestir."
  - id: pair
    title: "Ne zaman davet gerekir?"
    body: |
      Bu telefon için anahtar gerekiyorsa eşleştirilmiş bir telefonda [daveti gösterin](/tr/guides/another-phone#step-show-invitation) ve bu telefonla [QR kodunu tarayın](/tr/guides/another-phone#step-add-comma). Eşleştirilmiş telefon yoksa [kurulum adımlarını izleyin](/tr/guides/setup#step-choose-comma).
      [Davet sorunlarını giderin](/tr/guides/another-phone#fixes)
check: "Ana sayfa comma'nızı **Bağlı** gösterir ve **Live View'u aç** görüntüyü açar."
fixes:
  - q: "“Bu comma'ya ulaşılamıyor”"
    a: "Telefonunuz comma ile aynı Wi‑Fi'da veya comma'nın hotspot'unda olmalı. comma yanıt verdiğinde Live View yeniden bağlanır. Ağı ([3. adım](#step-network)) ve comma'nın adresini ([4. adım](#step-address)) kontrol edin."
  - q: "“CommaView yanıt vermiyor”"
    a: "comma yanıt veriyor ama üzerindeki CommaView vermiyor. comma'da yeniden başlıyor olabilir: geri geldiğinde Live View yeniden bağlanır. Devam ederse comma'yı park hâlinde yeniden başlatın."
  - q: "“Bu comma'dan video yok”"
    a: "Yanıt veriyor ama videosu gelmedi. Yeniden deneyin veya geri dönüp comma'yı kontrol edin: openpilot hâlâ başlıyor olabilir."
  - q: "“Live View başka bir cihazda açık”"
    a: "[Live View sorunlarını giderin](/tr/guides/live-view#fixes)"
  - q: "“comma zamanında yanıt vermedi.”"
    a: "Zayıf veya yoğun bir bağlantı. Telefonunuzun comma'nın Wi‑Fi'ında veya hotspot'unda olduğunu kontrol edin, mümkünse yaklaşın, ardından yeniden deneyin."
  - q: "“comma bağlantıyı reddetti. CommaView üzerinde yeniden başlıyor olabilir.”"
    a: "Geri gelmesi için biraz bekleyin, ardından yeniden deneyin."
  - q: "“Araç verileri gelmiyor”"
    a: "[Live View sorunlarını giderin](/tr/guides/live-view#fixes)"
  - q: "“Bu comma'nın çalışma ortamını güncelleyin” veya “CommaView'u güncelleyin”"
    a: "Bu uygulama ile comma'nın çalışma ortamı birbiriyle konuşamayacak kadar farklı. Hangisini söylüyorsa onu güncelleyin: çalışma ortamını Cihaz ayarları'ndan ([Çalışma ortamını güncelleyin](/tr/guides/update-runtime)) ya da uygulamayı."
  - q: "“Kayıtlı comma'larınız okunamıyor”"
    a: "Bu telefonda kayıtlı comma'lar okunamadı, bu yüzden hiçbiri gösterilmiyor. Silinmediler. Yeniden deneyin veya **Baştan başla** ile her comma'yı yeniden eşleştirin: eski liste en az 90 gün saklanır."
related: [connect-in-the-car, setup-troubleshooting, another-phone]
---

## CommaView bir comma'yı nasıl bulur

- **Bulma**, telefonunuzun ağında CommaView çalıştıran comma'ları bulur; böylece adres yazmazsınız. Bazı ağlar bunu engeller.
- **Adres**, CommaView'un bağlandığı şeydir. Adresi yazmak, bulma çalışsa da çalışmasa da işe yarar.
- **Eşleştirme**, kısa ömürlü bir kodla telefonunuza comma için kendi anahtarını verir. Bulma ve eşleştirme ayrıdır: telefonunuzun ulaşabildiği bir comma'nın yine de eşleştirilmesi gerekir.
- **Kayıtlı bir comma** yalnızca adresiyle değil kimliğiyle tanınır; bu yüzden yeni bir adreste göründüğünde CommaView kayıtlı adresi günceller.

## Güvenlik

Ağları kontrol etmeyi ve eşleştirmeyi park hâlinde yapın. Sürerken CommaView'da dokunarak gezinmeyin.
