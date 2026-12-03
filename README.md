# 🚀 DevOps, Cloud & AI Engineering — Scenario-Based Interview Q&A

> **1,050 real-world questions with plain-language answers** — covering Kubernetes, AWS, Azure, CI/CD, Terraform, Docker, Linux/SRE, Observability, Networking, Security, Git, and AI Engineering.

This repo was built as a study companion for DevOps, Cloud, and AI engineers preparing for interviews at all levels. The focus is on **scenario-based questions** — the kind where an interviewer describes a real situation and asks *"what would you do?"* — because that's how mid-to-senior interviews actually work.

---

## 📁 Repository Structure

Each domain has its own folder with a `scenarios.md` file:

```
devops-cloud-interview-scenarios/
├── ☸️ kubernetes/scenarios.md          150 questions
├── ☁️ aws/scenarios.md                 120 questions
├── 🔷 azure/scenarios.md                50 questions
├── 🔄 ci-cd/scenarios.md               100 questions
├── 🏗️ terraform/scenarios.md           100 questions
├── 🐳 docker/scenarios.md              100 questions
├── 🐧 linux-sre/scenarios.md           100 questions
├── 📊 observability/scenarios.md       80 questions
├── 🌐 networking/scenarios.md          50 questions
├── 🔒 security/scenarios.md            40 questions
├── ⚙️ general-devops/scenarios.md      40 questions
├── 🌳 git/scenarios.md                 50 questions
├── 🤖 ai-engineering/scenarios.md      70 questions
├── 📄 README.md (this file)
├── 🤝 CONTRIBUTING.md                  (how to contribute)
├── 📜 LICENSE
└── .gitignore
```

## 🎯 Quick Navigation

| Domain | Focus | Questions |
|--------|-------|-----------|
| ☸️ [Kubernetes](./kubernetes/scenarios.md) | Container orchestration, pod debugging, deployments, networking | 150 |
| ☁️ [AWS](./aws/scenarios.md) | EC2, S3, RDS, IAM, Networking, Cost Optimization | 120 |
| 🔷 [Azure](./azure/scenarios.md) | Governance, Entra ID, networking, AKS, data, cost, resilience | 50 |
| 🔄 [CI/CD](./ci-cd/scenarios.md) | Pipelines, GitOps, deployments, testing, secret management | 100 |
| 🏗️ [Terraform](./terraform/scenarios.md) | State management, modules, locking, imports, best practices | 100 |
| 🐳 [Docker](./docker/scenarios.md) | Images, containers, networking, multi-stage builds, security | 100 |
| 🐧 [Linux / SRE](./linux-sre/scenarios.md) | System administration, performance tuning, incident response | 100 |
| 📊 [Observability](./observability/scenarios.md) | Monitoring, logging, metrics, tracing, alerting | 80 |
| 🌐 [Networking](./networking/scenarios.md) | VPCs, security groups, routing, DNS, load balancing | 50 |
| 🔒 [Security](./security/scenarios.md) | IAM, secrets, encryption, compliance, supply chain | 40 |
| ⚙️ [General DevOps](./general-devops/scenarios.md) | Cross-domain, disaster recovery, automation | 40 |
| 🌳 [Git](./git/scenarios.md) | Version control, branching, rebases, conflicts, recovery, history rewriting | 50 |
| 🤖 [AI Engineering](./ai-engineering/scenarios.md) | LLM foundations, RAG, fine-tuning, inference, agents, LLMOps | 70 |

### 🤖 AI Engineering Path

The AI domain is concept-first: **20 plain-English concept questions** followed by **50 production scenarios**.

1. **Foundations** (10) — tokens, embeddings, context, sampling
2. **Training & Fine-Tuning** (10) — pretraining, LoRA, data quality, forgetting
3. **RAG** (14) — chunking, hybrid search, reranking, citations, injection
4. **Inference & Serving** (12) — prefill/decode, KV cache, batching, GPU sizing
5. **Agents & Tool Use** (8) — tool calling, loops, memory, guardrails
6. **Production AI / LLMOps** (16) — evals, cost, latency, safety, incident response

### 🔷 Azure Cloud Path

The Azure domain focuses on day-two operations and design decisions across **50 scenarios**:

1. **Foundations, Governance & Cost** (8) — landing zones, policy, quota, recovery
2. **Identity, Security & Secrets** (8) — Entra ID, managed identity, Key Vault
3. **Networking** (10) — hub-spoke, private endpoints, DNS, firewalls, DDoS
4. **Compute & Containers** (10) — VMs, App Service, AKS, Container Apps, scale sets
5. **Data & Storage** (6) — Blob, Azure SQL, Cosmos DB, backup and replication
6. **Operations, Resilience & Observability** (8) — Activity Log, alerts, cost, DR, telemetry

---

## 🌐 Read On The Go

### Web companion site

We also built a **companion website** so you can browse the same material in a browser—**instant search**, **dark and light themes** for long study sessions, and the same structure as the repo.

**Features**

- 🔍 Search across **1,050+** scenarios instantly
- 📊 Difficulty levels: **L1** (Fresher), **L2** (Mid), **L3** (Senior)
- 🗂️ **13 domains** — Kubernetes, AWS, Azure, Terraform, CI/CD, Docker, Linux/SRE, Observability, Networking, Security, Git, AI Engineering, and more
- 🔖 Bookmarks for last-minute review
- 🌙 Dark & light themes, no ads, no tracking

**Live site:** [techikrish.github.io/devops-cloud-interview-scenarios](https://techikrish.github.io/devops-cloud-interview-scenarios/)

![DevOps, Cloud & AI Engineering interview Q&A — web landing with 13 domains (dark theme)](./assets/website-screenshot-1050.png)

### Android app (offline)

After that, we shipped an **Android app** that packages the same scenario Q&A for **fully offline** use—no network required, so it is **ready to go** whenever you have a few minutes (commute, break room, or right before the interview).

**Features**

- 🔍 Search across **1,050+** scenarios instantly — offline
- 📊 Difficulty levels: **L1** (Fresher), **L2** (Mid), **L3** (Senior)
- 🗂️ **13 domains** — Kubernetes, AWS, Azure, Terraform, CI/CD, Docker, Linux/SRE, Observability, Networking, Security, Git, AI Engineering, and more
- 🔖 Bookmarks for last-minute review
- 🌙 Dark mode, no ads, no tracking, **100% offline**

**Get it on Google Play:** [DevOps & Cloud Interview Hub](https://play.google.com/store/apps/details?id=com.techikrish.devopsinterviewhub&hl=en_IN)

---

## 🎯 How to Use This Repo

1. **Pick your weak domain** — don't study what you already know well. Start with one domain.
2. **Cover the answer first** — try to answer the scenario yourself *before* reading the answer.
3. **Focus on the "what the interviewer is testing" note** — understanding the intent helps you structure better real answers.
4. **Practice out loud** — DevOps interviews are conversations, not written tests. Talk through your reasoning.
5. **Learn from patterns** — notice recurring troubleshooting patterns across scenarios.

---

## 🏷️ Difficulty Levels

Each question is tagged with a level:

- **`[L1]`** — Fresher / 0–1 year — foundational knowledge, simple debugging
- **`[L2]`** — Mid-level / 2–4 years — production experience, architecture decisions
- **`[L3]`** — Senior / SRE / 5+ years — complex systems, design tradeoffs, incident response

---

## 🚀 Getting Started

### For Interviewees

- **1–2 weeks to interview?** Focus on `[L1]` and `[L2]` in your main domain.
- **Deep prep?** Do all scenarios in order of difficulty.
- **Weak domain?** Pick 2–3 scenarios daily for focused learning.

### For Interviewers

Use these scenarios to build interview guides:
- Pick scenarios across all difficulty levels.
- Mix different domains for well-rounded candidates.
- Scenarios are designed to be answered in 5–10 minutes.

---

## 🤝 Contributing

**Found a gap? Have a better answer? Want to add scenarios?**

See [CONTRIBUTING.md](./CONTRIBUTING.md) for detailed guidelines.

Quick start:
1. Fork this repo.
2. Add/improve scenarios in the appropriate domain folder.
3. Follow the [scenario format](./CONTRIBUTING.md#-scenario-format).
4. Open a Pull Request.

### Why Contribute?

- Share your on-call war stories (anonymized).
- Help the DevOps community prepare better for interviews.
- Get featured as a contributor.
- Build your personal brand.

---

## ⭐ If This Helped You

- **Star the repo** — it helps others discover it.
- **Share with your team** — prep together.
- **Contribute your scenarios** — help the next person.
- **Give feedback** — issues and discussions are welcome.

---

## 📄 License

This repository is licensed under the MIT License. See [LICENSE](./LICENSE) for details.

---

## 🙏 Acknowledgments

This repo is maintained by the community. Every scenario, improvement, and contribution comes from real DevOps, Cloud, and AI engineers preparing for interviews or helping others succeed.

**Maintained by the community. PRs and contributions welcome.** 💙

---

## 📞 Questions or Feedback?

- **Found an error?** Open an [Issue](https://github.com/techikrish/devops-cloud-interview-scenarios/issues).
- **Want to discuss something?** Start a [Discussion](https://github.com/techikrish/devops-cloud-interview-scenarios/discussions).
- **Have scenarios to contribute?** See [CONTRIBUTING.md](./CONTRIBUTING.md) and open a PR.

---

**Good luck with your interviews!** 🚀 You've got this. 💪
