# Awesome-Speech-To-Text-Voice-AI

# Top Speech-to-Text & Voice AI Tools Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Automatic Speech Recognition (ASR), Real-Time Transcription, Text-to-Speech (TTS), Speaker Diarization, Voice Cloning & Conversational Voice Agents*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Speech-to-Text & Voice AI**. These systems power real-time and batch Automatic Speech Recognition (ASR), word-level timestamping, speaker diarization, neural Text-to-Speech (TTS), voice activity detection (VAD), and ultra-low-latency conversational voice agents.

**Examples** include Oracle Speech, Deepgram, AssemblyAI, OpenAI Whisper, ElevenLabs, Google Cloud Speech-to-Text, Amazon Transcribe, Rev AI, Speechmatics, and Gladia (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for Whisper-based ASR engines, C++/GPU high-speed transcription servers, speaker diarization pipelines, neural TTS and voice cloning models, and real-time WebRTC voice agent frameworks — ideal for AI engineers, speech researchers, and developers building private, low-latency voice interfaces.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Cloud Infrastructure (OCI) Speech](https://oracle.com)**  
  Enterprise cloud ASR service converting audio and video files into accurate, punctuated transcripts with timestamps, speaker diarization, and custom vocabulary support.

- **[Deepgram](https://deepgram.com)**  
  High-speed voice AI platform offering Nova speech-to-text, Aura text-to-speech, and Voice Agent APIs engineered for ultra-low-latency real-time streaming.

- **[AssemblyAI](https://assemblyai.com)**  
  Developer-first Speech AI API providing production-grade transcription, speaker labels, PII redaction, sentiment analysis, and LeMUR audio intelligence.

- **[OpenAI Audio & Realtime API (Whisper / GPT-4o Audio)](https://openai.com)**  
  Cloud speech-to-text, text-to-speech, and multimodal speech-to-speech Realtime API for low-latency conversational voice assistants.

- **[ElevenLabs](https://elevenlabs.io)**  
  Leading generative voice AI platform specializing in lifelike neural Text-to-Speech, voice cloning, AI dubbing, Scribe ASR, and conversational agents.

- **[Google Cloud Speech-to-Text](https://google.com)**  
  Managed Google AI service powered by Chirp foundation models supporting 125+ languages, streaming recognition, noise robustness, and medical/telephony models.

- **[Amazon Transcribe](https://amazon.com)**  
  AWS managed automatic speech recognition service featuring real-time streaming, call analytics, custom language models, and automatic PII redaction.

- **[Rev AI](https://rev.ai)**  
  Enterprise speech-to-text and audio intelligence API delivering high-accuracy asynchronous and streaming transcription with topic extraction and sentiment scoring.

- **[Speechmatics](https://speechmatics.com)**  
  Autonomous speech recognition platform known for broad accent/dialect inclusivity across 50+ languages, real-time diarization, and on-premise deployment options.

- **[Gladia](https://gladia.io)**  
  Real-time audio intelligence and transcription API optimized for virtual meetings, contact centers, and live multilingual translation with sub-second latency.

## Open-Source GitHub Projects

- **[OpenAI Whisper](https://github.com)**  
  Foundational open-source multilingual Automatic Speech Recognition (ASR) and speech translation model trained on 680,000+ hours of diverse audio.

- **[faster-whisper](https://github.com)**  
  High-speed reimplementation of OpenAI Whisper using CTranslate2, delivering up to 4x faster transcription with lower GPU/CPU memory usage and INT8 quantization.

- **[whisper.cpp](https://github.com)**  
  Zero-dependency C/C++ port of OpenAI Whisper enabling fast local and edge inference across CPUs, Apple Silicon, CUDA, and mobile devices.

- **[WhisperX](https://github.com)**  
  Open-source ASR pipeline extending Whisper with forced phoneme alignment for accurate word-level timestamps, Voice Activity Detection (VAD), and speaker diarization.

- **[WhisperLiveKit / WhisperLive](https://github.com)**  
  Real-time, low-latency streaming transcription server built atop faster-whisper and whisper.cpp for live microphone and WebRTC audio feeds.

- **[NVIDIA NeMo (ASR & Speech Toolkit)](https://github.com)**  
  Enterprise-grade open-source conversational AI framework featuring state-of-the-art Conformer, Parakeet, and Canary ASR models alongside diarization and TTS.

- **[ESPnet](https://github.com)**  
  Comprehensive end-to-end open-source speech processing toolkit covering ASR, Text-to-Speech, speech translation, voice conversion, and speech enhancement.

- **[Kaldi](https://github.com)**  
  Industry-standard open-source speech recognition research toolkit written in C++ powering classical and hybrid acoustic/language modeling pipelines.

- **[Vosk](https://github.com)**  
  Lightweight, offline open-source speech recognition toolkit supporting 20+ languages with small 50MB models ideal for mobile, Raspberry Pi, and embedded devices.

- **[Coqui TTS (`coqui-ai/TTS` / `idiap/coqui-ai-TTS`)](https://github.com)**  
  Popular open-source deep learning toolkit for Text-to-Speech (XTTS, VITS, Bark) supporting zero-shot cross-lingual voice cloning from short audio samples.

- **[Piper](https://github.com)**  
  Fast, local neural Text-to-Speech system built on VITS and ONNX Runtime, optimized to run smoothly on edge hardware like Raspberry Pi.

- **[Kokoro TTS (`hexgrad/kokoro`)](https://github.com)**  
  Lightweight, ultra-fast open-weights 82M-parameter Text-to-Speech model delivering natural-sounding speech synthesis at a fraction of typical compute costs.

- **[Fish Speech](https://github.com)**  
  Next-generation open-source multilingual Text-to-Speech and zero-shot voice cloning engine featuring fast inference and expressive prosody control.

- **[ChatTTS](https://github.com)**  
  Open-source generative Text-to-Speech model optimized specifically for dialogue scenarios, fine-grained laughter/pause control, and conversational agents.

- **[pyannote.audio](https://github.com)**  
  Leading open-source Python toolkit for neural speaker diarization ("who spoke when"), voice activity detection, and overlapped speech detection.

- **[Silero VAD](https://github.com)**  
  Pre-trained, enterprise-grade open-source Voice Activity Detector (VAD) running in under 1ms per audio chunk on CPU for real-time speech segmentation.

- **[Pipecat](https://github.com)**  
  Open-source Python framework for building real-time multimodal and conversational voice AI agents connecting VAD, ASR, LLMs, and TTS over WebRTC/WebSockets.

- **[LiveKit Agents](https://github.com)**  
  Open-source framework for building programmable, ultra-low-latency voice and video AI agents with built-in turn detection, interruption handling, and WebRTC transport.

- **[Vocode](https://github.com)**  
  Open-source developer library for building voice-based LLM applications across phone calls, Zoom meetings, and browser audio streams.

- **[IndicTrans2 / AI4Bharat IndicWhisper & IndicTTS](https://github.com)**  
  Open-source speech recognition and synthesis models built specifically for Indian languages and regional dialects.

### Additional Strong Open-Source Options

- **[Moonshine (Useful Sensors)](https://github.com)** for fast, compact open-source ASR models engineered specifically for real-time on-device transcription.
- **[SenseVoice (FunAudioLLM)](https://github.com)** for a multilingual speech foundation model supporting ASR, emotion recognition, and audio event detection.
- **[MeloTTS](https://github.com)** for a high-quality, multi-lingual open-source Text-to-Speech library capable of real-time CPU inference.
- **[StyleTTS 2](https://github.com)** for human-level open-source Text-to-Speech utilizing style diffusion and adversarial training.
- **[DeepFilterNet](https://github.com)** for low-complexity, real-time open-source speech enhancement and background noise suppression prior to ASR.

**Frameworks for building custom systems**: Combine **Silero VAD + DeepFilterNet** (noise suppression & speech segmentation), **faster-whisper + pyannote.audio** (real-time ASR & speaker diarization), **Kokoro TTS** or **Piper** (low-latency neural voice synthesis), and **Pipecat** or **LiveKit Agents** (WebRTC conversational turn-taking & LLM orchestration) for a complete open-source Speech-to-Text & Voice AI stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
