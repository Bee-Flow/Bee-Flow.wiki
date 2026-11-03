# AI modules

Built-in AI capabilities exposed as tools — image generation, video generation, music, text-to-speech, sound effects, transcription, web search and the knowledge base search. No OAuth is involved: each module needs an instance-wide API key or backend that an administrator sets up once, and an organisation admin can switch the integration on or off per organisation and group (see [Integrations](Integrations)).

## Image generation

| Tool | Backend | Notes |
|------|---------|-------|
| `generate_image` | Google image model (default `gemini-3.1-flash-image-preview`) | Aspect ratios 1:1, 16:9, 9:16, 4:3, 3:4. |

Needs the Google API key under **Admin → AI Configuration → API Keys**. The generated image is shown in the chat.

## Video generation

| Tool | Backend | Notes |
|------|---------|-------|
| `generate_video` | Google Veo 3.1 (default `veo-3.1-generate-preview`) | 4, 6 or 8 seconds (default 8). Optional synchronised audio. |

Uses the same Google API key as image generation.

## Music

| Tool | Backend | Notes |
|------|---------|-------|
| `generate_music` | Google Lyria | Instrumental, 5–30 seconds (default 10), 60–180 BPM (default 90). Uses the Google API key. |
| `elevenlabs_music` | ElevenLabs Music | Songs with or without vocals, 3–600 seconds (default 30); models `music_v1` and `music_v2`. Needs the ElevenLabs API key. |

## Text-to-speech and sound effects

| Tool | Backend | Notes |
|------|---------|-------|
| `elevenlabs_tts` | ElevenLabs | Reads a text aloud with a chosen voice. |
| `elevenlabs_sfx` | ElevenLabs Sound Effects | Short sound effects from a description. |

Both need the ElevenLabs API key. Voice chat (push-to-talk and voice call) is a separate feature, see [Voice](Voice).

## Transcription

| Tool | Backend | Notes |
|------|---------|-------|
| `transcribe_audio` | The provider chosen under **Admin → Integrations → Transcription → Active Provider** | Speaker labels and timestamps, audio up to 3 hours, optional language and context terms. The audio is an attachment of the message. |

The providers are Voxtral (Mistral cloud, the default), Azure Speech, Azure Whisper and a self-hosted WhisperX or Faster-Whisper server. The tool is offered when a Mistral API key is configured and the integration is on.

For audio capture in the chat UI (voice messages, "press to talk"), an in-process whisper.cpp path can run entirely on CPU, with no GPU and no API key. Toggle it with the `local_whisper_enabled` setting.

## Web search and knowledge base search

| Tool | Backend | Notes |
|------|---------|-------|
| `agent_search` | Self-hosted Agent Search service, Cloud-only (Serper plus your providers) or Azure Bing | Web search with page fetch, rerank and cleanup. Picked under **Admin → Integrations → Search**. |
| `kb_search` | In-process pgvector or a remote search service | Retrieval over knowledge bases only. Routed by the `kb_provider` admin setting. |
| `browse_web` | Headless browser | Reads and interacts with live, JavaScript-rendered pages. Needs a browser backend (Docker, or `BROWSER_WS_ENDPOINT`). |

The cloud-only path runs the entire SERP → fetch → embed → rerank → cleanup loop inside the Node server using your configured providers (Mistral, OpenAI, Azure, Cohere) plus the in-process CPU rerank/embed models — no GPU box required. See [Web search](Web-search) for setup and provider comparison.

## Privacy

Prompts and results of these tools travel through the same [Privacy Shield](Privacy-shield) path as the rest of the chat. Detecting and blocking personal data is available in every tier; tokenising it is Pro and above.

## Cost

Image, video, music, speech and transcription calls are billed by the provider whose key you configured. Check that provider's current rates.

## Licence

All built-in integrations, including the AI modules, are part of every licence (Free and above). Voice chat (push-to-talk and voice call) is available from Starter.
