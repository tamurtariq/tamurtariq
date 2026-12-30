<h1 align="center">Hi, I'm Tamur Tariq 👋</h1>

<p align="center">
  <b>AI agents · Agent harnesses · Applied AI systems · DevOps</b><br/>
  I build evidence-grounded AI products and the harnesses that make agents observable,<br/>
  reviewable, resumable and safe to use on real work.
</p>

<p align="center">
  <a href="https://foviq.com/"><img src="https://img.shields.io/badge/AI%20publication-foviq.com-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="FOVIQ"/></a>
  <a href="mailto:mm_tamur@outlook.com"><img src="https://img.shields.io/badge/Email-Let's%20talk-D14836?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Based%20in-Sangla%20Hill%2C%20Pakistan-2ea44f?style=for-the-badge" alt="Based in Sangla Hill, Pakistan"/>
</p>

---

## Open-source tools for coding agents

I build small command-line tools to answer three questions that come up when I run coding agents on real projects.

| Project | What can I check? | Release |
| --- | --- | --- |
| [**PatchTrial**](https://github.com/tamurtariq/patchtrial) | Did a new agent instruction improve the result? Run paired checks, examine regressions and keep unseen cases for the final decision. | [Python · Alpha](https://github.com/tamurtariq/patchtrial/releases/tag/v0.1.0a1) |
| [**ProcBox**](https://github.com/tamurtariq/procbox) | Did the right server stop? Track the process tree and verify port release on Windows, Linux and WSL2. | [Go · Alpha](https://github.com/tamurtariq/procbox/releases/tag/v0.6.0-alpha.1) |
| [**FailRecall**](https://github.com/tamurtariq/failrecall) | Did a shorter test log keep the evidence needed to fix the failure? Check retained diagnostics across seven test formats. | [Python · v0.5](https://github.com/tamurtariq/failrecall/releases/tag/v0.5.0) |

All three tools are MIT licensed. If you try one, I’d like to hear what failed, which version you ran and how to reproduce it.

**[PageRoost](https://github.com/tamurtariq/pageroost) · OS project in progress**
I’m exploring how Linux microVMs can keep coding sessions alive within a memory budget. The current work covers session recovery, guest memory and resource limits on a single KVM host.

## What I build

My current work sits at the intersection of AI engineering, agent orchestration and production infrastructure.

- **Agent harnesses** with explicit plans, bounded actions, tool permissions, trace ledgers, evaluation gates, resumable state and human approval points.
- **Evidence-grounded AI systems** that research, rank sources, map claims to evidence, verify outputs and hand work to a person for review.
- **Local and on-device AI** for private retrieval, grounded question answering and offline workflows.
- **Content and media pipelines** where specialist agents collaborate through documented artifacts while deterministic checks enforce quality and provenance.
- **Production platforms** built with Python, TypeScript, Kotlin, Cloudflare, Supabase, containers, CI/CD and infrastructure automation.

## Selected AI and agent work

Most of this work is under active development in private repositories. These summaries reflect the current project state.

| Project | What it demonstrates | Current state |
|---|---|---|
| **Business Finder** | Research agents compare demand and check sources to decide which business ideas merit a small trial. | Local research prototype. |
| **Agentic SDLC harness** | Commander-and-worker coding workflow with trace IDs, model separation, token and cost caps, protected stops, evaluations and draft-PR-only delivery. | Core OpenCode harness built. Rollout and evaluation phases continue. |
| **Editorial coworker harness** | Shared agent control plane for three publications. It plans from an intent, selects reusable skills, records evidence and decisions, enforces action budgets, and hands drafts to an operator. | Multi-site engine, operations and regression tooling built. Runtime adapters, live dispatch and release acceptance remain in progress. |
| **EIA Agent Orchestrator** | Evidence-Informed Authoring pipeline with bounded research, source ranking, claim-to-source mapping, verification, Planner/Critic review, provenance records and a SaaS API. | Working CLI and API with deterministic, OpenAI and local-model paths. |
| **FOVIQ publishing pipeline** | Claude-driven research and editorial workflow from topic queue through fact-checking, editing and review. Database rules prevent pipeline-authored work from publishing without human approval. | Live publication and working pipeline. An agent-harness series is underway. |
| **Thingwink Studio** | Six-worker production system for researched explainer videos. Episode manifests make runs resumable, while script, media, caption, rights and release gates bind approvals to exact artifacts. | Five reviewed local release packages. Owner-operated publishing remains pending. |
| **Rumi Shorts harness** | Resumable production for rights-safe poetry Shorts with verified public-domain text, original visuals, audio checks and experiment tracking. | Active production system, recently accelerated through caching and a single command entry point. |
| **Palm Static media harness** | Rights-led agent pipeline that discovers eligible gameplay footage, scores moments, produces transformed Shorts and requires approval before upload. | Active daily experimentation with a strict source ledger and quality gate. |
| **On-device learning assistant** | Android/Kotlin app that imports PDFs, creates real on-device embeddings, performs hybrid retrieval, abstains when evidence is weak and streams cited answers from a resident model. | Grounded Q&A vertical slice built and measured on a Pixel 6a. Education, vision and release milestones continue. |

## Products and platforms

### [FOVIQ Tools](https://tools.foviq.com/)

Browser tools for checking spreadsheet quality, comparing workbooks and cleaning lead lists, alongside my open-source developer tools.

### [FOVIQ Care](https://care.foviq.com/)

A Texas child care finder that helps families narrow their search by hours, age group and subsidy options.

### FOVIQ Cranes · In progress

A bilingual project for people seeking crane services in Texas. Customers and service providers can submit inquiries in English or Spanish.

### [FOVIQ](https://foviq.com/)

An evidence-first AI engineering publication covering agent patterns, tools, research, work and society. The platform includes:

- an Astro public site on Cloudflare
- a React/Vite admin application
- Supabase Postgres, Auth, Storage and Row Level Security
- a local multi-stage content pipeline with source-quality, completeness and human-review gates

The current roadmap is shifting the publication toward original AI engineering measurements, agent-harness guides, model/tool comparisons and cost-per-successful-task research.

### [FOVIQ Studio](https://design.foviq.com/)

A live web-design service and a second product line for editable operations toolkits. The service site includes lead capture, editorial content and Cloudflare infrastructure. The toolkit storefront and product factory have six locally validated packages, reproducible manifests, browser and accessibility coverage, signed-release checks and staged commerce tooling. Public launch of the toolkit catalog is awaiting the remaining owner and provider gates.

### Foviq wellness app

A privacy- and safety-led wellness product with cycle-aware planning, nutrition, workouts, coaching and education. The Next.js/Supabase application has a substantial product surface and a formal launch-gate program. The next scope includes AI Coach, notifications and PWA work, reports and administrative content tools.

### Style by Foviq

An Astro fashion and lifestyle publication with content collections, Cloudflare Pages Functions, D1, email workflows, structured data, RSS and Pinterest support.

## In the queue

- **FOVIQ original research** — measured agent-harness engineering, AI cost per successful task and coding-agent comparisons, supported by pillar guides and an internal-link graph.
- **FOVIQ Studio launch** — close licensing, hosted Cloudflare and Polar sandbox gates, then bind and sign the first commercial release.
- **On-device EdTech** — educator evaluation, curriculum tagging, quizzes, spaced repetition, calibrated multimodal routing and staged release hardening.
- **Leadforge** — local lead discovery and qualification for businesses without websites, followed by reviewed mock homepages and outreach drafts.
- **AI exam-prep publishing** — an LLM-agnostic, source-vetted pipeline for grounded study notes, questions and study plans.
- **Open-source contribution harness** — discover, triage and draft issue fixes with caps, sandbox guidance and a literal human approval gate before a PR can be submitted.

## More public repositories

| Project | Description |
|---|---|
| [spreadsheet-health-checker](https://github.com/tamurtariq/spreadsheet-health-checker) | TypeScript/Astro tool that scans spreadsheets for formula, formatting and data-quality problems. |
| [Expense-Tracker-PWA](https://github.com/tamurtariq/Expense-Tracker-PWA) | Offline-first, mobile-friendly expense tracker built with vanilla JavaScript. |
| [kubeadm-multi-master](https://github.com/tamurtariq/kubeadm-multi-master) | Bash automation for a highly available Kubernetes control plane. |
| [docker_swarm_setup-ansible](https://github.com/tamurtariq/docker_swarm_setup-ansible) | Ansible automation for Docker Swarm nodes and Portainer. |
| [dotnet-app-haproxy](https://github.com/tamurtariq/dotnet-app-haproxy) | Clustered .NET deployment on Linux behind HAProxy. |
| [mysql_timed_backup](https://github.com/tamurtariq/mysql_timed_backup) | Scheduled MySQL backups with retention cleanup. |
| [netbox-docker](https://github.com/tamurtariq/netbox-docker) | NetBox IPAM/DCIM deployment with Docker Compose. |
| [moodle-setup-main](https://github.com/tamurtariq/moodle-setup-main) | Scripted Moodle LMS installation. |

## Engineering principles

- **Evidence is part of the output.** Claims, decisions and approvals should point to inspectable sources or artifacts.
- **Agents operate inside a contract.** Tools, budgets, permissions, stop conditions and deliverables belong in the harness.
- **State should survive the session.** Plans, manifests, ledgers and receipts make work resumable and auditable.
- **Deterministic gates protect probabilistic work.** Tests, schemas, hashes and policy checks catch failures that model review can miss.
- **People retain consequential authority.** Publishing, releases, spending and external submissions stay behind explicit approval gates.

## Core stack

**AI and agents**  
Python · TypeScript · OpenAI · Claude · Gemini · Ollama · LiteRT-LM · ONNX Runtime · RAG · MCP · agent evaluation

**Applications and data**  
Next.js · Astro · React · Kotlin · FastAPI · Supabase · PostgreSQL · SQLite · Cloudflare Workers/Pages/D1

**Infrastructure**  
Docker · Kubernetes · Terraform · Ansible · GitHub Actions · GitLab CI · Jenkins · Linux · HAProxy

---

## Let's talk

I am interested in AI-agent engineering, harness design, applied AI automation and the infrastructure required to run these systems reliably.

- **Email:** [mm_tamur@outlook.com](mailto:mm_tamur@outlook.com)
- **Website:** [foviq.com](https://foviq.com/)
- **Location:** Sangla Hill, Pakistan · available for remote work

