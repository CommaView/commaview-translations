---
title: "Navigate with CommaView"
description: "Route on your own Stadia Maps or Mapbox key, follow the next turn, spoken prompts and lane chevrons in Live View, and send the place to your comma’s own navigation."
topic: navigation
order: 1
kind: walkthrough
lede: "While parked, find a destination on Home and start guidance in Live View. Your phone shows the next turn and speaks directions. It never controls the car. Sending a place to your comma is a separate choice that can affect how your fork drives."
parked: true
updated: 2026-12-26
needs:
  - title: "Signed in"
    text: "CommaView 0.0.167 or later, signed in with your beta account. Navigation isn’t offered signed out."
  - title: "A Stadia Maps key or a Mapbox token"
    text: "From your own Stadia Maps or Mapbox account. Routes are asked for under your account and its terms."
  - title: "Vehicle location on"
    text: "Guidance follows your comma’s GPS. Turn on **Vehicle location** for your comma on Home."
  - title: "Internet on your phone"
    text: "For searches and routes. They go over mobile data when the comma’s Wi‑Fi has no internet."
howItWorks:
  - title: "Where to?"
    text: "**Open maps** → Photon · Mapbox → Mapbox Search Box"
    edge: "your key"
  - title: "Stadia Maps or Mapbox"
    text: "Plans the routes, asked by your phone with your key: Mapbox’s with live traffic. Nothing goes through CommaView."
  - title: "Live View"
    text: "Guides you from your comma’s position: the next turn, chevrons in your lane, the map and spoken prompts."
steps:
  - id: open
    title: "Open Maps & navigation"
    body: |
      Tap **Settings**, then **Maps & navigation**. Pause the sample drive to compare map layouts. This only affects the preview.
    screen: support-settings
    pins:
      - target: maps-row
        text: "**Maps & navigation**."
  - id: get-key
    title: "Choose Stadia Maps or Mapbox, and get a key"
    body: |
      Choose **Open maps** for Stadia. If your account and device support Mapbox, **Map provider** lets you switch maps, search and directions together.
    tabs:
      - label: "Stadia Maps"
        body: |
          Under **Your Stadia Maps key**, **API key** says **Not added**. Tap **Get a key from Stadia Maps**: it opens Stadia’s sign-up in your browser. Sign up, then copy your API key from your Stadia Maps dashboard.
      - label: "Mapbox"
        body: |
          Copy a public token from account.mapbox.com. A **Public token (pk.)** is for routes here, and for openpilot’s and carrot’s navigation on your comma. Only StarPilot’s navigation on your comma needs the optional **Secret token (sk.)**. Its scopes must include Directions.
        note: "**Your Mapbox account** opens account.mapbox.com, for tokens, usage and billing."
  - id: add-key
    title: "Paste it, then Check and save"
    body: |
      For Stadia, tap **Add**. Selecting **Mapbox** opens its token field if needed. Use **Paste**, then **Check and save**. Check that only the last few characters of your saved key are visible.
    tabs:
      - label: "Stadia Maps"
        body: |
          Under **Your Stadia Maps key**, wait for **API key** to show a masked value. Check your plan before enabling **Traffic-aware routing**. Each route and reroute uses extra credits.
        screen: stadia-key-dialog
        clip: stadia-key
        pins:
          - target: key-field
            text: "**Your Stadia Maps API key**, masked."
          - target: paste
            text: "**Paste** from the clipboard."
          - target: check-and-save
            text: "**Check and save**."
      - label: "Mapbox"
        body: |
          Enter your **Public token (pk.)**. Confirm **Use Mapbox** only if you agree to send searches, nearby location, routes and map requests to Mapbox. **Automatic traffic updates** uses a Directions request every five minutes on eligible trips. Turn it off to skip those checks. New routes and reroutes still use traffic.
  - id: where-to
    title: "Tap Where to? on Home"
    body: |
      Parked, tap **Where to?** on Home, under your comma’s card. Type a place or an address, or tap the microphone to say it, in the app’s language: “take me to work” works, and so does “bring mich zur Arbeit”. Once you’ve saved them, **Home** and **Work** are one tap away on the card.

      In Google Maps or Apple Maps, share a place and choose **Navigate with CommaView** (**CommaView** on iPhone and iPad). Its route preview opens on Home, on your comma’s card; an address without a position opens Search with it typed in. Short links (maps.app.goo.gl) are followed to the place first.
    screen: home-where-to
    pins:
      - target: search
        text: "**Where to?** opens the search."
      - target: voice
        text: "**Where to? by voice**."
      - target: home-chip
        text: "**Home**, once you’ve saved it."
  - id: pick
    title: "Pick the place"
    body: |
      Results are near your comma, each with its address and distance, then your saved and recent places. Tap the one you want.

      Use **Expand map** to check the pin against the address. With Mapbox you can filter results by **Open now**.
    note: "Typing is off while the car moves: “Typing is off while the car moves. Use voice or a saved place.”"
  - id: start
    title: "Choose a route and tap Start"
    body: |
      Compare travel times and select a route. To keep a copy of the map, tap **Save maps for this trip** and review the sections in **Offline maps**. Tap **Start** to open Live View.

      For standard search results, **Save as Home** and **Save as Work** keep the place for one tap on Home. For Mapbox matches, these buttons save only the search words. Choose a match again next time.
  - id: follow
    title: "Follow it in Live View"
    body: |
      Check the next turn and arrival time. Tap the speaker to mute or restore spoken guidance. Your choice applies to future trips. If you tap **End** by mistake, choose **Resume** within eight seconds of seeing **Trip ended**.

      Tap the standard map panel to see the whole blue route. A pin marks the destination when it’s in view. Tap **Recenter** to follow the outlined blue car again, or wait ten seconds.

      With Mapbox, amber marks slower traffic. With a fresh position and no pending stop, look for **Alternate routes** before you approach your destination. Preview a route and tap **Use this route**, or close the preview to stay on your current route.

      For a detour, tap **Add stop**, compare the extra driving time and confirm the stop. Use **Manage stop** to replace or remove it.

      Near your destination, tap **Parking** or **Charging** to see numbered places on a map. Each search can use up to seven requests on your Mapbox account. Compare the drive time to each place and the walking distance from there to your original destination. Straight-line distances are labeled separately. Check availability and connector compatibility yourself.

      Select a place and confirm **Route to …** to change where the app guides you. **After parking** shows your original destination. Tap **Undo** during guidance to return to it. The app neither saves the temporary place nor sends it to your comma.
    tabs:
      - label: "CommaView’s screen"
        body: |
          With **Onroad screen** set to CommaView’s own, the chevrons show the way in your lane and across the exit, and with **Live View map** set to **In the corner**, the map sits in the video’s corner, so the road stays full width.
      - label: "Phone"
        body: |
          In portrait, the map sits below the video with the next turn over the map.
      - label: "Car screen"
        body: |
          Drag the divider to resize the map. In the corner, guidance can replace the driver camera. Turn it back on explicitly when sharing.
    warn: "Set the trip up parked. Don’t tap through CommaView while you drive: the next turn and the voice are there so you don’t have to, and openpilot’s and your car’s own alerts come first."
  - id: send
    title: "Send the place to your comma, if your fork takes one"
    body: |
      Under **Start**, the route preview has **Send to comma** for forks whose own navigation takes a destination: StarPilot, carrotpilot, and openpilot’s navigation (alpha), with sunnypilot’s from it. Other forks don’t show it. Temporary Mapbox matches cannot be sent, even automatically.

      Tap it. CommaView asks first and says what the fork does to driving with its settings now, such as slowing down for turns. Tap **Send**: “Sent to your comma. StarPilot plans its own route there.” The fork routes with its own service, so its route may differ from CommaView’s. **Clear from comma** takes it off again, and ending the trip clears it too.

      Where the fork has nothing to route with yet, **Send your Mapbox key** puts your own Mapbox token on the comma, where the fork reads one: the secret token (sk.) for StarPilot, the public one (pk.) for openpilot’s and carrot’s navigation. It stays on the comma until you clear it. Where openpilot’s navigation (alpha) is off, **Turn on navigation (alpha)** turns it on.
    screen: send-to-comma-dialog
    pins:
      - target: send
        text: "**Send**."
    note: "**Send every trip to this comma**, under Send to comma, sends eligible destinations when you tap Start. It pauses by itself if the fork’s driving settings change, until you agree again."
check: "After **Start**, Live View shows the next turn. If you’re waiting for GPS, check **Vehicle location** on Home."
fixes:
  - q: "Add your Stadia Maps key to search for destinations with Open maps."
    a: "[Choose Stadia Maps or Mapbox, and get a key](#step-get-key). Mapbox · Add your public Mapbox token (pk.) to search for destinations."
  - q: "“Stadia Maps didn’t accept this key (401). Check that it’s copied whole from your dashboard.”"
    a: "Copy the key again from your Stadia Maps dashboard, whole, and paste it once more."
  - q: "“That isn’t a Stadia Maps key.”"
    a: "What you pasted isn’t shaped like an API key, so nothing was sent. Copy the API key from your Stadia Maps dashboard: letters, digits and hyphens."
  - q: "“Stadia Maps refused this key (403): its plan may not include routing.”"
    a: "Check your plan in your Stadia Maps dashboard."
  - q: "“Your Stadia Maps key is over its limit (429)”"
    a: "Its credits for this month are used up, or it asked too often just now. Check it in your Stadia Maps dashboard. The app doesn’t ask with it again for five minutes."
  - q: "“Couldn’t reach Stadia Maps to check the key. Check this phone’s internet connection and try again.”"
    a: "Your phone has no internet just now. Try again with mobile data or a Wi‑Fi that reaches the internet."
  - q: "“Mapbox didn’t accept this key (401). Check that it’s copied whole from your Mapbox account, and that its scopes include Directions.”"
    a: "Copy the token again from account.mapbox.com, whole, and check that its scopes include Directions."
  - q: "“That isn’t a Mapbox access token.”"
    a: "Mapbox tokens start with pk. (public) or sk. (secret). Copy one from your Mapbox account."
  - q: "“Your Mapbox key is over its limit (429)”"
    a: "It asked too often, or the account’s usage is used up. Check it at account.mapbox.com."
  - q: "“StarPilot needs a secret Mapbox token (sk.).”"
    a: "In Settings › Maps & navigation, tap **Change** beside **Mapbox tokens**. Add the token under **Secret token (sk.), optional**, tap **Check and save** and try **Send your Mapbox key** again."
  - q: "“Your Mapbox key is on your comma. Reboot the comma to use it.”"
    a: "The fork reads the key when it starts. Reboot the comma, parked, then send the place again."
  - q: "There’s no **Where to?** on Home"
    a: "Navigation is for signed-in members from CommaView 0.0.167. Signed out, or with a pass that doesn’t check out, it isn’t offered. It’s off in mainland China."
  - q: "The map says “Vehicle location is off”"
    a: "Guidance needs your comma’s position. Turn on **Vehicle location** for this comma on Home."
  - q: "The map says “Waiting for GPS”"
    a: "Guidance starts with your comma’s first fix. Give it a moment under open sky."
  - q: "“That’s too far for one trip”"
    a: "Navigation plans routes to places up to 1,500 km (930 miles) away. Choose a stop on the way, then carry on from there."
  - q: "**Send to comma** isn’t there"
    a: "It shows only in the route preview, and only for a fork whose navigation takes a destination: StarPilot, carrotpilot, or openpilot’s or sunnypilot’s navigation (alpha). Temporary Mapbox matches cannot be sent, even automatically."
  - q: "“Can’t reach your comma to send it this trip.”"
    a: "Connect this phone to the same network as your comma, then tap **Try again**. [Put the phone and the comma on one network](/guides/connect-in-the-car#step-network)"
  - q: "“openpilot’s navigation (alpha) is off on your comma.”"
    a: "Tap **Turn on navigation (alpha)**, parked. On release builds that turn it off each time they start, it can’t be kept on yet."
related: [live-view, car-screens, overlays]
---

## The map in Live View

**Settings › Maps & navigation › Live View map** chooses where it goes:

- Choose **Automatic**, **Beside the video** or **Below the video**. Short windows move the map to the side. Drag the divider to change the height or width. **Reset** restores both.
- For **In the corner**, [choose the CommaView onroad screen](/guides/overlays#step-display). Below **Layout**, open **Corner map size** and choose **Compact**, **Adaptive** or **Expanded**. Adaptive enlarges the map near turns. Where space permits, the turn appears beside the speed display.
- Tap ⓘ on the corner map to see the sources. If there’s no room for the button, open **Details** → **Map credits**.
- **Map theme**: **Same as the app** (the default: light maps while CommaView is light, dark while it’s dark), **Auto** (light from sunrise to sunset where your comma is), **Same as the phone**, **Light** or **Dark**. It applies to every map: Live View’s, Home’s location card, Vehicle location and the route preview.

## Spoken guidance and your places

- **In your language**: the turn instructions and voice follow the app’s language, in German, Spanish, French, Japanese, Korean, Portuguese, Turkish, Ukrainian or Simplified Chinese. The route services have no Thai or Traditional Chinese yet, so guidance there stays in English. A phone without a text-to-speech voice for the language speaks with its English one; the page says how to add one.
- **Your places**: **Home** and **Work**, and **Recent places**, kept on this phone. **Clear** takes the recent ones off.

## Downloads

On supported devices, open **Offline maps** and tap **Add map**. Switch back to the provider that saved an area to see it offline. Saved Open maps work without a key. Search, directions and rerouting still need internet.

- For **Open maps**, search for a region or use **Select on map**. Choose **Overview** for main roads or **Street detail** for local roads. Check free space against the estimate.
- For **Mapbox**, search or start near your vehicle and drag the area into the frame. Your public token and offline limits apply. If Mapbox refuses the area, shrink it or delete a saved Mapbox region. File size alone can’t predict acceptance.
- In **Offline maps**, pause, resume or delete downloads. Reopen the app if a background transfer stalls. Choose **Update map** from a saved area’s menu to keep using the previous map during the update. Download **Offline speed limits** separately.
- **Automatic maps** → **Near your vehicle** / **Along the active route**. During this session, Live View uses vehicle location to download up to six areas. New areas replace only automatic maps.
- **Download preferences** defaults to Wi-Fi. To allow mobile data, select **Wi-Fi or mobile data** and confirm **Allow mobile** for automatic maps. Review usage and the monthly limit shared by both providers. It resets on the first of the month. In-flight data can exceed the limit, then downloads continue on Wi-Fi. Manual downloads and other traffic fall outside this limit.

## Privacy

Your Stadia Maps key and Mapbox tokens are kept on this phone, sealed, and are never logged or put in a support bundle. Routes go from your phone to Stadia Maps or Mapbox with them; nothing goes to CommaView’s account service. Standard search uses Photon near your comma. With **Mapbox** on, searches go to Mapbox Search Box. Mapbox receives your search words and nearby location for Search Box, plus map requests. For **Parking** and **Charging** it receives the category and original destination coordinates. Driving directions use your current position and each proposed place. Walking directions use that place and original destination. Clearing a key or signing out removes it from the phone. Clear any token you sent to your comma separately on that device.

## Safety

Set up a trip parked, and let the next turn and the voice guide you. Guidance on your phone doesn’t steer or brake. If you send a destination to your comma, your fork may slow for turns. Don’t operate CommaView while driving: keep your eyes on the road and your hands on the wheel, as openpilot asks.
