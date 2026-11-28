# Kaiwa Voice (会話ボイス)

A live voice translator for conversations between an English speaker and a
Japanese speaker, in the spirit of DeepL Voice. It is one self-contained file,
`index.html`, with no build step.

## How to use it

1. Tap the big microphone button once.
2. Just talk, in English or Japanese. Each sentence is recognised and its
   language detected automatically when the speaker pauses (1.3 s by default),
   then translated, shown and read aloud in the other language.
3. It keeps listening, through silences too, until you tap the button again.

The app never talks over someone: if a person is speaking when a translation
is ready, it waits for the pause. While a translation is being read aloud the
microphone is ignored, so the app doesn't translate its own voice. The screen
is kept on where the browser allows it.

### How the automatic language detection works

Speech is recognised on the device with [Whisper](https://github.com/openai/whisper)
(the `onnx-community/whisper-base` model, run with
[transformers.js](https://github.com/huggingface/transformers.js) in a web
worker). The model is restricted to English or Japanese, so it only ever has to
choose between the two. The model (about 75 MB) is downloaded from Hugging Face
the first time and cached by the browser. Choose **Whisper tiny** in Settings
on older phones.

The model runs fastest when the page is cross-origin isolated, which lets it
use every processor core. `sw.js` adds the needed headers on hosts that can't
set them (like GitHub Pages). On your own server you can send them directly
instead:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

### Browser recognition (fallback)

Settings → Speech recognition → **Browser recognition** uses the browser's
built-in recognizer instead. It needs the language chosen in advance, so it
works with the two language buttons and a turn-taking live mode.

Other features:

- **Face-to-face mode** (⇅): the screen splits in two and the top half is
  flipped 180° so the person across the table can read Japanese while you read
  English. Each half shows whose turn it is.
- **Politeness setting** for Japanese output: casual, polite (です・ます) or
  formal (keigo).
- **Context-aware translation**: the last few turns are sent along so pronouns,
  names and topics carry over between sentences.
- Translations stream in as they're generated, and each bubble shows how long
  the translation took.
- Typed input (language is detected automatically), replay buttons, copy the
  whole conversation.
- Keyboard: `Space` starts/stops listening.

## Setup

Open the app from an `https://` address (GitHub Pages) or `http://localhost`.
Browsers block the microphone on plain files and `http://` addresses.

Recommended browsers: **Chrome or Edge** on a computer, **Safari** on iPhone,
**Chrome** on Android. Firefox has no speech recognition.

In **Settings**, either paste an Anthropic API key to translate with Claude, or
choose **MyMemory** for free, basic-quality machine translation. The key is
kept only in your browser's local storage and sent only to `api.anthropic.com`.
For the snappiest live conversation, choose **Claude Haiku 5.5**.

### Check a device

Open **Settings → Run setup check** on each phone or computer. It tests the
browser, secure page, microphone permission, speech recognition, Japanese and
English voices, the speech model (with its speed on this device), and a real
translation (with timing), and tells you how to fix
anything that fails. Common fixes:

- **iPhone, microphone blocked:** Settings → Safari → Microphone → Allow, and
  Settings → Privacy & Security → Speech Recognition → allow Safari. Reload.
- **No Japanese voice on iPhone:** Settings → Accessibility → Spoken Content →
  Voices → Japanese, download a voice (for example Kyoko).
- **No Japanese voice on Android:** Settings → Text-to-speech output → Google →
  install Japanese voice data.
- **Computer, microphone blocked:** click the icon left of the address bar,
  allow the microphone, reload.

## Running locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## As a claude.ai artifact

When the page runs inside claude.ai it uses Claude dictation for speech input,
Claude for translation and a Claude voice for output, so no API key is needed.
There you tap a language for each turn; automatic language detection and
hands-free listening need the hosted version (GitHub Pages or your own server).
