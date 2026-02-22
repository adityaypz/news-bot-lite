# news-bot-lite

Lightweight macro news bot (free-tier). Pulls headlines from RSS sources and writes a daily update file.

## Quick start
```bash
cd news-bot-lite
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python news_bot.py
```

## Configure sources
Edit `news_sources.txt` with any RSS feeds (one per line).

## Output
- `output/updates.txt`

## Notes
- MVP / demo. Manual review before posting.
```
