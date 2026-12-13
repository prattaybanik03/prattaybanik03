![Prattay Banik · Applied AI, evaluations and systems · Melbourne, Australia](./melbourne-lab.svg)

I build AI systems and the infrastructure that runs them. My favourite part is writing the test that changes my mind.

[**Ostracon**](https://github.com/prattaybanik03/ostracon-multi-agent-coding)　·　[**Agent Cost Audit**](https://github.com/prattaybanik03/agent-cost-audit)　·　[**AirBurden**](https://github.com/prattaybanik03/airburden)

## Can you call the result?

Three experiments from my repos. Make your pick, then open the result.

#### 🕹️ 01　The agents said “shipped”

Our three-agent coding system marked 21 runs as shipped. **How many passed the hidden tests?**

`6`　`13`　`17`　`21`

<details>
<summary><b>Run the hidden tests</b></summary>

**6 of 21.** And 7 of the 14 runs labelled “unverified” passed. If you’d trusted the labels, you’d have missed some working solutions.

I built the three-agent system and evaluation for this team project. Across 48 tasks, a single model call solved 17 and our system solved 13. The difference wasn’t statistically significant.

[Inspect the Ostracon results →](https://github.com/prattaybanik03/ostracon-multi-agent-coding)

</details>

#### 🪙 02　The cheaper model

On ten Python tasks, Haiku cost 96% less than Opus. **Which passed more runs after retries?**

`Haiku`　`Opus`　`Tie`

<details>
<summary><b>Open the scorecard</b></summary>

**Tie.** All eight setups scored 50/50 after retries. First attempts ranged from 90% to 96%.

I ran each task five times per setup. Those 400 runs measured the cost gap, but the tasks were too easy to rank the models on quality.

[Follow the cost breakdown →](https://github.com/prattaybanik03/agent-cost-audit)

</details>

#### 🌏 03　The disappearing score

My air quality and health model scored R² = 0.92 on a random split. **What happened when I held out entire countries?**

`0.91`　`0.74`　`0.31`

<details>
<summary><b>Change the test split</b></summary>

**0.31 ± 0.12.** A regional average scored 0.29. On countries the model had never seen, it had no clear advantage over that simple baseline.

I rebuilt this service from a group coursework project. Changing which rows went into the test set changed what I could claim about the model.

[Explore AirBurden →](https://github.com/prattaybanik03/airburden)

</details>

---

<details>
<summary><code>$ ls backstage/</code>　Platform work &amp; a side quest</summary>

**Behind the builds** · I managed releases, backlog and merges across two inherited capstone platforms and owned CI, build artifacts and automated deployments.

**Side quest** · Find the little robot in the banner. Now try catching it mid-blink.

</details>
