---
title: "Set up CommaView"
description: "Install the CommaView app from Google Play or TestFlight, get your comma 3X or comma four ready, and let guided setup install the runtime and pair your comma."
topic: start
order: 1
kind: walkthrough
lede: "CommaView has two pieces: the app on your Android phone, tablet or head unit, iPhone or iPad, and its small runtime on your comma. Install the app, then guided setup in the app puts the runtime on your comma, checks it and pairs it. It takes a few minutes, in Park with openpilot disengaged."
parked: true
updated: 2026-12-26
needs:
  - title: "A comma 3X or comma four"
    text: "On openpilot or a [supported fork](/guides/forks). The comma 3 isn’t supported: its openpilot release is frozen upstream and draws its screen differently, so CommaView can’t show its overlay. [Why the comma 3 isn’t supported](/#faq-comma-3)."
  - title: "A phone and your invite"
    text: "Android 8 or later with Google Play, or an iPhone or iPad, and the email your invite came to. CommaView is in beta: you sign in with the invited account."
  - title: "The same network"
    text: "Your phone and the comma on one local network: your Wi‑Fi, your phone’s hotspot, the comma’s own hotspot or any other they can both join. In the car? [Connect without home Wi‑Fi](/guides/connect-in-the-car#step-network). The comma’s hotspot has no internet. Let the comma fetch your GitHub keys before switching to it."
  - title: "A GitHub account (Guided setup)"
    text: "The comma lets in SSH keys from the GitHub username you give it. CommaView makes the key; you add it to GitHub during setup."
howItWorks:
  - title: "Your phone"
    text: "Makes an SSH key, which you add to GitHub."
    edge: "SSH"
  - title: "Your comma"
    text: "Takes the key from your GitHub username. CommaView installs its runtime beside your fork."
    edge: "local network"
  - title: "CommaView"
    text: "Checks the runtime answers and saves your comma. It reconnects by itself from then on."
steps:
  - id: get-the-app
    title: "Get the app and sign in"
    body: |
      Sign in at [my.commaview.com](https://my.commaview.com) with the email your invite came to. **Get the app** shows where CommaView comes from for you: **Google Play** on Android, **TestFlight** on iPhone and iPad.

      - **On Android**, tap **Get it on Google Play**. Google Play invites testers by their Google account: use the one the page names, or add one if your account has no Google address yet. Then install CommaView from Google Play, which keeps it up to date.
      - **On iPhone or iPad**, install Apple’s TestFlight app, open the invitation Apple emails you, and install CommaView from TestFlight.

      An invitation can take a little while; the page says when you’re in.

      Read the notice, tick that you understand it’s unofficial software and you’re responsible for safe use, and tap **I understand — continue**.

      **Share diagnostics** starts on. Turn it off if you prefer. If you see **Share feature usage**, choose separately whether to share which features you use each day while signed in. Choose your settings, then tap **Continue**. Tap **Sign in** and use the email your invite came to. After that it works offline while its access pass is valid.
    tabs:
      - label: "Help improve CommaView"
        body: "Diagnostics cover crashes and other problems, your comma’s driving software and whether Live View plays. They exclude video, drives and locations. When you enable diagnostics, signed-in error reports include a one-way account ID so Sentry can count affected accounts across devices. No names or email addresses. Change your choices in Settings › **Privacy & sharing**."
      - label: "Sign in"
        body: "During the beta, CommaView needs your invited account. **Sign in** opens your browser. If sign-in leaves you in the browser on Android 12 or later, tap **Open link settings** in CommaView if shown. Turn on **Open supported links** and select the domain shown in the app."
        screen: sign-in
        pins:
          - target: sign-in
            text: "**Sign in** with the email your invite came to."
    note: "Installed CommaView from our site before December 2026? It offers one last update, which moves it to Google Play and keeps your commas, settings and recordings. Installing on a head unit or an AI box on your car’s screen? [Car screens](/guides/car-screens) covers its network and pairing it with your comma."
  - id: connect
    title: "Start setting up your comma"
    body: |
      On **Connect your comma**, tap **Set up CommaView on your comma**.
    screen: onboarding-connect
    pins:
      - target: set-up-on-comma
        text: "**Set up CommaView on your comma**, for a comma that doesn’t run CommaView yet."
      - target: pair-runs
        text: "Already runs CommaView from another phone? **Pair a comma that runs CommaView** instead: [Add another phone or tablet](/guides/another-phone)."
  - id: setup-path
    body: |
      Already have a 12-character invitation? [Pair your comma](#step-choose-comma) and skip to [CommaView is ready](#step-ready)
    title: "Pick a setup path"
    tabs:
      - label: "Guided setup"
        body: "Choose **Guided setup** (it’s marked Recommended) and tap **Continue to guided setup**. CommaView makes an SSH key, guides the connection and checks your comma. The next steps follow it."
        screen: setup-choose-method
        pins:
          - target: guided
            text: "**Guided setup**, marked Recommended."
          - target: continue
            text: "**Continue to guided setup**."
      - label: "Manual setup"
        body: "Only if SSH already works from your computer to the comma as user `comma`. [Manual setup from a terminal](#manual-setup-from-a-terminal)"
        screen: setup-manual-instructions
  - id: ssh-key
    title: "Add the SSH key to GitHub"
    body: |
      CommaView makes an SSH key for this phone. Tap **Copy key and open GitHub**: it copies the public key and opens GitHub’s new SSH key page.

      On GitHub, paste the key into the **Key** field, give it any title (CommaView fills one in), then save with **Add SSH key**. Come back to CommaView and tap **Continue**.
    screen: setup-ssh-key
    pins:
      - target: copy-key
        text: "**Copy key and open GitHub**. It says “SSH key copied. Opening GitHub…”"
      - target: own-key
        text: "**Use my own SSH key** imports a key pair you already have on GitHub."
      - target: continue
        text: "**Continue**, once the key is saved on GitHub."
    note: "Already have a key pair on GitHub? **Use my own SSH key** imports it instead. The private key stays on your phone."
  - id: comma-ssh
    title: "Turn on SSH on your comma"
    body: |
      On the comma’s screen, go to **Settings → Developer**:

      1. On a comma 3X, tap **ADD** next to **SSH Keys**. On a comma four, tap **ssh keys**. Enter only your own GitHub username.
      2. Wait for the comma to fetch your GitHub keys.
      3. Turn on SSH.

      Then come back to CommaView and tap **Continue**.
    note: "The comma fetches your keys once, when you enter the username. Entered it before adding the key? Remove it and enter it again, so the comma fetches the keys again."
  - id: choose-comma
    title: "Choose your comma"
    body: |
      CommaView lists the commas on this Wi‑Fi network that already run CommaView, so a comma you’re setting up for the first time usually isn’t there yet. Tap **My comma is not listed** and type its IP address. Then tap **Continue**. If the address field is already open, type the IP directly.

      You’ll find the IP on the comma under **Settings → Network**: under the network’s name on the Wi‑Fi button on a comma four, or under **Advanced** on a comma 3X.

      If you see **Pair existing installation**, use the invitation from setup or [a paired phone](/guides/another-phone#step-show-invitation). Without an invitation, choose **Reinstall or repair with SSH**. A newer compatible runtime stays installed.

      **Pair existing installation** — Confirm the comma’s IP, enter the 12-character invitation and tap **Add a comma**. If pairing succeeds, skip Safe Install and go to [CommaView is ready](#step-ready)
    screen: setup-continue
  - id: safe-install
    title: "Start the Safe Install"
    body: |
      The **Safe Install** dialog names the comma it installs on. Read the note, then tap **Start Safe Install** once its short countdown ends.
    tabs:
      - label: "The car is in Park"
        body: "If the car is in Park and openpilot isn’t engaged, CommaView installs now."
        screen: setup-safe-install
        pins:
          - target: start-safe-install
            text: "**Start Safe Install**, after its countdown."
      - label: "The car is being driven"
        body: "The comma queues the install and runs it once the car is in Park with openpilot disengaged, so a drive is never interrupted. Setup shows **Install queued**: put the car in Park with openpilot disengaged, wait a minute or two, then tap **Finish setup**."
        screen: setup-install-queued
        pins:
          - target: finish-setup
            text: "**Finish setup**, once the car is in Park."
    note: "Then CommaView connects to the comma over SSH, checks which comma it is, and installs the runtime this version of the app was tested with. It checks the install is answering and saves your comma on this phone. Keep the phone on the same network until it’s done."
    warn: "Keep the car on, in Park. Without a power harness, switching the car off switches the comma off too, which stops the install."
  - id: ready
    title: "CommaView is ready"
    body: |
      Your comma is installed, paired, and reconnects by itself the next time it starts.
    tabs:
      - label: "CommaView is ready"
        body: "Tap **Done**."
        screen: setup-done
        pins:
          - target: finish
            text: "**Done** takes you to Home."
      - label: "Restart to finish setup"
        body: "Sometimes setup says **Restart to finish setup**: the comma streams to your phone after one restart. Tap **Restart comma and finish** with the car off or in Park with openpilot disengaged. openpilot stops for about a minute while it restarts."
        screen: setup-restart-to-finish
        pins:
          - target: restart
            text: "**Restart comma and finish**."
check: "While parked, look for **Connected** on Home. [Open Live View](/guides/live-view#step-open) and check that you see the road. Resolve any warnings or repair requests and finish adjusting the app before you drive."
fixes:
  - q: "Couldn’t connect over SSH"
    a: "[Fix a setup that stops](/guides/setup-troubleshooting#fixes)"
  - q: "My comma isn’t in the list"
    a: "[Choose your comma](#step-choose-comma) · [Check the comma’s address](/guides/setup-troubleshooting#step-address)"
  - q: "Setup says my comma isn’t supported"
    a: "On a comma 3, setup stops and offers **Set up CommaView on a comma 3X or comma four**. On a fork whose screen CommaView can’t add its view to, setup says so and changes nothing. [Check your comma and fork are supported](/guides/forks)."
  - q: "The invitation didn’t work"
    a: "[Show an invitation](/guides/another-phone#step-show-invitation) · [Pair with a fresh code](/guides/setup-troubleshooting#step-pair-code)"
  - q: "Connected, but no video"
    a: "[Installed and paired, but no video](/guides/setup-troubleshooting#step-no-video) · [CommaView can’t find your comma](/guides/comma-not-found)"
related: [forks, connect-in-the-car, another-phone, setup-troubleshooting]
---

## Manual setup from a terminal

Only if SSH already works from your computer to the comma as user `comma`.

1. In CommaView choose **Manual setup**, then **Continue to manual setup**. On **Install from your terminal**, choose **Tap to copy**. Use the full command from your phone, including any `--tag` and version number. The example below requests the runtime for the current public app release.

   ```
   curl -fsSL https://commaview.com/commaviewd/install.sh \
     | ssh comma@COMMA_IP bash
   ```

2. Run it from a computer on the same Wi‑Fi network as your comma, with `COMMA_IP` replaced by the comma’s IP address ([Choose your comma](#step-choose-comma)). Your computer downloads the installer, and SSH runs it on the comma as user `comma`.
3. When the installer finishes, CommaView starts on the comma and shows a 12-character invitation. Use it within 10 minutes, before the comma restarts.
4. Back in CommaView, tap **I ran the command**. On **Add your comma**, select your comma or enter its IP, type all 12 characters of the invitation, and tap **Add a comma**. The app checks the runtime and saves the comma.

Still stuck? Ask in the [CommaView Discord](https://discord.gg/UuMhz9K8ft), or send feedback from the app. If support asks for logs, [send a support bundle](/guides/support-bundle).
