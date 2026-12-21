# Luma — Voice & Text AI Companion

**Luma** is a single-file, responsive **Material You (Material Design 3)** voice and text AI companion powered by the Google Gemini API. It runs entirely in the browser with no backend required and adapts seamlessly between mobile phones and desktop screens.

---

## Features

* **Responsive Material You UI**
  * **Mobile:** Compact top bar with persona switcher pill, centered reactive orb, contextual starter chips, floating prompt dock, and slide-up conversation bottom sheet.
  * **Desktop (`>= 900px`):** Full-viewport layout with a left Navigation Rail, centered voice stage, and collapsible right-hand transcript sidebar.
  * **Dynamic Themes:** Five M3 color palettes (**Lavender**, **Ocean**, **Sage**, **Sunset**, **Mocha**) with **Light**, **Dark**, and **System** mode support, plus optional auto-tinting to match the active persona.
* **Reactive Voice Orb**
  * Canvas-based organic waveform ring that breathes during listening/thinking states and reacts in real time to Gemini TTS output via the Web Audio API (`AnalyserNode`).
* **Personas & Custom Persona Builder**
  * Six built-in personas: **Luma** (Warm Friend), **Nova** (Sharp Tutor), **Sage** (Calm Coach), **Atlas** (Idea Architect), **Spark** (Storyteller), and **Breeze** (Language Buddy).
  * Create and delete custom personas with your own name, emoji icon, theme color, and system instructions.
* **Gemini Chat & Streaming TTS**
  * Models: **Gemini 3.5 Flash-Lite** (Fast) and **Gemini 3.8 Flash** (Smart) with automatic fallback.
  * Voice engines: **Gemini 3.8 Flash-Lite TTS**, **Gemini 3.8 Flash TTS (Studio)** (with automatic fallback to `gemini-3.1-flash-tts-preview` and then browser `speechSynthesis`), **Device voice** with adjustable speed (`0.75x`–`1.4x`), or **Muted**.
  * Configurable reply length (**Concise**, **Balanced**, **Detailed**), hands-free auto-listening, and selectable speech-recognition language (Auto, English US/UK, Urdu, Hindi, Arabic, Spanish, French, German, Japanese).
* **Transcript & Local Privacy**
  * Message timestamps, one-click **Copy**, **Speak** (replay any reply aloud), **Export as Markdown (`.md`)**, and in-page confirmation dialogs to clear history or erase local data.
  * Preview mode lets you explore the interface, themes, and personas before adding an API key.

---

## Quick Start

1. Open `luma_companion.html` in a modern browser (Chrome, Edge, Safari, or Firefox).
   * *Note:* For microphone access (`SpeechRecognition`) on some browsers, serve the file over `https://` or `http://localhost` rather than opening it directly via `file://`.
2. Open **Settings** (gear icon) and paste your free Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
3. Click **Test connection** to verify your key, then click **Save changes**.
4. Tap the orb (or press `Space`) to speak, or type a message in the dock and press `Enter`.

---

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` | Toggle voice listening / stop (when no input or dialog is focused) |
| `Enter` | Send typed message |
| `Esc` | Close open modals or mobile transcript sheet |

---

## Privacy & Storage

All settings, custom personas, conversation history (up to the latest 120 messages), and your Gemini API key are stored locally in your browser's `localStorage`. Requests go directly from your browser to Google's Gemini API endpoint (`generativelanguage.googleapis.com`). You can wipe your key and chat history at any time from **Settings → Erase API key & conversation**.

---

## Browser Support & Notes

* **Voice Output (TTS):** Gemini TTS uses Web Audio API PCM streaming (24 kHz 16-bit mono, with odd-byte chunk alignment). If a Gemini TTS model fails or hits quota limits, Luma falls back to the browser's `speechSynthesis` API.
* **Voice Input (STT):** Uses the Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`). Browsers without support will show a clear message and let you continue by typing.
* **Offline / Fonts:** Uses Inter from Google Fonts with a native system font fallback (`system-ui`, `-apple-system`, `Segoe UI`, `Roboto`).

---

## Fixes Included in This Rebuild

* Replaced blocked native `confirm()` dialogs with custom Material You in-page confirmation modals and toast notifications.
* Fixed TTS cancellation so pending network fetches abort immediately when you stop playback.
* Added a 1-byte carry buffer for odd-byte PCM streaming chunks in Gemini TTS.
* Fixed SSE parsing to handle `\r\n` endings, mid-stream `j.error` payloads, and trailing buffered `data:` lines.
* Prevented typed messages from being cleared if you press Send while a reply is still streaming.
* Surfaced specific speech-recognition errors (`not-allowed`, `audio-capture`, `network`) instead of silently resetting.
* Upgraded TTS defaults from `gemini-3.1-flash-tts-preview` to `gemini-3.8-flash-lite-tts` / `gemini-3.8-flash-tts` with graceful fallback.
