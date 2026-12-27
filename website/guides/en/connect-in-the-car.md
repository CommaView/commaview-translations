---
title: "Connect in the car without home Wi‑Fi"
description: "Put your phone and comma on one network in the car: your phone’s hotspot, the comma’s hotspot or a car screen’s, and what to do when CommaView can’t reach the comma."
topic: start
order: 3
kind: walkthrough
lede: "Live View goes straight from the comma to your phone over a local network, not the internet. CommaView doesn’t mind whose network it is: your phone and the comma only have to be on the same one. In the car, that’s usually a hotspot."
parked: true
updated: 2026-12-26
needs:
  - title: "CommaView set up"
    text: "Your comma paired with this phone. Not yet? [Set up CommaView](/guides/setup)."
  - title: "Car in Park"
    text: "The comma sleeps when the car is off. Switch the car on, in Park."
howItWorks:
  - title: "Your comma"
    text: "Serves Live View and recordings on the network it’s on."
    edge: "one hotspot"
  - title: "Your phone"
    text: "Your phone stays paired when you change networks."
steps:
  - id: network
    title: "Put the phone and the comma on one network"
    body: |
      Pick the one that suits your car: the one that starts by itself when the car does is usually the least fuss. You join the comma to a network on the comma’s own screen, under **Settings › Network**.
    tabs:
      - label: "Your phone’s hotspot"
        body: "Turn on your phone’s hotspot and join the comma to it. CommaView on the same phone reaches the comma over it, and the comma gets the internet through it too."
      - label: "The comma’s hotspot"
        body: "Turn on the comma’s hotspot (openpilot calls it tethering: on a comma four, **Settings › Network › enable tethering**; on a comma 3X, **Settings › Network › Advanced › Enable Tethering**) and join it from your phone’s Wi‑Fi settings. The comma’s hotspot gives no internet."
      - label: "A car screen’s hotspot"
        body: "If an AI box or head unit can share a hotspot (many with a SIM card can), turn it on and join the comma, and your phone if you use one, to it. [Car screens](/guides/car-screens) has more."
  - id: home
    title: "Open CommaView"
    body: |
      On Home, look for **Connected** next to your comma. CommaView usually finds it even if its address changes.

      Still offline? [Check the connection](/guides/comma-not-found#step-home). If an unrelated VPN blocks local access, pause it and try again.
  - id: live-view
    title: "Open Live View"
    body: |
      Tap **Open Live View** on Home.

      [Live View controls](/guides/live-view#step-open) · [No picture?](/guides/comma-not-found#step-live-view) · [Other messages](/guides/comma-not-found#fixes)
    screen: phone-home
    pins:
      - target: open-live-view
        text: "**Open Live View**, Home’s main button."
  - id: address
    title: "If Home still shows Offline"
    body: |
      If the network blocks discovery, [enter the comma’s IP address](/guides/comma-not-found#step-address). If the hotspot prevents devices from reaching each other, use a different hotspot instead.
check: "Home shows your comma **Connected**, and Live View plays the road with the path drawn over it."
fixes:
  - q: "CommaView says it needs the internet to renew"
    a: "During the beta, CommaView renews its access pass now and then, and the comma’s hotspot doesn’t count as internet. Give the phone mobile data or Wi‑Fi with internet for a moment."
related: [comma-not-found, car-screens, browser-view, setup-troubleshooting]
---
