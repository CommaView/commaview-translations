---
title: "How CommaView releases work"
description: "How the CommaView app and the runtime on your comma are released: alphas, then a beta, updates from Google Play and TestFlight, matched runtimes and updates that wait for Park."
topic: account
order: 2
kind: reference
lede: "Update CommaView first. Your comma only needs attention if the app offers a runtime update."
updated: 2026-12-26
steps:
  - id: version
    title: "See which version you have"
    body: |
      Open Settings › **About** to see your installed version. On Android, check the status below the version number for **Up to date** or an available update.
    screen: support-about
    pins:
      - target: version
        text: "The app’s version."
      - target: up-to-date
        text: "**Up to date**, or the release ready for you."
  - id: app-update
    title: "Update the app from its store"
    body: |
      On Android, tap **Update** at the top of Home or in **About** when it appears. Follow the prompts in Google Play. On iPhone or iPad, open TestFlight and install the latest CommaView build available to you. On narrow screens the update button may show only its icon.

      If an older Android install from our site offers one final update, follow its instructions to switch to Google Play. Your commas, settings and recordings stay in place.
  - id: runtime
    title: "Check Home for a runtime update"
    body: |
      If Home shows **Runtime update ready**, check the [requirements](/guides/update-runtime), then [review the update](/guides/update-runtime#step-open).
related: [update-runtime, uninstall, setup]
---

## Alpha, then beta

- Each version is first released as a series of alphas to a few testers.
- When an alpha holds up, it becomes that version’s beta and goes to everyone invited.
- [Installing CommaView for the first time?](/guides/setup#step-get-the-app) Sign in at [my.commaview.com](https://my.commaview.com) to find the store link for your invitation.

## Signed and matched

- Every app from Google Play or TestFlight is a signed release build, never a debug build.
- CommaView offers only the runtime tested with your app release.
- If the app says your comma has a newer runtime, [update CommaView](#step-app-update) and try again.

## Updating your comma safely

- [Queued updates](/guides/update-runtime#step-queued) · [Rebooting your comma](/guides/update-runtime#step-reboot)
- You can remove the runtime from Device settings at any time: [Remove CommaView](/guides/uninstall).

## Where you hear about it

- The app tells you when a new release is ready.
- [What’s new](/whats-new) lists every change.
- We email you about important changes, and you can send feedback from the app at any time (Settings › **Support & diagnostics**).
