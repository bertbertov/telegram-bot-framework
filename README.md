# telegram-bot-framework

Multi-assistant Telegram bot: keyword + LLM routing, voice transcription, typing indicators, file handling, and inline keyboards.

## What It Does

- Multi-assistant routing: keyword matching (fast) + LLM intent classification (fallback)
- Voice message transcription via faster-whisper (GPU-accelerated)
- Typing indicators to simulate natural conversation
- File handling: documents, images, voice messages
- Inline keyboards for structured interactions (menus, confirmations, settings)
- Rate limiting per user to prevent abuse
- Conversation context window (last 20 messages per user)
- Graceful error handling with user-friendly error messages

## Production Stats

| Metric | Value |
|--------|-------|
| Assistants | 6 (Coach, PA, Content, Planner, Systems, Mirror) |
| Active users | Daily personal use + testing |
| Voice transcription | <3s for 30s voice message (GPU) |
| Response latency | <3s (cloud LLM), <8s (local fallback) |
| Uptime | 99.5% (systemd + watchdog) |
| Message handling | Text, voice, documents, images |

## Architecture

```
Telegram User
    |
    v
python-telegram-bot (async)
    |
    ├── Text Handler
    |   ├── Command check (/coach, /systems, /mirror, etc.)
    |   ├── Keyword routing (fast regex match)
    |   └── LLM intent classification (Gemini fallback)
    |
    ├── Voice Handler
    |   ├── Download OGG file
    |   ├── faster-whisper transcription (GPU)
    |   └── Route transcribed text to assistant
    |
    ├── Document Handler
    |   ├── Type detection
    |   └── Content extraction → context
    |
    └── Callback Handler (inline keyboards)
        ├── Menu navigation
        ├── Confirmation flows
        └── Settings updates
    |
    v
Selected Assistant (with context from memory)
    |
    v
LLM Chain (Gemini → Kimi → gemma2:2b)
    |
    v
Response (with typing indicator, markdown formatting)
```

## Tech Stack

- **Telegram**: python-telegram-bot (v21+, async)
- **LLM**: Gemini 2.0 Flash, Kimi, Ollama (gemma2:2b)
- **Voice**: faster-whisper (GPU)
- **Memory**: SQLite FTS5
- **Infrastructure**: systemd service, VPS

## Installation

```bash
claude skill install bertbertov/telegram-bot-framework
```

## Key Lessons Learned

1. **Always send typing indicator before LLM calls**: Users think the bot is broken if there's no feedback for 3+ seconds. `send_chat_action('typing')` solves this.
2. **Keyword routing covers 80% of intents**: Don't call the LLM for every message. `/coach` and "workout" are obvious. Use LLM only for ambiguous messages.
3. **Conversation context window should be 20 messages max**: Longer context means higher LLM costs and slower responses. 20 is enough for continuity.
4. **Voice message transcription is a killer feature**: Most users send voice messages. Without transcription, you're ignoring half their input.
5. **Inline keyboards for multi-step flows**: Don't ask users to type structured data. Give them buttons.
6. **Rate limit per user, not globally**: One abusive user shouldn't slow down everyone else.

## Related Skills

- [ai-agent-builder](https://github.com/bertbertov/ai-agent-builder) — The agent that powers this bot
- [gpu-transcription](https://github.com/bertbertov/gpu-transcription) — Voice message processing
- [vps-production-ops](https://github.com/bertbertov/vps-production-ops) — Deployment infrastructure

## Author

**Albert Kamalov** — [LinkedIn](https://linkedin.com/in/albertkamalov) | [GitHub](https://github.com/bertbertov)
