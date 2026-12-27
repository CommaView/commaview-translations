---
title: "Cómo funcionan las versiones de CommaView"
description: "Cómo se publican la app CommaView y el entorno de tu comma: alfas, luego una beta, actualizaciones desde Google Play y TestFlight, entornos emparejados y actualizaciones que esperan a la P."
topic: account
order: 2
kind: reference
lede: "Actualiza primero CommaView. Solo necesitas actualizar el entorno de ejecución de tu comma si la app te lo ofrece."
updated: 2026-12-26
steps:
  - id: version
    title: "Mira qué versión tienes"
    body: |
      Abre Ajustes › **Acerca de** para ver la versión instalada. En Android, debajo verás **Actualizada** o la actualización disponible.
    screen: support-about
    pins:
      - target: version
        text: "La versión de la app."
      - target: up-to-date
        text: "**Actualizada**, o la versión lista para ti."
  - id: app-update
    title: "Actualiza la app desde su tienda"
    body: |
      En Android, toca **Actualizar** cuando aparezca en la parte superior de Inicio o en **Acerca de**. Sigue los pasos de Google Play. En iPhone o iPad, abre TestFlight e instala la última versión de CommaView disponible para ti. En pantallas estrechas puede aparecer solo el icono de actualización.

      Si una versión antigua de Android instalada desde nuestro sitio te ofrece una última actualización, sigue las instrucciones para pasar a Google Play. Conservarás tus commas, ajustes y grabaciones.
  - id: runtime
    title: "Comprueba si hay una actualización en Inicio"
    body: |
      Si ves **Actualización del entorno lista** en Inicio, comprueba los [requisitos](/es/guides/update-runtime) y [revisa la actualización](/es/guides/update-runtime#step-open).
related: [update-runtime, uninstall, setup]
---

## Alfa y luego beta

- Cada versión sale primero como una serie de versiones alfa para unos pocos testers.
- Cuando una alfa se mantiene estable, se convierte en la beta de esa versión y llega a todos los invitados.
- Google Play y TestFlight te dan la versión adecuada para ti: [my.commaview.com](https://my.commaview.com) muestra dónde conseguirla. [Instalar CommaView por primera vez](/es/guides/setup#step-get-the-app)

## Firmadas y emparejadas

- Cada app de Google Play o TestFlight es una versión de lanzamiento firmada, nunca una versión de depuración.
- Cada versión de la app indica el entorno de ejecución con el que se probó, y la app instala exactamente ese en tu comma.
- A una app anterior nunca se le ofrece un entorno con el que no se haya probado. Un comma cuyo entorno es más nuevo que el que instala la app lo indica: actualiza CommaView y vuelve a intentarlo.

## Actualizar tu comma de forma segura

- [Actualizaciones en cola](/es/guides/update-runtime#step-queued) · [Reiniciar tu comma](/es/guides/update-runtime#step-reboot)
- Puedes quitar el entorno de ejecución desde Ajustes del dispositivo cuando quieras: [Quitar CommaView](/es/guides/uninstall).

## Dónde te enteras

- La app te avisa cuando hay una versión nueva lista.
- [Novedades](/whats-new) enumera cada cambio.
- Te escribimos por correo sobre los cambios importantes, y puedes enviar comentarios desde la app cuando quieras (Ajustes › **Soporte y diagnóstico**).
