# STT Providers

SIPREC supports multiple speech-to-text providers with automatic failover. Configure one or more providers and the system will fall back through them on failure.

## Provider Overview

| Provider | Transport | Key Feature |
|----------|-----------|-------------|
| Google Cloud Speech | gRPC streaming | Enhanced models, diarization |
| Deepgram | WebSocket | Nova-2 model, language detection |
| Azure Speech Services | REST/WebSocket | Detailed output formats |
| Amazon Transcribe | AWS streaming | Custom vocabulary, channel ID |
| OpenAI Whisper API | REST | Multi-format output |
| Whisper CLI (local) | Local process | No cloud dependency |
| Speechmatics | WebSocket | Universal model |
| ElevenLabs | REST | Smart formatting |
| Open Source Models | Configurable | Granite, Canary, Parakeet, etc. |

## Global STT Configuration

```yaml
stt:
  supported_vendors: ["google", "deepgram"]  # Enabled providers
  default_vendor: "google"                    # Primary provider
  enable_fallback: true                       # Try next provider on failure
  supported_codecs: ["PCMU", "PCMA", "G722", "G729"]
```

## Google Cloud Speech-to-Text

```yaml
google_stt:
  enabled: true
  credentials_file: "/path/to/service-account.json"
  project_id: "my-project"
  language: "en-US"
  sample_rate: 8000
  use_streaming: true          # gRPC streaming (recommended)
  enhanced_model: true         # Use enhanced models
  auto_punctuation: true
  word_time_offsets: true
  enable_diarization: false
  max_alternatives: 1
```

| Env Variable | Description |
|-------------|-------------|
| `GOOGLE_APPLICATION_CREDENTIALS` | Path to credentials JSON |
| `GOOGLE_STT_PROJECT_ID` | GCP project ID |
| `GOOGLE_STT_LANGUAGE` | Language code |

## Deepgram

```yaml
deepgram_stt:
  enabled: true
  api_key: "your-api-key"
  model: "nova-2"              # nova-2, nova, enhanced, base
  language: "en-US"
  use_websocket: true          # WebSocket streaming (recommended)
  smart_format: true
  profanity_filter: false
  language_detection: false
  accent_model: ""
```

| Env Variable | Description |
|-------------|-------------|
| `DEEPGRAM_API_KEY` | API key |
| `DEEPGRAM_MODEL` | Model selection |
| `DEEPGRAM_LANGUAGE` | Language code |

## Azure Speech Services

```yaml
azure_stt:
  enabled: true
  subscription_key: "your-key"
  region: "eastus"
  language: "en-US"
  output_format: "detailed"    # simple or detailed
  profanity_filter: "masked"
  endpoint_url: ""             # Custom endpoint (optional)
```

| Env Variable | Description |
|-------------|-------------|
| `AZURE_SPEECH_KEY` | Subscription key |
| `AZURE_SPEECH_REGION` | Azure region |

## Amazon Transcribe

```yaml
amazon_stt:
  enabled: true
  access_key_id: "AKIA..."
  secret_access_key: "..."
  region: "us-east-1"
  language: "en-US"
  sample_rate: 8000
  media_format: "wav"          # wav, flac
  vocabulary_name: ""          # Custom vocabulary
  enable_channel_identification: false
  enable_speaker_identification: false
```

| Env Variable | Description |
|-------------|-------------|
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key |
| `AWS_REGION` | AWS region |

## OpenAI Whisper API

```yaml
openai_stt:
  enabled: true
  api_key: "sk-..."
  organization_id: ""
  model: "whisper-1"
  language: "en"
  response_format: "json"      # json, text, srt, verbose_json, vtt
  temperature: 0.0
```

| Env Variable | Description |
|-------------|-------------|
| `OPENAI_API_KEY` | API key |
| `OPENAI_ORG_ID` | Organization ID |

## Whisper CLI (Local)

Run Whisper locally without cloud dependencies:

```yaml
whisper_stt:
  enabled: true
  binary_path: "whisper"       # Path to whisper binary
  model: "base"                # tiny, base, small, medium, large
  language: "en"
  max_concurrent_calls: -1     # -1 = auto, 0 = unlimited
  timeout: "10m"
```

See the project's `docs/whisper-setup.md` for detailed local setup instructions.

## Speechmatics

```yaml
speechmatics_stt:
  enabled: true
  auth_token: "your-token"
  base_url: ""
  language: "en"
  model: "universal"           # universal, meetings
  enable_punctuation: true
  channel_separation: false
  enable_diarization: false
```

## ElevenLabs

```yaml
elevenlabs_stt:
  enabled: true
  api_key: "your-key"
  model_id: ""
  language: "en"
  enable_diarization: false
  enable_timestamps: true
  smart_formatting: true
```

## Open Source Models

Run open-source models locally or via inference servers:

```yaml
opensource_stt:
  enabled: true
  model_type: "whisper-turbo"  # granite-speech, canary-qwen, parakeet-tdt, whisper-turbo, kyutai-moshi, custom
  backend: "http"              # http, websocket, cli, triton, vllm, tgi, ollama
  endpoint_url: "http://localhost:8000"
  language: "en"
  gpu_enabled: false
  multilingual: false
```

## Fallback and Routing

### Automatic Fallback

When `enable_fallback: true`, the system tries providers in order:
1. Requested provider (or default)
2. Providers listed in `fallback_order`

Audio streams are replayed for each attempt (requires seekable stream).

### Language-Based Routing

Route calls to specific providers based on detected language:

```yaml
stt:
  language_routing:
    en-US: "deepgram"
    es-ES: "google"
    fr-FR: "azure"
```

### Circuit Breaker

Each provider is wrapped with a circuit breaker:
- Opens after consecutive failures (configurable threshold)
- Auto-recovers after timeout period
- Prevents cascading failures across providers
