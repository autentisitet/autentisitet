<h1 align="center">Hi, I'm autentisitet 👋</h1>

<p align="center">
  <strong>English</strong> · <a href="README_zh.md">简体中文</a>
</p>

<p align="center">
  <a href="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=2500&pause=900&color=58A6FF&center=true&vCenter=true&width=600&lines=ML+Engineering+%C2%B7+Computer+Vision;Reproducible+Software+%C2%B7+Repo+Quality">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=2500&pause=900&color=58A6FF&center=true&vCenter=true&width=600&lines=ML+Engineering+%C2%B7+Computer+Vision;Reproducible+Software+%C2%B7+Repo+Quality" alt="ML Engineering, Computer Vision, Reproducible Software" />
  </a>
</p>

<p align="center">
  Electronic Information Engineering undergraduate at Shenzhen University · Class of 2027
</p>

I build reproducible machine-learning systems and the engineering tooling around them. My current
focus is image and video quality assessment (IQA/VQA) end to end: data validation,
model training, evaluation, interpretability, and a FastAPI + Nginx deployment.

## What I build

- **ML engineering** — configuration-driven training, evaluation, checkpoints, and experiment artifacts
- **Computer vision** — image and video quality assessment with spatial and temporal modeling
- **Serving & deployment** — FastAPI services, batch inference, Docker/Podman, Nginx, and CI validation

---

## Featured projects

### [deep-vqa-platform](https://github.com/autentisitet/deep-vqa-platform)

A PyTorch platform for image and video quality assessment, covering data checks,
model training, evaluation, and inference deployment.

- A unified `IQAVQANet` for image IQA and video VQA, using configurable ImageNet backbones and Transformer-based temporal fusion
- Media integrity checks that decode inputs before training and isolate unreadable samples
- Group-aware train/validation/test and K-fold splitting to reduce leakage from repeated reference content
- A hybrid MOS regression and pairwise-ranking objective for quality prediction
- Evaluation and interpretability workflows covering PLCC, SROCC, KROCC, RMSE, residual diagnostics, MOS-bin analysis, feature distributions, and Grad-CAM
- A browser workbench for uploading media, running selected checkpoints, viewing scores and history, and inspecting model interpretations
- SQLite-backed evaluation history for internal single-instance deployments, with a stateless storage mode for protected public deployments
- Docker/Podman deployment with Nginx, health checks, deployment profiles, GitHub Actions validation, and `uv`-managed environments

### [repo-maintenance-skills](https://github.com/autentisitet/repo-maintenance-skills)

Codex skills for repository maintenance and skill authoring, with reusable workflows for
documentation, GitHub Actions, repository hygiene, project layout, frontend/backend quality,
PowerShell, and Docker/Podman deployment. The repository also includes skill validation and
routing evaluations.

### [python-engineering-skills](https://github.com/autentisitet/python-engineering-skills)

Reusable Codex skills for Python engineering and code review in medium and large repositories.
They turn recurring decisions into practical review criteria for agent-generated changes.

The skills cover domain modeling, callable and caching decisions, scikit-learn workflows,
file-processing CLIs, plotting, logging, media processing, and binary buffers. The repository also
includes cross-platform project installation, package validation, routing datasets, and Codex skill
discovery and activation evaluations.

---

## Environment & workflow

Smaller tools that keep my local setup, writing, and research workflow reproducible:

| Flow | Project | What it covers |
| --- | --- | --- |
| Reports | [latex-report-delivery](https://github.com/autentisitet/latex-report-delivery) | MiKTeX / TeX Live + Podman CI → reproducible XeLaTeX PDF delivery + report-writing skills |
| Knowledge | [notion-github-sync](https://github.com/autentisitet/notion-github-sync) | Notion page tree → incremental Markdown export in a private repo |
| Research | [paper-rader](https://github.com/autentisitet/paper-rader) | Academic search → local SQLite library → Obsidian / Zotero |

<details>
<summary>More environment utilities</summary>

- **[ventoy-linux-boot-configs](https://github.com/autentisitet/ventoy-linux-boot-configs)** — Ventoy GRUB2 profiles for VMD / NVIDIA / ASPM / IOMMU live-boot issues.

</details>

---

## Tech I use most

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-2f5d7c?style=flat-square&logo=python&logoColor=white" alt="Python" /></a>
  <a href="https://pytorch.org/"><img src="https://img.shields.io/badge/PyTorch-7a4b3f?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /></a>
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-2e6b63?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /></a>
  <a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-365a73?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" /></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-3d527a?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /></a>
  <a href="https://www.sqlalchemy.org/"><img src="https://img.shields.io/badge/SQLAlchemy-7a4f3b?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" /></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-3d6f82?style=flat-square&logo=react&logoColor=white" alt="React" /></a>
  <a href="https://vuejs.org/"><img src="https://img.shields.io/badge/Vue.js-3f725c?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue.js" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-36557a?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="https://img.shields.io/badge/JavaScript-7a6e35?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript" /></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/HTML"><img src="https://img.shields.io/badge/HTML5-7a4a3b?style=flat-square&logo=html5&logoColor=white" alt="HTML5" /></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/CSS"><img src="https://img.shields.io/badge/CSS3-3c6080?style=flat-square&logo=css&logoColor=white" alt="CSS3" /></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-355d80?style=flat-square&logo=docker&logoColor=white" alt="Docker" /></a>
  <a href="https://podman.io/"><img src="https://img.shields.io/badge/Podman-5a4a70?style=flat-square&logo=podman&logoColor=white" alt="Podman" /></a>
  <a href="https://nginx.org/"><img src="https://img.shields.io/badge/Nginx-356b4d?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" /></a>
  <a href="https://docs.github.com/en/actions"><img src="https://img.shields.io/badge/GitHub%20Actions-3d587a?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" /></a>
  <a href="https://www.gnu.org/software/make/"><img src="https://img.shields.io/badge/Makefile-54496b?style=flat-square&logo=gnumake&logoColor=white" alt="Makefile" /></a>
  <a href="https://www.gnu.org/software/bash/"><img src="https://img.shields.io/badge/Bash-426b47?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" /></a>
  <a href="https://openai.com/codex/"><img src="https://img.shields.io/badge/Codex-4a466b?style=flat-square&logo=openai&logoColor=white" alt="Codex" /></a>
</p>

---

## Contribution trail

<div align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/autentisitet/autentisitet/output/github-contribution-grid-snake-mobile-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/autentisitet/autentisitet/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/autentisitet/autentisitet/output/github-contribution-grid-snake.svg">
    <img width="100%" alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/autentisitet/autentisitet/output/github-contribution-grid-snake.svg">
  </picture>
</div>

---

## What I'm looking for

Entry-level roles or internships in ML engineering, computer vision, or backend engineering.

I care about reproducibility, clear interfaces, and making ML workflows easier to run and maintain.

---

## Let's connect

Reach me at [icey08852@gmail.com](mailto:icey08852@gmail.com).
