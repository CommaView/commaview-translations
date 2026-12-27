---
title: "comma'nızın çalışma ortamını güncelleyin"
description: "Çalışma ortamını Ana sayfadan veya cihaz ayarlarından güncelleyin. İşlem bitene kadar comma’nın gücünü kesmeyin."
topic: account
order: 1
kind: walkthrough
lede: "Çalışma ortamını Ana sayfadan veya cihaz ayarlarından güncelleyin. İşlem bitene kadar comma’nın gücünü kesmeyin."
updated: 2026-12-26
needs:
  - title: "Telefon ve comma bir arada"
    text: "comma ile aynı Wi‑Fi'da veya comma'nın hotspot'unda."
  - title: "Araç açık"
    text: "Aracı çalışır durumda, P konumunda tutun. Güç kablo demeti yoksa aracı kapatmak comma'yı da kapatır."
howItWorks:
  - title: "CommaView"
    text: "Yüklü çalışma ortamı sürümünü ve sunulan sürümü gösterir."
  - title: "comma'nız"
    text: "Durun, vitesi P konumuna alın ve openpilot’u devre dışı bırakın. 10 saniye parkta kalın."
    edge: "yeniden başlatma"
  - title: "Live View"
    text: "comma yeniden başladığında yeniden başlar."
steps:
  - id: app-first
    title: "Önce CommaView'u güncelleyin"
    body: |
      Çalışma ortamı güncellemesini kabul etmeden önce [uygulamayı güncelleyin](/tr/guides/releases#step-app-update).
    note: "Çalışma ortamını güncellemeden önce bu comma'yı izleyen her telefonda, tablette ve araç ekranında CommaView'u güncelleyin."
  - id: open
    title: "Çalışma ortamı güncellemesini açın"
    tabs:
      - label: "Ana sayfa'dan"
        body: "**Yüklü** ve **Mevcut** sürümlerini karşılaştırın. **Çalışma ortamı güncellemesi hazır** kartında **Çalışma ortamını güncelle** düğmesine dokununca istek hemen gönderilir. Gerekirse comma bekler. Ana sayfada çalışma ortamının çok eski olduğu belirtilirse varsa **Güncellemeyi gözden geçir** düğmesine dokunun. Araç durumunu kontrol edin. Hazırsa **Çalışma ortamını güncelle**, beklemek için **Güncellemeyi sıraya al** düğmesine dokunun."
        screen: home-runtime-update-review
      - label: "Cihaz ayarları'ndan"
        body: "comma'nın **Cihaz ayarları**'nı, ardından **Çalışma ortamı**'nı açın (biri hazır olduğunda **Güncelle** gösterir). Sayfa yüklü ve mevcut çalışma ortamını gösterir. **Şimdi güncelle**'ye dokunun."
        screen: device-runtime
        pins:
          - target: update-now
            text: "**Şimdi güncelle**."
  - id: install
    title: "Güncellemeyi yükle / Güncellemeyi sıraya al"
    body: |
      **Cihaz ayarları'ndan** · Hazırsa **Güncellemeyi yükle**, araç hareket ediyorsa veya durumu bilinmiyorsa **Güncellemeyi sıraya al** düğmesine dokunun.

      Durun, vitesi P konumuna alın ve openpilot’u devre dışı bırakın. 10 saniye parkta kalın. Canlı göstergelerde **Vites** → **Parkta** ve openpilot → **Devre dışı** durumlarını kontrol edin. comma her saniye kontrol eder. Sinyal kaybolursa geri sayım sıfırlanır. Kontak kapalıyken yaklaşık bir dakika bekleyin. Araç bağlı olmadığı doğrulanırsa bekleme olmaz.

      İstek gönderilmeden önce durum iki saniyede bir yenilenir. Beklerken çubuğu ve comma’nın bildirdiği kalan saniyeleri izleyin.
  - id: queued
    title: "Arka planda çalıştır"
    body: |
      Beklerken **Arka planda çalıştır**, duraklatıldığında **Kapat** düğmesine dokunun. Ana sayfadaki karta dokunarak yeniden açın. Cihaz ayarları penceresini kapattıysanız iki dakika sonra takibi Ana sayfa devralır. İstek kuyrukta kalır.

      **Güncelleme duraklatıldı** — Araç sinyali kayboldu. comma kontrol etmeye devam eder. Yeni geri sayım için Park konumunda kalın.

      **Yeniden bağlanılıyor…** — Yükleme sürüyor olabilir. Tekrar denemeden önce comma’ya yeniden bağlanıp Ana sayfayı kontrol edin.
    screen: runtime-safe-update-countdown
  - id: progress
    title: "Çalışmasına izin verin"
    body: |
      **İndiriliyor** → **Yükleniyor** → **comma'yı yeniden başlat**

      comma sürümü indirir, eksiksiz ve değiştirilmemiş olduğunu denetler, yükler ve CommaView'u yeniden başlatır; uygulama her adımı gösterir. Android'de uygulama değiştirebilir veya telefonunuzu kilitleyebilirsiniz: güncelleme devam eder ve bildirimi ne kadar ilerlediğini gösterir. iPhone ve iPad'de iOS, ekranda olmayan bir uygulamayı yalnızca bir süre çalışır durumda tutar; bu yüzden CommaView'u açık bırakın. Güncelleme CommaView ekranda değilken biterse bir bildirim bunu söyler.

      comma yüklemeye başlayana kadar **Güncellemeyi iptal et** onu durdurur ve comma'nızda hiçbir şey değişmez.
    screen: runtime-update-progress
  - id: reboot
    title: "Bitirmek için comma'yı yeniden başlatın"
    body: |
      Bir çalışma ortamı güncellemesinden sonra, CommaView ondan yeniden yayın yapmadan önce comma'nın yeniden başlatılması gerekir: openpilot CommaView'un yeni ekran kodunu yalnızca comma yeniden başladığında yükler. Uygulama onu asla kendiliğinden yeniden başlatmaz.

      Araç kapalıyken veya P konumundayken Ana sayfa'nın kartındaki **comma'yı yeniden başlat**'a veya iletişim kutusundaki **comma'yı şimdi yeniden başlat**'a dokunun. openpilot yaklaşık bir dakika durur. comma'nın kendisinden de yeniden başlatabilirsiniz: **Ayarlar → Cihaz → Yeniden başlat**.
check: "**Güncel** · Yeniden başlatmadan sonra Live View katmanıyla oynar."
fixes:
  - q: "“Bu comma'nın çalışma ortamı bu uygulamanın yüklediğinden daha yeni”"
    a: "CommaView'u güncelleyin, ardından yeniden deneyin. comma'da hiçbir şey değiştirilmedi."
  - q: "“Güncelleme gerekiyor”"
    a: "Bu uygulama ve bu comma'nın çalışma ortamı birbiri için yeterince yeni değil. Önce CommaView'u, ardından çalışma ortamını güncelleyin."
  - q: "“comma … sürümünü yüklemedi: CommaView'un listelemediği … çalıştırıyor”"
    a: "Önceki çalışma ortamı yüklü kaldı. [Listede olmayan fork’lar için seçenekleri](/tr/guides/forks#step-unlisted) inceleyin. [Kurulumda comma’nızı seçin](/tr/guides/setup#step-choose-comma) ve varsa **SSH ile yeniden yükle veya onar** seçeneğine dokunun."
  - q: "“Her başladığında araç yeniden çalıştırıldı, bu yüzden comma denemeyi bıraktı”"
    a: "Hareket nedeniyle yükleme başlangıcı beş kez kesilirse park edin ve **Yeniden dene** düğmesine dokunun."
  - q: "“Çalışma ortamı güncellemesi geri alındı”"
    a: "comma eski çalışma ortamını geri getirdi. Yeniden deneyin; yine başarısız olursa [bir destek paketi gönderin](/tr/guides/support-bundle)."
  - q: "“CommaView zaten bir çalışma ortamını güncelliyor veya kaldırıyor”"
    a: "Aynı anda tek bir çalışma ortamı işi çalışır. Bittiğinde yeniden deneyin."
  - q: "Güncellemeden sonra katman veya telemetri yok"
    a: "comma henüz yeniden başlamadı. Araç kapalıyken veya P konumundayken yeniden başlatın."
related: [releases, uninstall, another-phone]
---
