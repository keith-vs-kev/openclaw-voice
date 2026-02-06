# 🐾 ClawChat (OpenClaw Voice)

Real-time full-duplex voice chat with [OpenClaw](https://github.com/keith-vs-kev) agents via WebRTC + [Pipecat](https://github.com/pipecat-ai/pipecat).

Talk to your AI agent like a phone call — no push-to-talk, no turn-taking. Just speak.

## How It Works

Your browser connects over WebRTC. Audio flows through a Pipecat pipeline that handles speech-to-text, routes the text to an OpenClaw agent (with full memory, tools, and personality), then streams the response back as speech.

```mermaid
graph LR
    A[🎤 Browser Mic] --> B[WebRTC Transport]
    B --> C[Silero VAD]
    C --> D[Deepgram STT]
    D --> E[OpenClaw Gateway<br/>openclaw:kev]
    E --> F[Cartesia TTS]
    F --> G[WebRTC Transport]
    G --> H[🔊 Browser Speaker]
```

Because it routes through the OpenClaw Gateway, the voice agent has the **same memory, tools, and personality** as your text-based agent. Change `GATEWAY_MODEL` to talk to any agent in your OpenClaw setup (e.g. `openclaw:kev`, `openclaw:rex`).

## Prerequisites

- Python 3.12+
- An [OpenClaw](https://github.com/keith-vs-kev) gateway running
- [Deepgram](https://deepgram.com) API key (free tier: 200 hours)
- [Cartesia](https://cartesia.ai) API key

## Setup

```bash
# Clone
git clone https://github.com/keith-vs-kev/openclaw-voice.git
cd openclaw-voice

# Virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Dependencies
pip install -r requirements.txt

# Configuration
cp .env.example .env
# Edit .env with your API keys

# Generate self-signed SSL certs (required for browser mic access)
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem \
  -days 365 -nodes -subj '/CN=localhost'

# Run
python server.py
```

Open `https://localhost:8765` in your browser (accept the self-signed cert warning), click **Connect**, and start talking.

## Configuration

| Variable | Description | Default |
|---|---|---|
| `GATEWAY_URL` | OpenClaw gateway URL | `http://localhost:18789` |
| `GATEWAY_API_KEY` | Gateway API key | — |
| `GATEWAY_MODEL` | Agent to talk to | `openclaw:kev` |
| `DEEPGRAM_API_KEY` | Deepgram STT API key | — |
| `CARTESIA_API_KEY` | Cartesia TTS API key | — |
| `CARTESIA_VOICE_ID` | Cartesia voice ID | British male default |
| `HOST` | Server bind address | `0.0.0.0` |
| `PORT` | Server port | `8765` |

## Architecture

- **Transport:** [Pipecat SmallWebRTCTransport](https://github.com/pipecat-ai/pipecat) — browser-native WebRTC, no extra servers
- **VAD:** Silero — full-duplex voice activity detection (no push-to-talk needed)
- **STT:** Deepgram Nova-2 (streaming, interim results)
- **LLM:** OpenClaw Gateway (OpenAI-compatible `/v1/chat/completions`)
- **TTS:** Cartesia Sonic-3 (streaming, 24kHz)
- **Frontend:** Single-page HTML/JS served by the same FastAPI server
- **SSL:** Required for `getUserMedia` — self-signed certs work for local dev

## License

MIT
