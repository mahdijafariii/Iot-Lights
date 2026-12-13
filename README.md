<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="IoT Lights AI Controller" />
</p>

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-OpenAI-1C3C3C?style=flat)](https://www.langchain.com/)
[![Telegram Bot](https://img.shields.io/badge/Interface-Telegram_Bot-26A5E4?style=flat&logo=telegram&logoColor=white)](https://python-telegram-bot.org/)
[![ESP8266](https://img.shields.io/badge/MCU-ESP8266-000000?style=flat&logo=espressif&logoColor=white)](https://www.espressif.com/)

</div>

An **AI-powered IoT lighting controller** that lets users control physical lights in natural language (via Telegram or a connected client), translating free-form requests through **GPT-4o-mini** (`langchain-openai`) into compact hardware commands sent over Serial (`115200` baud) to an **ESP8266** firmware sketch.

---

## Architecture

```text
Telegram User / Wi-Fi Client
        │
        ▼  Natural-language prompt
Python Orchestrator (main.py + Bot.py)
        │
        ▼  LLM intent classification (ai.py -> GPT-4o-mini)
Command Code (A | B | C | D | E | F)
        │
        ▼  USB Serial (115200 baud)
ESP8266 Firmware (sketch_jan26a.ino) ──► LED / Relay Outputs
```

### Supported Command Mapping

| Code | Hardware Action |
| :--- | :--- |
| `A` | Turn on Light 1 |
| `B` | Turn off Light 1 |
| `C` | Turn on Light 2 |
| `D` | Turn off Light 2 |
| `E` | Turn on Light 1 & turn off Light 2 |
| `F` | Turn on Light 2 & turn off Light 1 |

---

## Project Structure

```text
Iot-Lights/
├── main.py                      # Async Telegram + Serial queue bridge & socket mode
├── Bot.py                       # python-telegram-bot polling handlers (/start & text)
├── ai.py                        # LangChain ChatOpenAI command classifier
└── sketch_jan26a/
    └── sketch_jan26a.ino        # ESP8266 SoftAP server & Serial command executor
```

---

## Getting Started

1. Flash `sketch_jan26a/sketch_jan26a.ino` onto your **ESP8266** board.
2. Install Python dependencies:
   ```bash
   pip install pyserial python-telegram-bot python-dotenv langchain-openai
   ```
3. Set `BOT_TOKEN` (and your LLM API key) in `.env`, adjust `arduino_port` in `main.py` (default `COM5`), and run `main.py`.
