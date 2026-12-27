---
title: "Choose the onroad screen and add overlay packs"
description: "Pick how Live View draws the road: the comma four’s screen, the comma 3X’s or CommaView’s own. Then add an overlay pack for what your fork draws on its own screen."
topic: screens
order: 6
kind: walkthrough
lede: "[Choose a screen](/guides/overlays#step-switch) · [Add an optional pack](/guides/overlays#step-store)"
parked: true
updated: 2026-12-26
needs:
  - title: "Live View works"
    text: "CommaView on your phone, paired with your comma. Not yet? [Set up CommaView](/guides/setup)."
  - title: "Signed in, for the store"
    text: "Members browse CommaView’s packs. Signed out, you can still add a pack from a file or a link."
steps:
  - id: switch
    title: "Switch screens in Live View"
    body: |
      In Live View, tap the button named for the current screen to cycle through available designs. Stop on the one you want.
    note: "Where it doesn’t fit beside the other controls, it’s in **More**, as **Onroad screen**. While a recording runs it’s dimmed: a recording keeps the screen it started with."
  - id: display
    title: "Or choose it in Settings › Display"
    body: |
      Open **Settings › Display**. **Onroad screen** shows a muted six-second sample drive. Pause or play it to compare screens. With reduced motion it starts paused. If the video can’t play, a road photo appears.

      **Your designs** → **New design** → **Name** → **Start from** → **Create**

      Choose a template, start blank or copy a design. You can customize each widget.
  - id: pick
    title: "Pick a screen"
    body: |
      Tap **Onroad screen** to open the list of designs.

      - **comma four**: MAX above the road as it changes, the wheel and confidence beside it.
      - **comma 3X**: a status border, the MAX box, a large speed and alerts along the bottom.
      - **CommaView**: a flowing path, a lock-on for the car ahead and CommaView’s own speed, status and alerts.

      Choosing one saves it and changes the preview, its options and Live View. Any screen works on either comma.
    note: "Alerts, warnings and driver-monitoring status always use your comma’s own colours, whichever screen you choose."
  - id: store
    title: "Open the overlay packs store"
    body: |
      Open **Settings › Overlay packs**. If you already have a pack, **Your packs** opens first. Tap **Browse** to find another. With no packs, **Browse** opens first.
    tabs:
      - label: "Signed in"
        body: |
          The store lists CommaView’s **Official** packs first, then the **Community**’s, each reviewed by CommaView. **For your comma** offers the official pack for the fork your comma runs. Search, or narrow the list with **All**, **Official**, **Community** and **For my commas**.
      - label: "From a file or link"
        body: |
          Someone shared a `.cvpack` file or a link (GitHub, a gist, a Discord attachment)? Open **Your packs** and, under **Add a pack yourself**, tap **Install from a file** or **Paste a link**. CommaView hasn’t reviewed a pack added this way, and the install dialog says so.
  - id: install
    title: "Install a pack"
    body: |
      Tap a pack to see its preview, the forks it **Works on** and what it adds to Live View. Tap **Install**, then **Install** again in the dialog. The pack goes to this phone and your paired commas.
    note: "An official pack runs only on the forks it’s made for. If none of your paired commas runs one, the dialog says so; it still installs, but won’t show in Live View until one does."
  - id: drive
    title: "See it on your next drive"
    body: |
      Connect your phone to your comma to transfer the pack. Turn the car off so the pack can start. When you turn it back on, check Live View while parked.

      To turn a pack off, open **Your packs**: each pack has one switch, for this phone and every paired comma together.
check: |
  Reopen Live View to check that your choice was saved.

  If you installed a pack, open [Details](/guides/live-view#step-details) in Live View. Look for its name and **running** under **Overlay packs**.
fixes:
  - q: "The onroad screen switch is dimmed"
    a: "A recording is running. Stop it, or wait for it to end, then switch."
  - q: "Details says the pack is “not for this fork”"
    a: "The pack is made for another fork’s screen and draws nothing on yours. Official packs say which forks they’re for under **Works on**. [Identify your fork](/guides/forks#step-details)"
  - q: "The pack isn’t in Live View yet"
    a: "It reaches your comma as your phone connects to it, and starts there when the car is off. Turn the car off and on again with your phone on the comma’s network, then open Live View."
  - q: "“Sign in to see CommaView’s packs”"
    a: "The store lists CommaView’s packs to members who are signed in. Tap **Sign in**. Packs already on the phone keep working while you’re signed out."
  - q: "“Can’t reach my.commaview.com”"
    a: "Check this phone’s internet connection, then tap **Try again**. **Your packs** still lists everything on the phone."
related: [live-view, record, forks]
blogPost: commaview-0-0-166-languages-browser-view
---

## Each screen’s options

Under the preview, **Settings › Display** shows the chosen screen’s own options:

- **comma four options**: **Preview framing** (match the comma four’s frame exactly, show more of the camera, or crop it to fill this screen) and **Compact confidence panel** (a smaller panel and ball, for more video).
- **CommaView options**: **Camera framing** (**Fill screen** crops the camera to fill a landscape display; **Full camera** shows all of it, with black bars where needed) and **Reduce motion**, which keeps CommaView’s path, speed and lock-on still.
- **comma 3X**: none. It’s drawn as the comma draws it.

Then, **On every screen**: **Driver position**, which mirrors the controls, **Theme**, **Daylight contrast** for sun and glare, and **Screen edges** for a car screen that cuts off the picture’s edges ([car screens](/guides/ai-box#step-edges)).

## Where an overlay comes from

CommaView doesn’t guess what to draw. The runtime on your comma sends the same driving data openpilot’s own screen reads (the path, lanes, the car ahead, speeds, alerts, driver monitoring) beside the video, and the app draws it on your phone, lined up with the camera it’s showing. When that data is late, missing or meant for another camera, CommaView leaves that part out rather than draw something that might be wrong.

## Safety

Choose the screen and install packs parked. Don’t operate CommaView while driving: keep your eyes on the road and your hands on the wheel, as openpilot asks. An overlay is something to look at, not a driving aid: your comma’s own alerts and your car’s instruments come first. The driver-monitoring icon isn’t proof of attention.
