---
title: "Fix a setup that stops"
description: "What CommaView’s setup messages mean, in the order setup goes: SSH, the install, then pairing. Find the message you see and what to do about it."
topic: troubleshooting
order: 1
kind: fixes
lede: "Match the message to the step that stopped. A new guided install uses SSH. If CommaView already runs on the comma, you can pair with an invitation without SSH."
parked: true
updated: 2026-12-26
needs:
  - title: "In Park"
    text: "The car in Park with openpilot disengaged, and on: without a power harness, switching it off switches the comma off too."
  - title: "One network"
    text: "Your phone on the same Wi‑Fi as the comma, or on its hotspot. A laptop reaching the comma doesn’t prove your phone can."
steps:
  - id: read
    title: "Read what setup says, and copy the details"
    body: |
      When the install fails, setup says what went wrong, whether your comma was put back the way it was, and what to do. Find that sentence under [If it doesn’t work](#fixes) below.

      **Copy details** copies the report support reads: the app’s version, the release, the installer’s last stage and its whole output. Paste it into an email to support@commaview.com when the message says to. This installer report is separate from a support bundle.
    tabs:
      - label: "The install failed"
        body: "Setup says what failed and offers **Copy details**."
      - label: "SSH failed"
        body: "Before anything is installed, setup says why it couldn’t get onto the comma, such as **SSH authentication failed**, and what to check."
  - id: address
    title: "Check the comma’s address"
    body: |
      Use the IP address for the network your phone is on now. If discovery misses your comma, [find and enter its address](/guides/setup#step-choose-comma).
  - id: pair-code
    title: "Pair with a fresh code"
    body: |
      On a paired phone, tap [Show invitation](/guides/another-phone#step-show-invitation) for a fresh code.

      **After a manual install** — Enter all 12 characters within 10 minutes and before restarting the comma. Hyphens are optional. To replace an expired invitation, run `/data/commaview/commaviewd phones screen-invite` over SSH on the comma.
    screen: setup-manual-add
  - id: runs
    title: "Already installed? Pair instead"
    body: |
      **Home** → [Add a comma](/guides/another-phone#step-add-comma) → **Enter address and code**

      In [guided setup](/guides/setup#step-choose-comma), choose **Pair existing installation** and use a 12-character invitation. Without one, choose **Reinstall or repair with SSH**.
  - id: no-video
    title: "Installed and paired, but no video"
    body: |
      Once paired, [check the connection in Live View](/guides/comma-not-found#step-live-view).
fixes:
  - q: "“SSH authentication failed.”"
    a: "Check the CommaView key is on [GitHub](/guides/setup#step-ssh-key) (any title), and SSH is enabled on the comma. If you entered your GitHub username on the comma before adding the key, remove it and enter it again, so the comma fetches your keys again. Tap **Try again** after fixing SSH. If the runtime is already running, [pair with an invitation](#step-runs) instead."
  - q: "“Connection refused at 192.168.1.50:22. Make sure SSH is enabled on your comma.”"
    a: "On the comma, go to **Settings → Developer** and turn on [SSH](/guides/setup#step-comma-ssh)."
  - q: "“Connection timed out to …” or “No route to …”"
    a: "Your phone can’t reach that address. Check your phone is on the same Wi‑Fi as the comma, or on its hotspot, that the comma is awake (the car on), and that the IP address is the comma’s address on this network."
  - q: "“Could not find a comma at … Check the IP address.”"
    a: "Nothing answered at that address. Check the IP on the comma’s **Settings → Network**."
  - q: "“This comma’s SSH identity changed since it was last set up.”"
    a: "If you reset or reflashed the comma, run setup again."
  - q: "“CommaView couldn’t make its SSH key on this phone. Try again, or use your own SSH key.”"
    a: "Tap **Try again**, or **Use my own SSH key** to import a key pair you already have on GitHub."
  - q: "“Install queued.”"
    a: "The car was being driven, so the comma queued the install instead of interrupting the drive. Put the car in Park with openpilot disengaged, leave it a minute or two with the car on, then tap **Finish setup**. [Start the Safe Install](/guides/setup#step-safe-install)"
  - q: "“The car is being driven, so the install didn’t run.”"
    a: "Put the car in Park with openpilot disengaged, then try again."
  - q: "“Another CommaView install, update or repair is already running on your comma.”"
    a: "Wait a few minutes for it to finish, then try again."
  - q: "“Your comma couldn’t download CommaView.”"
    a: "Check that your phone has internet access, even while connected to the comma’s Wi-Fi, or connect the comma to the internet. Then try again."
  - q: "“CommaView’s download reached your comma incomplete or damaged.”"
    a: "Try again. If it happens again, copy the details and send them to support@commaview.com."
  - q: "“Your comma ran out of storage space during the install.”"
    a: "Try again later. If it happens again, copy the details and send them to support@commaview.com."
  - q: "“CommaView doesn’t support the driving software on your comma yet.”"
    a: "Your comma runs software CommaView can’t install on. [Check which forks it works with](/guides/forks). To ask for yours, copy the details and send them to support@commaview.com."
  - q: "“CommaView can’t add its view to … safely”"
    a: "Your fork is one CommaView doesn’t list, and its check found its screen differs where CommaView connects to it. Nothing on your comma was changed. To ask for your fork, copy the details and send them to support@commaview.com."
  - q: "“comma 3 isn’t supported”"
    a: "CommaView works with the comma 3X and comma four. The comma 3’s openpilot release is frozen upstream and draws its screen differently, so CommaView can’t show its overlay."
  - q: "“CommaView didn’t start on your comma after the install.”"
    a: "Restart your comma, then try again. If it happens again, copy the details and send them to support@commaview.com."
  - q: "“Verify failed. Could not reach CommaView API at 192.168.1.50:5002.”"
    a: "The install finished, but your phone can’t reach the runtime. Check your phone is still on the comma’s network, then try again."
  - q: "Couldn’t join with that invitation."
    a: "The invitation may have expired, been used or been mistyped. [Get a fresh invitation](#step-pair-code)."
  - q: "“Pairing failed: CommaView runtime API was not reachable”"
    a: "Your phone can’t reach the comma on that address. Check the hotspot or network, then try again."
  - q: "“CommaView won’t start by itself after a reboot”"
    a: "CommaView is installed, but nothing starts it when your comma boots: your comma’s `/data/continue.sh` has no `exec ./launch_openpilot.sh` line. Once it has one, install CommaView again."
related: [setup, comma-not-found, support-bundle]
---

## New guided install

1. **SSH** · 22
2. **Install** — If the comma can’t download the runtime, your phone downloads it and sends it to the comma.
3. **Runtime** · 5002
4. **Pairing**
5. **Live View** · 8200–8202

## Safety

Do setup, installs and troubleshooting with the car in Park and openpilot disengaged. Never set up or tap through the app while driving.
