<div align="center">

# Hey, I'm RetroMrii 👋

### Software Development · Applied AI · Machine Learning

**Building intelligent systems, research tools, and interactive experiences.**

Information Science & Applied AI student at Bar-Ilan University.

[![GitHub](https://img.shields.io/badge/GitHub-RetroMrii-181717?style=for-the-badge&logo=github)](https://github.com/RetroMrii)
[![Projects](https://img.shields.io/badge/Explore-Projects-0969DA?style=for-the-badge&logo=github)](https://github.com/RetroMrii?tab=repositories)

</div>

---

## About Me

I build projects at the intersection of **machine learning research, software engineering, and full-stack development**, with a growing focus on **gameplay systems in Unreal Engine 5**.

My work emphasizes reproducibility, explicit evaluation, modular architectures, and learning through implementation. I am particularly interested in the engineering behind models and applications—not just their demonstrations.

## Technologies

**Languages**

[![Languages](https://skillicons.dev/icons?i=python,js,ts,cpp,html,css&theme=dark)](https://skillicons.dev)

**AI & data**

[![ML](https://skillicons.dev/icons?i=pytorch,sklearn&theme=dark)](https://skillicons.dev)  
`NumPy` · `Hugging Face Transformers` · `NLP` · `Model Evaluation`

**Web & tools**

[![Web](https://skillicons.dev/icons?i=react,vite,nodejs,express,fastapi,mongodb,tailwind,git,github,unreal&theme=dark)](https://skillicons.dev)

---

## Featured Projects

### 01 · PolyBTCv2 — Machine Learning Research

[![Code](https://img.shields.io/badge/View-Repository-238636?style=flat-square&logo=github)](https://github.com/RetroMrii/polyBTCv2)
[![Research](https://img.shields.io/badge/Research-Website-0969DA?style=flat-square&logo=vercel)](https://polybtc-research.vercel.app/)

**Can machine learning outperform market-implied probabilities in five-minute Bitcoin prediction markets?**

PolyBTCv2 investigates this question using **causal data engineering, matched forecast comparisons, chronological evaluation, probability calibration, and cost-aware paper simulation**. It includes a Python research engine, a React/TypeScript research publication, and a read-only FastAPI local monitor.

- Built data verification, frozen inference, risk checks, paper simulation, and reconciliation workflows.
- Published five research papers, source-linked evidence, and reproduction documentation.
- **Result:** Tested methods did **not** establish incremental forecast value over market probabilities or a credible after-cost advantage. In a later exploratory paired cohort of 93 observations across 55 markets, market Brier loss was **0.123156**, compared with **0.150580** for frozen HGB3; uncertainty remains substantial.

`Python` · `scikit-learn` · `FastAPI` · `React` · `TypeScript`

[Research papers](https://github.com/RetroMrii/polyBTCv2/tree/main/research/papers) · [Reproduction guide](https://github.com/RetroMrii/polyBTCv2/blob/main/docs/REPRODUCTION.md)

---

### 02 · TmotionLab — NLP & Experimental ML

[![Code](https://img.shields.io/badge/View-Repository-238636?style=flat-square&logo=github)](https://github.com/RetroMrii/TmotionLab)
[![Website](https://img.shields.io/badge/Live-Website-0969DA?style=flat-square&logo=vercel)](https://tmotion-lab.vercel.app/)

An interactive **emotion-analysis and machine-learning research application** combining a React reading workspace with GoEmotions multi-label classification (**27 emotions plus neutral**), experiment exploration, and historical model comparisons.

- Built a React/TypeScript interface and FastAPI-based inference workflow with locally verified model artifacts.
- Conducted controlled RoBERTa experiments investigating rare-emotion sampling and synthetic training data, alongside historical TF-IDF, NumPy MLP, and TextCNN work.
- **Latest locally selected model:** `roberta_goemotions_synthetic10_v001`, trained with real rare-label oversampling and **10% synthetic draws**.
- **Validation (5,426 examples):** Macro AP **0.5183**, Macro F1 **0.5209**, Micro F1 **0.5969** at threshold 0.25. These are **single-seed, validation-selected** results, not independent held-out test scores.

The public website currently uses the earlier Rare4x model; Synthetic10 promotion remains subject to deployment review. The older Rare4x model has a separately documented held-out test evaluation.

`Python` · `PyTorch` · `Transformers` · `scikit-learn` · `FastAPI` · `React` · `TypeScript`

[Model card](https://github.com/RetroMrii/TmotionLab/blob/master/docs/model_card.md) · [Optimization history](https://github.com/RetroMrii/TmotionLab/blob/master/docs/optimization_history.md)

---

### 03 · DataSea — Full-Stack Analytics

[![Code](https://img.shields.io/badge/View-Repository-238636?style=flat-square&logo=github)](https://github.com/RetroMrii/DataSea)
![Status](https://img.shields.io/badge/Status-MVP-238636?style=flat-square)

A full-stack data analytics workspace for turning **CSV, JSON, and XLSX** uploads into private visual reports.

- Built automated dataset profiling with summary statistics, missing-value and duplicate analysis, outlier detection, and chart generation.
- Developed a React dashboard with reusable report components and interactive visualizations.
- Implemented an Express/Mongoose API with JWT authentication, validated uploads, and user-scoped report management.

`React` · `Node.js` · `Express` · `MongoDB` · `Mongoose` · `Recharts` · `Redux Toolkit`

---

### 04 · Kadaf — Unreal Engine 5 Gameplay Systems

[![Code](https://img.shields.io/badge/View-Repository-238636?style=flat-square&logo=github)](https://github.com/RetroMrii/Kadaf)
![Status](https://img.shields.io/badge/Status-Early_Development-D29922?style=flat-square)

A fast-paced, single-player **FPS roguelite** being developed in Unreal Engine 5, designed around advanced movement, responsive combat, distinct heroes, and deterministic sector encounters.

- **Implemented:** foundational player movement and health systems.
- **Planned:** weapons and damage interactions, enemy AI, hero-specific abilities, seeded ten-room runs, and persistent progression.
- **Architecture:** Blueprint-first with C++ project support; modular Actor Components, data-driven definitions, explicit run/encounter ownership, and event-driven presentation.

`Unreal Engine 5` · `Blueprints` · `C++`

---

## GitHub Activity

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=RetroMrii&show_icons=true&theme=github_dark&hide_border=true)

</div>

---

<div align="center">

**Interested in machine learning, research engineering, full-stack systems, and gameplay programming.**

[![Explore repositories](https://img.shields.io/badge/Explore-All_Repositories-181717?style=for-the-badge&logo=github)](https://github.com/RetroMrii?tab=repositories)

</div>
