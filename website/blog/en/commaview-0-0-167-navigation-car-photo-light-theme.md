---
title: "CommaView 0.0.167: navigation for every member, your car's photo and a light theme"
description: "CommaView 0.0.167 opens navigation to every member, with Send to comma and places shared from maps apps, keeps your car's photo on the comma, and adds a light theme."
date: 2026-11-28
slug: commaview-0-0-167-navigation-car-photo-light-theme
tags:
  - navigation
  - light theme
  - languages
  - openpilot
heroLabel: "Release notes"
draft: false
---

CommaView 0.0.167 is out for everyone in the beta. **Navigation** is out of early access for every member, with **Send to comma** for forks that navigate on their own and places shared from Google Maps or Apple Maps. **Your car's photo** is kept on the comma for every paired phone, CommaView has a **light theme**, and Live View follows openpilot 0.11.3's new comma four screen and sunnypilot's newest.

It comes with runtime `v0.0.63-beta`. Update CommaView first, then the runtime from the app when it offers it, and reboot the comma when the app asks. It includes everything in 0.0.166.

## Navigation for every member

Navigation is no longer behind a flag: every signed-in member gets Where to?, search, the route preview and turn-by-turn guidance in Live View.

**Routes need your own Stadia Maps key**, added in Settings › Maps & navigation (**Get a key from Stadia Maps** opens their sign-up). CommaView no longer routes on a key of its own. Without yours, Where to?, search, places and Send to comma still work, and the route preview says to add one, with **Add your key**. Your key is sealed on your phone, left out of backups, and goes only to Stadia Maps.

- **A place shared from a maps app.** Share a place from Google Maps or Apple Maps to CommaView, and Home opens its route preview on the comma's card. An address without a position opens Search with it typed in, and short links are followed to the place first.
- **Send to comma.** Under the route preview's Start, where your comma's fork has navigation of its own that takes a destination: StarPilot, carrotpilot, and openpilot's navigation (alpha). It asks first, naming what the fork does to driving with a route with its settings now (StarPilot can slow for turns; carrotpilot can turn by itself), then sends the place, and the fork plans its own route. Where openpilot's navigation (alpha) is off, **Turn on navigation (alpha)** turns it on; where the fork has nothing to route with, **Send your Mapbox key** puts your own key where it reads one. Ending the trip clears the comma's destination.
- **Send every trip to this comma.** A switch under Send to comma, for each comma: once you agree to what the fork does to driving, every trip you start is sent to it and cleared when it ends. If the fork's settings later do more to driving, sending pauses until you agree again.
- **Guidance in your language.** The turn card and the voice speak German, Spanish, French, Japanese, Korean, Portuguese, Turkish, Ukrainian or Simplified Chinese, in your distance units. The route services have no Thai or Traditional Chinese, so guidance there stays in English, and Settings › Maps & navigation says so. Where to? by voice listens in the app's language.
- **One Map theme for every map.** Settings › Maps & navigation › Map theme now sets every map the app draws. Its new choice, **Same as the app**, is where it starts.

Sending a destination to the comma needs runtime `v0.0.63-beta`. Send to comma hasn't been driven on every fork it supports; tell us how it does on yours.

## Your car's photo

In Device settings, the pencil on the car's picture chooses a photo of your own car. It's saved on the comma, so every phone paired with it shows the same picture, and each phone keeps a copy for when the comma is away. **Use CommaView's picture** goes back to ours.

- Changing it needs the comma connected and runtime `v0.0.63-beta`. Away from the comma, the pencil says so.
- A landscape photo from the side or front three-quarters, with the whole car in frame, fits the card best. The menu says so.
- The photo is saved without its location or other camera details. The comma knows it by a hash of the car, so your VIN never reaches it. It keeps photos for up to 8 cars, and refuses a new one while it's short of space for drives.
- Forgetting a comma on a phone deletes that phone's copy.

## A light theme

Settings › Display › **Theme**: **Auto**, the default, is light from sunrise to sunset where your comma is and dark at night. **Same as the phone**, **Light** and **Dark** do what they say. What's drawn over video and maps stays dark in either theme.

## openpilot 0.11.3 and sunnypilot 2026.003

- **openpilot 0.11.3 on the comma four.** openpilot 0.11.3 redesigned the comma four's screen: a black side panel on the left with the driver icon, the longitudinal indicator and the wheel, the camera to its right. Live View now follows the version your comma runs, so a comma on 0.11.3 shows the new look and earlier versions keep the old one.
- **sunnypilot 2026.003.** On sunnypilot's newest version, built on openpilot 0.11.3, the comma 3X has no experimental mode button, as sunnypilot's own screen no longer does. sunnypilot's earlier releases and the forks on its earlier screen look as before.

Neither has been driven with CommaView yet. The runtime builds and checks against openpilot 0.11.3's new layout.

## Also in 0.0.167

- **Keep the status bar.** Settings › Display › Keep the status bar shows the phone's clock above Live View instead of using the whole screen.
- **The runtime update first.** When your comma has a runtime update, its card on Home comes before Where to?.
- **New features without Refresh access.** The app picks up what's turned on for your account by itself, the first time it opens after an update and at most every 10 minutes after.
- **Pairing from the comma's screen.** On a comma running CommaView's fork of sunnypilot, Settings › CommaView on the comma shows a one-time code: scan it in CommaView, or type it with the comma's address. It works once, for 10 minutes. With runtime `v0.0.63-beta`, CommaView's sunnypilot fork installs as sunnypilot.
- **Numbers as your language writes them**: "1,2 GB" and "1,2 km" in German, French, Spanish, Portuguese, Turkish and Ukrainian. Fewer English words are left, and the translations read better.
- **Car pictures** for 16 newer cars, and two redrawn.
- **Overlay packs** can draw the gear, use fonts of their own, follow the app's theme and draw the path's curve. The pack studio works on a phone.

## Early access

Routes from your own Mapbox account (with live traffic), Go live to X, Twitch, Kick and Facebook, Video only for FrogPilot and KisaPilot, Fork settings, making overlay packs and Surround stay behind feature flags, for a limited group of testers. If you'd like to help test them, reach out on our [Discord](https://discord.gg/UuMhz9K8ft) and be ready to tell us how they do on your drives.

## How to update

CommaView is in an invite-only beta. If you're in, the app offers 0.0.167 by itself. Update CommaView, then your comma's runtime from the app, and reboot the comma when it asks.

## Further reading

- [Navigation](/guides/navigation)
- [Which openpilot forks work with CommaView](/forks)
- [What's new](/whats-new) in every release

CommaView is unofficial and not affiliated with comma.ai, sunnypilot, StarPilot, carrotpilot or the other forks named. It is beta software and not a safety system: never let it distract you from driving.
