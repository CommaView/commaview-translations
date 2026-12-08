---
title: "CommaView 0.0.167: her üyeye navigasyon, aracınızın fotoğrafı ve açık tema"
description: "CommaView 0.0.167 navigasyonu her üyeye açıyor; comma'ya gönder ve harita uygulamalarından paylaşılan yerlerle. Aracınızın fotoğrafını comma'da tutuyor, açık tema ekliyor."
date: 2026-11-28
slug: commaview-0-0-167-navigation-car-photo-light-theme
tags:
  - navigation
  - light theme
  - languages
  - openpilot
heroLabel: "Sürüm notları"
draft: false
---

CommaView 0.0.167 Beta'daki herkes için yayında. **Navigasyon** erken erişimden çıkıp her üyeye açıldı; kendi navigasyonu olan fork'lar için **comma'ya gönder** ve Google Maps ya da Apple Maps'ten paylaşılan yerlerle. **Aracınızın fotoğrafı** eşleşmiş her telefon için comma'da tutuluyor, CommaView'un bir **açık teması** var ve Live View, openpilot 0.11.3'ün yeni comma four ekranını ve sunnypilot'un en yeni sürümünü izliyor.

`v0.0.63-beta` çalışma ortamıyla geliyor. Önce CommaView'u güncelleyin, sonra uygulama sunduğunda çalışma ortamını uygulamadan güncelleyin ve uygulama istediğinde comma'yı yeniden başlatın. 0.0.166'daki her şeyi içerir.

## Her üyeye navigasyon

Navigasyon artık bir bayrağın arkasında değil: giriş yapmış her üye Nereye?, arama, rota önizlemesi ve Live View'da adım adım yönlendirme alıyor.

**Rotalar için kendi Stadia Maps anahtarınız gerekir**; Ayarlar › Haritalar ve navigasyon'dan eklenir (**Stadia Maps'ten anahtar alın** onların kayıt sayfasını açar). CommaView artık kendine ait bir anahtarla rota hesaplamıyor. Sizinki olmadan Nereye?, arama, yerler ve comma'ya gönder yine çalışır; rota önizlemesi de **Anahtarınızı ekleyin** ile bir anahtar eklemenizi söyler. Anahtarınız telefonunuzda mühürlü durur, yedeklere girmez ve yalnızca Stadia Maps'e gider.

- **Bir harita uygulamasından paylaşılan yer.** Google Maps'ten veya Apple Maps'ten bir yeri CommaView'a paylaşın; Ana sayfa onun rota önizlemesini comma'nın kartında açar. Konumu olmayan bir adres, içine yazılmış hâlde Arama'yı açar; kısa bağlantılar önce yere kadar izlenir.
- **comma'ya gönder.** Rota önizlemesinde Başlat'ın altında; comma'nızın fork'unun hedef alan kendi navigasyonu olduğunda: StarPilot, carrotpilot ve openpilot'un navigasyonu (alfa). Önce sorar ve fork'un şu anki ayarlarıyla bir rotayla sürüşe ne yaptığını söyler (StarPilot virajlar için yavaşlayabilir; carrotpilot kendi kendine dönebilir), sonra yeri gönderir ve fork kendi rotasını planlar. openpilot'un navigasyonu (alfa) kapalıysa **Navigasyonu (alfa) aç** onu açar; fork'un rota hesaplayacak bir şeyi yoksa **Mapbox anahtarınızı gönderin** kendi anahtarınızı fork'un okuduğu yere koyar. Yolculuğu bitirmek comma'nın hedefini siler.
- **Her yolculuğu bu comma'ya gönder.** comma'ya gönder'in altında, her comma için bir anahtar: fork'un sürüşe yaptığını kabul ettiğinizde, başlattığınız her yolculuk ona gönderilir ve bitince silinir. Fork'un ayarları sonradan sürüşe daha fazlasını yaparsa, yeniden onaylayana kadar gönderim duraklar.
- **Sizin dilinizde yönlendirme.** Dönüş kartı ve ses; Almanca, İspanyolca, Fransızca, Japonca, Korece, Portekizce, Türkçe, Ukraynaca veya Basitleştirilmiş Çince konuşur, sizin mesafe birimlerinizle. Rota hizmetlerinde Tayca ve Geleneksel Çince yok; bu yüzden orada yönlendirme İngilizce kalır ve Ayarlar › Haritalar ve navigasyon bunu söyler. Sesle Nereye? uygulamanın dilinde dinler.
- **Her harita için tek bir Harita teması.** Ayarlar › Haritalar ve navigasyon › Harita teması artık uygulamanın çizdiği her haritayı ayarlıyor. Yeni seçeneği **Uygulamayla aynı**, başlangıç ayarıdır.

comma'ya hedef göndermek için `v0.0.63-beta` çalışma ortamı gerekir. comma'ya gönder, desteklediği her fork'ta henüz sürülmedi; sizinkinde nasıl çalıştığını bize söyleyin.

## Aracınızın fotoğrafı

Cihaz ayarları'nda aracın resmindeki kalem, kendi aracınızın bir fotoğrafını seçer. Fotoğraf comma'da saklanır; böylece onunla eşleşmiş her telefon aynı resmi gösterir ve her telefon comma uzaktayken kullanmak için bir kopya tutar. **CommaView'in resmini kullan** bizimkine geri döner.

- Değiştirmek için comma'nın bağlı olması ve `v0.0.63-beta` çalışma ortamı gerekir. comma uzaktayken kalem bunu söyler.
- Aracın yandan veya önden dörtte üç açıyla, tamamı kadrajda olan yatay bir fotoğrafı karta en iyi oturur. Menü bunu söyler.
- Fotoğraf, konumu ve diğer kamera ayrıntıları olmadan saklanır. comma onu aracın bir özetiyle (hash) tanır; böylece VIN'iniz ona asla ulaşmaz. En fazla 8 aracın fotoğrafını tutar ve sürüşler için yeri azken yenisini reddeder.
- Bir telefonda bir comma'yı unutmak, o telefonun kopyasını siler.

## Açık tema

Ayarlar › Ekran › **Tema**: varsayılan olan **Otomatik**, comma'nızın bulunduğu yerde gün doğumundan gün batımına kadar açık, gece koyudur. **Telefonla aynı**, **Açık** ve **Koyu** adlarının söylediğini yapar. Video ve haritaların üzerine çizilenler her iki temada da koyu kalır.

## openpilot 0.11.3 ve sunnypilot 2026.003

- **comma four'da openpilot 0.11.3.** openpilot 0.11.3, comma four'un ekranını yeniden tasarladı: solda sürücü simgesi, boylamsal kontrol göstergesi ve direksiyonla siyah bir yan panel, sağında kamera. Live View artık comma'nızın çalıştırdığı sürümü izliyor; 0.11.3'teki bir comma yeni görünümü gösterir, önceki sürümler eskisini korur.
- **sunnypilot 2026.003.** openpilot 0.11.3 üzerine kurulu en yeni sunnypilot sürümünde, comma 3X'te deneysel mod düğmesi yok; sunnypilot'un kendi ekranında da artık yok. sunnypilot'un önceki sürümleri ve onun önceki ekranını kullanan fork'lar eskisi gibi görünür.

İkisi de henüz CommaView ile sürülmedi. Çalışma ortamı, openpilot 0.11.3'ün yeni düzenine karşı derleniyor ve denetleniyor.

## 0.0.167'de ayrıca

- **Durum çubuğunu göster.** Ayarlar › Ekran › Durum çubuğunu göster, tüm ekranı kullanmak yerine Live View'un üstünde telefonun saatini gösterir.
- **Önce çalışma ortamı güncellemesi.** comma'nızın bir çalışma ortamı güncellemesi olduğunda, Ana sayfa'daki kartı Nereye?'den önce gelir.
- **Erişimi yenile olmadan yeni özellikler.** Uygulama, hesabınız için açılanları kendisi alır: bir güncellemeden sonra ilk açılışta ve sonrasında en fazla 10 dakikada bir.
- **comma'nın ekranından eşleştirme.** CommaView'un sunnypilot fork'unu çalıştıran bir comma'da, comma'daki Ayarlar › CommaView tek kullanımlık bir kod gösterir: CommaView'da tarayın ya da comma'nın adresiyle birlikte yazın. Bir kez ve 10 dakika boyunca çalışır. `v0.0.63-beta` çalışma ortamıyla CommaView'un sunnypilot fork'u sunnypilot olarak yüklenir.
- **Sayılar dilinizin yazdığı gibi**: Almanca, Fransızca, İspanyolca, Portekizce, Türkçe ve Ukraynacada "1,2 GB" ve "1,2 km". Daha az İngilizce kelime kaldı ve çeviriler daha iyi okunuyor.
- 16 yeni araç için **araç resimleri**, ikisi de yeniden çizildi.
- **Katman paketleri** vitesi çizebiliyor, kendi yazı tiplerini kullanabiliyor, uygulamanın temasını izleyebiliyor ve yolun eğrisini çizebiliyor. Paket stüdyosu telefonda çalışıyor.

## Erken erişim

Kendi Mapbox hesabınızdan rotalar (canlı trafikle), X, Twitch, Kick ve Facebook'a canlı yayın, FrogPilot ve KisaPilot için Yalnızca video, Fork ayarları, katman paketi oluşturma ve Surround, sınırlı bir test grubu için özellik bayraklarının arkasında kalıyor. Test etmeye yardım etmek isterseniz [Discord](https://discord.gg/UuMhz9K8ft) sunucumuzdan bize ulaşın ve sürüşlerinizde nasıl çalıştıklarını anlatmaya hazır olun.

## Nasıl güncellenir

CommaView yalnızca davetle katılınan bir Beta'da. Davetliyseniz uygulama 0.0.167'yi kendisi sunar. CommaView'u, sonra comma'nızın çalışma ortamını uygulamadan güncelleyin ve istendiğinde comma'yı yeniden başlatın.

## Daha fazlası

- [Navigasyon](/tr/guides/navigation)
- [Hangi openpilot fork'ları CommaView ile çalışıyor](/tr/forks)
- Her sürümde [Yenilikler](/tr/whats-new)

CommaView resmî değildir; comma.ai, sunnypilot, StarPilot, carrotpilot veya adı geçen diğer fork'larla bağlantılı değildir. Beta yazılımıdır ve bir güvenlik sistemi değildir: dikkatinizi asla sürüşten dağıtmasına izin vermeyin.
