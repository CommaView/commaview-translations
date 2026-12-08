---
title: "CommaView 0.1.0: Google Play, TestFlight para iPhone y iPad, y los ajustes de tu fork"
description: "CommaView 0.1.0 lleva a los miembros a Google Play y a TestFlight en iPhone y iPad, abre los ajustes de tu fork a todos y arregla las grabaciones que nunca se procesaban."
date: 2026-12-06
slug: commaview-0-1-0-google-play-testflight
tags:
  - google play
  - fork settings
  - iphone
  - recordings
  - runtime
heroLabel: "Notas de versión"
draft: false
---

CommaView 0.1.0 ya está disponible para todos en la beta. Los miembros ahora consiguen CommaView en **Google Play** en Android y en **TestFlight en iPhone y iPad**, y las tiendas lo mantienen actualizado. **Los ajustes de tu fork** están en Ajustes del dispositivo para todos, y se cambian con el coche encendido, tal como lo permite la propia pantalla de tu fork. Arregla las **grabaciones que nunca se procesaban** («invalid source snapshot clock»), y su entorno de ejecución espera a que los codificadores de vídeo de openpilot se estabilicen al arrancar.

Llega con el entorno de ejecución `v0.0.64-beta`. Actualiza primero CommaView, luego el entorno desde la app cuando te lo ofrezca, y reinicia el comma cuando la app te lo pida. Incluye todo lo de 0.0.167 y de la alfa de 0.0.168.

La versión salta de 0.0.168 a 0.1.0 con el paso a las tiendas. A partir de ahora, un parche (0.1.1, 0.1.2) son correcciones, y la siguiente versión menor (0.2.0) trae funciones nuevas.

## Google Play y TestFlight

Inicia sesión en [my.commaview.com](https://my.commaview.com): **Get the app** muestra tus enlaces a las tiendas, la prueba de Google Play en Android y TestFlight en iPhone y iPad, con lo que hay que hacer en cada una. Nuestro sitio ya no ofrece la app para descargar.

- **En Android**, Google Play instala CommaView y lo actualiza. El aviso de actualización de la app sigue, y abre Google Play. Google Play invita a los testers por su cuenta de Google, así que una cuenta sin dirección de Google recibe antes **Añadir una cuenta de Google**.
- **¿Ya lo instalaste desde nuestro sitio?** Tu app te ofrece una última actualización desde el sitio, que muestra **CommaView se muda a Google Play**. Es la misma app: Play la actualiza sin reinstalarla, y tus commas, ajustes y grabaciones se quedan.
- **En iPhone y iPad**, TestFlight instala CommaView. Es la misma app, de un mismo código compartido, y es más nueva que la de Android: cuéntanos qué falta o qué falla en [Discord](https://discord.gg/UuMhz9K8ft) o desde Informar de un problema.
- **Prueba en las dos.** Un miembro en una plataforma puede pedir la otra desde la página de la cuenta.
- **Inicia sesión** con Google, Apple o un código por correo en todas las plataformas. Inicia sesión de la misma forma en cada teléfono: un inicio de sesión con Apple que oculta tu correo, o un Apple ID cuyo correo no es el de tu cuenta de Google, crea una cuenta aparte.

La [política de privacidad](/privacy) dice qué reciben Google y Apple para darte acceso.

## Los ajustes de tu fork

Los ajustes propios de tu software de conducción están en Ajustes del dispositivo, bajo su nombre: **Ajustes de sunnypilot**, **Ajustes de StarPilot**, etc. Empezaron con los testers y ahora están activados para todos. CommaView los muestra como los describe el fork, y el comma comprueba cada cambio.

- **Con el coche encendido.** Con el entorno de ejecución `v0.0.64-beta`, un ajuste ya no se bloquea con el coche encendido: cada uno sigue la propia pantalla del fork, marcado «Solo con el coche apagado» o «Solo con openpilot desactivado» donde el fork lo bloquea, y el resto cambia al momento.
- **Cambios que esperan.** Un cambio que el coche aún no puede aceptar espera en el comma y se aplica cuando el coche lo permite, por ejemplo cuando aparcas. Una tarjeta muestra lo que está esperando, con Deshacer.
- **Cambios que preguntan antes.** Un cambio de conducción o de privacidad abre una hoja que dice lo que hace antes de que confirmes.
- **Copias de seguridad.** Haz una copia de seguridad de los ajustes de tu fork y restáurala, guardada solo en tu teléfono.
- **Pantallas grandes.** En una tablet o en la pantalla del coche, el menú se queda a la izquierda junto a la página que abres.

Todos los forks de la lista de CommaView tienen sus ajustes ordenados así. Cuéntanos en [Discord](https://discord.gg/UuMhz9K8ft) si alguno de los tuyos se comporta distinto que en la propia pantalla del fork.

## Grabaciones que no se procesaban

Una grabación podía quedarse en «Descargando» cada vez con «invalid source snapshot clock», casi siempre una hecha en el primer viaje tras reiniciarse el comma. El comma guardaba en ella los datos del coche sin hora, y la app rechazaba la grabación entera. CommaView ahora procesa estas grabaciones, incluidas las que ya están en tu comma, y el entorno de ejecución `v0.0.64-beta` deja de guardarlas así.

## Un entorno de ejecución más sólido

- **Vídeo tras un arranque.** En algunos arranques, el codificador de vídeo de openpilot se retrasaba unos segundos después de empezar y se detenía durante el resto del arranque, así que Live View y las grabaciones propias de openpilot no tenían vídeo hasta reiniciar. Se vio sobre todo en el primer arranque tras una actualización del entorno. El entorno ahora espera, al arrancar, a que los codificadores funcionen de forma estable (o a que openpilot esté detenido, o a que pasen 2 minutos) antes de empezar. Creemos que esto lo arregla; si Live View se ve en negro tras un arranque, envía un informe desde Ajustes › Soporte y diagnóstico.
- **Servicios más sólidos.** Un puerto de transmisión que no se puede abrir ya no hace caer el puente de vídeo, una conexión de telemetría que falla se cierra sola en lugar de llevarse a todos los espectadores, y la rotación de registros ya no pierde lo que se escribe mientras rota.
- **Quitar el último teléfono.** Cuando no se puede quitar el último teléfono del comma, ahora CommaView lo sabe, en lugar de mostrarlo como quitado.
- **La staging más reciente de openpilot.** Las compilaciones staging de openpilot quitaron a propósito el ajuste del modo experimental, así que CommaView lo oculta ahí.

## También en 0.1.0

- **Android 16.** La app apunta a Android 16, como exige Google Play.
- **Exportar reproducciones.** Un teléfono sin codificador HEVC exporta en H.264, y un teléfono lleno dice «No hay suficiente espacio libre».
- **Los informes dicen qué compilación los envió**, y desde qué sistema, para que podamos distinguir una compilación de TestFlight de otra.

## Acceso anticipado

Las rutas desde tu propia cuenta de Mapbox, Transmitir a X, Twitch, Kick y Facebook, Solo vídeo para FrogPilot y KisaPilot, la creación de paquetes de superposición y Surround siguen activados por cuenta, para un grupo limitado de testers. Si quieres ayudar a probarlos, escríbenos en nuestro [Discord](https://discord.gg/UuMhz9K8ft) y prepárate para contarnos qué tal van en tus viajes.

## Cómo actualizar

CommaView está en una beta solo por invitación. Si estás dentro, inicia sesión en [my.commaview.com](https://my.commaview.com) y sigue **Get the app** para tu teléfono; una app instalada desde nuestro sitio ofrece su última actualización por sí sola y dice adónde ir. Después actualiza el entorno de ejecución de tu comma desde la app, y reinicia el comma cuando te lo pida.

## Para saber más

- [Cómo funcionan las versiones de CommaView](/es/guides/releases)
- [Qué forks de openpilot funcionan con CommaView](/es/forks)
- [Novedades](/es/whats-new) de cada versión

CommaView no es oficial ni está afiliado a comma.ai, Google, Apple ni los forks mencionados. Es software beta y no es un sistema de seguridad: nunca dejes que te distraiga de la conducción.

Google Play y el logotipo de Google Play son marcas comerciales de Google LLC. TestFlight, iPhone y iPad son marcas comerciales de Apple Inc.
