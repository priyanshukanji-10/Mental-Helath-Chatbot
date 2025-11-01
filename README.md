# Mental Health Support Chatbot - Voice Input Feature

This web application provides a chatbot interface with voice input functionality using the free Web Speech API.

## Features

- ✅ **Voice Input**: Click the microphone button to speak to the chatbot
- ✅ **Text Input**: Type messages as usual
- ✅ **Free API**: Uses browser's built-in Web Speech API (no external services required)
- ✅ **Modern UI**: Clean, responsive design optimized for mental health support
- ✅ **Real-time Feedback**: Visual indicators for voice recording status

## Browser Support

The Web Speech API is supported in:
- ✅ Chrome (recommended)
- ✅ Edge (Chromium-based)
- ✅ Safari (iOS 14.5+)
- ❌ Firefox (not supported)

## Setup Instructions

1. **Open the application**: Simply open `index.html` in a supported browser (Chrome/Edge recommended)

2. **Grant microphone permissions**: When you click the microphone button, your browser will ask for microphone permission. Click "Allow".

3. **Connect to your LLaMA backend**: 
   - Open `script.js`
   - Find the `callChatbotAPI()` function (around line 130)
   - Replace the placeholder API call with your actual LLaMA chatbot endpoint

## Integrating with Your LLaMA Backend

Update the `callChatbotAPI()` function in `script.js`:

```javascript
async function callChatbotAPI(message) {
    try {
        // Example: If your LLaMA API is at /api/chat
        const response = await fetch('/api/chat', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({ 
                message: message,
                // Add any other parameters your API needs
            }),
        });

        if (!response.ok) {
            throw new Error('API request failed');
        }

        const data = await response.json();
        // Adjust this based on your API response structure
        return data.response || data.message || data.text;
        
    } catch (error) {
        console.error('Error calling chatbot:', error);
        throw error;
    }
}
```

### If your LLaMA backend is running on a different port:

If your backend is running on `http://localhost:8000`, update the fetch URL:

```javascript
const response = await fetch('http://localhost:8000/api/chat', {
    // ... rest of the code
});
```

## How Voice Input Works

1. User clicks the microphone button
2. Browser requests microphone permission (first time only)
3. Web Speech API listens to user's speech
4. Speech is converted to text automatically
5. Text is inserted into the input field
6. Message is automatically sent to the chatbot

## Customization

- **Change language**: In `script.js`, modify `this.recognition.lang = 'en-US'` to your preferred language code
- **Styling**: Edit `styles.css` to match your brand colors
- **Auto-send**: By default, voice input auto-sends. To disable, remove the `setTimeout(() => { sendMessage(); }, 500);` in `handleVoiceInput()` method

## Troubleshooting

### Microphone not working?
- Ensure you've granted microphone permissions
- Check that your microphone is connected and working
- Try in Chrome or Edge (best support)

### Speech not recognized?
- Speak clearly and pause after finishing
- Check your microphone volume levels
- Ensure you're in a quiet environment

### API not connecting?
- Check your backend server is running
- Verify the API endpoint URL in `callChatbotAPI()`
- Check browser console for CORS errors (you may need to enable CORS on your backend)

## File Structure

```
.
├── index.html      # Main HTML file
├── script.js       # JavaScript with voice input and chatbot logic
├── styles.css      # Styling
└── README.md       # This file
```

## Privacy & Security

- Voice recognition happens entirely in your browser
- Audio is NOT sent to any external servers (only converted text is sent)
- No data is stored locally
- Ensure your LLaMA backend follows proper data handling practices

# Mental-Helath-Chatbot
