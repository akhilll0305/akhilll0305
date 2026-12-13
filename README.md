<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Rajgire Akhil Reddy: I build AI systems that show their evidence." src="./assets/header-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://portfolio-eight-lyart-rntiilby1y.vercel.app"><img src="https://img.shields.io/badge/Portfolio-0d1117?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/r-akhil-reddy-728890319"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:r.akhilreddy007@gmail.com"><img src="https://img.shields.io/badge/Email-r.akhilreddy007%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I'm a 3rd-year Data Science & AI student at IIIT Naya Raipur. I like building AI that can be checked: answers that cite their source or refuse to answer, agents that have to reproduce a bug before anyone believes it, and models compared against real baselines with confidence intervals.

**Open to AI Engineer, ML Engineer and Forward Deployed Engineer internships.**

## Featured work

| Project | What it does | Results |
|:--|:--|:--|
| **[ZeroGuess](https://github.com/Siddharthpandey20/ZeroGuessing)**<br><sub>🥇 1st in Track, Hack-A-Sol 5.0 · [Live](https://zeroguess-production.up.railway.app/) · [Demo](https://drive.google.com/file/d/1cTMxMfCiDXX6Jdb44rEvyx9vmzfnlZAr/view)</sub> | Q&A over insurance policies where every answer sentence has to be backed by the source PDF, or the system says it can't answer. | **95.7%** correct on 127 questions · **+5.3 pts** over a GPT-6 Luna baseline · 175 tests |
| **[Prove It](https://github.com/akhilll0305/team-pikachu-switch-ai)**<br><sub>🏆 Top 20 of 702 submissions, Flip the Switch hackathon</sub> | A Claude Code agent and a Codex agent argue over AI-written bug reports and reproduce each one in a Docker sandbox before a maintainer reads it. | **2 real CVEs** reproduced, 2 false reports rejected · 18/18 consistent runs · verdict in **< 2.2 min** |
| **[Liver Buddy](https://github.com/akhilll0305/liverbuddy)**<br><sub>Clinical AI copilot</sub> | Tool-using agent for fatty liver disease. The LLM picks tools and explains; numbers come from formulas, an XGBoost model and NIH data. | Risk model **AUROC 0.839** (beats the Fatty Liver Index) · RAG hit@3 **93.8%** · **0** invented citations |
| **[DocuSense](https://github.com/akhilll0305/DocuSense)**<br><sub>[Live](https://akhilll0305--docusense-web.modal.run/static/index.html)</sub> | Research-paper RAG where every component had to pass a significance test to stay in. | MRR **+51%** on QASPER · fine-tuned embedder at **26 ms** vs 2.2 s · memory **758 → 326 MB** |

## Research

- **CausalLine: Selective Recovery for Compromised Multi-Agent LLM Systems** (in progress) · [code](https://github.com/Siddharthpandey20/CausalLine)<br>
  After an attack on a multi-agent system, recompute only the work the attacker actually influenced. Keeps 17–69 pts more clean work than taint-based recovery, with 0 unsafe recoveries.
- **Hierarchical Multi-Agent RL for Secure Traffic Signal Control** · NCA 2026 workshop, Ortigia, Italy (presenter) · [paper](https://drive.google.com/file/d/1cO9z-j1rhokejBUGULMukMO7uQNwbwt7/view) · [code](https://github.com/akhilll0305/RL-Based-Multi-Agent-Traffic-control-system)<br>
  DDQN agents with supervisors cut time per car 4.6% vs Webster timing (p < 0.001); an LSTM defence cut false alarms from 13% to 0.1%.
- **2D Floor Plan Generation via Constraint Satisfaction Problem Modeling** · MMCITRE 2025 (presenter) · [paper](https://drive.google.com/file/d/1xSFQdHA4XFp2WJAJbjszyDuddDg73rrP/view) · [code](https://github.com/akhilll0305/2D-Floor-Plan-Generation-Via-Constraint-Satisfaction-Problem-Modeling)<br>
  CP-SAT layout solver: 100% hard-constraint satisfaction, 85.8% space use, solved in under 8 s with no training data.

## Hackathons

- 🥇 **1st in AI/ML Track**, Hack-A-Sol 5.0 · ZeroGuess
- 🏆 **Top 20 of 702 submissions**, Flip the Switch (WeMakeDevs × Switch) · Prove It
- 🥈 **Overall 2nd**, Hack-A-Sol 4.0 · [LUMEN](https://github.com/akhilll0305/LUMEN-FINAL-PROJECT), an AI finance assistant
- 🥉 **2nd Runner-Up**, APIhub.digital Hackathon · [StudyAI](https://github.com/akhilll0305/Study_AI_Complete_Project)

## Tools I use

**LLM & agents:** RAG (hybrid BM25 + vector, reranking) · tool-calling agents · MCP · LLM evals · Ollama · Gemini · Claude Code · Codex<br>
**ML:** PyTorch · scikit-learn · XGBoost · deep RL (DDQN) · embedding fine-tuning · ONNX Runtime<br>
**Shipping:** Python · TypeScript · FastAPI · PostgreSQL + pgvector · Qdrant · Docker · GitHub Actions · Modal · Railway · React

## Now

- Writing up **CausalLine** as a paper
- Building **Axon**, a debugger that shows *why* an agent made each decision, not just what it called

---

<sub>Banner: a model's answer with each claim checked against a source, which is the idea behind most of what I build.</sub>
