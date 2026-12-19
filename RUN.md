# Run the AI-enabled prototype

Python 3.11+ recommended.

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export OPENAI_API_KEY='your-key'
uvicorn server:app --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000 for the assessment dashboard and http://127.0.0.1:8000/studio for PDF extraction, AI tutoring and study planning. Never commit your API key. This is a local single-user prototype; do not expose it publicly without authentication, rate limiting and privacy controls. No PostgreSQL or Next.js is implemented. AI outputs may be inaccurate.
