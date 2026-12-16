<p align="center">
  <a href="https://jarvistran.it.com/"><img src="./assets/banner.png" width="100%" alt="Trần Anh Quang (Jarvis) — Tech Lead · Full-stack · AI agents · iOS · Hanoi, Vietnam"></a>
</p>

<p align="center">
  <a href="https://jarvistran.it.com/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/tr%E1%BA%A7n-anh-quang-696a51218/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://www.npmjs.com/package/@jarvis-studio/scheduler-react"><b>npm</b></a> &nbsp;·&nbsp;
  <a href="mailto:taquang.hskx.2000@gmail.com"><b>taquang.hskx.2000@gmail.com</b></a>
</p>

---

### About

6+ years shipping products end-to-end — from startup MVPs to systems serving real traffic.
I design full-stack architectures, build AI agents and Web3 apps, and lead teams to deliver them.

- 🏗️ **Architecture first** — microservices over gRPC / NATS, Redis caching, WebSocket streaming
- 🤖 **AI in production** — RAG, MCP tooling and agent state on Bedrock · Gemini · OpenAI
- 🛠️ **AI-assisted engineering** — building with Claude Code and Codex
- 🎨 **Frontend that feels good** — React / Next.js, plus Three.js + GLSL when the product deserves it
- 👥 **Tech Lead** — team of 6, code standards, reviews, mentoring
- 🎮 **Nights & weekends** — five native iOS apps and four indie games, shipped solo to the App Store & Google Play

---

### Tech stack

<img src="./assets/tech-stack.svg" width="100%" alt="Frontend (Expert): React, Next.js with RSC, TypeScript, Tailwind CSS, Three.js/GLSL, GSAP. Backend (Advanced): Node.js, NestJS, gRPC, NATS, Dapr, Redis, PostgreSQL, MongoDB, DynamoDB, Prisma. AI/LLM (Advanced): Claude, OpenAI, Gemini, AWS Bedrock, MCP, RAG, agent tooling and memory, Claude Code, Codex. Mobile (Advanced): Swift/SwiftUI, React Native, Capacitor. Web3 (Proficient): Solidity, ethers, wagmi, Hardhat. DevOps (Proficient): Docker, AWS, CI/CD, Sentry, Vercel. Games (Proficient): Unity C#, HTML5 Canvas, Phaser.">

---

### How I build at scale

End-to-end ownership — from client apps down to services, cache, data, infra and the AI layer.

```mermaid
flowchart LR
    C["🖥️ Client<br/>Next.js · React Native<br/>SSR / RSC"]
    G["🚪 API Gateway<br/>REST · gRPC · GraphQL<br/>JWT · rate-limit"]
    S["⚙️ Microservices<br/>NestJS · NATS · Dapr<br/>WebSocket"]
    R["⚡ Cache<br/>Redis<br/>pub/sub · queues"]
    D["🗄️ Database<br/>PostgreSQL · MongoDB<br/>DynamoDB · Prisma"]
    A["🤖 AI Layer<br/>Bedrock · Gemini · OpenAI<br/>RAG · MCP"]

    C --> G --> S
    S --> R
    S --> D
    S --> A
```

---

### Selected work

**Client & product work**

| Project | Role | What it is |
| --- | --- | --- |
| **BuddyTrading** | Fullstack | Crypto trading platform — realtime market data, NestJS microservices (gRPC / NATS / Dapr), Redis, WebSocket streaming, Hummingbot bots, Solidity contracts. |
| **Abili AI Platform** | Fullstack | Multi-LLM agent platform for a Japanese client — AWS Bedrock + Gemini, RAG search, MCP tooling, agent state on DynamoDB. |

**Products — Mac & web**

| Product | Link | What it is |
| --- | --- | --- |
| **GitLoom** | [web](https://gitloom.jarvistran.it.com/) · [download](https://github.com/Jarvis219/gitloom-site/releases/latest) | Free, native Git client for macOS — Swift + AppKit. Fast commit graph, drag-and-drop merge and rebase, line staging, undo, three-way conflict editor, AI commit messages with your own key |
| **LinguaFlow** | [web](https://linguaflow.jarvistran.it.com/) | English learning for Vietnamese speakers — CEFR A1–C2 path, four skills, spaced-repetition vocabulary, mock tests and AI feedback. Next.js, TypeScript, Supabase |

**Shipped iOS apps — native Swift / SwiftUI, designed, built & released solo** (iPhone + iPad, offline-first, no account)

| App | Site | Store | What it is |
| --- | --- | --- | --- |
| **TasteVie** — Vietnam Food Guide | [web](https://jarvis219.github.io/tastevie-site/) | [App Store](https://apps.apple.com/us/app/tastevie-vietnam-food-guide/id6823021446) | Food guide for travellers in Vietnam — 200+ dishes across all 34 provinces, "what to eat right now" by time and city, ordering phrases read aloud, MapKit food map with walking routes, food tours & a stamp passport. 9 languages, GRDB catalog that works offline |
| **Hộ Chiếu Cuộc Đời** (Life Passport) | [web](https://jarvis219.github.io/life-passport-site/) | [App Store](https://apps.apple.com/us/app/h%E1%BB%99-chi%E1%BA%BFu-cu%E1%BB%99c-%C4%91%E1%BB%9Di/id6822576091) | A passport for small real-life experiences — 74 challenges, stamp each one you do, keep a memory with photos, share designed cards. SwiftUI + GRDB, home-screen widget, ZIP backup, no GPS |
| **Trạm Ký Ức** (Memory Station) | [web](https://jarvis219.github.io/memory-station-site/) | [App Store](https://apps.apple.com/us/app/memory-station/id6822229655) | Private journal styled as an old railway station — every memory is a ticket with mood, photos and voice notes; timeline, look-back and letters to your future self. Face ID lock, on-device speech-to-text, widgets, VI/EN |
| **Ngu Meter** — Brain Twister Quiz | [web](https://jarvis219.github.io/ngu-meter-site/) | [App Store](https://apps.apple.com/us/app/ngu-meter-brain-twister-quiz/id6824421704) | Silly 10-question quiz with a "chaos score" — 5,000+ questions that ramp up to brain twisters, offline friend challenges via an 8-character code / QR (seeded rounds, base32 + checksum), daily round, 26 achievements, widget, VI/EN |
| **Merit Tap** — Wooden Fish (Gõ Mõ Tích Đức) | [web](https://jarvis219.github.io/go-mo-tich-duc-site/) | [App Store](https://apps.apple.com/us/app/merit-tap-wooden-fish/id6825687058) | Digital wooden-fish tapper — every tap is +1 merit to spend in a temple shop (fish, sounds, backgrounds, fortune packs), shake the phone to shed karma. SwiftUI, WidgetKit + Live Activity, CoreMotion, optional iCloud key-value backup, no network code, VI/EN |

**Shipped games — designed, built & released solo**

| Game | Play now | Stores | Built with |
| --- | --- | --- | --- |
| **Nezha: Defy Fate** (Na Tra: Nghịch Mệnh) | [web](https://nezhadefyfate.com/) | [App Store](https://apps.apple.com/us/app/nezha-defy-fate/id6844444262) | 2D pixel-art action platformer drawn from the Nezha myth — Unity 6 URP 2D, 20 chapters and 19 boss fights, ground & aerial combos with 7 trainable skills, data-driven enemies (11 archetypes), every zone scene generated from level JSON by editor builders, a Python pipeline that turns reference art into sprites, parallax and levels, Unity IAP (prologue + 3 chapters free, one-time unlock), offline, 6 languages |
| **Vietnam Tower** (Tháp Phố Việt) | [web](https://vietnam-tower.jarvistran.it.com/) | [App Store](https://apps.apple.com/us/app/vietnam-tower/id6786195621) | Stack-tower game covering all 63 Vietnamese provinces — Phaser + TypeScript + Vite + Capacitor, 64 unlockable themes, deterministic daily challenge, combo & power-up system, PWA, VI/EN, Vitest on the pure game logic |
| **Whack-a-Mole** | [web](https://whack-a-mole.jarvistran.it.com/) | [App Store](https://apps.apple.com/app/6779471870) · [Google Play](https://play.google.com/store/apps/details?id=com.jarvis2192.studio.vn.whackamole) | Ad-free mobile arcade — 600 levels in Unity, plus a Next.js landing & privacy site |
| **Glimmerling** | [web](https://glimmerling.jarvistran.it.com/) | [App Store](https://apps.apple.com/us/app/glimmerling/id6788989829) | Unity 2D lantern-maze game for kids: engine-free C# core (seeded generation, BFS placement, Bresenham line-of-sight) covered by NUnit tests, procedurally generated royalty-free audio, SSR/SSG marketing site |

**Open source & live demos**

| Repo | Live | Stack |
| --- | --- | --- |
| [react-scheduler](https://github.com/Jarvis219/react-scheduler) | [npm](https://www.npmjs.com/package/@jarvis-studio/scheduler-react) | Headless React scheduling library — calendar, resource, timeline & Gantt views |
| [personal-dashboard](https://github.com/Jarvis219/personal-dashboard) | [demo](https://dashboard.jarvistran.it.com) | 10 drag-and-drop widgets, weather-reactive backgrounds, PWA, Supabase realtime sync |
| [3D-workspace-configurator](https://github.com/Jarvis219/3D-workspace-configurator) | [demo](https://workspace-3d.jarvistran.it.com) | Desk configurator — R3F, 78 procedural furniture items, PBR, undo/redo, no external GLBs |
| [retro-synthwave-endless-runner](https://github.com/Jarvis219/retro-synthwave-endless-runner) | [demo](https://neon-drive.jarvistran.it.com) | 3D endless runner — Three.js, 8 power-ups, procedural Web Audio synthwave soundtrack |
| [solar-system-3d](https://github.com/Jarvis219/solar-system-3d) | [demo](https://solar-system.jarvistran.it.com) | Interactive solar-system explorer in Three.js |
| [Game-Sky-Guardian](https://github.com/Jarvis219/Game-Sky-Guardian) | [demo](https://sky-guardian.jarvistran.it.com) | HTML5 Canvas space shooter — React 19 + Vite |
| [Destiny](https://github.com/Jarvis219/Destiny) | [demo](https://destiny.jarvistran.it.com) | Vietnamese astrology (Tử Vi) — 100% client-side calculation, no backend |

**Interactive labs** — live, source private

| Lab | Live | What it is |
| --- | --- | --- |
| **Four Seasons** | [four-seasons.jarvistran.it.com](https://four-seasons.jarvistran.it.com) | Interactive 3D fairy-tale island flowing through spring → winter — cherry blossoms, fireflies, falling leaves and snow, with day/night and weather. Three.js |
| **Crypto Data Space** | [crypto-space.jarvistran.it.com](https://crypto-space.jarvistran.it.com) | The crypto market as a sci-fi 3D universe — planets orbit, glow and react to price movement. Vite + React Three Fiber + Web Audio |
| **MetaMask Social Login** | [metamask-social.jarvistran.it.com](https://metamask-social.jarvistran.it.com) | Wallet onboarding without seed phrases — social sign-in + password, Web3 UX experiment |

**Currently building** (private repos — happy to walk through the code or architecture on request)

- **LinguaFlow for iOS** — the native app alongside the [web version](https://linguaflow.jarvistran.it.com/). Swift / SwiftUI, Supabase (Postgres, Auth, Edge Functions, Realtime), SwiftData offline cache, AVFoundation + Speech for shadowing. BYOK AI: users bring their own Gemini / Claude / OpenAI key, stored in Keychain.
- **story-video** — local-first storytelling video pipeline: topic → LLM script → human review → voice → rendered video, scene as the unit of everything.

---

### Experience

| | |
| --- | --- |
| **2023 — Present** | **Team Lead & Tech Lead** · Kiaisoft — fullstack architecture, team leadership, mentoring, AI / LLM |
| **2022** | **Frontend Developer** · Icetea Labs — Next.js, Web3, standardized & unit-tested code |
| **2020 — 2022** | **Frontend Developer** · Teneocto Technology — React, Angular, TypeScript |

---

<p align="center">
  Open to freelance, consulting and Tech Lead / AI roles — usually replies within 24h.<br>
  <a href="mailto:taquang.hskx.2000@gmail.com">taquang.hskx.2000@gmail.com</a> ·
  <a href="https://jarvistran.it.com/">jarvistran.it.com</a>
</p>
