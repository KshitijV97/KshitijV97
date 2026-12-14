<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-light.svg" alt="Kshitij Vengurlekar â€” software factories with deterministic verification loops" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://kshitijv.vercel.app/"><img alt="Portfolio: kshitijv.vercel.app" src="https://img.shields.io/badge/Portfolio-kshitijv.vercel.app-6fd3b4?style=flat-square&labelColor=0d0f12&logo=vercel&logoColor=0d0f12"></a>
  <a href="https://www.linkedin.com/in/kshitijv97"><img alt="LinkedIn: in/kshitijv97" src="https://img.shields.io/badge/LinkedIn-in%2Fkshitijv97-6fd3b4?style=flat-square&labelColor=0d0f12&logo=linkedin&logoColor=0d0f12"></a>
  <a href="mailto:writetokshitij@gmail.com"><img alt="Email: say hello" src="https://img.shields.io/badge/Email-say_hello-6fd3b4?style=flat-square&labelColor=0d0f12&logo=gmail&logoColor=0d0f12"></a>
  <a href="https://kshitijv.vercel.app/resume.pdf"><img alt="RÃ©sumÃ© (PDF)" src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-6fd3b4?style=flat-square&labelColor=0d0f12&logo=adobeacrobatreader&logoColor=0d0f12"></a>
</p>

I build agentic loops that ship code from ticket to deploy, and the checks that prove they did it right.

Six years at **HSBC** and **Deutsche Bank** (Corporate Bank and DWS) on payments, cash management and ETF platforms, where correctness wasn't optional. Now an M.Eng. in Applied AI at the **University of Ottawa**, applying the same discipline to coding agents.

> A system isn't done until you can prove it did what it claims. That matters more, not less, once AI is in the loop.

**Open to:** Winter 2027 (Janâ€“Apr) and Summer 2027 (Mayâ€“Aug) co-ops Â· Applied AI, ML engineering, AI platform Â· Ottawa, Toronto or remote

---

## Selected work

| Project | What it proves | Number |
|:--|:--|:--|
| **[SwinUNETR â†’ ONNX â†’ TensorRT](https://github.com/KshitijV97/swinunetr-spleen-tensorrt)**<br><sub>PyTorch Â· MONAI Â· ONNX Â· TensorRT Â· CUDA</sub> | 3D spleen segmentation in CT, exported behind a parity check and compiled to an FP16 engine on a T4 | **5.58Ã—** faster than PyTorch FP32, same Dice |
| **[AI data governance for PIPEDA](https://github.com/KshitijV97/ai-powered-data-governance)**<br><sub>Python Â· OpenMetadata Â· Presidio Â· MCP</sub> | AI-assisted metadata for a synthetic Canadian bank, with an MCP assistant for privacy questions | PII F1 **0.78 â†’ 0.94** on 145 labelled columns |
| **[Pursuit Kit](https://github.com/KshitijV97/pursuit-kit)**<br><sub>Python Â· Playwright Â· OpenCode Go</sub> | Tailored rÃ©sumÃ©s where every claim traces back to recorded evidence | Apache-2.0 Â· **2** CI workflows |
| **[CraftRail](https://github.com/KshitijV97/craft-rail)**<br><sub>Go Â· ADRs Â· GitHub Actions</sub> | Deterministic verification gate: proves each acceptance criterion from real evidence at each commit | Apache-2.0 Â· pre-alpha |
| **[Vouchor](https://github.com/KshitijV97/vouchor)**<br><sub>Python Â· Ollama Â· LLM agents</sub> | Self-hosted assistant where every action is checked, approved and proven after it runs | AGPL-3.0 Â· design stage |
| **[GCP Fintech Playbook](https://github.com/KshitijV97/gcp-fintech-architecture-playbook)**<br><sub>Terraform Â· Google Cloud Â· OPA</sub> | One GDPR fraud platform built four ways, extended to PIPEDA, with policy-as-code | **4** reference architectures |
| **[Between Us](https://github.com/KshitijV97/between-us)**<br><sub>Go Â· React Â· SQLite Â· OpenTelemetry</sub> | Local-first: chat exports become metrics and cited answers, and nothing leaves the machine | **4** CI workflows |
| **[IPL Auction War Room](https://github.com/KshitijV97/ipl-auction-war-room)**<br><sub>Python Â· analytics Â· GitHub Pages</sub> | Open-data model for the IPL 2027 auction: rules engine, recorded 2026 backtest and bid ceilings | **77** sales replayed Â· live site |

<details>
<summary><b>More work</b>: smart-grid forecasting, a booking engine, a dev platform, and older practice work</summary>

<br>

`smart-grid-analytics`: next-day Ottawa load forecasting (XGBoost, Go, Terraform) Â·
`discover-tarkarli`: a live booking platform where a Postgres exclusion constraint makes double-booking impossible Â·
`dev-platform`: a zero-cost Canadian dev platform on Oracle Always Free Â·
older practice work and hackathon prototypes are on the [portfolio](https://kshitijv.vercel.app/).

</details>

---

## How I build

Every featured repo follows the same loop: the agent writes the code, and a deterministic check decides whether it ships.

```text
  spec  â”€â”€â–¶  agent  â”€â”€â–¶  guardrails  â”€â”€â–¶  deterministic check  â”€â”€â–¶  merge
  AGENTS.md  Claude Code   hooks, OPA,      tests, CI, parity
  ADRs       OpenCode      policy-as-code   and benchmark gates
             Antigravity
```

| Agent | Role in the loop | Where it shows up |
|:--|:--|:--|
| **Claude Code** | Primary agent. Working repos carry a `CLAUDE.md` contract, with hooks and skills in `.claude/` | [craft-rail](https://github.com/KshitijV97/craft-rail) Â· [pursuit-kit](https://github.com/KshitijV97/pursuit-kit) Â· [discover-tarkarli](https://github.com/KshitijV97/discover-tarkarli) Â· [ai-powered-data-governance](https://github.com/KshitijV97/ai-powered-data-governance) |
| **OpenCode** | Open-source (MIT) agent that runs from the same `AGENTS.md` contract, so specs aren't tied to one vendor | [finops-foundry](https://github.com/KshitijV97/finops-foundry) (`opencode.json` Â· `.opencode/`) |
| **Antigravity** | Google's agent-first IDE, working from the same `AGENTS.md` rules | `AGENTS.md` in [craft-rail](https://github.com/KshitijV97/craft-rail) Â· [vouchor](https://github.com/KshitijV97/vouchor) |
| **CraftRail** | My own agent-neutral framework that keeps requirements, ADRs and verification evidence in step | [craft-rail](https://github.com/KshitijV97/craft-rail) |

Agent-written commits carry a `Co-Authored-By` trailer, so you can check which code came from an agent instead of taking my word for it.

## Live evidence

<!-- METRICS:START -->
| Signal | Value | Measured as |
|:--|:--|:--|
| Commits to my public repos, last 12 months | **443** | <sub>author = me, non-fork repos</sub> |
| …of which written with a coding agent | **292** (66%) | <sub>commit carries a `Co-Authored-By` trailer naming the agent</sub> |
| Active repos with an agent contract | **7 AGENTS.md** · **9 CLAUDE.md** | <sub>file at repo root</sub> |
| Repos configured for Claude Code / OpenCode / Antigravity | **9** / **1** / **0** | <sub>`CLAUDE.md`·`.claude/` / `opencode.json`·`.opencode/` / `.agent/`·`GEMINI.md`</sub> |
| Active repos gated by CI | **13** of 14 (24 workflows) | <sub>`.github/workflows/*.yml`</sub> |
| Active repos under an OSI-approved licence | **10** of 14 | <sub>GitHub-detected SPDX id</sub> |
| Repos with commits in the last 90 days | **14** | <sub>of 24 public originals</sub> |

<sub>Regenerated daily from the public GitHub API by [`update_metrics.py`](scripts/update_metrics.py) · last run 2026-12-14 20:01 UTC · "active" = a non-licence commit in the last 12 months</sub>
<!-- METRICS:END -->

---

## Experience

| When | Role | Where |
|:--|:--|:--|
| Sep 2026 â€“ now | M.Eng., Electrical & Computer Engineering (Applied AI) | University of Ottawa |
| Mar 2026 â€“ Jul 2026 | Assistant Vice President | Deutsche Bank Â· DWS (Xtrackers ETFs) |
| Jun 2022 â€“ Mar 2026 | Associate Software Engineer | Deutsche Bank Â· embedded finance (Synthix, dbFrontier) |
| Mar 2021 â€“ Jun 2022 | Software Engineer | HSBC |
| Sep 2020 â€“ Mar 2021 | Trainee Software Engineer | HSBC |

**Selected impact:** 3 products taken from blank page to production Â· 2 legacy platforms modernised Â· first 2 corporate clients live on dbFrontier Â· ~$30K in licence costs removed with an in-house headless data grid Â· ~20 min single-click release pipeline at HSBC Â· taught advanced programming in Deutsche Bank's graduate curriculum.

- **Languages** `Java` `Go` `TypeScript` `Python` `SQL`
- **AI / ML** `PyTorch` `MONAI` `CUDA` `TensorRT` `ONNX` `RAG` `MCP` `agents`
- **Backend & data** `Spring Boot` `gRPC` `event-driven` `PostgreSQL` `Data Vault 2.0`
- **Cloud & platform** `Google Cloud` `Cloud Run` `Pub/Sub` `Kubernetes` `Terraform` `Docker` `GitHub Actions`
- **Frontend** `React` `micro-frontends` `Vite` `Storybook` `WCAG 2.0 AA`

---

## Free and open-source software

I default to software that users can read, run, change and self-host.

- **Licensing:** open-source projects carry OSI licences â€” **Apache-2.0** by default ([CraftRail](https://github.com/KshitijV97/craft-rail), [Between Us](https://github.com/KshitijV97/between-us), [Pursuit Kit](https://github.com/KshitijV97/pursuit-kit)), **MIT** for the [GCP playbook](https://github.com/KshitijV97/gcp-fintech-architecture-playbook), and **AGPL-3.0** for [Vouchor](https://github.com/KshitijV97/vouchor) so hosted forks stay open. [Discover Tarkarli](https://github.com/KshitijV97/discover-tarkarli) is a live family-business booking platform, so it uses a restricted source-available licence instead.
- **Local-first and self-hosted:** Vouchor is built around local models through Ollama, and Between Us keeps your chats on your machine.
- **Built on open tools:** PyTorch, MONAI, ONNX, OpenMetadata, Presidio, OpenTelemetry, PostgreSQL, SQLite, Go, Linux. I've self-hosted mail, chat, storage and monitoring on bare metal with Ansible, Traefik and WireGuard.
- **Agent-neutral by design:** specs live in plain `AGENTS.md` and ADRs, so an open-source agent like OpenCode can do the same job as a proprietary one.

---

<p align="center">
  <sub><b>Ottawa | Toronto</b> Â· <a href="mailto:writetokshitij@gmail.com">writetokshitij@gmail.com</a> Â· <a href="https://kshitijv.vercel.app/">kshitijv.vercel.app</a> Â· <a href="https://calendly.com/writetokshitij/15min">book 15 minutes</a></sub>
</p>
