---
title: "Añadir otro teléfono o tablet"
description: "Da a otro teléfono, tablet o pantalla del coche su propia clave para tu comma con una invitación de 10 minutos, y consulta y quita los teléfonos que tienen una."
topic: start
order: 4
kind: walkthrough
lede: "Cada teléfono que ve tu comma tiene su propia clave. Para añadir otro teléfono, tablet o pantalla del coche, muestra una invitación en un teléfono que ya tenga tu comma y escríbela o escanéala en el nuevo. Sin SSH y sin volver a configurar nada."
parked: true
updated: 2026-12-26
needs:
  - title: "Un teléfono con clave"
    text: "Un teléfono ya emparejado con tu comma. [Configurar CommaView](/es/guides/setup#step-choose-comma)"
  - title: "CommaView en el nuevo"
    text: "Instalado y con la sesión iniciada. [Consigue la app](/es/guides/setup#step-get-the-app)."
  - title: "La misma red"
    text: "Ambos en el mismo Wi‑Fi que el comma, o en su punto de acceso."
howItWorks:
  - title: "Tu teléfono"
    text: "Pide al comma una invitación: un código o un código QR, válido durante 10 minutos."
  - title: "El teléfono nuevo"
    text: "Se une con la invitación y obtiene su propia clave."
    edge: "red local"
  - title: "Tu comma"
    text: "Avisa a cada teléfono con clave de que uno nuevo tiene una."
steps:
  - id: device-settings
    title: "En tu teléfono, abre Emparejar otro teléfono"
    body: |
      En el teléfono que ya tiene tu comma, abre los **Ajustes del dispositivo** del comma desde Inicio y luego **Emparejar otro teléfono**.
    screen: device-settings
    pins:
      - target: pairing-row
        text: "**Emparejar otro teléfono**: un código de corta duración para que otro teléfono o tablet pueda conectarse."
  - id: show-invitation
    title: "Muestra una invitación"
    body: |
      En **Teléfonos con clave**, **Añadir otro teléfono** muestra una invitación para un teléfono que aún no tiene este comma. Toca **Mostrar invitación**.
    screen: device-pairing
    clip: invitation
    pins:
      - target: show-invitation
        text: "**Mostrar invitación**."
      - text: "Los teléfonos con clave para este comma, este primero."
  - id: invitation
    title: "Deja la invitación en pantalla"
    body: |
      **Añadir otro teléfono** muestra un código en tres grupos, un código QR y la dirección IP del comma. Vale durante 10 minutos y funciona una sola vez. Cuando caduque, muestra una nueva. Escribe los 12 caracteres en tres grupos de cuatro. Puedes omitir los guiones.
    screen: invitation-dialog
    pins:
      - target: code
        text: "El código que escribes en el teléfono nuevo."
      - target: qr
        text: "O el código QR que escaneas."
      - text: "**Caduca en …**: 10 minutos desde que se muestra."
  - id: add-comma
    title: "En el teléfono nuevo, añade el comma"
    body: |
      En el teléfono nuevo, toca **Emparejar un comma que ya usa CommaView** en **Conecta tu comma**. Si ya tiene un comma, toca **Añadir un comma** en Inicio.

      Tu comma aparece en **En esta red**. Tócalo, o toca **Escanear código QR** y escanea la invitación. Si no aparece, toca **Introducir dirección y código**. [Buscar la dirección IP del comma](/es/guides/comma-not-found#step-address)
    screen: add-comma
    pins:
      - target: found-comma
        text: "Tu comma, encontrado en esta red."
      - target: scan-qr
        text: "**Escanear código QR** para escanear la invitación."
      - target: enter-address
        text: "**Introducir dirección y código** cuando no aparece."
  - id: pair
    title: "Escribe la invitación y empareja"
    body: |
      Comprueba la **IP del comma**, escribe la invitación en **Código de invitación** (o toca el botón QR para escanearla) y toca **Emparejar comma**. El teléfono nuevo obtiene su propia clave y muestra tu comma en Inicio.
    screen: pair-comma-dialog
  - id: new-key
    title: "Confírmalo en tus otros teléfonos"
    body: |
      Cada teléfono con clave recibe el aviso **Un teléfono nuevo tiene clave**, con su nombre y cuándo. Toca **Es mío**. Si no es uno de los tuyos, toca **Quitar**; **Revisar teléfonos** abre **Emparejar otro teléfono**, donde aparecen todos los teléfonos con clave.
    screen: new-phone-key-alert
    pins:
      - target: mine
        text: "**Es mío**, para tu propio teléfono o tablet."
      - target: review
        text: "**Revisar teléfonos** muestra todos los teléfonos con clave."
check: "El teléfono nuevo muestra tu comma en Inicio y abre Live View. En tu primer teléfono, **Emparejar otro teléfono** lo muestra en **Teléfonos con clave**."
fixes:
  - q: "«No se pudo unir con esa invitación»"
    a: "Revisa la IP y los 12 caracteres. Si la invitación ya se usó o caducó, toca [Mostrar invitación](/es/guides/another-phone#step-show-invitation) en el teléfono emparejado."
  - q: "«El entorno de este comma es anterior a las claves de teléfono»"
    a: "Primero actualiza el entorno de ejecución del comma: [Actualizar el entorno de ejecución de tu comma](/es/guides/update-runtime#step-app-first). Después muestra la invitación."
  - q: "«No se puede alcanzar este comma»"
    a: "Ambos teléfonos deben estar en el mismo Wi‑Fi que el comma, o en su punto de acceso. [Conectar en el coche](/es/guides/connect-in-the-car)."
  - q: "¿No tienes a mano un teléfono emparejado?"
    a: "[Configurar CommaView](/es/guides/setup#step-choose-comma)"
related: [car-screens, update-runtime, connect-in-the-car, setup]
blogPost: commaview-0-0-166-languages-browser-view
---

## Quitar un teléfono

En un teléfono con clave, abre los **Ajustes del dispositivo** del comma y luego **Emparejar otro teléfono**. Elige el teléfono en la lista y toca **Quitar**. No podrá volver a alcanzar este comma hasta que se añada de nuevo, con una invitación o configurando el comma.

## Teléfonos con un CommaView anterior

[Primero actualiza CommaView en todos los dispositivos, incluidas las pantallas del coche.](/es/guides/update-runtime#step-app-first)

Los teléfonos ya emparejados pueden usar el token compartido durante 90 días desde que el primero obtiene una clave. Actualiza y vuelve a conectar cada teléfono durante ese plazo para que reciba su propia clave.

**Detener ya** bloquea de inmediato los teléfonos sin clave. Revisa primero la lista.
