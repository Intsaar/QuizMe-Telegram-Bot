# QuizMe — Telegram Bot

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini%202.5%20Flash-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)

## Overview

QuizMe is a Telegram bot that extracts multiple-choice questions from exam PDFs and replays them as native Telegram quiz polls. A user sends a PDF, the bot renders its pages as images, and Gemini 2.5 Flash (vision) extracts each question, its options, the correct answer, and a short explanation as structured JSON. Questions are then delivered one at a time as Telegram quiz polls with instant right/wrong feedback.

The extraction prompt preserves the source language (for example Arabic or English) and the original wording, so scanned or photographed exams can be practiced in their original form.

## Features

- **PDF-to-quiz extraction** — renders up to the first 10 pages of a PDF at 200 DPI with PyMuPDF and sends the page images to Gemini 2.5 Flash.
- **Structured output** — the model is constrained to a Pydantic schema (`Quiz` / `Question`), so questions arrive as validated JSON rather than free text.
- **Native Telegram quiz polls** — each question is sent as a Telegram quiz poll (`Poll.QUIZ`) with the correct option marked and an explanation shown after answering.
- **Language preservation** — questions and options stay in the language of the source document.
- **Session control** — `/start` explains usage, `/stop` halts question streaming mid-quiz, and a `user_data` flag tracks whether a session is active.
- **Webhook deployment** — runs behind an aiohttp webhook server with a secret token check, suited to hosting on Render; a `/health` endpoint supports platform health checks.
- **Defensive limits** — questions are truncated to Telegram's limits (300 characters for the question, 100 per option), temporary PDFs are deleted after processing, and failures return a friendly retry message.

## Architecture

```mermaid
flowchart TD
    A[User sends PDF in Telegram] --> B[Telegram webhook POST /webhook]
    B --> C[python-telegram-bot Application]
    C --> D[Download PDF to temp file]
    D --> E[PyMuPDF renders up to 10 pages at 200 DPI]
    E --> F[Gemini 2.5 Flash vision extraction]
    F --> G[Pydantic Quiz schema validation]
    G --> H[Stream questions as Telegram quiz polls]
    H --> I{User sends /stop?}
    I -->|Yes| J[Stop streaming]
    I -->|No| H
```

The webhook handler verifies the `X-Telegram-Bot-Api-Secret-Token` header before passing updates to the bot application. Gemini is called with `asyncio.to_thread` so the synchronous SDK call does not block the event loop.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | Python |
| Bot framework | python-telegram-bot (async) |
| AI model | Gemini 2.5 Flash via google-genai |
| PDF rendering | PyMuPDF (`fitz`), Pillow |
| Data validation | Pydantic |
| Web server | aiohttp (webhook + health check) |
| Configuration | python-dotenv |
| Hosting | Render (webhook-based) |

## Setup

### Prerequisites

- Python 3.10+
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/)
- A public HTTPS URL for the webhook (for example a Render web service, or a tunnel for local testing)

### Install

```bash
git clone https://github.com/Intsaar/QuizMe-Telegram-Bot.git
cd QuizMe-Telegram-Bot
pip install -r requirements.txt
```

### Configure

Create a `.env` file in the project root:

```text
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
GEMINI_API_KEY=your_gemini_api_key
WEBHOOK_URL=https://your-public-url.example.com
SECRET_TOKEN=choose_a_random_secret
PORT=10000
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `TELEGRAM_BOT_TOKEN` | Yes | Bot token from BotFather |
| `GEMINI_API_KEY` | Yes | Gemini API key |
| `WEBHOOK_URL` | Yes | Public base URL Telegram posts updates to (`/webhook` is appended) |
| `SECRET_TOKEN` | Recommended | Shared secret verified on every webhook request |
| `PORT` | No | Port for the aiohttp server (defaults to `10000`) |

### Run

```bash
python quizMe.py
```

On startup the bot registers its webhook with Telegram and serves `POST /webhook` plus `GET /health`.

## Usage

1. Open the bot in Telegram and send `/start`.
2. Send a PDF containing multiple-choice questions (the first 10 pages are processed).
3. Answer each quiz poll as it arrives; Telegram shows whether you were right, plus a short explanation.
4. Send `/stop` at any time to end the current quiz.

## Project Structure

```text
QuizMe-Telegram-Bot/
├── quizMe.py          # Bot handlers, Gemini extraction, webhook server
├── requirements.txt   # Python dependencies
├── .gitignore
└── README.md
```

## Design Decisions & Challenges

- **Polling → webhook:** the bot was moved from long polling to a webhook architecture so it can run as a standard web service on Render, wake on demand, and expose a health-check endpoint. Incoming updates are authenticated with Telegram's secret-token header.
- **Vision instead of text extraction:** exam PDFs are often scanned images with complex layouts, so pages are rendered and read by a vision model rather than relying on embedded text.
- **Schema-constrained generation:** forcing Gemini to return a Pydantic `Quiz` object avoids brittle text parsing and guarantees each question has options, a correct index, and an explanation.
- **Respecting Telegram limits:** poll questions and options are truncated to Telegram's character limits, and questions are streamed with a short delay so users can answer at their own pace.
- **Non-blocking AI calls:** the synchronous Gemini SDK call runs in a worker thread to keep the async bot responsive.

## Future Improvements

- Add a polling fallback for local development without a public URL.
- Support more than 10 pages with batched extraction and progress updates.
- Generate new questions from study material, not only extract existing ones.
- Track per-user scores and review of incorrectly answered questions.
- Add automated tests (for example with pytest) for parsing and truncation logic.
