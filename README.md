# Kaiwa Voice (会話ボイス)

A live voice translator for conversations between an English speaker and a
Japanese speaker, in the spirit of DeepL Voice. It is one self-contained file,
`index.html`, with no build step.

## Live conversation (hands-free)

1. Tap **Start live conversation**.
2. Talk. When you pause (1.3 s by default), the sentence is translated, shown
   and read aloud in the other language.
3. The app then listens for the **other** person automatically, so you just
   take turns. The highlighted language button shows whose turn it is; tap the
   other button at any time to switch.
4. Tap **Stop** when you're done.

The microphone is paused while a translation is being spoken, so the app
doesn't translate its own voice. The screen is kept on during a conversation
where the browser allows it.

Without live mode, tap a language button to translate a single sentence.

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
- Keyboard: `Space` starts/stops live mode, `E` / `J` pick the speaker.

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
English voices, and a real translation (with timing), and tells you how to fix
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
There you tap a language for each turn; hands-free live mode needs the
browser's own speech recognition, so use the GitHub Pages version for that.
