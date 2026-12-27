---
title: "Actualizar el entorno de ejecución de tu comma"
description: "Actualiza el entorno de ejecución desde Inicio o los ajustes del dispositivo. Mantén el comma conectado a la corriente."
topic: account
order: 1
kind: walkthrough
lede: "Actualiza el entorno de ejecución desde Inicio o los ajustes del dispositivo. Mantén el comma conectado a la corriente."
updated: 2026-12-26
needs:
  - title: "El teléfono y el comma juntos"
    text: "En el mismo Wi‑Fi que el comma, o en su punto de acceso."
  - title: "El coche encendido"
    text: "Deja el coche encendido, en P. Sin un arnés de alimentación, apagarlo también apaga el comma."
howItWorks:
  - title: "CommaView"
    text: "Muestra las versiones instalada y disponible del entorno de ejecución."
  - title: "Tu comma"
    text: "Detente, pon la marcha en P y desactiva openpilot. Mantén el coche en P durante 10 segundos."
    edge: "reinicio"
  - title: "Live View"
    text: "Vuelve a empezar cuando el comma se reinicia."
steps:
  - id: app-first
    title: "Actualiza primero CommaView"
    body: |
      [Actualiza la app](/es/guides/releases#step-app-update) antes de aceptar la actualización del entorno de ejecución.
    note: "Actualiza CommaView en todos los teléfonos, tablets y pantallas del coche que ven este comma antes de actualizar su entorno de ejecución."
  - id: open
    title: "Abre la actualización del entorno"
    tabs:
      - label: "Desde Inicio"
        body: "Compara **Instalado** y **Disponible**. En **Actualización del entorno lista**, toca **Actualizar entorno** para enviar la solicitud de inmediato. El comma esperará si hace falta. Si Inicio indica que el entorno es demasiado antiguo, toca **Revisar actualización** si aparece. Comprueba el estado del coche. Toca **Actualizar entorno** si está listo o **Poner en cola** para esperar."
        screen: home-runtime-update-review
      - label: "Desde Ajustes del dispositivo"
        body: "Abre los **Ajustes del dispositivo** del comma y luego **Entorno de ejecución** (muestra **Actualizar** cuando hay uno listo). La página muestra el entorno instalado y el disponible. Toca **Actualizar ahora**."
        screen: device-runtime
        pins:
          - target: update-now
            text: "**Actualizar ahora**."
  - id: install
    title: "Instalar actualización / Poner en cola"
    body: |
      **Desde Ajustes del dispositivo** · Toca **Instalar actualización** si todo está listo o **Poner en cola** si el coche se mueve o se desconoce su estado.

      Detente, pon la marcha en P y desactiva openpilot. Mantén el coche en P durante 10 segundos. En las comprobaciones en vivo, busca **Marcha** → **En P** y openpilot → **Desactivado**. El comma comprueba las señales cada segundo. Si pierde alguna, la cuenta atrás vuelve a empezar. Con el contacto apagado, espera un minuto. Si se confirma que no hay coche conectado, no hay espera.

      Antes de enviar la solicitud, las comprobaciones se actualizan cada dos segundos. Durante la espera, fíjate en la barra y los segundos que indica el comma.
  - id: queued
    title: "Ejecutar en segundo plano"
    body: |
      Usa **Ejecutar en segundo plano** durante la espera o **Descartar** durante una pausa. Toca la tarjeta de Inicio para volver a abrirla. Tras dos minutos, Inicio se encarga del seguimiento si cerraste el diálogo de ajustes. La solicitud sigue en cola.

      **Actualización en pausa** — Se perdió la señal del coche. El comma sigue comprobándola. Quédate en Park para la nueva cuenta atrás.

      **Reconectando…** — Vuelve a conectarte al comma y consulta Inicio antes de volver a intentarlo. La instalación podría seguir en curso.
    screen: runtime-safe-update-countdown
  - id: progress
    title: "Deja que avance"
    body: |
      **Descargando** → **Instalando** → **Reiniciar el comma**

      El comma descarga la versión, comprueba que está completa y sin alterar, la instala y reinicia CommaView, y la app muestra cada paso. En Android puedes cambiar de app o bloquear el teléfono: la actualización sigue, y su notificación muestra cuánto lleva. En iPhone y iPad, iOS solo mantiene un rato una app que no está en pantalla, así que deja CommaView abierto; si la actualización termina mientras no está en pantalla, una notificación lo dice.

      Hasta que el comma empieza a instalar, **Cancelar actualización** la detiene, y no cambia nada en tu comma.
    screen: runtime-update-progress
  - id: reboot
    title: "Reinicia el comma para terminar"
    body: |
      Tras una actualización del entorno, el comma necesita un reinicio antes de que CommaView vuelva a transmitir desde él: openpilot solo carga el nuevo código de pantalla de CommaView cuando el comma se reinicia. La app nunca lo reinicia por su cuenta.

      Toca **Reiniciar comma** en la tarjeta de Inicio, o **Reiniciar el comma ahora** en el diálogo, con el coche apagado o en P. openpilot se detiene durante un minuto. También puedes reiniciarlo desde el propio comma: **Ajustes → Dispositivo → Reiniciar**.
check: "**Actualizado** · Tras el reinicio, Live View se reproduce con su superposición."
fixes:
  - q: "«El entorno de este comma es más nuevo que el que instala esta app»"
    a: "Actualiza CommaView y vuelve a intentarlo. No se cambió nada en el comma."
  - q: "«Se necesita actualizar»"
    a: "Esta app y el entorno de este comma no son lo bastante nuevos el uno para el otro. Actualiza primero CommaView y luego el entorno."
  - q: "«El comma no instaló …: usa …, que no figura en CommaView»"
    a: "Se conserva el entorno anterior. Consulta las [opciones para forks que no aparecen en la lista](/es/guides/forks#step-unlisted). [Elige tu comma en la configuración](/es/guides/setup#step-choose-comma) y pulsa **Reinstalar o reparar con SSH** si aparece esa opción."
  - q: "«El coche volvió a arrancar cada vez que empezaba, así que el comma dejó de intentarlo»"
    a: "Si el coche se pone en marcha e interrumpe cinco intentos de inicio, aparca y toca **Reintentar**."
  - q: "«Actualización del entorno revertida»"
    a: "El comma dejó el entorno que tenía. Vuelve a intentarlo y, si vuelve a fallar, [envía un paquete de soporte](/es/guides/support-bundle)."
  - q: "«CommaView ya está actualizando o desinstalando un entorno»"
    a: "Solo se ejecuta una tarea del entorno a la vez. Vuelve a intentarlo cuando termine."
  - q: "Sin superposiciones ni telemetría tras la actualización"
    a: "El comma aún no se ha reiniciado. Reinícialo con el coche apagado o en P."
related: [releases, uninstall, another-phone]
---
