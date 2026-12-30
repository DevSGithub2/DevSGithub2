<h1 align="center">Dev Sagar</h1>

<p align="center">
  <b>Full-Stack Developer &nbsp;|&nbsp; MERN Stack &nbsp;|&nbsp; AI-Assisted Development</b><br/>
  B.Tech CSE (2026), Chandigarh University &nbsp;·&nbsp; Mumbai, India
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/dev-sagar-3913871a1/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:devsagar746@gmail.com"><img src="https://img.shields.io/badge/Email-334155?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/DevSGithub2"><img src="https://img.shields.io/badge/GitHub-334155?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

---

## About

Full-stack developer focused on building production-style web applications with the **MERN stack** (MongoDB, Express.js, React, Node.js), plus Next.js and TypeScript. I ship working products with REST APIs, authentication, LLM integration and automated testing, and I use agentic AI tools such as **Claude Code** and **OpenAI Codex** to write, debug and iterate faster.

- Building full-stack web apps and AI-integrated developer tooling
- Focused on Next.js, TypeScript, Node.js, Python backend services and AI APIs
- Exploring distributed systems, real-time data streaming and autonomous agents
- Currently deepening my knowledge of LLM tooling and agentic workflows
- Ask me about Next.js, React, Node.js, Python and API architecture

---

## Core Stack

<p>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/Express.js-334155?style=flat-square&logo=express&logoColor=white" alt="Express.js"/>
  <img src="https://img.shields.io/badge/React-0F172A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
</p>

| Area | Technologies |
| :--- | :--- |
| **Languages** | JavaScript (ES6+), TypeScript, Python, Java, SQL, HTML5, CSS3 |
| **Frontend** | React.js, Next.js, Tailwind CSS, shadcn/ui, Responsive Design, WebAssembly, Technical SEO |
| **Backend** | Node.js, Express.js, REST APIs, Flask, Authentication (OAuth, Clerk, Better Auth), Zod |
| **Databases** | MongoDB, PostgreSQL (Supabase), Redis |
| **Testing and DevOps** | Vitest, Playwright, Postman, Git, GitHub, Vercel, Heroku, Render |
| **Tools** | VS Code, GitHub Copilot |

---

## AI-Assisted Development

I treat AI as an engineering accelerator, not a substitute for understanding the code. My workflow:

| Capability | Tools and practices |
| :--- | :--- |
| **Agentic coding** | Claude Code, OpenAI Codex for scaffolding, refactoring and debugging |
| **LLM integration** | Groq APIs in shipped products (conflict explanations in Smart Roster, text tools in Convertza) |
| **Tooling and protocols** | MCP (Model Context Protocol), prompt engineering |
| **Quality control** | Unit tests (Vitest), end-to-end tests (Playwright) and Zod input validation around AI-assisted code |

---

## Featured Projects

### [Smart Roster](https://github.com/DevSGithub2/smart-roster) - Roster Management System
Full-stack monthly shift scheduler built in Next.js, TypeScript and Supabase for Datastraw's internship assessment, planning shifts for 32 staff across 20 brands.

- Rule-based scheduling engine that generates a month's roster in about 20 ms and flags 9 conflict types
- 5 roster views (company, pod, brand, process, employee) with daily coverage checks and CSV export
- Groq AI assistant that explains each conflict and suggests a fix, with caching and rate limits
- 235 Vitest unit tests and 42 Playwright end-to-end tests; all server inputs validated with Zod

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white"/> <img src="https://img.shields.io/badge/Groq-334155?style=flat-square"/> <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white"/> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white"/>

### [CS2Biodata](https://github.com/DevSGithub2/CS2Biodata) - CS2 Player Stats Platform
**Live site: [cs2biotdata.me](https://www.cs2biotdata.me)**

A free Counter-Strike 2 player lookup. Paste a SteamID64, vanity name or Steam profile link and see the player's Steam profile, ban status, Premier rating, FACEIT stats, inventory and friends on one page.

- Next.js 16 (App Router) and TypeScript dashboard; any SteamID64, vanity name or profile URL is resolved on the server
- Node.js REST APIs that merge Steam, FACEIT Data API v4 and Valve's Game Coordinator, with Premier rating read by a background Steam bot running as a Heroku worker
- VAC and game-ban checks for the player and their friends, inventory with rarity filters and Steam Market price estimates, and side-by-side player comparison with shareable links
- Steam OpenID sign-in, with user and match data stored in MongoDB Atlas
- API keys stay server-side; results cached in MongoDB for 5 minutes, per-IP rate limits, Zod input validation, Vitest unit tests and Sentry monitoring
- Responsive Tailwind CSS interface tested at 360, 768 and 1280 px, with keyboard focus styles and an accessible modal

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white"/> <img src="https://img.shields.io/badge/React-0F172A?style=flat-square&logo=react&logoColor=61DAFB"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white"/> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white"/> <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/> <img src="https://img.shields.io/badge/Heroku-430098?style=flat-square&logo=heroku&logoColor=white"/>

### [Convertza](https://convertza.tech) - Private File Conversion Toolkit
Privacy-first toolkit of 30+ PDF, image, video, audio and text tools that run in the browser with WebAssembly, so files never leave the device. [Source](https://github.com/DevSGithub2/Convertza)

- Merge, split, compress and convert workflows for 5 file types using HTML5 Canvas and the Web Audio API
- Tesseract.js OCR and 3 AI text tools (summarizer, paraphraser, grammar checker) via the Groq API

---

## Other Projects

| Project | Description |
| :--- | :--- |
| [DevPulse.AI](https://github.com/DevSGithub2/devpulse-ai) | AI-driven code vulnerability scanner, explanation engine and optimization assistant (Next.js, TypeScript, Clerk, AI APIs) |
| [PrepMind AI](https://github.com/DevSGithub2/Prepmind-Interview-AI) | Automated technical assessment platform for role-specific interview environments (Node.js, JavaScript, Tailwind CSS) |
| [Binance Signal Bot](https://github.com/DevSGithub2/eth-signal-bot) | Real-time candlestick analysis with automated trading signal notifications (Python, APIs, automation) |

---

## GitHub Activity

<p align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api?username=DevSGithub2&show_icons=true&theme=transparent&hide_border=true&title_color=0A66C2&icon_color=0A66C2&text_color=8b949e&count_private=true" alt="GitHub Stats" width="48%"/>
  <img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=DevSGithub2&layout=compact&theme=transparent&hide_border=true&title_color=0A66C2&text_color=8b949e" alt="Top Languages" width="48%"/>
</p>

---

## Contact

Open to internships and full-time roles.

- Email: [devsagar746@gmail.com](mailto:devsagar746@gmail.com)
- University email: [22bcs50145@cuchd.in](mailto:22bcs50145@cuchd.in)
- LinkedIn: [dev-sagar-3913871a1](https://www.linkedin.com/in/dev-sagar-3913871a1/)
- Location: Mumbai, India
