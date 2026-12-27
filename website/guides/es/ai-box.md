---
title: "Usar CommaView en una AI box Android"
description: "Lleva Live View a la pantalla de CarPlay o Android Auto de tu coche con una AI box Android: conéctala, instala CommaView, ponla en la red de tu comma, empareja y ajusta."
topic: screens
order: 4
kind: walkthrough
lede: "Si tu coche trae de fábrica CarPlay o Android Auto **con cable**, una **AI box Android** puede llevar Live View de CommaView a la propia pantalla del coche, sin cambiar el equipo de audio y sin cables nuevos. La AI box es un pequeño ordenador Android que se conecta al puerto USB donde conectarías tu teléfono. CommaView funciona en la AI box, así que tu teléfono queda libre para llamadas y mapas."
parked: true
updated: 2026-12-26
needs:
  - title: "CarPlay o Android Auto con cable"
    text: "CarPlay con cable o Android Auto con cable de fábrica, a través de un puerto USB que transmita datos. Comprueba que la AI box admite lo que tiene tu coche."
  - title: "Una AI box con Android de verdad"
    text: "Android 8 o posterior con Google Play. Comprueba que puedes iniciar sesión con la cuenta de Google que figura en my.commaview.com. [Qué AI box comprar](/blog/android-ai-box-commaview)."
  - title: "CommaView en tu teléfono"
    text: "Configura primero tu comma desde tu teléfono y luego empareja la AI box. [Configurar CommaView](/es/guides/setup)."
howItWorks:
  - title: "Tu comma"
    text: "Envía Live View a la AI box por una red local."
    edge: "Wi‑Fi"
  - title: "AI box"
    text: "Ejecuta CommaView, como cualquier dispositivo Android."
    edge: "USB"
  - title: "Pantalla del coche"
    text: "Muestra la pantalla de la AI box, igual que muestra CarPlay."
steps:
  - id: plug-in
    title: "Conecta la AI box e instala CommaView"
    body: |
      Conecta la AI box al puerto USB de CarPlay o Android Auto del coche y deja que arranque. Conéctala por ahora a un Wi‑Fi con internet.

      [Consigue la app e inicia sesión](/es/guides/setup#step-get-the-app)
    note: "Usa CommaView en el modo Android de la AI box, no con el CarPlay de tu teléfono pasado a través de ella."
  - id: network
    title: "Pon la AI box y el comma en la misma red"
    body: |
      La AI box, el teléfono y el comma deben poder comunicarse entre sí por la red local. [Otras opciones de conexión](/es/guides/connect-in-the-car#step-network)

      Las AI box con tarjeta SIM suelen poder compartir un punto de acceso. Actívalo y conecta el comma a él en **Ajustes › Red** del comma.
    note: "La mayoría de las AI box también usan el Wi‑Fi para conectar tu teléfono por CarPlay inalámbrico, y algunas pierden su internet por Wi‑Fi mientras lo hacen. Desactiva cualquier VPN de la AI box."
  - id: pair
    title: "Empareja la AI box con tu comma"
    body: |
      [Muestra una invitación en el teléfono ya vinculado](/es/guides/another-phone#step-device-settings). En la AI box, elige tu comma y escribe los 12 caracteres en tres grupos de cuatro. No necesitas cámara.
  - id: edges
    title: "Aleja la app de los bordes que corta el coche"
    body: |
      Algunos coches recortan los bordes de lo que envía la AI box, y Android no lo sabe. Abre **Ajustes › Pantalla › Bordes de la pantalla**. Una línea marca dónde termina la app: mueve cada borde hacia dentro con **−** y **+** hasta que veas la línea en todo el contorno, y toca **Listo**. **Restablecer** lo desactiva.

      Luego comprueba que Inicio, Live View y Ajustes caben dentro.
    screen: settings-screen-edges
    pins:
      - target: done
        text: "**−** y **+** mueven cada borde hacia dentro; **Listo** lo guarda."
  - id: auto
    title: "Deja que se abra sola"
    body: |
      En **Ajustes › Pantalla**, en **Abriendo Live View**:

      - **Abrir CommaView al iniciar este dispositivo**, para una AI box que se reinicia con el coche.
      - **Abrir CommaView al conectar Bluetooth**, eligiendo tu teléfono, para una AI box que en cambio se suspende.
      - **Abrir Live View al conectar**, para entrar directamente en Live View cuando tu comma se conecta con el coche encendido.

      [Deja que se abra sola](/es/guides/car-screens#step-auto)
  - id: check
    title: "Comprueba que Live View se reproduce y conduce"
    body: |
      Con el coche encendido, abre Live View en la AI box. Sus controles quedan en una barra en el lado del conductor, compacta en una pantalla baja. Comprueba que la imagen se reproduce y que no se corta nada antes de conducir.
    screen: ai-box-live-view
    pins:
      - target: exit
        text: "Comprueba que se ve entero el botón inferior."
    note: "La pantalla de la AI box llega al coche como vídeo, así que Live View se codifica una vez más por el camino. Espera una imagen algo más suave y con un poco más de retraso que en un teléfono en la mano."
check: "Comprueba que aparece **En vivo**, que el vídeo se mueve y que se ve toda la barra de controles."
fixes:
  - q: "La AI box no puede instalar CommaView"
    a: "CommaView llega desde Google Play, así que la AI box necesita Google Play, con la sesión iniciada en la cuenta de Google que indica my.commaview.com. Una AI box sin Google Play, o con un sistema cerrado y una lista fija de apps, no puede instalarla por ahora."
  - q: "La AI box no encuentra el comma"
    a: "Comprueba que ambos están en la misma red y que la AI box no ha soltado su Wi‑Fi por el CarPlay inalámbrico. [Introducir la dirección IP del comma](/es/guides/connect-in-the-car#step-address)"
  - q: "La imagen se entrecorta o no se reproduce"
    a: "El comma envía su cámara de carretera en HEVC (H.265) de 1928 × 1208, y los decodificadores de las AI box más baratas pueden no dar la talla. Si un decodificador falla, CommaView prueba solo los demás de la AI box. Live View dice **No se puede reproducir el vídeo de este comma** cuando ninguno puede: envía un informe de soporte desde la AI box. [Abre Soporte y diagnóstico](/es/guides/support-bundle#step-open)"
  - q: "«Live View está abierto en otro dispositivo»"
    a: "Tu comma transmite a un solo teléfono o pantalla del coche a la vez. Vuelve a Inicio en CommaView en tu teléfono, y Live View empieza solo en la AI box. [Sal de Live View cuando termines](/es/guides/live-view#step-leave)"
  - q: "¿Puedo seguir usando CarPlay desde mi teléfono?"
    a: "Sí. La mayoría de las AI box pasan el CarPlay o Android Auto de tu teléfono de forma inalámbrica, y cambias entre eso y el Android de la AI box. CommaView funciona en el modo Android de la AI box."
  - q: "¿La AI box necesita una tarjeta SIM?"
    a: "No para Live View. Durante la beta, CommaView necesita internet de vez en cuando para renovar su pase de acceso, y se lo da el Wi‑Fi de casa, el punto de acceso de tu teléfono o una SIM en la AI box."
related: [car-screens, browser-view, another-phone, connect-in-the-car]
blogPost: android-ai-box-commaview
---

## Cuatro tipos de «adaptador de CarPlay»

Las tiendas venden cuatro cosas muy distintas con el mismo nombre. Solo una ejecuta CommaView.

| Tipo | Qué hace | ¿Ejecuta CommaView? |
| --- | --- | --- |
| **AI box Android** | Android completo en la pantalla del coche, con apps instaladas como en un teléfono | **Sí** |
| **Caja cerrada «de vídeo»** | Unas pocas apps de streaming integradas en un sistema bloqueado | No |
| **Adaptador inalámbrico** | Hace inalámbrico el CarPlay o Android Auto con cable. Sin Android propio | No |
| **Pantalla portátil de CarPlay** | Una pantalla aparte para el CarPlay de tu teléfono, a menudo sin Android dentro | No |

[Las mejores AI box Android para CommaView](/blog/android-ai-box-commaview) compara las que vale la pena comprar. Un Tesla no tiene CarPlay ni Android Auto: usa [Browser View](/es/guides/browser-view).

¿Vas a comprar una caja Carlinkit u Ottocast? [La tienda oficial de Carlinkit](https://carlinkitmall.com/?ref=Rhyno_Tech) y [la de Ottocast](https://www.ottocast.com/Rhyno_Tech) son nuestros enlaces de referido: si compras allí, CommaView gana una comisión, sin coste adicional para ti.

Cuando actualices el entorno de ejecución de tu comma, actualiza antes CommaView en la AI box, como en todos los dispositivos que ven tu comma. [Actualiza primero CommaView](/es/guides/update-runtime#step-app-first)

## Seguridad

Configura la AI box estacionado y luego no la toques. No manejes CommaView mientras conduces: mantén la vista en la carretera y las manos en el volante, como pide openpilot. Las alertas de tu comma y los instrumentos de tu coche van primero. CommaView solo muestra lo que ve el comma.
