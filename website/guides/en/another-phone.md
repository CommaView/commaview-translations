---
title: "Add another phone or tablet"
description: "Give another phone, tablet or car screen its own key to your comma with a 10-minute invitation, and see and remove the phones that have one."
topic: start
order: 4
kind: walkthrough
lede: "Each phone that watches your comma has a key of its own. To add another phone, tablet or car screen, show an invitation on a phone that already has your comma, and type or scan it on the new one. No SSH, no setting up again."
parked: true
updated: 2026-12-26
needs:
  - title: "A phone with a key"
    text: "A phone already paired with your comma. [Set up CommaView](/guides/setup#step-choose-comma)"
  - title: "CommaView on the new one"
    text: "Installed and signed in. [Get the app](/guides/setup#step-get-the-app)."
  - title: "The same network"
    text: "Both on the same Wi‑Fi as the comma, or on its hotspot."
howItWorks:
  - title: "Your phone"
    text: "Asks the comma for an invitation: a code or a QR code, good for 10 minutes."
  - title: "The new phone"
    text: "Joins with the invitation and gets a key of its own."
    edge: "local network"
  - title: "Your comma"
    text: "Tells every phone with a key that a new one has one."
steps:
  - id: device-settings
    title: "On your phone, open Pair another phone"
    body: |
      On the phone that already has your comma, open the comma’s **Device settings** from Home, then **Pair another phone**.
    screen: device-settings
    pins:
      - target: pairing-row
        text: "**Pair another phone**: a short-lived code, so another phone or tablet can connect."
  - id: show-invitation
    title: "Show an invitation"
    body: |
      Under **Phones with a key**, **Add another phone** shows an invitation for a phone that doesn’t have this comma yet. Tap **Show invitation**.
    screen: device-pairing
    clip: invitation
    pins:
      - target: show-invitation
        text: "**Show invitation**."
      - text: "The phones with a key to this comma, this one first."
  - id: invitation
    title: "Keep the invitation on screen"
    body: |
      **Add another phone** shows a code in three groups, a QR code and the comma’s IP address. It’s good for 10 minutes and works once. When it runs out, show a new one. Enter all 12 characters in three groups of four. Hyphens are optional.
    screen: invitation-dialog
    pins:
      - target: code
        text: "The code to type on the new phone."
      - target: qr
        text: "Or the QR code to scan."
      - text: "**Expires in …**: 10 minutes from when it’s shown."
  - id: add-comma
    title: "On the new phone, add the comma"
    body: |
      On the new phone, tap **Pair a comma that runs CommaView** on **Connect your comma**. With a comma already on it, tap **Add a comma** on Home instead.

      Your comma shows **On this network**. Tap it, or tap **Scan QR code** and scan the invitation. If it isn’t listed, tap **Enter address and code**. [Find the comma’s IP address](/guides/comma-not-found#step-address)
    screen: add-comma
    pins:
      - target: found-comma
        text: "Your comma, found on this network."
      - target: scan-qr
        text: "**Scan QR code** to scan the invitation."
      - target: enter-address
        text: "**Enter address and code** when it isn’t listed."
  - id: pair
    title: "Type the invitation and pair"
    body: |
      Check the **Comma IP**. If you didn’t scan the QR code, type all 12 characters into **Invitation code**. Tap **Pair comma**. The new phone gets its own key.
    screen: pair-comma-dialog
  - id: new-key
    title: "Confirm it on your other phones"
    body: |
      Each phone with a key is told: **A new phone has a key**, with its name and when. Tap **It’s mine**. If it isn’t one of yours, tap **Remove**; **Review phones** opens **Pair another phone**, where every phone with a key is listed.
    screen: new-phone-key-alert
    pins:
      - target: mine
        text: "**It’s mine**, for your own phone or tablet."
      - target: review
        text: "**Review phones** lists every phone with a key."
check: "The new phone shows your comma on Home and opens Live View. On your first phone, **Pair another phone** lists it under **Phones with a key**."
fixes:
  - q: "“Couldn’t join with that invitation”"
    a: "Check the IP and all 12 characters. For a used or expired invitation, tap [Show invitation](/guides/another-phone#step-show-invitation) on the paired phone."
  - q: "“This comma’s runtime is from before phone keys”"
    a: "[Update the apps and runtime](/guides/update-runtime#step-app-first), then show the invitation."
  - q: "“Can’t reach this comma”"
    a: "Both phones must be on the same Wi‑Fi as the comma, or on its hotspot. [Connect in the car](/guides/connect-in-the-car)."
  - q: "No paired phone available?"
    a: "[Set up CommaView](/guides/setup#step-choose-comma)"
related: [car-screens, update-runtime, connect-in-the-car, setup]
blogPost: commaview-0-0-166-languages-browser-view
---

## Remove a phone

On a phone with a key, open the comma’s **Device settings**, then **Pair another phone**. Select the phone in the list, then tap **Remove**. It can’t reach this comma again until it is added again, with an invitation or by setting the comma up.

## Phones on an older CommaView

[Update CommaView on every device first, including car screens.](/guides/update-runtime#step-app-first)

Already paired phones can keep using the shared token for 90 days after the first phone gets a key. Update each phone and reconnect it during that time to get its own key.

**Stop now** ends access immediately for phones without a key. Check the list first.
