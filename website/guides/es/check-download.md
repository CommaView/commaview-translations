---
title: "Comprueba tu descarga de CommaView"
description: "Asegúrate de que la app CommaView que descargaste es justo la que publicamos: compara su suma de comprobación SHA-256 con la de my.commaview.com, en un ordenador o un móvil."
topic: account
order: 4
kind: reference
lede: "my.commaview.com muestra una suma de comprobación SHA-256 junto a cada descarga: una huella del archivo. Si el archivo que descargaste tiene la misma huella, es exactamente el archivo que publicamos y nada cambió por el camino. Es opcional y lleva un minuto."
updated: 2026-11-28
needs:
  - title: "La suma de comprobación de my.commaview.com"
    text: "Está bajo el botón de descarga en my.commaview.com, después de **SHA-256**: 64 letras y dígitos."
  - title: "El archivo que descargaste"
    text: "Normalmente en **Descargas**, con un nombre como `CommaView-1.2.3.apk` (una versión de desarrollo: `CommaView-Car-Test-…apk`)."
check: "El comando muestra **OK** (Mac, Linux) o **True** (Windows), o las dos sumas de comprobación son iguales, carácter a carácter. Después, instálala: [Configurar CommaView](/guides/setup)."
fixes:
  - q: "No coinciden"
    a: "No instales ese archivo. Bórralo, descárgalo de nuevo desde [my.commaview.com](https://my.commaview.com) y vuelve a comprobarlo. Comprueba que la versión del nombre del archivo es la que muestra la página. Si sigue sin coincidir, escríbenos desde **Feedback** en my.commaview.com."
  - q: "«No such file» o «cannot find path»"
    a: "El archivo no está donde lo busca el comando, o tiene otro nombre (una segunda descarga puede llamarse `CommaView-1.2.3 (1).apk`). Usa el nombre exacto del archivo, o arrastra el archivo a la ventana del terminal para escribir su ruta."
  - q: "¿Tengo que hacerlo?"
    a: "No. Android solo instala sobre un CommaView anterior apps firmadas con nuestra clave, y la app comprueba la suma de comprobación de cada actualización que descarga ella misma antes de ofrecer instalarla. Comprobar a mano la primera descarga es para quien quiera estar seguro."
related: [releases, setup]
---

## En un Mac

Abre **Terminal** (en Aplicaciones › Utilidades). Escribe esto, con el nombre de tu archivo y la suma de comprobación de my.commaview.com, y pulsa la tecla Retorno:

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

Muestra la suma de comprobación y el nombre del archivo. Compárala con la de my.commaview.com. O deja que el Mac las compare: pon la suma de comprobación de my.commaview.com en lugar de `<suma>` y mostrará `CommaView-1.2.3.apk: OK` cuando coincidan.

```sh
echo "<suma>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## En Linux

En un terminal:

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

O, para que compare por ti (muestra `OK`):

```sh
echo "<suma>  CommaView-1.2.3.apk" | sha256sum -c
```

## En Windows

Abre **PowerShell** (búscalo desde Inicio). Luego:

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

Muestra la suma de comprobación en mayúsculas: no pasa nada, las mayúsculas no importan. O, para que compare por ti (muestra `True`):

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<suma>"
```

## En un móvil Android

Android no tiene una herramienta propia para sumas de comprobación. Una app de sumas de comprobación de Google Play (busca «hash checker» o «checksum») lo hace: abre el APK en ella, elige **SHA-256** y pega la suma de comprobación de my.commaview.com para compararla.

En el móvil puedes saltártelo: la app comprueba ella misma cada actualización, y [Cómo funcionan las versiones de CommaView](/guides/releases#signed-and-matched) explica cómo se firman las versiones.
