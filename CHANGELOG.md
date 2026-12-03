# Changelog

All notable changes to Gojo will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.8.2] — 2026-12-02

### Added

- Editable local cleanup prompts, with global instructions and overrides for each app.
- A coding-agent prompt that helps you edit your dictation configuration.
- Automated dictation regression checks in CI.

### Changed

- Conversational and Formal remain as fallback presets when no custom instructions apply.
- Dictation now inserts text where your caret is when the transcript is ready. You can click into a different field while you speak. If no text field has the caret, the transcript is saved for copying.
- While you dictate, the dictation panel moves to the display that has your mouse pointer.

### Fixed

- Dictation inserts text again in Chromium and Electron apps such as browsers, Slack, VS Code and T3 Code. When a field ignores direct text insertion, Gojo pastes the transcript and confirms it landed. Text that cannot be confirmed is saved for copying instead of being reported as delivered.

## [1.8.1] — 2026-11-02

### Added

- A global dictation switch in Settings that stops recording and disables dictation shortcuts, practice, and audio retries while preserving saved content and configuration.

## [1.8.0] — 2026-11-01

### Added

- Bark 3.0 and Bark 3.0 Clean local English speech models, with optional AI polish.
- Download progress and verification status for all local speech models.

### Fixed

- Confirmed and fully dispatched text insertion no longer automatically opens Copy/Discard.
- Microphone engine faults preserve accepted audio, with explicit retry for failed recognition.
- Pause, Resume, cancellation, and cleanup account for pending work and late insertion receipts.
- Recovery controls retain saved content until explicit discard. Repeated Audio Retry clicks cannot insert the same recording twice.

## [1.7.2] — 2026-10-21

### Fixed

- Copying or discarding a recovery transcript clears the controls and lets dictation start normally again.
- Recovery transcripts are discarded after 10 seconds without interaction. Hovering pauses the timer, and expiry does not interrupt an active recording.
- Dictation controls follow active Space and display changes without taking keyboard focus.
- Reopening controls after completion shows Ready. Older dismissal animations cannot hide a new session, and repeated failed attempts show their error again.

## [1.7.1] — 2026-10-20

### Fixed

- Dictation with the system-default microphone no longer forces an audio device switch at startup. Delayed setup notifications no longer stop a healthy recording.

## [1.7.0] — 2026-10-20

### Added

- Personal vocabulary imports from JSON, CSV, and text lists. Repeated
  corrections can teach vocabulary locally, with a setting to turn learning off.
- Native dictation practice, microphone selection, supported language and
  translation controls, and Standard, Literal, Code, and Chat intents.
- Optional draft previews for held local Unified dictation and idle model
  release to free memory.

### Changed

- Dictation freezes recognition and cleanup choices for each session.
- Recording temporarily mutes the default media and system outputs. Cleanup
  restores settings that Gojo still owns while preserving user adjustments.
- Completed transcripts remain available to copy or discard when insertion
  fails or the destination cannot confirm receipt.

### Fixed

- Window snapping follows the keyboard-focused window on its own display.
  Stale selections cannot move another window from the same app.
- Search regains keyboard focus reliably and closes lingering panels.
- Dictation controls open on the pointer's display, and model buttons remain
  readable in dark mode.
- Speech model preparation errors, including low disk space, appear in
  Dictation settings and recording feedback.

## [1.6.1] — 2026-10-19

### Added

- **Microphone setup and testing.** Dictation settings can request microphone
  access and run a short input test without transcribing or inserting text.

### Changed

- **The notch hides over full-height apps.** Move the pointer to its usual
  location to reveal the compact notch before expanding it. Hiding and
  revealing use smooth transitions.
- **Permission status is more precise.** Settings distinguishes microphone
  and Accessibility access from helper connection and shortcut readiness.

### Fixed

- **Dictation shortcuts recover after interruptions.** Helper reconnection,
  wake and permission changes restore monitoring without repeated prompts.
  Closing Settings no longer interrupts shortcut recovery.
- **Microphone requests share one pending decision.** Canceled recordings
  cannot start later when access is granted, and resumed capture rechecks
  permission. Listening begins only after audio arrives.
- **Idle microphones stay idle.** Audio configuration notifications no longer
  repeatedly activate and deactivate unused input hardware.
- **Saved HUD settings survive helper timeouts.** A connection failure no
  longer clears the enabled preference.

## [1.6.0] — 2026-10-19

Keep speaking between phrases with persistent voice dictation and a compact,
movable panel for recording controls and feedback.

### Added

- **Persistent voice mode.** Hold Control–Option and press Space, or click the
  microphone in Voice controls, to keep recording. Pauses send each phrase
  for transcription while the microphone continues listening. Choose a pause
  duration of 0.6, 0.9, or 1.5 seconds.
- **Floating dictation controls.** Open Voice controls from the notch or
  Dictation settings. Pause, resume, finish, or cancel from the panel, and drag
  it to a position Gojo remembers for each display.
- **Saved text when insertion is unsafe.** Voice-mode phrases keep their
  captured destination. Text that cannot be inserted safely remains available
  to copy from Voice controls. Password fields stop capture.
- **License recovery links.** Recover a lost key from onboarding or License
  settings using the email address from the original purchase.

### Changed

- **Dictation feedback moves into the floating panel.** Recording, processing,
  completion, and error states now appear alongside the controls.
- **Parakeet preparation reuses successful model validation.** Unchanged model
  files avoid a second integrity-hashing pass before loading. Changed or
  missing files require validation again.

### Fixed

- **Microphone capture recovers after sleep and wake.** Gojo resets stale audio
  state before the next recording. Sleep and screen lock cancel active
  dictation sessions.

## [1.5.1] — 2026-09-04

This patch release makes dictation react consistently and tightens the search
and window-switching work that shipped alongside it.

### Changed

- **Dictation starts while its local model is warming.** Gojo begins recording
  immediately and finishes model preparation in the background instead of
  making the shortcut appear unresponsive.
- **Search includes System Settings.** Common panes and controls now appear as
  ranked results and open directly to the requested destination.

### Fixed

- **Dictation no longer stalls the app's input handling.** The Control–Option
  event tap now runs on its own high-priority run loop, recovers after macOS
  disables it, and preserves quick releases while the microphone starts.
- **Speech and cleanup models no longer compete during launch.** Their warmups
  run in sequence at utility priority, reducing CPU, GPU, and memory pressure.
- **Retry feedback stays accurate.** A previous error disappears when a new
  recording starts, and captured audio that produces no words now gets a
  distinct message instead of being reported as silence.
- **Search stays still while results arrive.** The focused input no longer
  moves or relayouts as the results panel grows, and search remains on the
  Space where it was opened.
- **Alt-Tab targets the window you selected.** Pointer and keyboard selection
  now raise the exact window shown, including windows on another display.

## [1.5.0] — 2026-09-01

Dictation is more flexible, more reliable, and no longer limited to a short
list of compatible apps.

### Added

- **Optional OpenRouter transcription.** Use a supported cloud speech model
  with an API key stored in the macOS Keychain, or keep using the existing
  private, on-device models.
- **Private transcript cleanup.** Download S1-mini to remove filler, false
  starts, and accidental repetition entirely on this Mac.
- **Writing styles and vocabulary.** Choose Casual, Conversational, or Formal
  output and teach Gojo names, terms, and phrases that speech models commonly
  mishear.
- **Accessibility recovery from the menu bar.** Reopen the same drag-to-grant
  setup flow at any time from the Gojo menu.

### Changed

- **Dictation works across more apps.** Gojo now supports Accessibility-opaque
  editors without maintaining a per-app allowlist. It keeps insertion locked
  to the captured app and window, avoids the clipboard, and rechecks secure
  focused controls while adding text.
- **The Control–Option shortcut recovers more reliably.** Event-tap recovery,
  cancellation, replacement sessions, and first-use permission handling are
  more resilient across app activation, wake, and rapid retries.

### Fixed

- **Accessibility setup no longer completes before you can drag.** A previous
  grant can no longer make the menu-triggered recovery flow flash “You're all
  set” and immediately disappear.
- **Debug and Release builds package the cleanup runtime correctly.** The
  redundant llama framework embed phase that broke clean builds has been
  removed.

## [1.4.0] — 2026-08-17

Automatic updates now come from their own address, so they no longer depend on
the website being up.

### Changed

- **A dedicated home for updates.** Gojo checks `updates.trygojo.com` for new
  versions instead of the main site. The feed is served straight from storage, so
  a problem with the website can never stop updates from arriving.

### Note for 1.3.0 and earlier

Older versions look for updates at the previous address, which keeps working —
but they cannot be pointed at the new one after the fact. If you are on 1.3.0 or
earlier and updates are not appearing, download Gojo once from
[trygojo.com](https://downloads.trygojo.com/Gojo.dmg) and replace your copy. Your
licence key is unaffected and will activate as normal. This is a one-time step.

## [1.3.0] — 2026-08-16

Gojo has a new home: **trygojo.com**.

> **Update to 1.3.0 to keep your license working.** Licensing moved to the new
> domain and the old address has been retired, so earlier versions can no longer
> reach the licence server. Your licence key itself is unchanged and stays
> valid — but an un-updated copy will eventually ask you to revalidate and lock.
> If your copy has already locked, download Gojo once from
> [trygojo.com](https://downloads.trygojo.com/Gojo.dmg) and replace it; your
> existing key will activate as normal.

### Changed

- **New home on the web.** The Gojo site, downloads, and this changelog now live
  under `trygojo.com` instead of the old `rohoswagger.com` address.
- **Licensing and updates follow the move.** Licence checks and the automatic
  update feed point at the new domain. Nothing changes in how you use them.
- **Licence emails now come from `hi@trygojo.com`.** Add it to your contacts if
  your provider is strict about filtering.

## [1.2.0] — 2026-08-03

Search comes to Gojo. Press ⌘ Space and Gojo answers instead of Spotlight.

### Added

- **Search** — a Spotlight-style panel for your whole Mac. Press ⌘ Space (or ⌥ Space) to open it from anywhere: launch any installed app, find files by name, or type a calculation like `2*19` and copy the answer with a single keystroke. Results rank by how often and how recently you use them, so your everyday apps float to the top.
- **Replace Spotlight, reversibly.** Gojo takes over ⌘ Space without touching your system keyboard settings — turn it off in Settings → Search and Spotlight is instantly back. Requires the same Accessibility permission Gojo already uses for window management.
- **Built to grow.** Search is built on a provider system, so future result types (clipboard, actions, and more) plug into the same panel.

## [1.1.2] — 2026-08-02

Dictation fixes. If holding Control–Option seemed to do nothing, or your words never made it into the field, this release is for you.

### Fixed

- **Gojo now asks for Accessibility instead of going quiet.** Dictation listens for Control–Option through an event tap, which macOS only allows with Accessibility permission. Without it Gojo gave up silently — the shortcut simply did nothing, with no prompt and no explanation. It now asks for permission at launch.
- **Your first dictation no longer arrives too late to use.** The speech model was only loaded once you stopped speaking, so the very first transcript could take around 20 seconds to appear — long enough that if you had clicked anywhere else, Gojo discarded the text and told you that you had moved to another field. The model now loads while you speak.

Gojo still refuses to insert text if you move to a different field mid-dictation. That check is deliberate, and it keeps dictated text out of the wrong place.

## [1.1.1] — 2026-08-01

A repair release. Gojo itself is unchanged from 1.1.0 — this is the same app, signed correctly.

### Fixed

- **Automatic updates now work.** Every release up to and including 1.1.0 was signed with a malformed sandbox entitlement, which left Gojo unable to reach the helper services that install updates. Gojo could check for a new version but never finish installing one.

> **If you are already running 1.1.0 or earlier, please download Gojo once from [downloads.rohoswagger.com](https://downloads.rohoswagger.com/Gojo.dmg) and replace your copy.** The broken updater is the very thing this release fixes, so it cannot update itself. This is a one-time step — updates from 1.1.1 onward install on their own.

## [1.1.0] — 2026-07-31

Gojo can now type for you from the notch. Choose a local voice model, press Control–Option, speak, and Gojo inserts the final transcript into the field you selected.

### Added

- **Dictation** — pick a speech model in **Settings > Dictation**, download it explicitly, then hold or tap **Control–Option** to speak into the focused text field. Recognition stays on this Mac; Gojo does not use an API key or cloud transcription.
- **Voice models** — choose from Parakeet Unified, Parakeet v3, Whisper Small, and Whisper Large v3. Models can be downloaded, selected, and removed independently.
- **Insertion safety** — Gojo refuses password fields, validates the focused target before adding text, and cancels insertion if you move to another field while it is transcribing.

### Changed

- **Dictation settings** now show the activation mode, microphone and Accessibility status, model download size, installed models, and the current model.
- **Microphone permission copy** now explains exactly when Gojo uses the microphone and that audio is transcribed locally.
- **License settings** now preserve the local key when server-side deactivation fails and describe the available 1- and 3-Mac plans accurately.
- **Website** now presents Gojo as an all-in-one MacBook notch workspace with richer feature tours, real app screenshots, comparison pages, clearer pricing, and consistent custom-domain search metadata.

### Fixed

- **Window switching** — per-window recency is preserved across app activation, so quick switching keeps the expected window order.
- **Multiple displays** — the switcher now appears on the focused app's display and only includes eligible windows from that physical display, even when displays share a Space.
- **macOS 14 compatibility** — the bundled media adapter is now built for Gojo's advertised minimum system version.

## [1.0.2] — 2026-07-10

### Changed

- **Clipboard history** and the **calendar view** are now enabled by default on fresh installs.

### Fixed

- **Night shift** — the notch toggle now works even without a location set, assuming a 7 AM sunrise / 7 PM sunset. The first time you turn it on without a location, settings opens once so you can set one.
- **Window snapping** — the window strip now scrolls smoothly when you have many windows open, instead of hiding anything past the sixth. Edge fades and a peeking card show when there's more to scroll, and the focused window scrolls into view automatically.

## [1.0.1] — 2026-07-08

### Fixed

- **Onboarding** — the accessibility permission step is now a Codex-style drag-to-grant flow: drag the app icon straight into System Settings instead of hunting through panes.
- **Onboarding** — the setup flow now renders correctly in light mode, with a consistent look across every step.
- **Installer** — the DMG install window is redesigned to match the marketing site, and window chrome/layout issues on open are fixed.

## [1.0.0] — 2026-06-25

Meet Gojo — it turns the dead space around your MacBook's notch into a control surface for the things you reach for all day. Hover the notch and it opens; everything's a glance and a click away.

### What's inside

- **Music** — see and control whatever's playing (Apple Music, Spotify, browser audio) right in the notch: album art, scrubbing, and playback controls.
- **Window snapping** — a live strip of your open windows with one-click snapping (halves, fill, zoom) and keyboard shortcuts, across any app.
- **Clipboard history** — browse, search, pin, and paste your recent copies. Password managers are skipped automatically.
- **File shelf** — drag files into the notch from anywhere and pick them back up in any other app.
- **Night shift** — warm your screen on a schedule with location-aware sunset, down to a cozy 750K.
- **Calendar & reminders** — your next events and to-dos, glanceable the moment the notch opens.
- **Webcam mirror** — a quick mirror to check your framing before a call.
- **Battery** — charge level and power status, always in reach.
- **Guided setup** — a polished first launch that gets you going in seconds.
- **Automatic updates** — new versions install themselves; no re-downloading.

[Unreleased]: https://github.com/rohoswagger/gojo/compare/v1.8.1...HEAD
[1.8.1]: https://github.com/rohoswagger/gojo/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/rohoswagger/gojo/compare/v1.7.2...v1.8.0
[1.7.2]: https://github.com/rohoswagger/gojo/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/rohoswagger/gojo/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/rohoswagger/gojo/compare/v1.6.1...v1.7.0
[1.6.1]: https://github.com/rohoswagger/gojo/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/rohoswagger/gojo/compare/v1.5.1...v1.6.0
[1.5.1]: https://github.com/rohoswagger/gojo/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/rohoswagger/gojo/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/rohoswagger/gojo/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/rohoswagger/gojo/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/rohoswagger/gojo/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/rohoswagger/gojo/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/rohoswagger/gojo/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/rohoswagger/gojo/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/rohoswagger/gojo/releases/tag/v1.0.2
[1.0.1]: https://github.com/rohoswagger/gojo/releases/tag/v1.0.1
[1.0.0]: https://github.com/rohoswagger/gojo/releases/tag/v1.0.0
