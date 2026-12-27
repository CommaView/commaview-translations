---
title: "Send a support bundle"
description: "Keep diagnostics on, make the problem happen again, then send a report with your phone’s and your comma’s logs from Settings › Support & diagnostics."
topic: troubleshooting
order: 3
kind: walkthrough
lede: "A support bundle is a small zip of what the CommaView app saw on your phone, and what its runtime saw on your comma. It lets us find a problem without being in your car. It holds logs only: no video, no location."
parked: true
updated: 2026-12-26
needs:
  - title: "Diagnostics on"
    text: "**Keep diagnostics on this phone**, on unless someone turned it off. Check it before the problem happens again."
  - title: "Connected to your comma"
    text: "For your comma’s logs, Home shows your comma **Connected** when you send."
  - title: "Signed in to send"
    text: "Sending needs your beta account. Signed out, **Save as a file** still works."
howItWorks:
  - title: "Your phone"
    text: "Keeps its logs and counters from your last 10 drives."
  - title: "Your comma"
    text: "Adds its runtime’s logs when you tap Send, with location, VIN, Wi‑Fi names and tokens removed."
    edge: "when you tap Send"
  - title: "CommaView’s team"
    text: "Reads it in private storage, and replies by email."
steps:
  - id: open
    title: "Open Support & diagnostics"
    body: |
      In CommaView, tap **Settings** in the bar at the bottom. On a tablet or head unit it’s in the rail at the side. Tap **Support & diagnostics**, near the end, before About.
    screen: settings-support-row
    pins:
      - target: support-row
        text: "**Support & diagnostics**."
  - id: keep-diagnostics
    title: "Keep diagnostics on this phone"
    body: |
      **Keep diagnostics on this phone** is on unless someone turned it off: the app keeps its logs and counters from your last 10 drives, so a report can say what happened. If it’s off, turn it on, then make the problem happen again.
    screen: support-diagnostics
    pins:
      - target: keep-diagnostics
        text: "**Keep diagnostics on this phone**."
    note: "The app keeps these logs locally and never uploads a support bundle automatically. [Share diagnostics](/guides/setup#step-get-the-app) is a separate setting for crash reports."
  - id: happen-again
    title: "Make it happen again, parked"
    body: |
      [Choose a network](/guides/connect-in-the-car#step-network) and check that Home shows your comma as **Connected**. Repeat the action that caused the problem. For example, open the affected Live View screen for 10 to 20 seconds. Note roughly when it happened and what you did. A screen recording helps too.
    warn: "Make it happen in Park. If it only happens on the road, let it happen and send the report once you’ve parked: the record waits for you. Never tap through the app while driving."
  - id: open-send
    title: "Open Send to CommaView"
    body: |
      On **Support & diagnostics**, tap **Report a problem or send an idea**.

      You can also tap **Report** on an error message or choose **Send to…** › **CommaView** in [Recording actions](/guides/export-share#step-actions). Both open the same form with relevant details filled in.
    screen: support-diagnostics
    pins:
      - target: report
        text: "**Report a problem or send an idea**."
  - id: send
    title: "Choose what goes, and send"
    body: |
      Choose **Problem** and say what happened. Under **Attached**, leave **This phone’s diagnostics** and your comma’s logs on. **See** shows exactly what each one holds. Under the rows, the sheet lists what goes with every report: the app version, your phone’s model and Android or iOS version, and your comma’s driving software and setup.

      Tap **Send**: “Sending. It goes in the background and waits for a connection.”
    screen: support-send-feedback
    pins:
      - target: problem
        text: "**Problem** or **Idea**."
      - text: "**Attached**: each row has a switch and **See**."
      - target: send
        text: "**Send**."
    note: "Send while the app is connected to your comma: it asks the comma for its logs when you tap Send. If the comma is off or out of reach, the bundle says why and still holds the app’s own logs."
  - id: save-file
    title: "Or save it as a file"
    body: |
      Support asked for the file itself, or you’re not signed in? Tap **Save as a file** instead of Send. The app builds the same bundle, a small `.zip`, and opens your phone’s share sheet. Send it wherever support asked for it: a direct message on Discord, an email, or a cloud drive link.
    screen: support-share-bug-report
    pins:
      - target: save-file
        text: "**Save as a file**."
  - id: afterwards
    title: "Read our reply"
    body: |
      If you sent a report directly from the app, look for replies by email, in **Support & diagnostics** › **Your requests** or on [Your feedback](https://my.commaview.com/feedback). You can reply there until we close the report and reopen it for 30 days after that.
    screen: support-diagnostics
    pins:
      - target: your-requests
        text: "**Your requests**: replies and your conversations with CommaView."
check: "Direct reports appear in **Your requests** after delivery over the internet. Saving a ZIP opens your phone’s share sheet. Choose where to share it."
fixes:
  - q: "The bundle has no comma logs"
    a: "Leave your comma’s row on under **Attached**. If the app couldn’t reach your comma, [check the connection on Home](/guides/comma-not-found#step-home). If prompted, [pair again](/guides/comma-not-found#step-pair). Wait for **Connected** before sending again."
  - q: "Send reads **Sign in to send**"
    a: "You’re signed out. Tap it to sign in with your beta account, or use **Save as a file**."
  - q: "“The attachments come to more than the 25 MB a report can carry. Turn one off, or use Save as a file.”"
    a: "Turn off an attachment you don’t need, or tap **Save as a file** and send the file where support asks."
  - q: "Nothing happens when I tap Save as a file"
    a: "There’s no app on this device that can take a file. That’s common on Android head units. [Send it](#step-send) to CommaView instead, or save it from a phone running CommaView."
  - q: "“Couldn’t prepare the report. Check local storage and try again.”"
    a: "The app couldn’t write the bundle, usually because the device is short of storage. Free some space and try again."
related: [setup-troubleshooting, comma-not-found, releases]
---

## What’s in a support bundle

- **This phone’s diagnostics.** CommaView’s diagnostic logs and counters from this phone: the video stream, drawing, connection and recording errors, with the app version and the phone’s model and Android or iOS version. With Navigation, also how many place searches of each kind worked or failed, never what you searched for.
- **Your comma’s logs.** With your comma’s row on: the CommaView runtime’s logs, counters and settings, which openpilot processes stopped and why, and out-of-memory lines from the comma’s kernel.
- **Never in a bundle.** No video, no GPS location, no VIN and no raw drive telemetry: a recording you send goes beside the bundle, not in it. An up-to-date comma runtime removes GPS coordinates, VINs, Wi‑Fi names, public IP addresses, tokens and the full dongle ID before it sends its logs.
- **Only when you send.** A bundle leaves your phone only when you tap Send or Save as a file. A file you save goes only where you send it. Local IP addresses, session IDs and version details can remain, so share a bundle only with people you trust.

## Where it goes, and for how long

A bundle you send goes to CommaView’s private storage, where only the CommaView team opens it. It’s deleted 180 days after you send it, or sooner, at once, when you ask us to or delete your account ([Privacy](/privacy)). To ask, email support@commaview.com.

To remove what the app keeps on this phone, tap **Clear local diagnostic data** on **Support & diagnostics**. It never deletes your recordings. To keep only the history of recording errors from then on, turn off **Keep diagnostics on this phone** on the same page.

Not sure where to send it? Ask in the [CommaView Discord](https://discord.gg/UuMhz9K8ft).
