---
title: "Solucionar una configuración que se detiene"
description: "Qué significan los mensajes de la configuración de CommaView, en el orden en que avanza: SSH, la instalación y el emparejamiento. Busca el mensaje que ves y qué hacer."
topic: troubleshooting
order: 1
kind: fixes
lede: "Busca el mensaje que aparece en pantalla. Una instalación guiada nueva usa SSH. Si CommaView ya funciona en el comma, puedes emparejar el teléfono con una invitación sin usar SSH."
parked: true
updated: 2026-12-26
needs:
  - title: "En P"
    text: "El coche en P con openpilot desactivado, y encendido: sin un arnés de alimentación, apagarlo también apaga el comma."
  - title: "Una sola red"
    text: "Tu teléfono en el mismo Wi‑Fi que el comma, o en su punto de acceso. Que un portátil alcance el comma no demuestra que tu teléfono pueda."
steps:
  - id: read
    title: "Lee lo que dice la configuración y copia los detalles"
    body: |
      Cuando la instalación falla, la configuración dice qué salió mal, si tu comma quedó como estaba y qué hacer. Busca esa frase más abajo, en [Si no funciona](#fixes).

      **Copiar detalles** copia el informe que lee soporte: la versión de la app, la versión publicada, la última etapa del instalador y toda su salida. Pégalo en un correo a support@commaview.com cuando el mensaje lo pida. El informe de instalación y el paquete de soporte son distintos.
    tabs:
      - label: "Falló la instalación"
        body: "La configuración dice qué falló y ofrece **Copiar detalles**."
      - label: "Falló SSH"
        body: "Antes de instalar nada, la configuración dice por qué no pudo entrar en el comma, como **Falló la autenticación SSH**, y qué revisar."
  - id: address
    title: "Revisa la dirección del comma"
    body: |
      El comma tiene una dirección distinta en cada red: el Wi‑Fi de casa, un punto de acceso, una VPN. Usa la de la red en la que está ahora tu teléfono. [Elige tu comma](/es/guides/setup#step-choose-comma)
  - id: pair-code
    title: "Empareja con un código nuevo"
    body: |
      En un teléfono vinculado, toca [Mostrar invitación](/es/guides/another-phone#step-show-invitation) para obtener una invitación nueva.

      **Tras una instalación manual** — Introduce los 12 caracteres de la invitación en 10 minutos, antes de que se reinicie el comma. Los guiones son opcionales. Para obtener una nueva invitación, ejecuta `/data/commaview/commaviewd phones screen-invite` por SSH en el comma.
    screen: setup-manual-add
  - id: runs
    title: "¿Ya está instalado? Empareja en su lugar"
    body: |
      **Inicio** → [Añadir un comma](/es/guides/another-phone#step-add-comma) → **Introducir dirección y código**

      [Vincular instalación existente](/es/guides/setup#step-choose-comma) — Usa la invitación de 12 caracteres de la instalación o de un teléfono vinculado. ¿Sin invitación? **Reinstalar o reparar con SSH**
  - id: no-video
    title: "Instalado y emparejado, pero sin vídeo"
    body: |
      [En Live View: espera o reintenta](/es/guides/comma-not-found#step-live-view)
fixes:
  - q: "«Falló la autenticación SSH.»"
    a: "Comprueba que la clave de CommaView está en [GitHub](/es/guides/setup#step-ssh-key) (con cualquier título) y que SSH está activado en el comma. Si introdujiste tu usuario de GitHub en el comma antes de añadir la clave, quítalo y vuelve a introducirlo para que el comma descargue tus claves de nuevo. **Reintentar** · [**Vincular instalación existente**](#step-runs)"
  - q: "«Conexión rechazada en 192.168.1.50:22. Asegúrate de que SSH está activado en tu comma.»"
    a: "En el comma, ve a **Ajustes → Developer** y activa [SSH](/es/guides/setup#step-comma-ssh)."
  - q: "«Se agotó el tiempo de conexión con …» o «No hay ruta a …»"
    a: "Tu teléfono no alcanza esa dirección. Comprueba que tu teléfono está en el mismo Wi‑Fi que el comma, o en su punto de acceso, que el comma está despierto (con el coche encendido) y que la dirección IP es la del comma en esta red."
  - q: "«No se encontró ningún comma en … Comprueba la dirección IP.»"
    a: "Nada respondió en esa dirección. Comprueba la IP en **Ajustes → Red** del comma."
  - q: "«La identidad SSH de este comma cambió desde la última configuración.»"
    a: "Si restableciste o reinstalaste el comma, vuelve a hacer la configuración."
  - q: "«CommaView no pudo crear su clave SSH en este teléfono. Vuelve a intentarlo o usa tu propia clave SSH.»"
    a: "Toca **Reintentar**, o **Usar mi propia clave SSH** para importar un par de claves que ya tienes en GitHub."
  - q: "«Instalación en cola.»"
    a: "El coche estaba en marcha, así que el comma puso la instalación en cola en lugar de interrumpir el viaje. Pon el coche en P con openpilot desactivado, déjalo uno o dos minutos con el coche encendido y toca **Finalizar configuración**. [Inicia la instalación segura](/es/guides/setup#step-safe-install)"
  - q: "«El coche está en marcha, así que la instalación no se ejecutó.»"
    a: "Pon el coche en P con openpilot desactivado y vuelve a intentarlo."
  - q: "«Ya hay otra instalación, actualización o reparación de CommaView en curso en tu comma.»"
    a: "Espera unos minutos a que termine y vuelve a intentarlo."
  - q: "«Tu comma no pudo descargar CommaView.»"
    a: "Comprueba que el teléfono tenga internet incluso cuando esté conectado al Wi‑Fi del comma, o conecta el comma a internet. Vuelve a intentarlo."
  - q: "«La descarga de CommaView llegó a tu comma incompleta o dañada.»"
    a: "Vuelve a intentarlo. Si vuelve a pasar, copia los detalles y envíalos a support@commaview.com."
  - q: "«Tu comma se quedó sin espacio de almacenamiento durante la instalación.»"
    a: "Vuelve a intentarlo más tarde. Si vuelve a pasar, copia los detalles y envíalos a support@commaview.com."
  - q: "«CommaView aún no es compatible con el software de conducción de tu comma.»"
    a: "Tu comma usa un software en el que CommaView no puede instalarse. [Comprueba con qué forks funciona](/es/guides/forks). Para pedir el tuyo, copia los detalles y envíalos a support@commaview.com."
  - q: "«CommaView no puede añadir su vista a … de forma segura»"
    a: "Tu fork es uno que CommaView no incluye, y su comprobación vio que su pantalla difiere donde CommaView se conecta a ella. No se cambió nada en tu comma. Para pedir tu fork, copia los detalles y envíalos a support@commaview.com."
  - q: "«El comma 3 no es compatible»"
    a: "CommaView funciona con el comma 3X y el comma four. La versión de openpilot del comma 3 está congelada y dibuja su pantalla de otra forma, así que CommaView no puede mostrar su superposición."
  - q: "«CommaView no arrancó en tu comma después de la instalación.»"
    a: "Reinicia tu comma y vuelve a intentarlo. Si vuelve a pasar, copia los detalles y envíalos a support@commaview.com."
  - q: "«Falló la verificación. No se pudo acceder a la API de CommaView en 192.168.1.50:5002.»"
    a: "La instalación terminó, pero tu teléfono no alcanza el entorno de ejecución. Comprueba que tu teléfono sigue en la red del comma y vuelve a intentarlo."
  - q: "No se pudo canjear el código de emparejamiento."
    a: "El código caducó, ya se usó o se escribió mal. Consigue uno nuevo ([Empareja con un código nuevo](#step-pair-code))."
  - q: "«Falló el emparejamiento: no se pudo acceder a la API del entorno de CommaView»"
    a: "Tu teléfono no alcanza el comma en esa dirección. Revisa el punto de acceso o la red y vuelve a intentarlo."
  - q: "«CommaView no arrancará solo tras reiniciar»"
    a: "CommaView está instalado, pero nada lo inicia cuando arranca tu comma: el `/data/continue.sh` de tu comma no tiene la línea `exec ./launch_openpilot.sh`. Cuando la tenga, vuelve a instalar CommaView."
related: [setup, comma-not-found, support-bundle]
---

## Instalación guiada nueva

1. **SSH** · 22
2. **La instalación**: El comma descarga el entorno de ejecución y lo instala. Si falla la descarga, el teléfono lo descarga y lo envía al comma para que lo instale. Lee su resultado antes de pasar a lo siguiente.
3. **El entorno de ejecución**, puerto 5002 en el comma: la configuración comprueba que responde y luego se empareja con él.
4. **Emparejamiento**
5. **Live View** · 8200–8202

## Seguridad

Haz la configuración, las instalaciones y la solución de problemas con el coche en P y openpilot desactivado. Nunca configures ni toques la app mientras conduces.
