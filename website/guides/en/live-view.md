---
title: "Watch your comma in Live View"
description: "Open Live View to see your comma’s road camera and its onroad screen on your phone, and learn its controls, Details and what it says when something’s wrong."
topic: screens
order: 1
kind: walkthrough
lede: "**Live View** shows your comma’s road camera, live, with the onroad screen drawn over it: the comma four’s, the comma 3X’s or CommaView’s own. It comes straight from the comma over your own network, not the internet."
parked: true
updated: 2026-12-26
needs:
  - title: "CommaView is set up"
    text: "CommaView on your phone, paired with your comma. Not yet? [Set up CommaView](/guides/setup)."
  - title: "The car is on"
    text: "openpilot sends video only onroad. With the car off, Live View waits and starts by itself once the car starts."
  - title: "One network"
    text: "Your phone and your comma on the same Wi‑Fi or hotspot. In the car, see [Connect in the car](/guides/connect-in-the-car)."
steps:
  - id: open
    title: "Open Live View from Home"
    body: |
      On **Home**, with your comma connected and the car on, tap **Open Live View**. The road shows within a few seconds, with the stream pill saying **Live**.
    screen: phone-home
    pins:
      - target: open-live-view
        text: "**Open Live View**, Home’s main button."
    note: "With the car off, Live View says **Your comma is online but not driving**. It starts by itself when the car does, or at once with **Refresh**."
  - id: controls
    title: "Learn the controls under the picture"
    body: |
      In portrait, the video fills the available width. The controls sit below it.

      - [**Record**](/guides/live-copy#step-record) saves Live View on your phone in Recordings.
      - [**Save**](/guides/record#step-recording) marks a moment in Drives so you can make a clip later. Double-tap the video to save a moment. Customize controls, in Details while parked, brings back the Save button.
      - [Choose the onroad screen](/guides/overlays#step-switch)
      - **Go live** streams what Live View shows, once you’ve set it up. See [Go live](/guides/go-live#step-go). During a broadcast, tap the timer beside the mic icon to open the stream controls.
      - **Driver cam** shows the driver camera in a corner of the picture. Viewers may see the inset, and live copies can include it.
      - **Details** opens Live View’s facts.
      - On supported iPhones and iPads, tap **Float** to keep Live View over other apps in Picture in Picture.

      What doesn’t fit at your phone’s width and text size goes into **More**. Nothing is shrunk or cut off.
    note: "While a recording runs, the onroad screen switch and **Driver cam** are dimmed: choose them before you tap **Record**."
    screen: phone-live-view-save-moment
  - id: details
    title: "Open Details"
    body: |
      Tap **Details**, or lift the sheet at the foot of the screen. It shows how the stream is doing, the video, the runtime, your comma’s software and its address and whether you’re streaming. Tap the [**Browser View**](/guides/browser-view#step-start) row to open its sheet. Its links open **Recordings** and your comma’s **Device settings**.

      For map sources, tap ⓘ on the corner map. If it’s too small to show ⓘ, open **Details › Map credits**.
    screen: phone-live-view-details
  - id: turn
    title: "Turn the phone, or use a bigger screen"
    body: |
      Turn the phone on its side and the video takes the screen, with the controls in a rail on the driver’s side. **Details** opens beside the picture, and **Exit** leaves Live View. The rail holds the same controls. On a short screen it turns compact. [Use CommaView on a car screen](/guides/car-screens#step-live-view)
    screen: phone-live-view-landscape
  - id: auto
    title: "Let Live View open by itself"
    body: |
      For a phone or head unit that’s there only to show Live View, open **Settings › Display** and turn on **Open Live View when connected**, under **Opening Live View**. Live View then opens by itself when your comma connects with the car on. Leave it and it stays closed until the next time.

      **Keep the status bar**, just below it, shows the system’s clock above Live View instead of using the whole screen.
    screen: settings-display-opening-live-view
    pins:
      - target: open-live-view-when-connected
        text: "**Open Live View when connected**."
  - id: leave
    title: "Leave Live View when you’re done"
    body: |
      Tap **Exit**, or back, once you’ve parked. Leaving Live View ends Go live, Browser View and [live copies](/guides/live-copy#step-choose) too. Live View is open on one phone or head unit at a time, so leave it on one before you open it on another.
check: "The stream pill says **Live**, the road moves, and Details’ stream health says **Good**."
fixes:
  - q: "“Your comma is online but not driving”"
    a: "The car is off, or openpilot hasn’t started. Live View comes back by itself within 30 seconds of the car starting, or tap **Refresh**."
  - q: "“Can’t reach this comma”"
    a: "Your phone must be on the same Wi‑Fi as the comma, or on its hotspot. Live View reconnects when the comma answers, or tap **Retry**. Still nothing? See [CommaView can’t find your comma](/guides/comma-not-found#step-network)."
  - q: "“Live View is open on another device”"
    a: "Your comma streams to one phone or head unit at a time. Go back to Home in CommaView on the other one, and Live View starts here by itself."
  - q: "“Car data isn’t coming through”"
    a: "The video arrives, but the car’s speed, signals and alerts don’t. Reboot the comma to fix it."
  - q: "“Video delayed”"
    a: "No new frame has arrived for a second. Live View says so beside the picture, and reconnects by itself if the video doesn’t come back."
  - q: "“Can’t play this comma’s video”"
    a: "None of the phone’s video decoders could play it. CommaView keeps trying. Send a support report from Settings so CommaView can look into it: see [Send a support report](/guides/support-bundle)."
related: [navigation, overlays, record, browser-view, car-screens]
---

## Navigation in Live View

[Navigate with CommaView](/guides/navigation#step-where-to)

## Safety

Open Live View parked, then leave it alone. Don’t operate CommaView while driving: keep your eyes on the road and your hands on the wheel, as openpilot asks. Your comma’s own alerts and your car’s instruments come first. CommaView only shows what the comma sees.
