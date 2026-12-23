# Portfolio

> Personal portfolio website with a Flask backend that receives contact-form messages.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)

## Overview

A single-page portfolio (`frontend/frontend.html`) paired with a small Flask API. Visitors fill in the contact form; the API validates the name, email and message, then stores it in `messages.json`.

## Project structure

```
portfolio-/
├── app.py                  # Flask server (entry point)
├── frontend/
│   └── frontend.html       # portfolio page
├── requirements.txt
└── .gitignore
```

`messages.json` is created automatically on the first contact-form submission and is intentionally not tracked.

## Getting started

```bash
git clone https://github.com/venu-822006/portfolio-.git
cd portfolio-

python -m venv venv
source venv/bin/activate         # Windows: venv\Scripts\activate
pip install -r requirements.txt

python app.py                    # API on http://localhost:5000
```

Then open `frontend/frontend.html` in your browser and submit the contact form.

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Health check |
| POST | `/api/contact` | Submit a contact message (`name`, `email`, `message`) |
| GET | `/api/messages` | List stored messages (requires `ADMIN_TOKEN`) |

> **Security note:** `/api/messages` returns `403` unless the `ADMIN_TOKEN` environment variable is set, and requires `Authorization: Bearer <token>` or `X-Admin-Token: <token>` when enabled.
