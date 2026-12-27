---
title: "Transmitir en vivo a YouTube, X, Twitch, Kick, Facebook u otro servidor"
description: "Transmite lo que muestra Live View, la carretera y su pantalla de conducción, a YouTube, X, Twitch, Kick, Facebook o a cualquier servidor RTMP, a 720p o 1080p."
topic: screens
order: 5
kind: walkthrough
lede: "**Transmitir** emite lo que muestra Live View, la carretera y su pantalla de conducción, desde tu teléfono a YouTube, X, Twitch, Kick, Facebook o a cualquier servidor RTMP, a 720p o 1080p. Configúralo una vez en Ajustes y luego inícialo desde Live View."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View funciona"
    text: "CommaView en tu teléfono Android, iPhone o iPad, emparejado con tu comma. ¿Aún no? [Configurar CommaView](/es/guides/setup)."
  - title: "Un sitio al que transmitir"
    text: "Inicia sesión con YouTube o consigue una clave de transmisión de YouTube, X, Twitch, Kick, Facebook u otro servidor RTMP."
  - title: "Internet en el teléfono"
    text: "Cuando el Wi‑Fi del comma no tiene internet, la transmisión usa los datos móviles de tu teléfono: unos 1,4 GB por hora a 720p."
howItWorks:
  - title: "Tu comma"
    text: "Envía Live View a tu teléfono, como siempre."
  - title: "Tu teléfono"
    text: "Transmite lo que dibuja Live View: 20 fotogramas por segundo, 720p o 1080p."
    edge: "internet"
  - title: "YouTube, X, Twitch, Kick, Facebook o tu servidor"
    text: "Lo muestra a quien dejes verlo."
steps:
  - id: settings
    title: "Abre Ajustes › Transmisión en vivo"
    body: |
      Abre **Ajustes** y toca **Transmisión en vivo**. Hasta que la configures, su fila dice **Configurar**.
    screen: settings-streaming-row
    pins:
      - target: live-streaming-row
        text: "**Transmisión en vivo**."
  - id: destination
    title: "Elige adónde transmitir"
    tabs:
      - label: "Iniciar sesión con YouTube"
        body: |
          Toca **Iniciar sesión con YouTube**. El inicio de sesión de Google se abre en tu navegador, donde eliges la cuenta y el canal. Con la sesión iniciada, Transmitir crea cada emisión en tu canal y YouTube la inicia solo: sin clave de transmisión y sin pulsar nada en YouTube Studio. La tarjeta **Destino** muestra entonces tu canal, **Sesión iniciada**.
        screen: settings-live-streaming
        pins:
          - target: destination-row
            text: "Iniciar sesión con YouTube"
        note: "Las páginas de inicio de sesión de Google no aparecen en la imagen."
      - label: "Una clave de transmisión o un servidor"
        body: |
          Toca **Usar una clave de transmisión** (o **Configurar destino**), elige la **Plataforma**, **YouTube**, **X**, **Twitch**, **Kick**, **Facebook** u **Otro servidor**, y pega la clave de transmisión. Para YouTube: en YouTube Studio, Crear › Emitir en directo › Emisión, copia la clave de transmisión y activa ahí el inicio automático para que cada emisión empiece cuando llegue el vídeo. Para otro servidor, pega también su dirección `rtmp://` o `rtmps://`. Toca **Guardar destino**.

          - **X** — Copia la URL RTMPS y la clave de transmisión de la misma fuente en Media Studio Producer. Inicia cada emisión en Media Studio Producer cuando Transmitir esté enviando.
          - **Twitch** — En Twitch, Panel de control del creador › Configuración › Transmisión, y copia tu clave de transmisión principal. Twitch se pone en directo cuando llega la transmisión.
          - **Kick** — Copia la Stream URL y la clave que aparece a su lado en el Creator Dashboard. Kick se pone en directo cuando llega la transmisión.
          - **Facebook** — En Live Producer de Facebook, elige software de streaming, activa una clave de transmisión persistente y cópiala. Sin ella, la clave cambia tras cada transmisión. Emite en directo en Live Producer de Facebook cuando llegue allí la transmisión.
        screen: settings-live-streaming-destination
        pins:
          - target: platform
            text: "**Plataforma**."
          - target: stream-key
            text: "La clave de transmisión. Se guarda solo en este teléfono y solo se envía al servidor al que corresponde."
          - target: save
            text: "**Guardar destino**."
        note: "`rtmp://` envía tu clave de transmisión sin cifrar. Usa `rtmps://` si tu servidor lo ofrece."
  - id: choices
    title: "Revisa quién puede verla, la calidad y el sonido"
    body: |
      - **Quién puede verla** (con la sesión iniciada en YouTube): **Público**, **No listado** o **Privado**. Empieza en **No listado**. Con una clave de transmisión de YouTube, elígelo en YouTube Studio. Quien la vea sabe por dónde conduces. En X, Twitch o Kick cualquiera puede verla. Elige quién puede verla en Live Producer antes de emitir allí.
      - **Título y descripción** (con la sesión iniciada en YouTube): cómo se llama cada emisión, con fichas para la fecha, el coche y más.
      - **Calidad**: 720p o 1080p, con los datos móviles aproximados que usa cada una por hora.
      - **Sonido**: desactivado salvo que elijas el micrófono de tu comma o el de este teléfono. Se oye a todos en el coche, pasajeros incluidos. Solo va a tu transmisión y a tus copias en vivo, nunca a CommaView.
      - **Silenciar el micrófono durante las llamadas** Se activa por defecto. Solo detecta llamadas en este dispositivo y puede pasar alguna por alto. La música por sí sola no silencia el micrófono.

      **Antes de transmitir** lo resume todo: el uso de datos, la cámara del conductor y cuándo se detiene la transmisión.
    screen: settings-live-streaming
    pins:
      - target: sound-row
        text: "**Sonido**."
  - id: go
    title: "Toca Transmitir en Live View"
    body: |
      Abre [Live View](/es/guides/live-view#step-open) y toca **Transmitir**. Dice **Iniciando…** y luego muestra cuánto tiempo llevas en vivo. Inícialo antes de salir y luego no lo toques.

      Comprueba el icono del micrófono junto al temporizador. Toca el temporizador para abrir los controles. Antes de una conversación privada o una llamada en otro dispositivo, toca **Silenciar**. También se silenciará la copia en vivo que estés grabando. Si el micrófono se silenció automáticamente, espera a que termine la llamada y toca **Activar sonido** para volver a compartir el sonido. En pantallas pequeñas, busca los controles en [Más](/es/guides/live-view#step-controls).
    warn: "La transmisión muestra la cámara del conductor siempre que **Cámara int.** está activada, y **Cámara int.** dice entonces **En vivo**. Desactiva **Cámara int.** para dejar la cámara del conductor fuera de la transmisión."
    screen: phone-live-view-go-live
  - id: share
    title: "Comparte el enlace para verla"
    body: |
      En **Detalles**, la fila de la transmisión dice **Transmitiendo** y cuánto tiempo, con la tasa que envía, los datos usados y la red. Con la sesión iniciada en YouTube, **Compartir enlace**, debajo, comparte el enlace `youtu.be` de tu emisión.
  - id: stop
    title: "Detén la transmisión cuando hayas estacionado"
    body: |
      Toca el temporizador, elige **Detener la transmisión** y confirma. La transmisión también se detiene al salir de Live View, y sola un minuto después de que se detenga su vídeo. En Android sigue cuando cambias de app o bloqueas el teléfono, y su notificación tiene **Detener**. En iPhone y iPad, activa antes **Seguir funcionando con la pantalla apagada** en Ajustes › Transmisión en vivo: CommaView usa entonces la ubicación del teléfono mientras transmites, y así sigue funcionando con la pantalla apagada o con otra app delante.
check: "**Transmitir** en Live View muestra un temporizador en marcha con los colores de en vivo, Detalles dice **Transmitiendo** y tu emisión se reproduce en YouTube, X, Twitch, Kick, Facebook o en tu servidor."
fixes:
  - q: "No hay Transmitir en Live View"
    a: "La transmisión en vivo aún no está configurada: Detalles dice **Configura la transmisión en vivo en Ajustes para transmitir desde aquí**. O está en **Más**, donde no caben todos los controles. [Mostrar controles ocultos](/es/guides/live-view#step-controls)"
  - q: "«Añade tu clave de transmisión en Ajustes › Transmisión en vivo»"
    a: "Transmitir no tiene adónde emitir. Inicia sesión con YouTube, o añade una clave de transmisión, en **Ajustes › Transmisión en vivo**."
  - q: "La emisión de YouTube no empieza con una clave de transmisión"
    a: "Con una clave de transmisión, inicia cada emisión con Emitir en directo en YouTube Studio, o activa ahí el inicio automático. Con la sesión iniciada con YouTube, empieza sola."
  - q: "La emisión en X o Facebook no empieza"
    a: "Inicia cada emisión en Media Studio Producer cuando Transmitir esté enviando. Emite en directo en Live Producer de Facebook cuando llegue allí la transmisión."
  - q: "«Esa clave tiene un espacio»"
    a: "Vuelve a copiar la clave de tu servicio de streaming y pégala."
  - q: "No hay sonido"
    a: "Puedes dejar Browser View abierto. Detén la grabación o transmisión sin sonido, elige un micrófono y vuelve a empezar."
  - q: "La transmisión se detiene sola"
    a: "Si se corta la subida, verás el intento de reconexión. Un minuto sin vídeo de la cámara detiene la transmisión. Si termina inesperadamente, el aviso permanece visible."
  - q: "¿Terminó mi transmisión de YouTube al fallar la app?"
    a: "Si iniciaste sesión en YouTube, CommaView espera la confirmación de YouTube al iniciar o reconectar. La parada automática está desactivada. Si la app falla, finaliza cualquier transmisión activa en YouTube Studio. Con una clave se aplican tus ajustes."
related: [live-view, browser-view, live-copy]
blogPost: commaview-0-0-165-go-live-send-to-commaview
---

## Guarda una copia de cada transmisión

[Guardar copias MP4 automáticamente con la calidad de la transmisión](/es/guides/live-copy#mientras-transmites)

## Qué hay en la transmisión y qué no

- **Incluye:** la carretera y la pantalla de conducción dibujada encima, y la cámara del conductor mientras **Cámara int.** está activada.
- **No incluye:** los controles de Live View, Detalles ni los mensajes. El mapa de navegación solo con **Mapa en la transmisión** activado, donde Ajustes lo ofrece, y solo el mapa de la esquina de CommaView. [El mapa en Live View](/es/guides/navigation#el-mapa-en-live-view)
- Grabar y Transmitir son independientes: puedes grabar y transmitir un viaje a la vez.

## Seguridad

Configura e inicia Transmitir estacionado y luego no lo toques. No manejes CommaView mientras conduces: mantén la vista en la carretera y las manos en el volante, como pide openpilot. Quien te vea sabe por dónde conduces.
