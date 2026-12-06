<div align="center">

# Dataset Automator

**From a raw CSV to a documented, ready-to-run Jupyter notebook, with a person approving each step.**

*Solo prototype for the Google Cloud **#AllThingsAgentic** hackathon (2026).*

[![Live demo](https://img.shields.io/badge/Live_demo-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://dataset-automator.streamlit.app/)
[![Video](https://img.shields.io/badge/Pitch_video-3:18-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/FVNdMy56zlc)
[![Devpost](https://img.shields.io/badge/Devpost-entry-003E54?style=for-the-badge&logo=devpost&logoColor=white)](https://devpost.com/software/dataset-automator)
[![Article](https://img.shields.io/badge/Dev.to-write--up-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/gervais_marie/how-i-built-a-multi-agent-mlops-control-center-with-google-tabfm-gemma-2b-eu-ai-act-38c7)

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Genkit-3178C6?style=flat-square&logo=typescript&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-XGBoost_·_LightGBM-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-knowledge_graph-008CC1?style=flat-square&logo=neo4j&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

<p align="center">
  <img src="docs/screenshots/dataset-home.webp" alt="Dataset Automator home screen after sign-in" width="100%">
  <br><sub>Real home screen, captured on 6 December 2026. LLM providers were not configured at capture time.</sub>
</p>

---

## Why this project

Data scientists repeat the same first steps on every tabular dataset: profile it, clean it, compare a few models, explain the winner, then write the notebook that others will rerun. Those steps are also where silent mistakes hide: target leakage, a scaler fitted on the test set, an undocumented filter.

Dataset Automator chains these steps, asks a human to approve the risky ones, and hands back a notebook that someone else can read and rerun.

## What it does

| Step | What happens | Where in the code |
|---|---|---|
| **1. Profile & clean** | Types, missing values, outliers and duplicates, with the cleaning choices written down | `py-executors/src/app_dashboard.py` |
| **2. Pick the domain rules** | A knowledge base of **34 data-science domains** (classification, time series, causal inference…) supplies the steps that fit the dataset | `knowledge_base/`, `domain_knowledge.py` |
| **3. Compare models** | Tabular baselines (scikit-learn, XGBoost, LightGBM) on the same split | `py-executors/src/` |
| **4. Explain** | SHAP explanations and counterfactual "what-if" checks on the chosen model | `whatif_counterfactual.py` |
| **5. Human gates** | Risky steps stop and wait for approval before running | `app_dashboard.py` |
| **6. Sign the run** | Each run produces a JSON receipt with SHA-256 hashes, **signed with RSA-PSS** so later edits are detectable; models are saved with `skops` rather than pickle | `crypto_attestation_engine.py` |
| **7. Generate the notebook** | The chosen steps are assembled into a commented Jupyter notebook, then checked by a validator | `notebook_factory.py`, `notebook_validator.py` |

The Streamlit app groups this into **15 screens**: pipeline canvas, profiling & cleaning, model benchmark, SHAP audit, what-if tool, model card, drift monitoring, knowledge graph, notebook explorer, and a chat assistant.

<p align="center">
  <img src="docs/screenshots/dataset-interface.webp" alt="Dataset Automator pipeline interface" width="100%">
  <br><sub>Prototype interface. Some views use demonstration data.</sub>
</p>

## Architecture

```mermaid
flowchart LR
    U[User · Streamlit app] -->|CSV / Excel| P[Python executors<br/>profiling · models · SHAP]
    U -->|job| O[TypeScript orchestrator<br/>Genkit flows · Zod guardrails]
    O -->|domain rules| G[(Neo4j<br/>knowledge graph)]
    O -->|tool calls · MCP| P
    P --> H{Human gate}
    H -->|approved| N[Notebook generator<br/>+ validator]
    P --> R[Signed run receipt<br/>SHA-256 · RSA-PSS]
    N --> D[(Notebook · HTML report)]
```

More detail in [ARCHITECTURE.md](ARCHITECTURE.md).

## Quickstart

```bash
git clone https://github.com/gervais-afk/notebooks-factory.git
cd notebooks-factory
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run py-executors/src/app_dashboard.py
```

Then open <http://localhost:8501>. On Windows, `launch_all.bat` starts everything at once.

**With Docker:**

```bash
docker build -t dataset-automator .
docker run -p 8080:8080 dataset-automator
```

**Tests:** `pytest py-executors/tests`

<details>
<summary><b>Project layout</b></summary>

```
py-executors/      Python side: Streamlit app, profiling, models, SHAP, notebook factory, signing
ts-orchestrator/   TypeScript side: Genkit flows, guardrails, loop breaker
mcp-neo4j-server/  MCP server exposing the Neo4j knowledge graph
knowledge_base/    34 domain folders of data-science steps and rules
scripts/           Utility and setup scripts
Dockerfile         Container for the Streamlit app
```

</details>

## Honest scope

This is a **hackathon prototype**, built alone in a few weeks.

- Several screens (router costs, red-team matrix, flight recorder) **show demonstration values**. They illustrate the intended design, not measured results.
- The model-routing tier labelled "TabFM" is a routing design, not a benchmark against Google's model.
- Signed receipts make tampering detectable. They are **not a legal certification** under the EU AI Act; they support the logging and human-oversight ideas behind its Articles 12 and 26.
- The test suite is small and covers the audit fixes, not the whole app.

## What I learned

- Keeping the LLM out of the numbers: models are trained and scored by plain Python, the LLM only plans and explains.
- Making "human in the loop" real means the pipeline must actually **stop**, not just log a warning.
- A generated notebook is only useful if a validator checks it before anyone sees it.

## Author

**KOA Marie Gervais Nelly**, AI engineer (Master's in Applied AI, University of Ngaoundéré, in progress; civil engineering background).

[Portfolio](https://portfolio-gervais.vercel.app/?lang=en) · [LinkedIn](https://www.linkedin.com/in/marie-gervais-koa) · [GitHub](https://github.com/gervais-afk) · [Devpost](https://devpost.com/magenel85)

<details>
<summary><b>🇫🇷 En français</b></summary>

<br>

**Dataset Automator** transforme un fichier CSV brut en notebook Jupyter documenté et prêt à relancer. Une personne valide chaque étape sensible.

- Profilage et nettoyage, comparaison de modèles tabulaires (scikit-learn, XGBoost, LightGBM), explications SHAP.
- Base de connaissances de 34 domaines de data science pour choisir les bonnes étapes.
- Chaque exécution produit un reçu signé (SHA-256, RSA-PSS) : une modification ultérieure se voit.
- Prototype individuel de hackathon : certains écrans affichent des valeurs de démonstration.

</details>

## License

Proprietary, all rights reserved. See [LICENSE](LICENSE). © 2026 KOA Marie Gervais Nelly.
