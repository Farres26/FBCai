# FBCai - Farres Business Consultant AI

An AI-powered business consultant assistant built with Google Gemini 2.5 Flash.

> **Note:** You must provide your own Gemini API key for this application to work.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Getting Your API Key](#getting-your-api-key)
- [Installation](#installation)
- [Setup](#setup)
- [How to Use](#how-to-use)
- [Tips for Best Results](#tips-for-best-results)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before running FBCai, make sure you have the following installed on your computer:

- **Python 3.8 or higher** — [Download here](https://www.python.org/downloads/)
- **pip** (comes with Python) — used to install required packages
- A **Google Gemini API key** (free tier available)

---

## Getting Your API Key

FBCai requires your own Gemini API key. Here is how to get one:

1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account
3. Click **"Create API Key"**
4. Copy the generated API key and keep it somewhere safe

> **Important:** Never share your API key publicly. It is tied to your Google account and usage costs.

---

## Installation

1. **Download** the `fbc-(farres-business-consultant).zip` file from this repository
2. **Extract** the ZIP file to a folder of your choice (e.g., `C:\FBCai` or `~/FBCai`)
3. Open a **terminal** or **command prompt** and navigate to the extracted folder:
   ```
   cd path/to/FBCai
   ```
4. **Install the required dependencies** by running:
   ```
   pip install -r requirements.txt
   ```

---

## Setup

Before launching the app, you need to add your API key:

1. Locate the configuration file inside the extracted folder (e.g., `.env` or `config.py`)
2. Open it with any text editor (Notepad, VS Code, etc.)
3. Find the line that says:
   ```
   GEMINI_API_KEY = "your-api-key-here"
   ```
4. Replace `"your-api-key-here"` with your actual Gemini API key
5. Save the file

---

## How to Use

1. **Start the application** by running the following command in your terminal from the project folder:
   ```
   python main.py
   ```
2. The app will launch — either in your terminal or open a window in your browser (depending on the interface)
3. **Type your business question or prompt** in the input field and press **Enter** or click **Send**
4. FBCai will respond with AI-powered business consulting advice using Gemini 2.5 Flash
5. You can continue the conversation by asking follow-up questions

### Example Prompts

- *"How do I write a business plan for a small bakery?"*
- *"What marketing strategies work best for a new e-commerce store?"*
- *"Help me analyze the pros and cons of expanding my business."*
- *"Write me a professional email to a potential investor."*

---

## Tips for Best Results

- Be **specific** with your questions for more accurate and useful answers
- Provide **context** about your industry, business size, or goals when relevant
- Use FBCai for brainstorming, drafting documents, market analysis, and strategic planning
- You can ask it to **refine or expand** on any answer it gives

---

## Troubleshooting

**"Invalid API Key" error:**
Make sure you copied your full Gemini API key correctly and saved the config file properly.

**"Module not found" error:**
Run `pip install -r requirements.txt` again to ensure all dependencies are installed.

**The app won't start:**
Confirm you are using Python 3.8+ by running `python --version` in your terminal.

**Slow responses:**
This is normal for AI models. Response time depends on your internet connection and query complexity.

---

## About

FBCai (Farres Business Consultant AI) was built using [Google Gemini 2.5 Flash](https://deepmind.google/technologies/gemini/). Each user runs the app with their own API key to keep usage independent and avoid shared billing.

---

*Made by Farres26*
