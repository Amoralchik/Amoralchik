<div align="center">

# Vitalii Piven

**Full-stack developer · I ship things people actually use.**

Belgium · remote-friendly · CET/CEST · 🟢 **Open to work**

[![Website](https://img.shields.io/badge/website-amochi.dev-141e24?style=for-the-badge&logo=googlechrome&logoColor=white)](https://amochi.dev)
[![Portfolio](https://img.shields.io/badge/portfolio-CV-141e24?style=for-the-badge&logo=gnubash&logoColor=white)](https://portfolio.amochi.dev)
[![Rem](https://img.shields.io/badge/Rem-Discord_bot-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://rem.amochi.dev)
[![Upwork](https://img.shields.io/badge/Upwork-hire_me-14a800?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/vitaliip17)

</div>

---

## About me

I build the whole thing, front to back, from an empty folder to a store listing, a live site or a bot running on real servers. Then I keep polishing until it squeaks.

Lately that means Discord bots with a dashboard, self-hosted AI agents, and browser extensions that fix what browsers got wrong.

| | |
|---|---|
| **5 years** | shipping web software |
| **9 merged PRs** | upstream at Expensify, Zen Browser, Rosé Pine and Orca |
| **1.1k+ commits** | on Rem, built and run solo |
| **2 stores** | Chrome Web Store and Firefox Add-ons |

- 🧠 **AI:** I build with it (Gemini, OpenAI-compatible providers, Ollama), and agents are my daily pair programmer
- 🎨 **Taste:** dark, quiet, premium interfaces, one typeface done right, keyboard first
- 🗣️ **Languages:** Ukrainian (native), English (B1), Dutch (A1). My products ship in EN, UK and RU
- 🐧 **Daily driver:** Windows + WSL, btw

---

## 🔨 Building right now

### 🤖 [Rem](https://rem.amochi.dev): your Discord server, counted and heard

My biggest project: a Discord bot with its own live dashboard, built and run solo.

- **Counts:** messages, voice time, games and music per channel and member, with levels, streaks and leaderboards
- **Answers:** `/ask` AI chat grounded in an admin-written knowledge base and recent chat, in each member's language
- **Reminds:** natural-language reminders, reaction digests and weekly DM summaries
- **Privacy by default:** stores counters, not conversations; one-command opt-out (`/stats privacy`); scheduled cleanup and `/forget`

`TypeScript` `discord.js` `Gemini` `PostgreSQL` · **[Add Rem to your server →](https://rem.amochi.dev)** (free, every feature included)

### 🐦 [Wren](https://github.com/Amoralchik/wren): a tiny personal agent for one server and one person

Message her on Telegram or in the terminal; she works in the background and reports back.

- **Investigates:** long tasks that end in a written report and survive restarts
- **Watches:** scheduled checks that stay silent until something changes
- **Asks first:** nothing is remembered or changed until you approve it

One Rust binary, one SQLite file, no open ports. Early days, developed in the open.

`Rust` `SQLite` `Telegram` `OpenAI-compatible APIs`

### ⌨️ [Endless Write](https://github.com/Amoralchik/endless-write): phone-style typing help for Windows

Word suggestions and typo fixes in any text box, including apps where the Windows ones don't work, such as Discord.

- **Offline:** suggestions and fixes run on your PC; AI rewriting is optional
- **Fixes whole messages:** one shortcut checks typos, mixed-up words and missing commas before you send
- **Knows your layout:** typed `ghbdtn`? It offers *привет* and switches the keyboard for you

`C#` `Windows` · **[Download →](https://github.com/Amoralchik/endless-write/releases/latest)**

### 🎬 [Fake Fullscreen](https://github.com/Amoralchik/fake-fullscreen): theater mode that fills just the tab

Put any HTML5 video in a borderless view inside its own tab. Built for split-view browsing: one pane is the video, the others stay yours.

- **Works widely:** YouTube, Vimeo, direct video files, embedded players and Shadow DOM
- **Keeps the controls:** the player's own seek bar, volume and settings still work

`JavaScript` `WebExtensions` `MV3` · **[Try the demo](https://theater.amochi.dev/#demo)** · [Chrome](https://chromewebstore.google.com/detail/fake-fullscreen-%E2%80%93-theater/mbnoeaojecgjfpkgmkbnekfgkohiapbi) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/fake-fullscreen-theater-mode/)

---

## 🚢 Shipped

| Project | What it is | Stack | Links |
|---|---|---|---|
| 🌄 [**Home**](https://github.com/Amoralchik/homepage) | Pixel-art new tab page: a sky that follows your clock, live weather and a keyboard-first omnibox | Vanilla JS · Canvas · zero deps | [Live demo](https://amoralchik.github.io/homepage/) |
| 💰 [**BuildShop**](https://github.com/Amoralchik/poe-build-shop) | Path of Exile toolkit: paste a PoB build and get the bill, plus live market prices and farming and crafting guides | Vanilla JS · GitHub Actions | [Open it](https://amoralchik.github.io/poe-build-shop/) |
| 🇳🇱 [**Dutch Lab**](https://github.com/Amoralchik/dutch-learning-lab) | Dutch A1–A2 practice: eleven games, honest scoring and spaced repetition. No account, works offline | React · TypeScript | [About](https://amochi.dev/dutch-lab/) |
| 🧱 [**AMO/UI**](https://github.com/Amoralchik/amo-ui) | React UI library: huge condensed type, tiny mono metadata, one loud accent. Zero runtime dependencies | React · TypeScript · CSS | [Releases](https://github.com/Amoralchik/amo-ui/releases) |
| 🔫 [**PUNKGUN**](https://github.com/Amoralchik/punkgun) | Fast, lethal top-down cyberpunk contract shooter for the browser. Every texture and sound is procedural | TypeScript · Three.js | [About](https://amochi.dev/punkgun/) |
| 📌 [**Split View Pin**](https://github.com/Amoralchik/zen-split-view-pin) | Zen Browser mod: pin a split-view panel so it stays visible while you switch tabs | JS · Sine / fx-autoconfig | [About](https://amochi.dev/split-view-pin/) |
| 🧰 [**amo-dsh-plugins**](https://github.com/Amoralchik/amo-dsh-plugins) | My own tools, bolted onto an AI coding harness | TypeScript | |

<details>
<summary><b>🗄️ From the archive</b>: the smaller projects that taught me how</summary>

<br>

| Project | Description | Stack |
|---|---|---|
| 🧵 [threads](https://github.com/Amoralchik/threads) | Forum with a full PHP backend | Laravel · Blade · Vue · Docker |
| 💬 [4kchat](https://github.com/Amoralchik/4kchat) | Real-time chat | TypeScript · Docker |
| 🔗 [Shortener](https://github.com/Amoralchik/Shortener) | URL shortener with accounts | TypeScript · Docker |
| 🗂️ [nodrive](https://github.com/Amoralchik/nodrive) | File-storage web app | TypeScript · Docker |
| 🧩 [15puzzle](https://github.com/Amoralchik/15puzzle) | The sliding puzzle, with a modern toolchain | Vue 3 · TypeScript · Vite |
| 🎮 [ClickerJS](https://github.com/Amoralchik/ClickerJS) | A clicker game, grown one version at a time ([play it](https://amoralchik.github.io/ClickerJS/)) | Vanilla JS |
| 🦀 [rust-playground](https://github.com/Amoralchik/rust-playground) | Where I learn Rust the hard way | Rust |

</details>

---

## ✅ Open source that actually merged

9 pull requests reviewed, accepted and shipped by other teams.

| Project | Pull request |
|---|---|
| **Orca** | [#47180](https://github.com/stablyai/orca/pull/47180): show Mistral Vibe monthly budget in the status bar and accounts |
| **Expensify/App** | [#56602](https://github.com/Expensify/App/pull/56602): clickable emoji for expense task |
| **Expensify/App** | [#55222](https://github.com/Expensify/App/pull/55222): clickable custom emoji support for onboarding task |
| **Expensify/App** | [#36477](https://github.com/Expensify/App/pull/36477): fix infinite skeleton loading when a member is removed from a workspace |
| **Expensify/expensify-common** | [#744](https://github.com/Expensify/expensify-common/pull/744): fix newline insertion logic in text processing |
| **Zen Browser** | [#582](https://github.com/zen-browser/www/pull/582): fix Hero component text |
| **Zen Browser** | [#452](https://github.com/zen-browser/www/pull/452): update download button text to reflect beta availability |
| **Rosé Pine** | [#16](https://github.com/rose-pine/starship/pull/16), [#15](https://github.com/rose-pine/starship/pull/15): Starship theme spacing fixes |

---

## 🛠️ Stack

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,rust,php,cs,python,ruby&theme=dark" alt="Languages: TypeScript, JavaScript, Rust, PHP, C#, Python, Ruby" /><br/>
  <img src="https://skillicons.dev/icons?i=react,vue,nextjs,vite,threejs&theme=dark" alt="Frontend: React, Vue, Next.js, Vite, Three.js" /><br/>
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,laravel,rails&theme=dark" alt="Backend: Node.js, NestJS, Express, Laravel, Rails" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,sqlite,prisma,docker,git,linux&theme=dark" alt="Data and tooling: PostgreSQL, MySQL, MongoDB, SQLite, Prisma, Docker, Git, Linux" />
</p>

| Area | Tools |
|---|---|
| **Languages** | TypeScript everywhere · JavaScript · Rust · PHP · C# · Python · Ruby |
| **Frontend** | React · Vue 3 · Next.js · Vite · Blade · Three.js |
| **Backend** | Node.js (NestJS, Express, Hono) · Rails · Laravel |
| **Data** | PostgreSQL · MySQL · MongoDB · SQLite · Prisma |
| **AI** | Gemini · OpenAI-compatible APIs · Ollama |
| **Tooling** | Docker · Coolify · Git · WSL · browser extension APIs (MV3) |

---

## 📫 Get in touch

- 🌐 Website: **[amochi.dev](https://amochi.dev)**
- 📄 Portfolio and CV: **[portfolio.amochi.dev](https://portfolio.amochi.dev)** (press `Ctrl K` to use it like a terminal)
- 💼 Hire me: [Upwork](https://www.upwork.com/freelancers/vitaliip17) · [vitaliipivenwork@gmail.com](mailto:vitaliipivenwork@gmail.com)
- 🐛 Found a bug in one of my projects? Open an issue in its repo

<div align="center">
<br>
<sub>Off the clock: cycling 🚲, city design 🏙️, fashion 👟, music 🎧, and Path of Exile and THE FINALS 🎮</sub>
</div>
