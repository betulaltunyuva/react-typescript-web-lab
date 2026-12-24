<div align="center">

<a href="https://betulaltunyuva.github.io/react-typescript-web-lab/">
  <img src="web-images/banner.svg" alt="React TypeScript Web Lab — a modern, responsive developer portfolio" width="100%" />
</a>

<br>
<br>

[![CI](https://img.shields.io/github/actions/workflow/status/betulaltunyuva/react-typescript-web-lab/main.yml?branch=main&style=flat-square&label=CI)](https://github.com/betulaltunyuva/react-typescript-web-lab/actions/workflows/main.yml)
[![Deploy](https://img.shields.io/github/actions/workflow/status/betulaltunyuva/react-typescript-web-lab/deploy.yml?branch=main&style=flat-square&label=Deploy)](https://github.com/betulaltunyuva/react-typescript-web-lab/actions/workflows/deploy.yml)
![React](https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7.3-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.2-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

**[🌐 Live Demo](https://betulaltunyuva.github.io/react-typescript-web-lab/)** · **[📸 Screenshots](#-screenshots)** · **[🚀 Getting Started](#-getting-started)**

</div>

---

## 📖 About

React TypeScript Web Lab is my personal portfolio. It presents my software projects, technical skills, and areas of interest through a clean, interactive interface.

It started as a university web-development exercise and was later redesigned into a full portfolio. Along the way it became a place to practise component-based architecture, type-safe development, accessible UI, and automated delivery with CI/CD.

<details>
<summary><b>📌 Table of Contents</b></summary>

- [Screenshots](#-screenshots)
- [Highlights](#-highlights)
- [Featured Projects](#️-featured-projects)
- [Tech Stack](#️-tech-stack)
- [How It Works](#-how-it-works)
- [Getting Started](#-getting-started)
- [CI/CD](#-cicd)
- [Roadmap](#️-roadmap)
- [License](#-license)

</details>

---

## 📸 Screenshots

<table>
  <tr>
    <td width="50%" align="center"><b>☀️ Light Theme</b></td>
    <td width="50%" align="center"><b>🌙 Dark Theme</b></td>
  </tr>
  <tr>
    <td><img src="web-images/portfolio-home.png" alt="Light theme" /></td>
    <td><img src="web-images/portfolio-dark.png" alt="Dark theme" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><b>🗂️ Project Cards</b></td>
  </tr>
  <tr>
    <td colspan="2"><img src="web-images/portfolio-projects.png" alt="Project cards" /></td>
  </tr>
</table>

---

## ✨ Highlights

| | Feature | Details |
|---|---|---|
| 🎨 | **Responsive design** | Mobile-first layout with a sticky header and a mobile navigation menu |
| 🌗 | **Light & dark themes** | Remembers your choice in `localStorage` and falls back to the system preference |
| 🔍 | **Project explorer** | Search by title, description, or technology; filter by category; sort by year or title |
| 📝 | **Validated contact form** | Required fields, email format, minimum lengths, plus loading and success states |
| ♿ | **Accessibility** | Semantic HTML, a skip-to-content link, ARIA attributes, labelled inputs, and keyboard navigation |
| ⚡ | **Async data loading** | Projects are loaded from JSON, with loading, empty, and error states |
| 🚀 | **Automated delivery** | Every push is linted, built, and deployed to GitHub Pages |

> [!NOTE]
> The contact form is a frontend demo. It validates input but does not send messages to a backend.

---

## 🗂️ Featured Projects

The portfolio currently showcases these projects:

| Project | Field | Main Technologies |
|---|---|---|
| 🛡️ [NetWatch](https://github.com/betulaltunyuva/netwatch) | Cybersecurity | Python, Flask, Scapy, SQLite |
| 🥗 [AI BiBite](https://github.com/betulaltunyuva/ai-bibite) | Mobile & AI | Flutter, Dart, Supabase, AI |
| 🐾 [PatiMap](https://github.com/betulaltunyuva/pati-map) | Full Stack | Flutter, Dart, Supabase, AI |
| 👁️ [Smart Human Counting](https://github.com/betulaltunyuva/yolov8-person-counting) | Computer Vision | Python, YOLOv8, ByteTrack, OpenVINO, Gradio |
| 🔎 [AI Research Assistant](https://github.com/betulaltunyuva/ai-research-assistant) | AI & LLM | Python, LangChain, FAISS, FastAPI, Docker |
| 🎓 [LearnLens AI](https://github.com/betulaltunyuva/learnlens-ai) | AI & LLM | Python, Gemini, RAG, Streamlit |
| 🌐 [Self-Healing SDN](https://github.com/betulaltunyuva/smart-sdn-gns3) | Networking | Python, OpenFlow, OS-Ken, GNS3 |
| 🧩 [SOM Customer Segmentation](https://github.com/betulaltunyuva/som-customer-segmentation) | Machine Learning | Python, SOM, K-Means, Pandas |
| 🩺 [SepsisAI](https://github.com/betulaltunyuva/sepsis-ai) | Machine Learning | Python, LightGBM, PyTorch, SHAP, Streamlit |
| 🔧 [FaultProof AI](https://github.com/betulaltunyuva/faultproof-ai) | AI & LLM | Python, LangGraph, Gemini, FastAPI, Docker, React |

Want to add a project? Just add an entry to [`public/data/projects.json`](public/data/projects.json). No code changes are needed.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **React 19** | Component-based UI |
| **TypeScript 5.9** | Static type checking |
| **Vite 7** | Dev server and production build |
| **Tailwind CSS 4** | Utility-first, responsive styling |
| **ESLint** | Code-quality checks |
| **GitHub Actions** | CI checks and deployment |
| **GitHub Pages** | Hosting |

---

## 🧩 How It Works

Project data lives in a static JSON file and flows through a small service and helper layer before reaching the UI:

```mermaid
flowchart LR
    A["public/data/projects.json"] -->|fetch| B["projectService.ts<br/>fetchProjects()"]
    B --> C["ProjectList.tsx"]
    D["ProjectFilter.tsx<br/>search · category · sort"] -->|filter state| C
    C -->|"applyFilters()"| E["projectHelpers.ts"]
    E --> F["Project cards"]
```

<details>
<summary><b>📁 Project Structure</b></summary>

```text
react-typescript-web-lab/
├── .github/workflows/
│   ├── main.yml            # CI: lint + build on Node 20/22/24
│   └── deploy.yml          # Deploy to GitHub Pages
├── public/
│   └── data/projects.json  # Project data source
├── src/
│   ├── components/
│   │   ├── forms/          # ContactForm, ProjectFilter
│   │   ├── layout/         # Header, Footer
│   │   ├── sections/       # Hero, About, Skills, ProjectList, ContactSection
│   │   └── ui/             # Alert, Button, Card, Input
│   ├── services/           # projectService.ts
│   ├── styles/             # Design tokens
│   ├── types/              # Project type definitions
│   ├── utils/              # Search, filter, and sort helpers
│   ├── App.tsx
│   └── main.tsx
├── web-images/             # README screenshots
├── CSS-DECISIONS.md
└── vite.config.ts
```

</details>

Curious about the styling choices? Breakpoints, layout decisions, and design tokens are explained in [**CSS-DECISIONS.md**](CSS-DECISIONS.md).

---

## 🚀 Getting Started

**Requirements:** Node.js 20.19 or newer

```bash
git clone https://github.com/betulaltunyuva/react-typescript-web-lab.git
cd react-typescript-web-lab
npm install
npm run dev
```

Then open the address shown in the terminal (usually `http://localhost:5173/react-typescript-web-lab/`).

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and create a production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build locally |

> [!TIP]
> The site is served under the `/react-typescript-web-lab/` base path (see `vite.config.ts`). When loading files from `public/`, prefix them with `import.meta.env.BASE_URL` so they also work on GitHub Pages.

---

## 🔄 CI/CD

```mermaid
flowchart LR
    P["Push / PR to main"] --> I["npm ci"] --> L["ESLint"] --> B["Build"]
    B -->|CI| N["✅ Node 20 · 22 · 24"]
    B -->|push to main| D["🚀 GitHub Pages"]
```

- **[CI](.github/workflows/main.yml)** runs on every push and pull request to `main`, testing on Node.js 20, 22, and 24.
- **[Deploy](.github/workflows/deploy.yml)** builds the site and publishes it to GitHub Pages after every push to `main`.

---

## 🗺️ Roadmap

- [x] Responsive layout with light and dark themes
- [x] Project search, filtering, and sorting
- [x] Automated CI and GitHub Pages deployment
- [ ] Connect the contact form to a backend service
- [ ] Add automated component tests
- [ ] Add individual project detail pages
- [ ] Add page-transition animations
- [ ] Add multilingual (TR / EN) support

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

### 👩‍💻 Betül Altunyuva

Software Engineering Student

[![GitHub](https://img.shields.io/badge/GitHub-betulaltunyuva-181717?style=for-the-badge&logo=github)](https://github.com/betulaltunyuva)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-4F46E5?style=for-the-badge&logo=googlechrome&logoColor=white)](https://betulaltunyuva.github.io/react-typescript-web-lab/)

<sub>Built with React, TypeScript, Tailwind CSS, and curiosity ✨</sub>

</div>
