# Translate & Speak

A Streamlit app that translates text — typed or from an uploaded file (TXT, PDF,
CSV, XLSX) — into a language you choose, using the Google Gemini API, and then
reads the translation aloud using gTTS. You can download both the translated
text and the generated MP3.

## Features

- Type text directly, or upload a `.txt`, `.pdf`, `.csv`, or `.xlsx` file
- Translate into 25+ languages via Gemini
- Convert the translation to speech (MP3) with gTTS
- Download the translated text and/or audio
- Friendly error handling for bad files, missing keys, and API hiccups

## Project structure

```
translator_app/
├── app.py                      # main Streamlit app
├── requirements.txt            # Python dependencies
├── .streamlit/
│   └── secrets.toml.example    # template for storing your API key locally
└── README.md
```

## 1. Get a Gemini API key

1. Go to https://aistudio.google.com/app/apikey
2. Sign in and create a free API key.
3. Keep it handy — you'll need it in Step 3.

## 2. Install locally

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## 3. Provide your API key (pick one)

**Option A — paste it in the sidebar** at runtime (simplest, not saved anywhere).

**Option B — environment variable**
```bash
export GEMINI_API_KEY="your-key-here"        # Windows: set GEMINI_API_KEY=...
```

**Option C — Streamlit secrets file** (recommended for repeated local use)
```bash
cp .streamlit/secrets.toml.example .streamlit/secrets.toml
# then edit .streamlit/secrets.toml and paste your key
```

## 4. Run

```bash
streamlit run app.py
```

The app opens at `http://localhost:8501`.

## How it works

1. **Input**: You either type text or upload a file. Files are parsed with
   `pypdf` (PDF), `pandas` (CSV/XLSX), or read directly (TXT).
2. **Translate**: The extracted text is sent to Gemini (`gemini-2.0-flash`)
   with a prompt asking for a direct translation with no extra commentary.
   Requests retry automatically up to 3 times on transient errors.
3. **Speak**: The translated text is passed to `gTTS`, which returns an MP3
   you can play in-browser or download.

Long inputs are capped at 8,000 characters per request (adjustable via
`MAX_CHARS` in `app.py`) to keep translations fast and reliable — for much
longer documents, consider chunking the text and translating in batches.

## Language support note

Gemini can translate into essentially any language, but gTTS only supports a
smaller set of languages for audio. The dropdown in this app is limited to
languages both tools support well. If you need a language gTTS doesn't cover,
you'll still get the translated text — just not spoken audio for it.

## Testing checklist

- [ ] Type a short sentence and translate into 3–4 different languages
- [ ] Upload a `.txt` file
- [ ] Upload a text-based `.pdf` (note: scanned/image-only PDFs won't extract text)
- [ ] Upload a `.csv` and an `.xlsx` file
- [ ] Try translating with no API key set (should show a clear error)
- [ ] Try translating with empty input (should show a clear error)
- [ ] Generate and download audio for a translation
- [ ] Confirm downloaded `.txt` and `.mp3` files open correctly

## Deployment

### Streamlit Community Cloud (free, easiest)

1. Push this project to a GitHub repository.
2. Go to https://share.streamlit.io and sign in with GitHub.
3. Click **New app**, select your repo/branch, and set the main file to `app.py`.
4. Under **Advanced settings → Secrets**, add:
   ```toml
   GEMINI_API_KEY = "your-key-here"
   ```
5. Deploy. Streamlit installs `requirements.txt` automatically.

### Render / Railway / Heroku-style platforms

1. Push the project to GitHub.
2. Create a new **Web Service** from the repo.
3. Build command: `pip install -r requirements.txt`
4. Start command:
   ```bash
   streamlit run app.py --server.port $PORT --server.address 0.0.0.0
   ```
5. Add an environment variable `GEMINI_API_KEY` with your key in the
   platform's dashboard (not in code).

### Notes for any host

- Never commit your real API key. Use platform secrets/env vars.
- gTTS requires outbound internet access at runtime (it calls Google Translate's
  TTS endpoint), so make sure your host allows outbound HTTPS.
- If you hit Gemini rate limits, the app retries automatically a few times
  before showing an error — consider adding your own backoff/queueing for
  heavy production use.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "Missing Gemini API key" | No key in sidebar/env/secrets | Add one via any of the 3 methods above |
| "No extractable text found in this PDF" | Scanned/image-only PDF | Use an OCR tool first, or paste text directly |
| Translation is slow / times out | Very long input | Lower `MAX_CHARS`, or split the document |
| "gTTS does not support the language code" | Target language has no TTS voice | Keep the text translation, skip audio for that language |
