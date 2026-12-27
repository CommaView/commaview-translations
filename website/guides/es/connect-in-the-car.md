---
title: "Conectar en el coche sin el Wi‑Fi de casa"
description: "Pon tu teléfono y tu comma en una misma red en el coche: el punto de acceso de tu teléfono, el del comma o el de una pantalla del coche, y qué hacer si CommaView no alcanza el comma."
topic: start
order: 3
kind: walkthrough
lede: "Live View va directamente del comma a tu teléfono por una red local, no por internet. A CommaView no le importa de quién sea la red: tu teléfono y el comma solo tienen que estar en la misma. En el coche, suele ser un punto de acceso."
parked: true
updated: 2026-12-26
needs:
  - title: "CommaView configurado"
    text: "Tu comma emparejado con este teléfono. ¿Aún no? [Configurar CommaView](/es/guides/setup)."
  - title: "El coche encendido"
    text: "El comma duerme cuando el coche está apagado. Enciende el coche, en P."
howItWorks:
  - title: "Tu comma"
    text: "Ofrece Live View y las grabaciones en la red en la que está."
    edge: "un punto de acceso"
  - title: "Tu teléfono"
    text: "El emparejamiento se conserva al cambiar de red."
steps:
  - id: network
    title: "Pon el teléfono y el comma en una misma red"
    body: |
      Elige la que mejor encaje con tu coche: la que se enciende sola cuando arranca el coche suele ser la más cómoda. El comma se une a una red desde su propia pantalla, en **Ajustes › Red**.
    tabs:
      - label: "El punto de acceso de tu teléfono"
        body: "Activa el punto de acceso de tu teléfono y une el comma a él. CommaView, en el mismo teléfono, alcanza el comma a través de él, y el comma también obtiene internet por él."
      - label: "El punto de acceso del comma"
        body: "Activa el punto de acceso del comma (openpilot lo llama tethering: en un comma four, **Ajustes › Red › enable tethering**; en un comma 3X, **Ajustes › Red › Avanzado › Enable Tethering**) y únete a él desde los ajustes de Wi‑Fi de tu teléfono. El punto de acceso del comma no da internet."
      - label: "El punto de acceso de una pantalla del coche"
        body: "Si una AI box o una pantalla del coche puede compartir un punto de acceso (muchas con tarjeta SIM pueden), actívalo y une a él el comma, y tu teléfono si usas uno. [Pantallas del coche](/es/guides/car-screens) tiene más detalles."
  - id: home
    title: "Abre CommaView"
    body: |
      Inicio muestra tu comma **Conectado** en cuanto responde en la nueva red: CommaView lo encuentra solo, incluso en una dirección nueva.

      ¿Sigue sin conexión? [Comprueba la conexión](/es/guides/comma-not-found#step-home). Si otra VPN bloquea el acceso local, páusala y vuelve a intentarlo.
  - id: live-view
    title: "Abre Live View"
    body: |
      Toca **Abrir Live View** en Inicio.

      [Controles de Live View](/es/guides/live-view#step-open) · [¿Sin imagen?](/es/guides/comma-not-found#step-live-view) · [Otros mensajes](/es/guides/comma-not-found#fixes)
    screen: phone-home
    pins:
      - target: open-live-view
        text: "**Abrir Live View**, el botón principal de Inicio."
  - id: address
    title: "Si sigue sin aparecer, introduce su dirección"
    body: |
      Si la red bloquea la detección automática, [introduce la dirección IP del comma](/es/guides/comma-not-found#step-address). Si el punto de acceso aísla los dispositivos entre sí, usa otro.
check: "Inicio muestra tu comma **Conectado**, y Live View reproduce la carretera con la trayectoria dibujada encima."
fixes:
  - q: "CommaView dice que necesita internet para renovar"
    a: "Durante la beta, CommaView renueva de vez en cuando su pase de acceso, y el punto de acceso del comma no cuenta como internet. Dale al teléfono datos móviles o un Wi‑Fi con internet un momento."
related: [comma-not-found, car-screens, browser-view, setup-troubleshooting]
---
