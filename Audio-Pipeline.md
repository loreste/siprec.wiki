# Audio Pipeline

## Supported Codecs

| Codec | Type | Notes |
|-------|------|-------|
| **PCMU** (G.711 u-law) | Narrowband | Default for most SIP devices |
| **PCMA** (G.711 A-law) | Narrowband | Common in European deployments |
| **G.722** | Wideband | Higher quality, 16 kHz sample rate |
| **G.729** | Compressed | Requires bcg729 library (CGO) |
| **Opus** | Variable | Wideband/fullband, variable bitrate |
| **EVS** | Enhanced | Enhanced Voice Services codec |

## Recording Output Formats

| Format | Extension | Use Case |
|--------|-----------|----------|
| WAV | `.wav` | Default, lossless, best compatibility |
| MP3 | `.mp3` | Compressed, configurable bitrate (default 128 kbps) |
| Opus | `.opus` | Efficient compression (default 64 kbps) |
| MP4 | `.mp4` | Container format |
| OGG | `.ogg` | Open format container |

## Audio Processing Features

The audio pipeline includes several optional processing stages:

- **Voice Activity Detection (VAD)** - Detect speech vs. silence segments
- **Noise Reduction** - Remove background noise from recordings
- **Noise Suppression** - Real-time noise suppression during recording
- **Audio Enhancement** - Improve audio clarity and quality
- **Audio Fingerprinting** - Generate fingerprints for audio identification
- **Multi-Channel Support** - Handle multi-party recording streams

## RTP Processing

- Jitter buffer with configurable max delay
- Buffered pipe (4 KB) decouples RTP from STT to prevent backpressure
- SRTP decryption support
- RTP timeout detection (default 30 seconds)
- Per-leg timing alignment for multi-stream recordings

## Recording Workflow

```
SIP INVITE (SIPREC) → Parse metadata → Allocate RTP ports
       ↓
RTP packets → Jitter buffer → Codec decode → PCM audio
       ↓                                        ↓
  WAV writer ← ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
       ↓                                        ↓
  Combine legs (if enabled)              Buffered pipe → STT provider
       ↓                                        ↓
  Final recording file                   Transcription → AMQP / WebSocket
       ↓
  Cloud upload (S3/GCS/Azure)
```

## Multi-Leg Recording

When `combine_legs: true` (default), the server:

1. Records each call leg (caller/callee) as separate WAV files
2. Aligns legs using RTP timestamps
3. Combines into a single stereo or mixed recording
4. Cleans up individual leg files

## Encryption

Recordings can be encrypted at rest:

- **AES-256-GCM** - Standard authenticated encryption
- **ChaCha20-Poly1305** - Alternative cipher
- Automatic key rotation at configurable intervals
