<div align="center">

<img src="assets/banner.svg" width="100%" alt="Ghassen Barhoumi, AI engineering student at ESPRIT" />

<p>
<img src="https://img.shields.io/badge/AI%20Engineering-ESPRIT-a78bfa?style=flat-square&labelColor=1e1630" alt="AI Engineering at ESPRIT" />
<img src="https://img.shields.io/badge/Maths%20%26%20Data%20Science-FST%20El%20Manar-a78bfa?style=flat-square&labelColor=1e1630" alt="Applied Mathematics and Data Science at FST El Manar" />
<img src="https://img.shields.io/badge/Focus-Data%20%C2%B7%20ML%20%C2%B7%20Vision-a78bfa?style=flat-square&labelColor=1e1630" alt="Focus: data, machine learning, computer vision" />
</p>

<p>
<a href="https://zven10.github.io"><img src="https://img.shields.io/badge/Portfolio-zven10.github.io-a78bfa?style=flat-square&labelColor=1e1630" alt="Portfolio" /></a>
<a href="https://github.com/zven10?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-a78bfa?style=flat-square&labelColor=1e1630&logo=github&logoColor=white" alt="GitHub repositories" /></a>
</p>

</div>

## ✦ About Me

I'm **Ghassen Barhoumi**, an **AI engineering student at ESPRIT** in Tunis, Tunisia. Before ESPRIT I studied **Applied Mathematics & Data Science at FST El Manar**, where I ranked 8th out of 120.

I like starting from a question, finding the data behind it and building the model that answers it, whether that means spotting craters on Mars or playing a World Cup 10,000 times. My interests include **statistics, machine learning, computer vision and business intelligence**.

During my internship at **OACA**, Tunisia's civil aviation and airports authority, I worked on SGS3D, a tool that checks obstacles around airports against ICAO rules.

## ✦ Tech Stack

### Languages & Markup

<img src="https://skillicons.dev/icons?i=py,html&theme=dark" alt="Python, HTML" />

**Programming:** `Python` · `SQL`<br />
**Markup:** `HTML`

### Data Science & Machine Learning

<img src="https://skillicons.dev/icons?i=pytorch,opencv,sklearn&theme=dark" alt="PyTorch, OpenCV, scikit-learn" />

`pandas` · `NumPy` · `SciPy` · `statsmodels` · `scikit-learn` · `PyTorch` · `Ultralytics YOLO` · `OpenCV` · `matplotlib` · `seaborn` · `Plotly`

### Web & Apps

<img src="https://skillicons.dev/icons?i=django,react,vite,tailwind&theme=dark" alt="Django, React, Vite, Tailwind CSS" />

`Django` · `Django REST Framework` · `Streamlit` · `CustomTkinter` · `React` · `Vite` · `Tailwind CSS`

### IDEs & Developer Tools

<img src="https://skillicons.dev/icons?i=pycharm,git,github&theme=dark" alt="PyCharm, Git, GitHub" />

`PyCharm` · `Git` · `GitHub` · `uv`

### Technical Foundations

`Probability & Statistics` · `Regression & GLMs` · `Monte-Carlo Simulation` · `Deep Learning` · `Object Detection` · `Data Warehousing` · `REST APIs`

## ✦ Featured Projects

<p align="center">
<a href="https://github.com/zven10/marsvision111"><img src="assets/card-marsvision.svg" width="49%" alt="MarsVision AI: Mars crater detection with YOLOv11" /></a>
<a href="https://github.com/zven10/wc-predictor"><img src="assets/card-wc-predictor.svg" width="49%" alt="World Cup Predictor: Poisson model and Monte-Carlo simulation" /></a>
</p>
<p align="center">
<a href="https://github.com/zven10/transconnect-project"><img src="assets/card-transconnect.svg" width="49%" alt="TransConnect: Django platform connecting shippers and carriers" /></a>
<a href="https://zven10.github.io"><img src="assets/card-sgs3d.svg" width="49%" alt="SGS3D: airport obstacle checks against ICAO Annex 14" /></a>
</p>
<p align="center">
<a href="https://github.com/zven10/fightclock"><img src="assets/card-fightclock.svg" width="98.5%" alt="Fight Clock: how unlikely any UFC finish was, with the fight in 3D" /></a>
</p>

<details>
<summary><b>✦ MarsVision AI: features & technical highlights</b></summary>
<br />

- **Crater detection** with YOLOv11 fine-tuned on Mars orbital imagery
- **Diameter estimation** from box size × ground sample distance (m/px)
- **Statistics:** crater count, mean / median / max diameter and density per km²
- **Density heatmap** from a Gaussian KDE over detection centres
- **Terrain classification** (rocky, dusty, canyon, cratered) from texture and edge features
- **Animated desktop app** (CustomTkinter) plus a Streamlit web app with an interactive Mars map
- Runs **100% locally**; scientific summaries are template-based, with an optional LLM mode

</details>

<details>
<summary><b>✦ World Cup Predictor: features & technical highlights</b></summary>
<br />

- **Leak-free features:** `merge_asof` data fusion and `groupby().shift(1).rolling()`, so no future data leaks in
- **Historical name resolution**, e.g. Upper Volta → Burkina Faso before 1984
- **Two models:** a multinomial logistic regression baseline and a double Poisson GLM (Maher 1982, Dixon-Coles 1997)
- **Penalty shootouts** modelled with Bradley-Terry on historical data
- **Monte-Carlo tournament simulation** (10,000 runs) with 95% Wald confidence intervals

</details>

<details>
<summary><b>✦ TransConnect: features & technical highlights</b></summary>
<br />

- **Django 5.2** platform matching shippers with carriers
- Four apps: companies & users, vehicles, shipments and offers, with a custom user model
- **REST API** with Django REST Framework, JWT authentication and filtering
- Admin **health-check dashboard** and seed commands for demo data
- Managed with `uv` and served over ASGI with Uvicorn

</details>

<details>
<summary><b>✦ SGS3D: features & technical highlights</b></summary>
<br />

- Built during my internship at **OACA** (Office de l'Aviation Civile et des Aéroports)
- Checks obstacles around airports for compliance with **ICAO Annex 14** obstacle limitation surfaces

</details>

<details>
<summary><b>✦ Fight Clock: features & technical highlights</b></summary>
<br />

- **[Live page](https://zven10.github.io/fightclock/):** look up any UFC fight since 2010, see how unlikely its ending was and watch it in 3D
- **Survival model** with competing risks: for every minute, the chance of a KO/TKO, a submission or the fight going on
- **Leak-free test:** always trained on earlier years only, then scored on 2,566 fights from 2022 to 2026
- **Results:** beats the division average on all three questions and stays level with gradient boosting
- **Credibility shrinkage**, so two quick knockouts don't make a newcomer the most dangerous fighter in history
- **3D films in the browser** with three.js: the real winner, finishing move and time, moved by inverse kinematics

</details>

<sub>SGS3D was internship work, so its code isn't public. Its card links to my portfolio.</sub>

## ✦ Currently Exploring

- **Business intelligence:** building data warehouses and ETL pipelines end to end
- **Probabilistic models** such as Gaussian processes for prediction with uncertainty
- **Computer vision** on scientific and satellite imagery

## ✦ GitHub Activity

<p align="center">
<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://www.gitskins.com/api/section/heatmap?username=zven10&theme=github-dark&avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F224835064%3Fv%3D4&v=recruiter-heatmap-1&mode=light" />
  <img src="https://www.gitskins.com/api/section/heatmap?username=zven10&theme=github-dark&avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F224835064%3Fv%3D4&v=recruiter-heatmap-1&mode=dark" width="100%" alt="Ghassen Barhoumi contribution activity" />
</picture>
</p>

<p align="center"><sub>✦ Thanks for stopping by ✦</sub></p>
