---
title: "Grabar una copia en vivo de lo que muestra Live View"
description: "Toca Grabar en Live View para guardar la carretera y la pantalla de conducción como MP4 en tu teléfono. Podrás ver la copia cuando termine de guardarse."
topic: recordings
order: 2
kind: walkthrough
lede: "Toca **Grabar** en Live View para guardar la carretera y la pantalla de conducción como MP4 en tu teléfono. Para guardar un tramo después de estacionar, [crea un clip en Viajes](/es/guides/record#step-make-replay)."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View funciona"
    text: "CommaView en tu teléfono, emparejado con tu comma. ¿Aún no? [Configurar CommaView](/es/guides/setup)."
howItWorks:
  - title: "Live View"
    text: "Dibuja la carretera y la pantalla de conducción, como siempre."
    edge: "mientras conduces"
  - title: "Tu teléfono"
    text: "Codifica lo que dibuja Live View en un MP4, a 20 fotogramas por segundo."
  - title: "Grabaciones"
    text: "Podrás ver la copia cuando termine de guardarse."
steps:
  - id: choose
    title: "Ajustes › Grabaciones › Almacenamiento"
    body: |
      Toca **Ajustes** y luego **Grabaciones**. Unos 1,4 GB por hora a 720p, o 2,3 GB por hora a 1080p. Una copia en vivo siempre deja 500 MB libres.
  - id: quality
    title: "Elige su calidad y su sonido"
    body: |
      **Calidad de la copia en vivo** es **720p** hasta que elijas **1080p**. **Sonido** está desactivado salvo que elijas un micrófono: el del comma o el de este teléfono. Es el mismo Sonido que en Ajustes › Transmisión en vivo.

      [Browser View](/es/guides/browser-view#step-start) permanece en silencio. La primera transmisión o copia en vivo usa el sonido elegido. Si empezó sin audio, detén la transmisión y la grabación sin sonido, elige un micrófono y vuelve a empezar. Puedes dejar Browser View abierto.

      Si transmites con micrófono, toca el temporizador de la transmisión para abrir [Controles de transmisión](/es/guides/go-live#step-go). Toca **Silenciar** para silenciar la transmisión y la copia. Tras una llamada, toca **Activar sonido** para recuperar el sonido.
    note: "Una copia en vivo muestra lo que muestra Live View, también la miniatura de la cámara del conductor mientras **Cámara int.** está activada. Desactiva Cámara int. en Live View para dejar fuera la cámara del conductor. [Elige la cámara antes de grabar. Los controles se bloquean al empezar.](/es/guides/live-view#step-controls)"
  - id: record
    title: "Toca Grabar en Live View"
    body: |
      Con el coche encendido y aún en P, abre **Live View** y toca **Grabar**. El temporizador se pone en marcha. Toca Grabar de nuevo para detenerla.

      En Android sigue grabando mientras cambias de app o bloqueas el teléfono, con una notificación, **Grabando una copia en vivo**, que tiene su temporizador y **Detener**. En iPhone y iPad, activa antes **Seguir funcionando con la pantalla apagada** en Ajustes › Grabaciones: CommaView usa entonces la ubicación del teléfono mientras grabas, y así sigue funcionando con la pantalla apagada o con otra app delante. Cerrar Live View la termina.
    warn: "Empieza a grabar antes de arrancar, o deja que lo haga un pasajero. No toques CommaView mientras conduces."
    screen: phone-live-view-save-moment
  - id: find
    title: "Encuéntrala en Grabaciones"
    body: |
      Abre **Grabaciones** y busca el día del viaje. Espera a que se guarde la copia y comprueba la duración y el tamaño.
    screen: phone-recordings
  - id: watch
    title: "Mírala, compártela o elimínala"
    body: |
      Toca la copia para verla. Sus datos añaden **Versión** (**Copia en vivo**), **Calidad** y **Sonido**. [Acciones de la grabación](/es/guides/export-share#step-actions)
check: "La copia se reproduce en Grabaciones en cuanto se guarda, y la **Versión** de la vista de reproducción dice **Copia en vivo**."
fixes:
  - q: "Falta espacio para una copia en vivo"
    a: "Libera espacio en el teléfono o cambia la ubicación en **Ajustes › Grabaciones › Almacenamiento**."
  - q: "«Copia en vivo detenida: este teléfono está casi lleno. Está guardada en Grabaciones; siempre deja 500 MB libres.»"
    a: "Lo grabado se conserva. Libera espacio antes del próximo viaje."
  - q: "«Copia en vivo detenida: un minuto sin vídeo del comma. Lo grabado se guarda en Grabaciones.»"
    a: "El teléfono perdió el comma durante un minuto, así que la copia terminó. Comprueba que tu teléfono se queda en el Wi‑Fi o el punto de acceso del comma. Consulta [CommaView no encuentra tu comma](/es/guides/comma-not-found)."
  - q: "«Esta copia en vivo llegó a 3.5 GB, el máximo de un archivo: continúa en una nueva en Grabaciones.»"
    a: "No se pierde nada: el viaje continúa en una segunda copia en vivo, en su propia fila de Grabaciones."
  - q: "La fila dice «Necesita 1,2 GB libres para guardar»"
    a: "Libera el espacio indicado en la fila. CommaView conserva las partes y las une automáticamente cuando hay espacio."
  - q: "Su dato **Guardada** dice «Recuperada tras cerrarse la app: puede faltar su último minuto»"
    a: "La app se cerró mientras grababa, así que la copia se montó con lo que se había escrito: todo salvo, como mucho, el último minuto."
  - q: "«CommaView solo puede seguir transmitiendo y grabando mientras está en pantalla: Android no le dejó ejecutarse en segundo plano.»"
    a: "Este mensaje es de Android: Android impidió que CommaView funcionara en segundo plano. Mantén Live View en pantalla mientras grabas."
related: [record, export-share, go-live]
---

## Mientras transmites

Una copia en vivo y [Transmitir](/es/guides/go-live#guarda-una-copia-de-cada-transmisión) comparten un mismo codificador. Una copia iniciada mientras transmites tiene la calidad de la transmisión. **Guardar cada transmisión en vivo**, en Ajustes › Grabaciones, conserva un MP4 de cada transmisión, tal como se envió, sin Grabar. Si silencias la transmisión, también silencias la copia. Aunque termine la transmisión, la copia puede quedar sin sonido hasta que dejes de grabar. Se conserva el micrófono elegido.

## Privacidad

CommaView no sube la copia ni la comparte con otros teléfonos emparejados. **Enviar a CommaView** envía los datos propios del comma de un viaje, nunca una copia en vivo. El sonido solo está en una copia si elegiste un micrófono, y la cámara del conductor solo mientras Cámara int. está activada.

## Seguridad

Elige tus ajustes e inicia Grabar estacionado. No manejes CommaView mientras conduces: mantén la vista en la carretera y las manos en el volante, como pide openpilot.
