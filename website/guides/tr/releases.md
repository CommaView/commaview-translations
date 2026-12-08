---
title: "CommaView sürümleri nasıl çıkar"
description: "CommaView uygulaması ve comma'nızdaki çalışma ortamı nasıl yayımlanır: alfalar, sonra beta, Google Play ve TestFlight'tan güncellemeler, eşleşen çalışma ortamları ve P konumunu bekleyen yüklemeler."
topic: account
order: 2
kind: reference
lede: "CommaView'un birlikte güncellenen iki parçası vardır: uygulama ve comma'nızdaki küçük çalışma ortamı. Bir sürümün size nasıl ulaştığı ve güncellemelerin nasıl güvenli kaldığı burada."
updated: 2026-12-08
steps:
  - id: version
    title: "Hangi sürümde olduğunuzu görün"
    body: |
      Ayarlar › **Hakkında**, uygulamanın sürümünü ve **Güncel** olup olmadığını ya da sürümüyle birlikte bir güncellemenin mevcut olduğunu gösterir. Android'de CommaView yeni bir sürüm için Google Play'e sorar ve biri hazır olduğunda size söyler.
    screen: support-about
    pins:
      - target: version
        text: "Uygulamanın sürümü."
      - target: up-to-date
        text: "**Güncel** veya sizin için hazır olan sürüm."
  - id: app-update
    title: "Uygulamayı mağazasından güncelleyin"
    body: |
      CommaView, Android'de Google Play'den, iPhone ve iPad'de TestFlight'tan gelir ve güncellemelerini onlar yükler. Android'de Google Play'de daha yeni bir sürüm olduğunda **Güncelle**, Ana sayfa'nın üstünde ve **Hakkında**'da görünür ve Google Play'in güncellemesini açar. iPhone ve iPad'de TestFlight size yeni bir yapıyı haber verir ve onu yükler.

      CommaView'u Aralık 2026'dan önce sitemizden mi yüklemiştiniz? Son bir güncelleme sunar; bu güncelleme onu Google Play'e taşır ve comma'larınızı, ayarlarınızı ve kayıtlarınızı korur.
  - id: runtime
    title: "Ardından comma'nızın çalışma ortamını güncelleyin"
    body: |
      Her uygulama sürümü birlikte test edildiği çalışma ortamını adlandırır. Uygulama güncellendikten sonra Ana sayfa o çalışma ortamını **Çalışma ortamı güncellemesi hazır** ile sunar. Çalışma ortamı güncellemeleri kendiliğinden değil, uygulamadan başlar. [comma'nızın çalışma ortamını güncelleyin](/tr/guides/update-runtime) her adımı içerir.
    screen: home-runtime-update
    pins:
      - target: update-card
        text: "**Çalışma ortamı güncellemesi**: yüklü ve mevcut çalışma ortamı."
related: [update-runtime, uninstall, setup]
---

## Önce alfa, sonra beta

- Her sürüm önce birkaç test kullanıcısına bir dizi alfa olarak yayımlanır.
- Bir alfa sağlam kalınca o sürümün betası olur ve davet edilen herkese gider.
- Google Play ve TestFlight size uygun sürümü verir: [my.commaview.com](https://my.commaview.com) onu nereden alacağınızı gösterir.

## İmzalı ve eşleşen

- Google Play'den veya TestFlight'tan gelen her uygulama imzalı bir sürüm yapısıdır, asla bir hata ayıklama yapısı değil.
- Her uygulama sürümü birlikte test edildiği çalışma ortamını adlandırır ve uygulama comma'nıza tam olarak onu yükler.
- Eski bir uygulamaya, birlikte test edilmediği bir çalışma ortamı asla sunulmaz. Çalışma ortamı uygulamanın yüklediğinden daha yeni olan bir comma bunu söyler: CommaView'u güncelleyin, ardından yeniden deneyin.

## comma'nızı güvenle güncellemek

- Çalışma ortamı güncellemeleri kendiliğinden değil, Ana sayfa'dan veya Cihaz ayarları'ndan başlar.
- Güncellemeler bir sürüşü asla kesmez. Araç sürülüyorsa Güvenli güncelleme güncellemeyi sıraya alır ve comma, araç P konumunda ve openpilot devre dışıyken yükler. Aracı kapatmanız gerekmez.
- Bir çalışma ortamı güncellemesinden sonra, CommaView yeniden yayın yapmadan önce comma'nın yeniden başlatılması gerekir. Uygulama bunu ister.
- Çalışma ortamını istediğiniz zaman Cihaz ayarları'ndan kaldırabilirsiniz: [CommaView'u kaldırın](/tr/guides/uninstall).

## Nereden haberiniz olur

- Uygulama yeni bir sürüm hazır olduğunda size söyler.
- [Yenilikler](/whats-new) her değişikliği listeler.
- Önemli değişiklikler hakkında size e-posta göndeririz ve uygulamadan istediğiniz zaman geri bildirim gönderebilirsiniz (Ayarlar › **Destek ve tanılama**).
