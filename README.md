# Voice Chat (AI Companion)

A single-file voice and text AI friend with a glossy purple orb. Tap the orb and talk, or type. It uses Google Gemini to think and (optionally) to speak, and runs entirely in your browser.

## Quick start

1. Open `voice-companion.html` in Chrome or Edge (best for voice input).
2. Paste a free Gemini key when the settings sheet opens. Get one at https://aistudio.google.com/app/apikey.
3. Tap **Save & continue**, then tap the orb and speak, or type in the box.

## Using it

| Control | What it does |
| --- | --- |
| Orb or mic button | Start listening. Tap again to finish and send |
| Orb or stop button while it thinks | Cancel the request |
| Orb or stop button while it speaks | Stop speaking |
| Type + Enter or the send arrow | Send a text message (the mic button turns into send once you type) |
| Chat bubble (bottom left) | Open the full conversation |
| Trash (top right) | Clear the conversation |
| Sliders (top left) | Settings |

The orb shows what is happening: it ripples while listening, pulses slowly while thinking and faster while speaking.

## Settings

- **Gemini API key:** stored only in this browser and sent straight to Google.
- **Brain:** Fast (lighter, quicker) or Smart (deeper). If one is overloaded, the app tries the other automatically.
- **Voice:** Gemini voice (natural, six voices to pick from), Device voice (free and instant), or Muted. If the Gemini voice fails, it falls back to your device voice.
- **Hands-free:** after each spoken reply, it starts listening again so you can talk back and forth.
- **Erase key and conversation:** removes everything this app stored.

## What's different from the first version

- Replies stream in live; errors say what went wrong and show a **Try again** button.
- Voice input was added (the original only listed it in the hint text), with a clear message if the mic is blocked.
- You can interrupt: stop it mid-reply or cancel a slow request.
- Fills the screen on phones, with safe-area support; keeps the phone frame on desktop.
- No longer needs external scripts (Font Awesome, the Gemini SDK): icons are inline and it talks to the API directly, so it loads faster and works with a single file.
- Added a custom system prompt that keeps replies spoken-style and honest, a conversation viewer, model and voice choice, and keyboard and screen-reader support.

## Privacy and notes

- Your key and the last 100 messages live in localStorage. Anyone with access to this browser profile can read them, so avoid shared computers.
- Messages go from your browser to Google's Gemini API and nowhere else.
- The model names (`gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-3.1-flash-tts-preview`) are kept from your original. If Google retires one, the error will say "Model not found" and you can change the `MODELS` and `TTS_MODEL` lines near the top of the script.

## Troubleshooting

| Message | Fix |
| --- | --- |
| Invalid API key | Re-paste the key in settings |
| Quota limit reached | Wait a minute, or switch Brain or Voice mode |
| Model overloaded | Tap **Try again** |
| Microphone blocked | Allow mic access in browser site settings |
| Voice input not supported | Use Chrome or Edge, or type |
| Silent replies | Check Voice isn't set to Muted and your volume is up |
