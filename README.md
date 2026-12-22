<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:08001f,25:4b00ff,55:00d4ff,80:ff00c8,100:08001f&height=210&section=header&text=SAMRUDDH%20BIRAJDAR&fontSize=42&fontColor=ffffff&fontAlignY=38&animation=twinkling&desc=AI%20SYSTEMS%20ENGINEER%20%7C%20FULL%20STACK%20%7C%20AUTOMATION&descAlignY=60&descSize=15" width="100%" />

<a href="https://readme-typing-svg.demolab.com"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=2600&pause=700&color=00E5FF&center=true&vCenter=true&width=850&lines=Programmer+%7C+System+Programming+%7C+Full+Stack+%7C+Automation;Building+reliable+AI-powered+software;Deterministic+systems.+Useful+products.+Clean+engineering." alt="Typing SVG" /></a>

<p>
  <a href="https://samruddh-birajdar.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-00D4FF?style=for-the-badge&logo=vercel&logoColor=black" /></a>
  <a href="https://linkedin.com/in/samruddh-birajdar-73bbaa367"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:samruddh.birajdar24@gmail.com"><img src="https://img.shields.io/badge/Email-FF2D95?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/samruddh-birajdar"><img src="https://img.shields.io/badge/GitHub-171515?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

<img src="https://komarev.com/ghpvc/?username=samruddh-birajdar&style=for-the-badge&color=7c3aed&label=PROFILE+VIEWS" />

</div>

---

## 👨‍💻 About Me

I'm a Computer Science student and AI Product Engineer focused on building **reliable AI-powered products, backend systems, and automation workflows**.

I care about what happens beyond the happy path: validation, failure handling, concurrency, retries, idempotency, and systems that behave predictably under pressure. My approach is to keep probabilistic AI outputs separate from deterministic business rules wherever correctness matters.

- 🧠 Interested in **AI systems, backend engineering, system programming, and distributed systems**.
- 🏗️ Built and delivered a paid document-processing product for a business client.
- 💼 Currently working as an **AI Product Engineer Intern at EffCode Technologies**.
- 🧪 Enjoy testing edge cases, tracing failures, and understanding how systems work internally.
- 🎓 B.Sc. Computer Science — expected 2027.

> **Engineering principle:** Let AI assist with decisions; let explicit rules, validation, and software design protect the system.

## 🚀 Featured Projects

### 1. FilingLens — Intelligent Invoice & Document Processing

<a href="https://filling-lens.vercel.app/"><img src="https://img.shields.io/badge/LIVE%20DEMO-00D4FF?style=for-the-badge&logo=vercel&logoColor=black" /></a>
<a href="https://github.com/samruddh-birajdar/FillingLens"><img src="https://img.shields.io/badge/SOURCE-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

A paid client delivery for invoice review and document intelligence.

- Built a hybrid document-processing pipeline using Azure Document Intelligence and LLMs to extract invoice details.
- Separated AI extraction from a deterministic policy engine for spending limits and missing information.
- Added fail-closed grounding checks to compare extracted totals with source documents and flag anomalies for human review.
- Implemented multi-turn document Q&A with PostgreSQL chat history and pgvector.
- Added speech-to-text and text-to-speech capabilities.

**Stack:** FastAPI · React · PostgreSQL · pgvector · Gemini · Groq · Docker · Azure

### 2. FitGear — AI Customer Support

<a href="https://support-bot-lilac.vercel.app/"><img src="https://img.shields.io/badge/LIVE%20DEMO-00D4FF?style=for-the-badge&logo=vercel&logoColor=black" /></a>
<a href="https://github.com/samruddh-birajdar/support-bot"><img src="https://img.shields.io/badge/SOURCE-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

An AI support workflow designed with guardrails and durable background processing.

- Built a support pipeline for classification, policy retrieval, and response drafting, with human escalation on failure.
- Implemented multi-turn memory using PostgreSQL chat history.
- Added a database-persisted job queue, worker retries with exponential backoff, and startup recovery for stuck jobs.
- Made ingestion idempotent and tested concurrent duplicate requests.
- Evaluated adversarial scenarios including prompt injection, PII, and legal threats: **14/15 test score**.
- Added 13 Pytest cases covering concurrency and worker survival.

**Stack:** FastAPI · React · TypeScript · Groq · ChromaDB · PostgreSQL · Clerk · Docker · Pytest

### 3. TraceFlow — Event-Driven Automation Platform

<a href="https://automation-processing.vercel.app/"><img src="https://img.shields.io/badge/LIVE%20DEMO-00D4FF?style=for-the-badge&logo=vercel&logoColor=black" /></a>
<a href="https://github.com/samruddh-birajdar/automation-platform"><img src="https://img.shields.io/badge/SOURCE-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

A webhook-driven automation platform exploring reliable event processing.

- Implemented webhook ingestion with a PostgreSQL event ledger and Celery workers backed by Redis.
- Used Redis distributed locking (SET NX PX with Lua-based release) and idempotency keys to prevent duplicate processing.
- Integrated Stripe Checkout in test mode and Groq-powered workflow steps.
- Load-tested locally with k6 at 50 virtual users for 10 seconds; recorded all successful responses under 50 ms and zero duplicate Celery executions in that test.
- Applied Factory and State design patterns, plus retry backoff of 1s, 2s, and 4s.
- Containerized the stack with Docker Compose.

**Stack:** Python · FastAPI · Celery · Redis · PostgreSQL · React · Docker · k6

## 🏆 Achievement

### Google National Buildathon — Top 15 Finalist

**November 2026** · [runfolio.in](https://runfolio.in/)

- Selected from 30,000+ registrations and advanced through the Top 150 to the Top 15 finalist stage.
- Refactored a monolithic runner-portfolio application into modular, component-driven views with API data flows separated from presentation.
- Wrote Playwright end-to-end tests in TypeScript for user flows, responsiveness, and edge cases.

## 🧰 Technology Ecosystem

<div align="center">

### Languages
<img src="https://skillicons.dev/icons?i=python,cpp,c,java,js,ts,sql&theme=dark" />

### Frontend
<img src="https://skillicons.dev/icons?i=react,nextjs,vite,html,css,tailwind&theme=dark" />

### Backend, Data & AI
<img src="https://skillicons.dev/icons?i=fastapi,nodejs,express,postgres,mongodb,redis,sqlite&theme=dark" />
<br/>
<img src="https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square&logoColor=white" />
<img src="https://img.shields.io/badge/Ollama-111111?style=flat-square&logo=ollama&logoColor=white" />
<img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/ChromaDB-6B46C1?style=flat-square&logoColor=white" />
<img src="https://img.shields.io/badge/Azure%20Document%20Intelligence-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" />

### DevOps, Cloud & Tools
<img src="https://skillicons.dev/icons?i=docker,githubactions,linux,aws,azure,gcp,vercel,git,github,vscode&theme=dark" />
<br/>
<img src="https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white" />
<img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white" />
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" />
<img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
<img src="https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white" />
<img src="https://img.shields.io/badge/Locust-1F9D55?style=flat-square&logoColor=white" />

### Integrations & Exploration
<img src="https://img.shields.io/badge/Stripe%20(test%20mode)-635BFF?style=flat-square&logo=stripe&logoColor=white" />
<img src="https://img.shields.io/badge/Gmail%20API%20%2F%20SMTP-EA4335?style=flat-square&logo=gmail&logoColor=white" />
<img src="https://img.shields.io/badge/Razorpay-learning%20%2F%20exploring-0C2451?style=flat-square&logo=razorpay&logoColor=white" />

</div>

## ⚙️ Engineering Interests

- **AI application design:** RAG, retrieval, prompt design, LLM integration, human-in-the-loop workflows.
- **Reliability:** deterministic policy layers, fail-closed validation, idempotency, retries, and recovery.
- **Backend systems:** REST APIs, async workers, queues, caching, concurrency, and distributed locks.
- **Software design:** OOP, design patterns, modular architecture, and system design.
- **Quality:** unit and integration testing, adversarial testing, end-to-end testing, and load testing.
- **Foundations:** data structures and algorithms, C/C++, Linux, and system programming.

## 💼 Experience

**AI Product Engineer Intern — EffCode Technologies Pvt. Ltd.**  
*December 2026 – Present*

- Working on AI-native product development using Python, AI agents, and web technologies.
- Contributing to product requirement analysis and product engineering.
- Working across mobile and web product development.

**Independent Software Developer — FilingLens (Client Delivery)**  
*June 2026 – November 2026*

- Architected and delivered a paid invoice and document-processing solution for a commercial client.
- Built AI-assisted extraction with Azure Document Intelligence and LLMs, with deterministic policy checks and fail-closed validation.
- Added human review for anomalies, multi-turn document Q&A, and speech interfaces.

**Freelance Software Developer — FinTech & Document AI**  
*June 2026 – November 2026*

- Designed and delivered a document-processing solution for a business client.
- Worked across backend APIs, AI-assisted extraction, validation, and user-facing review workflows.

## 📊 GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=samruddh-birajdar&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00E5FF&icon_color=FF2D95&text_color=C9D1D9" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=samruddh-birajdar&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00E5FF&text_color=C9D1D9" />
</div>

<div align="center">
  <img width="95%" src="https://github-readme-streak-stats.herokuapp.com/?user=samruddh-birajdar&theme=tokyonight&hide_border=true&background=0D1117&ring=00E5FF&fire=FF2D95&currStreakLabel=00E5FF" />
  <img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=samruddh-birajdar&bg_color=0D1117&color=00E5FF&line=FF2D95&point=FFFFFF&area=true&hide_border=true" />
</div>

## 🎓 Education

**B.Sc. Computer Science**  
Savitribai Phule Pune University · Expected 2027  
CGPA: **8.05 / 10**

## 🤝 Let's Connect

I'm interested in collaborating on practical AI products, backend engineering, automation, and systems-focused projects.

<p align="center">
  <a href="https://samruddh-birajdar.vercel.app/">Portfolio</a> ·
  <a href="https://linkedin.com/in/samruddh-birajdar-73bbaa367">LinkedIn</a> ·
  <a href="mailto:samruddh.birajdar24@gmail.com">Email</a>
</p>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:08001f,30:4b00ff,65:00d4ff,100:ff00c8&height=110&section=footer&animation=twinkling" width="100%" />
  <sub>Built with curiosity, tested against edge cases, and improved one commit at a time.</sub>
</div>
