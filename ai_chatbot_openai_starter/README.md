# AI Chatbot Starter Project

A simple portfolio-ready AI chatbot web app built with **FastAPI**, **Jinja2**, and the **OpenAI API**.

## Why this project is good for your resume
- Shows API integration skills
- Demonstrates prompt handling and backend logic
- Easy to deploy on Render, Railway, or Azure App Service
- Good starter project for AI Engineer / Software Engineer applications

## Features
- Chat UI in the browser
- FastAPI backend
- OpenAI API integration
- Environment variable support
- Basic error handling

## Tech Stack
- Python
- FastAPI
- OpenAI SDK
- HTML/CSS/JavaScript
- Uvicorn

## Project Structure
```
ai_chatbot_openai_starter/
├── app/
│   ├── main.py
│   ├── templates/
│   │   └── index.html
│   └── static/
│       └── style.css
├── .env.example
├── requirements.txt
└── README.md
```

## Setup
1. Create a virtual environment
2. Install dependencies
3. Add your API key
4. Run the app

```bash
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
# .venv\Scripts\activate   # Windows
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

Open: `http://127.0.0.1:8000`

## .env
Create a `.env` file from `.env.example` and set:

```env
OPENAI_API_KEY=your_key_here
OPENAI_MODEL=gpt-4.1-mini
```

## Resume Bullet Points
- Built an AI chatbot web application using FastAPI and OpenAI API for real-time question answering.
- Developed backend endpoints, prompt handling, and a browser-based chat interface.
- Structured the app for deployment using environment variables and production-ready project layout.

## Next Improvements
- Add conversation memory
- Add user authentication
- Store chat history in a database
- Deploy to Azure App Service
