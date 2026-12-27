---
title: "Use CommaView on a tablet or car screen"
description: "Run CommaView’s Live View on a bigger screen: an Android head unit, an Android AI box on the car’s own screen, or a tablet on a mount. Install, network, pairing and layout."
topic: screens
order: 3
kind: walkthrough
lede: "The comma 3X’s and comma four’s screens are small. CommaView shows your comma’s Live View on a bigger one: an Android head unit, an Android AI box on the car’s own screen, or a phone or tablet on a mount. The car screen runs its own copy of CommaView, paired with your comma."
parked: true
updated: 2026-12-26
needs:
  - title: "Android 8 or later, or an iPad"
    text: "A head unit, AI box, phone or tablet that runs Android 8 or later, and lets you install an app. An iPad or iPhone on a mount works too."
  - title: "Your invite"
    text: "The email your CommaView invite came to, to sign in at my.commaview.com and in the app."
  - title: "CommaView on your phone"
    text: "Easiest: set your comma up from your phone first, then pair the car screen. [Set up CommaView](/guides/setup)."
howItWorks:
  - title: "Your comma"
    text: "Sends Live View over a local network, not the internet."
    edge: "hotspot or Wi‑Fi"
  - title: "The car screen"
    text: "Runs its own CommaView, paired with your comma."
steps:
  - id: install
    title: "Choose your screen"
    body: |
      - **An Android head unit.** An aftermarket head unit that runs Android 8 or later: CommaView installs on it like on a phone, and runs on the car’s screen while you drive.
      - **An Android “AI box”.** A small Android computer that plugs into a car’s wired CarPlay or Android Auto port and draws its own Android screen there. The box runs its own copy of CommaView. See [Run CommaView on an Android AI box](/guides/ai-box).
      - **A phone or tablet on a mount.** Any Android phone or tablet, an iPhone or an iPad, on a dash or vent mount that doesn’t block your view.
      - [Show Live View in your car’s browser](/guides/browser-view)

      **What doesn’t, and why**

      - **CarPlay and Android Auto from your phone.** CommaView isn’t a CarPlay or Android Auto app. Those platforms don’t let phone apps show video while the car moves.
      - **Mirroring your phone to the car.** Adapters that mirror a phone’s screen through CarPlay or Android Auto aren’t supported. Use an Android AI box or head unit that runs CommaView itself instead.
      - **Google built-in (Android Automotive).** These cars install apps only from their own Play Store, where CommaView isn’t.

      [Get the app and sign in](/guides/setup#step-get-the-app)

      Android requires Google Play. If your comma is already set up, stop after sign-in.

      During the beta, connect the screen to the internet occasionally so CommaView can renew its access pass.
  - id: network
    title: "Put it on the same network as the comma"
    body: |
      Live View goes straight from the comma to the car screen over a local network. They only have to be on the same one, and in the car that’s usually a hotspot. Pick the one that starts by itself when the car does: it’s usually the least fuss.
    note: "Turn off any VPN on the car screen. Some hotspots keep the devices on them apart: if the car screen can’t find the comma on one, try another. More in [Connect in the car](/guides/connect-in-the-car#step-network)."
  - id: pair
    title: "Pair it with your comma"
    body: |
      If your comma already runs CommaView from your phone, pair the car screen instead of setting it up again. It gets a key of its own.

      [On your phone, open Pair another phone](/guides/another-phone#step-device-settings)

      Without a camera, enter the comma’s IP and the 12 characters of the **Invitation code**. Hyphens are optional.
  - id: fit
    title: "Make it fit your screen"
    body: |
      On a wide screen, CommaView lays out as a dashboard, with navigation in a rail at the side. Keep the unit’s text size at a size you can read at a glance: CommaView lays out for the room it has at that size.

      Live View’s controls sit on the driver’s side. On **Auto**, CommaView follows the side your comma reports; to set it yourself, choose **Settings › Display › Driver position**: **Auto**, **Left-hand drive** or **Right-hand drive**. It mirrors the controls on every screen.
    tabs:
      - label: "Tablet"
        body: "By default, two widgets share the top row when space allows. The podium spans the full width below."
      - label: "Head unit"
        body: "When there’s room, Home shows the distance driven each day beneath the week’s totals."
        screen: car-home
        pins:
          - target: home-tab
            text: "**Home**"
          - target: open-live-view
            text: "**Open Live View**."
      - label: "Through an AI box"
        body: |
          [Bring the app in from edges the car cuts off](/guides/ai-box#step-edges)
  - id: live-view
    title: "Open Live View and check it plays"
    body: |
      Tap **Open Live View**, with the car on. Its controls sit in a rail beside the road, on the driver’s side, compact on a short screen.
    tabs:
      - label: "Tablet"
        body: "**Details** opens in a pane beside the video."
        screen: tablet-live-view
        pins:
          - target: details-pane
            text: "Details, beside the video."
          - target: record-button
            text: "**Record**."
          - target: go-live-button
            text: "**Go live**."
      - label: "Head unit"
        body: "The rail holds Record, the onroad screen switch, Driver cam, Details and Exit."
        screen: car-live-view
        pins:
          - target: record-button
            text: "**Record**."
          - target: onroad-screen-button
            text: "The onroad screen switch."
          - target: driver-cam-button
            text: "**Driver cam**."
          - target: details
            text: "**Details**, below Driver cam."
          - target: exit
            text: "**Exit**."
  - id: auto
    title: "Let it open by itself"
    body: |
      In **Settings › Display**, under **Opening Live View**:

      - [Open Live View when connected](/guides/live-view#step-auto) opens Live View by itself when your comma connects with the car on.
      - **Open CommaView when this device starts**, for a head unit that restarts with the car. One that sleeps instead may have its own list of apps to start.
      - **Open CommaView when Bluetooth connects**: when the device you pick connects, your car, or on a head unit, your phone.

      With **Display over other apps** allowed, CommaView opens by itself. Otherwise a notification offers to open it.

      The last two are on Android only: iOS doesn’t let an app open by itself. An iPad or iPhone has **Open Live View with Shortcuts** and **Notify when connected** there instead.
    screen: settings-display-opening-live-view
    pins:
      - target: opening-live-view
        text: "Open CommaView when this device starts · Open CommaView when Bluetooth connects"
check: "With the car on, the car screen opens Live View, the stream pill says **Live**, and every control is inside the screen’s edges."
fixes:
  - q: "Can I use a car screen and my phone with the same comma?"
    a: "Yes: pair each one with the comma. One of them has Live View at a time, so leave Live View on the other one first. Live View says **Live View is open on another device** and starts by itself once you go back to Home on the other one."
  - q: "The car screen can’t find the comma"
    a: "[Find the comma’s IP address](/guides/comma-not-found#step-address)"
  - q: "The car screen stopped getting video after a runtime update"
    a: "[Update CommaView first](/guides/update-runtime#step-app-first) · Only existing pairings have a grace period. It can end early. [Phones on an older CommaView](/guides/another-phone#phones-on-an-older-commaview)"
related: [ai-box, browser-view, another-phone, connect-in-the-car]
---

## Tested hardware

Car screens the CommaView team has driven with. CommaView should run on any device with Android 8 or later, but these are the ones we’ve checked:

| Device | Kind | What we checked |
| --- | --- | --- |
| **Doro head unit** (Qualcomm QCM6125, Android 13, 1280 × 720) | Head unit | Live View on city drives (October 2026). |
| **Dasaita 10.2″ head unit** (1280 × 720, in a 2013–2018 Toyota RAV4; [more](/blog/android-head-unit-commaview)) | Head unit | Live View while driving; recording uploads, parked. |

**Help us test.** Every car screen is different. If you run CommaView on a head unit or box, [tell us how it went](#tell-us-about-your-car-screen), and we’ll add it here once we’ve checked it.

## Tell us about your car screen

Send it to us from the car screen itself, so the report carries its model and screen size:

1. In CommaView on the head unit or box, open **Settings › Support & diagnostics** and tap **Report a problem or send an idea**.
2. Choose **Idea**, then switch on **This device’s diagnostics** (an idea leaves them off): they tell us its make, model and screen size.
3. In the note, say your car, the head unit or box (brand and model), how it’s connected (whose hotspot, or Wi‑Fi), and what worked and what didn’t. Then tap **Send**.

You’ll find what you sent, and our replies, under Your feedback at [my.commaview.com](https://my.commaview.com/feedback). Not in the beta yet, or the app won’t start? Tell us in the [CommaView Discord](https://discord.gg/UuMhz9K8ft).

## Safety

- Install, pair and set the layout while parked. Check Live View plays before you drive.
- Don’t operate CommaView while driving. Keep your eyes on the road and your hands on the wheel, as openpilot asks.
- Your comma’s own alerts and your car’s instruments come first. CommaView only shows what the comma sees.
- Mount a phone or tablet where it doesn’t block your view or an airbag, and follow your local rules on screens in cars.
