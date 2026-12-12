### Prattay Banik
**Applied AI · Evaluation · Agent Reliability**

> *How much authority should we give an AI system when we can't fully verify its work?*

I build AI systems, test where they break, and keep the evidence reproducible. My rule is simple: **reasoning proposes, rules outside the model decide permission, and execution runs only contracted actions.**

#### Selected Work

| Project | What it tests | Key finding |
| :--- | :--- | :--- |
| **[Ostracon](https://github.com/prattaybanik03/ostracon)** | 3-agent coding system & eval harness (team project) | Marked 21 runs "shipped," yet only **6 passed hidden tests**. Across 48 tasks, a single model call solved 17 vs. 13 for the multi-agent setup (not statistically significant). |
| **[agent-cost-audit](https://github.com/prattaybanik03/agent-cost-audit)** | LLM routing & cost benchmark (10 Python tasks × 8 setups × 5 runs) | Haiku cost **96% less** than Opus; with retries, every setup hit **50/50**—measuring cost cleanly while exposing that the suite couldn't rank quality. |
| **[AirBurden](https://github.com/prattaybanik03/airburden)** | Rebuilt & re-evaluated forecasting service | Model R² fell from **0.92** on random splits to **0.31 ± 0.12** on held-out countries—matching a simple regional average (**0.29**). |

*Also built and owned CI, build artifacts, and automated deploy pipelines across **AWS, Terraform, and Ansible**.*

#### Focus
`Python` · `LLM Evaluations` · `AI Agents` · `Runtime & Policy Boundaries` · `AWS & Terraform` · `CI/CD`

[LinkedIn](https://linkedin.com/in/your-handle) · Melbourne, Australia
