---
title: "Share and export recordings"
description: "Share a saved video, open it in another app or export the original road footage from your comma without the HUD."
topic: recordings
order: 3
kind: walkthrough
lede: "Share a saved video, open it in another app or export the original road footage from your comma without the HUD."
parked: true
updated: 2026-12-26
needs:
  - title: "A recording on your phone"
    text: "[Create a clip from Drives](/guides/record) · [record a live copy](/guides/live-copy)"
  - title: "For a whole drive"
    text: "The comma that recorded it, paired with this phone, parked and in reach, and a runtime that lists its drives."
steps:
  - id: open
    title: "Open the recording"
    body: |
      Open **Drives** › **Clips** and tap an exported clip or whole drive. For a live copy, open **Recordings** and tap the video.
    note: "[With the HUD](/guides/record#step-export)"
    screen: drives-clips
  - id: actions
    title: "Open Recording actions"
    body: |
      In Watch, tap **Recording actions**, the More button beside the time and date.
    screen: recordings-watch
    pins:
      - target: more
        text: "**Recording actions**."
      - text: "**Full screen** plays it across the screen."
  - id: save-or-share
    title: "Save or share…"
    body: |
      Tap **Save or share…**. Share the saved video and stop there, or skip to step 5 for the original road video without the HUD.
    screen: recordings-watch-menu
    pins:
      - target: save-or-share
        text: "**Save or share…**"
      - target: send
        text: "**Send to…** › **CommaView** · [Send a support bundle](/guides/support-bundle#step-open-send)"
  - id: share
    title: "Share it, or open it in another app"
    body: |
      **Share the replay** hands the video to your phone’s share sheet, where you can send it or save it to your files. **Open in another app** plays it in another video player; on iPhone and iPad it opens the share sheet too, with the apps that can open the video.

      If the drive has several files, open **Details** › **Files** to share them individually. You can share just one part of a long drive.
    screen: recordings-save-or-share
    pins:
      - target: share
        text: "**Share the replay**: your phone’s share sheet."
      - target: open-in
        text: "**Open in another app**."
    note: "The share sheet isn’t pictured: it’s Android’s or iOS’s, and looks different on each phone."
    warn: "A HUD clip can include cabin video. If **Driver camera** appears, it starts with your Live View setting. Turn it off before exporting to keep the cabin out. A video can show more than the road: where and when you drove, number plates, faces and places, and the driver camera in a live copy made with Driver cam on. Check it before you share it."
  - id: export
    title: "Export a whole drive"
    body: |
      Choose **Export whole drive…** to copy the original road video from your comma without the HUD. Long drives can span several MP4 files. To add driving data to a clip, choose [With the HUD](/guides/record#step-export) instead.
    screen: recordings-save-or-share
    pins:
      - target: export-drive
        text: "**Export whole drive…**"
  - id: export-sheet
    title: "Check the size, then tap Export"
    body: |
      The sheet says how much of the drive the comma has, such as **23 min · about 1.7 GB**, and what’s free on your phone. Tap **Export**.

      Nothing downloads until you tap Export. From then on the comma keeps the drive while it’s copied; until then it may still delete it to make room, oldest drives first.
    screen: recordings-export
    pins:
      - target: export
        text: "**Export**."
      - target: cancel
        text: "**Cancel** leaves it."
  - id: whole-drive
    title: "Find the whole drive in Clips"
    body: |
      The export is a row of its own, **Whole drive**, beside the recording you asked from. While it waits it says why, such as **Waiting until you park**, then **Saving from the comma** with how far along it is. Once it’s saved, it plays and shares like any recording.
    note: "A drive longer than about 45 minutes of road video is saved in parts of 3.5 GB: **Files** lists each."
check: "For sharing, the phone’s share sheet shows the video. For export, play the **Whole drive** row and check that **Saved** says **The whole drive · on this phone**."
fixes:
  - q: "**Export whole drive…** isn’t in **Save or share…**"
    a: "It’s offered for a drive your comma recorded, while that comma is paired with this phone and its runtime lists its drives. [Update the comma’s runtime](/guides/update-runtime) if it’s older. A live copy has no comma drive to export."
  - q: "**Export whole drive…** is greyed out: “Exported already”, “Being exported” or “Its copy stopped: Retry saving on its row”"
    a: "The drive was exported before, or its export is on its way. If it stopped, open the **Whole drive** row and choose **Retry saving** in its menu."
  - q: "“The comma doesn’t have this drive, so it can’t be exported.”"
    a: "The comma deleted it to make room for newer drives. Nothing can bring it back."
  - q: "“This drive is older than the 50 the comma lists, so it can’t be found to copy.”"
    a: "Your comma lists its 50 newest drives, and this one is older, so the export can’t find it."
  - q: "“Needs about 2.2 GB free. Free up some space first.”"
    a: "Delete drives you no longer need, or choose another storage in **Settings › Recordings**, then open the sheet again."
  - q: "The whole drive says “Waiting until you park”, “Waiting to reach the comma” or “Waiting while Live View is open”"
    a: "It’s copied only while the comma is parked, in reach of your phone, and not showing Live View. It goes on by itself once it can."
  - q: "“No video player found”"
    a: "There’s no other video app on this device for **Open in another app**. Play it in Clips, or use **Share** to save it to your files."
  - q: "“This replay can’t play here. Try another app.”"
    a: "Use **Open in another app**, or share it to an app that plays it."
related: [record, live-copy, support-bundle]
---

## Share several at once

Press and hold a drive to select it, then tap others to add them. The bar at the bottom says how many are selected. Its **More** menu has **Share**, which hands every selected video to your phone’s share sheet together, and the bar has **Delete**. A drive without a video on your phone yet is left out, and the action says how many it takes.

## Pull new drives automatically

**Settings › Drives › Pull new drives** brings each new drive’s road camera home without a tap: on Android, about every half hour, while your phone and your comma are on a Wi‑Fi you choose under **Wi-Fi networks** and the car is parked. Each pulled drive is a **From the comma** row in Clips, with no HUD, like a whole drive. **Room for pulled drives** caps the space they take: 10, 20 or 50 GB, or **No limit**. They’re never deleted to make room. On iOS, CommaView checks while open and sometimes in the background.

## Where they go

Shared files go only where you send them.
