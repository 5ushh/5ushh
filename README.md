<h1 align="center">sush.build<span>_</span></h1>

<p align="center"><code>$ whoami → Sushmitha Vashist · AI engineer · Forward Deployed Engineer · AI Security · NYC</code></p>
<p align="center"><b>I build AI tools that still work after the demo ends.</b></p>

<p align="center">
  <a href="mailto:sushmithavashiw@gmail.com"><img src="https://img.shields.io/badge/email-222?style=flat-square&logo=gmail&logoColor=white" /></a>
  <a href="[https://www.linkedin.com/in/YOUR_LINKEDIN](https://www.linkedin.com/in/sushmitha-vashist-5a4a3022a/)"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="https://sushmithavashist.is-a.dev"><img src="[https://img.shields.io/badge/portfolio-222?style=flat-square](https://engineering.nyu.edu)" /></a>
  <img src="[https://img.shields.io/badge/NYU%20Tandon-MS%20'26-57068C?style=flat-square](https://engineering.nyu.edu)" />
</p>

---

## How a question gets answered

The pipeline I wire up for RAG apps. Every step is a place things can break, so every step gets a check.

```mermaid
flowchart LR
    Q[Question] --> R[Retrieve<br/>vector search]
    R --> RR[Rerank<br/>top-k context]
    RR --> L[LLM<br/>grounded answer]
    L --> C{Check<br/>citations + evals}
    C -- pass --> A[Answer]
    C -- fail --> R
    C -- escalate --> H[Human]
```

## Working on now

```text
▸ eval harness for a retrieval bot · checking when answers drift
▸ agent tool calling across Claude Code and Codex · failing closed on bad args
▸ reading on evals, guardrails, and agent reliability
$ status: open to hard problems in New York
```

## Pre-deploy checklist

Four questions I ask before any AI feature goes live.

| # | Question |
|---|---|
| 01 | What happens when retrieval returns nothing? |
| 02 | Can I trace every answer back to its source? |
| 03 | Which eval would catch a regression before users do? |
| 04 | Who gets paged, and what can they turn off? |

## Tradeoffs I'd defend

- **Postgres + pgvector** before a dedicated vector DB, until scale forces the move.
- **One agent with good tools** over five agents passing messages to each other.
- **Structured outputs** over regex-parsing free text from a model.

## Build log

Each project has one lesson I took from it.

| Project | What it does | Lesson |
|---|---|---|
| [Bastion](https://github.com/5ushh/bastion) | Red-teams a LangGraph agent with 54 attacks (prompt injection, tool misuse, PII leaks), then adds 5 guardrail layers. Attack success dropped from 43% to 0% with 0 false positives | A system prompt is a suggestion. Real security lives in tool policies and output filters, enforced in code |
| **[Hold](https://github.com/5ushh/hold)** | Climbing partner finder by grade, gym, and schedule, with an AI assistant that matches climbers and drafts intros | Matching by filters is easy. Making the AI's suggestions trustworthy is the hard part. |
| **[Moth](https://github.com/5ushh/moth)** | Local-first desktop AI chat in Electron and React | Streaming is easy. Cancelling a request cleanly across IPC is the hard part. |
| **[Misinformation Detection](https://github.com/5ushh/ai-based-misinformation-detection)** | NLP moderation with human review and audit logs | Confidence scores are not decisions. A person has to own the final call. |
| **[Transit Navigator](https://github.com/5ushh/nyc-transit-accessibility-navigator)** | Step-free routing for all 496 NYC subway stations | Good data is most of the product. The routing code came second. |
| **[IoT Health Monitor](https://github.com/5ushh/iot-health-monitor)** | Real-time sensor streaming from ESP32 over MQTT | Normalize data at the edge, or the cloud pays for every bad reading. |

## Shipped at work

- Launched 3+ full-stack features at Tiny Archives, cut React load time 20%, and served 1,000+ concurrent users.
- Built ETL pipelines for 10,000+ nested records a day at BigC and cut pipeline errors 25%.
- Reviewed 1,000+ redaction spans at micro1 with a 95%+ approval rate.

## Toolbox

<p>
  <img src="https://img.shields.io/badge/AI-0969DA?style=flat-square" />
  <img src="https://img.shields.io/badge/LLM-0969DA?style=flat-square" />
  <img src="https://img.shields.io/badge/RAG-0969DA?style=flat-square" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
</p>

---

<p align="center"><i>Open to full-time AI engineering and forward-deployed roles in New York.</i></p>
