# Google Trends Trending Now Report

All files in one folder — zip and upload to GitHub. No subfolders.

## Files

- `app.py` — Streamlit app (main entry for Streamlit Cloud)
- `dataforseo_api.py` — DataForSEO API client
- `requirements.txt` — Python dependencies
- `.env.example` — local credentials template (copy to `.env`, do not upload `.env`)

## Local run

```bash
pip install -r requirements.txt
copy .env.example .env
```

Edit `.env` with your DataForSEO login and password, then:

```bash
streamlit run app.py
```

## Streamlit Cloud

1. Zip this folder (only the files above + README) and upload to GitHub, or push the repo.
2. [share.streamlit.io](https://share.streamlit.io/) → New app → **Main file path:** `app.py`
3. **Secrets** (App settings → Secrets):

```toml
DATAFORSEO_LOGIN = "your_login@example.com"
DATAFORSEO_PASSWORD = "your_api_password"
```

4. Deploy. Credentials are not stored in the repo.

## Requirements

DataForSEO account with **OnPage API** and **SERP API** enabled.
