# Pingguo 苹果

A pocket interpreter for travelling in China. Hold a button, speak, release: the translation appears in a chat, with Chinese, pinyin and English side by side.

Works on Android and iPhone as an installable web app. No app store, no backend.

**Open it:** https://borelg.github.io/pingguo/

<p>
  <img src="docs/1-conversation.png" width="200" alt="Conversation">
  <img src="docs/2-hold-to-talk.png" width="200" alt="Hold to talk">
  <img src="docs/3-show-fullscreen.png" width="200" alt="Show in full screen">
</p>
<p>
  <img src="docs/4-offline-phrases.png" width="200" alt="Offline phrases">
  <img src="docs/5-photo-menu.png" width="200" alt="Photo translation">
  <img src="docs/6-history.png" width="200" alt="Conversation history">
</p>

## What it does

- **Hold to talk.** Three buttons: **EN** (you), **中** (Mandarin), **粤** (Cantonese). Hold while someone speaks, release to translate. A short vibration confirms press and release. Recording stops on its own after 60 s.
- **Chinese, pinyin, English, every time.** Your English becomes Mandarin with pinyin. Their Mandarin comes back with pinyin, their Cantonese with Jyutping.
- **Show it.** ⤢ puts the Chinese full screen on a light background; ⟲ turns it 180° toward the person in front of you; 🔊 reads it aloud.
- **Photos.** Shoot or pick a menu, sign or label and get it in English. Menus come back dish by dish with main ingredients, and spicy dishes are flagged 🌶.
- **Phrases that work offline.** Ready-made cards for food, baby, transport and emergencies. Add your own, such as the hotel address in Chinese. They are stored on the phone and open without a network.
- **Conversations are kept.** Every chat is saved on the device. ☰ lists past chats, ✎ starts a new one.
- **Context-aware.** The last turns of the chat are sent along, so short follow-ups translate correctly.
- **Cost on screen.** Each message shows its time and cost. Settings show the total spent on that phone.
- **Screen stays on** while the app is open (optional).

## Setup

1. Open the link in **Chrome** (Android) or **Safari** (iPhone).
2. Install it: Chrome ⋮ → *Add to Home screen*; Safari Share → *Add to Home Screen*.
3. Open the installed app, tap ⚙︎ and paste an [OpenRouter](https://openrouter.ai) API key. Set a spending limit on the key.
4. Done. Voice and photos default to `qwen/qwen3.8-omni-flash`: accurate on Mandarin and Cantonese, about a tenth of the price of Gemini. Any OpenRouter model that accepts audio can be picked in ⚙︎. If the chosen model returns an empty answer, the app retries once with `google/gemini-4-hydrogen`.

On iPhone, enter the key inside the installed app: it does not share storage with Safari.

## How it works

```
mic ──► WAV 16 kHz, silence trimmed ──► OpenRouter (audio model) ──► JSON {heard, pinyin, translation}
camera ──► JPEG ≤1600 px ──► OpenRouter (vision model) ──► English text
```

- Single file `index.html`, plain JavaScript, no build step.
- The translation direction is set by the button, never guessed by the model.
- Chats and phrases live in IndexedDB; the key and settings in localStorage. Nothing leaves the phone except the request to OpenRouter.
- A network-first service worker keeps the app shell available offline and always serves the latest version.

## Limits

- Voice and photo translation need a connection. Offline, only the saved phrases work.
- In mainland China, OpenRouter is reliably reachable through roaming or a travel eSIM; on local Wi-Fi it may not be.
- Read-aloud uses the phone's own voices: download the Chinese (and Cantonese) voice in the system text-to-speech settings for offline use.
- iPhone does not let web pages vibrate; on iOS 18+ the app attempts a light haptic instead.
- On Android use Chrome: Firefox proved unreliable in testing.
