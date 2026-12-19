### AI Engineer · LLM applications · AI automation · full-stack

I build LLM-powered systems that are grounded, observable and safe to operate:
retrieval-augmented question answering, multi-agent workflows whose outputs are verified, and the
infrastructure that sits between applications and model APIs.

**How I work.** I build with AI coding agents as a force multiplier and hold the result to normal
engineering standards: typed interfaces, automated tests and CI, a secret scan before every push,
documentation that states its limits, and screenshots taken from the running software.

#### Featured projects

| Project | What it demonstrates | Stack |
|---|---|---|
| [**ai-document-intelligence**](https://github.com/egyyy7-ship-it/ai-document-intelligence) | RAG over PDFs: hybrid BM25 + vector retrieval fused with RRF, answers with page-level citations validated against their sources, conversation memory, SQLite or pgvector | Python · FastAPI · pgvector · Claude |
| [**llm-gateway**](https://github.com/egyyy7-ship-it/llm-gateway) | OpenAI-compatible gateway: multi-provider routing, retries with jitter, circuit breaking, fallbacks, virtual keys with rate limits and budgets, token/cost/latency metrics and a dashboard | TypeScript · Fastify · Prometheus |
| [**multi-agent-workflow-engine**](https://github.com/egyyy7-ship-it/multi-agent-workflow-engine) | Planner, researcher, executor and reviewer agents with typed outputs; the reviewer verifies quotes and recomputes every number; checkpoints, resume and execution traces | Python · Pydantic · Claude structured outputs |

Each project runs without an API key (an offline mode backs the tests, CI and demos) and switches
to Claude when one is configured.

#### Focus

- Retrieval-augmented generation and grounding you can check
- Agent orchestration with verification, retries and recovery
- LLM infrastructure: routing, reliability, cost and latency observability
- Workflow automation with n8n, APIs and webhooks

#### Toolbox

Python · TypeScript · FastAPI · Fastify · Pydantic · Zod · PostgreSQL / pgvector · SQLite ·
Docker · GitHub Actions · Anthropic Claude API · OpenAI-compatible APIs · n8n · pytest · Vitest ·
Playwright
