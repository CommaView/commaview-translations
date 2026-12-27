---
title: "Araçta ev Wi‑Fi'ı olmadan bağlanın"
description: "Araçta telefonunuzu ve comma'yı tek bir ağa alın: telefonunuzun, comma'nın veya bir araç ekranının hotspot'u; CommaView comma'ya ulaşamadığında ne yapmalı."
topic: start
order: 3
kind: walkthrough
lede: "Live View, internet üzerinden değil, yerel bir ağ üzerinden doğrudan comma'dan telefonunuza gelir. CommaView ağın kime ait olduğuna bakmaz: telefonunuzun ve comma'nın aynı ağda olması yeterlidir. Araçta bu genellikle bir hotspot'tur."
parked: true
updated: 2026-12-26
needs:
  - title: "CommaView kurulmuş"
    text: "comma'nız bu telefonla eşleştirilmiş. Henüz değil mi? [CommaView'u kurun](/tr/guides/setup)."
  - title: "Araç açık"
    text: "Araç kapalıyken comma uyur. Aracı P konumunda çalıştırın."
howItWorks:
  - title: "comma'nız"
    text: "Live View'u ve kayıtları bulunduğu ağda sunar."
    edge: "tek bir hotspot"
  - title: "Telefonunuz"
    text: "Ağ değiştirseniz de eşleştirme korunur."
steps:
  - id: network
    title: "Telefonu ve comma'yı tek bir ağa alın"
    body: |
      Aracınıza uyanı seçin: araçla birlikte kendiliğinden açılan genellikle en zahmetsizidir. comma'yı bir ağa comma'nın kendi ekranında, **Ayarlar › Ağ** altında bağlarsınız.
    tabs:
      - label: "Telefonunuzun hotspot'u"
        body: "Telefonunuzun hotspot'unu açın ve comma'yı ona bağlayın. Aynı telefondaki CommaView comma'ya bunun üzerinden ulaşır ve comma da interneti buradan alır."
      - label: "comma'nın hotspot'u"
        body: "comma'nın hotspot'unu açın (openpilot buna tethering der: comma four'da **Ayarlar › Ağ › tethering'i etkinleştir**; comma 3X'te **Ayarlar › Ağ › Gelişmiş › Tethering'i etkinleştir**) ve telefonunuzun Wi‑Fi ayarlarından ona katılın. comma'nın hotspot'u internet vermez."
      - label: "Bir araç ekranının hotspot'u"
        body: "Bir AI box veya multimedya ünitesi hotspot paylaşabiliyorsa (SIM kartlı pek çoğu yapabilir), açın ve comma'yı, kullanıyorsanız telefonunuzu da ona bağlayın. [Araç ekranları](/tr/guides/car-screens) daha fazlasını anlatır."
  - id: home
    title: "CommaView'u açın"
    body: |
      comma yeni ağda yanıt verdiğinde Ana sayfa onu **Bağlı** olarak gösterir: CommaView onu kendiliğinden, yeni bir adreste bile bulur.

      Hâlâ çevrimdışı mı? [Bağlantıyı kontrol edin](/tr/guides/comma-not-found#step-home). Başka bir VPN yerel erişimi engelliyorsa VPN’i duraklatıp yeniden deneyin.
  - id: live-view
    title: "Live View'u açın"
    body: |
      Ana sayfa'da **Live View'u aç**'a dokunun.

      [Live View kontrolleri](/tr/guides/live-view#step-open) · [Görüntü yok mu?](/tr/guides/comma-not-found#step-live-view) · [Diğer mesajlar](/tr/guides/comma-not-found#fixes)
    screen: phone-home
    pins:
      - target: open-live-view
        text: "Ana sayfa'nın ana düğmesi **Live View'u aç**."
  - id: address
    title: "Hâlâ bulunamıyorsa adresini girin"
    body: |
      Ağ otomatik keşfi engelliyorsa [comma’nın IP adresini girin](/tr/guides/comma-not-found#step-address). Hotspot cihazların birbirine erişimini engelliyorsa başka bir hotspot kullanın.
check: "Ana sayfa comma'nızı **Bağlı** gösterir ve Live View yolu, üzerine çizilmiş yolla oynatır."
fixes:
  - q: "CommaView yenilemek için internete ihtiyaç duyduğunu söylüyor"
    a: "Beta süresince CommaView erişim hakkını ara sıra yeniler ve comma'nın hotspot'u internet sayılmaz. Telefona bir süreliğine mobil veri veya internetli bir Wi‑Fi verin."
related: [comma-not-found, car-screens, browser-view, setup-troubleshooting]
---
