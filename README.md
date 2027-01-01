<h1 align="left">Antonio Tavares</h1>

<p align="left">
<b>Financial crime × data × AI automation</b><br/>
KYC Senior Analyst at <b>Wise</b> · São Paulo, Brazil
</p>

<p align="left">
<a href="https://claude.ai/u/tavarestn"><img src="https://img.shields.io/badge/Claude-portfolio-D97757"/></a>
<a href="https://www.linkedin.com/in/antonio-tavares-7951061b2"><img src="https://img.shields.io/badge/LinkedIn-Antonio%20Tavares-0A66C2?logo=linkedin&logoColor=white"/></a>
<img src="https://img.shields.io/badge/languages-Portuguese%20·%20English-163300"/>
<img src="https://img.shields.io/badge/focus-KYC%20·%20AML%20·%20Fraud%20·%20Compliance-9FE870"/>
</p>

I review high-risk customers for a living (EDD/CDD across European and Asian jurisdictions) and I build
the tools I wish compliance teams had: **explainable, tested and honest about their limits**.

Before Wise, I spent years on the operational side of Brazilian fintech, in customer support, fraud
support and an ombudsman team answering Central Bank complaints, where I led an automation front
that shipped 30+ internal tools, including a response-template engine used by 18 squads.

---

### ▶️ Try without installing

| Demo | What you can do |
|---|---|
| [**Sanctions screening**](https://tavarestn.github.io/sanctions-screening-agent/) | Screen a name in the browser and see why it matched. Benchmarked on the real OFAC SDN list: **98% precision, 90% recall** |
| [**KYC case dossier**](https://tavarestn.github.io/kyc-case-dossier/) | Pick a company, read the one-page dossier and the SQL that built it |
| [**A conta de Maceió**](https://tavarestn.github.io/braskem-maceio-analysis/) | Interactive map of the 33 census tracts that emptied out |
| [**El Niño ou aquecimento?**](https://tavarestn.github.io/elnino-sao-paulo/) | São Paulo climate and Enel power cuts, updated every week |
| [**Fincrime KRI cockpit**](https://tavarestn.github.io/fincrime-kri-cockpit) | Risk indicators, thresholds and QA for a financial-crime operation |
| [**Where Brazil's tech and finance talent studied**](https://tavarestn.github.io/universidades-tech/) | Explore 28 companies and 35 universities in English or Portuguese, take a quick quiz, and compare raw vs. size-adjusted rankings |
| [**Porta Aberta**](https://tavarestn.github.io/porta-aberta/en/) | Find grants, scholarships and paid internships worldwide, each confirmed on its official page every day. The [Portuguese site](https://tavarestn.github.io/porta-aberta/) adds free courses, bootcamps and internships by city |
| [**Mpox in Brazil**](https://tavarestn.github.io/mpox-brasil/) | Move the scenario controls ahead of Carnival 2027 and check the source behind every number |
| [**Support ops control tower**](https://tavarestn.github.io/support-ops-control-tower/) | See which tickets are about to breach, which are in the wrong squad and who has capacity (synthetic data) |
| [**SQL and dbt quiz**](https://tavarestn.github.io/data-stack-trainer/) | Answer 55 questions on SQL, Snowflake, dbt, Superset and Lightdash |

---

### 👀 Start here

| If you hire for | Look at these first |
|---|---|
| KYC · AML · financial crime | [kyc-case-dossier](https://github.com/tavarestn/kyc-case-dossier) · [coaf-case-workbench](https://github.com/tavarestn/coaf-case-workbench) · [aml-transaction-monitoring](https://github.com/tavarestn/aml-transaction-monitoring) · [fincrime-alerts](https://github.com/tavarestn/fincrime-alerts) · [kyc-sql-cookbook](https://github.com/tavarestn/kyc-sql-cookbook) (9 AML patterns in SQL) |
| Data engineering · analytics | [fincrime-data-platform](https://github.com/tavarestn/fincrime-data-platform) (Airflow · dbt · SCD2 · quality gate) · [bcb-complaints-analytics](https://github.com/tavarestn/bcb-complaints-analytics) · [company-risk-graph](https://github.com/tavarestn/company-risk-graph) · [data-stack-trainer](https://github.com/tavarestn/data-stack-trainer) |
| AI engineering | [sanctions-screening-agent](https://github.com/tavarestn/sanctions-screening-agent) (MCP server, on PyPI) · [regulatory-rag-assistant](https://github.com/tavarestn/regulatory-rag-assistant) (RAG with citations, on PyPI) · [job-search-agents](https://github.com/tavarestn/job-search-agents) (multi-agent job search that can't invent resume facts) |
| Ops · process · controls | [support-ops-control-tower](https://github.com/tavarestn/support-ops-control-tower) · [fincrime-kri-cockpit](https://github.com/tavarestn/fincrime-kri-cockpit) ([live](https://tavarestn.github.io/fincrime-kri-cockpit)) · [controls-testing-toolkit](https://github.com/tavarestn/controls-testing-toolkit) |

---

### 🔎 Financial crime

| Project | What it shows |
|---|---|
| [**kyc-case-dossier**](https://github.com/tavarestn/kyc-case-dossier) | Pre-analysis dossiers for KYC reviews: 30/60/90-day volumes, top counterparties, UBO structure, explainable red flags. [Live demo](https://tavarestn.github.io/kyc-case-dossier/). SQL · DuckDB |
| [**coaf-case-workbench**](https://github.com/tavarestn/coaf-case-workbench) | From alert to COAF report with the Central Bank rules in code: explained indicators, 45-day and next-business-day deadlines, four-eyes approval, hash-chained audit trail, fact-only AI draft and an anti-tipping-off check |
| [**aml-transaction-monitoring**](https://github.com/tavarestn/aml-transaction-monitoring) | AML rules measured with precision and recall against seeded typologies, plus an unsupervised second line. SQL · scikit-learn |
| [**fincrime-alerts**](https://github.com/tavarestn/fincrime-alerts) | Three explainable alert engines: counterparty mix (a counterparty at 20%+ of flow that does not fit the declared business), adverse media with a calibrated identity × adverse probability, and sanctions exposure from trade data (ports, IMO-listed vessels, evasion cues) that names the regime touched. Python, no dependencies |
| [**sanctions-screening-agent**](https://github.com/tavarestn/sanctions-screening-agent) | Explainable sanctions screening with an **MCP server** so AI assistants can screen names. On the real OFAC SDN list (17,736 entities): 98% precision and 90% recall at threshold 85. [Live demo](https://tavarestn.github.io/sanctions-screening-agent/). RapidFuzz · MCP |
| [**pix-fraud-detection**](https://github.com/tavarestn/pix-fraud-detection) | Pix scam detection with point-in-time features, a cost-based threshold and reason codes for every alert. scikit-learn |
| [**pix-fraud-recovery-monitor**](https://github.com/tavarestn/pix-fraud-recovery-monitor) | Self-updating monitor of Central Bank Pix fraud data: R$6.5 bn in accepted claims in Jan–Oct 2026, only 13.2% returned through the MED refund mechanism, and why the money is gone. Refreshes monthly with GitHub Actions |
| [**company-risk-graph**](https://github.com/tavarestn/company-risk-graph) | Ownership graph of companies sanctioned in Brazil (CGU CEIS/CNEP/leniency + Central Bank penalties) crossed with the full Receita Federal partners file: 68.9k linked companies, people who are partners in 3+ sanctioned firms. Names and CPFs hashed. **Refreshes monthly** with GitHub Actions. DuckDB · NetworkX |
| [**kyc-sql-cookbook**](https://github.com/tavarestn/kyc-sql-cookbook) | Nine AML and KYC detection patterns in plain, commented SQL, from structuring to overdue reviews. Each one is tested against synthetic bank data with planted cases, and every alert says why it fired. SQL · DuckDB |
| [**crypto-travel-rule-kit**](https://github.com/tavarestn/crypto-travel-rule-kit) | Crypto compliance kit: Travel Rule payload checks (IVMS101-style), wallet risk by hops and exposure to illicit sources, and explained stablecoin typology alerts. Synthetic data |

### ⚖️ Regulation & compliance

| Project | What it shows |
|---|---|
| [**regulatory-rag-assistant**](https://github.com/tavarestn/regulatory-rag-assistant) | Ask about Central Bank AML, Pix and cybersecurity rules and get answers that **cite the article**. BM25 · LLM with citation guard |
| [**controls-testing-toolkit**](https://github.com/tavarestn/controls-testing-toolkit) | Statistical attribute sampling and reviewer-ready Excel workpapers for control testing. SciPy · openpyxl |
| [**fincrime-kri-cockpit**](https://github.com/tavarestn/fincrime-kri-cockpit) | Key risk indicators and QA for a financial-crime operation: thresholds, escalation rules, QA sampling with critical criteria and reviewer agreement (kappa), published as a dashboard. [Live dashboard](https://tavarestn.github.io/fincrime-kri-cockpit) |

### 🤖 AI agents

| Project | What it shows |
|---|---|
| [**job-search-agents**](https://github.com/tavarestn/job-search-agents) | A job search split into eight agents with separate roles and four levels of autonomy. Every result line on a tailored resume must point to a fact on file, and a checker rejects any number that does not. In Portuguese. Python · agent skill |

The sanctions agent and the regulatory assistant, listed above, are the other two AI projects.

### 🧱 Data engineering

| Project | What it shows |
|---|---|
| [**fincrime-data-platform**](https://github.com/tavarestn/fincrime-data-platform) | Daily batch pipeline for financial-crime data: Parquet lake (bronze), dbt silver and gold with SCD2 customer history and point-in-time joins, a quality gate that reconciles every day with the source, an alert-case layer with analyst decisions, SLAs and SAR rate per rule, and an Airflow 3 DAG with ordered, idempotent backfills. **Runs every business day** on GitHub Actions with a public run history. Airflow · dbt · DuckDB |

### 🛠️ Operations & customer outcomes

| Project | What it shows |
|---|---|
| [**support-ops-control-tower**](https://github.com/tavarestn/support-ops-control-tower) | SLA countdown, wrong-squad detection, early warnings before the D10 deadline, fair triage and holiday-overlap alerts for a complaints team |
| [**bcb-complaints-analytics**](https://github.com/tavarestn/bcb-complaints-analytics) | 18 quarters of the Central Bank's complaint ranking: who gets the most upheld complaints per client, and the 2024 methodology break |
| [**data-stack-trainer**](https://github.com/tavarestn/data-stack-trainer) | Learn SQL, Snowflake, dbt, Superset and Lightdash: a [55-question quiz](https://tavarestn.github.io/data-stack-trainer/), a synthetic KYC dataset, a dbt project with tests and Lightdash metrics, and SQL exercises with an auto-grader. dbt · DuckDB |

### 🌎 Public-interest data

| Project | What it shows |
|---|---|
| [**braskem-maceio-analysis**](https://github.com/tavarestn/braskem-maceio-analysis) | *A conta de Maceió*: census 2010 vs 2022 shows the neighbourhoods hit by the salt-mining subsidence emptied out (Mutange: 2,632 → 0), set against R$40 thousand in federal fines and a R$40 billion police loss estimate. [Interactive page](https://tavarestn.github.io/braskem-maceio-analysis/) · DOI [10.5281/zenodo.25546990](https://doi.org/10.5281/zenodo.25546990). pandas · GeoPandas · IBGE |
| [**elnino-sao-paulo**](https://github.com/tavarestn/elnino-sao-paulo) | The 2026 El Niño is the strongest since 1950. 76 years of NOAA and ERA5 data for six São Paulo cities separate El Niño from the warming trend, and ANEEL outage records show three storms cause about 40% of a year's hours without power in Enel SP's area. Updated weekly by GitHub Actions, open to new cities. pandas · DuckDB · SciPy |
| [**mpox-brasil**](https://github.com/tavarestn/mpox-brasil) | Mpox in Brazil and São Paulo before Carnival 2027: WHO weekly series, 2026 official counts with a source for every number, a placebo test showing no consistent national post-Carnival jump (p = 0.88), interactive scenarios, vaccine doses per case (SP 3.3 vs RJ 11.7) and a data-based action plan. [Interactive page](https://tavarestn.github.io/mpox-brasil/). numpy · Plotly |
| [**universidades-tech**](https://github.com/tavarestn/universidades-tech) | Which universities show up most at 28 big techs, fintechs and banks in Brazil, from aggregated public LinkedIn totals with no names. FGV is in the top 5 of 26 of them, and adjusting for size moves Mackenzie and FIAP up sharply. [Interactive page](https://tavarestn.github.io/universidades-tech/) (EN/PT). pandas · open data |
| [**porta-aberta**](https://github.com/tavarestn/porta-aberta) | *Porta Aberta* ("open door"): opportunities for any student, refreshed daily by GitHub Actions. The [Portuguese site](https://tavarestn.github.io/porta-aberta/) covers scholarships, free courses, bootcamps and internships by city. The [English site](https://tavarestn.github.io/porta-aberta/en/) lists programs worldwide that pay for projects or studies, and drops any listing whose official page no longer shows the deadline and the money. Python, no dependencies |

Every project uses **synthetic or public data only**, runs its tests on every push, and states its
results and limitations in the README.

---

### 📦 Install and use

Two tools are published on PyPI and run on your machine:

```bash
pip install "sanctions-screening-agent[mcp]"
pip install regulatory-rag-assistant
```

`screening-mcp` plugs sanctions screening into any MCP client (Claude Desktop, Claude Code and others).

### 🤝 Open source contributions

| Project | Contribution |
|---|---|
| [**Querido Diário**](https://github.com/okfn-brasil/querido-diario) (Open Knowledge Brasil) | Base spider for the Procede Bahia gazette platform, starting with Serra do Ramalho (BA), my hometown, so its official gazette becomes searchable ([PR #1618](https://github.com/okfn-brasil/querido-diario/pull/1618)), tested on real data (16 gazettes, 0 errors). *Under review* |
| [**awesome-mcp-servers**](https://github.com/punkpeye/awesome-mcp-servers) | Listing for my sanctions-screening MCP server in Finance & Fintech ([PR #23955](https://github.com/punkpeye/awesome-mcp-servers/pull/23955)). *Under review* |

---

### 🧰 Toolbox

**Data** · SQL · Python · pandas · DuckDB · Snowflake · dbt · Databricks · PySpark
**AI & automation** · LLMs · RAG · MCP · AI agents · Claude · Apps Script · APIs · Zapier
**Domain** · KYC / CDD / EDD · AML monitoring · sanctions · fraud · complaints handling · control testing

### 🎓 Learning

Database & Data Engineering at Universidade Presbiteriana Mackenzie (2025–2028) · Google AI Student
Ambassador 2026 · FEBRABAN 200 · certifications from Anthropic, Databricks and the University of Maryland.


## Writing

The Audit Trail, notes on FinCrime, payments, AI and auditability: https://www.linkedin.com/newsletters/dossi%C3%AA-fincrime-7540733359929573376/
