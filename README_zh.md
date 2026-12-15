<h1 align="center">你好，我是 autentisitet 👋</h1>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=2500&pause=900&color=58A6FF&center=true&vCenter=true&width=600&lines=ML+Engineering+%C2%B7+Computer+Vision;Reproducible+Software+%C2%B7+Repo+Quality">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=2500&pause=900&color=58A6FF&center=true&vCenter=true&width=600&lines=ML+Engineering+%C2%B7+Computer+Vision;Reproducible+Software+%C2%B7+Repo+Quality" alt="机器学习工程、计算机视觉、可复现软件" />
  </a>
</p>

<p align="center">
  深圳大学电子信息工程本科生 · 2027 届
</p>

我构建可复现的机器学习系统，以及围绕它们的工程工具。目前专注图像与视频质量评价
（IQA/VQA）的完整流程：数据验证、模型训练、评估、可解释性，以及 FastAPI + Nginx 的部署。

## 我的方向

- **机器学习工程**——配置驱动的训练、评估、检查点管理与实验产物
- **计算机视觉**——结合空间与时序建模的图像和视频质量评价
- **服务与部署**——FastAPI 服务、批量推理、Docker/Podman、Nginx 与 CI 验证

---

## 代表项目

### [deep-vqa-platform](https://github.com/autentisitet/deep-vqa-platform)

一个基于 PyTorch 的图像与视频质量评价平台，覆盖数据检查、模型训练、评估和推理部署。

- 统一的 `IQAVQANet` 同时支持图像 IQA 与视频 VQA，使用可配置的 ImageNet 主干网络和 Transformer 时序融合
- 在训练前解码输入文件进行媒体完整性检查，并隔离无法读取的样本
- 使用分组的训练/验证/测试划分与 K 折划分，降低重复参考内容造成的数据泄漏
- 结合 MOS 回归与成对排序目标，预测感知质量
- 提供覆盖 PLCC、SROCC、KROCC、RMSE、残差诊断、MOS 分箱分析、特征分布与 Grad-CAM 的评估和可解释性工作流
- 提供浏览器工作台，支持上传媒体、运行选定检查点、查看评分与历史记录，以及检查模型解释结果
- 使用 SQLite 保存内部单实例部署的评估历史，同时为受保护的公共部署提供无状态存储模式
- 使用 Docker/Podman、Nginx、健康检查、部署 profile、GitHub Actions 验证与 `uv` 管理部署环境

### [repo-maintenance-skills](https://github.com/autentisitet/repo-maintenance-skills)

一组用于仓库维护和技能编写的 Codex 技能，将常见工程约定整理为可复用工作流，覆盖文档、
GitHub Actions、仓库卫生、项目布局、前后端质量、PowerShell 和 Docker/Podman 部署。
仓库还提供技能包校验与路由评测。

### [python-engineering-skills](https://github.com/autentisitet/python-engineering-skills)

一组面向中大型 Python 仓库的可复用 Codex 技能，将反复出现的工程决策整理为代码审查准则，
帮助审查智能体生成的改动。

技能覆盖领域建模、可调用对象与缓存、scikit-learn 工作流、文件处理 CLI、绘图、日志、媒体处理和二进制缓冲区。
仓库还提供跨平台项目级安装工具、技能包校验、路由数据集，以及 Codex 技能发现与激活评测。

---

## 环境与工作流

这些较小的工具让本机配置、写作和资料管理流程保持可复现：

| 流程 | 项目 | 覆盖内容 |
| --- | --- | --- |
| 报告交付 | [latex-report-delivery](https://github.com/autentisitet/latex-report-delivery) | MiKTeX / TeX Live + Podman CI → 可复现的 XeLaTeX PDF 交付 |
| 知识同步 | [notion-github-sync](https://github.com/autentisitet/notion-github-sync) | Notion 页面树 → 增量导出到私有 GitHub Markdown 仓库 |
| 文献研究 | [paper-rader](https://github.com/autentisitet/paper-rader) | 学术检索 → 本地 SQLite 文库 → Obsidian / Zotero |

<details>
<summary>更多环境工具</summary>

- **[ventoy-linux-boot-configs](https://github.com/autentisitet/ventoy-linux-boot-configs)**：Ventoy GRUB2 配置，处理 VMD / NVIDIA / ASPM / IOMMU 导致的 Linux Live 启动问题。

</details>

---

## 常用技术

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white" alt="Podman" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Makefile-6D00CC?style=flat-square&logo=gnumake&logoColor=white" alt="Makefile" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white" alt="Codex" />
</p>

---

## 贡献轨迹

<div align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/autentisitet/autentisitet/output/github-contribution-grid-snake-mobile-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/autentisitet/autentisitet/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/autentisitet/autentisitet/output/github-contribution-grid-snake.svg">
    <img width="100%" alt="GitHub 贡献网格贪吃蛇动画" src="https://raw.githubusercontent.com/autentisitet/autentisitet/output/github-contribution-grid-snake.svg">
  </picture>
</div>

---

## 期望方向

寻找机器学习工程、计算机视觉或后端工程方向的初级岗位或实习机会。

我重视可复现性、清晰的接口设计，以及让机器学习工作流更易于运行和维护。

---

## 联系我

可以通过 [icey08852@gmail.com](mailto:icey08852@gmail.com) 联系我。
