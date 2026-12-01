### Zhiyuan "Tiger" Ding

B.S./M.S. Candidate in Biomedical Engineering (Minor in Computer Science), **Johns Hopkins University** · Research Assistant, **Kiemen Lab**

[Website](https://zydtiger.github.io/) · [Resume (PDF)](https://zydtiger.github.io/assets/ZhiyuanDing_resume.pdf) · [Google Scholar](https://scholar.google.com/citations?user=LairoR8AAAAJ) · [LinkedIn](https://linkedin.com/in/tigerding) · [zding27@jh.edu](mailto:zding27@jh.edu)

I work on **computational pathology** and **multimodal biomedical AI** for precision oncology—combining pathology and spatial foundation models for data-efficient whole-slide tissue segmentation and cross-scanner generalization. Alongside research, I build reproducible ML training infrastructure, scholarly workflows, and systems tooling in Python, Rust, Go, and TypeScript.

---

#### Research & Publications

- **TiSAM: fusing spatial and histopathology foundation models for whole-slide image segmentation** — **Ding, Z.\***, Dequiedt, L.\*, Forjaz, M., et al. (2026). *bioRxiv* v1 preprint (*co-first authors*; under review at *Nature Communications*).
  - Fuses frozen SAM3 spatial features and UNI2-h pathology embeddings via multiscale spatially gated fusion and a query-based decoder; achieves **93.3% macro-F1** on held-out human pancreas with 5 annotated training WSIs (vs. 86.1% DeepLabV3+), **89.18% overall / 80.41% macro-Dice** on hidden-label BEETLE, and **88.6% class-balanced accuracy** across 52-class MegaMouse; evaluated across 8 slide scanners and integrated into CODAvision.
  - [bioRxiv Preprint](https://www.biorxiv.org/content/10.64898/2026.10.16.759688v1) · [Code (Kiemen-Lab/tisam)](https://github.com/Kiemen-Lab/tisam) · [CODAvision](https://github.com/Kiemen-Lab/CODAvision)
- **Narrative patent review of penile clamp, artificial urinary sphincter, and sling innovation in the management of male stress urinary incontinence** — Sadlowski, A. J., ..., **Ding, Z.**, & Cohen, A. J. (2024). *Translational Andrology and Urology*, 13(8), 1602–1617. · [PMC11399061](https://pmc.ncbi.nlm.nih.gov/articles/PMC11399061/)

---

#### Selected Open-Source Projects

**ML & Research Infrastructure**

| Project | Language | Summary |
| --- | --- | --- |
| [Kiemen-Lab/tisam](https://github.com/Kiemen-Lab/tisam) | Python | Whole-slide histopathology segmentation package fusing SAM3 and pathology foundation encoders |
| [mammoth](https://github.com/zydtiger/mammoth) | Python | Project-independent AI training infrastructure with serial workflows, seekable `.jsonl.zst` logging, live monitoring, and PyTorch loops |
| [papers-cli](https://github.com/zydtiger/papers-cli) | Python | Local-first CLI for discovering, downloading, and verifying papers across arXiv, bioRxiv, Crossref, PubMed, and PMC |
| [image-studio](https://github.com/zydtiger/image-studio) | Python | Local GPU WebUI for Hugging Face model discovery and text-to-image generation with Diffusers |

**Systems, Agents & Applications**

| Project | Language | Summary |
| --- | --- | --- |
| [codex-model-router](https://github.com/zydtiger/codex-model-router) | Go | Loopback proxy and catalog generator bridging native and self-hosted Responses API models with SSE streaming and on-demand tool schema loading |
| [automationctl](https://github.com/zydtiger/automationctl) | Python | Declarative, agent-neutral automation runner compiling TOML task specs to Linux `systemd` and macOS `launchd` units |
| [skillctl](https://github.com/zydtiger/skillctl) | Rust | Reproducible lockfile-based manager for `.agents/skills` using Git-pinned snapshots and POSIX tree-digest checks |
| [yoclaw](https://github.com/zydtiger/yoclaw) | Rust | Telegram-first LLM agent with tool calling, persistent task queue, and semantic memory in SQLite (`sqlite-vec`) |
| [b-player](https://github.com/zydtiger/b-player) | TypeScript | Cross-platform desktop music player (Electron, React, SQLite) with smart playlists and `yt-dlp` importing |
| [LearnForge](https://github.com/zydtiger/LearnForge) | TypeScript | Tauri desktop learning goal manager with an interactive skill-tree view and markdown progress notes |

---

#### Experience & Stack

- **Experience**: Research Assistant at **Kiemen Lab** (JHU School of Medicine); Software Engineer Intern at **Intuitive-Fosun R&D** (SAM2 laparoscopic instrument tracking under occlusion) and **Leo Cancer Care R&D** (10× CT readout bandwidth, beam-hardening calibration, PyQt/REST diagnostics); Full-Stack Developer at **JHU IT (Semester.ly)**.
- **Core Stack**: Python, PyTorch, CUDA / Triton, Rust, Go, TypeScript, C/C++, SQL, Linux, Docker.
