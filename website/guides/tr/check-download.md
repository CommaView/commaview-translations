---
title: "CommaView indirmenizi denetleyin"
description: "İndirdiğiniz CommaView uygulamasının tam olarak yayımladığımız uygulama olduğundan emin olun: SHA-256 sağlama toplamını bilgisayarda veya telefonda my.commaview.com'dakiyle karşılaştırın."
topic: account
order: 4
kind: reference
lede: "my.commaview.com her indirmenin yanında bir SHA-256 sağlama toplamı gösterir: dosyanın parmak izi. İndirdiğiniz dosyanın parmak izi aynıysa, o dosya tam olarak yayımladığımız dosyadır, yolda hiçbir şey değişmemiştir. İsteğe bağlıdır ve bir dakika sürer."
updated: 2026-11-28
needs:
  - title: "my.commaview.com'daki sağlama toplamı"
    text: "my.commaview.com'da indirme düğmesinin altında, **SHA-256** ifadesinden sonradır: 64 harf ve rakam."
  - title: "İndirdiğiniz dosya"
    text: "Genellikle **İndirilenler** içindedir, adı `CommaView-1.2.3.apk` gibidir (bir geliştirme yapısı: `CommaView-Car-Test-…apk`)."
check: "Komut **OK** (Mac, Linux) veya **True** (Windows) yazdırır ya da iki sağlama toplamı her karakteriyle aynıdır. Ardından yükleyin: [CommaView'u kurun](/guides/setup)."
fixes:
  - q: "Eşleşmiyorlar"
    a: "O dosyayı yüklemeyin. Silin, [my.commaview.com](https://my.commaview.com) adresinden yeniden indirin ve tekrar denetleyin. Dosya adındaki sürümün sayfada gösterilen sürüm olduğunu denetleyin. Hâlâ eşleşmiyorsa my.commaview.com'daki **Feedback** üzerinden bize yazın."
  - q: "“No such file” veya “cannot find path”"
    a: "Dosya komutun baktığı yerde değil ya da başka bir adı var (ikinci bir indirmenin adı `CommaView-1.2.3 (1).apk` olabilir). Dosyanın tam adını kullanın veya yolunu yazmak için dosyayı terminal penceresine sürükleyin."
  - q: "Bunu yapmak zorunda mıyım?"
    a: "Hayır. Android, önceki bir CommaView'un üzerine yalnızca anahtarımızla imzalanmış uygulamaları yükler ve uygulama kendi indirdiği her güncellemenin sağlama toplamını, yüklemeyi önermeden önce denetler. İlk indirmeyi elle denetlemek, emin olmak isteyenler içindir."
related: [releases, setup]
---

## Mac'te

**Terminal**'i açın (Uygulamalar › İzlenceler içinde). Dosyanızın adı ve my.commaview.com'daki sağlama toplamıyla şunu yazın, ardından Return tuşuna basın:

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

Dosyanın sağlama toplamını ve adını yazdırır. my.commaview.com'dakiyle karşılaştırın. Ya da Mac karşılaştırsın: `<sağlama-toplamı>` yerine my.commaview.com'daki sağlama toplamını koyun; eşleştiklerinde `CommaView-1.2.3.apk: OK` yazdırır.

```sh
echo "<sağlama-toplamı>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## Linux'ta

Bir terminalde:

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

Ya da sizin yerinize karşılaştırması için (`OK` yazdırır):

```sh
echo "<sağlama-toplamı>  CommaView-1.2.3.apk" | sha256sum -c
```

## Windows'ta

**PowerShell**'i açın (Başlat'tan arayın). Ardından:

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

Sağlama toplamını büyük harflerle yazdırır: sorun değil, büyük harf fark etmez. Ya da sizin yerinize karşılaştırması için (`True` yazdırır):

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<sağlama-toplamı>"
```

## Android telefonda

Android'in kendi sağlama toplamı aracı yoktur. Google Play'den bir sağlama toplamı uygulaması (“hash checker” veya “checksum” diye arayın) bunu yapar: APK'yı onda açın, **SHA-256**'yı seçin ve karşılaştırmak için my.commaview.com'daki sağlama toplamını yapıştırın.

Telefonda bunu atlayabilirsiniz: uygulama her güncellemeyi kendisi denetler ve [CommaView sürümleri nasıl çıkar](/guides/releases#signed-and-matched) sürümlerin nasıl imzalandığını anlatır.
