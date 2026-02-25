# 🤖 JARVIS WORKFLOW – AI-Powered Telegram Voice & Chat Assistant

> A Jarvis-style conversational AI assistant built with n8n, OpenAI, and Telegram for seamless text and voice-based interactions.  
> *(Workflow name: JARVIS WORKFLOW :contentReference[oaicite:0]{index=0})*

![Platform](https://img.shields.io/badge/Platform-n8n-blue.svg)
![AI](https://img.shields.io/badge/Powered%20By-OpenAI-orange.svg)
![Telegram](https://img.shields.io/badge/Integration-Telegram-2CA5E0.svg)

---

## 📌 Table of Contents

- [Overview](#overview)
- [Motivation](#motivation)
- [Key Features](#key-features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Roadmap](#roadmap)
- [Contributing](#contributing)

---

## 📖 Overview

**JARVIS WORKFLOW** is an intelligent Telegram assistant that supports both **text and voice conversations**, powered by OpenAI and orchestrated through **n8n automation**.

It can understand user intent, maintain short-term memory, search Airbnb listings, and respond in both written and spoken formats — creating a truly interactive AI experience.

---

## 🎯 Motivation

Most chatbots are reactive and limited to text-only interactions.

This project exists to:

- Build a **human-centered AI assistant**
- Enable **natural voice + text conversations**
- Demonstrate how **AI agents + automation** can create real-world assistants
- Explore memory-driven, tool-using AI systems

The goal is to move beyond “reply bots” and toward **context-aware digital assistants**.

---

## ✨ Key Features

- 🗣️ **Voice & Text Interaction**  
  Users can speak or type — the bot handles both seamlessly.

- 🧠 **Conversation Memory**  
  Maintains recent chat context for more natural responses.

- 🏠 **AI-Powered Airbnb Search**  
  Uses an external API to fetch real accommodation data.

- 🔄 **End-to-End Automation**  
  From input → AI reasoning → response → speech generation.

- 🔊 **Text-to-Speech Responses**  
  Converts AI replies into natural-sounding voice messages.

- 🧩 **Modular Workflow Design**  
  Built using reusable n8n nodes and LangChain components.

---

⚙️ Prerequisites

- Make sure you have the following:
- n8n (Self-hosted or Cloud)
- Telegram Bot Token
- OpenAI API Key
- Apify API Key (for Airbnb scraping)
- Node.js (optional, for self-hosted setups)
- HTTPS endpoint (for Telegram webhooks)

---

📦 Installation

1️⃣ Clone the Repository
git clone https://github.com/your-username/jarvis-workflow.git
cd jarvis-workflow

2️⃣ Install n8n (if not installed)
npm install -g n8n

Or using Docker:

docker run -it --rm \
  -p 5678:5678 \
  n8nio/n8n

3️⃣ Import Workflow

Open n8n UI: http://localhost:5678
Go to Workflows → Import
Upload JARVIS WORKFLOW.json

4️⃣ Set Credentials

Configure:
Telegram API
OpenAI API
HTTP Request Tool (Apify)
Inside n8n → Credentials.

5️⃣ Activate Workflow

Enable the workflow and expose the webhook.

🚀 Usage
Start Chatting
Open your Telegram bot and send:

Text Message

Find me a place in Chennai from March 10 to March 15 for 2 people

Voice Message

🎙️ Speak the same request — it will be transcribed automatically.

Example Flow
User → Voice/Text → Transcription (if needed) → AI Agent → Airbnb Tool → Response Formatter → Text + Voice Reply

🔧 Configuration
Environment Variables

Set these in your n8n environment:

OPENAI_API_KEY=your_openai_key
TELEGRAM_API_KEY=your_telegram_token
APIFY_API_KEY=your_apify_key
API Configuration

Update in the search_airbnb node:

https://api.apify.com/v2/acts/USERNAME~ACTORNAME/run-sync-get-dataset-items?token=YOURAPIFYAPIKEY

Replace:

USERNAME
ACTORNAME
YOURAPIFYAPIKEY

🗺️ Roadmap

Planned improvements:

- ✅ Long-term vector memory (RAG)
- ✅ User preference learning
- ⏳ Multi-language voice support
- ⏳ Emotion-aware responses
- ⏳ Calendar & task integration
- ⏳ Custom personality profiles

🤝 Contributing

Contributions are welcome!
