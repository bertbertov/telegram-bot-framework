---
name: telegram-bot-framework
description: Multi-assistant Telegram bot with keyword + LLM routing, faster-whisper voice transcription, typing indicators, file handling, and inline keyboards.
---

# Telegram Bot Framework

You are an expert in building production Telegram bots with multi-assistant routing, voice processing, and interactive UI elements.

## Bot Setup

### Application Structure

```python
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import (
    Application, CommandHandler, MessageHandler, CallbackQueryHandler,
    ContextTypes, filters
)
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class TelegramBot:
    def __init__(self, token: str, agent):
        self.agent = agent
        self.app = Application.builder().token(token).build()
        self._register_handlers()
    
    def _register_handlers(self):
        """Register all message handlers."""
        # Commands (highest priority)
        self.app.add_handler(CommandHandler('start', self.cmd_start))
        self.app.add_handler(CommandHandler('help', self.cmd_help))
        self.app.add_handler(CommandHandler('coach', self.cmd_select_assistant))
        self.app.add_handler(CommandHandler('systems', self.cmd_select_assistant))
        self.app.add_handler(CommandHandler('mirror', self.cmd_select_assistant))
        self.app.add_handler(CommandHandler('planner', self.cmd_select_assistant))
        self.app.add_handler(CommandHandler('content', self.cmd_select_assistant))
        self.app.add_handler(CommandHandler('pa', self.cmd_select_assistant))
        self.app.add_handler(CommandHandler('settings', self.cmd_settings))
        
        # Voice messages
        self.app.add_handler(MessageHandler(filters.VOICE | filters.AUDIO, self.handle_voice))
        
        # Documents and images
        self.app.add_handler(MessageHandler(filters.Document.ALL, self.handle_document))
        self.app.add_handler(MessageHandler(filters.PHOTO, self.handle_photo))
        
        # Text messages (lowest priority — catch-all)
        self.app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, self.handle_text))
        
        # Callback queries (inline keyboard buttons)
        self.app.add_handler(CallbackQueryHandler(self.handle_callback))
        
        # Error handler
        self.app.add_error_handler(self.handle_error)
    
    def run(self):
        logger.info("Bot starting...")
        self.app.run_polling(drop_pending_updates=True)
```

### Text Message Handler with Routing

```python
async def handle_text(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Handle incoming text messages."""
    user_id = str(update.effective_user.id)
    text = update.message.text
    
    # Rate limiting
    if not self.rate_limiter.can_process(user_id):
        await update.message.reply_text(
            "You're sending messages too fast. Please wait a moment."
        )
        return
    
    # Send typing indicator immediately
    await update.effective_chat.send_action('typing')
    
    try:
        # Get conversation context
        chat_context = self.memory.get_recent(user_id, limit=20)
        
        # Route to assistant
        assistant = await self.router.route(text, chat_context)
        logger.info(f"Routed to {assistant.name} for user {user_id}")
        
        # Keep typing indicator alive during LLM call
        typing_task = asyncio.create_task(
            self._keep_typing(update.effective_chat)
        )
        
        # Get response from agent
        response = await self.agent.handle_message(
            text=text,
            user_id=user_id,
            assistant=assistant,
            context=chat_context
        )
        
        typing_task.cancel()
        
        # Store in memory
        self.memory.store(user_id, 'user', text, assistant.name)
        self.memory.store(user_id, 'assistant', response, assistant.name)
        
        # Send response (handle long messages)
        await self._send_response(update, response, assistant.name)
        
    except Exception as e:
        logger.error(f"Error handling message: {e}", exc_info=True)
        await update.message.reply_text(
            "Something went wrong. Please try again in a moment."
        )

async def _keep_typing(self, chat, interval: float = 4.0):
    """Keep sending typing indicator during long operations."""
    try:
        while True:
            await chat.send_action('typing')
            await asyncio.sleep(interval)
    except asyncio.CancelledError:
        pass

async def _send_response(self, update: Update, text: str, assistant_name: str):
    """Send response, splitting if too long for Telegram's 4096 char limit."""
    # Add assistant indicator
    prefix = f"[{assistant_name}]\n\n" if assistant_name else ""
    full_text = prefix + text
    
    if len(full_text) <= 4096:
        await update.message.reply_text(
            full_text,
            parse_mode='Markdown',
            disable_web_page_preview=True
        )
    else:
        # Split into chunks at paragraph boundaries
        chunks = self._split_message(full_text, max_len=4000)
        for chunk in chunks:
            await update.message.reply_text(
                chunk,
                parse_mode='Markdown',
                disable_web_page_preview=True
            )
            await asyncio.sleep(0.5)  # Brief delay between chunks

def _split_message(self, text: str, max_len: int = 4000) -> list[str]:
    """Split long message at paragraph boundaries."""
    if len(text) <= max_len:
        return [text]
    
    chunks = []
    while text:
        if len(text) <= max_len:
            chunks.append(text)
            break
        
        # Find last paragraph break before limit
        split_at = text.rfind('\n\n', 0, max_len)
        if split_at == -1:
            split_at = text.rfind('\n', 0, max_len)
        if split_at == -1:
            split_at = text.rfind(' ', 0, max_len)
        if split_at == -1:
            split_at = max_len
        
        chunks.append(text[:split_at])
        text = text[split_at:].lstrip()
    
    return chunks
```

### Voice Message Handler

```python
async def handle_voice(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Transcribe voice message and process as text."""
    user_id = str(update.effective_user.id)
    
    # Indicate we're processing
    await update.effective_chat.send_action('typing')
    
    try:
        # Download voice file
        voice = update.message.voice or update.message.audio
        file = await voice.get_file()
        
        # Save to temp file
        import tempfile
        with tempfile.NamedTemporaryFile(suffix='.ogg', delete=False) as tmp:
            await file.download_to_drive(tmp.name)
            voice_path = tmp.name
        
        # Transcribe with faster-whisper
        transcription = await self.transcribe(voice_path)
        
        # Clean up temp file
        os.unlink(voice_path)
        
        if not transcription:
            await update.message.reply_text(
                "I couldn't make out what you said. Could you try again?"
            )
            return
        
        # Show what we heard
        await update.message.reply_text(
            f"_Heard: {transcription[:200]}{'...' if len(transcription) > 200 else ''}_",
            parse_mode='Markdown'
        )
        
        # Process as text
        # Reuse the update but with transcribed text
        update.message.text = transcription
        await self.handle_text(update, context)
        
    except Exception as e:
        logger.error(f"Voice handling error: {e}")
        await update.message.reply_text(
            "Had trouble with that voice message. Could you type it instead?"
        )

async def transcribe(self, audio_path: str) -> str:
    """Transcribe audio using faster-whisper."""
    from faster_whisper import WhisperModel
    
    # Model loaded once at bot startup, reused
    segments, info = self.whisper_model.transcribe(
        audio_path,
        beam_size=3,
        vad_filter=True,
        vad_parameters={'min_silence_duration_ms': 300},
    )
    
    text = ' '.join(segment.text.strip() for segment in segments)
    logger.info(f"Transcribed {info.duration:.1f}s audio: {len(text)} chars, lang={info.language}")
    return text
```

### Inline Keyboards

```python
async def cmd_settings(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Show settings menu with inline keyboard."""
    keyboard = [
        [
            InlineKeyboardButton("Default Assistant", callback_data='settings_assistant'),
            InlineKeyboardButton("Language", callback_data='settings_language'),
        ],
        [
            InlineKeyboardButton("Voice Transcription", callback_data='settings_voice'),
            InlineKeyboardButton("Notifications", callback_data='settings_notifications'),
        ],
        [InlineKeyboardButton("Close", callback_data='settings_close')],
    ]
    
    await update.message.reply_text(
        "Settings:",
        reply_markup=InlineKeyboardMarkup(keyboard)
    )

async def handle_callback(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Handle inline keyboard button presses."""
    query = update.callback_query
    await query.answer()  # Acknowledge the button press
    
    data = query.data
    user_id = str(update.effective_user.id)
    
    if data == 'settings_assistant':
        keyboard = [
            [InlineKeyboardButton(name, callback_data=f'set_assistant_{name}')]
            for name in ['coach', 'pa', 'content', 'planner', 'systems', 'mirror']
        ]
        keyboard.append([InlineKeyboardButton("Back", callback_data='settings_back')])
        
        await query.edit_message_text(
            "Choose your default assistant:",
            reply_markup=InlineKeyboardMarkup(keyboard)
        )
    
    elif data.startswith('set_assistant_'):
        assistant = data.replace('set_assistant_', '')
        self.preferences.set(user_id, 'default_assistant', assistant)
        await query.edit_message_text(f"Default assistant set to: {assistant}")
    
    elif data == 'settings_close':
        await query.delete_message()
    
    elif data == 'settings_back':
        await self.cmd_settings(update, context)

async def cmd_select_assistant(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Handle /coach, /systems, /mirror, etc."""
    command = update.message.text.split()[0][1:]  # Remove /
    remaining_text = update.message.text[len(command) + 2:].strip()  # Text after command
    
    # Map commands to assistant names
    assistant_map = {
        'coach': 'coach',
        'systems': 'systems',
        'mirror': 'mirror',
        'planner': 'planner',
        'content': 'content',
        'pa': 'personal_assistant',
    }
    
    assistant_name = assistant_map.get(command)
    if not assistant_name:
        return
    
    if remaining_text:
        # Process the message with the specified assistant
        self.preferences.set_temp(str(update.effective_user.id), 'current_assistant', assistant_name)
        update.message.text = remaining_text
        await self.handle_text(update, context)
    else:
        # Just switch context
        self.preferences.set(str(update.effective_user.id), 'default_assistant', assistant_name)
        await update.message.reply_text(f"Switched to {assistant_name}. How can I help?")
```

### Assistant Router

```python
class TelegramRouter:
    """Route messages to the appropriate assistant."""
    
    KEYWORD_MAP = {
        'coach': [
            'workout', 'exercise', 'gym', 'fitness', 'diet', 'nutrition',
            'vegan', 'protein', 'calories', 'pravilo', 'stretching',
            'training', 'muscle', 'recovery', 'sleep',
        ],
        'systems': [
            'code', 'script', 'bug', 'deploy', 'server', 'api', 'bot',
            'database', 'error', 'build', 'docker', 'python', 'npm',
        ],
        'mirror': [
            'feeling', 'anxious', 'stressed', 'sad', 'angry', 'therapy',
            'reflect', 'journal', 'overwhelmed', 'lonely', 'worried',
        ],
        'planner': [
            'plan', 'goal', 'roadmap', 'quarter', 'week', 'schedule',
            'priority', 'strategy', 'milestone',
        ],
        'content': [
            'write', 'post', 'blog', 'caption', 'article', 'edit',
            'tweet', 'newsletter', 'email draft', 'copy',
        ],
        'personal_assistant': [
            'remind', 'calendar', 'appointment', 'todo', 'list',
            'meeting', 'deadline', 'book', 'reservation',
        ],
    }
    
    async def route(self, text: str, context: list = None) -> str:
        """Determine which assistant should handle this message."""
        text_lower = text.lower()
        
        # Score each assistant by keyword matches
        scores = {}
        for assistant, keywords in self.KEYWORD_MAP.items():
            score = sum(1 for kw in keywords if kw in text_lower)
            if score > 0:
                scores[assistant] = score
        
        if scores:
            return max(scores, key=scores.get)
        
        # No keyword match — use LLM classification
        return await self._llm_classify(text, context)
    
    async def _llm_classify(self, text: str, context: list) -> str:
        """LLM-based intent classification for ambiguous messages."""
        prompt = f"""Classify this message to the most appropriate assistant.

Assistants:
- coach: fitness, health, workouts, nutrition, body, physical training
- systems: coding, tech, servers, bots, debugging, building software
- mirror: emotions, mental health, stress, therapy, reflection, feelings
- planner: goals, planning, scheduling, strategy, productivity
- content: writing, editing, social media, blogs, creative writing
- personal_assistant: reminders, tasks, calendar, general requests

Message: "{text}"

Respond with just the assistant name (one word)."""
        
        result = await call_llm(prompt)
        name = result.strip().lower()
        
        if name in self.KEYWORD_MAP:
            return name
        return 'personal_assistant'  # Default fallback
```

### Rate Limiting

```python
class UserRateLimiter:
    """Per-user rate limiting."""
    
    def __init__(self, max_messages: int = 30, window_seconds: int = 60):
        self.max_messages = max_messages
        self.window = window_seconds
        self.user_timestamps: dict[str, list[float]] = {}
    
    def can_process(self, user_id: str) -> bool:
        now = time.time()
        
        if user_id not in self.user_timestamps:
            self.user_timestamps[user_id] = []
        
        # Remove old timestamps
        self.user_timestamps[user_id] = [
            t for t in self.user_timestamps[user_id]
            if now - t < self.window
        ]
        
        if len(self.user_timestamps[user_id]) >= self.max_messages:
            return False
        
        self.user_timestamps[user_id].append(now)
        return True
```

### Error Handler

```python
async def handle_error(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Global error handler — never show raw errors to users."""
    logger.error(f"Update {update} caused error: {context.error}", exc_info=context.error)
    
    if update and update.effective_message:
        error_messages = {
            'RateLimitError': "I'm getting too many requests right now. Please try again in a minute.",
            'NetworkError': "Having trouble connecting. I'll be back shortly.",
            'TimedOut': "That took too long. Please try a shorter message.",
        }
        
        error_type = type(context.error).__name__
        message = error_messages.get(error_type, "Something went wrong. Please try again.")
        
        try:
            await update.effective_message.reply_text(message)
        except Exception:
            pass  # If we can't even send the error message, just log it
```

### Conversation Memory

```python
class ConversationMemory:
    """SQLite-backed conversation history per user."""
    
    def __init__(self, db_path: str):
        self.db = sqlite3.connect(db_path)
        self.db.execute("""
            CREATE TABLE IF NOT EXISTS messages (
                id INTEGER PRIMARY KEY,
                user_id TEXT NOT NULL,
                role TEXT NOT NULL,
                content TEXT NOT NULL,
                assistant TEXT,
                created_at TEXT DEFAULT (datetime('now'))
            )
        """)
        self.db.execute("CREATE INDEX IF NOT EXISTS idx_msg_user ON messages(user_id, created_at)")
    
    def store(self, user_id: str, role: str, content: str, assistant: str = None):
        self.db.execute(
            "INSERT INTO messages (user_id, role, content, assistant) VALUES (?, ?, ?, ?)",
            (user_id, role, content, assistant)
        )
        self.db.commit()
    
    def get_recent(self, user_id: str, limit: int = 20) -> list[dict]:
        rows = self.db.execute(
            "SELECT role, content, assistant FROM messages WHERE user_id = ? ORDER BY created_at DESC LIMIT ?",
            (user_id, limit)
        ).fetchall()
        
        return [
            {'role': r[0], 'content': r[1], 'assistant': r[2]}
            for r in reversed(rows)  # Chronological order
        ]
    
    def clear(self, user_id: str):
        self.db.execute("DELETE FROM messages WHERE user_id = ?", (user_id,))
        self.db.commit()
```

### systemd Service

```ini
[Unit]
Description=Telegram Bot (Lagarra/Hermes)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=botuser
WorkingDirectory=/opt/telegram-bot
ExecStart=/opt/telegram-bot/venv/bin/python main.py
Restart=on-failure
RestartSec=5
StartLimitBurst=5
StartLimitIntervalSec=300

EnvironmentFile=/opt/telegram-bot/.env

MemoryMax=1G
StandardOutput=journal
StandardError=journal
SyslogIdentifier=telegram-bot

[Install]
WantedBy=multi-user.target
```
