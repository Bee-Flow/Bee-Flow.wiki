# Voice

> [!WARNING]
> **Starter tier feature**
>
> Voice chat requires a Starter or higher licence key.

Bee Flow supports natural voice conversations. You speak; the assistant speaks back; either side can interrupt. Voice chat is marked **Beta** in the interface.

## Voice mode and dictation

| Mode | UX |
|------|----|
| **Voice mode** | Open **+** (Message tools) in the chat composer and pick **Voice mode**, or leave the box empty with nothing attached and use the round microphone button (*Start voice chat*). The microphone stays open. The assistant detects when you stop speaking and replies; you can interrupt mid-reply. Finished turns appear in the thread as normal chat messages. Exit with **Exit voice mode**. |
| **Dictation** | The microphone beside the composer (*Dictate*) records, and on the second click inserts the transcribed text into the box. It runs on your own server (NPU Whisper, with an in-process CPU model as fallback) and sends nothing to a cloud speech service. |

There is no press-and-hold mode in voice mode: the microphone is hot as soon as the session connects.

Voice mode is offered only when your licence includes it, the user is an administrator or has the `voice_chat` beta feature, and an administrator has configured a Mistral API key on the server. Without the key, the voice button does not appear.

## Voice mode state machine

```
       ┌──────────┐
       │  IDLE    │  (after connecting, before first speech)
       └────┬─────┘
            │ speech detected (energy > threshold)
            ▼
       ┌──────────┐
       │LISTENING │  (recording, VAD watching)
       └────┬─────┘
            │ silence > 900 ms, utterance ≥ 400 ms
            ▼
       ┌──────────┐
       │THINKING  │  (STT + agent + first TTS chunk)
       └────┬─────┘
            │ first audio chunk arrives
            ▼
       ┌──────────┐
       │SPEAKING  │  (playing TTS audio)
       └────┬─────┘
            │ done OR user interrupts (energy spike)
            ▼
       (back to IDLE / LISTENING)
```

## Voice Activity Detection (VAD)

The VAD runs in the browser. It is energy-based, with hysteresis to prevent oscillation:

| Constant | Default | Purpose |
|----------|--------:|---------|
| `VAD_SPEECH_RMS` | 0.018 | Start-of-speech threshold |
| `VAD_SILENCE_RMS` | 0.012 | End-of-speech threshold (lower = hysteresis) |
| `VAD_SILENCE_MS` | 900 | Trailing silence to end a turn |
| `VAD_MIN_UTTERANCE_MS` | 400 | Discard clips shorter than this (eats stray clicks) |
| `VAD_MAX_UTTERANCE_MS` | 30 000 | Hard cap at 30 seconds |
| `VAD_FFT_SIZE` | 1024 | Audio analysis block size |
| `VAD_POLL_MS` | 50 | Evaluate energy 20× per second |

These are constants in the client code, not settings.

## Barge-in

While the assistant speaks, the mic stays open. If the user starts speaking (energy spike), playback is interrupted immediately and a new turn begins.

## Provider routing

| Direction | Provider | Notes |
|-----------|----------|-------|
| Speech → text (STT) | **Voxtral** (Mistral) | Multilingual. Returns the detected language with each turn. Uses the Mistral API key configured on the server. |
| Text → speech (TTS) | **Voxtral** (default) | Used when a Mistral key is set. |
| | ElevenLabs | Used when the Voxtral call fails, or when only an ElevenLabs key is set. |

A turn is limited to 25 MB of audio and 3 tool-call rounds; a session times out after 15 minutes.

## Sticky language

The first confirmed language of a session is kept for the rest of the session. Short utterances ("yes", "no") are hard to language-detect; sticking to the first language prevents mid-call language flips.

## Browser support

Requires `getUserMedia` and the Web Audio API, which current versions of Chrome, Edge, Firefox and Safari (desktop and mobile) provide. The first time you start voice mode, the browser asks for microphone permission.

## Latency

Typical latency from end-of-utterance to first audio is around one second; it depends on the model and the speech provider. The `THINKING` state shows a status line while you wait.

## Privacy

Audio goes to the speech provider (Voxtral, and ElevenLabs when it is used for the reply) and never to the language model: the model only receives the transcript. The recording is held in memory for the turn and not stored.

Voice transcripts are [not scanned by the Privacy Shield](Privacy-shield#not-covered-yet). The Shield's tool block lists do apply to the tool calls the assistant makes during a voice turn.

Destructive actions (create, send, modify, delete) are confirmed by voice first: the assistant announces what it intends to do and waits for a spoken "yes".

## Server endpoint

The browser POSTs the recorded audio and recent message history to `/ai/voice/turn` (after `POST /ai/voice/session`). The server runs speech-to-text, the agent with its tools, then text-to-speech, and streams the result back as Server-Sent Events. `GET /ai/voice/availability` tells the UI whether voice is configured.

## Where to next

- [Voice profiles](Voice-profiles-automatic-speaker-recognition) — recognising *who* is speaking in Meeting Notes, not just what was said.
- [Privacy shield](Privacy-shield) — what is and is not filtered.
- [API → Streaming (SSE)](Streaming-SSE) — the event protocol.
