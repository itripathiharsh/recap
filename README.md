<p align="center">
  <img src="dashboard/public/landing-footer-logo.png" alt="recap" width="260">
</p>

<p align="center">
  <b>Records your Google Meet, understands Hinglish, and writes the minutes.</b><br>
  A self-hosted meeting assistant: it joins on schedule, transcribes mixed Hindi and English, names the speakers, and lists decisions and action items.
</p>

<p align="center">
  <a href="https://recap-meet.vercel.app/"><b>Website</b></a> ·
  <a href="#quickstart"><b>Quickstart</b></a> ·
  <a href="#architecture"><b>Architecture</b></a> ·
  <a href="#limitations"><b>Limitations</b></a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white">
  <img alt="Next.js 14" src="https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white">
  <img alt="Gemini and Groq" src="https://img.shields.io/badge/AI-Gemini%20%2B%20Groq-4285F4">
</p>

<p align="center">
  <img src="docs/images/landing.png" width="820" alt="recap website">
</p>

> **Ask before you record.** Tell everyone in the meeting and get their consent. In many places the law requires it.

## What it does

- **Joins by itself.** A headless browser enters the scheduled Google Meet and records the audio.
- **Handles real Hinglish.** Speech is written the way people speak it, in Roman script, instead of being forced into English.
- **Knows who said what.** Voice separation is matched with Meet's participant list and the conversation to replace `SPEAKER_01` with a name. You can correct a name in one click.
- **Writes useful minutes.** Summary, decisions, open questions, and action items with owner and deadline.
- **Keeps going when a service fails.** Transcription moves from Gemini to Groq Whisper to a local Whisper model.
- **Cleans up.** Audio is deleted after a set number of days (7 by default); transcripts and minutes stay in your own database.

## Architecture

```mermaid
flowchart LR
    U([You]) --> D[Next.js dashboard]
    D <--> DB[(Supabase<br>meetings, transcripts, minutes)]
    DB -- due meetings --> S[Scheduler<br>or GitHub Actions]
    subgraph Worker["Worker (Linux, Python)"]
        S --> J[Join and record<br>Playwright + FFmpeg]
        J --> F{Enough<br>speech?}
        F -- yes --> T[Speech to text]
        F -- yes --> P[Speaker separation<br>pyannote]
        T --> M[Merge]
        P --> M
        M --> N[Match names]
        N --> O[Write minutes]
    end
    O --> DB
    O --> E[Email delivery]
```

Speech to text tries **Gemini 2.5 Flash**, then **Groq Whisper Large v3**, then **faster-whisper** on the machine itself.

| Folder | What's inside |
|---|---|
| `src/` | The Python worker: joining, recording, speech to text, speakers, minutes, delivery |
| `dashboard/` | The Next.js web app and landing page |
| `prompts/` | Prompts for minutes and speaker names |
| `supabase/migrations/` | Tables and row-level security rules |
| `.github/workflows/` | Runs the recorder on GitHub Actions, without a server |
| `systemd/` | Services for running it all day on a Linux machine |

## Quickstart

You need Ubuntu 22.04 or newer (WSL2 works), Python 3.11, Node.js, a [Supabase](https://supabase.com) project, and keys for Gemini, Groq and Hugging Face.

1. **Install**
   ```bash
   sudo apt-get install -y ffmpeg pulseaudio xvfb
   git clone https://github.com/itripathiharsh/recap.git && cd recap
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt && playwright install chromium
   ```
2. **Configure.** Copy `.env.example` to `.env` and fill it in. At least:

   | Variable | For |
   |---|---|
   | `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Database. The service role key must stay on the worker |
   | `GEMINI_API_KEY`, `GROQ_API_KEY` | Transcription and minutes. A second key of each is optional |
   | `HUGGINGFACE_TOKEN` | Speaker separation. Accept the terms of `pyannote/speaker-diarization-3.1` first |

   Then apply the SQL files in `supabase/migrations/` to your project.
3. **Run** the worker, and the dashboard in a second terminal
   ```bash
   pulseaudio --start; export DISPLAY=:99; Xvfb :99 -screen 0 1280x720x24 &
   python -m src.scheduler
   ```
   ```bash
   cd dashboard && npm install && npm run dev
   ```

Open http://localhost:3000, add a meeting link, and the worker joins when it starts.

## Tests

```bash
pytest
cd dashboard && node --test "src/lib/*.test.mjs"
```

## Limitations

- **Google Meet only.** Zoom and Teams are not supported.
- **Someone may need to admit the bot**, and a change to Meet's page can break joining until the code is updated.
- **Meetings are processed in the cloud.** Audio and transcripts go to Google or Groq. `STT_PROVIDER=whisper` tries the local model first, but still falls back to the cloud if it fails, and the minutes always use a cloud model.
- **Free tiers have limits.** Long or frequent meetings can run out of quota.
- **Names can be wrong** when people sound alike or talk over each other. Check the minutes before sharing them.
- **GitHub Actions can start late.** Its schedule checks every 10 minutes and is not exact; use your own machine when timing matters.

## Roadmap

- [ ] Announce the recording in the meeting chat
- [ ] Zoom and Microsoft Teams
- [ ] Measure Hinglish accuracy on a public test set

## License

MIT
