# AI Chatbot Setup Guide

## Overview
This project includes an intelligent AI chatbot powered by [OpenRouter](https://openrouter.ai/), providing access to multiple AI models through a single unified API. The chatbot provides mental health support and can converse in both Arabic and English.

**Recommended Model: GPT-4o-mini** - Best balance of cost ($0.15/$0.60 per 1M tokens), performance, and multilingual support.

## Setup Instructions

### 1. Get Your OpenRouter API Key

1. Visit [OpenRouter.ai](https://openrouter.ai/)
2. Sign up for a free account (Google, GitHub, or MetaMask)
3. Go to [API Keys](https://openrouter.ai/keys)
4. Click "Create Key"
5. Copy your API key (starts with `sk-or-v1-...`)

### 2. Configure the API Key

You have two options:

#### Option A: Set it in .env file (recommended)
1. Create or edit `.env` file in the project root
2. Add:
   ```env
   OPENROUTER_API_KEY=sk-or-v1-your-api-key-here
   ```
3. Restart the app

#### Option B: Enter it in the app
1. Run the app
2. Navigate to the AI Chatbot screen
3. Click the settings icon (⚙️) in the app bar
4. Enter your OpenRouter API key and select a model
5. The key will be saved securely on your device

### 3. Available Models

The app supports various models via OpenRouter. Recommended models:

- **GPT-4o-mini** (`openai/gpt-4o-mini`) - ⭐ Recommended: Fast, affordable, excellent multilingual
- **GPT-4o** (`openai/gpt-4o`) - More capable, higher cost
- **Claude 3.5 Sonnet** (`anthropic/claude-3.5-sonnet`) - Excellent reasoning
- **Gemini 2.0 Flash** (`google/gemini-2.0-flash-exp`) - Fast and capable
- **Qwen 2.5 72B** (`qwen/qwen-2.5-72b-instruct`) - Great for Arabic

You can change models anytime from the settings dialog.

## Features

- **Bilingual Support**: Automatically responds in Arabic or English based on your preference
- **Mental Health Focus**: Specialized prompts for mental health and wellness support
- **Contextual Conversations**: Maintains conversation context throughout the chat
- **Beautiful UI**: Modern, user-friendly interface matching the app's design
- **Secure**: API key is stored locally using SharedPreferences

## Usage

1. From the home screen, tap "AI Chatbot" (المساعد الذكي)
2. If this is your first time, you'll be prompted to enter your API key
3. Start chatting! The AI will respond contextually to your messages

## Notes

- The API key is stored locally on your device using SharedPreferences
- OpenRouter uses a pay-as-you-go model - you only pay for what you use
- GPT-4o-mini is very affordable ($0.15/$0.60 per 1M tokens)
- For production apps, consider implementing API key management through a backend service
- OpenRouter provides higher availability through distributed infrastructure

## Troubleshooting

**Error: "Error initializing chat"**
- Make sure your OpenRouter API key is correct (starts with `sk-or-v1-`)
- Check your internet connection
- Verify you have credits in your OpenRouter account

**Chat not responding**
- Check if the API key is set correctly
- Ensure you have an active internet connection
- Verify you have sufficient credits in your OpenRouter account
- Try selecting a different model from settings
- Try clearing the chat and starting fresh

## Google Search Integration (Optional)

The Emotional Support Chatbot can now search Google to answer factual questions!

### Setup Google Custom Search API

1. **Create a Custom Search Engine:**
   - Go to [Google Custom Search](https://programmablesearchengine.google.com/)
   - Click "Add" to create a new search engine
   - Enter a name and choose "Search the entire web"
   - Click "Create"
   - Copy your **Search Engine ID (CX)**

2. **Get API Key:**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select existing one
   - Enable "Custom Search API"
   - Go to "Credentials" → "Create Credentials" → "API Key"
   - Copy your **API Key**

3. **Configure in .env file:**
   ```env
   GOOGLE_SEARCH_API_KEY=your_api_key_here
   GOOGLE_SEARCH_ENGINE_ID=your_search_engine_id_here
   ```

4. **Or set in app settings:**
   - The chatbot will prompt you to enter these if not found in .env
   - They will be saved in SharedPreferences

### How It Works

- The chatbot automatically detects questions (what, when, where, who, why, how)
- It searches Google and provides relevant information
- Emotional support queries are handled by the chatbot's built-in responses
- Works in both Arabic and English

### Example Questions

- "What is depression?"
- "How to manage anxiety?"
- "ماذا يعني الاكتئاب؟"
- "كيف أتعامل مع القلق؟"

## Pricing & Limits

### OpenRouter
- **Pay-as-you-go**: Only pay for tokens you use
- **GPT-4o-mini**: $0.15/$0.60 per 1M tokens (input/output)
- **No subscription required**: Buy credits as needed
- Check current pricing at [OpenRouter Pricing](https://openrouter.ai/models)

### Google Custom Search API
- Free tier: 100 search queries per day
- For higher limits, enable billing in Google Cloud Console

For detailed pricing information, visit [OpenRouter.ai](https://openrouter.ai/)

