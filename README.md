# LLM Semantic Search Telegram Bot

> **Problem:** teams drown in feeds, docs and chats; keyword search misses meaning and nobody reads everything.
>
> **For whom:** product teams and operations groups that want a practical AI assistant over their own content — in a channel they already use.
>
> **What this demonstrates:** RSS ingestion and deduplication, LLM summarisation (Groq), embeddings (Hugging Face), semantic search over PostgreSQL + pgvector, a Telegram interface with per-user rate limiting, and security-conscious design (parameterised queries, isolated LLM boundary, secrets via environment variables).
>
> **Honest scope:** this is a **working prototype / portfolio project**, not a production service with SLA. It shows the architecture and the safeguards; hardening, monitoring and scaling would be scoped per client.
>
> **Hire me on Fiverr** — AI implementation consulting packages from **150 USD**: https://www.fiverr.com/samrdzv1/consult-on-ai-implementation-for-your-product-and-build-an-mvp-roadmap

---

## How it works

1. **Ingestion** (`scripts/pipeline_ingesta.py`) — pulls RSS feeds, deduplicates, summarises with an LLM and publishes to a Telegram group.
2. **Embeddings** — articles are embedded via the Hugging Face Inference API and stored in PostgreSQL with the `vector` extension (pgvector).
3. **Semantic search** (`scripts/bot_listener.py`) — users ask questions in Telegram; the bot retrieves the most relevant content by meaning, not keywords, and answers with an LLM.
4. **Security** — parameterised SQL (`database/connection.py`), a single isolated LLM boundary (`utils/ai_handler.py`), rate limiting per user, and credentials only via `.env` (see `.env.example`, never commit real secrets).

## Stack

Python 3.11+ · PostgreSQL + pgvector · Groq LLMs · Hugging Face embeddings · Telegram Bot API · systemd

## Project structure

```
config/     database/     deploy/     scripts/     sql/     tests/     utils/
.env.example   requirements.txt   requirements-dev.txt
```

## Quick start

```bash
git clone https://github.com/samdrzpolsk26/llm-semantic-search-telegram-bot.git
cd llm-semantic-search-telegram-bot
cp .env.example .env   # fill in your own tokens — never commit .env
pip install -r requirements.txt
```

## Hire me

Want an AI assistant over your docs, tickets or product data — with honest feasibility, cost control and an MVP roadmap first? **Packages from 150 USD on Fiverr:** https://www.fiverr.com/samrdzv1/consult-on-ai-implementation-for-your-product-and-build-an-mvp-roadmap
