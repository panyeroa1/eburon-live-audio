Name: eburon-live-audio
Purpose: Real-time multilingual STT → Translation (Gemma 3) → TTS (Coqui)


---

🧭 MILESTONE 1 — BOOTSTRAP & FOUNDATION (MVP-0)

Goal: Project runs locally, health endpoint works.

Issues

1. Init repository & structure

/server

/scripts

/tests

bootstrap.sh

requirements.txt

.env.example



2. Bootstrap system dependencies

ffmpeg

python3.10+

venv

build-essential

curl / git



3. Python environment

Pin dependency versions

Validate pip install -r requirements.txt



4. Install & validate Ollama

Auto-install if missing

ollama serve background process

Pull model: gemma3:1b



5. Health endpoint

GET /health

Validate:

Whisper model loaded

Ollama reachable

Coqui model loaded





✅ Exit criteria:
curl /health returns OK with all components initialized.


---

🎙️ MILESTONE 2 — SPEECH-TO-TEXT (STT)

Goal: Reliable transcription from uploaded audio and live streams.

Issues

1. Integrate faster-whisper

Default model: base

ENV overrides supported

CPU first, CUDA optional



2. REST STT endpoint

POST /stt

Input: WAV (any SR)

Output:

{ "text": "...", "language": "xx", "duration": 1.23 }



3. Audio normalization

Mono

Resample → 16kHz

PCM16 → float32



4. VAD tuning

Enable vad_filter=True

Validate segmentation quality



5. Latency benchmark

Log STT processing time

Define acceptable thresholds




✅ Exit criteria:
Known test WAV transcribes correctly with detected language.


---

🌍 MILESTONE 3 — TRANSLATION (LLM / GEMMA 3)

Goal: Idiomatic, locale-aware translation via Ollama.

Issues

1. Ollama client

POST /api/chat

Timeout + retry logic



2. Translation endpoint

POST /translate

Input:

{ "text": "...", "source_lang": "auto", "target_lang": "en" }



3. Strict system prompt

No explanations

Preserve idioms

Natural target language



4. Locale normalization

tl-PH → Tagalog (PH)

nl-BE → Flemish Dutch

Configurable mapping table



5. Failure fallback

Empty output → retry once

Second failure → return original text




✅ Exit criteria:
Multi-language samples translate naturally without meta text.


---

🔊 MILESTONE 4 — TEXT-TO-SPEECH (COQUI)

Goal: Fast, clean TTS output suitable for live playback.

Issues

1. Integrate Coqui TTS

Load model once at startup

CPU default, GPU optional



2. TTS endpoint

POST /tts

Input: { "text": "..." }

Output: base64 WAV + SR



3. Sentence chunking

Max chars per chunk

Clean joins (no pops/clicks)



4. Audio format policy

Decide: native SR vs resample to 16k

Document decision



5. Latency profiling

Measure TTS time per sentence




✅ Exit criteria:
Returned WAV plays cleanly and consistently.


---

🔁 MILESTONE 5 — REAL-TIME PIPELINE (CORE)

Goal: End-to-end live audio streaming.

Issues

1. WebSocket endpoint

WS /ws/live



2. Protocol definition

Config message

Audio frames (PCM16 16k)

Server events:

vad

final_stt

final_translation

final_tts




3. VAD-based segmentation

Silence cutoff

Min utterance length

Max utterance duration



4. Pipeline orchestration

STT → Translate → TTS

Sequential, single speaker enforced



5. Backpressure handling

Prevent buffer explosion

Drop audio if client floods




✅ Exit criteria:
Live mic → spoken translation audio works end-to-end.


---

🚀 MILESTONE 6 — PERFORMANCE & HARDENING

Goal: Production-ready stability.

Issues

1. Concurrency limits

REST + WS caps

Per-client limits



2. Structured logging

Request ID

Stage timings



3. Timeouts

Ollama

STT

TTS



4. Optional caching

Common phrases TTS cache



5. Memory monitoring

Whisper + Coqui footprint





---

🧪 MILESTONE 7 — TESTING & QA

Goal: Confidence before deployment.

Issues

1. Smoke tests

Health

STT

Translate

TTS



2. WebSocket integration test

Simulated PCM stream

Validate final events



3. Regression audio samples

Keep golden WAV files





---

🧱 MILESTONE 8 — DEPLOYMENT

Goal: Always-on service.

Issues

1. Systemd services

ollama.service

eburon-live-audio.service



2. Nginx reverse proxy

HTTP + WS

TLS ready



3. Firewall rules

Local bind

Proxy exposure only





---

🔐 MILESTONE 9 — COMPLIANCE & POLISH

Goal: Safe, auditable release.

Issues

1. License review

Whisper

Gemma

Coqui models



2. Config hardening

No secrets in repo

.env only



3. Docs

API usage

WebSocket protocol

Audio format rules
