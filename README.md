<p align="center">
  <img src="assets/header.svg" alt="Oleksandr Bunin, Senior Full-Stack & AI Engineer" width="100%">
</p>

<p align="center">
  <a href="mailto:sasha192.bunin@gmail.com">Email</a> ·
  <a href="https://t.me/i_am_oleksandr_mb">Telegram</a> ·
  <a href="https://github.com/ob192?tab=repositories">Repositories</a>
</p>

8+ years in production, most of them as a senior Java engineer on SAP enterprise SaaS. Alongside that I build **Go** and **Python** services, **React** and **Next.js** frontends, **LLM agents** with evals and **local inference** on my own GPUs, and I run the paid traffic for the products I ship.

<p align="center">
  <img src="assets/stats.svg" alt="8+ years in production · 500+ tenants · 25+ builds · 48 GB local VRAM" width="100%">
</p>

## Tech skills

| Area | Tools |
|---|---|
| **Java** | Java 8–25 · Spring Boot · Spring Modulith · Spring Security · Spring Data · Hibernate · Kafka · gRPC · WebSockets · JUnit |
| **Go** | Gin · GORM · pgx · goroutines · worker pools · gotd · protobuf · Wails · MCP servers |
| **Python** | FastAPI · Pydantic · asyncio · SQLAlchemy · Alembic · Celery · aiogram · pytest · Polars |
| **Frontend & mobile** | React 19 · TypeScript · Next.js 16 · Tailwind 4 · shadcn/ui · TanStack Query · Expo · React Native |
| **LLM & agents** | LangChain · LangGraph · LlamaIndex · RAG · tool calling · MCP · LangSmith · Langfuse · Claude Code |
| **Inference & ML** | vLLM · tensor parallel · KV cache tuning · llama.cpp · Ollama · Qwen3 · AWQ · GGUF · LoRA/QLoRA · Whisper · PyTorch · XGBoost · MLflow |
| **Data** | PostgreSQL · SAP HANA Cloud · Redis · Kafka · RabbitMQ · MongoDB · pgvector · Qdrant · Elasticsearch |
| **Cloud & DevOps** | AWS · SAP BTP · Docker · Kubernetes · Helm · Terraform · GitHub Actions · Coolify · Vercel · Grafana |
| **Growth** | Meta Ads · Google Ads · TikTok Ads · Meta CAPI · GTM · GA4 · Merchant Center · Keitaro |

## Experience

**Senior Java Software Engineer** · LeverX International · SAP projects · Remote · 04/2018 – 03/2025

<details open>
<summary><b>SAP Deal Modeling Tool</b> · 2024–2025 · pricing and deal modeling for SAP Account Executives</summary>
<br>

- Java and Spring Boot services with real-time multi-user collaboration over WebSockets and SAP Harmony (CPQ) integration.
- Moved the backend from microservices to **Spring Modulith**, cutting p95 latency with in-process events.
- SAP Joule agents in Python with **LangChain** and **LangGraph** on async FastAPI, RAG over pgvector.
- Golden dataset and LLM-as-judge evals in LangSmith, run in CI on every prompt or tool change.

`Java 25` `Spring Boot 3.5` `Spring Modulith` `SAP HANA Cloud` `Redis` `FastAPI` `LangGraph` `pgvector` `React`
</details>

<details>
<summary><b>SAP Field Service Management</b> · 2021–2024 · dispatching for tens of thousands of technicians</summary>
<br>

- Spring Boot microservices across **500+ tenants**, Kafka with the transactional outbox, WebSocket updates over 20+ services.
- Job duration and arrival time models (scikit-learn, XGBoost, LightGBM) tracked in MLflow.
- Plugin compilation ~90% faster; MTTR down ~60% with Jaeger and ELK; ~90% E2E coverage.

`Java 17` `Spring Boot` `Kafka` `PostgreSQL` `Kubernetes` `Helm` `Terraform` `Jaeger` `ELK` `MLflow`
</details>

<details>
<summary><b>Earlier projects</b> · 2018–2021</summary>
<br>

Multitenant task manager, financial applications suite, Visio to BPMN converter, education platform on SAP Cloud Platform, JIRA plugins.

`Java 8` `Spring Security` `ActiveMQ` `MongoDB` `Camunda BPMN` `Atlassian Plugin SDK`
</details>

## Inference engineering

I run open models in production on my own GPUs: choosing the model, quantizing it, fitting it into VRAM, and measuring quality, latency and cost per request.

<p align="center">
  <img src="assets/inference.svg" alt="Production rig: agents, API gateway, vLLM with tensor parallel on 2× RTX 3090" width="100%">
</p>

- **Serving:** Qwen3 32B AWQ split across both cards with tensor parallel; context length, batch size and KV cache share tuned for concurrent dialogs.
- **Model selection:** Llama 3.3 70B, Gemma 3 27B and Mistral Small tested on real Russian and Ukrainian dialogs before choosing Qwen3.
- **Cost & latency:** routing across 40+ providers, local first with cloud fallback; Redis caching; SSE streaming end to end.
- **Fine-tuning:** LoRA and QLoRA adapters (PEFT) served with vLLM.
- **Speech & vision:** Whisper, LLM and streaming TTS pipelines; local OCR and LaMa inpainting at $0.00 per page.

## Open source

| Repository | What it does |
|---|---|
| [**telegram-mcp-extended**](https://github.com/ob192/telegram-mcp-extended) | Telegram MCP server that lets AI agents work in Telegram like a real user. Go, gotd (MTProto), 176 commits. |
| [**gplay-go**](https://github.com/ob192/gplay-go) | Go library and CLI that downloads free Android apps from Google Play as an emulated device. Protobuf, OAuth, GPL-3.0. |

## Freelance & product builds

Client systems and products built end to end, from database schema to app store to the ads that bring the first users. 2018 – present.

| Project | What it is | Stack |
|---|---|---|
| [**Scheroh**](https://scheroh.ch) | Swiss e-commerce store: Payrexx (TWINT, Klarna), bexio ERP sync, Swiss Post, nFADP data residency. 680+ commits, 80+ ADRs | Next.js 16 · Medusa.js v2 · PostgreSQL · Redis |
| [**Red Auto**](https://www.redauto-school.net) | Driving school: marketing site, [theory tests](https://tests.redauto-school.net) with 2,342 questions, lesson booking | Go · Gin · Next.js 16 · Expo · Supabase |
| [**Boostin CRM**](https://app.boostin-crm.com) | Salon CRM and online booking: 3-second booking, public page per salon, monthly billing via monobank | Go · Next.js 16 · Expo · OpenAPI · Playwright |
| **Telegram sales automation** | Thousands of accounts over MTProto: lead collection, AI replies, follow-ups, on local Qwen3 | Go · gotd · MCP · vLLM |
| **Promtheon** | AI workspace: routing across 40+ model providers, RAG, LangGraph agents, voice | FastAPI · Go · LlamaIndex · Qdrant |
| **Comics translation** | EN, ES, KO, JA into Ukrainian with local-GPU OCR and inpainting, Claude Code agent as translator | Python · MCP · LaMa |
| **Adaptive learning engine** | Knowledge tracing and study plans for NMT exam preparation | Go · gRPC · PyTorch · Next.js |
| **More** | Boat rental booking, studio booking bot, paid course with Telegram access, bot hosting platform, MCP servers | Go · Python · aiogram · Next.js |

## Growth & paid acquisition

I buy traffic like an engineer: budgets set from LTV, success measured by sales rather than cheap leads, tracking wired in code before the first dollar is spent.

| Case | Channels | Budget | Result |
|---|---|---|---|
| Subscription service · Africa & Asia | Meta | $55,900 | **1,289** paying subscribers, best CAC $38.59 |
| Scheroh · Switzerland | Google + Meta | ~$10K / month | **3.0+ ROAS** |
| [Kontramarka](https://kontramarka.ua/uk/concert) · event ticketing | Meta | $300–500 / event | **6× ROAS**, 3,600+ tickets |
| Red Auto · driving school | Meta + Google | $20 / day | **~9.8× ROAS** |
| Real estate agency · Kyiv | Google | $2K / month | **$30** per qualified lead, 2.5–5× ROAS |
| iGaming projects | Meta | $500–1,000 / day | **2+ ROAS** |
| Med SPA clinic · Canada | Meta | $7,500 | **13.4%** lead-to-client, up 95.9% |

---

<p align="center">
  <b>Building something with Java, Go or LLMs?</b><br>
  <a href="mailto:sasha192.bunin@gmail.com">sasha192.bunin@gmail.com</a> · <a href="https://t.me/i_am_oleksandr_mb">Telegram</a><br>
  <sub>MSc Computer Software Engineering, BSc Applied Mathematics, Kyiv Polytechnic · English C1</sub>
</p>
