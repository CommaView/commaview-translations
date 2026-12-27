---
title: "Navegar con CommaView"
description: "Calcula rutas con tu propia clave de Stadia Maps o Mapbox, sigue el próximo giro, la voz y las flechas en tu carril en Live View, y envía el lugar a la navegación de tu comma."
topic: navigation
order: 1
kind: walkthrough
lede: "**Navegación** te guía a un lugar en Live View. Búscalo en Inicio con **¿Adónde vas?**, o compártelo desde Google Maps o Apple Maps, elige una ruta y toca **Iniciar**. Luego sigue el próximo giro, las indicaciones por voz en tu idioma y las flechas que CommaView pinta en tu carril, con el mapa junto al vídeo o en una esquina de este. Las rutas vienen de Stadia Maps, o de Mapbox con tráfico en directo, con tu propia clave, cifrada en tu teléfono. **Enviar al comma** pasa el lugar a la propia navegación de tu fork. Las indicaciones son solo informativas y nunca controlan el coche."
parked: true
updated: 2026-12-26
needs:
  - title: "Sesión iniciada"
    text: "CommaView 0.0.167 o posterior, con la sesión iniciada con tu cuenta de la beta. La navegación no se ofrece sin la sesión iniciada."
  - title: "Una clave de Stadia Maps o un token de Mapbox"
    text: "De tu propia cuenta de Stadia Maps o de Mapbox. Las rutas se piden con tu cuenta y según sus condiciones."
  - title: "Ubicación del vehículo activada"
    text: "Las indicaciones siguen el GPS de tu comma. Activa **Ubicación del vehículo** para tu comma en Inicio."
  - title: "Internet en tu teléfono"
    text: "Para búsquedas y rutas. Van por datos móviles cuando el Wi‑Fi del comma no tiene internet."
howItWorks:
  - title: "¿Adónde vas?"
    text: "**Mapas abiertos** → Photon · Mapbox → Mapbox Search Box"
    edge: "tu clave"
  - title: "Stadia Maps o Mapbox"
    text: "Planifica las rutas, que pide tu teléfono con tu clave: las de Mapbox, con tráfico en directo. Nada pasa por CommaView."
  - title: "Live View"
    text: "Te guía desde la posición de tu comma: el próximo giro, las flechas en tu carril, el mapa y las indicaciones por voz."
steps:
  - id: open
    title: "Abre Mapas y navegación"
    body: |
      Toca **Ajustes** y luego **Mapas y navegación**. Pausa el recorrido de muestra para comparar diseños del mapa. Solo afecta a la vista previa.
    screen: support-settings
    pins:
      - target: maps-row
        text: "**Mapas y navegación**."
  - id: get-key
    title: "Elige Stadia Maps o Mapbox y obtén una clave"
    body: |
      **Proveedor de mapas** · Elige mapas abiertos para usar Stadia. Si tu cuenta y dispositivo admiten Mapbox, al seleccionarlo cambian a la vez el mapa, la búsqueda y las rutas.
    tabs:
      - label: "Stadia Maps"
        body: |
          En **Tu clave de Stadia Maps**, **Clave de API** dice **Sin añadir**. Toca **Obtener una clave de Stadia Maps**: abre el registro de Stadia en tu navegador. Regístrate y copia tu clave de API desde tu panel de Stadia Maps.
      - label: "Mapbox"
        body: |
          Copia un token público de account.mapbox.com. Un **Token público (pk.)** sirve para las rutas de aquí y para la navegación de openpilot y de carrot en tu comma. Solo la navegación de StarPilot en tu comma necesita el token secreto opcional (sk.). Sus permisos deben incluir Directions.
        note: "**Tu cuenta de Mapbox** abre account.mapbox.com, para los tokens, el uso y la facturación."
  - id: add-key
    title: "Pégala y toca Comprobar y guardar"
    body: |
      **Pegar** → **Comprobar y guardar** → •••• e1f0
    tabs:
      - label: "Stadia Maps"
        body: |
          **Tu clave de Stadia Maps** → **Añadir**. **Comprobando con Stadia Maps…** y luego **Clave de API** muestra tu clave oculta. **Rutas según el tráfico** · Activar el tráfico consume créditos extra cada vez que se calcula o recalcula una ruta. Consulta tu plan.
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
          **Token público (pk.)** · Confirma solo si aceptas enviar búsquedas, ubicación aproximada, rutas y solicitudes de mapas a Mapbox. **Usar Mapbox**. **Actualizaciones automáticas del tráfico** · Consultar el tráfico y buscar rutas más rápidas cada 5 minutos durante la navegación. Cada consulta envía una solicitud a Mapbox Directions.
  - id: where-to
    title: "Toca ¿Adónde vas? en Inicio"
    body: |
      Estacionado, toca **¿Adónde vas?** en Inicio, bajo la tarjeta de tu comma. Escribe un lugar o una dirección, o toca el micrófono para decirlo, en el idioma de la app: «llévame al trabajo» funciona, y «take me to work» también. Una vez guardados, **Casa** y **Trabajo** quedan a un toque en la tarjeta.

      En Google Maps o Apple Maps, comparte un lugar y elige **Navegar con CommaView** (**CommaView** en iPhone y iPad). Su vista previa de la ruta se abre en Inicio, en la tarjeta de tu comma; una dirección sin posición abre la búsqueda con ella ya escrita. Los enlaces cortos (maps.app.goo.gl) se siguen primero hasta el lugar.
    screen: home-where-to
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

      Comprueba que el marcador coincide con la dirección. Amplía el mapa si hace falta, compara los tiempos y elige una ruta. **Ampliar mapa**
    note: "No se puede escribir con el coche en movimiento: «No se puede escribir con el coche en movimiento. Usa la voz o un lugar guardado.»"
  - id: start
    title: "Elige una ruta y toca Iniciar"
    body: |
      **Iniciar** → Live View. **Guardar mapas para este viaje** · Gestiona estos tramos en Mapas sin conexión.

      En la búsqueda estándar, **Guardar como Casa** y **Guardar como Trabajo** dejan el lugar a un toque en Inicio. Para los resultados de Mapbox, estos botones solo guardan las palabras de búsqueda. Vuelve a elegir un resultado la próxima vez.
  - id: follow
    title: "Síguela en Live View"
    body: |
      Al iniciar, Live View muestra el siguiente giro. El ajuste del altavoz se mantiene para próximos viajes. Si terminas por error, tienes ocho segundos para reanudar. **Viaje terminado** → **Reanudar**

      Toca el mapa estándar para ver toda la ruta azul. Un marcador señala el destino cuando está a la vista. Toca **Centrar** o espera diez segundos para volver a seguir el coche con contorno azul.

      Mapbox · **Rutas alternativas** → **Usar esta ruta** / **Mantener**. **Añadir parada** → **Gestionar parada** → **Cambiar parada** / **Quitar parada**. En Mapbox, los tramos de color ámbar indican tráfico más lento. Toca la demora para ver los detalles del tráfico y la última estimación. Si faltan datos, la vía podría estar congestionada.

      Cerca del destino, toca **Aparcamiento** o **Carga** para ver lugares numerados en el mapa. Cada búsqueda puede consumir hasta siete solicitudes de tu cuenta de Mapbox. Compara el tiempo en coche hasta cada lugar y la distancia a pie desde allí hasta el destino original. La distancia en línea recta se indica por separado. Comprueba la disponibilidad y la compatibilidad del conector.

      Elige un lugar y confirma **Ruta a …** para cambiar el destino en la app. **Después de aparcar** muestra el destino original. Toca **Deshacer** durante el trayecto para recuperarlo. La app no guarda el destino temporal ni lo envía a tu comma.
    tabs:
      - label: "Pantalla de CommaView"
        body: |
          Con **Pantalla de conducción** en la propia de CommaView, las flechas marcan el camino en tu carril y a lo ancho de la salida, y con **Mapa de Live View** en **En la esquina**, el mapa se queda en la esquina del vídeo, así que la carretera ocupa todo el ancho.
      - label: "Teléfono"
        body: |
          En vertical, el mapa queda debajo del vídeo y el próximo giro aparece sobre el mapa.
      - label: "Pantalla del coche"
        body: |
          Arrastra el separador para ajustar el mapa. En la esquina, las indicaciones pueden ocupar el lugar de la cámara del conductor. Vuelve a activarla al compartir.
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
check: "**Iniciar** → Live View · Silenciar la voz de indicaciones / Activar la voz de indicaciones"
fixes:
  - q: "Añade tu clave de Stadia Maps para buscar destinos con mapas abiertos."
    a: "[Elige Stadia Maps o Mapbox y obtén una clave](#step-get-key). Mapbox · Añade tu token público de Mapbox (pk.) para buscar destinos."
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
    a: "Conecta este teléfono a la misma red que tu comma y toca **Reintentar**. [Pon el teléfono y el comma en una misma red](/es/guides/connect-in-the-car#step-network)"
  - q: "«La navegación (alfa) de openpilot está desactivada en tu comma.»"
    a: "Toca **Activar la navegación (alfa)**, estacionado. En las versiones de lanzamiento que la desactivan cada vez que arrancan, aún no se puede dejar activada."
related: [live-view, car-screens, overlays]
---

## El mapa en Live View

**Ajustes › Mapas y navegación › Mapa de Live View** elige dónde va:

- **Automático** · **Junto al vídeo** · **Debajo del vídeo** · **En la esquina**. Al lado del vídeo si hay poca altura. **Restablecer tamaños del mapa**
- [CommaView](/es/guides/overlays#step-display) · Solo la vista de CommaView puede mostrar el mapa en la esquina. Debajo de **Disposición**, elige **Tamaño del mapa en la esquina**. Con **Adaptativo**, el mapa se amplía al acercarte a un giro. **Compacto** / **Adaptativo** / **Ampliado**
- Toca ⓘ en el mapa de la esquina para ver las fuentes. Si no cabe el botón, abre **Detalles** → **Créditos del mapa**.
- **Tema del mapa**: **Igual que la app** (el predeterminado: claro mientras CommaView está en claro; oscuro mientras está en oscuro), **Auto** (claro de la salida a la puesta del sol donde esté tu comma), **Igual que el teléfono**, **Claro** u **Oscuro**. Se aplica a todos los mapas: el de Live View, la tarjeta de ubicación de Inicio, **Ubicación del vehículo** y la vista previa de la ruta.

## Indicaciones por voz y tus lugares

- **En tu idioma**: el próximo giro y la voz siguen el idioma de la app, en alemán, español, francés, japonés, coreano, portugués, turco, ucraniano o chino simplificado. Los servicios de rutas aún no tienen tailandés ni chino tradicional, así que ahí las indicaciones siguen en inglés. Un teléfono sin voz de texto a voz para el idioma habla con la inglesa; la página explica cómo añadir una.
- **Tus lugares**: **Casa** y **Trabajo**, y **Lugares recientes**, guardados en este teléfono. **Borrar** quita los recientes.

## Descargas

**Mapas sin conexión** → **Añadir mapa**. Las descargas se conservan al cambiar de proveedor. Live View usa los mapas del proveedor elegido. Las búsquedas y las rutas nuevas requieren internet. Puedes ver los mapas abiertos guardados sin clave. Recalcular requiere internet. Vuelve a abrir la app para reanudar descargas en segundo plano. El límite de datos se reinicia el día 1 de cada mes.

- **Mapas abiertos** · **Región completa** / **Elegir en el mapa** → **Vista general** / **Detalle de calles**. Vías locales y etiquetas donde estén disponibles. Descargar regiones grandes puede llevar horas. No hay espacio suficiente. Elige una zona más pequeña o libera espacio.
- Mapbox · Arrastra para mover el mapa. Ajusta el zoom para encuadrar la zona que quieres guardar. Las descargas de Mapbox usan tu token público y cuentan para los límites de uso sin conexión de tu cuenta. Los recursos compartidos pueden afectar al tamaño. **Límite de Mapbox alcanzado** → **Seleccionar una zona menor**
- **Mapas sin conexión** → **Pausar** / **Reanudar** / **Actualizar mapa** / **Eliminar mapa**. **Límites de velocidad sin conexión** · Añade un país o un estado de EE. UU. Los mapas descargados dan límites de velocidad automáticamente cuando la ubicación de tu comma está activada.
- **Mapas automáticos** → **Cerca de tu vehículo** / **A lo largo de la ruta activa**. En esta sesión, la vista en directo usa la ubicación del vehículo para descargar hasta seis zonas. Solo se sustituyen mapas automáticos.
- **Preferencias de descarga** → **Solo Wi‑Fi** / **Wi‑Fi o datos móviles**. **Mapas automáticos · Límite mensual de datos móviles** · Estimación para ambos proveedores. Las transferencias en curso y el tráfico de red pueden aumentar el consumo. Límite alcanzado · Solo Wi-Fi.

## Privacidad

Tu clave de Stadia Maps y tus tokens de Mapbox se guardan en este teléfono, cifrados, y nunca se registran ni van en un paquete de soporte. Las rutas van de tu teléfono a Stadia Maps o a Mapbox con ellos; nada va al servicio de cuentas de CommaView. La búsqueda estándar usa Photon cerca de tu comma. Con **Mapbox**, las búsquedas van a Mapbox Search Box. Mapbox recibe el texto de búsqueda y la ubicación cercana para Search Box, además de las solicitudes de mapas. Para **Aparcamiento** y **Carga** recibe la categoría y las coordenadas del destino original. La ruta en coche usa la posición actual y el lugar propuesto, y la ruta a pie usa ese lugar y el destino original. Borrar tu clave, o cerrar sesión, la quita del teléfono. Borra por separado en el comma cualquier token que le hayas enviado.

## Seguridad

Prepara un viaje estacionado y deja que el próximo giro y la voz te guíen. La navegación del teléfono no controla la dirección ni los frenos. Si envías un destino a tu comma, el fork puede reducir la velocidad antes de girar. No manejes CommaView mientras conduces: mantén la vista en la carretera y las manos en el volante, como pide openpilot.
