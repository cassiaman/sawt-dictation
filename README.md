# Sawt Dictation 🎙️

**Offline Arabic + English voice typing for Android.**

A small light-blue floating button sits over your other apps. Tap it, speak,
tap again — your words are typed into WhatsApp, Notes, search, or anywhere
with a text box.

Everything runs on the phone using the open-source
[TinyASR](https://github.com/dkaraush/tinyasr) speech models bundled in the
APK. **No internet, no account, no cloud.** The app does not even declare the
INTERNET permission, so your voice cannot leave the device.

![Sawt Dictation floating button, idle and talking, on light and dark backgrounds](SawtDictation-1.5-preview.png)

## Features

- Tap-to-talk floating button over other apps, with live waveform
- Arabic and English dictation, fully offline
- Small swipe inside the button switches عربي ⇄ EN
- Hides when the keyboard closes, reappears when it opens
- Adjustable button size and transparency (idle and talking separately)
- Inserts text at the cursor; clipboard only as a fallback
- Voice commands: to-do lists («قائمة مهام …») and today's date
  («اكتب تاريخ اليوم»)
- Secret-word shortcuts: say a word, get your saved text typed
- Local history, filler cleanup, and dictionary replacements
- In-app guide (English + Arabic) and diagnostics panel

## Download

Get the latest APK from the [Releases](../../releases) page.

**Requirements:** Android 10+, 64-bit ARM (arm64-v8a). The APK is about
70 MB because the Arabic and English models are inside it — nothing is
downloaded afterwards.

## Install notes

This is a sideloaded beta, not a Play Store app, so Android will ask you to
allow the install. Because the app uses an Accessibility service to type into
other apps, Google Play Protect may block it; the release notes explain the
steps, including turning Play Protect scanning back on right after installing.

If the Accessibility service is greyed out as "restricted":
**Settings → Apps → Sawt Dictation → ⋮ → Allow restricted settings**, then
enable "Sawt Dictation text insertion".

## Permissions

| Permission | Why |
|---|---|
| Microphone | Hear your dictation (processed on-device) |
| Display over other apps | The floating button |
| Accessibility service | Type text at the cursor; detect keyboard open/close |
| Foreground service + notifications | Keep the button alive; show recording state |
| Vibrate | Feedback when switching language |

No INTERNET permission — by design.

## Known limits

- Text appears after you finish speaking (no live partial words yet)
- Manual language switching (swipe); no auto language detection yet
- Accuracy varies with dialect, accent, and noise
- WAV files only for file transcription

## Credits

- [TinyASR](https://github.com/dkaraush/tinyasr) library and models —
  Apache License 2.0; models via
  [Hugging Face](https://huggingface.co/TelegramMessenger/TinyASR)
- Silero VAD model weights — MIT (via TinyASR)

Sawt Dictation is an original app, not affiliated with Wispr Flow.
