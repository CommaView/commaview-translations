---
title: "Sürüşten klip oluşturun"
description: "Park ettikten sonra comma’da hâlâ bulunan videodan bir bölüm seçip telefonunuzda kırpın."
topic: recordings
order: 1
kind: walkthrough
lede: "Park ettikten sonra comma’da hâlâ bulunan videodan bir bölüm seçip telefonunuzda kırpın. [Canlı kopya](/tr/guides/live-copy) kaydetmemiş olsanız da klip oluşturabilirsiniz."
parked: true
updated: 2026-12-26
steps:
  - id: choose
    title: "Sürüşler"
    body: "Önce park edin. comma açık, eşleştirilmiş telefon aynı ağda kalsın. **Sürüşler** sekmesini açın."
    screen: drives-list
  - id: start
    title: "Sürüşü bulun"
    body: "Tarih ve saate göre sürüşü seçin. Önizleme için parmağınızı zaman çizelgesinde sürükleyin."
    screen: drive-editor
  - id: recording
    title: "Kaydedilen bir anı kullanın"
    body: "Bir yolcu [Live View](/tr/guides/live-view#step-controls) videosuna iki kez dokunarak bir anı işaretleyebilir. Park ettikten sonra sürüşte **Kaydedilen** olarak işaretli ana dokunarak o anın çevresinde bir klip oluşturun."
    screen: phone-live-view-save-moment
  - id: make-replay
    title: "Başlangıcı ve sonu ayarlayın"
    body: "Kayıtlı an yoksa sahneye gidip **… konumunda yeni klip** düğmesine dokunun. Seçimin iki ucundaki tutamaçları sürükleyin. HUD için en fazla 10 dakika seçin."
    screen: clip-trim
  - id: export
    title: "Dışa aktar"
    body: "Günlük eksikse ve görüntü hâlâ varsa yalnızca yol videosunu dışa aktarın. **1 klibi dışa aktar** düğmesine dokunun. **Görüntü** → HUD ile / Yalnızca yol videosu\n\n**Dosyalar** → Klip başına bir dosya / Tek dosya hâlinde\n\nHUD ile tek dosyada birleştirilen klipler sürüşün en fazla 12 dakikalık kısmından gelebilir. Klip başına bir dosya olarak dışa aktarın veya yalnızca yol videosunu seçin.\n\nBaşlatmak için **Dışa aktar** düğmesine dokunun."
    warn: "HUD içeren bir klip aracın içini gösterebilir. **Sürücü kamerası** seçeneği Live View ayarını kullanır. Araç içini göstermemek için dışa aktarmadan önce bu seçeneği kapatın."
    screen: clip-export
  - id: watch
    title: "Klipler"
    body: "İşlem bitince **Sürüşler › Klipler** bölümünü açıp videoya dokunun. [Klibi paylaşın](/tr/guides/export-share#step-actions)"
    screen: drives-clips
check: "Seçtiğiniz bölüm oynatılır."
fixes:
  - q: "Henüz sürüş yok"
    a: "Filtre sürüşü gizliyorsa **Tüm sürüşleri göster** düğmesine dokunun. Bağlantıyı kontrol edin ve istenirse comma’da CommaView’u güncelleyin."
related: [export-share, live-copy, live-view]
---
