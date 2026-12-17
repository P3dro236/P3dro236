<p align="right">
  <a href="./README.md">PT-BR</a> · <strong>EN</strong>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-en-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-en-light.svg" />
  <img src="./assets/header-en-light.svg" alt="Pedro Henrique Gonçalves — Junior front-end developer in Uberaba, MG, Brazil (p3dro236.dev)" width="100%" />
</picture>

I am a junior front-end developer based in Uberaba, MG, Brazil. I study Systems Analysis and Development (ADS) at Uniube (2nd semester) and work as an IT Support / Help Desk Apprentice. Across my projects, I build with React, Tailwind CSS, Node.js, and PostgreSQL.

<p>
  <a href="https://p3dro236.dev">
    <img src="https://img.shields.io/badge/Portfolio-p3dro236.dev-d96b43?style=flat-square&amp;labelColor=0e0f0e" alt="Pedro Henrique Gonçalves Portfolio — p3dro236.dev" />
  </a>
  <a href="https://linkedin.com/in/pedrogoncalves-dev">
    <img src="https://img.shields.io/badge/LinkedIn-pedrogoncalves--dev-161816?style=flat-square&amp;labelColor=0e0f0e" alt="Pedro Henrique Gonçalves on LinkedIn" />
  </a>
  <a href="mailto:pedrohq236@gmail.com">
    <img src="https://img.shields.io/badge/Email-pedrohq236%40gmail.com-161816?style=flat-square&amp;labelColor=0e0f0e" alt="Email pedrohq236@gmail.com" />
  </a>
  <a href="https://github.com/P3dro236/portfolio">
    <img src="https://img.shields.io/badge/Portfolio%20Repo-GitHub-161816?style=flat-square&amp;labelColor=0e0f0e" alt="Portfolio repository on GitHub" />
  </a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/section-about-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/section-about-light.svg" />
  <img src="./assets/section-about-light.svg" alt="01 · About — I work in IT support and build for the web." width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/about-pillars-en-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/about-pillars-en-light.svg" />
  <img src="./assets/about-pillars-en-light.svg" alt="Three core engineering pillars: 01 Day-to-day problems (Bloco de Notas Vivo), 02 Accessibility and tests, 03 AI with process" width="100%" />
</picture>

My routine combines handling IT support tickets, assembling and maintaining desktop hardware, configuring Windows environments, and providing basic network support at Uniube with building web applications and internal tools.

- **Education:** Associate Degree in Systems Analysis and Development (ADS) at Uniube (`02/2026 – expected 06/2028`, 2nd semester, in-person evening classes).
- **Current role:** IT Support / Help Desk Apprentice at Uniube (`10/2026 – present`).
- **Previous experience (Vivo CenterCell):** I built the *Bloco de Notas Vivo* Electron desktop app to validate customer and device data before SAP entry, adopted by around 5 coworkers and kept in daily use after I left.
- **How I build:** I pay attention to keyboard navigation, contrast, and `prefers-reduced-motion`, validate deliveries with unit and E2E tests, and work with AI agents separated by role (planning, implementation, and review), documenting decisions in Markdown.
- **Languages:** Portuguese (native) · English (C1 / technical reading and conversation).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/section-projects-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/section-projects-light.svg" />
  <img src="./assets/section-projects-light.svg" alt="02 · Projects — 4 real projects in official portfolio order" width="100%" />
</picture>

<a href="https://p3dro236.dev/#projetos">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/projects-overview-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/projects-overview-en-light.svg" />
    <img src="./assets/projects-overview-en-light.svg" alt="Visual overview of 4 real projects: 01 Tonebase, 02 Paula Miotto, 03 Bloco de Notas Vivo, 04 Chatbot de Tarefas" width="100%" />
  </picture>
</a>

### `01` Tonebase (MG Control) · *Live since 12/2026*

Web and desktop platform for controlling and managing the NUX MG-300 guitar multi-effects unit. I structured the monorepo, ran tests on the physical hardware, configured the Linux VPS over SSH, implemented TOTP authentication, and separated the restricted admin panel from the public area in a controlled staging and production workflow.

`Monorepo` · `Linux VPS / SSH` · `TOTP` · `MIDI Hardware` · `Agentic AI`

**Links:** [Live site (`tonebase.tech`)](https://tonebase.tech) · *Private code / internal use*

### `02` Paula Miotto Portfolio · *In production · Vercel*

Responsive editorial portfolio built for a real fashion client using React 19, Vite, and Tailwind CSS v4. I implemented reusable components, a `focus trap`, `prefers-reduced-motion` support, and validation with 138 E2E tests via Chrome DevTools (CDP).

`React 19` · `Vite` · `Tailwind CSS v4` · `Accessibility` · `E2E (CDP)`

**Links:** [Live site (`Vercel`)](https://paulamiotto.vercel.app/) · [Repository (`P3dro236/PaulaM_Portifolio`)](https://github.com/P3dro236/PaulaM_Portifolio)

### `03` Bloco de Notas Vivo · *Electron desktop app · ~5 coworkers*

Electron desktop application created during store operations to validate Brazilian tax IDs (CPF), postal codes (CEP), IMEI, ICCID, and EID before SAP entry, integrated with the ViaCEP API. Adopted by around 5 coworkers at Vivo (CenterCell) and kept in use after I left. The public demo in my portfolio runs in the browser using **100% fictional data** (no real customer data or SAP screens).

`Electron` · `JavaScript` · `HTML5 / CSS3` · `Bootstrap 5` · `jQuery` · `ViaCEP`

**Links:** [Interactive portfolio demo (fictional data)](https://p3dro236.dev/#projetos) · *Private code / internal use*

### `04` Chatbot de Tarefas · *Local environment · Interactive portfolio demo*

WhatsApp chatbot and REST API built independently in Node.js (ESM), Express v5, Zod validation, Google Gemini API (Structured Outputs and automatic model fallback), and PostgreSQL (parameterized queries, transactions, `NOT NULL` constraints, and 5 suites in `node --test`) to organize university coursework in a local environment. My portfolio includes a local interactive demo (without real Gemini API calls) reproducing routing, multi-turn memory, and the backend flow.

`Node.js (ESM)` · `Express v5` · `PostgreSQL` · `Zod` · `Gemini API` · `WhatsApp`

**Links:** [Repository (`P3dro236/ChatBot-Tarefas`)](https://github.com/P3dro236/ChatBot-Tarefas) · [Portfolio demo](https://p3dro236.dev/#projetos)

> **About the portfolio (`p3dro236.dev`):** built with React 19, TypeScript, Vite 7, and Tailwind CSS v4 ([source code](https://github.com/P3dro236/portfolio)). Includes an interactive multi-agent workflow demo (*Atelier Kova*) executed as a **pre-programmed, deterministic local simulation with no real AI calls**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/section-stack-en-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/section-stack-en-light.svg" />
  <img src="./assets/section-stack-en-light.svg" alt="03 · What I use — Each technology tied to real context." width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/domains-strip-en-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/domains-strip-en-light.svg" />
  <img src="./assets/domains-strip-en-light.svg" alt="Visual matrix of 7 technical domains: Frontend, Backend, Database, Infrastructure, DevOps, Automation, and Artificial Intelligence" width="100%" />
</picture>

| Domain | Technologies and real context |
| :--- | :--- |
| `01` **Frontend** | `React 19`, `Vite`, `JavaScript (ES6+)`, `HTML5 / CSS3`, `Tailwind CSS v4`, `Bootstrap 5`, `TypeScript` *(learning)* — Production portfolios (`p3dro236.dev` and Paula Miotto), Electron desktop app (*Bloco de Notas Vivo*), and responsive interfaces focused on keyboard access and contrast. |
| `02` **Backend** | `Node.js (ESM)`, `Express v5`, `Zod`, `REST APIs`, `ViaCEP` — Local *Chatbot de Tarefas* with responsibility-based REST routes, explicit input validation, and postal code lookup in *Bloco de Notas Vivo*. |
| `03` **Database** | `PostgreSQL`, `Parameterized queries` — Relational modeling, CRUD operations, transactions, `NOT NULL` constraints, and SQL injection prevention in *Chatbot de Tarefas*. |
| `04` **Infrastructure** | `Linux VPS & SSH`, `Help Desk / Windows & Networking`, `Docker & Docker Compose` *(learning)* — Server and environment setup for *Tonebase (MG Control)*; IT ticket support, preventive hardware maintenance, Windows setup, and basic switch support at Uniube. |
| `05` **DevOps** | `Git & GitHub`, `GitHub Actions`, `GitHub Pages`, `Vercel`, `Staging & Production with TOTP` — CI/CD for `p3dro236.dev` on GitHub Pages, continuous deployment of Paula Miotto's portfolio on Vercel, and controlled release flow with a restricted admin portal on *Tonebase*. |
| `06` **Automation** | `Chrome DevTools (CDP) E2E`, `Vitest`, `Testing Library`, `node --test`, `curl` — 138 E2E tests on Paula Miotto's portfolio, unit/accessibility tests on `p3dro236.dev`, and 5 API test suites on *Chatbot de Tarefas*. |
| `07` **Artificial Intelligence** | `Agentic AI (Antigravity & Claude)`, `Google Gemini API` — Role-separated agents (planning, implementation, and review) with decisions documented in Markdown; Structured Outputs and model fallback in *Chatbot de Tarefas*. |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/section-contact-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/section-contact-light.svg" />
  <img src="./assets/section-contact-light.svg" alt="04 · Contact — Open to internship or junior front-end roles." width="100%" />
</picture>

<a href="https://p3dro236.dev/#contato">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/contact-card-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/contact-card-en-light.svg" />
    <img src="./assets/contact-card-en-light.svg" alt="Let's talk? — Open to internship or junior opportunities in front-end and web development." width="100%" />
  </picture>
</a>

- **Portfolio:** [p3dro236.dev](https://p3dro236.dev)
- **Email:** [pedrohq236@gmail.com](mailto:pedrohq236@gmail.com)
- **LinkedIn:** [linkedin.com/in/pedrogoncalves-dev](https://linkedin.com/in/pedrogoncalves-dev)
- **Portfolio source code:** [github.com/P3dro236/portfolio](https://github.com/P3dro236/portfolio)

<p align="center"><sub>Pedro Henrique Gonçalves · Uberaba, MG, Brazil · p3dro236.dev</sub></p>
