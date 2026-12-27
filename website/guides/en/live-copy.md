---
title: "Record a live copy of what Live View shows"
description: "Tap Record in Live View to save the road and onroad display as an MP4 on your phone. Play the copy once saving finishes."
topic: recordings
order: 2
kind: walkthrough
lede: "Tap **Record** in Live View to save the road and onroad display as an MP4 on your phone. To trim a drive after parking, [make a clip in Drives](/guides/record#step-make-replay)."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View works"
    text: "CommaView on your phone, paired with your comma. Not yet? [Set up CommaView](/guides/setup)."
howItWorks:
  - title: "Live View"
    text: "Draws the road and the onroad screen, as always."
    edge: "as you drive"
  - title: "Your phone"
    text: "Encodes what Live View draws into an MP4, at 20 frames a second."
  - title: "Recordings"
    text: "Play the copy once saving finishes."
steps:
  - id: choose
    title: "Settings › Recordings › Storage"
    body: |
      Tap **Settings**, then **Recordings**. About 1.4 GB an hour at 720p, or 2.3 GB an hour at 1080p. A live copy always leaves 500 MB free.
  - id: quality
    title: "Pick its quality and sound"
    body: |
      **Live copy quality** is **720p** until you choose **1080p**. **Sound** is off unless you choose a microphone: the comma’s, or this phone’s. It’s the same Sound as Settings › Live streaming.

      [Browser View](/guides/browser-view#step-start) stays silent. The first stream or live copy starts with the selected sound. If it started without audio, stop the silent stream and recording, choose a mic and start again. Leave Browser View open.

      While streaming with a mic, tap the stream timer to open [Stream controls](/guides/go-live#step-go). Choose **Mute** to silence the stream and copy together. After a call, tap **Unmute** to restore audio.
    note: "A live copy shows what Live View shows, the driver camera inset too while **Driver cam** is on. Turn Driver cam off in Live View to keep the driver camera out. [Choose the camera before recording. The controls lock when recording starts.](/guides/live-view#step-controls)"
  - id: record
    title: "Tap Record in Live View"
    body: |
      With the car on and still in Park, open **Live View** and tap **Record**. Its timer runs. Tap Record again to stop.

      On Android it keeps recording while you switch apps or lock the phone, with a notification, **Recording a live copy**, that has its timer and **Stop**. On iPhone and iPad, turn on **Keep running with the screen off** in Settings › Recordings first: CommaView then uses the phone’s location while you record, so it keeps running with the screen off or another app in front. Closing Live View ends it.
    warn: "Start recording before you drive off, or let a passenger handle it. Don’t tap through CommaView while you drive."
    screen: phone-live-view-save-moment
  - id: find
    title: "Find it in Recordings"
    body: |
      Open **Recordings** and look under the day of the drive. Wait for **Saving the live copy** to finish, then check the duration and file size.
    screen: phone-recordings
  - id: watch
    title: "Watch, share or delete it"
    body: |
      Tap the copy to watch it. Its facts add **Version** (**Live copy**), **Quality** and **Sound**. [Recording actions](/guides/export-share#step-actions)
check: "The copy plays in Recordings as soon as it’s saved, and Watch’s **Version** reads **Live copy**."
fixes:
  - q: "Not enough room for a live copy"
    a: "Free up space on your phone or change the storage location in **Settings › Recordings › Storage**."
  - q: "“Live copy stopped: this phone is nearly full. It’s saved in Recordings; it always leaves 500 MB free.”"
    a: "What was recorded is kept. Free some space before the next drive."
  - q: "“Live copy stopped: no video from the comma for a minute. What was recorded is saved in Recordings.”"
    a: "The phone lost the comma for a minute, so the copy ended. Check your phone stays on the comma’s Wi‑Fi or hotspot. See [CommaView can’t find your comma](/guides/comma-not-found)."
  - q: "“This live copy reached 3.5 GB, the most one file holds: it goes on in a new one in Recordings.”"
    a: "Nothing is lost: the drive goes on in a second live copy, its own row in Recordings."
  - q: "The row says “Needs 1.2 GB free to save”"
    a: "Free the space shown on the row. CommaView keeps the pieces and joins them automatically when there’s room."
  - q: "Its **Saved** fact says “Recovered after the app closed: its last minute may be missing”"
    a: "The app closed while it recorded, so the copy was put together from what was written: everything but up to the last minute."
  - q: "“CommaView can keep streaming and recording only while it’s on screen: Android didn’t let it run in the background.”"
    a: "This is Android’s message: Android stopped CommaView from running in the background. Keep Live View on screen while you record."
related: [record, export-share, go-live]
---

## While you’re live

A live copy and [Go live](/guides/go-live#keep-a-copy-of-each-stream) share one encoder. A copy started while you stream has the stream’s quality. Settings › Recordings’ **Save each live stream** keeps an MP4 of every Go live, as it was sent, without Record. Muting the stream silences the copy too. Even after the stream ends, the copy can stay silent until recording stops. Your microphone choice stays saved.

## Privacy

CommaView doesn’t upload the copy or share it with other paired phones. **Send to CommaView** sends the comma’s own data for a drive, never a live copy. Sound is in a copy only when you chose a microphone, and the driver camera only while Driver cam is on.

## Safety

Choose your settings and start Record parked. Don’t operate CommaView while driving: keep your eyes on the road and your hands on the wheel, as openpilot asks.
