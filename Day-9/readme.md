# 🩺 DermoGPT – AI Skin-Care Information Assistant

![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini-orange.svg)
![Telegram](https://img.shields.io/badge/Platform-Telegram-26A5E4.svg)
![Status](https://img.shields.io/badge/Project-AI%20Assistant-green.svg)

## 📌 Overview

DermoGPT is an AI-powered skin-care information assistant integrated with Telegram using Google's Gemini API.

It helps users access general educational information about skin, hair, and nails through a simple conversational interface.

The application uses Python, Google Gen AI SDK, and python-telegram-bot to process user queries and generate clear, easy-to-understand responses.

DermoGPT is designed to make general dermatology-related information more accessible while encouraging users to consult qualified dermatologists for medical concerns.

---

## 🎯 Objectives

- Develop an AI-powered skin-care information assistant.
- Integrate Google Gemini API for intelligent response generation.
- Connect the AI assistant with Telegram.
- Provide educational information about skin, hair, and nails.
- Generate simple and understandable responses.
- Implement error handling for API failures.
- Protect user safety through responsible AI response guidelines.

---

## ✨ Features

- **AI-Powered Assistance:** Uses Google Gemini to generate responses to user questions.
- **Telegram Integration:** Provides an interactive chatbot experience through Telegram.
- **Skin-Care Education:** Answers general questions related to skin, hair, and nails.
- **Simple Responses:** Generates clear and user-friendly explanations.
- **Typing Indicator:** Displays a typing status while generating responses.
- **Error Handling:** Provides friendly error messages when API requests fail.
- **Long Message Handling:** Splits lengthy responses into smaller messages to comply with Telegram's message limits.
- **Gemini API Testing:** Includes a separate script to test Gemini API connectivity.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Gemini API | AI response generation |
| Google Gen AI SDK | Gemini API integration |
| python-telegram-bot | Telegram bot development |
| python-dotenv | Environment variable management |
| Async Programming | Handling Telegram messages asynchronously |

**AI Model:** `gemini-3.5-flash-lite`

---

## 🏗️ System Architecture

DermoGPT follows a simple AI-powered conversational workflow.

```mermaid
flowchart TD
    A([User]) --> B[Telegram Bot]
    B --> C[Receive User Message]
    C --> D[Build AI Prompt]
    D --> E[Google Gemini API]
    E --> F[Generate AI Response]
    F --> G[Process Response]
    G --> H[Send Response to Telegram]
    H --> I([User Receives Answer])
```

### Workflow Explanation

1. The user sends a message through Telegram.
2. The Telegram bot receives the message.
3. The application prepares a prompt containing the user's question and DermoGPT's response guidelines.
4. The prompt is sent to the Google Gemini API.
5. Gemini generates an educational response.
6. The application processes the generated response.
7. The response is delivered to the user through Telegram.

---

## 📁 Project Structure

```text
DermoGPT/
│
├── bot.py
│   └── Main Telegram bot application
│
├── test_gemini.py
│   └── Gemini API connection testing
│
├── .env
│   └── API keys and bot token
│
├── .gitignore
│   └── Files excluded from Git
│
└── README.md
    └── Project documentation
```

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd DermoGPT
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install google-genai python-telegram-bot python-dotenv
```

Alternatively, create a `requirements.txt` file:

```text
google-genai
python-telegram-bot
python-dotenv
```

Install using:

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Configuration

Create a `.env` file in the project directory.

Add the following environment variables:

```env
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
GEMINI_API_KEY=your_gemini_api_key
```

### API Configuration

- **TELEGRAM_BOT_TOKEN:** Obtain your Telegram bot token from BotFather.
- **GEMINI_API_KEY:** Obtain your Gemini API key from Google AI Studio.

Never share your API keys or upload your `.env` file to GitHub.

---

## 🧪 Testing Gemini API

Before running the Telegram bot, test the Gemini API connection.

Execute:

```bash
python test_gemini.py
```

The test script sends a sample prompt to Gemini:

```text
Explain what dermatology means in two sentences.
```

If the API connection is successful, the generated response will be displayed in the terminal.

---

## ▶️ Running the Application

Start the Telegram bot using:

```bash
python bot.py
```

After successful initialization, the terminal displays:

```text
DermoGPT AI is running...
```

Open Telegram, search for your bot, and start interacting with DermoGPT.

---

## 💬 Example Interaction

**User:**
```text
/start
```

**DermoGPT:**
```text
Hello! 👋 Welcome to DermoGPT.

I'm your AI skin-care information assistant.
Ask me anything about skin, hair, and nails!
```

**User:**
```text
What does dermatology mean?
```

**DermoGPT:**

The bot sends the question to Gemini and returns an AI-generated educational explanation through Telegram.

---

## 🛡️ Responsible AI and Safety

DermoGPT follows important safety guidelines:

- Provides general skin-care and dermatology education.
- Does not claim to diagnose medical conditions.
- Does not prescribe medicines or dosages.
- Recommends consulting a qualified dermatologist for persistent or concerning symptoms.
- Recommends prompt medical care for urgent symptoms.

**Disclaimer:** DermoGPT is an educational AI assistant and is not a replacement for professional medical diagnosis, treatment, or consultation.

---

## 🚀 Future Enhancements

- Add conversational memory for maintaining context across interactions.
- Integrate image-based skin-care education with appropriate safety controls.
- Support multiple languages.
- Implement a structured dermatology FAQ knowledge base.
- Improve response formatting.
- Add user authentication and request monitoring.
- Deploy the Telegram bot on a cloud platform for continuous availability.

---

## 🎓 Learning Outcomes

Through this project, the following concepts are demonstrated:

- Integrating Large Language Models into Python applications.
- Working with Google Gemini API.
- Developing Telegram bots using Python.
- Handling asynchronous message processing.
- Managing API credentials using environment variables.
- Implementing prompt engineering.
- Handling API errors and response processing.

---

## 👨‍💻 Conclusion

DermoGPT demonstrates the integration of Generative AI with Telegram to build an accessible skin-care information assistant.

By combining Python, Google Gemini, and Telegram, the project provides a conversational platform for users to explore general educational information about skin, hair, and nails.
