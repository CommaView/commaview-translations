---
title: "Navegar con CommaView"
description: "Calcula rutas con tu propia clave de Stadia Maps o Mapbox, sigue la tarjeta de giros, la voz y las flechas en tu carril en Live View, y envía el lugar a la navegación de tu comma."
topic: navigation
order: 1
kind: walkthrough
lede: "**Navegación** te guía a un lugar en Live View. Búscalo en Inicio con **¿Adónde vas?**, o compártelo desde Google Maps o Apple Maps, elige una ruta y toca **Iniciar**. Luego sigue la tarjeta de giros, las indicaciones por voz en tu idioma y las flechas que CommaView pinta en tu carril, con el mapa en la esquina del vídeo. Las rutas vienen de Stadia Maps, o de Mapbox con tráfico en directo, con tu propia clave, cifrada en tu teléfono. **Enviar al comma** pasa el lugar a la propia navegación de tu fork. Las indicaciones son solo informativas y nunca controlan el coche."
appVersion: "0.0.167"
parked: true
updated: 2026-12-13
needs:
  - title: "Sesión iniciada"
    text: "CommaView 0.0.167 o posterior, con la sesión iniciada con tu cuenta de la beta. La navegación no se ofrece sin la sesión iniciada."
  - title: "Una clave de Stadia Maps o un token de Mapbox"
    text: "De tu propia cuenta de Stadia Maps o de Mapbox. Las rutas se piden con tu cuenta y según sus condiciones. El plan gratuito de Mapbox cubre unas 100 000 rutas al mes."
  - title: "Ubicación del vehículo activada"
    text: "Las indicaciones siguen el GPS de tu comma. Activa **Ubicación del vehículo** para tu comma en Inicio."
  - title: "Internet en tu teléfono"
    text: "Para búsquedas y rutas. Van por datos móviles cuando el Wi‑Fi del comma no tiene internet."
howItWorks:
  - title: "¿Adónde vas?"
    text: "Encuentra lugares cerca de tu comma, con los datos de OpenStreetMap (Photon)."
    edge: "tu clave"
  - title: "Stadia Maps o Mapbox"
    text: "Planifica las rutas, que pide tu teléfono con tu clave: las de Mapbox, con tráfico en directo. Nada pasa por CommaView."
  - title: "Live View"
    text: "Te guía desde la posición de tu comma: la tarjeta de giros, las flechas en tu carril, el mapa y las indicaciones por voz."
steps:
  - id: open
    title: "Abre Mapas y navegación"
    body: |
      Toca **Ajustes** y luego **Mapas y navegación**. Con la sesión iniciada, es la fila donde antes estaban los mapas sin conexión.
    screen: support-settings
    pins:
      - target: maps-row
        text: "**Mapas y navegación**."
  - id: get-key
    title: "Elige Stadia Maps o Mapbox y obtén una clave"
    body: |
      En **Rutas**, **Rutas de** elige quién planifica tus rutas: **Stadia Maps** («Rutas de OpenStreetMap, como hasta ahora») o **Mapbox** («Tráfico en directo, con tu propio token de Mapbox»). Cualquiera de los dos usa una clave de tu propia cuenta.
    tabs:
      - label: "Stadia Maps"
        body: |
          En **Tu clave de Stadia Maps**, **Clave de API** dice **Sin añadir**. Toca **Obtener una clave de Stadia Maps**: abre el registro de Stadia en tu navegador. Regístrate y copia tu clave de API desde tu panel de Stadia Maps.
        screen: settings-maps-navigation
        pins:
          - target: own-key-panel
            text: "**Tu clave de Stadia Maps**: «Las rutas necesitan tu propia clave de Stadia Maps…»"
          - target: get-key
            text: "**Obtener una clave de Stadia Maps** abre el registro de Stadia."
          - target: add-key
            text: "**Añadir**, cuando hayas copiado tu clave."
        note: "El sitio de Stadia no aparece en la imagen: es suyo. Su panel muestra el uso, el plan y los límites de tu clave."
      - label: "Mapbox"
        body: |
          Elige **Mapbox** en **Rutas de**. Toca **Conseguir un token de Mapbox**: regístrate en mapbox.com y copia un token de tu cuenta de Mapbox. Un **Token público (pk.)** sirve para las rutas de aquí y para la navegación de openpilot y de carrot en tu comma. Un **Token secreto (sk.)** sirve para la navegación de StarPilot en tu comma. Sus permisos deben incluir Directions.
        screen: settings-maps-navigation-mapbox
        note: "Hasta que añadas un token de Mapbox, las rutas vienen de Stadia Maps. **Tu cuenta de Mapbox** abre account.mapbox.com, para los tokens, el uso y la facturación."
  - id: add-key
    title: "Pégala y toca Comprobar y guardar"
    body: |
      De vuelta en CommaView, toca **Añadir**. Toca **Pegar** para poner tu clave en el campo y luego **Comprobar y guardar**. Para comprobar la clave, CommaView pide una ruta corta entre dos puntos fijos, nada tuyo. Una vez aceptada, se muestra oculta, como **•••• e1f0**.
    tabs:
      - label: "Stadia Maps"
        body: |
          **Comprobando con Stadia Maps…** y luego **Clave de API** muestra tu clave oculta.
        screen: stadia-key-dialog
        clip: stadia-key
        pins:
          - target: key-field
            text: "**Tu clave de API de Stadia Maps**, oculta."
          - target: paste
            text: "**Pegar** desde el portapapeles."
          - target: check-and-save
            text: "**Comprobar y guardar**."
      - label: "Mapbox"
        body: |
          Toca **Añadir** junto a **Token público (pk.)** o **Token secreto (sk.)**, pégalo y compruébalo: «Mapbox aceptó tu clave.» Un token público pegado en el campo del secreto, o al revés, se rechaza antes de enviar nada.
        screen: mapbox-token-dialog
    note: "«Se guarda solo en este teléfono, cifrada. Se comprueba con una ruta corta antes de guardarla.» Tus claves nunca van en un paquete de soporte ni en un informe de fallos, y nunca van a CommaView."
  - id: where-to
    title: "Toca ¿Adónde vas? en Inicio"
    body: |
      Estacionado, toca **¿Adónde vas?** en Inicio, bajo la tarjeta de tu comma. Escribe un lugar o una dirección, o toca el micrófono para decirlo, en el idioma de la app: «llévame al trabajo» funciona, y «take me to work» también. Una vez guardados, **Casa** y **Trabajo** quedan a un toque en la tarjeta.

      ¿Ya lo encontraste en Google Maps o Apple Maps? Compártelo y elige **Navegar con CommaView** (**CommaView** en iPhone y iPad): se abre su vista previa de la ruta en Inicio.
    screen: home-where-to
    clip: navigation-search
    pins:
      - target: search
        text: "**¿Adónde vas?** abre la búsqueda."
      - target: voice
        text: "**¿Adónde vas? por voz**."
      - target: home-chip
        text: "**Casa**, una vez guardada."
  - id: pick
    title: "Elige el lugar"
    body: |
      Los resultados están cerca de tu comma, cada uno con su dirección y su distancia, y después tus lugares guardados y recientes. Toca el que quieras.
    screen: navigation-search
    pins:
      - target: search-field
        text: "**Buscar lugares o direcciones**."
      - target: first-result
        text: "Un resultado, con su dirección y su distancia a tu comma."
    note: "No se puede escribir con el coche en movimiento: «No se puede escribir con el coche en movimiento. Usa la voz o un lugar guardado.»"
  - id: start
    title: "Elige una ruta y toca Iniciar"
    body: |
      La vista previa de la ruta la muestra en un mapa, con el tiempo, la distancia y la hora de llegada. Cada ruta tiene una ficha: **Más rápida**, **Ruta 2** y así. Toca **Iniciar**: empiezan las indicaciones y se abre Live View.

      **Guardar como Casa** y **Guardar como Trabajo** dejan el lugar a un toque en Inicio.
    screen: navigation-route-preview
    pins:
      - target: routes
        text: "Las rutas: **Más rápida**, **Ruta 2**…"
      - target: start
        text: "**Iniciar**."
      - target: save-home
        text: "**Guardar como Casa**, y **Guardar como Trabajo** al lado."
  - id: follow
    title: "Síguela en Live View"
    body: |
      La tarjeta de giros muestra el siguiente giro: su flecha, la distancia, la instrucción y el paso siguiente, y cuándo llegarás. Una indicación por voz llega unos 20 segundos antes de cada giro, otra justo antes y una al llegar, en el idioma de la app y en tus unidades de distancia.

      En la pantalla de conducción propia de CommaView, la ruta se dibuja sobre la propia carretera: flechas pintadas en tu carril y a lo ancho de la salida del giro, con el mapa fundido en la esquina del vídeo.

      Si te saltas un giro, llega una ruta nueva en segundos. El viaje termina solo cuando has llegado y apagado el coche.
    tabs:
      - label: "Pantalla de CommaView"
        body: |
          Con **Pantalla de conducción** en la propia de CommaView, las flechas marcan el camino en tu carril y a lo ancho de la salida, y con **Mapa de Live View** en **En la esquina**, el mapa se queda en la esquina del vídeo, así que la carretera ocupa todo el ancho.
        screen: car-live-view-navigation-corner
        pins:
          - target: chevrons
            text: "Flechas en tu carril y a lo ancho de la salida del giro."
          - target: map-corner
            text: "El mapa, fundido en la esquina del vídeo."
          - target: turn-card
            text: "La tarjeta de giros."
      - label: "Teléfono"
        body: |
          En vertical, la tarjeta de giros y el mapa quedan bajo el vídeo.
        screen: phone-live-view-navigation
        pins:
          - target: turn-card
            text: "La tarjeta de giros."
          - target: end
            text: "**Terminar navegación**."
          - target: mute
            text: "**Silenciar la voz de indicaciones**."
          - target: map-button
            text: "**Mapa** oculta el mapa durante el viaje y lo vuelve a mostrar."
      - label: "Pantalla del coche"
        body: |
          En una pantalla del coche, donde hay sitio junto al vídeo, el mapa y la tarjeta de giros quedan ahí en un panel propio. Donde no lo hay, la pantalla de CommaView funde el mapa en la esquina del vídeo. Arrastra el divisor para cambiar el ancho del panel.
        screen: car-live-view-navigation
        pins:
          - target: turn-card
            text: "La tarjeta de giros."
          - target: divider
            text: "El divisor, para cambiar el ancho del mapa."
          - target: map-button
            text: "**Mapa**."
    warn: "Prepara el viaje estacionado. No toques CommaView mientras conduces: la tarjeta de giros y la voz están ahí para que no tengas que hacerlo, y las alertas de openpilot y de tu coche van primero."
  - id: send
    title: "Envía el lugar a tu comma, si tu fork lo admite"
    body: |
      Bajo **Iniciar**, la vista previa de la ruta tiene **Enviar al comma** para los forks cuya propia navegación admite un destino: StarPilot, carrotpilot y la navegación (alfa) de openpilot, con la de sunnypilot basada en ella. Otros forks no lo muestran.

      Tócalo. CommaView pregunta antes y explica qué hace el fork en la conducción con sus ajustes actuales, como reducir la velocidad en las curvas. Toca **Enviar**: «Enviado a tu comma. StarPilot planifica allí su propia ruta.» El fork calcula la ruta con su propio servicio, así que puede diferir de la de CommaView. **Quitar del comma** lo quita de nuevo, y terminar el viaje también lo borra.

      Si el fork aún no tiene con qué calcular rutas, **Enviar tu clave de Mapbox** pone tu propio token de Mapbox en el comma, donde el fork lo lee: el token secreto (sk.) para StarPilot, el público (pk.) para la navegación de openpilot y de carrot. Se queda en el comma hasta que lo borres. Si la navegación (alfa) de openpilot está desactivada, **Activar la navegación (alfa)** la activa.
    screen: send-to-comma-dialog
    pins:
      - target: send
        text: "**Enviar**."
    note: "**Enviar cada viaje a este comma**, bajo Enviar al comma, envía cada viaje cuando tocas Iniciar. Se pausa solo si cambian los ajustes de conducción del fork, hasta que vuelvas a aceptar."
check: "En **Mapas y navegación**, tu clave se muestra oculta, y la vista previa de la ruta dice **Rutas de Stadia Maps** o **Rutas de Mapbox**, y luego **Las indicaciones son solo informativas y nunca controlan el coche.**"
fixes:
  - q: "«Añade tu propia clave de Stadia Maps o Mapbox para obtener rutas: Ajustes › Mapas y navegación.»"
    a: "Aún no hay ninguna clave guardada. Toca **Añadir tu clave** en la vista previa de la ruta, o sigue [los pasos 2 y 3](#step-get-key). ¿Adónde vas?, la búsqueda y los lugares funcionan sin ella."
  - q: "«Stadia Maps no aceptó esta clave (401). Comprueba que la copiaste completa desde tu panel.»"
    a: "Vuelve a copiar la clave entera desde tu panel de Stadia Maps y pégala otra vez."
  - q: "«Eso no es una clave de Stadia Maps.»"
    a: "Lo que pegaste no tiene forma de clave de API, así que no se envió nada. Copia la clave de API de tu panel de Stadia Maps: letras, dígitos y guiones."
  - q: "«Stadia Maps rechazó esta clave (403): puede que su plan no incluya rutas.»"
    a: "Revisa tu plan en tu panel de Stadia Maps."
  - q: "«Tu clave de Stadia Maps superó su límite (429)»"
    a: "Se agotaron sus créditos de este mes o hizo demasiadas peticiones seguidas. Revísala en tu panel de Stadia Maps. La app no vuelve a usarla durante cinco minutos."
  - q: "«No se pudo contactar con Stadia Maps para comprobar la clave. Comprueba la conexión a internet de este teléfono y vuelve a intentarlo.»"
    a: "Tu teléfono no tiene internet ahora mismo. Vuelve a intentarlo con datos móviles o con un Wi‑Fi que tenga internet."
  - q: "«Mapbox no aceptó esta clave (401). Comprueba que esté copiada entera de tu cuenta de Mapbox y que sus permisos incluyan Directions.»"
    a: "Vuelve a copiar el token entero desde account.mapbox.com y comprueba que sus permisos incluyan Directions."
  - q: "«Eso no es un token de acceso de Mapbox.»"
    a: "Los tokens de Mapbox empiezan por pk. (público) o sk. (secreto). Copia uno de tu cuenta de Mapbox."
  - q: "«Tu clave de Mapbox superó su límite (429)»"
    a: "Hizo demasiadas peticiones, o se agotó el uso de la cuenta. Revísala en account.mapbox.com."
  - q: "«StarPilot necesita un token secreto de Mapbox (sk.).»"
    a: "La navegación de StarPilot lee un token secreto. Añade uno en **Token secreto (sk.)**, en Ajustes › Mapas y navegación, y vuelve a tocar **Enviar tu clave de Mapbox**."
  - q: "«Tu clave de Mapbox está en tu comma. Reinicia el comma para usarla.»"
    a: "El fork lee la clave al arrancar. Reinicia el comma, estacionado, y vuelve a enviar el lugar."
  - q: "No hay **¿Adónde vas?** en Inicio"
    a: "La navegación es para miembros con la sesión iniciada desde CommaView 0.0.167. Sin la sesión iniciada, o con un pase que no se puede verificar, no se ofrece. No está disponible en China continental."
  - q: "La tarjeta de giros dice «Ubicación del vehículo desactivada»"
    a: "Las indicaciones necesitan la posición de tu comma. Activa **Ubicación del vehículo** para este comma en Inicio."
  - q: "La tarjeta de giros dice «Esperando GPS»"
    a: "Las indicaciones empiezan con la primera posición de tu comma. Dale un momento a cielo abierto."
  - q: "«Está demasiado lejos para un solo viaje»"
    a: "La navegación planifica rutas a lugares de hasta 1500 km (930 millas). Elige una parada en el camino y continúa desde allí."
  - q: "**Enviar al comma** no aparece"
    a: "Solo aparece en la vista previa de la ruta, y solo para un fork cuya navegación admite un destino: StarPilot, carrotpilot, o la navegación (alfa) de openpilot o de sunnypilot."
  - q: "«No se puede contactar con tu comma para enviarle este viaje.»"
    a: "Conecta este teléfono a la misma red que tu comma y toca **Reintentar**."
  - q: "«La navegación (alfa) de openpilot está desactivada en tu comma.»"
    a: "Toca **Activar la navegación (alfa)**, estacionado. En las versiones de lanzamiento que la desactivan cada vez que arrancan, aún no se puede dejar activada."
related: [live-view, car-screens, overlays]
---

## El mapa en Live View

**Ajustes › Mapas y navegación › Mapa de Live View** elige dónde va:

- **Disposición**: **Automático** (junto al vídeo donde hay sitio, si no en la esquina), **Junto al vídeo** o **En la esquina**. Las pantallas comma 3X, comma four, StarPilot y Surround siempre muestran el mapa junto al vídeo.
- **Ancho junto al vídeo** se ajusta arrastrando el divisor en Live View. **Restablecer** lo devuelve a su valor.
- **En la esquina**, en la pantalla de conducción propia de CommaView, funde el mapa en la esquina del vídeo, junto a las flechas de tu carril.
- **Tema del mapa**: **Igual que la app** (el predeterminado: claro mientras CommaView está en claro; oscuro mientras está en oscuro), **Auto** (claro de la salida a la puesta del sol donde esté tu comma), **Igual que el teléfono**, **Claro** u **Oscuro**. Se aplica a todos los mapas: el de Live View, la tarjeta de ubicación de Inicio, **Ubicación del vehículo** y la vista previa de la ruta.

## Indicaciones por voz y tus lugares

- **Indicaciones por voz** activa y desactiva las indicaciones habladas. El altavoz de la tarjeta de giros, **Silenciar la voz de indicaciones**, es el mismo ajuste.
- **En tu idioma**: la tarjeta de giros y la voz siguen el idioma de la app, en alemán, español, francés, japonés, coreano, portugués, turco, ucraniano o chino simplificado. Los servicios de rutas aún no tienen tailandés ni chino tradicional, así que ahí las indicaciones siguen en inglés. Un teléfono sin voz de texto a voz para el idioma habla con la inglesa; la página explica cómo añadir una.
- **Tus lugares**: **Casa** y **Trabajo**, y **Lugares recientes**, guardados en este teléfono. **Borrar** quita los recientes.

## Un lugar desde otra app

En Google Maps o Apple Maps, comparte un lugar y elige **Navegar con CommaView** (**CommaView** en iPhone y iPad). Su vista previa de la ruta se abre en Inicio, en la tarjeta de tu comma; una dirección sin posición abre la búsqueda con ella ya escrita. Los enlaces cortos (maps.app.goo.gl) se siguen primero hasta el lugar.

## Mapbox

**Rutas de › Mapbox** planifica rutas con tráfico en directo con tu propia cuenta de Mapbox. Tus tokens se guardan cifrados en tu teléfono y solo van a Mapbox y a la navegación de tu propio comma, nunca a CommaView. Su uso cuenta en tu cuenta de Mapbox, según las condiciones de Mapbox. Borrar un token lo elimina del teléfono; un token que enviaste a tu comma se queda allí hasta que lo borres del comma.

## Privacidad

Tu clave de Stadia Maps y tus tokens de Mapbox se guardan solo en este teléfono, cifrados, y nunca se registran ni van en un paquete de soporte. Las rutas van de tu teléfono a Stadia Maps o a Mapbox con ellos; nada va al servicio de cuentas de CommaView. Las búsquedas van a Photon, cerca de la posición de tu comma. Borrar tu clave, o cerrar sesión, la quita del teléfono.

## Seguridad

Prepara un viaje estacionado y deja que la tarjeta de giros y la voz te guíen. La navegación es solo informativa: nunca gira, frena ni cambia lo que hace openpilot. No manejes CommaView mientras conduces: mantén la vista en la carretera y las manos en el volante, como pide openpilot.
