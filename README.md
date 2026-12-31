<div align="center">
  <img src="./docs/images/lumenpitch-logo.svg" alt="LumenPitch Logo" width="84" />

  <h1>LumenPitch — AI Presentation Studio &amp; Multi-LLM Deck Engine</h1>

  <p>
    <strong>A privacy-first AI presentation workspace that turns raw ideas, documents, and web research into structured slide decks using 16 bundled design systems and your choice of local or cloud LLMs.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/lumenpitch/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Flumenpitch-c6f46a?style=for-the-badge&labelColor=103d38" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/lumenpitch">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Flumenpitch-103d38?style=for-the-badge&labelColor=0a2925" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-16-0a2925?style=for-the-badge&logo=nextdotjs&logoColor=c6f46a" alt="Next.js 16" />
    <img src="https://img.shields.io/badge/FastAPI-Python%203.11-009688?style=for-the-badge&logo=fastapi&logoColor=FFFFFF" alt="FastAPI" />
    <img src="https://img.shields.io/badge/Electron-Desktop%20Ready-191970?style=for-the-badge&logo=electron&logoColor=FFFFFF" alt="Electron" />
    <img src="https://img.shields.io/badge/LLMs-Ollama%20%7C%20OpenAI%20%7C%20Claude%20%7C%20Gemini-6E56CF?style=for-the-badge&labelColor=0a2925" alt="Multi-LLM" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/lumenpitch/">
    <img src="./docs/lumenpitch-demo.gif" alt="LumenPitch AI presentation studio walkthrough" width="100%" />
  </a>
  <br />
  <sub><em>Live AI Presentation Studio preview — <a href="https://annorisfdez.github.io/lumenpitch/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**LumenPitch** is a self-hosted **AI Presentation Studio** combining a **Next.js 16** slide canvas editor, a **FastAPI + SQLModel** orchestration engine, an **Electron** desktop shell, and **16 bundled design systems** spanning 400+ structured slide layouts. It ingests PDF, DOCX, PPTX, and text documents, pairs them with optional live web grounding, and generates editable presentations in either **Standard Mode** (outline review with certified layouts) or **Smart Mode** (real-time streaming adaptive slides).

---

## What Problem It Solves

Cloud slide generators lock internal business documents inside third-party platforms, restrict users to a single vendor's language model, and produce repetitive templates that require heavy manual reformatting. **LumenPitch** solves this by putting document parsing, provider selection (local **Ollama** or cloud APIs), custom `.pptx` vision-based template compilation, and layout geometry validation under your own control.

---

## Who It's For

- **Consultants, founders, and SMB teams** turning reports, briefs, and research notes into executive-ready decks quickly.
- **Privacy-conscious organizations** running local inference with **Ollama**, **LM Studio**, or **vLLM** instead of uploading confidential decks to SaaS tools.
- **Design and product teams** converting existing corporate `.pptx` decks into reusable, schema-validated slide templates.

---

## Key Features

- **Creative Studio Workspace (`My Workspace`):** Upload source documents, adjust slide counts, toggle web grounding, and manage decks in grid or executive list views.
- **16 Bundled Studio Design Systems (400+ Layouts):** Built-in themes (*Civic*, *Dynamic*, *Editorial*, *Executive*, *Horizon*, *Landmark*, *Momentum*, *Mosaic*, and more) tailored for pitch decks, QBRs, and financial reports.
- **Custom `.pptx` Template V2 Vision Compiler:** Analyzes uploaded PowerPoint decks across parallel vision passes to detect charts, grids, and safe text bounds—producing reusable certified templates.
- **Dual Generation Engine (`Standard` & `Smart`):** Choose outline-first brand compliance or adaptive real-time Server-Sent Events (SSE) slide streaming.
- **16+ Local & Cloud AI Providers:** 4-step setup wizard connecting **Ollama**, **LM Studio**, **OpenAI**, **Anthropic Claude**, **Google Gemini**, **AWS Bedrock**, **DeepSeek**, **OpenRouter**, **ComfyUI**, and **SearXNG**.
- **Built-in MCP Server Support:** Exposes slide generation tools to external AI agents via the Model Context Protocol.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Web Studio UI** | Next.js 16, React, TypeScript, Tailwind CSS, Redux Toolkit |
| **Backend & Orchestration** | Python 3.11, FastAPI, SQLModel, Alembic, LiteLLM, Pydantic |
| **Desktop Shell** | Electron, TypeScript, Electron Builder |
| **Document & Vision Pipeline** | LiteParse OCR/PDF ingestion + multi-pass Template V2 VLM compiler |
| **AI & Search Backends** | Ollama, OpenAI, Claude, Gemini, ComfyUI, SearXNG, Tavily, Exa |
| **Hosting** | GitHub Pages (`gh-pages` interactive studio preview) |

---

## Live Demo

Explore the live interactive studio here: **[https://annorisfdez.github.io/lumenpitch/](https://annorisfdez.github.io/lumenpitch/)**

**What to try:**
1. Open the **Creative Studio Workspace** to explore document upload flows, grid/list switching, and presentation launch cards.
2. Browse the **Template Library** to inspect the 16 bundled design systems and layout counts.
3. Step through the **4-Step AI Provider Setup Wizard** to see how local and cloud text, image, and web-search providers are configured.

---

## How to Install & Run Locally

### Option 1 — Run the deployed interactive studio preview locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/lumenpitch.git
cd lumenpitch
npx serve .
```

Open the local URL printed in your terminal (typically `http://localhost:3000`).

### Option 2 — Inspect the public showcase repository

```bash
git clone https://github.com/annorisfdez/lumenpitch.git
cd lumenpitch
```

The `main` branch hosts the documentation, animated demo GIF, studio screenshots (`docs/images/`), and bundled template thumbnails (`templates/*/static/thumbnail.png`). Full-stack server source deployment requires a licensed environment (`Node.js 22.12+` and `Python 3.11` with `uv`).

---

## Key Screenshots

### Studio Workspace, Templates & Provider Setup

| Creative Studio Workspace | 16 Studio Design Systems |
| :---: | :---: |
| <img src="./docs/images/dashboard.png" alt="LumenPitch Creative Studio Workspace" width="420" /> | <img src="./docs/images/templates.png" alt="LumenPitch Template Library" width="420" /> |

<div align="center">
  <p><strong>4-Step AI Provider Setup Wizard</strong></p>
  <img src="./docs/images/setup.png" alt="LumenPitch AI Provider Setup Wizard" width="680" />
</div>

### Sample Bundled Design System Thumbnails

| Civic (29 Layouts) | Dynamic (32 Layouts) | Editorial (24 Layouts) | Executive (32 Layouts) |
| :---: | :---: | :---: | :---: |
| <img src="./templates/civic/static/thumbnail.png" alt="Civic Template Thumbnail" width="195" /> | <img src="./templates/dynamic/static/thumbnail.png" alt="Dynamic Template Thumbnail" width="195" /> | <img src="./templates/editorial/static/thumbnail.png" alt="Editorial Template Thumbnail" width="195" /> | <img src="./templates/executive/static/thumbnail.png" alt="Executive Template Thumbnail" width="195" /> |

---

## What I Learned Building It

- **Schema-enforced slide generation:** Pairing structured LLM outputs with certified `1280×720` layout geometry prevented overflowing text boxes and broken charts during generation.
- **Vision-assisted template compilation:** Splitting `.pptx` slide analysis into parallel passes for charts, card grids, and safe text capacity produced noticeably cleaner reusable templates.
- **Decoupled streaming architecture:** Combining REST endpoints with **SSE streaming** kept outline editing snappy while allowing adaptive **Smart Mode** slides to render progressively.
- **Zero-key onboarding UX:** Letting visitors browse the studio and all 16 themes before configuring provider keys lowered friction during first evaluation.

---

## Project Status & Future Improvements

**Current status:** Public interactive studio preview is live on GitHub Pages (`gh-pages`), backed by the documented multi-LLM Next.js 16 + FastAPI + Electron architecture and 16 bundled design systems.

**Planned improvements:**
- **Collaborative multi-user workspaces** with live cursor presence and inline slide comments.
- **Live data connectors** (CSV, SQL, and REST) for auto-updating chart slides.
- **Plugin SDK** for adding custom domain-specific slide widgets and brand blocks.
- Expanded **one-click local model presets** tuned for fast slide outlining on consumer laptops.
