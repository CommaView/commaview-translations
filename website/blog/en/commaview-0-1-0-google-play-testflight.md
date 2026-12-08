---
title: "CommaView 0.1.0: Google Play, TestFlight for iPhone and iPad, and your fork's settings"
description: "CommaView 0.1.0 moves members to Google Play and to TestFlight on iPhone and iPad, opens your fork's settings to everyone and fixes recordings that never processed."
date: 2026-12-06
slug: commaview-0-1-0-google-play-testflight
tags:
  - google play
  - fork settings
  - iphone
  - recordings
  - runtime
heroLabel: "Release notes"
draft: false
---

CommaView 0.1.0 is out for everyone in the beta. Members now get CommaView from **Google Play** on Android and from **TestFlight on iPhone and iPad**, and the stores keep it up to date. **Your fork's settings** are in Device settings for everyone, and change while the car is on, as your fork's own screen allows. It fixes **recordings that never processed** ("invalid source snapshot clock"), and its runtime waits for openpilot's video encoders to settle at boot.

It comes with runtime `v0.0.64-beta`. Update CommaView first, then the runtime from the app when it offers it, and reboot the comma when the app asks. It includes everything in 0.0.167 and in 0.0.168's alpha.

The version jumps from 0.0.168 to 0.1.0 with the move to the stores. From here, a patch (0.1.1, 0.1.2) is fixes, and the next minor version (0.2.0) brings new features.

## Google Play and TestFlight

Sign in at [my.commaview.com](https://my.commaview.com): **Get the app** shows your links to the stores, Google Play's test on Android and TestFlight on iPhone and iPad, with what to do for each. Our site no longer offers the app to download.

- **On Android**, Google Play installs CommaView and updates it. The app's update notice stays, and opens Google Play. Google Play invites testers by their Google account, so an account without a Google address gets **Add a Google account** first.
- **Already installed from our site?** Your app offers one last update from the site, which shows **CommaView is moving to Google Play**. It's the same app: Play updates it in place, and your commas, settings and recordings stay.
- **On iPhone and iPad**, TestFlight installs CommaView. It's the same app from one shared code, and it's newer than Android's: tell us what's missing or wrong on [Discord](https://discord.gg/UuMhz9K8ft) or from Report a problem.
- **Test on both.** A member on one platform can ask for the other from the account page.
- **Sign in** with Google, Apple or an email code on every platform. Sign in the same way on each phone: an Apple sign-in that hides your email, or an Apple ID whose email isn't your Google account's, makes a separate account.

The [privacy policy](/privacy) says what Google and Apple get to let you in.

## Your fork's settings

Your driving software's own settings are in Device settings, under its name: **sunnypilot settings**, **StarPilot settings** and so on. They started with testers and are now turned on for everyone. CommaView shows them as the fork describes them, and the comma checks every change.

- **While the car is on.** With runtime `v0.0.64-beta`, a setting no longer locks while the car is on: each follows the fork's own screen, marked "Only while the car is off" or "Only while openpilot is off" where the fork locks it, and the rest change at once.
- **Changes that wait.** A change the car can't take yet waits on the comma and is made once the car allows it, for example once you're parked. A card shows what's waiting, with Undo.
- **Changes that ask first.** A driving or privacy change opens a sheet that says what it does before you confirm.
- **Backups.** Back up your fork's settings and restore them, kept on your phone only.
- **Large screens.** On a tablet or a car's screen, the menu stays on the left beside the page you open.

Every fork CommaView lists has its settings sorted this way. Tell us on [Discord](https://discord.gg/UuMhz9K8ft) if one of yours behaves differently from the fork's own screen.

## Recordings that wouldn't process

A recording could stop at "Downloading" every time with "invalid source snapshot clock", most often one made on the first drive after the comma rebooted. The comma saved the car's details in it without a time, and the app refused the whole recording. CommaView now processes these recordings, the ones already on your comma included, and runtime `v0.0.64-beta` stops saving them that way.

## A sturdier runtime

- **Video after a boot.** On some boots, openpilot's video encoder fell behind a few seconds after starting and stopped for the rest of the boot, so Live View and openpilot's own recordings had no video until a reboot. It was seen most on the first boot after a runtime update. The runtime now waits, at boot, until the encoders run steadily (or openpilot is offroad, or 2 minutes pass) before it starts. We think this fixes it; if Live View is black after a boot, send a report from Settings › Support & diagnostics.
- **Sturdier services.** A stream port that can't be opened no longer crashes the video bridge, a telemetry connection that fails closes alone instead of taking every viewer with it, and log rotation no longer drops what's written while it rotates.
- **Removing the last phone.** When the comma's last phone can't be removed, CommaView is now told so, rather than showing it removed.
- **openpilot's newest staging.** openpilot's staging builds dropped Experimental mode's setting on purpose, so CommaView hides it there.

## Also in 0.1.0

- **Android 16.** The app targets Android 16, as Google Play requires.
- **Replay export.** A phone with no HEVC encoder exports in H.264, and a full phone says "Not enough free space".
- **Reports say which build sent them**, and from which system, so we can tell one TestFlight build from another.

## Early access

Routes from your own Mapbox account, Go live to X, Twitch, Kick and Facebook, Video only for FrogPilot and KisaPilot, making overlay packs and Surround stay behind feature flags, for a limited group of testers. If you'd like to help test them, reach out on our [Discord](https://discord.gg/UuMhz9K8ft) and be ready to tell us how they do on your drives.

## How to update

CommaView is in an invite-only beta. If you're in, sign in at [my.commaview.com](https://my.commaview.com) and follow **Get the app** for your phone; an app installed from our site offers its last update by itself and says where to go. Then update your comma's runtime from the app, and reboot the comma when it asks.

## Further reading

- [How CommaView releases work](/guides/releases)
- [Which openpilot forks work with CommaView](/forks)
- [What's new](/whats-new) in every release

CommaView is unofficial and not affiliated with comma.ai, Google, Apple or the forks named. It is beta software and not a safety system: never let it distract you from driving.

Google Play and the Google Play logo are trademarks of Google LLC. TestFlight, iPhone and iPad are trademarks of Apple Inc.
