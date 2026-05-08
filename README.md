# LiveScribe

**Live meeting transcription in your browser. Zero install. One API key.**

Capture audio from any browser tab — Google Meet, Zoom, Teams, YouTube — and get a rolling transcript powered by [Groq Whisper](https://console.groq.com). When the meeting ends, save a timestamped Markdown note in one click.

---

## How it works

1. Open `index.html` in Chrome (or any Chromium browser)
2. Paste your [free Groq API key](https://console.groq.com)
3. Open your meeting in another tab
4. Click **Start Capture** → select the meeting tab → check **"Share tab audio"**
5. Transcript appears live every ~12 seconds
6. Click **End & Save as .md** for a timestamped note

That's it. No server, no backend, no signup beyond the Groq key.

---

## Features

- **Zero install** — single HTML file, runs entirely in the browser
- **Live transcript** — chunks appear every ~12s via Groq Whisper
- **Any tab** — works with Google Meet, Zoom web, Teams web, or any tab with audio
- **Language hint** — set `en`, `vi`, `ja`, `fr`… for more accurate results. Leave blank for auto-detect
- **Model selector** — `whisper-large-v3` (best quality) or `whisper-large-v3-turbo` (faster, lower quota cost)
- **Copy shortcuts** — Last 30s, Last 5 min, or full transcript — paste straight into your AI assistant
- **Markdown export** — saves a clean `.md` note with timestamps and an Action Items section
- **API key persisted** — stored in `localStorage`, never leaves your browser except to Groq

---

## Requirements

| Requirement | Notes |
|---|---|
| Browser | Chrome 107+ or any Chromium browser (tab audio capture API required) |
| Groq API key | Free tier at [console.groq.com](https://console.groq.com) — no credit card needed |

> **Firefox / Safari:** Tab audio capture (`getDisplayMedia` with audio) is only supported in Chromium-based browsers.

---

## Getting a free Groq API key

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up (free, no credit card)
3. Go to **API Keys** → **Create API Key**
4. Copy the key (starts with `gsk_…`)

Free tier includes generous Whisper usage — more than enough for daily meetings.

---

## Privacy

- Audio chunks are sent **only** to Groq's transcription API
- Nothing is stored on any server
- The API key is stored in your browser's `localStorage` — it never leaves your machine except in the `Authorization` header sent to Groq
- Review [Groq's privacy policy](https://groq.com/privacy-policy/) for their data handling

---

## Usage tips

**For best accuracy:**
- Set the language field to your meeting's primary language (`en`, `vi`, `ja`, etc.)
- Use `whisper-large-v3` for mixed-language or accented speech
- Use `whisper-large-v3-turbo` if you hit rate limits on the free tier

**During the meeting:**
- Use **Copy Last 30s** to grab recent context and paste into ChatGPT / Claude for live questions
- Use **Copy Last 5 min** before a topic change to feed your AI a summary window

**After the meeting:**
- **End & Save as .md** downloads a file like `2026-05-08-quarterly-review.md`
- Open in Obsidian, Notion, or any Markdown editor
- Fill in the **Action Items** section

---

## License

MIT — fork, modify, use freely.
