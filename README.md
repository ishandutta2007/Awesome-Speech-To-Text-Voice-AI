# Awesome-Speech-To-Text-Voice-AI

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Speech-to-Text & Voice AI" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/badge/Updated-Dec%202026-blue?style=flat-square" alt="Updated"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Speech-to-Text & Voice AI** market is estimated at **$18.5B in 2024**, projected to reach **$55B+ by 2030** (CAGR ~20%). The sector is **moderately concentrated** — dominated by a few hyperscalers (Google, Amazon, Microsoft, OpenAI) and specialist leaders (Deepgram, AssemblyAI, ElevenLabs, Speechmatics) — but with a vibrant open-source ecosystem (Whisper, Coqui, Pipecat, LiveKit) enabling private, low-latency deployments. No single "winner-take-all"; differentiation centers on latency, accuracy, language coverage, and developer experience.

---

## ☁️ SaaS/Hosted Platforms

| # | Platform | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Valuation/Revenue) | Key Capabilities |
|---|----------|------------------------|-------------------|----------------------------------|------------------|
| 1 | **Google Cloud Speech-to-Text** | $0.006/min (Chirp); $1.44/hr (V2) | 60 min/month free forever | **$2.1T** (Alphabet) | 125+ langs, streaming, medical/telephony models, noise robustness |
| 2 | **Amazon Transcribe** | $0.024/min (batch); $0.048/min (streaming) | 60 min/month free for 12 months | **$1.9T** (Amazon) | Real-time, call analytics, custom LM, PII redaction |
| 3 | **Microsoft Azure AI Speech** | $1/hr (standard); $1.40/hr (custom) | 5 hrs/month free forever | **$3.1T** (Microsoft) | 100+ langs, real-time, custom neural voice, speaker diarization |
| 4 | **OpenAI Audio & Realtime API** | $0.006/min (Whisper); $0.06/min (GPT-4o Realtime) | $5 free credit (trial) | **$157B** (valuation) | Whisper STT, TTS, multimodal Realtime API, low-latency voice agents |
| 5 | **ElevenLabs** | $5/mo (30k chars); $22/mo (100k chars) | 10k chars/month free forever | **$1.1B** (valuation, 2024) | Neural TTS, voice cloning, dubbing, Scribe ASR, conversational agents |
| 6 | **Deepgram** | $0.0043/min (Nova-2); $0.0077/min (Nova-3) | $200 free credit (trial) | **$1.2B** (valuation, 2024) | Nova STT, Aura TTS, Voice Agent APIs, ultra-low latency |
| 7 | **AssemblyAI** | $0.01/sec (Core); $0.015/sec (Nano) | 100 hrs free (trial) | **$1.5B** (valuation, 2024) | LeMUR audio intelligence, PII redaction, sentiment, speaker labels |
| 8 | **Speechmatics** | $0.008/min (batch); $0.012/min (realtime) | 8 hrs/month free forever | **$450M** (valuation) | 50+ langs, accent inclusivity, on-premise option, real-time diarization |
| 9 | **Rev AI** | $0.035/min (async); $0.075/min (streaming) | 5 hrs free (trial) | **$200M+** (revenue) | High-accuracy async/streaming, topic extraction, sentiment |
| 10 | **Gladia** | $0.006/min (batch); $0.012/min (realtime) | 10 hrs free (trial) | **$100M+** (valuation) | Real-time multilingual translation, virtual meetings, contact centers |
| 11 | **Oracle OCI Speech** | $0.005/min (batch); $0.01/min (streaming) | 5 hrs/month free forever | **$470B** (Oracle) | Enterprise ASR, custom vocabulary, speaker diarization, punctuation |

> **Sorting:** By company valuation (descending). Hyperscalers (Google, Amazon, Microsoft, Oracle) lead by market cap; pure-play Voice AI unicorns (OpenAI, AssemblyAI, Deepgram, ElevenLabs) follow; specialized ASR/TTS vendors round out the list.

---

## 🔓 Open-Source GitHub Projects

| GitHub_Stars | Project | Description | Primary Focus |
|-------|---------|-------------|---------------|
| [![openai/whisper](https://img.shields.io/github/stars/openai/whisper?style=social&color=white)](https://github.com/openai/whisper/stargazers) | **[OpenAI Whisper](https://github.com/openai/whisper)** | Foundational multilingual ASR & speech translation (680k+ hrs training) | ASR / Translation |
| [![ggerganov/whisper.cpp](https://img.shields.io/github/stars/ggerganov/whisper.cpp?style=social&color=white)](https://github.com/ggerganov/whisper.cpp/stargazers) | **[whisper.cpp](https://github.com/ggerganov/whisper.cpp)** | Zero-dep C/C++ port for fast local/edge inference (CPU, Apple Silicon, CUDA, mobile) | ASR / Edge |
| [![SYSTRAN/faster-whisper](https://img.shields.io/github/stars/SYSTRAN/faster-whisper?style=social&color=white)](https://github.com/SYSTRAN/faster-whisper/stargazers) | **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** | CTranslate2 reimplementation: 4× faster, INT8 quantization, lower VRAM | ASR / Speed |
| [![m-bain/whisperX](https://img.shields.io/github/stars/m-bain/whisperX?style=social&color=white)](https://github.com/m-bain/whisperX/stargazers) | **[WhisperX](https://github.com/m-bain/whisperX)** | Forced alignment for word-level timestamps, VAD, speaker diarization pipeline | ASR + Diarization |
| [![coqui-ai/TTS](https://img.shields.io/github/stars/coqui-ai/TTS?style=social&color=white)](https://github.com/coqui-ai/TTS/stargazers) | **[Coqui TTS](https://github.com/coqui-ai/TTS)** | XTTS v2, VITS, Bark — zero-shot cross-lingual voice cloning from short samples | TTS / Voice Clone |
| [![NVIDIA/NeMo](https://img.shields.io/github/stars/NVIDIA/NeMo?style=social&color=white)](https://github.com/NVIDIA/NeMo/stargazers) | **[NVIDIA NeMo](https://github.com/NVIDIA/NeMo)** | Enterprise-grade Conformer, Parakeet, Canary ASR + TTS + diarization toolkit | ASR / TTS / Diarization |
| [![pyannote/pyannote-audio](https://img.shields.io/github/stars/pyannote/pyannote-audio?style=social&color=white)](https://github.com/pyannote/pyannote-audio/stargazers) | **[pyannote.audio](https://github.com/pyannote/pyannote-audio)** | Neural speaker diarization, VAD, overlapped speech detection | Diarization / VAD |
| [![snipsco/Silero-VAD](https://img.shields.io/github/stars/snipsco/Silero-VAD?style=social&color=white)](https://github.com/snipsco/Silero-VAD/stargazers) | **[Silero VAD](https://github.com/snipsco/Silero-VAD)** | Enterprise-grade VAD, <1ms/chunk on CPU, real-time speech segmentation | VAD |
| [![rhasspy/piper](https://img.shields.io/github/stars/rhasspy/piper?style=social&color=white)](https://github.com/rhasspy/piper/stargazers) | **[Piper](https://github.com/rhasspy/piper)** | Fast local neural TTS (VITS + ONNX), optimized for Raspberry Pi / edge | TTS / Edge |
| [![hexgrad/kokoro](https://img.shields.io/github/stars/hexgrad/kokoro?style=social&color=white)](https://github.com/hexgrad/kokoro/stargazers) | **[Kokoro TTS](https://github.com/hexgrad/kokoro)** | 82M-param ultra-fast open-weights TTS, natural synthesis at low compute | TTS / Speed |
| [![fishaudio/fish-speech](https://img.shields.io/github/stars/fishaudio/fish-speech?style=social&color=white)](https://github.com/fishaudio/fish-speech/stargazers) | **[Fish Speech](https://github.com/fishaudio/fish-speech)** | Next-gen multilingual TTS + zero-shot voice cloning, expressive prosody | TTS / Voice Clone |
| [![2noise/ChatTTS](https://img.shields.io/github/stars/2noise/ChatTTS?style=social&color=white)](https://github.com/2noise/ChatTTS/stargazers) | **[ChatTTS](https://github.com/2noise/ChatTTS)** | Generative TTS optimized for dialogue, laughter/pause control, conversational agents | TTS / Conversational |
| [![pipecat-ai/pipecat](https://img.shields.io/github/stars/pipecat-ai/pipecat?style=social&color=white)](https://github.com/pipecat-ai/pipecat/stargazers) | **[Pipecat](https://github.com/pipecat-ai/pipecat)** | Python framework for real-time multimodal voice agents (VAD+ASR+LLM+TTS over WebRTC) | Voice Agent Framework |
| [![livekit/agents](https://img.shields.io/github/stars/livekit/agents?style=social&color=white)](https://github.com/livekit/agents/stargazers) | **[LiveKit Agents](https://github.com/livekit/agents)** | Programmable ultra-low-latency voice/video agents, turn detection, WebRTC transport | Voice Agent Framework |
| [![vocodehq/vocode](https://img.shields.io/github/stars/vocodehq/vocode?style=social&color=white)](https://github.com/vocodehq/vocode/stargazers) | **[Vocode](https://github.com/vocodehq/vocode)** | Developer library for voice LLM apps (phone, Zoom, browser streams) | Voice Agent Framework |
| [![espnet/espnet](https://img.shields.io/github/stars/espnet/espnet?style=social&color=white)](https://github.com/espnet/espnet/stargazers) | **[ESPnet](https://github.com/espnet/espnet)** | End-to-end speech toolkit: ASR, TTS, ST, voice conversion, enhancement | Full Stack |
| [![kaldi-asr/kaldi](https://img.shields.io/github/stars/kaldi-asr/kaldi?style=social&color=white)](https://github.com/kaldi-asr/kaldi/stargazers) | **[Kaldi](https://github.com/kaldi-asr/kaldi)** | Industry-standard C++ speech recognition research toolkit | ASR / Research |
| [![alphacep/vosk-api](https://img.shields.io/github/stars/alphacep/vosk-api?style=social&color=white)](https://github.com/alphacep/vosk-api/stargazers) | **[Vosk](https://github.com/alphacep/vosk-api)** | Lightweight offline ASR, 20+ langs, 50MB models for mobile/embedded | ASR / Mobile |
| [![usefulsensors/moonshine](https://img.shields.io/github/stars/usefulsensors/moonshine?style=social&color=white)](https://github.com/usefulsensors/moonshine/stargazers) | **[Moonshine](https://github.com/usefulsensors/moonshine)** | Fast compact ASR for real-time on-device transcription | ASR / Edge |
| [![FunAudioLLM/SenseVoice](https://img.shields.io/github/stars/FunAudioLLM/SenseVoice?style=social&color=white)](https://github.com/FunAudioLLM/SenseVoice/stargazers) | **[SenseVoice](https://github.com/FunAudioLLM/SenseVoice)** | Multilingual foundation model: ASR, emotion recognition, audio event detection | ASR / Audio Understanding |
| [![myshell-ai/MeloTTS](https://img.shields.io/github/stars/myshell-ai/MeloTTS?style=social&color=white)](https://github.com/myshell-ai/MeloTTS/stargazers) | **[MeloTTS](https://github.com/myshell-ai/MeloTTS)** | High-quality multilingual TTS, real-time CPU inference | TTS / Speed |
| [![styletts2/StyleTTS2](https://img.shields.io/github/stars/styletts2/StyleTTS2?style=social&color=white)](https://github.com/styletts2/StyleTTS2/stargazers) | **[StyleTTS 2](https://github.com/styletts2/StyleTTS2)** | Human-level TTS via style diffusion & adversarial training | TTS / Quality |
| [![Rikorose/DeepFilterNet](https://img.shields.io/github/stars/Rikorose/DeepFilterNet?style=social&color=white)](https://github.com/Rikorose/DeepFilterNet/stargazers) | **[DeepFilterNet](https://github.com/Rikorose/DeepFilterNet)** | Real-time speech enhancement & noise suppression (pre-ASR) | Enhancement |
| [![AI4Bharat/IndicWhisper](https://img.shields.io/github/stars/AI4Bharat/IndicWhisper?style=social&color=white)](https://github.com/AI4Bharat/IndicWhisper/stargazers) | **[IndicWhisper / IndicTTS](https://github.com/AI4Bharat/IndicWhisper)** | ASR & TTS for Indian languages & regional dialects | Multilingual (Indic) |
| [![whisperlive/whisperlive](https://img.shields.io/github/stars/whisperlive/whisperlive?style=social&color=white)](https://github.com/whisperlive/whisperlive/stargazers) | **[WhisperLive](https://github.com/whisperlive/whisperlive)** | Real-time streaming transcription server (faster-whisper + whisper.cpp) | Streaming ASR |

> **Sorting:** By GitHub_Stars (descending). Stars_Badges link to each repo's stargazers page. `style=social` badges show live counts.

---

## 🛠️ Frameworks for Building Custom Systems

Combine best-in-class open-source components for a complete **private, low-latency Speech-to-Text & Voice AI stack**:

| Layer | Recommended Components |
|-------|------------------------|
| **Noise Suppression & Segmentation** | Silero VAD + DeepFilterNet |
| **Real-Time ASR & Speaker Diarization** | faster-whisper + pyannote.audio |
| **Low-Latency Neural Voice Synthesis** | Kokoro TTS or Piper |
| **Conversational Turn-Taking & LLM Orchestration** | Pipecat or LiveKit Agents |

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit** entries in `README.md` (follow existing table format)
3. Include: **name**, **link**, **1–2 sentence description**, **category** (SaaS / open-source), and for SaaS: **pricing**, **free tier**, **company valuation**
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## 📜 Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Pricing, free tiers, and valuations are **approximate** and subject to change. Verify on vendor sites before making decisions.
- Open-source Stars_Counts are live via badges and update automatically.

---

## ❤️ Support

If this curated list saves you research time, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to build your own curated list
- 📢 **Sharing** with colleagues and on social media
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and growing! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Speech-To-Text-Voice-AI&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Speech-To-Text-Voice-AI&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Speech-To-Text-Voice-AI&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Speech-To-Text-Voice-AI&type=date&legend=top-left)
