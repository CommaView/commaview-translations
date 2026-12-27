---
title: "CommaView can’t find your comma"
description: "Start on Home or in Live View. Your phone stays paired when you switch networks. If the comma is offline, check the network and IP address."
topic: troubleshooting
order: 2
kind: fixes
lede: "Start on Home or in Live View. Your phone stays paired when you switch networks. If the comma is offline, check the network and IP address."
parked: true
updated: 2026-12-26
needs:
  - title: "The car on"
    text: "The comma sleeps when the car is off. Switch the car on, in Park."
  - title: "One network"
    text: "Your phone on the same Wi‑Fi as the comma, or on its hotspot. In the car: [connect in the car](/guides/connect-in-the-car#step-network)."
steps:
  - id: home
    title: "See what Home says"
    body: |
      When your phone can’t reach the comma, Home shows it **Offline**, with **Reconnect**, and a **Can’t connect?** card: “Your phone must be on the same Wi-Fi as the comma, or on its hotspot. The comma sleeps when the car is off.”

      Check both, then tap **Reconnect**.
    screen: home-cant-connect
    pins:
      - target: reconnect
        text: "**Reconnect**."
      - target: cant-connect
        text: "The **Can’t connect?** card."
  - id: live-view
    title: "In Live View: wait, or retry"
    body: |
      Live View says why it stopped. **Can’t reach this comma** means your phone can’t reach it on the network. It reconnects by itself when the comma answers; **Retry** tries again now.
    screen: phone-live-view-unreachable
    pins:
      - target: cant-reach
        text: "**Can’t reach this comma**: why Live View stopped."
      - target: retry
        text: "**Retry**."
  - id: network
    title: "Check your phone’s network"
    body: |
      Open your phone’s Wi‑Fi settings and check it’s joined to the network the comma is on: the same home Wi‑Fi, your phone’s hotspot with the comma joined to it, or the comma’s own hotspot.

      - A phone that left a Wi‑Fi without internet for mobile data can’t reach the comma. Join it again.
      - A VPN on your phone can send its traffic elsewhere. Turn it off and try again.
      - Some hotspots keep the devices on them from reaching each other. Try another network, such as the comma’s own hotspot.
      - On iPhone and iPad, iOS asks whether CommaView may find devices on your local network. If you didn’t allow it, turn on **Local Network** for CommaView in the Settings app.
    note: "Your phone’s Wi‑Fi and hotspot settings aren’t pictured: they look different on each phone."
  - id: address
    title: "Check the comma’s address"
    body: |
      The comma gets a new address when it joins another network, or a router gives it a new one. CommaView finds it again by itself when it sees it on the network; if it doesn’t, save its address yourself.

      Open the comma’s **Device settings**, then **Name and address**, and edit its IP address. On the comma’s own hotspot it’s **192.168.43.1** (every comma’s is the same). On any other network, it’s the address the comma shows under **Settings › Network**: under the network’s name on the Wi‑Fi button on a comma four, or under **Advanced** on a comma 3X. Tap **Save**.
    screen: device-name-address
    pins:
      - target: comma-ip
        text: "The comma’s IP address."
      - target: save
        text: "**Save**."
  - id: add
    title: "Check the connection"
    body: |
      Home shows your comma **Connected**, and **Open Live View** opens the picture.
    note: "If typing its address works but the comma never shows up by itself, the network is hiding CommaView’s discovery. That’s fine: the address is what matters."
  - id: pair
    title: "When do I need an invitation?"
    body: |
      If this phone needs a key, [show the invitation](/guides/another-phone#step-show-invitation) on a paired phone and [scan the QR code](/guides/another-phone#step-add-comma) on this one. No paired phone? [Follow setup](/guides/setup#step-choose-comma).
      [Troubleshoot invitations](/guides/another-phone#fixes)
check: "Home shows your comma **Connected**, and **Open Live View** opens the picture."
fixes:
  - q: "“Can’t reach this comma”"
    a: "Your phone must be on the same Wi‑Fi as the comma, or on its hotspot. Live View reconnects when it answers. Check the network ([step 3](#step-network)) and the comma’s address ([step 4](#step-address))."
  - q: "“CommaView isn’t answering”"
    a: "The comma answers, but CommaView on it doesn’t. It may be restarting on the comma: Live View reconnects when it’s back. If it stays, reboot the comma, parked."
  - q: "“No video from this comma”"
    a: "It answers, but its video didn’t come back. Retry, or go back and check the comma: openpilot may still be starting."
  - q: "“Live View is open on another device”"
    a: "[Check Live View](/guides/live-view#fixes)"
  - q: "“The comma didn’t answer in time.”"
    a: "A weak or busy link. Check your phone is on the comma’s Wi‑Fi or hotspot, closer to it if you can, then retry."
  - q: "“The comma refused the connection. CommaView may be restarting on it.”"
    a: "Wait a moment for it to come back, then retry."
  - q: "“Car data isn’t coming through”"
    a: "[Check Live View](/guides/live-view#fixes)"
  - q: "“Update this comma’s runtime” or “Update CommaView”"
    a: "This app and the comma’s runtime are too far apart to talk. Update whichever it names: the runtime from Device settings ([Update the runtime](/guides/update-runtime)), or the app."
  - q: "“Can’t read your saved commas”"
    a: "The commas saved on this phone couldn’t be read, so none are shown. They haven’t been deleted. Try again, or **Start over** and pair each comma again: the old list is kept for at least 90 days."
related: [connect-in-the-car, setup-troubleshooting, another-phone]
---

## How CommaView finds a comma

- **Discovery** finds commas that run CommaView on your phone’s network, so you don’t type addresses. Some networks block it.
- **The address** is what CommaView connects to. Typing it works whether discovery does or not.
- **Pairing** gives your phone a key of its own for the comma, with a short-lived code. Discovery and pairing are separate: a comma your phone can reach still needs to be paired.
- **A saved comma** is known by its identity, not only its address, so when it shows up at a new address CommaView updates the saved one.

## Safety

Check networks and pair parked. Don’t tap through CommaView while driving.
