# Kiosk Mode

THEO's Kiosk Mode provides a streamlined, full-screen voice-first interface designed for hands-free interactions. Perfect for scenarios where you need quick, focused conversations without the distraction of menus, settings, or multiple sessions.

---

## 🎙️ Overview

Kiosk Mode transforms THEO into a dedicated voice assistant with:

- **Full-Screen Interface**: Immersive, distraction-free environment
- **Voice-First Interaction**: Tap-to-speak for natural conversations
- **Visual Feedback**: Real-time audio visualization during recording and playback
- **Persistent Dialogue**: Last conversation remains visible for context
- **Single-Session Focus**: Dedicated session for focused interaction

---

## ✨ Features

### Full-Screen Overlay

Kiosk Mode overlays the entire THEO interface with a clean, minimal design:

- **No Distractions**: Hides sidebar, header, and all UI chrome
- **Dark Theme**: Easy on the eyes for extended use
- **Exit Anytime**: Quick-access exit button in top-left corner
- **Full-Screen Toggle**: Optional browser full-screen mode for maximum immersion

### Tap-to-Speak

Simple, intuitive voice interaction:

- **Single Button**: Large "Tap to Speak" button for starting recordings
- **Stop Control**: Button changes to "Stop Recording" while listening
- **30-Second Recording**: Automatic timeout for safety
- **Visual Feedback**: Button styling changes based on state

### Audio Visualization

Real-time visual feedback during voice interaction:

- **Idle State**: Static visualization
- **Listening State**: Dynamic waveforms from microphone input
- **Speaking State**: Playback visualization synchronized with TTS audio
- **Processing State**: Animated indicator while transcribing and generating response

### Persistent Dialogue Display

Conversation transcript remains visible for context:

- **User Input**: Displays your transcribed voice message
- **AI Response**: Shows THEO's complete response
- **Persistent After Speaking**: Dialogue remains visible after TTS completes
- **Auto-Clear**: Cleared when starting a new recording
- **Scrollable**: Handles long responses with overflow scroll

---

## 🎯 Accessing Kiosk Mode

### From Personal Mode

1. Switch to **Personal Mode** using the mode dropdown in the top-right
2. Open the mode dropdown again
3. Click **"Enter Kiosk Mode"**
4. THEO transitions to full-screen Kiosk Mode

**Note**: Kiosk Mode is only available in Personal Mode. It is not accessible from Work Mode.

---

## 🎮 Using Kiosk Mode

### Starting a Conversation

1. **Tap the "Tap to Speak" button** in the center of the screen
2. Button changes to **"Stop Recording"** with a pulsing red animation
3. **Speak your message** clearly
4. **Tap "Stop Recording"** when finished (or wait for 30-second auto-stop)

### During Processing

1. **Transcription**: Status shows "Processing..." while converting speech to text
2. **AI Response**: THEO generates a response using your configured provider
3. **Text Appears**: Both your input and THEO's response appear in the dialogue box

### Listening to the Response

1. **TTS Playback**: THEO automatically speaks the response using your configured voice
2. **Visual Feedback**: Audio visualizer shows playback waveforms
3. **Button Hidden**: "Tap to Speak" button is hidden during playback
4. **Dialogue Visible**: Transcript remains on screen during playback

### After Response Completes

1. **Button Returns**: "Tap to Speak" button reappears
2. **Dialogue Persists**: Previous conversation remains visible for context
3. **Ready for Next**: Tap the button again to start a new conversation
4. **Auto-Clear**: Starting a new recording clears the previous dialogue

---

## ⚙️ Configuration

### Voice Settings

Kiosk Mode uses the same voice settings configured in **Settings → Voice**:

- **Voice Selection**: Choose from Alloy, Echo, Fable, Onyx, Nova, or Shimmer
- **Speech Speed**: Adjust playback speed (0.25x - 4.0x)
- **Settings Persistence**: Changes are automatically applied to Kiosk Mode

**To Configure:**

1. Exit Kiosk Mode (or open settings before entering)
2. Navigate to **Settings → Voice**
3. Select your preferred voice and speed
4. Click **Test Voice** to preview
5. Click **Save Voice Settings**
6. Enter Kiosk Mode - settings are applied automatically

### Recording Timeout

- **Default**: 30 seconds maximum recording length
- **Purpose**: Prevents accidental long recordings if user forgets to stop
- **Behavior**: Recording automatically stops after 30 seconds
- **Best Practice**: Manually stop recording when finished for faster processing

---

## 🔘 UI Controls

### Tap to Speak Button

**Idle State:**
- Large blue button with text "Tap to Speak"
- Located above the dialogue area
- Click to start recording

**Recording State:**
- Changes to red "Stop Recording" button
- Pulsing animation indicates active recording
- Click to stop recording immediately

**Hidden State:**
- Completely hidden during TTS playback
- Reappears when playback completes

### Exit and Full-Screen Controls

Located in the top-left corner:

**Full-Screen Toggle:**
- Icon: ⛶
- Click to enter/exit browser full-screen mode
- Optional: Use for maximum immersion

**Exit Kiosk Mode:**
- Icon: ✕
- Click to exit Kiosk Mode and return to normal chat interface
- Your Kiosk session is automatically saved

### Audio Visualizer

Dynamic visual feedback component:

- **Idle**: Minimal static visualization
- **Listening**: Real-time waveforms from microphone
- **Speaking**: Synchronized playback visualization
- **Processing**: Animated loading indicator

---

## 🎨 Visual States

### State Flow

```
Idle → Tap to Speak
   ↓
Listening → Stop Recording (pulsing red)
   ↓
Processing → "Processing..." status
   ↓
Speaking → TTS playback (button hidden)
   ↓
Idle → Dialogue persists, ready for next input
```

### Dialogue Display

**During Conversation:**
```
┌─────────────────────────────────────┐
│ You: [Your transcribed message]     │
│                                     │
│ THEO: [AI response text]            │
└─────────────────────────────────────┘
```

**Styling:**
- **User messages**: Green text (`#34d399`)
- **AI messages**: Purple text (`#a78bfa`)
- **Semi-transparent background**: Subtle overlay for readability
- **Scrollable**: Handles long responses gracefully

---

## 🌐 Browser Compatibility

### Fully Supported

- **Chrome** 80+ ✓
- **Firefox** 75+ ✓
- **Safari** 14+ ✓
- **Edge** 80+ ✓

### Requirements

- **MediaRecorder API**: For audio recording
- **Microphone Access**: Browser permission required
- **Audio Playback**: Standard HTML5 audio support
- **Full-Screen API**: For optional full-screen mode

### Known Limitations

- **Microphone Permission**: Browser will prompt for permission on first use
- **Autoplay Policies**: TTS may require initial user interaction
- **Mobile Safari**: May have limited full-screen support
- **Incognito Mode**: Settings may not persist

---

## 🔧 Technical Details

### Session Management

- **Dedicated Session**: Kiosk Mode creates a new session titled "New chat"
- **Session Persistence**: Session is saved when exiting Kiosk Mode
- **History Access**: Session appears in session list with "New chat" title
- **Mode Locked**: Kiosk sessions use current mode (Personal only)

### Audio Processing

**Speech-to-Text (STT):**
- **API**: OpenAI Whisper via `/api/voice/transcribe`
- **Format**: WebM audio format
- **Processing Time**: ~2-5 seconds typical
- **Accuracy**: >95% for clear speech

**Text-to-Speech (TTS):**
- **API**: OpenAI TTS via `/api/voice/tts`
- **Streaming**: Uses streaming endpoint for fast playback (~2-3 seconds)
- **Voice**: Uses configured voice from Settings → Voice
- **Speed**: Uses configured speed setting
- **Format**: MP3 audio format

### Recording Details

- **Auto-Stop Timeout**: 30 seconds maximum
- **Cleanup**: Proper resource cleanup on component destroy
- **Stream Management**: Audio tracks properly stopped after recording
- **Error Handling**: Graceful fallback on microphone access denial

---

## 🐛 Troubleshooting

### Microphone Access Denied

**Symptom**: Recording doesn't start, error message appears

**Solutions:**
1. Check browser microphone permissions
2. Grant permission when prompted
3. Verify microphone is not in use by another application
4. Try refreshing the page and re-entering Kiosk Mode
5. Check browser settings for site permissions

### No Audio Playback

**Symptom**: Response text appears but no voice output

**Solutions:**
1. Check system audio is not muted
2. Verify OpenAI API key is configured
3. Check voice settings are saved (Settings → Voice)
4. Interact with page first (click anywhere) to enable autoplay
5. Check browser console for errors

### Recording Cuts Off Mid-Sentence

**Symptom**: Recording stops before finishing message

**Solutions:**
1. You may have hit the 30-second timeout - speak more concisely
2. Manually stop recording when finished for faster processing
3. If timeout is too short, this is a safety feature to prevent long accidental recordings
4. Break longer messages into multiple recordings

### Full-Screen Not Working

**Symptom**: Full-screen button doesn't make the window full-screen

**Solutions:**
1. Use the ⛶ button in top-left (not F11)
2. Grant full-screen permission if browser prompts
3. Some browsers require user gesture - try clicking first
4. Exit and re-enter Kiosk Mode
5. Try a different browser if issue persists

### Dialogue Box Doesn't Clear

**Symptom**: Previous conversation remains after starting new recording

**Solutions:**
1. This is expected behavior during the same recording
2. Starting a **new recording** (after previous completes) will clear the dialogue
3. Exit and re-enter Kiosk Mode for a completely fresh start
4. Check you're not in a stuck state - refresh the page

### Transcription Inaccurate

**Symptom**: Voice-to-text produces incorrect text

**Solutions:**
1. Speak more clearly and at normal pace
2. Reduce background noise in environment
3. Move closer to microphone
4. Use external microphone for better quality
5. Check microphone is working in other applications

---

## 🔒 Privacy & Security

### Data Flow

1. **Audio Recording**: Captured in browser via MediaRecorder API
2. **Transmission**: Sent to backend via `/api/voice/transcribe`
3. **Processing**: Forwarded to OpenAI Whisper for transcription
4. **Storage**: Audio is **not stored** by THEO - processed and discarded
5. **TTS**: Text sent to OpenAI TTS, audio streamed back
6. **Session**: Conversation text saved in session history

### Privacy Considerations

- **Voice Data**: Transmitted to OpenAI for STT/TTS processing
- **OpenAI Retention**: Subject to OpenAI's data retention policies
- **No Local Storage**: Audio files are not cached or stored
- **Session History**: Text conversation saved in THEO database
- **Settings**: Voice preferences stored in browser localStorage

### Best Practices

- Use for non-sensitive conversations
- Review OpenAI's privacy policy
- Consider data classification before using voice features
- Be aware of environment when recording (others may overhear)
- Exit Kiosk Mode when not in use

---

## 💰 API Usage & Costs

Kiosk Mode uses the same APIs as regular voice features:

### Pricing (Approximate)

- **STT**: ~$0.006 per minute of audio
- **TTS**: ~$15 per 1 million characters (~$0.015 per 1,000 characters)

### Typical Usage

**Per Conversation:**
- **Recording**: 10 seconds = ~$0.001 STT cost
- **Response**: 100 words = ~$0.0015 TTS cost
- **Total**: ~$0.0025 per conversation

**Monthly Estimate:**
- 100 conversations = ~$0.25/month
- 500 conversations = ~$1.25/month
- 1000 conversations = ~$2.50/month

### Cost Optimization

- Stop recordings manually (don't wait for 30-second timeout)
- Keep messages concise
- Voice settings cached locally (no API calls)
- Audio not stored (stream once, discard)

---

## 🎓 Best Practices

### For Optimal Experience

1. **Configure Voice Settings First**
   - Set preferred voice and speed before entering Kiosk Mode
   - Test voice in Settings → Voice
   - Changes apply immediately to Kiosk Mode

2. **Use Quality Audio Hardware**
   - External microphone for better transcription accuracy
   - Headphones to prevent feedback loops
   - Quiet environment for best results

3. **Manage Recording Length**
   - Manually stop recording when finished
   - Keep messages under 20 seconds for best results
   - Break long requests into multiple recordings

4. **Leverage Dialogue Persistence**
   - Previous conversation visible for context
   - Reference earlier messages in follow-ups
   - Start new recording to clear and begin fresh

5. **Exit When Done**
   - Exit Kiosk Mode to return to full THEO interface
   - Session is automatically saved
   - Access history from session list

---

## 🚀 Use Cases

### Ideal Scenarios

- **Kitchen/Cooking**: Hands-free assistance while preparing meals
- **Workouts**: Voice control during exercise
- **Accessibility**: Users who prefer voice over typing
- **Presentations**: Quick voice queries during demos
- **Multitasking**: Interact while working on other tasks
- **Mobile**: Touch-friendly interface for phones/tablets

### Not Recommended For

- **Long-form Discussions**: Better suited for regular chat interface
- **Complex Queries**: Visual context helpful (use normal mode)
- **Multi-session Work**: Kiosk Mode is single-session focused
- **Noisy Environments**: Background noise affects transcription
- **Privacy-Sensitive**: Others may overhear conversations

---

## 🔗 Related Features

### Integration with Core Features

**Voice Settings:**
- Kiosk Mode uses settings from Settings → Voice
- Changes to voice/speed apply immediately
- Same API keys and provider configuration

**Session Management:**
- Kiosk sessions saved like normal sessions
- Access history from session list
- Sessions titled "New chat" by default

**AI Provider Routing:**
- Respects your configured provider preferences
- Intent-based routing still applies
- Fallback providers work normally

**Memory System:**
- Conversations stored in memory
- Context building includes Kiosk sessions
- Memory retrieval works the same

---

## 📖 Related Documentation

- [[Voice Features]] - Comprehensive voice feature documentation
- [[Architecture]] - Technical architecture details
- [[Chat Controls]] - Understanding the chat interface
- [[API Reference]] - Voice API endpoints
- [[Configuration]] - Voice provider setup

---

## 🔗 External Resources

- [OpenAI TTS Documentation](https://platform.openai.com/docs/guides/text-to-speech)
- [OpenAI Whisper Documentation](https://platform.openai.com/docs/guides/speech-to-text)
- [MediaRecorder API](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder)
- [Fullscreen API](https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API)

---

## 📝 Implementation Notes

### Component Architecture

**Primary Component:**
- `/frontend/src/components/KioskMode.svelte`
- Handles full lifecycle of Kiosk Mode interaction
- Manages state transitions and audio processing

**Dependencies:**
- `AudioVisualizer.svelte` - Real-time audio visualization
- `/frontend/src/lib/api.js` - API functions for STT/TTS
- Browser MediaRecorder API - Audio recording
- HTML5 Audio API - TTS playback

**State Management:**
```javascript
state = "idle" | "listening" | "processing" | "speaking"
```

**Key Functions:**
- `startListening()` - Initialize recording
- `stopListening()` - End recording and cleanup
- `transcribeAudio()` - Send audio to STT API
- `sendMessage()` - Stream AI response
- `playTTS()` - Play response audio

---

## 🎉 Recent Updates

### January 2026 - Initial Release

- **Manual Tap-to-Speak**: Simple button-based voice interaction
- **Full-Screen Overlay**: Distraction-free interface
- **Audio Visualization**: Real-time visual feedback
- **Voice Settings Integration**: Respects user voice preferences
- **30-Second Recording**: Safety timeout for recordings
- **Persistent Dialogue**: Context-aware conversation display

---

**Last Updated**: January 15, 2026
**Feature Status**: ✅ Production Ready
**Available In**: Personal Mode only
