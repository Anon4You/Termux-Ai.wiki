# 📚 Termux AI Assistant Wiki

## 🏠 Home
**Your Terminal AI Companion**  
Access cutting-edge AI models directly in Termux with this lightweight, privacy-focused assistant.

## 🚀 Installation
### One-Command Install (Recommended)
```bash
curl -sL https://is.gd/Termux_Ai | bash
```

### What This Installs:
- Core script (`termux-ai`)
- Dependencies (curl, jq, bc)
- Config directory at `~/.config/termux_assistant`

## 🖥️ Basic Usage
### Starting the Assistant
```bash
termux-ai
```

### Main Menu Options
| Option | Description |
|--------|-------------|
| 1      | Start Chat Session |
| 2      | Settings Configuration |
| 3      | View Conversation History |
| 4      | Exit |

## ⚙️ Configuration
### First-Time Setup
1. Run `termux-ai`
2. Select **Option 2** (Settings)
3. Choose **API Key** and enter your OpenRouter key

### Config File Location
`~/.config/termux_assistant/config`  
*(Stores model preferences and settings)*

## 🤖 Supported Models
| Model | Type | Best For |
|-------|------|----------|
| Deepseek R1 | General Purpose | Everyday queries |
| Qwen 2.5 VL 32B | Multimodal | Complex questions |
| Gemma 3 27B | Lightweight | Fast responses |
| Mistral Small | Instruction-tuned | Task completion |

## 🔍 Troubleshooting
### Common Issues
- **Blank Responses**: Verify API key in settings
- **Installation Errors**: Run `pkg update && pkg upgrade` first
- **Connection Issues**: Check Termux network permissions

### Error Messages
| Message | Solution |
|---------|----------|
| "Invalid API Key" | Re-enter key at `Settings > API Key` |
| "Model Unavailable" | Try a different model |
| "No History Found" | Start a new chat session |

## ❓ FAQ
### Is my data stored online?
No - all conversations are local to your device.

### Can I use multiple API keys?
Currently supports one active OpenRouter key.

### How to reset everything?
Delete the `~/.config/termux_assistant` directory.

## 📈 Advanced Features
### Keyboard Shortcuts
| Key | Action |
|-----|--------|
| Ctrl+C | Exit current session |
| ↑/↓ | Navigate history |

### History Management
View previous conversations at any time via Main Menu Option 3.

---

📌 **Pro Tip**: Use `termux-wake-lock` to prevent sleep during long sessions!

📅 **Last Updated**: 2023-11-15  
✉️ **Support**: Open GitHub Issues for assistance
