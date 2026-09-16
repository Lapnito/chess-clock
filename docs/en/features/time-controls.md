---
title: Time controls supported by Chess Clock
lang: en
app: chess-clock
page_type: feature
updated: 2026-09-16
targets:
  - Chess Clock time controls
facts_used:
  - core_measurement
  - known_limitations
---

# Time controls supported by Chess Clock

Chess Clock supports sudden death, Fischer increment, Bronstein delay, simple delay, Japanese byo-yomi, Canadian byo-yomi, hourglass timing and multi-stage controls. The editor can assign different settings to each player. Hourglass mode is limited to two players because time lost by one clock is transferred to the other.

## Increment and delay modes

Fischer adds the configured increment after a completed move. Bronstein returns only the time spent on that move, capped by the configured delay. Simple delay waits before reducing the main clock. Sudden death uses only the remaining base time.

## Byo-yomi and staged play

Japanese byo-yomi tracks reusable periods. Canadian byo-yomi provides a time block for a fixed number of stones. Multi-stage controls can add a later phase after a configured move count. Audio cues can be disabled when silence matters.

Continue with [Start a game](../guides/start-a-game.md) or return to the [documentation index](../index.md).

## Per-player settings and handicaps

The preset editor can use one shared control or different time settings for individual players. This is useful for coaching and uneven games because the stronger player can begin with less time without changing the weaker player's clock. In multiplayer mode, the turn moves through the configured seats and can be reversed during play.

## Adjustments and practical limits

The active clock can be adjusted when a table needs to correct an input. In byo-yomi, an adjustment tops up the current period only; it does not create additional periods. The app is not a rules arbiter, so players or an event director still decide whether an adjustment is permitted. A phone battery, operating-system interruption or event rule can also make dedicated clock hardware more appropriate.
