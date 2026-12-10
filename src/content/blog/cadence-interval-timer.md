---
title: "Cadence: Why I Built My Own Interval Timer for iPhone and Apple Watch"
slug: cadence-interval-timer
date: 2026-12-02
draft: false
description: "Why a simple interval countdown became my first native SwiftUI app for iPhone and Apple Watch—with monotonic timing, Live Activities, WatchConnectivity sync, and zero subscriptions."
tags: [tech, swift, ios, watchos]
featured: false
---

All I wanted was a countdown timer that taps me on the shoulder every 30 seconds.

Apple’s built-in Timer is great at telling you when time is **over**. It is noticeably less helpful when you want to know how far along you are—during a stretching routine, a short HIIT block, a presentation, or a 25-minute focus session with a quiet nudge every 5 minutes.

The App Store has no shortage of interval timers. Most of them also come with a subscription, an account screen, workout tracking, analytics SDKs, and three onboarding modals before you can start a five-minute countdown. I did not want a fitness platform. I wanted a small, predictable timer that works on both my iPhone and my Apple Watch.

I also wanted to learn native Apple development—Swift 6, SwiftUI, Xcode targets, ActivityKit, and watchOS—on something real instead of another throwaway todo app.

So I built **Cadence**.

[![Cadence running on iPhone in Light and Dark mode alongside the standalone Apple Watch app.](/blog/cadence-interval-timer/cadence-overview.png)](/blog/cadence-interval-timer/cadence-overview.png)

*Cadence on iPhone (Light and Dark mode) and Apple Watch. One shared timer core, zero external dependencies.*

## The problem with “just a timer”

A countdown looks trivial until you actually try to make one reliable on a phone and a watch.

Almost immediately, real questions show up:

- What happens when the user pauses 17 seconds into a 30-second interval, waits two minutes, and resumes?
- What happens when an interval boundary lands on the exact same second as completion?
- What happens if iOS suspends the app for four minutes and the user comes back—do you replay eight missed beeps in a row?
- How do you support both quick 20-second intervals and arbitrary ones like 11 minutes without making the UI painful?
- What should actually sync between iPhone and Apple Watch, and what should stay independent?

Answering those questions cleanly—without fighting iOS or watchOS—became the whole point of the project.

## One small unit at a time

Because I already write software but was new to iOS, I avoided scaffolding a giant architecture on day one. Instead, I broke the app into small, testable units:

1. Basic iPhone duration picker.
2. Pure countdown state machine (`ready`, `running`, `paused`, `finished`).
3. Accurate monotonic timing with an injected clock.
4. Interval boundary scheduling and collision rules.
5. Foreground sound and haptics, then app lifecycle and screen-awake control.
6. Optional background local notifications.
7. Saved preferences, custom routines, and a full UI redesign.
8. Live Activities & Dynamic Island.
9. A standalone-capable Apple Watch app with routine and settings sync.
10. Accessibility, privacy manifests, and release readiness.

That incremental approach kept every step small enough to reason about, test, and understand in one sitting—and it naturally forced clean boundaries between timer logic and Apple platform APIs.

## Never trust a UI timer to measure time

The first rule in Cadence is that **the UI refresh loop is never the source of truth for elapsed time**.

SwiftUI refreshes the display roughly every 100 ms while the app is active and running. The countdown itself measures elapsed time from Swift’s monotonic `ContinuousClock`, injected as a dependency so tests never have to `sleep`:

```text
CadenceCore/  (pure Swift + Foundation — shared by iPhone & Apple Watch)
  ├── Countdown.swift             ← monotonic elapsed time, pause/resume, zero clamping
  ├── IntervalSchedule.swift      ← boundary math, completion priority, stale-event skipping
  ├── TimerSettings.swift         ← validated preferences (1–60m duration, 1s–60m interval)
  ├── TimerRoutine.swift          ← named presets (Stretching, HIIT, Focus, custom)
  ├── CountdownViewModel.swift    ← observable state shared across iOS & watchOS
  └── CompanionSync.swift         ← WatchConnectivity payload & last-write-wins rules
```

That design paid for itself over and over:

- **Completion always wins.** If an interval boundary coincides with the end of the countdown, only the completion alert fires.
- **Missed intervals are never replayed.** If the app was backgrounded or a watch wrist was down, returning catches up silently to the exact remaining time instead of firing a burst of stale alerts.
- **Custom intervals work everywhere.** Intervals range from 1 second up to 60 minutes (via quick presets or a two-column minutes + seconds wheel), and the exact same validation and formatting power both iPhone and Apple Watch.
- **205 unit tests run in ~0.2 seconds.** Because the clock, audio player, haptics, notifications, Live Activities, and Watch sync are all behind tiny protocols, the entire core is deterministic.

## Respecting platform limits instead of hacking around them

A lot of timer apps try to bypass iOS background restrictions by starting fake audio sessions or fake workouts. That burns battery, confuses the system, and breaks in weird ways. Cadence stays strictly within what iOS and watchOS actually support—and is honest in the UI about how each mechanism behaves.

### Background notifications and the 64-request cap

iOS limits each app to 64 scheduled local notifications. For a long countdown with a short interval (say, 60 minutes with a 30-second alert), you cannot fit every interval into that budget.

Rather than silently truncating half your run, Cadence plans the full sequence upfront. If background notifications are enabled and the current setup exceeds 64 requests, the app tells you immediately—and tells you the minimum interval that fits—before you tap **Start**. Pausing or resetting cancels pending requests cleanly, and relaunching after termination clears any stale alerts without resurrecting a dead timer.

### Live Activities without background churn

When you lock your iPhone or switch apps, Cadence hands off the countdown to a Widget Extension (`CadenceWidgets`) for the Lock Screen and Dynamic Island.

The key detail in `ActivityKit` is that the app does **not** wake up every second to update the Live Activity. Cadence only syncs on real state transitions—**Start**, **Pause**, **Resume**, **Complete**, and **Reset**—passing a start/end interval to SwiftUI’s `Text(timerInterval:countsDown:)`. iOS drives the smooth countdown ticks itself.

### Apple Watch: sync the routines, keep timers independent

When adding the Apple Watch app, I had to decide what “sync” should mean.

Live two-way mirroring of a running timer over Bluetooth sounds appealing until you hit real watchOS life: wrists go down, watches leave phone range, and background messages are best-effort. Trying to make two devices fight over a single running stopwatch creates edge cases nobody enjoys.

Cadence takes a calmer split:

- **Timers run independently** on whichever device you start them on, so the Watch works even when your iPhone is in another room.
- **Saved routines and shared preferences sync automatically** via `WatchConnectivity` (`updateApplicationContext`). Create a custom routine on your iPhone—say, *Focus* for 25 minutes with an 11-minute interval—and it appears in the Watch’s **Routines** sheet automatically.
- **Device-local settings stay local.** Turning on iPhone background notifications is never overwritten by a Watch sync, and an incoming sync payload never disrupts a timer that is currently running.

## Small details that make an app feel native

Once the timing and sync were solid, the last stretch was all about making Cadence feel like it belonged on iOS and watchOS rather than looking like a prototype:

[![Cadence Light, Dark, and Tinted app icons.](/blog/cadence-interval-timer/cadence-icons.png)](/blog/cadence-interval-timer/cadence-icons.png)

*Light, Dark, and Tinted app icons—same minimal ring-and-ticks language as the main timer screen.*

- **Visual clarity:** A hero progress ring with interval tick markers aligned to the shrinking remaining arc, paired with a live readout showing how long until the next alert.
- **Pre-prepared audio and haptics:** Bundled `interval.wav` and `completion.wav` chimes live in `CadenceCore` and are shared by both iPhone and Apple Watch, decoded ahead of time on a background actor so alerts don’t stutter on first play.
- **Watch Always-On Display:** Lowering your wrist dims the ring, hides buttons and tick markers, and disables animations via `isLuminanceReduced`.
- **Accessibility and privacy:** VoiceOver announces interval and completion events, timer controls stack vertically at Accessibility Dynamic Type sizes (`AX3–AX5`), decorative elements are hidden from screen readers, and both the iPhone and Watch targets ship with `PrivacyInfo.xcprivacy` manifests and zero third-party dependencies.

## What I learned

Building a “simple” timer turned out to be one of the best ways to learn native Apple development. It touched almost every part of the ecosystem—Swift 6 strict concurrency, `@Observable`, `ContinuousClock`, `AVFAudio`, `UserNotifications`, `ActivityKit`, `WatchConnectivity`, `WatchKit`, Swift Testing, and XCUITest—without ever needing a backend or a single package dependency.

All I wanted was a quiet tap every 30 seconds. I ended up with 205 passing unit tests, 10 UI tests, a Lock Screen Live Activity, and a standalone Apple Watch app.

For a side project, that feels like a fair trade.
