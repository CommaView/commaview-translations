---
title: "CommaView 0.0.167: navegación para todos los miembros, la foto de tu coche y un tema claro"
description: "CommaView 0.0.167 abre la navegación a todos los miembros, con Enviar al comma y lugares compartidos desde apps de mapas, guarda la foto de tu coche en el comma y trae tema claro."
date: 2026-11-28
slug: commaview-0-0-167-navigation-car-photo-light-theme
tags:
  - navigation
  - light theme
  - languages
  - openpilot
heroLabel: "Notas de versión"
draft: false
---

CommaView 0.0.167 ya está disponible para todos en la beta. La **navegación** sale del acceso anticipado para todos los miembros, con **Enviar al comma** para los forks que navegan por su cuenta y lugares compartidos desde Google Maps o Apple Maps. **La foto de tu coche** se guarda en el comma para todos los teléfonos emparejados, CommaView tiene un **tema claro**, y Live View sigue la nueva pantalla del comma four de openpilot 0.11.3 y la más reciente de sunnypilot.

Llega con el entorno de ejecución `v0.0.63-beta`. Actualiza primero CommaView, luego el entorno desde la app cuando te lo ofrezca, y reinicia el comma cuando la app te lo pida. Incluye todo lo de 0.0.166.

## Navegación para todos los miembros

La navegación ya no se activa por cuenta: todos los miembros con la sesión iniciada tienen ¿Adónde vas?, la búsqueda, la vista previa de la ruta y las indicaciones paso a paso en Live View.

**Las rutas necesitan tu propia clave de Stadia Maps**, añadida en Ajustes › Mapas y navegación (**Obtener una clave de Stadia Maps** abre su registro). CommaView ya no calcula rutas con una clave propia. Sin la tuya, ¿Adónde vas?, la búsqueda, los lugares y Enviar al comma siguen funcionando, y la vista previa de la ruta te pide que añadas una, con **Añadir tu clave**. Tu clave se guarda cifrada en tu teléfono, queda fuera de las copias de seguridad y solo va a Stadia Maps.

- **Un lugar compartido desde una app de mapas.** Comparte un lugar de Google Maps o Apple Maps con CommaView, e Inicio abre su vista previa de la ruta en la tarjeta del comma. Una dirección sin posición abre la búsqueda con ella ya escrita, y los enlaces cortos se siguen primero hasta el lugar.
- **Enviar al comma.** Bajo Iniciar en la vista previa de la ruta, cuando el fork de tu comma tiene una navegación propia que acepta un destino: StarPilot, carrotpilot y la navegación de openpilot (alfa). Primero pregunta, diciendo lo que el fork hace con la conducción cuando tiene una ruta con sus ajustes actuales (StarPilot puede frenar en las curvas; carrotpilot puede girar solo), luego envía el lugar, y el fork planifica su propia ruta. Donde la navegación de openpilot (alfa) está desactivada, **Activar la navegación (alfa)** la activa; donde el fork no tiene con qué calcular la ruta, **Enviar tu clave de Mapbox** pone tu propia clave donde el fork la lee. Terminar el viaje borra el destino del comma.
- **Enviar cada viaje a este comma.** Un interruptor bajo Enviar al comma, para cada comma: una vez que aceptas lo que el fork hace con la conducción, cada viaje que inicias se le envía y se borra al terminar. Si más adelante los ajustes del fork hacen más con la conducción, el envío se pausa hasta que vuelvas a aceptar.
- **Indicaciones en tu idioma.** La tarjeta de giro y la voz hablan alemán, español, francés, japonés, coreano, portugués, turco, ucraniano o chino simplificado, en tus unidades de distancia. Los servicios de rutas no tienen tailandés ni chino tradicional, así que ahí las indicaciones siguen en inglés, y Ajustes › Mapas y navegación lo avisa. ¿Adónde vas? por voz escucha en el idioma de la app.
- **Un solo Tema del mapa para todos los mapas.** Ajustes › Mapas y navegación › Tema del mapa ahora rige todos los mapas que dibuja la app. Su nueva opción, **Igual que la app**, es la predeterminada.

Enviar un destino al comma necesita el entorno de ejecución `v0.0.63-beta`. Enviar al comma no se ha probado conduciendo en todos los forks que admite; cuéntanos qué tal va en el tuyo.

## La foto de tu coche

En Ajustes del dispositivo, el lápiz sobre la imagen del coche elige una foto de tu propio coche. Se guarda en el comma, así que todos los teléfonos emparejados con él muestran la misma imagen, y cada teléfono guarda una copia para cuando el comma no está cerca. **Usar la imagen de CommaView** vuelve a la nuestra.

- Cambiarla necesita el comma conectado y el entorno de ejecución `v0.0.63-beta`. Lejos del comma, el lápiz lo indica.
- Una foto horizontal de lado o de tres cuartos delantero, con el coche entero en el encuadre, es la que mejor encaja en la tarjeta. El menú lo indica.
- La foto se guarda sin su ubicación ni otros datos de la cámara. El comma la identifica por un hash del coche, así que tu VIN nunca le llega. Guarda fotos de hasta 8 coches, y rechaza una nueva mientras le falte espacio para los viajes.
- Olvidar un comma en un teléfono borra la copia de ese teléfono.

## Un tema claro

Ajustes › Pantalla › **Tema**: **Auto**, la opción predeterminada, es claro desde el amanecer hasta el atardecer donde está tu comma y oscuro de noche. **Igual que el teléfono**, **Claro** y **Oscuro** hacen lo que dicen. Lo que se dibuja sobre el vídeo y los mapas sigue oscuro con cualquier tema.

## openpilot 0.11.3 y sunnypilot 2026.003

- **openpilot 0.11.3 en el comma four.** openpilot 0.11.3 rediseñó la pantalla del comma four: un panel lateral negro a la izquierda con el icono del conductor, el indicador longitudinal y el volante, y la cámara a su derecha. Live View ahora sigue la versión que usa tu comma, así que un comma con 0.11.3 muestra el nuevo aspecto y las versiones anteriores conservan el antiguo.
- **sunnypilot 2026.003.** En la versión más reciente de sunnypilot, basada en openpilot 0.11.3, el comma 3X no tiene botón de modo experimental, como ya no lo tiene la propia pantalla de sunnypilot. Las versiones anteriores de sunnypilot y los forks con su pantalla anterior se ven como antes.

Ninguno se ha conducido aún con CommaView. El entorno de ejecución se compila y se comprueba con el nuevo diseño de openpilot 0.11.3.

## También en 0.0.167

- **Mantener la barra de estado.** Ajustes › Pantalla › Mantener la barra de estado muestra el reloj del teléfono encima de Live View en lugar de usar toda la pantalla.
- **Primero la actualización del entorno.** Cuando tu comma tiene una actualización del entorno de ejecución, su tarjeta en Inicio aparece antes que ¿Adónde vas?.
- **Funciones nuevas sin Actualizar acceso.** La app recoge por sí sola lo que está activado para tu cuenta, la primera vez que se abre tras una actualización y como mucho cada 10 minutos después.
- **Emparejar desde la pantalla del comma.** En un comma con el fork de sunnypilot de CommaView, Ajustes › CommaView en el comma muestra un código de un solo uso: escanéalo en CommaView, o escríbelo con la dirección del comma. Funciona una vez, durante 10 minutos. Con el entorno de ejecución `v0.0.63-beta`, el fork de sunnypilot de CommaView se instala como sunnypilot.
- **Números como los escribe tu idioma**: «1,2 GB» y «1,2 km» en alemán, francés, español, portugués, turco y ucraniano. Quedan menos palabras en inglés, y las traducciones suenan mejor.
- **Imágenes de coches** para 16 coches más nuevos, y dos redibujadas.
- **Los paquetes de superposición** pueden dibujar la marcha, usar fuentes propias, seguir el tema de la app y dibujar la curva de la trayectoria. El estudio de paquetes funciona en un teléfono.

## Acceso anticipado

Las rutas desde tu propia cuenta de Mapbox (con tráfico en directo), Transmitir a X, Twitch, Kick y Facebook, Solo vídeo para FrogPilot y KisaPilot, los ajustes del fork, la creación de paquetes de superposición y Surround siguen activados por cuenta, para un grupo limitado de testers. Si quieres ayudar a probarlos, escríbenos en nuestro [Discord](https://discord.gg/UuMhz9K8ft) y prepárate para contarnos qué tal van en tus viajes.

## Cómo actualizar

CommaView está en una beta solo por invitación. Si estás dentro, la app te ofrece 0.0.167 por sí sola. Actualiza CommaView, luego el entorno de ejecución de tu comma desde la app, y reinicia el comma cuando te lo pida.

## Para saber más

- [Navegación](/es/guides/navigation)
- [Qué forks de openpilot funcionan con CommaView](/es/forks)
- [Novedades](/es/whats-new) de cada versión

CommaView no es oficial ni está afiliado a comma.ai, sunnypilot, StarPilot, carrotpilot ni los demás forks mencionados. Es software beta y no es un sistema de seguridad: nunca dejes que te distraiga de la conducción.
