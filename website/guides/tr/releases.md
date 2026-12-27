---
title: "CommaView sürümleri nasıl çıkar"
description: "CommaView uygulaması ve comma'nızdaki çalışma ortamı nasıl yayımlanır: alfalar, sonra beta, Google Play ve TestFlight'tan güncellemeler, eşleşen çalışma ortamları ve P konumunu bekleyen yüklemeler."
topic: account
order: 2
kind: reference
lede: "Önce CommaView’u güncelleyin. comma’nızın çalışma ortamını yalnızca uygulama güncelleme sunduğunda güncelleyin."
updated: 2026-12-26
steps:
  - id: version
    title: "Hangi sürümde olduğunuzu görün"
    body: |
      Yüklü sürümü görmek için Ayarlar › **Hakkında** bölümünü açın. Android’de sürümün altında **Güncel** yazısı veya mevcut güncelleme görünür.
    screen: support-about
    pins:
      - target: version
        text: "Uygulamanın sürümü."
      - target: up-to-date
        text: "**Güncel** veya sizin için hazır olan sürüm."
  - id: app-update
    title: "Uygulamayı mağazasından güncelleyin"
    body: |
      Android’de Ana sayfanın üstünde veya **Hakkında** bölümünde **Güncelle** göründüğünde bu düğmeye dokunun ve Google Play’deki adımları izleyin. iPhone veya iPad’de TestFlight’ı açıp size sunulan en yeni CommaView sürümünü yükleyin. Dar ekranlarda yalnızca güncelleme simgesi görünebilir.

      Sitemizden yüklediğiniz eski Android sürümü son bir güncelleme sunarsa Google Play’e geçmek için talimatları izleyin. Kayıtlı comma’larınız, ayarlarınız ve kayıtlarınız korunur.
  - id: runtime
    title: "Ana sayfada güncelleme olup olmadığına bakın"
    body: |
      Ana sayfada **Çalışma ortamı güncellemesi hazır** yazıyorsa [ön koşulları](/tr/guides/update-runtime) kontrol edin ve [güncellemeyi inceleyin](/tr/guides/update-runtime#step-open).
related: [update-runtime, uninstall, setup]
---

## Önce alfa, sonra beta

- Her sürüm önce birkaç test kullanıcısına bir dizi alfa olarak yayımlanır.
- Bir alfa sağlam kalınca o sürümün betası olur ve davet edilen herkese gider.
- Google Play ve TestFlight size uygun sürümü verir: [my.commaview.com](https://my.commaview.com) onu nereden alacağınızı gösterir. [CommaView’u ilk kez yükleme](/tr/guides/setup#step-get-the-app)

## İmzalı ve eşleşen

- Google Play'den veya TestFlight'tan gelen her uygulama imzalı bir sürüm yapısıdır, asla bir hata ayıklama yapısı değil.
- Her uygulama sürümü birlikte test edildiği çalışma ortamını adlandırır ve uygulama comma'nıza tam olarak onu yükler.
- Eski bir uygulamaya, birlikte test edilmediği bir çalışma ortamı asla sunulmaz. Çalışma ortamı uygulamanın yüklediğinden daha yeni olan bir comma bunu söyler: CommaView'u güncelleyin, ardından yeniden deneyin.

## comma'nızı güvenle güncellemek

- [Sıradaki güncellemeler](/tr/guides/update-runtime#step-queued) · [comma’yı yeniden başlatma](/tr/guides/update-runtime#step-reboot)
- Çalışma ortamını istediğiniz zaman Cihaz ayarları'ndan kaldırabilirsiniz: [CommaView'u kaldırın](/tr/guides/uninstall).

## Nereden haberiniz olur

- Uygulama yeni bir sürüm hazır olduğunda size söyler.
- [Yenilikler](/whats-new) her değişikliği listeler.
- Önemli değişiklikler hakkında size e-posta göndeririz ve uygulamadan istediğiniz zaman geri bildirim gönderebilirsiniz (Ayarlar › **Destek ve tanılama**).
