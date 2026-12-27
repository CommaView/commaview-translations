---
title: "Update your comma’s runtime"
description: "Update the runtime from Home or Device settings. Keep the comma powered throughout."
topic: account
order: 1
kind: walkthrough
lede: "Update the runtime from Home or Device settings. Keep the comma powered throughout."
updated: 2026-12-26
needs:
  - title: "The phone and the comma together"
    text: "On the same Wi‑Fi as the comma, or on its hotspot."
  - title: "The car on"
    text: "Keep the car on, in Park. Without a power harness, switching it off switches the comma off too."
howItWorks:
  - title: "CommaView"
    text: "Shows the installed and available runtime versions."
  - title: "Your comma"
    text: "Stop, shift into Park and disengage openpilot. Stay parked for 10 seconds."
    edge: "reboot"
  - title: "Live View"
    text: "Starts again once the comma reboots."
steps:
  - id: app-first
    title: "Update CommaView first"
    body: |
      [Update the app](/guides/releases#step-app-update) before accepting a runtime update.
    note: "Update CommaView on every phone, tablet and car screen that watches this comma before you update its runtime."
  - id: open
    title: "Open the runtime update"
    tabs:
      - label: "From Home"
        body: "Compare **Installed** and **Available**. On **Runtime update ready**, tap **Update runtime** to request the update immediately. The comma waits if necessary. If Home says your runtime is too old, tap **Review update** when offered. Check the car status, then tap **Update runtime** if ready or **Queue update** to wait."
        screen: home-runtime-update-review
      - label: "From Device settings"
        body: "Open the comma’s **Device settings**, then **Runtime** (it shows **Update** when one is ready). The page shows the installed and available runtime. Tap **Update now**."
        screen: device-runtime
        pins:
          - target: update-now
            text: "**Update now**."
  - id: install
    title: "Install update / Queue update"
    body: |
      **From Device settings** · Tap **Install update** when ready or **Queue update** if the car is moving or its state is unknown.

      Stop, shift into Park and disengage openpilot. Stay parked for 10 seconds. With live checks, look for **Gear** → **Park** and openpilot → **Disengaged**. The comma checks every second. If a reading is lost the countdown resets. Offroad, allow about a minute. If the comma confirms no car is connected, it skips the wait.

      Before you submit, the safety checks refresh every two seconds. While queued, watch the bar and the seconds reported by the comma.
  - id: queued
    title: "Run in background"
    body: |
      Use **Run in background** while waiting or **Dismiss** while paused. Tap the Home card to reopen. If you close the Device settings dialog, Home takes over tracking after two minutes. The request stays queued.

      **Update paused** — Car signal lost. The comma keeps checking. Stay parked for a fresh countdown.

      **Reconnecting…** — Reconnect to the comma and check Home before trying again. Installation may still be running.
    screen: runtime-safe-update-countdown
  - id: progress
    title: "Let it run"
    body: |
      **Downloading** → **Installing** → **Reboot the comma**

      The comma downloads the release, checks it is complete and unaltered, installs it and restarts CommaView, and the app shows each step. On Android you can switch apps or lock your phone: the update carries on, and its notification shows how far it is. On iPhone and iPad, iOS keeps an app going off screen only for a while, so keep CommaView open; if the update ends while it’s off screen, a notification says so.

      Until the comma starts installing, **Cancel update** stops it, and nothing on your comma changes.
    screen: runtime-update-progress
  - id: reboot
    title: "Reboot the comma to finish"
    body: |
      After a runtime update, the comma needs a reboot before CommaView streams from it again: openpilot loads CommaView’s new screen code only when the comma restarts. The app never reboots it by itself.

      Tap **Reboot comma** on Home’s card, or **Reboot comma now** in the dialog, with the car off or in Park. openpilot stops for about a minute. You can also reboot it from the comma itself: **Settings → Device → Reboot**.
check: "**Up to date** · After the reboot, Live View plays with its overlay."
fixes:
  - q: "“This comma’s runtime is newer than this app installs”"
    a: "Update CommaView, then try again. Nothing on the comma was changed."
  - q: "“Update needed”"
    a: "This app and this comma’s runtime aren’t new enough for each other. Update CommaView first, then the runtime."
  - q: "“The comma didn’t install …: it runs …, which CommaView doesn’t list”"
    a: "The previous runtime is still installed. Check the [options for unlisted forks](/guides/forks#step-unlisted). To try again, [choose your comma in setup](/guides/setup#step-choose-comma) and select **Reinstall or repair with SSH** if offered."
  - q: "“The car came back on each time it started, so the comma stopped trying”"
    a: "After five starts interrupted by driving, park and tap **Try again**."
  - q: "“Runtime update rolled back”"
    a: "The comma put back the runtime it had. Try again, and if it fails again, [send a support bundle](/guides/support-bundle)."
  - q: "“CommaView is already updating or uninstalling a runtime”"
    a: "One runtime job runs at a time. Try again when it has finished."
  - q: "No overlays or telemetry after the update"
    a: "The comma hasn’t restarted yet. Reboot it with the car off or in Park."
related: [releases, uninstall, another-phone]
---
