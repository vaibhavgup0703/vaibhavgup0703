## Vaibhav Gupta

Software engineer at **Samsung**, working in **C, C++ and C#** on **Tizen NUI**.
Outside work I build full-stack web apps and real-time voice AI, and I'm moving into **.NET, Angular and Node** roles.

---

### [Vaani](https://github.com/vaibhavgup0703/vaani): AI voice sales agent for Indian businesses
**Live demo: [vaani.ryvo.in](https://vaani.ryvo.in)**. Talk to it in your browser, no sign-up.

- Real-time speech-to-speech calls in **9 languages**: Hindi, English, Tamil, Telugu and more (Gemini Live over WebRTC)
- **Multi-tenant**: each business is one config file (facts, agent persona, fixed lines, voice)
- Tool calls during the call: knowledge lookup (RAG), price lookup, do-not-call list, hand-off to a human
- After every call: a structured summary is saved, and returning customers are remembered (PostgreSQL)
- Public demo with concurrency and per-visitor limits, deployed on Oracle Cloud (ARM, Ubuntu) behind Caddy with HTTPS
- 204 automated tests

`Python` `FastAPI` `Pipecat` `Gemini Live` `WebRTC` `PostgreSQL` `Linux` `Caddy`

### [JobTracker](https://github.com/vaibhavgup0703/job-application-tracker): full-stack job application tracker
One **Angular 19** frontend and two interchangeable backends with the same API: **ASP.NET Core (.NET 10, EF Core)** and **Node.js / Express**.
JWT auth, search, filters, pagination and a stats dashboard. A shared contract test (32 checks) passes against both backends.

`Angular` `TypeScript` `RxJS` `ASP.NET Core` `EF Core` `Node.js` `Express` `SQLite` `Docker`

### [Ryvo Drive](https://drive.ryvo.in): self-drive car rental for Delhi NCR
**Live: [drive.ryvo.in](https://drive.ryvo.in)**. Next.js + PostgreSQL, UPI QR payments, admin panel. The code is private.

Earlier projects (2022–2024): [github.com/vaibhavgup3003](https://github.com/vaibhavgup3003)

---

**Languages:** C · C++ · C# · TypeScript · Python · SQL
**Web:** Angular · ASP.NET Core · Node.js / Express · FastAPI · Next.js
**Data & infra:** PostgreSQL · SQLite · EF Core · Docker · Linux · Caddy · Oracle Cloud
**AI:** Gemini Live · OpenAI · RAG / embeddings · Pipecat voice pipelines
