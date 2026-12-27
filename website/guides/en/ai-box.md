---
title: "Run CommaView on an Android AI box"
description: "Put Live View on your car’s own CarPlay or Android Auto screen with an Android AI box: plug it in, install CommaView, put it on your comma’s network, pair it and make it fit."
topic: screens
order: 4
kind: walkthrough
lede: "If your car has factory **wired** CarPlay or Android Auto, an **Android AI box** can put CommaView’s Live View on the car’s own screen, with no new stereo and no wiring. The box is a small Android computer that plugs into the USB port you’d plug your phone into. CommaView runs on the box, so your phone stays free for calls and maps."
parked: true
updated: 2026-12-26
needs:
  - title: "Wired CarPlay or Android Auto"
    text: "Factory wired CarPlay or wired Android Auto, through a USB port that carries data. Check the box takes what your car has."
  - title: "A box that runs real Android"
    text: "Android 8 or later with Google Play. Make sure you can sign in with the Google account listed on my.commaview.com. [Which box to buy](/blog/android-ai-box-commaview)."
  - title: "CommaView on your phone"
    text: "Set your comma up from your phone first, then pair the box. [Set up CommaView](/guides/setup)."
howItWorks:
  - title: "Your comma"
    text: "Sends Live View to the box over a local network."
    edge: "Wi‑Fi"
  - title: "AI box"
    text: "Runs CommaView, like any Android device."
    edge: "USB"
  - title: "Car screen"
    text: "Shows the box’s screen, the way it shows CarPlay."
steps:
  - id: plug-in
    title: "Plug the box in and install CommaView"
    body: |
      Plug the box into the car’s CarPlay or Android Auto USB port and let it start. Connect it to Wi‑Fi with internet for now.

      [Get the app and sign in](/guides/setup#step-get-the-app)
    note: "Run CommaView in the box’s Android mode, not with your phone’s CarPlay passed through."
  - id: network
    title: "Put the box and the comma on the same network"
    body: |
      The box, phone and comma must be able to reach each other on the local network. [Other hotspot options](/guides/connect-in-the-car#step-network)

      Boxes with a SIM card can usually share a hotspot. Turn it on and join the comma to it in the comma’s **Settings › Network**.
    note: "Most boxes also use Wi‑Fi to connect your phone for wireless CarPlay, and some drop their Wi‑Fi internet while they do. Turn off any VPN on the box."
  - id: pair
    title: "Pair the box with your comma"
    body: |
      On the paired phone, [show an invitation](/guides/another-phone#step-device-settings). Choose your comma on the box and type all 12 characters, in three groups of four. No camera needed.
  - id: edges
    title: "Bring the app in from edges the car cuts off"
    body: |
      Some cars crop the edges of what the box sends, and Android can’t tell. Open **Settings › Display › Screen edges**. A line marks where the app ends: move each edge in with **−** and **+** until you can see the line all the way round, then tap **Done**. **Reset** turns it off.

      Then check Home, Live View and Settings fit inside.
    screen: settings-screen-edges
    pins:
      - target: done
        text: "**−** and **+** move each edge in; **Done** keeps it."
  - id: auto
    title: "Let it open by itself"
    body: |
      In **Settings › Display**, under **Opening Live View**:

      - **Open CommaView when this device starts**, for a box that restarts with the car.
      - **Open CommaView when Bluetooth connects**, picking your phone, for a box that sleeps instead.
      - **Open Live View when connected**, to go straight into Live View once your comma connects with the car on.

      [Let it open by itself](/guides/car-screens#step-auto)
  - id: check
    title: "Check Live View plays, then drive"
    body: |
      With the car on, open Live View on the box. Its controls sit in a rail on the driver’s side, compact on a short screen. Check the picture plays and nothing is cut off before you drive.
    screen: ai-box-live-view
    pins:
      - target: exit
        text: "Check that the bottom button fits completely."
    note: "The box’s screen reaches the car as video, so Live View is encoded one more time on the way. Expect it a touch softer and a little later than on a phone in your hand."
check: "Check for **Live**, moving video and the full control rail."
fixes:
  - q: "The box can’t install CommaView"
    a: "CommaView comes from Google Play, so the box needs Google Play, signed in with the Google account my.commaview.com names. A box without Google Play, or with a closed system and a fixed list of apps, can’t install it for now."
  - q: "The box can’t find the comma"
    a: "Check both are on the same network, and that the box hasn’t dropped its Wi‑Fi for wireless CarPlay. [Enter the comma’s IP address](/guides/connect-in-the-car#step-address)"
  - q: "The picture stutters or won’t play"
    a: "The comma sends its road camera as 1928 × 1208 HEVC (H.265), and the cheapest boxes’ decoders can fall short. If a decoder fails, CommaView tries the box’s others by itself. Live View says **Can’t play this comma’s video** when none can: send a support report from the box. [Open Support & diagnostics](/guides/support-bundle#step-open)"
  - q: "“Live View is open on another device”"
    a: "Your comma streams to one phone or head unit at a time. Go back to Home in CommaView on your phone, and Live View starts on the box by itself. [Leave Live View when you’re done](/guides/live-view#step-leave)"
  - q: "Can I still use CarPlay from my phone?"
    a: "Yes. Most boxes pass your phone’s CarPlay or Android Auto through wirelessly, and you switch between that and the box’s Android. CommaView runs in the box’s Android mode."
  - q: "Does the box need a SIM card?"
    a: "Not for Live View. During the beta, CommaView needs the internet now and then to renew its access pass, which Wi‑Fi at home, your phone’s hotspot or a SIM in the box gives it."
related: [car-screens, browser-view, another-phone, connect-in-the-car]
blogPost: android-ai-box-commaview
---

## Four kinds of “CarPlay adapter”

Shops sell four quite different things under the same name. Only one runs CommaView.

| Kind | What it does | Runs CommaView? |
| --- | --- | --- |
| **Android AI box** | Full Android on the car’s screen, apps installed like on a phone | **Yes** |
| **Closed “video” box** | A few built-in streaming apps on a locked-down system | No |
| **Wireless adapter** | Makes wired CarPlay or Android Auto wireless. No Android of its own | No |
| **Portable CarPlay screen** | A separate screen for your phone’s CarPlay, often not Android inside | No |

[The best Android AI boxes for CommaView](/blog/android-ai-box-commaview) compares the boxes worth buying. A Tesla has no CarPlay or Android Auto: use [Browser View](/guides/browser-view) instead.

Buying a Carlinkit or Ottocast box? [Carlinkit’s own store](https://carlinkitmall.com/?ref=Rhyno_Tech) and [Ottocast’s](https://www.ottocast.com/Rhyno_Tech) are our referral links: buy there and CommaView earns a commission, at no extra cost to you.

When you update your comma’s runtime, update CommaView on the box first, like on every device that watches your comma. [Update CommaView first](/guides/update-runtime#step-app-first)

## Safety

Set the box up parked, then leave it alone. Don’t operate CommaView while driving: keep your eyes on the road and your hands on the wheel, as openpilot asks. Your comma’s own alerts and your car’s instruments come first. CommaView only shows what the comma sees.
