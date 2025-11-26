# 🤖 Jarvis AI Assistant

A sophisticated AI assistant with face recognition, voice commands, and intelligent responses.

## 🌟 Features

- 🎤 **Voice Recognition** - Natural speech commands
- 📷 **Face Authentication** - Secure biometric login
- 🧠 **AI Responses** - LLM-powered intelligent conversations
- 💬 **Text Chat** - Type commands and get responses
- 🎯 **Web Interface** - Beautiful, responsive UI
- 📊 **Conversation History** - Track all interactions
- 🔊 **Text-to-Speech** - Natural voice responses

## 🚀 Quick Start

1. **Run Jarvis:**
   ```cmd
   run_jarvis.bat
   ```

2. **First Time Setup:**
   - Creates virtual environment
   - Installs dependencies
   - Sets up user account
   - Initializes face recognition

3. **Authentication:**
   - Camera opens for face recognition
   - Look at camera for authentication

4. **Start Using:**
   - 🎤 Click microphone for voice commands
   - � eType in text field for text commands
   - 🎯 Use buttons for specific features

## 📁 Project Structure

```
jarvis-main/
├── engine/                 # Backend & AI Core
│   ├── auth/              # Authentication system
│   │   ├── recoganize.py  # Face recognition
│   │   ├── trainer.py     # Model training
│   │   └── sample.py      # Data collection
│   ├── core/              # Core AI functionality
│   │   └── jarvis_ai.py   # Main AI engine
│   └── main.py            # Application entry point
├── www/                   # Frontend Interface
│   ├── assets/            # Static assets
│   ├── index.html         # Main interface
│   ├── style.css          # Styling
│   ├── main.js            # UI logic
│   └── controller.js      # Backend integration
├── database/              # Data Storage
│   ├── user_credentials.json
│   ├── conversation_history.json
│   └── jarvis.db
├── venv/                  # Virtual environment
├── requirements.txt       # Dependencies
├── run_jarvis.bat        # Startup script
└── README.md             # This file
```

## 🛠️ Requirements

- **Python 3.8+**
- **Webcam** (for face recognition)
- **Microphone** (for voice commands)
- **Windows OS** (batch file support)

## 📦 Dependencies

All dependencies are automatically installed via `requirements.txt`:

- `opencv-python` - Computer vision
- `speechrecognition` - Voice recognition
- `pyttsx3` - Text-to-speech
- `eel` - Web interface
- `requests` - HTTP requests
- `numpy` - Numerical computing

## 🎯 Usage Examples

### Voice Commands:
- "What time is it?"
- "What's the weather like?"
- "Tell me a joke"
- "Open file manager"
- "Show conversation history"

### Text Commands:
- Type any question or command
- Press Enter to send
- Get intelligent AI responses

## 🔧 Configuration

### LLM Integration:
- Default: Basic responses
- Optional: Ollama integration (llama3 model)
- Configurable: OpenAI, Claude, etc.

To use Ollama:
1. Install Ollama: https://ollama.com/download
2. Pull model: `ollama pull llama3`
3. Ensure service running on http://localhost:11434

### Face Recognition:
- Automatic training on first use
- Secure authentication
- Multiple user support

## 🚨 Troubleshooting

### Common Issues:

1. **Camera not working:**
   - Check camera permissions
   - Ensure no other apps using camera

2. **Voice recognition fails:**
   - Check microphone permissions
   - Ensure internet connection (Google Speech API)

3. **Dependencies error:**
   - Run as administrator
   - Check Python installation

### Error Solutions:

- **Import errors:** Run `run_jarvis.bat` to reinstall dependencies
- **Authentication fails:** Retrain face model
- **No audio output:** Check TTS engine installation

## 🔒 Security

- Face recognition for secure access
- Local data storage
- No cloud dependencies (optional)
- Encrypted user credentials

## 🎨 Customization

### UI Themes:
- Modify `www/style.css`
- Change colors, animations
- Add custom elements

### AI Responses:
- Edit `engine/core/jarvis_ai.py`
- Add custom commands
- Integrate different LLMs

### Voice Settings:
- Adjust TTS speed/volume
- Change wake words
- Modify recognition sensitivity

## 📈 Future Enhancements

- [ ] Multi-language support
- [ ] Smart home integration
- [ ] Calendar/email integration
- [ ] Advanced AI models
- [ ] Mobile app companion
- [ ] Cloud synchronization

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Make changes
4. Test thoroughly
5. Submit pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For issues and questions:
1. Check troubleshooting section
2. Review error messages
3. Ensure all requirements met
4. Contact support if needed

---

**Enjoy your personal AI assistant! 🚀**