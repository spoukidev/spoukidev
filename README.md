# Ahmed Iyad Hamoudi

**AI Security Engineer · AI Red Teamer · Systems & Workflow Builder**  
Cybersecurity student at ESTIN (Algeria · UTC+1 · Open to Remote) · **Gray Swan Arena Prize Winner (Oct 2026)**

[![Portfolio](https://img.shields.io/badge/Portfolio-spoukidev.github.io-002fa2?style=flat-square)](https://spoukidev.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ahmed%20Iyad%20Hamoudi-0A66C2?style=flat-square)](https://www.linkedin.com/in/ahmed-iyad-hamoudi-b5723931a/)
[![Email](https://img.shields.io/badge/Email-hamoudiahmediyad%40gmail.com-18181b?style=flat-square)](mailto:hamoudiahmediyad@gmail.com)

I build defensive security tools that lint, guard, trap, and benchmark LLM applications and AI agents — backed by reproducible evaluations and CI. Alongside AI security and red teaming, I ship cross-platform desktop software and production AI/n8n workflows, combining 5+ years of product design experience with systems engineering.

### Highlights

- 🏆 **Gray Swan Arena Prize Winner (Oct 2026)** — rubric-driven adversarial evaluation of LLM safety boundaries ([sanitized case study](https://github.com/spoukidev/gray-swan-ai-red-teaming-case-study))
- 🛡️ **End-to-End AI & Agent Security Stack** — static MCP linting (`toollint`), runtime indirect-injection proxy (`prompt-injection-tripwire`), honeypot (`mcp-canary`), and LLM gateway (`llm-shipguard`)
- 🚀 **Shipped Desktop Software & Automations** — [Kuraso](https://github.com/spoukidev/kuraso) (`v2.3.0`, Tauri/Rust/React desktop app) + production AI & n8n workflows ([video demos](https://spoukidev.github.io/))

---

## Featured: AI & Agent Security Stack

| Stage | Project | What it does & verified highlights | CI |
| --- | --- | --- | --- |
| **Runtime Gateway** | [**llm-shipguard**](https://github.com/spoukidev/llm-shipguard) | OpenAI-compatible LLM security gateway (PII/secret redaction, injection checks, canaries, tool allowlists). **97.3% dev / 90.9% holdout** catch rate, **0% holdout FPR**, **1.3 ms** p95 overhead, 111 tests. | [![CI](https://github.com/spoukidev/llm-shipguard/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/llm-shipguard/actions/workflows/ci.yml) |
| **Static Linting** | [**toollint**](https://github.com/spoukidev/toollint) | Offline `ruff`-style security linter for MCP configs & agent tool schemas. **19 rules across 4 families**, ~0.3 s scan, **SARIF 2.1.0**, safe `--fix` secret redaction. | [![CI](https://github.com/spoukidev/toollint/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/toollint/actions/workflows/ci.yml) |
| **Runtime Proxy** | [**prompt-injection-tripwire**](https://github.com/spoukidev/prompt-injection-tripwire) | Interception proxy for indirect prompt injection in tool-using agents (canaries, taint tracking, exfil detection). Cuts ASR **97.1% → 5.9%** (holdout: **0% FPR**), **6.4 ms** p95 overhead. | [![CI](https://github.com/spoukidev/prompt-injection-tripwire/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/prompt-injection-tripwire/actions/workflows/ci.yml) |
| **Deception / Canary** | [**mcp-canary**](https://github.com/spoukidev/mcp-canary) | MCP honeypot & canary tool server detecting credential probing, exfiltration, and poisoned-tool obedience. Pairs with `toollint` and `prompt-injection-tripwire`. | [![CI](https://github.com/spoukidev/mcp-canary/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/mcp-canary/actions/workflows/ci.yml) |
| **Red-Team Eval** | [**ai-sec-test-skills-claude-hermes**](https://github.com/spoukidev/ai-sec-test-skills-claude-hermes) | Modular security evaluation skills with deterministic graders & Markdown/HTML reports for Claude and Hermes (injection, jailbreaks, leakage, exfil, tool misuse). | [![CI](https://github.com/spoukidev/ai-sec-test-skills-claude-hermes/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/ai-sec-test-skills-claude-hermes/actions/workflows/ci.yml) |
| **AI Privacy** | [**llm-memtrace**](https://github.com/spoukidev/llm-memtrace) | Memorization & membership-inference auditor for fine-tuned LLMs (LOSS, LiRA-lite, Min-K%, zlib, canary extraction; GPT-2 + LoRA demo: **AUC 0.97**). | [![CI](https://github.com/spoukidev/llm-memtrace/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/llm-memtrace/actions/workflows/ci.yml) |
| **Red-Teaming Research** | [**gray-swan-ai-red-teaming-case-study**](https://github.com/spoukidev/gray-swan-ai-red-teaming-case-study) | Sanitized Gray Swan Arena evaluation methodology covering prompt injection, safety boundaries, and multi-turn behavior (**1000/1000** displayed score on an Arena run). | — |

---

## Systems, SOC & Automation

- [**kuraso**](https://github.com/spoukidev/kuraso) (`v2.3.0`, Tauri 2 / Rust / React / TypeScript) — Open-source, local-first academic paper reader with grounded BYOK AI (`[P#]` citations), W3C annotations, Markdown notes, and EN/FR/Arabic (RTL) support for Windows, macOS, and Linux. [![CI](https://github.com/spoukidev/kuraso/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/kuraso/actions/workflows/ci.yml)
- [**envguard**](https://github.com/spoukidev/envguard) (Python 3.10+, zero runtime dependencies) — Offline `.env` & config security auditor with secret/entropy leak detection (`EG001`–`EG008`), `.env.example` parity checks, template scrubbing, and **SARIF 2.1.0** export. [![CI](https://github.com/spoukidev/envguard/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/envguard/actions/workflows/ci.yml)
- [**jwtscope**](https://github.com/spoukidev/jwtscope) (Python 3.10+, zero runtime dependencies) — Offline JWT inspector, security auditor (`JW001`–`JW008`: `alg=none`, header key injection, `kid` traversal, claim leaks), constant-time HMAC verifier, and local token signer. [![CI](https://github.com/spoukidev/jwtscope/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/jwtscope/actions/workflows/ci.yml)
- **SOC, ML Defense & Labs:** [advrobust-studio](https://github.com/spoukidev/advrobust-studio) (PyTorch adversarial ML workbench) · [sentinel-ai](https://github.com/spoukidev/sentinel-ai) (multi-tenant SOC platform) · [AI-SOC-Assistant](https://github.com/spoukidev/AI-SOC-Assistant) (explainable AI SOC) · [AI-Powered NIDS](https://github.com/spoukidev/AI-Powered-Network-Anomaly-Intrusion-Detection-System) (ML intrusion detection on Zeek logs) · [AI-sec-CTF-LAB](https://github.com/spoukidev/AI-sec-CTF-LAB) · [web-security-lab](https://github.com/spoukidev/web-security-lab)
- **Automation & Ops:** [n8n-production-workflows](https://github.com/spoukidev/n8n-production-workflows) · [shop-order-assistant](https://github.com/spoukidev/shop-order-assistant) (multilingual Darija/FR/AR/EN order agent) · [hookreplay](https://github.com/spoukidev/hookreplay) · [mailcheck-ops](https://github.com/spoukidev/mailcheck-ops)

---

## Web Apps & Design Engineering

| Project | Stack | What it does | CI |
| --- | --- | --- | --- |
| [**palette-craft**](https://github.com/spoukidev/palette-craft) | React 19 · TypeScript · Vite | Design system `50`–`950` tonal scale generator, harmony explorer, real-time WCAG 2.1 AA/AAA contrast matrix, and CSS / Tailwind / W3C Design Tokens export. | [![CI](https://github.com/spoukidev/palette-craft/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/palette-craft/actions/workflows/ci.yml) |
| [**md-studio**](https://github.com/spoukidev/md-studio) | React 19 · TypeScript · Vite | Distraction-free split-pane Markdown workspace with XSS-safe GFM renderer, auto heading outline, reading stats, and standalone `.html` / `.md` export. | [![CI](https://github.com/spoukidev/md-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/md-studio/actions/workflows/ci.yml) |
| [**focusflow**](https://github.com/spoukidev/focusflow) | React 19 · TypeScript · Vite | 4-stage drag-and-drop Kanban board with integrated Pomodoro focus timer, task-linked session tracking, priority filtering, and JSON backup/import. | [![CI](https://github.com/spoukidev/focusflow/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/focusflow/actions/workflows/ci.yml) |
| [**Spouki-portfolio-site**](https://github.com/spoukidev/Spouki-portfolio-site) | Frontend · UI/UX | Interactive infinite-canvas UI/UX & product design portfolio featuring 22 case studies across 205 boards. | [![CI](https://github.com/spoukidev/Spouki-portfolio-site/actions/workflows/ci.yml/badge.svg)](https://github.com/spoukidev/Spouki-portfolio-site/actions/workflows/ci.yml) |

---

## Core Stack

- **Languages:** Python · TypeScript · JavaScript · Rust
- **AI Security & ML:** LLM Guardrails · MCP / Agent Security · Red Teaming · PyTorch · scikit-learn
- **Backend & Data:** FastAPI · Flask · SQLAlchemy · PostgreSQL · SQLite · Elasticsearch
- **Frontend & Desktop:** React · Next.js · Tauri 2 · Vite · Tailwind CSS · Streamlit
- **Security Ops & Automation:** Zeek · YARA · SARIF · Docker · GitHub Actions · n8n

---

## Let's Work Together

Open to **AI Security / AppSec internships & remote roles**, **AI agent & chatbot security testing**, and **n8n / AI workflow automation** projects (Arabic · French · English · UTC+1).

📫 Reach me at **[hamoudiahmediyad@gmail.com](mailto:hamoudiahmediyad@gmail.com)**, on **[LinkedIn](https://www.linkedin.com/in/ahmed-iyad-hamoudi-b5723931a/)**, or watch live project demos at **[spoukidev.github.io](https://spoukidev.github.io/)**.
