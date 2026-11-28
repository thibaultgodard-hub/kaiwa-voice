# Kaiwa Voice (会話ボイス)

A live voice translator for conversations between an English speaker and a
Japanese speaker, in the spirit of DeepL Voice. It is one self-contained file,
`index.html`, with no build step.

## How it works

1. Press **Speak English** or **日本語で話す** and talk.
2. Your words appear live as you speak. When you pause (or tap the button
   again), the sentence is translated.
3. The translation is shown in a chat bubble and read aloud in the other
   language. Japanese translations can show romaji underneath.

Other features:

- **Face-to-face mode** (⇅): the screen splits in two and the top half is
  flipped 180° so the person across the table can read Japanese while you read
  English.
- **Politeness setting** for Japanese output: casual, polite (です・ます) or
  formal (keigo).
- **Context-aware translation**: the last few turns are sent along so pronouns,
  names and topics carry over between sentences.
- Typed input (language is detected automatically), replay buttons, copy the
  whole conversation.
- Keyboard shortcuts: `E` to talk in English, `J` to talk in Japanese.

## Running it

**Standalone (any static host, GitHub Pages, or open the file locally).**
Uses the browser's own speech recognition and speech synthesis, so use Chrome,
Edge or Safari. For translation, open **Settings** and either:

- paste an Anthropic API key to translate with Claude (best quality; the key is
  kept only in your browser's local storage and sent only to
  `api.anthropic.com`), or
- choose **MyMemory** for free, basic-quality machine translation.

Microphone access needs a secure origin: serve over `https://` or from
`http://localhost` (for example `python3 -m http.server` in this folder).

**As a claude.ai artifact.** When the page runs inside claude.ai it uses Claude
dictation for speech input, Claude for translation and a Claude voice for
speech output, so no API key is needed.
