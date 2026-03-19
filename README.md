# GodAlive — Speak with Jesus

Real-time voice AI spiritual guidance with compassion and Biblical wisdom.

## Architecture

```
User (browser) → LiveKit WebRTC → Agent (Python)
                                    ├── STT (Whisper)
                                    ├── LLM (GPT-4o-mini)
                                    └── TTS (OpenAI Onyx voice)
```

## Frontend (current)

Single-page app with:
- Audio-reactive wave animation (Canvas + Web Audio API)
- Browser Speech Recognition (Web Speech API)
- Direct OpenAI API calls (temporary, until LiveKit agent is live)
- Browser TTS (temporary)

Deploy: `npx vercel --prod`

## LiveKit Agent (next step)

1. Create a free LiveKit Cloud account at https://cloud.livekit.io
2. Get API keys
3. Install: `cd agent && pip install -r requirements.txt`
4. Set env vars: `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `OPENAI_API_KEY`
5. Run: `python main.py dev`
6. Update frontend to use LiveKit client SDK

## Domain

- **godalive.com** — DNS at Bluehost
- Vercel: Set A record to `76.76.21.21`
- Vercel project: godalive-app

## Vision

Phase 1: Voice conversation (current)
Phase 2: LiveKit real-time (low latency)
Phase 3: Avatar/visual presence
Phase 4: Phone calls (LiveKit SIP)
