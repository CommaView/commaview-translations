---
title: "Configurar CommaView"
description: "Instala la app CommaView desde Google Play o TestFlight, prepara tu comma 3X o comma four y deja que la configuración guiada instale el entorno de ejecución y empareje tu comma."
topic: start
order: 1
kind: walkthrough
lede: "CommaView tiene dos partes: la app en tu teléfono, tablet o pantalla del coche Android, iPhone o iPad, y su pequeño entorno de ejecución en tu comma. Instala la app y la configuración guiada pone el entorno en tu comma, lo comprueba y lo empareja. Tarda unos minutos, con el coche en P y openpilot desactivado."
parked: true
updated: 2026-12-26
needs:
  - title: "Un comma 3X o comma four"
    text: "Con openpilot o un [fork compatible](/es/guides/forks). El comma 3 no es compatible: su versión de openpilot está congelada y dibuja su pantalla de otra forma, así que CommaView no puede mostrar su superposición. [Por qué el comma 3 no es compatible](/es#faq-comma-3)."
  - title: "Un teléfono y tu invitación"
    text: "Android 8 o posterior con Google Play, o un iPhone o iPad, y el correo al que llegó tu invitación. CommaView está en beta: inicias sesión con la cuenta invitada."
  - title: "La misma red"
    text: "Tu teléfono y el comma en una misma red local: tu Wi‑Fi, el punto de acceso de tu teléfono, el del propio comma o cualquier otra a la que ambos puedan unirse. ¿Estás en el coche? [Conectar sin el Wi‑Fi de casa](/es/guides/connect-in-the-car#step-network). El punto de acceso del comma no da acceso a Internet. Espera a que el comma descargue tus claves de GitHub antes de usarlo."
  - title: "Una cuenta de GitHub (Configuración guiada)"
    text: "El comma acepta las claves SSH del usuario de GitHub que le indiques. CommaView crea la clave; tú la añades a GitHub durante la configuración."
howItWorks:
  - title: "Tu teléfono"
    text: "Crea una clave SSH, que añades a GitHub."
    edge: "SSH"
  - title: "Tu comma"
    text: "Toma la clave de tu usuario de GitHub. CommaView instala su entorno de ejecución junto a tu fork."
    edge: "red local"
  - title: "CommaView"
    text: "Comprueba que el entorno responde y guarda tu comma. A partir de ahí se reconecta solo."
steps:
  - id: get-the-app
    title: "Consigue la app e inicia sesión"
    body: |
      Inicia sesión en [my.commaview.com](https://my.commaview.com) con el correo al que llegó tu invitación. **Get the app** muestra de dónde te llega CommaView: **Google Play** en Android, **TestFlight** en iPhone y iPad.

      - **En Android**, toca **Get it on Google Play**. Google Play invita a los testers por su cuenta de Google: usa la que indica la página, o añade una si tu cuenta aún no tiene una dirección de Google. Luego instala CommaView desde Google Play, que lo mantiene actualizado.
      - **En iPhone o iPad**, instala la app TestFlight de Apple, abre la invitación que Apple te envía por correo e instala CommaView desde TestFlight.

      Una invitación puede tardar un poco; la página te dice cuándo estás dentro.

      Lee el aviso, marca que entiendes que es software no oficial y que eres responsable de usarlo con seguridad, y toca **Entendido, continuar**.

      Si aparece **Share feature usage**, elige por separado si quieres compartir qué funciones usas cada día mientras tienes la sesión iniciada.

      El envío de diagnósticos está activado de forma predeterminada. Puedes desactivarlo. Luego toca **Continuar**. Después te pide iniciar sesión: toca **Iniciar sesión** y usa el correo al que llegó tu invitación. A partir de ahí funciona sin conexión mientras su pase de acceso sea válido.
    tabs:
      - label: "Ayuda a mejorar CommaView"
        body: "Informes de fallos y qué software de conducción usa tu comma, nunca vídeo, viajes, lugares ni nombres. Puedes cambiarlo cuando quieras en Ajustes › **Privacidad y uso compartido**. Al activar los diagnósticos, los informes de errores con sesión iniciada incluyen un identificador de cuenta seudónimo. Así Sentry cuenta las cuentas afectadas en distintos dispositivos, sin nombres ni correos electrónicos."
      - label: "Iniciar sesión"
        body: "Durante la beta, CommaView necesita tu cuenta invitada. **Iniciar sesión** abre tu navegador. Si sigues en el navegador tras iniciar sesión en Android 12 o posterior, toca **Abrir ajustes de enlaces** si aparece en CommaView. Activa **Abrir enlaces compatibles** y selecciona el dominio indicado."
        screen: sign-in
        pins:
          - target: sign-in
            text: "**Iniciar sesión** con el correo al que llegó tu invitación."
    note: "¿Instalaste CommaView desde nuestro sitio antes de diciembre de 2026? Te ofrece una última actualización, que lo pasa a Google Play y conserva tus commas, ajustes y grabaciones. ¿Lo instalas en una pantalla del coche o en una AI box conectada a la pantalla del coche? [Pantallas del coche](/es/guides/car-screens) explica su red y cómo emparejarla con tu comma."
  - id: connect
    title: "Empieza a configurar tu comma"
    body: |
      En **Conecta tu comma**, toca **Configurar CommaView en tu comma**.
    screen: onboarding-connect
    pins:
      - target: set-up-on-comma
        text: "**Configurar CommaView en tu comma**, para un comma que aún no usa CommaView."
      - target: pair-runs
        text: "¿Ya usa CommaView desde otro teléfono? Elige **Emparejar un comma que ya usa CommaView**: [Añadir otro teléfono o tablet](/es/guides/another-phone)."
  - id: setup-path
    body: |
      ¿Ya tienes una invitación de 12 caracteres? [Vincula tu comma](#step-choose-comma) y pasa a [CommaView está listo](#step-ready)
    title: "Elige cómo configurarlo"
    tabs:
      - label: "Configuración guiada"
        body: "Elige **Configuración guiada** (está marcada como Recomendado) y toca **Continuar con la configuración guiada**. CommaView crea una clave SSH, te guía en la conexión y comprueba tu comma. Los pasos siguientes la siguen."
        screen: setup-choose-method
        pins:
          - target: guided
            text: "**Configuración guiada**, marcada como Recomendado."
          - target: continue
            text: "**Continuar con la configuración guiada**."
      - label: "Configuración manual"
        body: "Solo si SSH ya funciona desde tu ordenador al comma como usuario `comma`. [Configuración manual desde un terminal](#configuración-manual-desde-un-terminal)"
        screen: setup-manual-instructions
  - id: ssh-key
    title: "Añade la clave SSH a GitHub"
    body: |
      CommaView crea una clave SSH para este teléfono. Toca **Copiar clave y abrir GitHub**: copia la clave pública y abre la página de nueva clave SSH de GitHub.

      En GitHub, pega la clave en el campo **Key**, ponle cualquier título (CommaView rellena uno) y guárdala con **Add SSH key**. Vuelve a CommaView y toca **Continuar**.
    screen: setup-ssh-key
    pins:
      - target: copy-key
        text: "**Copiar clave y abrir GitHub**. Dice «Clave SSH copiada. Abriendo GitHub…»"
      - target: own-key
        text: "**Usar mi propia clave SSH** importa un par de claves que ya tienes en GitHub."
      - target: continue
        text: "**Continuar**, cuando la clave esté guardada en GitHub."
    note: "¿Ya tienes un par de claves en GitHub? **Usar mi propia clave SSH** lo importa. La clave privada se queda en tu teléfono."
  - id: comma-ssh
    title: "Activa SSH en tu comma"
    body: |
      En la pantalla del comma, ve a **Ajustes → Developer**:

      1. En un comma 3X, toca **ADD** junto a **SSH Keys**. En un comma four, toca **ssh keys**. Introduce solo tu propio nombre de usuario de GitHub.
      2. Espera a que el comma descargue tus claves de GitHub.
      3. Activa SSH.

      Luego vuelve a CommaView y toca **Continuar**.
    note: "El comma descarga tus claves una sola vez, al introducir el usuario. ¿Lo introdujiste antes de añadir la clave? Quítalo y vuelve a introducirlo para que el comma descargue las claves de nuevo."
  - id: choose-comma
    title: "Elige tu comma"
    body: |
      CommaView muestra los commas de esta red Wi‑Fi que ya usan CommaView, así que un comma que configuras por primera vez normalmente aún no aparece. Toca **Mi comma no aparece** y escribe su dirección IP. Luego toca **Continuar**. Si ya ves el campo de dirección, escribe la IP directamente.

      Encontrarás la IP en el comma, en **Ajustes → Red**: bajo el nombre de la red en el botón de Wi‑Fi en un comma four, o en **Avanzado** en un comma 3X.

      Usa la invitación de 12 caracteres de la instalación o de un teléfono vinculado. Sin invitación, usa SSH. Se conserva la versión compatible más reciente. [Añadir otro teléfono o tablet](/es/guides/another-phone#step-show-invitation)

      **Vincular instalación existente** — Confirma la IP del comma, introduce la invitación de 12 caracteres y toca **Añadir un comma**. Si la vinculación funciona, omite la instalación y ve a [CommaView está listo](#step-ready)
    screen: setup-continue
  - id: safe-install
    title: "Inicia la instalación segura"
    body: |
      El diálogo **Instalación segura** indica en qué comma se instala. Lee la nota y toca **Iniciar instalación segura** cuando termine su breve cuenta atrás.
    tabs:
      - label: "El coche está en P"
        body: "Si el coche está en P y openpilot no está activado, CommaView se instala ya."
        screen: setup-safe-install
        pins:
          - target: start-safe-install
            text: "**Iniciar instalación segura**, tras la cuenta atrás."
      - label: "El coche está en marcha"
        body: "El comma pone la instalación en cola y la ejecuta cuando el coche está en P con openpilot desactivado, así que nunca interrumpe un viaje. La configuración muestra **Instalación en cola**: pon el coche en P con openpilot desactivado, espera uno o dos minutos y toca **Finalizar configuración**."
        screen: setup-install-queued
        pins:
          - target: finish-setup
            text: "**Finalizar configuración**, cuando el coche esté en P."
    note: "Después CommaView se conecta al comma por SSH, comprueba qué comma es e instala el entorno de ejecución con el que se probó esta versión de la app. Comprueba que la instalación responde y guarda tu comma en este teléfono. Mantén el teléfono en la misma red hasta que termine."
    warn: "Deja el coche encendido, en P. Sin un arnés de alimentación, apagar el coche también apaga el comma, y eso detiene la instalación."
  - id: ready
    title: "CommaView está listo"
    body: |
      Tu comma está instalado, emparejado, y se reconecta solo la próxima vez que arranque.
    tabs:
      - label: "CommaView está listo"
        body: "Toca **Listo**."
        screen: setup-done
        pins:
          - target: finish
            text: "**Listo** te lleva a Inicio."
      - label: "Reinicia para terminar"
        body: "A veces la configuración dice **Reinicia para terminar**: el comma transmite a tu teléfono tras un reinicio. Toca **Reiniciar comma y terminar** con el coche apagado o en P con openpilot desactivado. openpilot se detiene durante un minuto mientras reinicia."
        screen: setup-restart-to-finish
        pins:
          - target: restart
            text: "**Reiniciar comma y terminar**."
check: "Pruébalo en P antes de conducir. Inicio muestra tu coche con su comma **Conectado**, el entorno de ejecución y la dirección del comma. [Abre Live View desde Inicio](/es/guides/live-view#step-open) → Comprueba que ves la carretera. Si la app muestra un aviso o pide una reparación, resuélvelo antes de conducir. Déjalo configurado para que nunca necesite tu atención mientras conduces."
fixes:
  - q: "No se pudo conectar por SSH"
    a: "[Solucionar una configuración que se detiene](/es/guides/setup-troubleshooting#fixes)"
  - q: "Mi comma no aparece en la lista"
    a: "[Elige tu comma](#step-choose-comma) · [Revisa la dirección del comma](/es/guides/setup-troubleshooting#step-address)"
  - q: "La configuración dice que mi comma no es compatible"
    a: "En un comma 3, la configuración se detiene y ofrece **Configurar CommaView en un comma 3X o comma four**. En un fork a cuya pantalla CommaView no puede añadir su vista, la configuración lo indica y no cambia nada. [Comprueba que tu comma y tu fork son compatibles](/es/guides/forks)."
  - q: "El código de emparejamiento no funcionó"
    a: "[Muestra una invitación](/es/guides/another-phone#step-show-invitation) · [Empareja con un código nuevo](/es/guides/setup-troubleshooting#step-pair-code)"
  - q: "Conectado, pero sin vídeo"
    a: "[Instalado y emparejado, pero sin vídeo](/es/guides/setup-troubleshooting#step-no-video) · [CommaView no encuentra tu comma](/es/guides/comma-not-found)"
related: [forks, connect-in-the-car, another-phone, setup-troubleshooting]
---

## Configuración manual desde un terminal

Solo si SSH ya funciona desde tu ordenador al comma como usuario `comma`.

1. En CommaView elige **Configuración manual** y luego **Continuar con la configuración manual**. La app muestra el comando para su entorno de ejecución en **Instalar desde tu terminal**, listo para copiar (**Toca para copiar**). Copia el comando del teléfono, incluidos `--tag` y el número de versión si aparecen. El ejemplo solicita el entorno de ejecución de la versión pública actual de la aplicación.

   ```
   curl -fsSL https://commaview.com/commaviewd/install.sh \
     | ssh comma@COMMA_IP bash
   ```

2. Ejecútalo desde un ordenador en la misma red Wi‑Fi que tu comma, sustituyendo `COMMA_IP` por la dirección IP del comma ([Elige tu comma](#step-choose-comma)). Tu ordenador descarga el instalador y SSH lo ejecuta en el comma como usuario `comma`.
3. Cuando el instalador termina, CommaView arranca en el comma y muestra un código de emparejamiento de un solo uso. Introduce los 12 caracteres de la invitación en 10 minutos, antes de que se reinicie el comma.
4. De vuelta en CommaView, toca **Ya ejecuté el comando**. En **Añade tu comma**, selecciona tu comma o introduce su IP, escribe el código de emparejamiento y toca **Añadir un comma**. La app comprueba el entorno de ejecución y guarda el comma.

¿Sigues atascado? Pregunta en el [Discord de CommaView](https://discord.gg/UuMhz9K8ft) o envía comentarios desde la app. Si soporte te pide registros, [envía un paquete de soporte](/es/guides/support-bundle).
