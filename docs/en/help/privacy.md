---
title: Chess Clock privacy and offline behaviour
lang: en
app: chess-clock
page_type: help
updated: 2026-09-16
targets:
  - Chess Clock privacy
facts_used:
  - offline
  - account_required
  - ads_tracking
  - data_storage
  - export_formats
---

# Chess Clock privacy and offline behaviour

Chess Clock does not require an account. Settings, presets and game history are stored locally on the device. The production Android manifest has no Internet permission, and the project contains no analytics or advertising SDK. A user can explicitly share a game summary or open the platform's review page; those actions leave the app through operating-system services.

## What remains on the device

Saved player details, presets, settings and game history use local storage. Uninstalling the app or clearing its local data can remove that information. The app does not provide cloud sync, online multiplayer or automatic cross-device backup.

## External actions you control

The share button hands a text summary to the system share sheet. The rating action opens the App Store or Google Play. These actions occur only after the user selects them.

Read the [published privacy policy](https://lapnito.cz/chess-clock/privacy.html) or return to the [documentation index](../index.md).

## Permissions and background behaviour

Core timing does not need a camera, microphone, location or contacts permission. The app keeps the display awake while a clock is running so the board remains usable. Development and profile Android manifests include Internet access for Flutter tooling, but the production manifest used for the store build does not declare it.

## Backup and deletion limits

Local storage means the app cannot restore a history from Lapnito servers, because no such game-history service is used. Removing the app or clearing its data may remove saved presets and games. If a lasting record matters, share the summary before deleting local data. See [verified store facts](../facts.md) and [availability](../availability.md) for the current published versions.
