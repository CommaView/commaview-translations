---
title: "Navigate with CommaView"
description: "Route on your own Stadia Maps or Mapbox key, follow the next turn, spoken prompts and lane chevrons in Live View, and send the place to your comma’s own navigation."
topic: navigation
order: 1
kind: walkthrough
lede: "**Navigation** guides you to a place in Live View. Search for it on Home with **Where to?**, or share it from Google Maps or Apple Maps, pick a route and tap **Start**. Then follow the next turn, the spoken prompts in your language, and the chevrons CommaView paints in your lane, with the map beside the video or in its corner. Routes come from Stadia Maps, or Mapbox with live traffic, on your own key, sealed on your phone. **Send to comma** hands the place to your fork’s own navigation. Guidance is display only and never controls the car."
appVersion: "0.0.167"
parked: true
updated: 2026-12-13
needs:
  - title: "Signed in"
    text: "CommaView 0.0.167 or later, signed in with your beta account. Navigation isn’t offered signed out."
  - title: "A Stadia Maps key or a Mapbox token"
    text: "From your own Stadia Maps or Mapbox account. Routes are asked for under your account and its terms. Mapbox’s free tier covers about 100,000 routes a month."
  - title: "Vehicle location on"
    text: "Guidance follows your comma’s GPS. Turn on **Vehicle location** for your comma on Home."
  - title: "Internet on your phone"
    text: "For searches and routes. They go over mobile data when the comma’s Wi‑Fi has no internet."
howItWorks:
  - title: "Where to?"
    text: "Standard search uses Photon near your comma. With **Mapbox navigation** on, searches go to Mapbox Search Box."
    edge: "your key"
  - title: "Stadia Maps or Mapbox"
    text: "Plans the routes, asked by your phone with your key: Mapbox’s with live traffic. Nothing goes through CommaView."
  - title: "Live View"
    text: "Guides you from your comma’s position: the next turn, chevrons in your lane, the map and spoken prompts."
steps:
  - id: open
    title: "Open Maps & navigation"
    body: |
      Tap **Settings**, then **Maps & navigation**. Signed in, it’s the row where Offline maps used to be.
    screen: support-settings
    pins:
      - target: maps-row
        text: "**Maps & navigation**."
  - id: get-key
    title: "Choose Stadia Maps or Mapbox, and get a key"
    body: |
      Use your own Stadia Maps key or Mapbox token. If you see **Mapbox navigation**, start there for Mapbox. Otherwise choose **Mapbox** under **Routes from**.
    tabs:
      - label: "Stadia Maps"
        body: |
          Under **Your Stadia Maps key**, **API key** says **Not added**. Tap **Get a key from Stadia Maps**: it opens Stadia’s sign-up in your browser. Sign up, then copy your API key from your Stadia Maps dashboard.
        screen: settings-maps-navigation
        pins:
          - target: own-key-panel
            text: "**Your Stadia Maps key**: “Routes need your own Stadia Maps key…”"
          - target: get-key
            text: "**Get a key from Stadia Maps** opens Stadia’s sign-up."
          - target: add-key
            text: "**Add**, once you’ve copied your key."
        note: "Stadia’s site isn’t pictured: it’s theirs. Its dashboard shows your key’s use, plan and limits."
      - label: "Mapbox"
        body: |
          Copy a public token from account.mapbox.com. A **Public token (pk.)** is for routes here, and for openpilot’s and carrot’s navigation on your comma. Only StarPilot’s navigation on your comma needs the optional **Secret token (sk.)**. Its scopes must include Directions.
        screen: settings-maps-navigation-mapbox
        pins:
          - target: get-token
            text: "**Get a Mapbox token**"
        note: "**Your Mapbox account** opens account.mapbox.com, for tokens, usage and billing."
  - id: add-key
    title: "Paste it, then Check and save"
    body: |
      Back in CommaView, tap **Add**. Tap **Paste** to put your key in the field, then **Check and save**. CommaView asks for one short route between two fixed points, nothing of yours, to check the key. Once it’s taken, it shows masked, such as **•••• e1f0**.
    tabs:
      - label: "Stadia Maps"
        body: |
          **Checking with Stadia Maps…**, then **API key** shows your key masked.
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
          Tap **Add** beside **Mapbox navigation** when available. In the **Routes from** layout, tap **Add** beside **Mapbox tokens** or **Public token (pk.)**. Use **Paste** for the public token, then tap **Check and save**. Enabling Mapbox sends searches, nearby location, routes and map requests to Mapbox on your account. If you agree and see the switch, turn on **Mapbox navigation** after saving.
        screen: mapbox-token-dialog
        pins:
          - target: token-field
            text: "**Public token (pk.)**"
          - target: paste
            text: "**Paste**"
          - target: check-and-save
            text: "**Check and save**"
    note: "Your keys are never in a support bundle or a crash report, and never go to CommaView."
  - id: where-to
    title: "Tap Where to? on Home"
    body: |
      Parked, tap **Where to?** on Home, under your comma’s card. Type a place or an address, or tap the microphone to say it, in the app’s language: “take me to work” works, and so does “bring mich zur Arbeit”. Once you’ve saved them, **Home** and **Work** are one tap away on the card.

      Found it in Google Maps or Apple Maps already? Share it and choose **Navigate with CommaView** (**CommaView** on iPhone and iPad): its route preview opens on Home.
    screen: home-where-to
    clip: navigation-search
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

      Turn on **Mapbox navigation** to see matches on the map and filter by **Open now**. Only your search words are saved. Choose a match each time. These results cannot be sent to your comma.
    screen: navigation-search
    pins:
      - target: search-field
        text: "**Search places or addresses**."
      - target: first-result
        text: "A result, with its address and distance from your comma."
    note: "Typing is off while the car moves: “Typing is off while the car moves. Use voice or a saved place.”"
  - id: start
    title: "Choose a route and tap Start"
    body: |
      The route preview shows the route on a map, the time, the distance and when you’d arrive. Each route has a chip: **Fastest**, **Route 2** and so on. Tap **Start**: guidance begins and Live View opens.

      For standard search results, **Save as Home** and **Save as Work** keep the place for one tap on Home. For Mapbox matches, these buttons save only the search words. Choose a match again next time.
    screen: navigation-route-preview
    pins:
      - target: routes
        text: "The routes: **Fastest**, **Route 2**…"
      - target: start
        text: "**Start**."
      - target: save-home
        text: "**Save as Home**, and **Save as Work** beside it."
  - id: follow
    title: "Follow it in Live View"
    body: |
      The arrow, distance and street for the next turn appear at the top of the map. At the bottom you’ll see your arrival time, time left and distance left, beside the round speaker and **End trip** buttons. Small panels fit the turn on one line and omit the remaining distance. A spoken prompt comes about 20 seconds before each turn, another just before it, and one as you arrive, in the app’s language and your distance units.

      Tap the standard map panel to see the whole blue route. A pin marks the destination when it’s in view. Tap **Recenter** to follow the outlined blue car again, or wait ten seconds.

      On the Mapbox panel, amber stretches mark slower traffic. Tap the delay chip to see traffic details and the latest estimate. Without traffic data, you can’t tell whether the road is clear.

      Near your destination, tap **Parking** or **Charging** to see numbered places on a map. Each search can use up to seven requests on your Mapbox account. Compare the drive time to each place and the walking distance from there to your original destination. Straight-line distances are labeled separately. Check availability and connector compatibility yourself.

      Select a place and confirm **Route to …** to change where the app guides you. **After parking** shows your original destination. Tap **Undo** during guidance to return to it. The app neither saves the temporary place nor sends it to your comma.

      In CommaView’s own onroad screen, the route is drawn into the road itself: chevrons painted in your lane, and across the turn’s exit, with an optional map in the video’s corner.

      Miss a turn and a new route comes within seconds. The trip ends by itself once you’ve arrived and switched off.
    tabs:
      - label: "CommaView’s screen"
        body: |
          With **Onroad screen** set to CommaView’s own, the chevrons show the way in your lane and across the exit, and with **Live View map** set to **In the corner**, the map sits in the video’s corner, so the road stays full width.
        screen: car-live-view-navigation-corner
        pins:
          - target: chevrons
            text: "Chevrons in your lane, and across the turn’s exit."
          - target: map-corner
            text: "The map, blended into the video’s corner."
          - target: turn-card
            text: "The turn card."
      - label: "Phone"
        body: |
          In portrait, the map sits below the video with the next turn over the map.
        screen: phone-live-view-navigation
        pins:
          - target: turn-card
            text: "The next turn."
          - target: end
            text: "**End trip**"
          - target: mute
            text: "**Mute guidance voice**."
          - target: map-button
            text: "**Map** hides the map for the trip, and brings it back."
      - label: "Car screen"
        body: |
          Where there’s room, the car screen shows the map in its own panel beside the video, with the next turn over the map. Where there isn’t, CommaView’s screen blends the map into the video’s corner. Drag the divider to change the panel’s width.
        screen: car-live-view-navigation
        pins:
          - target: turn-card
            text: "The next turn."
          - target: divider
            text: "The divider, to change the map’s width."
          - target: map-button
            text: "**Map**."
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
check: "In **Maps & navigation**, your key shows masked, and the route preview says **Routing by Stadia Maps** or **Routing by Mapbox**, then **Guidance is display only and never controls the car.**"
fixes:
  - q: "“Add your own Stadia Maps or Mapbox key to get routes: Settings › Maps & navigation.”"
    a: "No key is kept yet. Tap **Add your key** in the route preview, or follow [steps 2 and 3](#step-get-key). Where to?, search and places work without one."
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
    a: "Connect this phone to the same network as your comma, then tap **Try again**."
  - q: "“openpilot’s navigation (alpha) is off on your comma.”"
    a: "Tap **Turn on navigation (alpha)**, parked. On release builds that turn it off each time they start, it can’t be kept on yet."
related: [live-view, car-screens, overlays]
---

## The map in Live View

**Settings › Maps & navigation › Live View map** chooses where it goes:

- **Layout**: **Automatic** (beside the video where there’s room, else in the corner), **Beside the video**, or **In the corner**. The comma 3X, comma four, StarPilot and Surround screens always show the map beside the video.
- **Width beside the video** is set by dragging the divider in Live View. **Reset** puts it back.
- **In the corner**, in CommaView’s own onroad screen, blends the map into the video’s corner, beside the chevrons in your lane.
- **Map theme**: **Same as the app** (the default: light maps while CommaView is light, dark while it’s dark), **Auto** (light from sunrise to sunset where your comma is), **Same as the phone**, **Light** or **Dark**. It applies to every map: Live View’s, Home’s location card, Vehicle location and the route preview.

## Spoken guidance and your places

- **Spoken guidance** turns the prompts off and on. The speaker beside the map, **Mute guidance voice**, is the same setting.
- **In your language**: the turn instructions and voice follow the app’s language, in German, Spanish, French, Japanese, Korean, Portuguese, Turkish, Ukrainian or Simplified Chinese. The route services have no Thai or Traditional Chinese yet, so guidance there stays in English. A phone without a text-to-speech voice for the language speaks with its English one; the page says how to add one.
- **Your places**: **Home** and **Work**, and **Recent places**, kept on this phone. **Clear** takes the recent ones off.

## A place from another app

In Google Maps or Apple Maps, share a place and choose **Navigate with CommaView** (**CommaView** on iPhone and iPad). Its route preview opens on Home, on your comma’s card; an address without a position opens Search with it typed in. Short links (maps.app.goo.gl) are followed to the place first.

## Mapbox

**Mapbox navigation** plans routes with live traffic on your own Mapbox account. Your phone stores the tokens encrypted. Only **Send your Mapbox key** copies a token to your comma. CommaView never receives it. Their use counts against your Mapbox account, under Mapbox’s terms. **Clear** deletes both tokens from your phone. A token you sent to your comma stays there until you clear it from the comma.

## Privacy

Your Stadia Maps key and Mapbox tokens are kept on this phone, sealed, and are never logged or put in a support bundle. Routes go from your phone to Stadia Maps or Mapbox with them; nothing goes to CommaView’s account service. Standard search uses Photon near your comma. With **Mapbox navigation** on, searches go to Mapbox Search Box. Mapbox receives your search words and nearby location for Search Box, plus map requests. For **Parking** and **Charging** it receives the category and original destination coordinates. Driving directions use your current position and each proposed place. Walking directions use that place and original destination. Clearing a key or signing out removes it from the phone. Clear any token you sent to your comma separately on that device.

## Safety

Set up a trip parked, and let the next turn and the voice guide you. Guidance on your phone doesn’t steer or brake. If you send a destination to your comma, your fork may slow for turns. Don’t operate CommaView while driving: keep your eyes on the road and your hands on the wheel, as openpilot asks.
