---
title: "Go live to YouTube, X, Twitch, Kick, Facebook or another server"
description: "Stream what Live View shows, the road and its onroad screen, to YouTube, X, Twitch, Kick, Facebook or any RTMP server, at 720p or 1080p. Set it up once, then go live from Live View."
topic: screens
order: 5
kind: walkthrough
lede: "**Go live** streams what Live View shows, the road and its onroad screen, from your phone to YouTube, X, Twitch, Kick, Facebook or any RTMP server, at 720p or 1080p. Set it up once in Settings, then start it from Live View."
parked: true
updated: 2026-12-26
needs:
  - title: "Live View works"
    text: "CommaView on your Android phone, iPhone or iPad, paired with your comma. Not yet? [Set up CommaView](/guides/setup)."
  - title: "Somewhere to stream"
    text: "Sign in with YouTube or get a stream key from YouTube, X, Twitch, Kick, Facebook or another RTMP server."
  - title: "Internet on the phone"
    text: "When the comma’s Wi‑Fi has no internet, the stream uses your phone’s mobile data: about 1.4 GB an hour at 720p."
howItWorks:
  - title: "Your comma"
    text: "Sends Live View to your phone, as usual."
  - title: "Your phone"
    text: "Streams what Live View draws: 20 frames a second, 720p or 1080p."
    edge: "internet"
  - title: "YouTube, X, Twitch, Kick, Facebook or your server"
    text: "Shows it to whoever you let watch."
steps:
  - id: settings
    title: "Open Settings › Live streaming"
    body: |
      Open **Settings** and tap **Live streaming**. Until you’ve set it up, its row says **Set up**.
    screen: settings-streaming-row
    pins:
      - target: live-streaming-row
        text: "**Live streaming**."
  - id: destination
    title: "Choose where to stream"
    tabs:
      - label: "Sign in with YouTube"
        body: |
          Tap **Sign in with YouTube**. Google’s sign-in opens in your browser, where you choose the account and the channel. Signed in, Go live makes each broadcast on your channel and YouTube starts it by itself: no stream key, nothing to press in YouTube Studio. The **Destination** card then shows your channel, **Signed in**.
        screen: settings-live-streaming
        pins:
          - target: destination-row
            text: "Sign in with YouTube"
        note: "Google’s own sign-in pages aren’t pictured."
      - label: "A stream key or server"
        body: |
          Tap **Use a stream key** (or **Set up destination**), choose the **Platform**, **YouTube**, **X**, **Twitch**, **Kick**, **Facebook** or **Other server**, and paste the stream key. For YouTube: in YouTube Studio, Create › Go live › Stream, then copy the stream key, and turn on Auto-start there so each broadcast starts when the video arrives. For another server, paste its `rtmp://` or `rtmps://` address too. Tap **Save destination**.

          - **X** — Copy the RTMPS URL and stream key from the same source in Media Studio Producer. Once Go live is streaming, start the broadcast in Producer.
          - **Twitch** — Copy your primary stream key from Creator Dashboard › Settings › Stream. Twitch goes live when the stream arrives.
          - **Kick** — Paste both the Stream URL and the key beside it from Creator Dashboard. Kick goes live when the stream arrives.
          - **Facebook** — In Live Producer, choose Streaming software and copy a persistent stream key. Otherwise the key changes after every stream. Start the broadcast in Live Producer once the stream arrives.
        screen: settings-live-streaming-destination
        pins:
          - target: platform
            text: "**Platform**."
          - target: stream-key
            text: "The stream key. It’s kept on this phone only, and sent only to the server it’s for."
          - target: save
            text: "**Save destination**."
        note: "`rtmp://` sends your stream key unencrypted. Use `rtmps://` if your server offers it."
  - id: choices
    title: "Check who can watch, the quality and the sound"
    body: |
      - **Who can watch** (signed in to YouTube): **Public**, **Unlisted** or **Private**. It starts at **Unlisted**. With a YouTube stream key, choose it in YouTube Studio. Anyone watching sees where you drive. Anyone on X, Twitch or Kick can watch. Choose who can watch in Live Producer before you go live there.
      - **Title and description** (signed in to YouTube): what each broadcast is called, with chips for the date, the car and more.
      - **Quality**: 720p or 1080p, with about how much mobile data an hour each uses.
      - **Sound**: off unless you choose your comma’s microphone or this phone’s. Everyone in the car is heard, passengers too. It goes only into your stream and your live copies, never to CommaView.
      - **Mute mic during calls** is on by default. It can miss calls and only detects them on this device. Music alone won’t mute the mic.

      **Before you go live** sums it all up: data use, the driver camera and when the stream stops.
    screen: settings-live-streaming
    pins:
      - target: sound-row
        text: "**Sound**."
  - id: go
    title: "Tap Go live in Live View"
    body: |
      Open [Live View](/guides/live-view#step-open) and tap **Go live**. It says **Starting…**, then shows how long you’ve been live. Start it before you set off, then leave it alone.

      Check the mic icon beside the timer. Tap the timer to open the controls. Tap **Mute** before a private conversation or a call on another device. This also silences a simultaneous live copy. If a call muted the mic, wait until it ends, then tap **Unmute** to share sound again. On small screens, look in [More](/guides/live-view#step-controls).
    warn: "The stream shows the driver camera whenever **Driver cam** is on, and **Driver cam** then says **Live**. Turn **Driver cam** off to keep the driver camera out of the stream."
    screen: phone-live-view-go-live
  - id: share
    title: "Share the watch link"
    body: |
      In **Details**, the stream’s row says **Streaming** and how long, with the rate it sends, the data used and the network. Signed in to YouTube, **Share watch link** under it shares your broadcast’s `youtu.be` link.
  - id: stop
    title: "Stop the stream once you’ve parked"
    body: |
      Tap the timer, choose **Stop live stream** and confirm. The stream also stops when you leave Live View, and by itself a minute after its video does. On Android it keeps going when you switch apps or lock the phone, and its notification has **Stop**. On iPhone and iPad, turn on **Keep running with the screen off** in Settings › Live streaming first: CommaView then uses the phone’s location while you stream, so it keeps running with the screen off or another app in front.
check: "Live View’s **Go live** shows a running timer in the live colours, Details says **Streaming**, and your broadcast plays on YouTube, X, Twitch, Kick, Facebook or your server."
fixes:
  - q: "There’s no Go live in Live View"
    a: "Live streaming isn’t set up yet: Details says **Set up live streaming in Settings to go live from here**. Or it’s in **More**, where the controls don’t all fit. [Show hidden controls](/guides/live-view#step-controls)"
  - q: "“Add your stream key in Settings › Live streaming”"
    a: "Go live has nowhere to stream to. Sign in with YouTube, or add a stream key, in **Settings › Live streaming**."
  - q: "The YouTube broadcast doesn’t start with a stream key"
    a: "With a stream key, start each broadcast with Go live in YouTube Studio, or turn on Auto-start there. Signed in with YouTube, it starts by itself."
  - q: "My broadcast hasn’t started on X or Facebook"
    a: "Start each broadcast in Media Studio Producer once Go live is streaming. Go live in Facebook’s Live Producer once the stream arrives there."
  - q: "“That key has a space in it”"
    a: "Copy the key again from your streaming service and paste it."
  - q: "No sound"
    a: "Leave Browser View running. Stop any silent recording or stream, select a mic and start again."
  - q: "The stream stops by itself"
    a: "If the upload drops, watch for a retry. A minute without camera video ends the stream. An unexpected stop leaves a warning on screen."
  - q: "Did my YouTube broadcast end after a crash?"
    a: "With YouTube sign-in, CommaView waits for YouTube to confirm the broadcast after starting or reconnecting. Auto-stop is off. After a crash, end any active broadcast in YouTube Studio. Stream keys use your own settings."
related: [live-view, browser-view, live-copy]
blogPost: commaview-0-0-165-go-live-send-to-commaview
---

## Keep a copy of each stream

[Save automatic MP4 copies at stream quality](/guides/live-copy#while-youre-live)

## What’s in the stream, and what isn’t

- **In it:** the road and the onroad screen drawn over it, and the driver camera while **Driver cam** is on.
- **Not in it:** Live View’s controls, Details and messages. Navigation’s map only with **Map in the stream** on, where Settings offers it, and only the map in CommaView’s corner. [The map in Live View](/guides/navigation#the-map-in-live-view)
- Record and Go live are independent: you can record and stream a drive at once.

## Safety

Set up and start Go live parked, then leave it alone. Don’t operate CommaView while driving: keep your eyes on the road and your hands on the wheel, as openpilot asks. Anyone watching sees where you drive.
