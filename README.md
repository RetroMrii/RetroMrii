
<div align="center">

# Hey, I'm RetroMrii 👋

### Software Development · Applied AI · Machine Learning

**Building intelligent systems, full-stack applications, and interactive experiences.**

Information Science & Applied AI student at Bar-Ilan University.

[![GitHub](https://img.shields.io/badge/GitHub-RetroMrii-181717?style=for-the-badge&logo=github)](https://github.com/RetroMrii)
[![Projects](https://img.shields.io/badge/Explore-My_Projects-0969DA?style=for-the-badge&logo=github)](https://github.com/RetroMrii?tab=repositories)

</div>

---

## About Me

I'm a third-year Information Science and Applied AI student at Bar-Ilan University, interested in building software that combines strong engineering foundations with intelligent systems.

My work spans machine learning research, natural language processing, full-stack web development, and game systems engineering.

I'm especially interested in:

- **Applied AI & Machine Learning** — Model development, evaluation, and reproducible experimentation.
- **Software Engineering** — Modular architecture, reliable systems, and data-driven applications.
- **Full-Stack Development** — Building complete applications from backend services to interactive interfaces.
- **Game Development** — Gameplay programming, movement systems, and interactive simulations.

---

## Tech Stack

### Programming Languages

[![Languages](https://skillicons.dev/icons?i=python,js,ts,cpp,html,css&theme=dark)](https://skillicons.dev)

### AI & Machine Learning

[![ML](https://skillicons.dev/icons?i=pytorch,sklearn&theme=dark)](https://skillicons.dev)

`NumPy` · `Hugging Face Transformers` · `NLP` · `Model Evaluation` · `Data Analysis`

### Frontend & Backend

[![Web](https://skillicons.dev/icons?i=react,vite,nodejs,express,fastapi,mongodb,tailwind&theme=dark)](https://skillicons.dev)

### Development Tools & Frameworks

[![Tools](https://skillicons.dev/icons?i=git,github,vscode,unreal&theme=dark)](https://skillicons.dev)

---

# Featured Projects

A selection of projects covering research engineering, applied machine learning, full-stack development, and gameplay systems.

---

## 01 — PolyBTCv2

### Machine Learning Research · Quantitative Analysis · Data Engineering

[![Repository](https://img.shields.io/badge/View-Repository-238636?style=for-the-badge&logo=github)](https://github.com/RetroMrii/polyBTCv2)
[![Research Website](https://img.shields.io/badge/Explore-Research-0969DA?style=for-the-badge&logo=vercel)](https://polybtc-research.vercel.app/)

**Can machine learning outperform market-implied probabilities in five-minute Bitcoin prediction markets?**

PolyBTCv2 is a Python-based research and engineering system investigating this question through causal data engineering, predictive modeling, probability calibration, chronological evaluation, and cost-aware simulation.

The project combines a research engine with an interactive web publication presenting experiments, evaluation results, and documented limitations.

**Technical Highlights**

- Causal feature engineering and validated market-data pipelines.
- Machine learning models evaluated against market-probability baselines.
- Chronological validation and matched forecast comparisons.
- Probability calibration and statistical uncertainty analysis.
- Paper trading simulation, execution diagnostics, and risk controls.
- Reproducible research artifacts and automated verification.
- React/TypeScript research interface with a FastAPI-based local monitor.

**Research Outcome**

The experiments have not demonstrated a statistically reliable forecasting advantage over market-implied probabilities or a credible after-cost trading edge.

The project emphasizes methodological rigor, transparent evaluation, and the distinction between functioning software and validated predictive performance.

**Stack**

`Python` · `scikit-learn` · `NumPy` · `FastAPI` · `React` · `TypeScript`

[Read the Research](https://github.com/RetroMrii/polyBTCv2/tree/main/research) · [Reproduction Documentation](https://github.com/RetroMrii/polyBTCv2/blob/main/docs/REPRODUCTION.md)

---

## 02 — TmotionLab

### Natural Language Processing · Deep Learning · Research Engineering

[![Repository](https://img.shields.io/badge/View-Repository-238636?style=for-the-badge&logo=github)](https://github.com/RetroMrii/TmotionLab)
![Status](https://img.shields.io/badge/Status-Research_Application-0969DA?style=for-the-badge)

**An interactive NLP laboratory for exploring how machine learning models recognize and interpret emotional language.**

TmotionLab combines a React-based analysis interface with a locally served RoBERTa classifier trained for multi-label emotion detection using Google's GoEmotions dataset.

The project explores model evaluation, interpretability, classification errors, data augmentation, and controlled machine learning experimentation.

**Technical Highlights**

- RoBERTa-based multi-label classification across 28 emotion categories.
- Interactive text analysis with model scores and detected emotions.
- Controlled research across four training-sampling strategies and three random seeds.
- Comparison of real-data oversampling, synthetic-data sampling, and hybrid approaches.
- Historical model experiments using TF-IDF, Logistic Regression, NumPy MLP, and PyTorch TextCNN.
- Interactive experiment explorer, research reports, and error analysis.
- React/TypeScript frontend and FastAPI inference backend.
- Frozen model artifacts, reproducibility records, and held-out evaluation.

### Model Evaluation

The selected RoBERTa model was evaluated on **5,427 held-out test examples**.

| Metric | Result |
|:---|---:|
| Macro F1 | **0.5237** |
| Micro F1 | **0.6000** |
| Macro Average Precision | **0.5146** |
| Exact-Match Accuracy | **0.4205** |
| Example-Based F1 | **0.6127** |

These results describe the selected frozen model on the documented test set, not comparisons with unrelated datasets.

The controlled experiments showed competitive performance from real-data oversampling without relying on unverified synthetic labels.

**Stack**

`Python` · `PyTorch` · `Hugging Face Transformers` · `scikit-learn` · `FastAPI` · `React` · `TypeScript`

[Research Report](https://github.com/RetroMrii/TmotionLab/blob/master/reports/goemotions/goemotions_research_final_v001.md) · [Evaluation Evidence](https://github.com/RetroMrii/TmotionLab/blob/master/reports/goemotions/final_heldout_test_v001.json)

*The application has been verified locally. Live inference requires separately provisioned model weights.*

---

## 03 — DataSea

### Full-Stack Development · Data Analytics · Visualization

[![Repository](https://img.shields.io/badge/View-Repository-238636?style=for-the-badge&logo=github)](https://github.com/RetroMrii/DataSea)
![Status](https://img.shields.io/badge/Status-MVP-238636?style=for-the-badge)

**A full-stack analytics application that transforms structured datasets into accessible, interactive reports.**

DataSea provides an authenticated workspace where users can upload data files, generate automatic statistical analysis, visualize results, and manage private reports.

The project emphasizes end-to-end application development, backend processing, database management, and practical data visualization.

**Technical Highlights**

- Upload and processing of CSV, JSON, and XLSX files.
- Automatic statistical summaries and data-type detection.
- Missing-value analysis, duplicate detection, and outlier identification.
- Interactive charts and responsive analytics dashboards.
- JWT authentication and protected application routes.
- MongoDB-backed private report storage and management.
- REST API architecture with validation and error handling.
- React frontend with reusable components and application state management.

**Stack**

`React` · `JavaScript` · `Node.js` · `Express` · `MongoDB` · `Mongoose` · `Recharts` · `Redux Toolkit`

[Explore DataSea](https://github.com/RetroMrii/DataSea)

---

## 04 — Kadaf

### Unreal Engine 5 · Gameplay Programming · Systems Architecture

[![Repository](https://img.shields.io/badge/View-Repository-238636?style=for-the-badge&logo=github)](https://github.com/RetroMrii/Kadaf)
![Status](https://img.shields.io/badge/Status-Early_Development-D29922?style=for-the-badge)

**A fast-paced, single-player FPS roguelite being developed in Unreal Engine 5.**

Kadaf is designed around advanced movement, responsive weapon combat, distinct playable heroes, and procedurally assembled combat encounters.

The project follows a Blueprint-first workflow supported by a C++ project foundation, emphasizing reusable gameplay systems, modular architecture, and data-driven development.

**Current Development**

- Player movement systems.
- Core health systems.
- Early gameplay foundation and system integration.

**Planned Systems**

- Weapon handling, combat mechanics, and damage interactions.
- Enemy AI, encounter orchestration, and boss behaviors.
- Hero-specific abilities and status effects.
- Deterministic ten-room sector generation.
- Data-driven items, modifiers, and progression.
- Save systems, persistent unlocks, and gameplay telemetry.

**Engineering Approach**

The technical architecture separates character-level gameplay state, active runs, encounter management, persistent progression, and presentation.

Systems are designed around reusable components, events, interfaces, and data definitions rather than tightly coupled gameplay logic.

**Stack**

`Unreal Engine 5` · `Blueprints` · `C++` · `Gameplay Systems`

*Current stage: early foundation development.*

---

## GitHub Activity

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=RetroMrii&show_icons=true&theme=github_dark&hide_border=true)

</div>

---

## Current Interests

```text
Machine Learning       → Model evaluation and research engineering
Natural Language       → NLP, transformers, and emotion classification
Full-Stack Systems     → APIs, databases, and interactive applications
Game Development       → Unreal Engine 5 and gameplay architecture
Software Engineering   → Maintainability, testing, and reproducibility
```

---

<div align="center">

### Explore More

[![Repositories](https://img.shields.io/badge/GitHub-Explore_Repositories-181717?style=for-the-badge&logo=github)](https://github.com/RetroMrii?tab=repositories)

**Building, experimenting, and learning through real projects.**

</div>
