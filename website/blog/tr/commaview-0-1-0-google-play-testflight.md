---
title: "CommaView 0.1.0: Google Play, iPhone ve iPad için TestFlight ve fork'unuzun ayarları"
description: "CommaView 0.1.0 üyeleri Google Play'e ve iPhone ile iPad'de TestFlight'a taşıyor, fork'unuzun ayarlarını herkese açıyor ve hiç işlenmeyen kayıtları düzeltiyor."
date: 2026-12-06
slug: commaview-0-1-0-google-play-testflight
tags:
  - google play
  - fork settings
  - iphone
  - recordings
  - runtime
heroLabel: "Sürüm notları"
draft: false
---

CommaView 0.1.0 Beta'daki herkes için yayında. Üyeler artık CommaView'u Android'de **Google Play**'den, iPhone ve iPad'de **TestFlight**'tan alıyor ve mağazalar onu güncel tutuyor. **Fork'unuzun ayarları** herkes için Cihaz ayarları'nda ve fork'unuzun kendi ekranının izin verdiği ölçüde araç açıkken de değişiyor. **Hiç işlenmeyen kayıtları** ("invalid source snapshot clock") düzeltiyor; çalışma ortamı da açılışta openpilot'un video kodlayıcılarının oturmasını bekliyor.

`v0.0.64-beta` çalışma ortamıyla geliyor. Önce CommaView'u güncelleyin, sonra uygulama sunduğunda çalışma ortamını uygulamadan güncelleyin ve uygulama istediğinde comma'yı yeniden başlatın. 0.0.167'deki ve 0.0.168'in alfasındaki her şeyi içerir.

Mağazalara geçişle sürüm numarası 0.0.168'den 0.1.0'a atlıyor. Bundan sonra bir yama sürümü (0.1.1, 0.1.2) düzeltmelerdir, bir sonraki ara sürüm (0.2.0) yeni özellikler getirir.

## Google Play ve TestFlight

[my.commaview.com](https://my.commaview.com) adresinde giriş yapın: **Get the app**, mağazalardaki bağlantılarınızı gösterir; Android'de Google Play'in testi, iPhone ve iPad'de TestFlight, her biri için ne yapmanız gerektiğiyle. Sitemiz artık uygulamayı indirme olarak sunmuyor.

- **Android'de** CommaView'u Google Play yükler ve günceller. Uygulamanın güncelleme bildirimi kalır ve Google Play'i açar. Google Play test kullanıcılarını Google hesaplarıyla davet eder; bu yüzden Google adresi olmayan bir hesap önce **Google hesabı ekle**'yi görür.
- **Sitemizden mi yüklemiştiniz?** Uygulamanız siteden son bir güncelleme sunar; bu güncelleme **CommaView Google Play'e taşınıyor** ekranını gösterir. Aynı uygulamadır: Play onu yerinde günceller; comma'larınız, ayarlarınız ve kayıtlarınız kalır.
- **iPhone ve iPad'de** CommaView'u TestFlight yükler. Ortak tek bir koddan gelen aynı uygulamadır ve Android'dekinden daha yenidir: eksik veya yanlış olanı [Discord](https://discord.gg/UuMhz9K8ft)'tan veya Sorun bildir'den bize söyleyin.
- **İkisinde de test edin.** Bir platformdaki üye, diğerini hesap sayfasından isteyebilir.
- Her platformda Google, Apple veya bir e-posta koduyla **giriş yapın**. Her telefonda aynı şekilde giriş yapın: e-postanızı gizleyen bir Apple girişi veya e-postası Google hesabınızınkiyle aynı olmayan bir Apple Kimliği ayrı bir hesap oluşturur.

[Gizlilik politikası](/privacy), sizi içeri almak için Google'ın ve Apple'ın neler aldığını anlatır.

## Fork'unuzun ayarları

Sürüş yazılımınızın kendi ayarları Cihaz ayarları'nda, onun adı altında: **sunnypilot ayarları**, **StarPilot ayarları** vb. Test kullanıcılarıyla başladılar ve artık herkes için açık. CommaView onları fork'un tarif ettiği gibi gösterir ve comma her değişikliği denetler.

- **Araç açıkken.** `v0.0.64-beta` çalışma ortamıyla bir ayar artık araç açıkken kilitlenmiyor: her biri fork'un kendi ekranını izler; fork'un kilitlediği yerlerde "Yalnızca araç kapalıyken" veya "Yalnızca openpilot kapalıyken" ile işaretlenir, geri kalanı hemen değişir.
- **Bekleyen değişiklikler.** Aracın henüz alamayacağı bir değişiklik comma'da bekler ve araç izin verdiğinde, örneğin park ettiğinizde yapılır. Bir kart, bekleyenleri Geri al ile birlikte gösterir.
- **Önce soran değişiklikler.** Sürüşü veya gizliliği etkileyen bir değişiklik, siz onaylamadan önce ne yaptığını söyleyen bir sayfa açar.
- **Yedekler.** Fork'unuzun ayarlarını yedekleyin ve geri yükleyin; yalnızca telefonunuzda saklanır.
- **Büyük ekranlar.** Bir tablette veya aracın ekranında menü, açtığınız sayfanın yanında solda kalır.

CommaView'un listelediği her fork'un ayarları bu şekilde sınıflandırıldı. Sizinkilerden biri fork'un kendi ekranından farklı davranırsa [Discord](https://discord.gg/UuMhz9K8ft)'tan bize söyleyin.

## İşlenmeyen kayıtlar

Bir kayıt her seferinde "invalid source snapshot clock" ile "İndiriliyor"da durabiliyordu; çoğunlukla comma yeniden başladıktan sonraki ilk sürüşte yapılmış olanlar. comma, aracın ayrıntılarını kayda zaman olmadan kaydediyordu ve uygulama tüm kaydı reddediyordu. CommaView artık bu kayıtları, comma'nızda zaten olanlar dahil, işliyor; `v0.0.64-beta` çalışma ortamı da onları artık bu şekilde kaydetmiyor.

## Daha sağlam bir çalışma ortamı

- **Açılıştan sonra video.** Bazı açılışlarda openpilot'un video kodlayıcısı başladıktan birkaç saniye sonra geride kalıyor ve açılışın geri kalanında duruyordu; böylece Live View'un ve openpilot'un kendi kayıtlarının yeniden başlatmaya kadar videosu olmuyordu. En çok bir çalışma ortamı güncellemesinden sonraki ilk açılışta görüldü. Çalışma ortamı artık açılışta, başlamadan önce kodlayıcılar düzenli çalışana kadar (ya da openpilot sürüş dışı olana veya 2 dakika geçene kadar) bekliyor. Bunun sorunu çözdüğünü düşünüyoruz; bir açılıştan sonra Live View siyahsa Ayarlar › Destek ve tanılama'dan bir rapor gönderin.
- **Daha sağlam hizmetler.** Açılamayan bir yayın portu artık video köprüsünü çökertmiyor, başarısız olan bir telemetri bağlantısı her izleyiciyi beraberinde götürmek yerine tek başına kapanıyor ve günlük döndürme, döndürürken yazılanları artık kaybetmiyor.
- **Son telefonu kaldırmak.** comma'nın son telefonu kaldırılamadığında CommaView'a artık bu söyleniyor, kaldırılmış gibi göstermek yerine.
- **openpilot'un en yeni staging'i.** openpilot'un staging yapıları Deneysel mod ayarını bilerek kaldırdı; CommaView da orada onu gizliyor.

## 0.1.0'da ayrıca

- **Android 16.** Uygulama, Google Play'in istediği gibi Android 16'yı hedefliyor.
- **Tekrar oynatmayı dışa aktarma.** HEVC kodlayıcısı olmayan bir telefon H.264 olarak dışa aktarır, dolu bir telefon da "Yeterli boş alan yok" der.
- **Raporlar hangi yapının gönderdiğini** ve hangi sistemden geldiğini söylüyor; böylece bir TestFlight yapısını diğerinden ayırt edebiliyoruz.

## Erken erişim

Kendi Mapbox hesabınızdan rotalar, X, Twitch, Kick ve Facebook'a canlı yayın, FrogPilot ve KisaPilot için Yalnızca video, katman paketi oluşturma ve Surround, sınırlı bir test grubu için özellik bayraklarının arkasında kalıyor. Test etmeye yardım etmek isterseniz [Discord](https://discord.gg/UuMhz9K8ft) sunucumuzdan bize ulaşın ve sürüşlerinizde nasıl çalıştıklarını anlatmaya hazır olun.

## Nasıl güncellenir

CommaView yalnızca davetle katılınan bir Beta'da. Davetliyseniz [my.commaview.com](https://my.commaview.com) adresinde giriş yapın ve telefonunuz için **Get the app**'teki adımları izleyin; sitemizden yüklenmiş bir uygulama son güncellemesini kendisi sunar ve nereye gideceğinizi söyler. Ardından comma'nızın çalışma ortamını uygulamadan güncelleyin ve istendiğinde comma'yı yeniden başlatın.

## Daha fazlası

- [CommaView sürümleri nasıl çıkıyor](/tr/guides/releases)
- [Hangi openpilot fork'ları CommaView ile çalışıyor](/tr/forks)
- Her sürümde [Yenilikler](/tr/whats-new)

CommaView resmî değildir; comma.ai, Google, Apple veya adı geçen fork'larla bağlantılı değildir. Beta yazılımıdır ve bir güvenlik sistemi değildir: dikkatinizi asla sürüşten dağıtmasına izin vermeyin.

Google Play ve Google Play logosu Google LLC'nin ticari markalarıdır. TestFlight, iPhone ve iPad Apple Inc.'in ticari markalarıdır.
