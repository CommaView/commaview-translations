---
title: "Show Live View in your car’s browser"
description: "Browser View · Your phone sends Live View over local Wi-Fi to a compatible car browser. Nothing to install in the car."
topic: screens
order: 2
kind: walkthrough
lede: "Your phone sends Live View over local Wi-Fi to a compatible car browser. Nothing to install in the car."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View works"
    text: "CommaView on your Android phone, iPhone or iPad, paired with your comma. Not yet? [Set up CommaView](/guides/setup)."
  - title: "A browser in the car"
    text: "A Tesla, another car with a web browser, or a tablet or laptop in the car."
  - title: "One network"
    text: "The car and your comma on your phone’s hotspot, or any network all three share."
howItWorks:
  - title: "Your comma"
    text: "Sends Live View to your phone, as usual."
  - title: "Your phone"
    text: "Serves the picture as a web page, behind an eight-digit code."
    edge: "hotspot"
  - title: "The car’s browser"
    text: "Opens the page: 20 frames a second, 720p or 1080p, up to four browsers."
steps:
  - id: hotspot
    title: "One network"
    body: |
      In the car’s Wi-Fi settings, check that the car joined the same network as your phone and comma. [Connect in the car without home Wi‑Fi](/guides/connect-in-the-car#step-network)
  - id: start
    title: "Start Browser View from Live View’s Details"
    body: |
      [Live View](/guides/live-view#step-details) → **Details** → **Browser View**

      Tap **Browser View** in **Details**. Read the card in the panel that opens, then tap **Start** at the bottom.
    screen: live-view-browser-view
  - id: vpn
    title: "Wait for the short link"
    body: |
      Give the phone time to set up its certificate for local HTTPS. Expand **Details** for direct addresses and connection status.
    screen: live-view-browser-view-on
  - id: open
    title: "Type the short link in the car’s browser"
    body: |
      The card shows a short link with your eight-digit code, such as `commaview.app/48291374`. Type it in the car’s browser and tap **Open**. With the car online and CommaView signed in, the page finds your phone and opens Live View over a secure connection.
    warn: "**No internet in the car?** The short link needs it. Use the phone’s own address instead: see [No internet in the car](#no-internet-in-the-car)."
    screen: live-view-browser-view-row
  - id: bookmark
    title: "Bookmark the page"
    body: |
      The page’s address stays the same, so next time, with the car online, open the bookmark instead of typing the short link. A new code invalidates the old bookmark.
check: "Look for a moving picture and check the browser count and frame rate in **Details**. `Chrome · H.264 over HTTPS via the LAN name · 20 fps`. **Stop** ends Browser View."
fixes:
  - q: "“Waiting for the car’s browser” and nothing opens"
    a: "In the car’s Wi-Fi settings, check that the car joined the same network as your phone and comma. [Connect in the car without home Wi‑Fi](/guides/connect-in-the-car#step-network)"
  - q: "“Turn on this phone’s hotspot”"
    a: "The phone is on neither Wi‑Fi nor a hotspot the car could share. The address appears within 5 seconds of either coming on."
  - q: "A warning you can’t get past"
    a: "Use the short link with the car online, or the basic picture ([No internet in the car](#no-internet-in-the-car))."
  - q: "The picture stops in Drive"
    a: "The car may stop drawing frames (`0 fps · hidden`). Include the car model and software version in your report. [Send a support bundle](/guides/support-bundle#step-keep-diagnostics)"
related: [car-screens, ai-box, go-live]
blogPost: commaview-0-0-166-languages-browser-view
---

## No internet in the car

**Browser View** → **Details**

Use only an address shown on your phone. HTTPS may show a certificate warning. HTTP is unencrypted and offers a basic picture. Use it only on a trusted network.

## Choices on the card

- **Browser View picture: 720p or 1080p.** 1080p is sharper, and takes more of the phone and the hotspot. 720p until you choose.
- **Start with Live View.** Browser View starts each time Live View opens. Stop it and it stays stopped until Live View opens again.
- **New code.** Makes a new eight-digit code, so an address someone else saw stops working. Open the new address in the car.
- **Controls in the car.** Drag the bottom-right menu to move it. Fit shows the whole frame. Fill may crop it. Hide or restore controls and use full screen where available. With controls enabled, double-tap the picture to save a moment. [Record a drive from Live View](/guides/record#step-recording)
- **The driver camera** shows in the car too while Live View’s **Driver cam** is on.

## While it runs

- **On Android, Browser View keeps going with the phone locked** or in another app. Its notification says “Showing Live View in Browser View”, and its **Stop** ends it.
- **On iPhone and iPad, Browser View runs while CommaView is on screen.** To keep it going with the phone locked or in another app, turn on **Keep running with the screen off** in Settings › Live streaming: CommaView then uses the phone’s location while Browser View runs.
- **Leaving Live View ends it**, as it ends Go live and live copies.
- Browser View stays silent. A new stream or live copy can use the selected [microphone](/guides/go-live#step-choices). For [missing sound](/guides/go-live#fixes), restart that output with audio while leaving Browser View open.

## Privacy and security

- The picture goes only to browsers on your phone’s hotspot or Wi‑Fi that have the code. Never over mobile data, and never through CommaView’s servers.
- Ten wrong codes in a minute from one device shuts it out for a minute, and a device already watching carries on.
- While Browser View runs, your phone sends CommaView’s account service its code, its ports and the hotspot’s or Wi‑Fi’s private address, so the short link can find your phone. Anyone who has the code can see them, and your phone’s `commaview.app` name, while Browser View runs and for up to 2 hours after it stops unexpectedly; none of them opens anything without your phone’s hotspot or Wi‑Fi. They’re deleted 30 days after Browser View last ran. Your phone’s `commaview.app` name and its last certificate’s date stay while your account does. Certificates are public, so that name stays in Certificate Transparency logs; it says nothing about you, your car or your comma. [The privacy policy](/privacy) has the details.

## Questions

**Do I need an AI box or a new head unit?** No. Browser View uses the browser your car already has. If your car has CarPlay or Android Auto instead, an [Android AI box](/blog/android-ai-box-commaview) can run CommaView on the car’s screen itself. [Run CommaView on an Android AI box](/guides/ai-box)

**Does it use my mobile data?** The picture doesn’t: it goes from the phone to the car over the hotspot. The short link’s page and the car’s own use of the hotspot do.

## Safety

Set Browser View up parked, then leave it alone. Don’t operate CommaView while driving: keep your eyes on the road and your hands on the wheel, as openpilot asks. Your comma’s own alerts and your car’s instruments come first. CommaView only shows what the comma sees.
