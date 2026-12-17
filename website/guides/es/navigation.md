---
title: "Navegar con CommaView"
description: "Calcula rutas con tu propia clave de Stadia Maps o Mapbox, sigue el próximo giro, la voz y las flechas en tu carril en Live View, y envía el lugar a la navegación de tu comma."
topic: navigation
order: 1
kind: walkthrough
lede: "**Navegación** te guía a un lugar en Live View. Búscalo en Inicio con **¿Adónde vas?**, o compártelo desde Google Maps o Apple Maps, elige una ruta y toca **Iniciar**. Luego sigue el próximo giro, las indicaciones por voz en tu idioma y las flechas que CommaView pinta en tu carril, con el mapa junto al vídeo o en una esquina de este. Las rutas vienen de Stadia Maps, o de Mapbox con tráfico en directo, con tu propia clave, cifrada en tu teléfono. **Enviar al comma** pasa el lugar a la propia navegación de tu fork. Las indicaciones son solo informativas y nunca controlan el coche."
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
    text: "La búsqueda estándar usa Photon cerca de tu comma. Con **Navegación de Mapbox**, las búsquedas van a Mapbox Search Box."
    edge: "tu clave"
  - title: "Stadia Maps o Mapbox"
    text: "Planifica las rutas, que pide tu teléfono con tu clave: las de Mapbox, con tráfico en directo. Nada pasa por CommaView."
  - title: "Live View"
    text: "Te guía desde la posición de tu comma: el próximo giro, las flechas en tu carril, el mapa y las indicaciones por voz."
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
      Usa tu clave de Stadia Maps o tu token de Mapbox. Si ves **Navegación de Mapbox**, empieza ahí para configurar Mapbox. Si no, elige **Mapbox** en **Rutas de**.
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
          Copia un token público de account.mapbox.com. Un **Token público (pk.)** sirve para las rutas de aquí y para la navegación de openpilot y de carrot en tu comma. Solo la navegación de StarPilot en tu comma necesita el token secreto opcional (sk.). Sus permisos deben incluir Directions.
        screen: settings-maps-navigation-mapbox
        pins:
          - target: get-token
            text: "**Conseguir un token de Mapbox**"
        note: "**Tu cuenta de Mapbox** abre account.mapbox.com, para los tokens, el uso y la facturación."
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
          Toca **Añadir** junto a **Navegación de Mapbox** o junto a **Tokens de Mapbox** / **Token público (pk.)**. Toca **Pegar** para el token público y luego **Comprobar y guardar**. Al activar la opción, Mapbox recibe tus búsquedas, ubicación aproximada, rutas y solicitudes de mapas a través de tu cuenta. Si ves el interruptor y estás de acuerdo, activa **Navegación de Mapbox** después de guardar.
        screen: mapbox-token-dialog
        pins:
          - target: token-field
            text: "**Token público (pk.)**"
          - target: paste
            text: "**Pegar**"
          - target: check-and-save
            text: "**Comprobar y guardar**"
    note: "Tus claves nunca van en un paquete de soporte ni en un informe de fallos, y nunca van a CommaView."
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

      Activa **Navegación de Mapbox** para ver los resultados en el mapa y filtrar por **Abierto ahora**. Solo se guarda tu consulta. Elige un resultado cada vez. No se pueden enviar estos resultados al comma.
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

      En la búsqueda estándar, **Guardar como Casa** y **Guardar como Trabajo** dejan el lugar a un toque en Inicio. Para los resultados de Mapbox, estos botones solo guardan las palabras de búsqueda. Vuelve a elegir un resultado la próxima vez.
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
      Arriba en el mapa aparecen la flecha, la distancia y la calle del próximo giro. Abajo verás la hora de llegada, el tiempo y la distancia restantes junto a los botones redondos del altavoz y de **Terminar viaje**. En paneles pequeños el giro ocupa una línea y se omite la distancia restante. Una indicación por voz llega unos 20 segundos antes de cada giro, otra justo antes y una al llegar, en el idioma de la app y en tus unidades de distancia.

      Toca el mapa estándar para ver toda la ruta azul. Un marcador señala el destino cuando está a la vista. Toca **Centrar** o espera diez segundos para volver a seguir el coche con contorno azul.

      En Mapbox, los tramos de color ámbar indican tráfico más lento. Toca la demora para ver los detalles del tráfico y la última estimación. Si faltan datos, la vía podría estar congestionada.

      Cerca del destino, toca **Aparcamiento** o **Carga** para ver lugares numerados en el mapa. Cada búsqueda puede consumir hasta siete solicitudes de tu cuenta de Mapbox. Compara el tiempo en coche hasta cada lugar y la distancia a pie desde allí hasta el destino original. La distancia en línea recta se indica por separado. Comprueba la disponibilidad y la compatibilidad del conector.

      Elige un lugar y confirma **Ruta a …** para cambiar el destino en la app. **Después de aparcar** muestra el destino original. Toca **Deshacer** durante el trayecto para recuperarlo. La app no guarda el destino temporal ni lo envía a tu comma.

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
          En vertical, el mapa queda debajo del vídeo y el próximo giro aparece sobre el mapa.
        screen: phone-live-view-navigation
        pins:
          - target: turn-card
            text: "El próximo giro."
          - target: end
            text: "**Terminar viaje**"
          - target: mute
            text: "**Silenciar la voz de indicaciones**."
          - target: map-button
            text: "**Mapa** oculta el mapa durante el viaje y lo vuelve a mostrar."
      - label: "Pantalla del coche"
        body: |
          Si hay espacio, la pantalla del coche muestra el mapa en un panel junto al vídeo, con el próximo giro sobre el mapa. Donde no lo hay, la pantalla de CommaView funde el mapa en la esquina del vídeo. Arrastra el divisor para cambiar el ancho del panel.
        screen: car-live-view-navigation
        pins:
          - target: turn-card
            text: "El próximo giro."
          - target: divider
            text: "El divisor, para cambiar el ancho del mapa."
          - target: map-button
            text: "**Mapa**."
    warn: "Prepara el viaje estacionado. No toques CommaView mientras conduces: el próximo giro y la voz están ahí para que no tengas que hacerlo, y las alertas de openpilot y de tu coche van primero."
  - id: send
    title: "Envía el lugar a tu comma, si tu fork lo admite"
    body: |
      Bajo **Iniciar**, la vista previa de la ruta tiene **Enviar al comma** para los forks cuya propia navegación admite un destino: StarPilot, carrotpilot y la navegación (alfa) de openpilot, con la de sunnypilot basada en ella. Otros forks no lo muestran. Los resultados temporales de Mapbox no se pueden enviar, ni siquiera automáticamente.

      Tócalo. CommaView pregunta antes y explica qué hace el fork en la conducción con sus ajustes actuales, como reducir la velocidad en las curvas. Toca **Enviar**: «Enviado a tu comma. StarPilot planifica allí su propia ruta.» El fork calcula la ruta con su propio servicio, así que puede diferir de la de CommaView. **Quitar del comma** lo quita de nuevo, y terminar el viaje también lo borra.

      Si el fork aún no tiene con qué calcular rutas, **Enviar tu clave de Mapbox** pone tu propio token de Mapbox en el comma, donde el fork lo lee: el token secreto (sk.) para StarPilot, el público (pk.) para la navegación de openpilot y de carrot. Se queda en el comma hasta que lo borres. Si la navegación (alfa) de openpilot está desactivada, **Activar la navegación (alfa)** la activa.
    screen: send-to-comma-dialog
    pins:
      - target: send
        text: "**Enviar**."
    note: "**Enviar cada viaje a este comma**, bajo Enviar al comma, envía los destinos compatibles cuando tocas Iniciar. Se pausa solo si cambian los ajustes de conducción del fork, hasta que vuelvas a aceptar."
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
    a: "En Ajustes › Mapas y navegación, toca **Cambiar** junto a **Tokens de Mapbox**. Añade el token en **Token secreto (sk.), opcional**, toca **Comprobar y guardar** y vuelve a tocar **Enviar tu clave de Mapbox**."
  - q: "«Tu clave de Mapbox está en tu comma. Reinicia el comma para usarla.»"
    a: "El fork lee la clave al arrancar. Reinicia el comma, estacionado, y vuelve a enviar el lugar."
  - q: "No hay **¿Adónde vas?** en Inicio"
    a: "La navegación es para miembros con la sesión iniciada desde CommaView 0.0.167. Sin la sesión iniciada, o con un pase que no se puede verificar, no se ofrece. No está disponible en China continental."
  - q: "El mapa dice «Ubicación del vehículo desactivada»"
    a: "Las indicaciones necesitan la posición de tu comma. Activa **Ubicación del vehículo** para este comma en Inicio."
  - q: "El mapa dice «Esperando GPS»"
    a: "Las indicaciones empiezan con la primera posición de tu comma. Dale un momento a cielo abierto."
  - q: "«Está demasiado lejos para un solo viaje»"
    a: "La navegación planifica rutas a lugares de hasta 1500 km (930 millas). Elige una parada en el camino y continúa desde allí."
  - q: "**Enviar al comma** no aparece"
    a: "Solo aparece en la vista previa de la ruta, y solo para un fork cuya navegación admite un destino: StarPilot, carrotpilot, o la navegación (alfa) de openpilot o de sunnypilot. Los resultados temporales de Mapbox no se pueden enviar, ni siquiera automáticamente."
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

- **Indicaciones por voz** activa y desactiva las indicaciones habladas. El altavoz junto al mapa, **Silenciar la voz de indicaciones**, es el mismo ajuste.
- **En tu idioma**: el próximo giro y la voz siguen el idioma de la app, en alemán, español, francés, japonés, coreano, portugués, turco, ucraniano o chino simplificado. Los servicios de rutas aún no tienen tailandés ni chino tradicional, así que ahí las indicaciones siguen en inglés. Un teléfono sin voz de texto a voz para el idioma habla con la inglesa; la página explica cómo añadir una.
- **Tus lugares**: **Casa** y **Trabajo**, y **Lugares recientes**, guardados en este teléfono. **Borrar** quita los recientes.

## Un lugar desde otra app

En Google Maps o Apple Maps, comparte un lugar y elige **Navegar con CommaView** (**CommaView** en iPhone y iPad). Su vista previa de la ruta se abre en Inicio, en la tarjeta de tu comma; una dirección sin posición abre la búsqueda con ella ya escrita. Los enlaces cortos (maps.app.goo.gl) se siguen primero hasta el lugar.

## Mapbox

**Navegación de Mapbox** planifica rutas con tráfico en directo con tu propia cuenta de Mapbox. Tus tokens se guardan cifrados en tu teléfono y solo van a Mapbox y a la navegación de tu propio comma, nunca a CommaView. Su uso cuenta en tu cuenta de Mapbox, según las condiciones de Mapbox. **Borrar** elimina ambos tokens del teléfono. Un token que enviaste a tu comma se queda allí hasta que lo borres del comma.

## Privacidad

Tu clave de Stadia Maps y tus tokens de Mapbox se guardan en este teléfono, cifrados, y nunca se registran ni van en un paquete de soporte. Las rutas van de tu teléfono a Stadia Maps o a Mapbox con ellos; nada va al servicio de cuentas de CommaView. La búsqueda estándar usa Photon cerca de tu comma. Con **Navegación de Mapbox**, las búsquedas van a Mapbox Search Box. Mapbox recibe el texto de búsqueda y la ubicación cercana para Search Box, además de las solicitudes de mapas. Para **Aparcamiento** y **Carga** recibe la categoría y las coordenadas del destino original. La ruta en coche usa la posición actual y el lugar propuesto, y la ruta a pie usa ese lugar y el destino original. Borrar tu clave, o cerrar sesión, la quita del teléfono.

## Seguridad

Prepara un viaje estacionado y deja que el próximo giro y la voz te guíen. La navegación del teléfono no controla la dirección ni los frenos. Si envías un destino a tu comma, el fork puede reducir la velocidad antes de girar. No manejes CommaView mientras conduces: mantén la vista en la carretera y las manos en el volante, como pide openpilot.
