---
title: "Live View'un gösterdiğinin canlı kopyasını kaydedin"
description: "Yolu ve sürüş ekranını telefonunuza MP4 olarak kaydetmek için Live View’da Kaydet’e dokunun. Kaydetme tamamlanınca kopyayı izleyebilirsiniz."
topic: recordings
order: 2
kind: walkthrough
lede: "Yolu ve sürüş ekranını telefonunuza MP4 olarak kaydetmek için Live View’da **Kaydet**’e dokunun. Park ettikten sonra bir bölümü saklamak için [Sürüşler’de klip oluşturun](/tr/guides/record#step-make-replay)."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View çalışıyor"
    text: "Telefonunuzda, comma'nızla eşleştirilmiş CommaView. Henüz değil mi? [CommaView'u kurun](/tr/guides/setup)."
howItWorks:
  - title: "Live View"
    text: "Her zamanki gibi yolu ve sürüş ekranını çizer."
    edge: "siz sürerken"
  - title: "Telefonunuz"
    text: "Live View'un çizdiğini saniyede 20 karede bir MP4'e kodlar."
  - title: "Kayıtlar"
    text: "Kaydetme tamamlanınca kopyayı izleyebilirsiniz."
steps:
  - id: choose
    title: "Ayarlar › Kayıtlar › Depolama"
    body: |
      **Ayarlar**'a, ardından **Kayıtlar**'a dokunun. 720p'de saatte yaklaşık 1,4 GB, 1080p'de saatte 2,3 GB. Canlı kopya her zaman 500 MB boş bırakır.
  - id: quality
    title: "Kalitesini ve sesini seçin"
    body: |
      **Canlı kopya kalitesi**, siz **1080p** seçene kadar **720p**'dir. **Ses**, bir mikrofon seçmedikçe kapalıdır: comma'nınki veya bu telefonunki. Ayarlar › Canlı yayın'daki Ses ile aynıdır.

      [Browser View](/tr/guides/browser-view#step-start) sessiz kalır. İlk başlayan yayın veya canlı kopya seçilen sesi kullanır. Ses olmadan başladıysanız Browser View açıkken sessiz yayını ve kaydı durdurun, bir mikrofon seçip yeniden başlatın.

      Mikrofonla yayın yaparken yayın sayacına dokunarak [Yayın kontrolleri](/tr/guides/go-live#step-go) menüsünü açın. **Sesi kapat** ile yayını ve kopyayı sessize alın. Aramadan sonra sesi açmak için **Sesi aç** düğmesine dokunun.
    note: "Canlı kopya Live View'un gösterdiğini gösterir; **Sürücü kamerası** açıkken sürücü kamerası küçük penceresi de dahil. Sürücü kamerasını dışarıda tutmak için Live View'da Sürücü kamerasını kapatın. [Kayda başlamadan önce kamerayı seçin. Kayıt başlayınca kontroller kilitlenir.](/tr/guides/live-view#step-controls)"
  - id: record
    title: "Live View'da Kayıt'a dokunun"
    body: |
      Araç açık ve hâlâ P konumundayken **Live View**'u açın ve **Kayıt**'a dokunun. Sayaç başlar. Durdurmak için Kayıt'a yeniden dokunun.

      Android'de uygulama değiştirdiğinizde veya telefonu kilitlediğinizde de zamanlayıcısı ve **Durdur** olan **Canlı kopya kaydı yapılıyor** bildirimiyle kaydetmeye devam eder. iPhone ve iPad'de önce Ayarlar › Kayıtlar'da **Ekran kapalıyken çalışmaya devam et**'i açın: CommaView kayıt yaparken telefonun konumunu kullanır ve böylece ekran kapalıyken veya başka bir uygulama öndeyken çalışmayı sürdürür. Live View'u kapatmak onu sonlandırır.
    warn: "Kaydı yola çıkmadan önce başlatın veya bir yolcuya bırakın. Sürerken CommaView'da dokunarak gezinmeyin."
    screen: phone-live-view-save-moment
  - id: find
    title: "Kayıtlar'da bulun"
    body: |
      **Kayıtlar** bölümünde sürüş gününü bulun. Kopya kaydedilince süreyi ve dosya boyutunu kontrol edin.
    screen: phone-recordings
  - id: watch
    title: "İzleyin, paylaşın veya silin"
    body: |
      İzlemek için kopyaya dokunun. Bilgilerine **Sürüm** (**Canlı kopya**), **Kalite** ve **Ses** eklenir. [Kayıt işlemleri](/tr/guides/export-share#step-actions)
check: "Kopya kaydedilir kaydedilmez Kayıtlar'da oynar ve izleme ekranındaki **Sürüm** **Canlı kopya** der."
fixes:
  - q: "Canlı kopya için yeterli alan yok"
    a: "Telefonunuzda yer açın veya şu ayardan kayıt konumunu değiştirin. **Ayarlar › Kayıtlar › Depolama**"
  - q: "“Canlı kopya durdu: bu telefon neredeyse dolu. Kayıtlar'a kaydedildi; her zaman 500 MB boş bırakır.”"
    a: "Kaydedilenler saklanır. Bir sonraki sürüşten önce biraz yer açın."
  - q: "“Canlı kopya durdu: bir dakikadır comma'dan video yok. Kaydedilenler Kayıtlar'da saklandı.”"
    a: "Telefon bir dakikalığına comma'yı kaybetti, bu yüzden kopya bitti. Telefonunuzun comma'nın Wi‑Fi'ında veya hotspot'unda kaldığını kontrol edin. [CommaView comma'nızı bulamıyor](/tr/guides/comma-not-found) sayfasına bakın."
  - q: "“Bu canlı kopya, bir dosyanın alabileceği en fazla boyut olan 3,5 GB'a ulaştı: Kayıtlar'da yeni bir kopyada devam ediyor.”"
    a: "Hiçbir şey kaybolmaz: sürüş, Kayıtlar'da kendi satırı olan ikinci bir canlı kopyada devam eder."
  - q: "Satır “Kaydetmek için 1,2 GB boş alan gerekiyor” diyor"
    a: "Satırda belirtilen kadar yer açın. CommaView parçaları saklar ve yer açıldığında otomatik olarak birleştirir."
  - q: "**Kaydedildi** bilgisi “Uygulama kapandıktan sonra kurtarıldı: son dakikası eksik olabilir” diyor"
    a: "Uygulama kayıt sırasında kapandı, bu yüzden kopya yazılanlardan bir araya getirildi: son dakikaya kadarı hariç her şey."
  - q: "“CommaView yalnızca ekrandayken yayın ve kayıt yapmaya devam edebilir: Android arka planda çalışmasına izin vermedi.”"
    a: "Bu Android'in mesajıdır: Android, CommaView'un arka planda çalışmasını engelledi. Kayıt yaparken Live View'u ekranda tutun."
related: [record, export-share, go-live]
---

## Canlı yayındayken

Canlı kopya ve [canlı yayın](/tr/guides/go-live#her-yayının-bir-kopyasını-tutun) tek bir kodlayıcıyı paylaşır. Yayın sırasında başlatılan bir kopya yayının kalitesine sahiptir. Ayarlar › Kayıtlar'daki **Her canlı yayını kaydet**, her canlı yayının gönderildiği hâliyle bir MP4'ünü Kayıt olmadan tutar. Yayının sesini kapatırsanız kopyanın da sesi kapanır. Yayın bittikten sonra bile kayıt durana kadar kopya sessiz kalabilir. Mikrofon seçiminiz korunur.

## Gizlilik

CommaView kopyayı internete yüklemez veya eşleştirilmiş diğer telefonlarla paylaşmaz. **CommaView'a gönder…** bir sürüş için comma'nın kendi verilerini gönderir, asla bir canlı kopyayı değil. Ses yalnızca bir mikrofon seçtiyseniz, sürücü kamerası yalnızca Sürücü kamerası açıkken kopyadadır.

## Güvenlik

Ayarlarınızı seçmeyi ve Kayıt'ı başlatmayı park hâlinde yapın. Sürerken CommaView'u kullanmayın: openpilot'un istediği gibi gözünüz yolda, elleriniz direksiyonda olsun.
