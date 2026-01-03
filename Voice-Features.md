# Voice Features

THEO includes comprehensive voice capabilities powered by OpenAI, enabling natural voice interactions through Text-to-Speech (TTS) and Speech-to-Text (STT).

---

## 🎙️ Overview

Voice features allow you to:

- **Listen to Responses**: Automatically hear THEO's responses read aloud
- **Speak to THEO**: Record voice messages instead of typing
- **Customize Voice**: Choose from 6 different voices and adjust speed
- **Control Playback**: Play, pause, and stop audio on demand

---

## ✨ Features

### Text-to-Speech (TTS)

Convert THEO's text responses to natural-sounding speech:

- **6 Premium Voices** from OpenAI
- **Adjustable Speed** (0.25x - 4.0x)
- **Auto-Read Mode** - Automatically read new assistant responses
- **Streaming Audio Playback** ⚡ NEW - Audio starts in 2-3 seconds (10x faster than buffered)
- **Progressive Audio** - Uses MediaSource Extensions for immediate playback
- **Manual Playback** - Click to hear any message
- **Stop Control** - Stop playback at any time

### Speech-to-Text (STT)

Speak your messages instead of typing:

- **One-Click Recording** - Start/stop with microphone button
- **Automatic Transcription** - Powered by OpenAI Whisper
- **High Accuracy** - >95% transcription accuracy
- **Automatic Sending** - Transcribed text automatically populates the message box

---

## 🎵 Available Voices

THEO offers 6 distinct voices from OpenAI:

| Voice | Gender | Description |
|-------|--------|-------------|
| **Alloy** | Neutral | Balanced, versatile voice (default) |
| **Echo** | Male | Clear and articulate |
| **Fable** | Male | Warm and friendly |
| **Onyx** | Male | Deep and authoritative |
| **Nova** | Female | Energetic and engaging |
| **Shimmer** | Female | Soft and gentle |

---

## ⚙️ Configuration

### Prerequisites

1. **OpenAI API Key** configured in Settings → Service Providers
2. **Modern Browser** with:
   - MediaRecorder API support
   - Microphone access (for STT)
   - Audio playback support

### Configuring Voice Settings

1. Navigate to **Settings** → **Voice**
2. Configure your preferences:
   - **Voice**: Select from 6 available voices
   - **Speech Speed**: Adjust playback speed (0.25x - 4.0x)
3. Click **Test Voice** to preview your selection
4. Click **Save Voice Settings**

Settings are automatically saved and persist across sessions.

---

## 🎯 Using Voice Features

### Auto-Read Mode

Enable automatic reading of THEO's responses:

1. Click the **speaker icon** in the chat interface
2. When enabled, the icon shows sound waves
3. When disabled, the icon shows an X through the speaker
4. THEO will automatically read aloud all new assistant messages

**Stop Audio:**
- Click the **"Speaking..."** button (appears during playback)
- Audio immediately stops and the send button returns to normal

### Speech-to-Text (Voice Input)

Record a voice message:

1. Click the **microphone icon** in the chat interface
2. Icon changes to a **stop square** while recording
3. Speak your message clearly
4. Click again to stop recording
5. Message is automatically transcribed and populated
6. Review the transcription and click **Send**

**Tips for Best Results:**
- Speak clearly and at a normal pace
- Minimize background noise
- Keep recordings under 2 minutes
- Check transcription before sending

---

## 🔘 UI Controls

### Voice Control Buttons

Located in the chat message input area:

**Microphone Button (STT):**
- **Idle**: Microphone icon in gray
- **Recording**: Stop square icon
- **Hover**: Icon turns blue

**Speaker Button (Auto-Read):**
- **Disabled**: Speaker with X icon in gray
- **Enabled**: Speaker with sound waves in gray
- **Hover**: Icon turns blue

### Send Button States

The send button changes to indicate current activity:

| State | Color | Action |
|-------|-------|--------|
| **Send** | Blue | Ready to send message |
| **Thinking...** | Blue | Processing request |
| **Streaming...** | Red | Receiving response |
| **Speaking...** | Orange | Audio playing - click to stop |

---

## 🔧 Advanced Settings

### Speech Speed

Adjust how fast or slow THEO speaks:

- **0.25x** - Very slow (useful for learning/transcription)
- **1.0x** - Normal speed (default)
- **2.0x** - 2x speed (faster listening)
- **4.0x** - Maximum speed

**Use Cases:**
- Slow down for complex explanations
- Speed up for general conversation
- Adjust based on personal preference

### Voice Selection

Choose a voice that suits your preference:

- **Professional**: Onyx, Echo
- **Friendly**: Fable, Nova
- **Neutral**: Alloy
- **Gentle**: Shimmer

Test different voices to find your favorite!

---

## 🌐 Browser Compatibility

### Fully Supported

- **Chrome** 80+ ✓
- **Firefox** 75+ ✓
- **Safari** 14+ ✓
- **Edge** 80+ ✓

### Known Limitations

- **Autoplay Policies**: Some browsers block audio playback until user interaction
- **Mobile Safari**: May require manual play button tap for first audio
- **Incognito/Private Browsing**: Settings may not persist

---

## ⚡ Streaming TTS (NEW - January 2026)

### Performance Improvement

THEO now uses **streaming audio playback** for significantly faster TTS responses:

**Before (Buffered Audio):**
```
AI response completes → Generate full audio → Download complete → Play
Total time to audio: ~25-30 seconds
```

**After (Streaming Audio):**
```
AI response completes → Stream audio chunks → Play immediately
Total time to audio: ~2-3 seconds ⚡ (10x faster!)
```

### Technical Implementation

**Backend:**
- Uses OpenAI's `with_streaming_response.create()` API
- Streams audio chunks as they're generated (4KB chunks)
- Endpoint: `/api/voice/tts/stream` (Server-Sent Events)
- Supports all 6 voices and speed settings

**Frontend:**
- MediaSource Extensions API for progressive audio playback
- Starts playback after first chunk received (~2-3 seconds)
- Seamless buffering for continuous playback
- Automatic fallback to buffered mode if browser doesn't support MediaSource

### Browser Compatibility

| Browser | Streaming Support | Fallback Behavior |
|---------|------------------|-------------------|
| **Chrome 80+** | ✅ Full streaming | N/A |
| **Firefox 75+** | ✅ Full streaming | N/A |
| **Safari 14+** | ✅ Full streaming | N/A |
| **Edge 80+** | ✅ Full streaming | N/A |
| **Older Browsers** | ⚠️ No MediaSource | Automatic buffered fallback |

### Performance Metrics

- **Time to First Audio**: 2-3 seconds (vs 25+ seconds previously)
- **Streaming Latency**: ~100-300ms per chunk
- **Network Impact**: Same total data, better perceived performance
- **Cost**: Identical to buffered mode ($15/1M characters)

---

## 💰 API Usage & Costs

Voice features use OpenAI's APIs:

### Pricing (Approximate)

- **TTS**: ~$15 per 1 million characters
- **STT**: ~$0.006 per minute of audio

### Cost Optimization

- Voice settings cached locally (no API calls)
- Audio files not stored (stream once, discard)
- Only transcribe when explicitly recording
- Streaming uses same API calls as buffered (no cost increase)
- Typical usage: $1-5/month for regular use

---

## 🐛 Troubleshooting

### Audio Doesn't Play

**Symptom**: No sound when auto-read is enabled

**Solutions:**
1. Check browser audio is not muted
2. Verify OpenAI API key is configured
3. Interact with page first (browser autoplay policy)
4. Check browser console for errors
5. Try refreshing the page

### Microphone Not Working

**Symptom**: Recording button doesn't start recording

**Solutions:**
1. Grant microphone permissions in browser
2. Check microphone is not in use by another app
3. Verify microphone is connected (if external)
4. Check browser console for permission errors
5. Try in a different browser

### Transcription Inaccurate

**Symptom**: Voice-to-text produces incorrect text

**Solutions:**
1. Speak more clearly and slowly
2. Reduce background noise
3. Move closer to microphone
4. Use a better quality microphone
5. Speak in shorter segments

### Auto-Read Not Working

**Symptom**: New messages don't play automatically

**Solutions:**
1. Check speaker icon shows sound waves (enabled state)
2. Verify voice settings are saved
3. Refresh the page and try again
4. Check browser console for errors
5. Disable and re-enable auto-read

### Settings Not Saving

**Symptom**: Voice preferences reset after page reload

**Solutions:**
1. Check localStorage is enabled in browser
2. Disable private/incognito browsing
3. Check browser storage quota
4. Clear browser cache and retry
5. Try a different browser

---

## 🔒 Privacy & Security

### Data Handling

- **Audio Recording**: Sent to OpenAI, not stored by THEO
- **Transcriptions**: Processed by OpenAI Whisper
- **Voice Settings**: Stored locally in browser (localStorage)
- **API Keys**: Stored encrypted in database

### Privacy Considerations

- Voice data is transmitted to OpenAI for processing
- OpenAI may retain data according to their privacy policy
- Consider using for non-sensitive conversations only
- Review [OpenAI's Privacy Policy](https://openai.com/privacy) for details

---

## 🎓 Best Practices

### For Optimal Experience

1. **Use Quality Audio Hardware**
   - External microphone for better STT accuracy
   - Headphones to prevent feedback loops

2. **Configure Once, Use Everywhere**
   - Set voice preferences in Settings
   - Settings persist across all sessions

3. **Test Before Important Use**
   - Use Test Voice feature to preview
   - Verify transcription accuracy with test recording

4. **Manage Playback**
   - Use Speaking... button to stop audio
   - Disable auto-read for quiet environments

5. **Monitor API Usage**
   - Check OpenAI dashboard for usage
   - Set budget alerts if needed

---

## 🚀 Future Enhancements

Planned improvements for voice features:

- **Progressive TTS Chunking** - Start audio during AI streaming (see `/dev-docs/progressive-tts-chunking-future-enhancement.md`)
- **Additional TTS Providers** (ElevenLabs, Google Cloud)
- **Real-time Streaming STT** (live transcription)
- **Voice Activity Detection** (auto-start/stop recording)
- **Custom Wake Words** ("Hey THEO")
- **Multi-language Support** (transcription in multiple languages)
- **Offline Fallback Voices** (browser-native TTS)
- **Voice Training** (custom voice models)

---

## 📖 Related Documentation

- [[Architecture]] - Voice system architecture
- [[API Reference]] - Voice API endpoints
- [[Configuration]] - OpenAI provider setup
- [[Troubleshooting]] - General troubleshooting guide

---

## 🔗 External Resources

- [OpenAI TTS Documentation](https://platform.openai.com/docs/guides/text-to-speech)
- [OpenAI Whisper Documentation](https://platform.openai.com/docs/guides/speech-to-text)
- [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API)
- [MediaRecorder API](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder)

---

**Last Updated**: January 3, 2026 - Added streaming TTS documentation
