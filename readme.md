# 🤖 JARVIS - Personal AI Assistant

### The Ultimate Cross-Platform Personal AI Assistant

A real-time voice AI that can hear, see, understand, and control your computer — on any OS. Supporting Windows, macOS, and Linux. Local execution. Zero subscriptions. Engineered for total autonomy.

---

## ✨ Overview

JARVIS bridges the gap between the operating system and human intent. Through natural dialogue, it analyzes your screen, processes uploaded documents, and executes complex workflows with a brand-new, adaptive interface.

It's not just an assistant — it's an extension of your digital life.

---

## 🚀 Capabilities

### Core Features
| Feature | Description |
|---|---|
| 🎙️ Real-time Voice | Ultra-low latency conversation in any language |
| 🖥️ System Control | Launch apps, manage files, execute terminal commands |
| 🧩 Autonomous Tasks | High-level planning for complex, multi-step goals |
| 👁️ Visual Awareness | Real-time screen processing and webcam vision |
| 🧠 Persistent Memory | Deeply remembers your projects, preferences, and personal context |
| ⌨️ Hybrid Input | Seamlessly switch between keyboard typing and voice commands |

---

## 🆕 Features

- 📂 **Advanced File Handling** — Direct file uploads. Drop PDFs, source code, or images into the assistant to have them analyzed, summarized, or edited instantly.
- 🎨 **Adaptive & Flexible UI** — Fully resizable and responsive interface with transparency controls and customizable layouts.
- 🐧🍎 **Cross-Platform Stability** — Works consistently across Windows, macOS, and Linux.
- ⚡ **Optimized Core Engine** — Significant performance boost in tool-calling logic and response generation.
- 🔀 **OpenRouter Integration** — Selected action modules route LLM calls through OpenRouter's free-tier models, increasing the effective request limit at no extra cost.

---

## ⚡ Quick Start

```bash
git clone https://github.com/Sahil786-cybe/JARVIS.git
cd JARVIS
pip install -r requirements.txt
playwright install
python main.py
```

> ⚠️ **Installation Note:** If you run into a `ModuleNotFoundError`, simply install the missing package via `pip install <module_name>` for your specific system.

---

## 📋 Requirements

| Requirement | Details |
|---|---|
| **OS** | Windows 10/11, macOS, or Linux |
| **Python** | 3.11 or 3.12 |
| **Microphone** | Required for voice interaction |
| **API Keys** | Free Gemini API key + Free OpenRouter API key |

---

## 🔑 API Keys Setup

1. **Gemini API Key** — Get it free at https://aistudio.google.com/app/apikey
2. **OpenRouter API Key** — Get it free at https://openrouter.ai/settings/keys

Add both keys to `config/api_keys.json`:

```json
{
  "gemini_api_key": "YOUR_GEMINI_API_KEY",
  "openrouter_api_key": "YOUR_OPENROUTER_API_KEY",
  "os_system": "windows"
}
```

---

## ⚠️ License

Personal and non-commercial use only.
Licensed under **[Creative Commons BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)**.
