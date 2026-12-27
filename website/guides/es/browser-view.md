---
title: "Muestra Live View en el navegador de tu coche"
description: "Browser View · El teléfono envía Live View por Wi-Fi local a un navegador compatible del coche. No hace falta instalar nada en el coche."
topic: screens
order: 2
kind: walkthrough
lede: "El teléfono envía Live View por Wi-Fi local a un navegador compatible del coche. No hace falta instalar nada en el coche."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View funciona"
    text: "CommaView en tu teléfono Android, iPhone o iPad, emparejado con tu comma. ¿Aún no? [Configurar CommaView](/es/guides/setup)."
  - title: "Un navegador en el coche"
    text: "Un Tesla, otro coche con navegador web, o una tablet o un portátil en el coche."
  - title: "Una sola red"
    text: "El coche y tu comma en el punto de acceso de tu teléfono, o en cualquier red que compartan los tres."
howItWorks:
  - title: "Tu comma"
    text: "Envía Live View a tu teléfono, como siempre."
  - title: "Tu teléfono"
    text: "Sirve la imagen como una página web, protegida por un código de ocho dígitos."
    edge: "punto de acceso"
  - title: "El navegador del coche"
    text: "Abre la página: 20 fotogramas por segundo, 720p o 1080p, hasta cuatro navegadores."
steps:
  - id: hotspot
    title: "Una sola red"
    body: |
      Comprueba en los ajustes de Wi-Fi del coche que está en la misma red que el teléfono y el comma. [Conectar en el coche sin el Wi‑Fi de casa](/es/guides/connect-in-the-car#step-network)
  - id: start
    title: "Inicia Browser View desde Detalles en Live View"
    body: |
      [Live View](/es/guides/live-view#step-details) → **Detalles** → **Browser View**

      En **Detalles**, toca **Browser View**. Lee la tarjeta del panel que se abre y toca **Iniciar** abajo.
    screen: live-view-browser-view
  - id: vpn
    title: "Espera el enlace corto"
    body: |
      Espera a que el teléfono configure el certificado para HTTPS local. Abre **Detalles** para ver las direcciones directas y el estado de conexión.
    screen: live-view-browser-view-on
  - id: open
    title: "Escribe el enlace corto en el navegador del coche"
    body: |
      La tarjeta muestra un enlace corto con tu código de ocho dígitos, como `commaview.app/48291374`. Escríbelo en el navegador del coche y toca **Abrir**. Con el coche conectado a internet y CommaView con la sesión iniciada, la página encuentra tu teléfono y abre Live View por una conexión segura.
    warn: "**¿Sin internet en el coche?** El enlace corto lo necesita. Usa en su lugar la dirección propia del teléfono: consulta [Sin internet en el coche](#sin-internet-en-el-coche)."
    screen: live-view-browser-view-row
  - id: bookmark
    title: "Guarda la página en marcadores"
    body: |
      La dirección de la página no cambia, así que la próxima vez, con el coche conectado a internet, abre el marcador en lugar de escribir el enlace corto. Un código nuevo invalida el marcador anterior.
check: "Comprueba que la imagen se mueve y consulta el número de navegadores y los fps en **Detalles**. `Chrome · H.264 over HTTPS via the LAN name · 20 fps`. **Detener** termina Browser View."
fixes:
  - q: "«Esperando el navegador del coche» y no se abre nada"
    a: "Comprueba en los ajustes de Wi-Fi del coche que está en la misma red que el teléfono y el comma. [Conectar en el coche sin el Wi‑Fi de casa](/es/guides/connect-in-the-car#step-network)"
  - q: "«Activa el punto de acceso de este teléfono»"
    a: "El teléfono no está ni en un Wi‑Fi ni en un punto de acceso que el coche pueda compartir. La dirección aparece en los 5 segundos siguientes a que se active cualquiera de los dos."
  - q: "Un aviso que no puedes saltar"
    a: "Usa el enlace corto con el coche conectado a internet, o la imagen básica ([Sin internet en el coche](#sin-internet-en-el-coche))."
  - q: "La imagen se detiene en D"
    a: "El coche puede detener la imagen (`0 fps · hidden`). Indica el modelo y la versión del software en el informe. [Enviar un paquete de soporte](/es/guides/support-bundle#step-keep-diagnostics)"
related: [car-screens, ai-box, go-live]
blogPost: commaview-0-0-166-languages-browser-view
---

## Sin internet en el coche

**Browser View** → **Detalles**

Usa solo direcciones del teléfono. HTTPS puede mostrar un aviso de certificado. HTTP ofrece una imagen básica sin cifrado. Úsalo solo en una red de confianza.

## Opciones de la tarjeta

- **Imagen de Browser View: 720p o 1080p.** 1080p es más nítida y exige más al teléfono y al punto de acceso. 720p mientras no elijas otra.
- **Iniciar con Live View.** Browser View empieza cada vez que se abre Live View. Si lo detienes, sigue detenido hasta que Live View vuelva a abrirse.
- **Código nuevo.** Crea un código nuevo de ocho dígitos, para que deje de funcionar una dirección que otra persona vio. Abre la nueva dirección en el coche.
- **Controles en el coche.** Arrastra el menú inferior derecho. Fit muestra toda la imagen y Fill puede recortar los bordes. Oculta o recupera los controles y usa la pantalla completa si está disponible. Con los controles activos, toca dos veces la imagen para guardar un momento. [Grabar un viaje desde Live View](/es/guides/record#step-recording)
- **La cámara del conductor** también se ve en el coche mientras **Cámara int.** está activada en Live View.

## Mientras funciona

- **En Android, Browser View sigue funcionando con el teléfono bloqueado** o en otra app. Su notificación dice «Mostrando Live View en Browser View», y su **Detener** lo termina.
- **En iPhone y iPad, Browser View funciona mientras CommaView está en pantalla.** Para que siga con el teléfono bloqueado o en otra app, activa **Seguir funcionando con la pantalla apagada** en Ajustes › Transmisión en vivo: CommaView usa entonces la ubicación del teléfono mientras Browser View funciona.
- **Salir de Live View lo termina**, igual que termina Transmitir y las copias en vivo.
- Browser View no tiene sonido. Una nueva emisión o copia en directo puede usar el [micrófono](/es/guides/go-live#step-choices) elegido. [Si falta el sonido](/es/guides/go-live#fixes), reinicia esa emisión o copia con audio sin cerrar Browser View.

## Privacidad y seguridad

- La imagen solo va a navegadores en el punto de acceso o el Wi‑Fi de tu teléfono que tengan el código. Nunca por datos móviles y nunca a través de los servidores de CommaView.
- Diez códigos incorrectos en un minuto desde un dispositivo lo bloquean durante un minuto, y un dispositivo que ya está mirando sigue igual.
- Mientras Browser View funciona, tu teléfono envía al servicio de cuentas de CommaView su código, sus puertos y la dirección privada del punto de acceso o del Wi‑Fi, para que el enlace corto pueda encontrar tu teléfono. Cualquiera que tenga el código puede verlos, junto con el nombre `commaview.app` de tu teléfono, mientras Browser View funciona y hasta 2 horas después de que se detenga de forma inesperada; ninguno de ellos abre nada sin el punto de acceso o el Wi‑Fi de tu teléfono. Se eliminan 30 días después de la última vez que funcionó Browser View. El nombre `commaview.app` de tu teléfono y la fecha de su último certificado se conservan mientras exista tu cuenta. Los certificados son públicos, así que ese nombre queda en los registros de Certificate Transparency; no dice nada de ti, de tu coche ni de tu comma. [La política de privacidad](/privacy) tiene los detalles.

## Preguntas

**¿Necesito una AI box o una pantalla del coche nueva?** No. Browser View usa el navegador que tu coche ya tiene. Si tu coche tiene CarPlay o Android Auto, una [AI box Android](/blog/android-ai-box-commaview) puede ejecutar CommaView en la propia pantalla del coche. [Usar CommaView en una AI box Android](/es/guides/ai-box)

**¿Usa mis datos móviles?** La imagen no: va del teléfono al coche por el punto de acceso. La página del enlace corto y el uso que el propio coche hace del punto de acceso sí.

## Seguridad

Configura Browser View estacionado y luego no lo toques. No manejes CommaView mientras conduces: mantén la vista en la carretera y las manos en el volante, como pide openpilot. Las alertas de tu comma y los instrumentos de tu coche van primero. CommaView solo muestra lo que ve el comma.
