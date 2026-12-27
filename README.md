# StudyGenie | AI Tutor

StudyGenie is a student-focused AI tutor prototype built for a college hackathon. It uses the Google Gemini API to answer questions at a selected learning level, from middle-school explanations through JEE preparation.

## Features

- AI chat endpoint powered by Google Gemini.
- Learning-level prompts for Classes 6–12 and JEE.
- Conversation history passed with each chat request.
- Simple home, login, and registration HTML pages.
- Health endpoint for deployment checks.

> **Project status:** The login and registration pages are currently standalone UI pages. This server does not yet implement account registration, authentication, or persistent chat history.

## Tech stack

- Node.js
- Express 5
- Google Gen AI SDK
- dotenv
- HTML, CSS, and browser JavaScript

## Project files

```text
.
├── index.html
├── login.html
├── register.html
├── server.js
├── test-api.js
├── package.json
├── package-lock.json
└── .env.example
```

## Requirements

- Node.js 18 or newer
- npm
- A Google Gemini API key

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/saurabh-tiwari-1/Kaushal-Kumbh-Hackathon-Extravagant.git
cd Kaushal-Kumbh-Hackathon-Extravagant
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the API key

Copy `.env.example` to `.env` and replace the placeholder:

```env
GEMINI_API_KEY=your_google_gemini_api_key
```

Never commit `.env` or paste an API key into an issue, pull request, or source file. Configure the same variable in your hosting provider's environment settings for deployment.

### 4. Start the server

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Routes

| Method | Route | Description |
|---|---|---|
| GET | `/` | Home page |
| GET | `/login` | Login UI page |
| GET | `/register` | Registration UI page |
| GET | `/health` | Server health check |
| POST | `/chat` | Generate an AI tutor response |

### Chat request

```json
{
  "message": "Explain gravity in simple words.",
  "level": "class8",
  "history": []
}
```

Supported learning levels: `class6`, `class7`, `class8`, `class9`, `class10`, `class11`, `class12`, and `jee`.

The API rejects empty or oversized messages, unsupported learning levels, and malformed or excessively long history payloads.

### Test the API

Start the server in one terminal, then run:

```bash
node test-api.js
```

## Deployment

Use the following commands on a Node.js hosting provider:

**Build command**

```bash
npm install
```

**Start command**

```bash
npm start
```

Set `GEMINI_API_KEY` in the provider's environment configuration. Do not upload a local `.env` file.

## Security notes

- Keep API credentials in environment variables.
- The server limits JSON request bodies and validates messages, learning levels, and history entries.
- The bundled pages and chat endpoint are served from the same origin; permissive wildcard CORS is not enabled.
- Add platform-level rate limiting before exposing the endpoint publicly.
- Add authentication and user-specific storage before treating the login and registration screens as real account features.

## Developer

**Saurabh Tiwari**  
[GitHub profile](https://github.com/saurabh-tiwari-1)
