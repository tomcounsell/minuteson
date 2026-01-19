# MinutesOn

Local meeting transcription that keeps your audio.

## Why This Exists

Tools like Granola, Otter, and Fireflies transcribe meetings but:
- Don't keep the original audio
- Send data to cloud servers
- Join calls as visible bots

MinutesOn fills the gap: a local-first tool that records, transcribes, and summarizes meetings while **preserving the original audio files**.

---

## Core Features

1. **Capture all participants** - Record system audio + microphone as a single stream
2. **Keep original audio** - Save as MP3/WAV (the core differentiator)
3. **Transcribe locally** - Whisper running on-device, maximum accuracy
4. **Summarize** - Claude Haiku via user's API key (opt-in)
5. **Menu bar app** - Always running, loads on macOS login
6. **Calendar-aware** - Auto-start/stop based on calendar events
7. **Manual listening mode** - User toggle for ad-hoc recording

### Out of Scope (for now)

- Speaker diarization
- Real-time transcription display
- Windows/Linux support
- Search across meetings
- Local LLM summarization (planned for later - Gemma 3)

---

## Technical Decisions

### Language & Framework

**Python** as primary language.

Menu bar app framework: TBD - options:
- `rumps` - simple, pure Python
- `PyObjC` - more powerful, complex
- Swift shell calling Python backend

### System Audio Capture

Will evaluate these approaches in order until one works well:

| Option | Pros | Cons |
|--------|------|------|
| **BlackHole** | Battle-tested, reliable | Requires manual Audio MIDI Setup |
| **AudioTap API** (macOS 14.2+) | Programmatic, no user setup | Newer, less documented |
| **ScreenCaptureKit** | Apple-supported | Requires screen recording permission |

### Transcription

**Priority: Maximum accuracy** (speed is secondary)

- **Whisper large** model as default
- Abstraction layer to hot-swap models as better ones become available
- Libraries to evaluate: `mlx-whisper` (Apple Silicon), `faster-whisper`, `whisper.cpp`

Model downloads: on first use, stored in `~/.minuteson/models/`

### Summarization

**Claude Haiku** via Anthropic API
- User provides their own API key
- Opt-in only - no cloud calls without explicit consent
- Future: local model support (Gemma 3 or similar)

If no API key configured: skip summarization, transcript is still valuable.

### Storage

```
~/Documents/MinutesOn/
├── config.yaml                 # User preferences
└── meetings/
    └── 2024-01-15-1430/
        ├── audio.mp3           # Original recording (ALWAYS KEPT)
        ├── transcript.json     # Timestamped segments
        ├── transcript.txt      # Plain text
        ├── transcript.srt      # Subtitles format
        └── summary.md          # LLM-generated notes
```

---

## Open Questions

### Menu Bar App
1. Framework: `rumps` vs `PyObjC` vs Swift shell?
2. Packaging: `.app` bundle, Homebrew, or `pip install`?
3. How to register as login item? (LaunchAgent vs SMAppService)

### Calendar Integration
4. Which calendars? Apple Calendar only, or also Google Calendar / Outlook?
5. How to identify a "meeting" vs regular event? (video link? attendees? keywords?)
6. Buffer time - start X minutes before, stop X minutes after?

### Recording Behavior
7. Listening mode: manual override that ignores calendar, or "always on" continuous?
8. Calendar event ends but meeting runs long - auto-stop or continue?
9. Back-to-back meetings - one recording or separate files?
10. User manually stops during calendar event - respect that or auto-resume?

### Audio
11. Audio quality vs file size balance? (MP3 bitrate, sample rate)
12. Meeting file naming convention?

### Transcription
13. User-selectable model in UI or config file only?
14. Show transcription progress in menu bar?

---

## Prerequisites

- macOS 13+ (Ventura or later)
- Apple Silicon recommended (Intel works but slower)
- Python 3.11+
- ffmpeg (`brew install ffmpeg`)
- Audio capture solution (BlackHole or system APIs)
- Anthropic API key (optional, for summarization)

---

## Success Criteria

MVP is done when:

- [ ] Menu bar app runs and loads on login
- [ ] Record a 30-minute Zoom call with 3+ participants
- [ ] All voices (local mic + remote system audio) clearly audible
- [ ] Transcript accurately captures ~90% of clear speech
- [ ] Summary includes key points and action items (with API key)
- [ ] Calendar events trigger auto-recording
- [ ] Manual listening mode works independently
- [ ] User's audio files persist in ~/Documents

---

## Prior Art

| Project | What to Learn |
|---------|---------------|
| [Buzz](https://github.com/chidiwilliams/buzz) | Whisper integration, model management |
| [Meetily](https://github.com/Zackriya-Solutions/meeting-minutes) | Full meeting workflow |
| [Hyprnote](https://github.com/fastrepl/hyprnote) | macOS AudioTap API implementation |
| [BlackHole](https://github.com/ExistentialAudio/BlackHole) | Virtual audio driver setup |
| [mlx-whisper](https://github.com/ml-explore/mlx-examples/tree/main/whisper) | Apple Silicon Whisper |
| [rumps](https://github.com/jaredks/rumps) | Python menu bar apps |
