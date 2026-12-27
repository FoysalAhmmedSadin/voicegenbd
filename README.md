# VoiceGen BD

Generate natural Bangla voice from a script using your own Gemini API key — with matching subtitles.

**Live site: https://foysalahmmedsadin.github.io/voicegenbd/**

## Features

- 30 prebuilt voice characters (male & female), each with an instant built-in preview sample — no API key needed to listen
- 8 voice modes: Normal, Enthusiastic, Calm, Serious, Documentary, Mystery, Horror Story, Storytelling
- 4 speeds: Slow, Normal, Slightly Fast, Fast
- Download audio (MP3/WAV) and subtitle (SRT/TXT) with the same file name — separately or together as ZIP
- Multiple Character Voice: add up to 6 characters, each with its own prompt, voice, mode and speed, and generate one conversation audio with matching subtitles
- Clone your own voice with in-browser microphone recording (with consent recording)
- Voice Editor: record or upload and clean noise in the browser, then download or send to clone
- Auto Model: automatically selects the newest Gemini TTS model available on your key

## How to use

1. Open the live site: https://foysalahmmedsadin.github.io/voicegenbd/
2. Go to **Settings & Guide** and paste your own Gemini API key. It is saved only in your browser (localStorage) — never sent anywhere except Google's Gemini API.
3. Write your Bangla script, pick a voice, mode and speed, and press **Generate**.
4. Rename the output and download the audio and subtitle.

## Privacy

There is no server and no login. Your API key, recordings and generated audio stay in your browser. Voice cloning uses Google's Gemini Voices API with your own key and requires a same-speaker consent recording.

## Tech

Single static `index.html` (samples embedded), deployed with GitHub Pages via GitHub Actions.
