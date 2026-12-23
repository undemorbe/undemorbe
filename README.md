<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Boris Stankov, Flutter developer: mobile and frontend">
</picture>

<p align="center">
  <a href="https://undemorbe.github.io/Portfolio/"><img src="https://img.shields.io/badge/Portfolio-0175C2?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://t.me/undemorbe"><img src="https://img.shields.io/badge/Telegram-@undemorbe-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://www.linkedin.com/in/stankov-boris"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:stankovb08@gmail.com"><img src="https://img.shields.io/badge/stankovb08@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://undemorbe.github.io/Portfolio/resume/Boris-Stankov-Flutter-EN.pdf"><img src="https://img.shields.io/badge/Resume-PDF-555?style=flat-square" alt="Resume"></a>
</p>

Flutter developer from Saint Petersburg, co-CEO of the IT studio [Milo Visual Lab](https://undemorbe.github.io/milostudio/), studying Mobile & Network Technologies at ITMO.
Since 2023 I've shipped seven commercial products in delivery, beauty, culture, medtech, services and AI, mostly on mobile and more and more on the web.
I think about architecture before the first screen and keep profiling until the app opens fast and scrolls without jank.

<table>
<tr>
<td width="33%" valign="top">

**📱 Mobile**

Flutter for iOS and Android, from the first commit to the store build. Clean Architecture with feature modules, BLoC or MobX depending on the job, offline cache, realtime sync, push, deep links, home widgets, Live Activity. Native code in Kotlin and Swift when plugins fall short.

</td>
<td width="33%" valign="top">

**🖥 Frontend**

Flutter Web inside Telegram Mini Apps, Vue 3 + TypeScript for sites and landing pages, Three.js when a page needs depth. I build interfaces as small design systems: tokens, light and dark themes, motion that explains state, responsive layout down to 360 px.

</td>
<td width="33%" valign="top">

**🚀 Shipping it**

The app is done when it runs in production. Node and Python services, MySQL, Redis and SQLite, Docker, nginx, Cloudflare, VPS hosting, CI/CD, payments, analytics and admin panels. I'd rather own the deploy than hand it over.

</td>
</tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats-light.svg" width="100%" alt="7 commercial products since 2023 · 590 tests in Q-Story and Neiro Peiro · −50% launch time · +40% crash-free sessions">
</picture>

## Experience

| When | Where | What I did |
|:--|:--|:--|
| **Dec&nbsp;2026&nbsp;-<br>now** | [Milo Visual Lab](https://undemorbe.github.io/milostudio/) · IT studio, startup | Co-CEO. We redesign websites, build new ones from scratch and make apps in Swift, Kotlin and Flutter. The studio's site is all mine: two styles, six languages, 3D from my own GLSL path tracer, briefs through a Cloudflare Worker into Telegram topics. |
| **Aug&nbsp;2026&nbsp;-<br>now** | Freelance · web | Turnkey sites, working with clients directly. Moved [dirigible.community](https://dirigible.community) off Craftum onto my own Python generator; audited annasilni.com on Tilda, made 9 pages responsive at 8 widths and added an English version; built landing pages with Three.js. |
| **Aug&nbsp;-<br>Nov&nbsp;2026** | [Neiro Peiro](https://t.me/neiro_peiro_ai) · AI, Telegram | A Telegram Mini App for an existing AI bot, all mine from client to deploy. Flutter Web on WebAssembly with chats and a generation studio, a Python bridge over the bot's code (17 neural networks, prices and payments by its rules), a Node server and a web admin with roles. **Cold start 45% lighter** (5.3 → 2.9 MB), about 250 tests. |
| **Jan&nbsp;-<br>May&nbsp;2026** | CSiGN · culture | [Q-Story](https://github.com/undemorbe/Q-Story): the only mobile developer, client designed from scratch and taken to v1.0. Replaced the app's own backend with 6 open databases: parallel requests, caching, duplicate merging. Map, background route tracking, geofence check-in. **−30% cold start**, about 340 tests. |
| **Dec&nbsp;2025&nbsp;-<br>May&nbsp;2026** | Xouston · medtech | Cognitive-training app for elderly users. Moved games from WebView to native Flutter, built deferred startup (**−50% launch time**) and caching (**up to +30% performance**), refactored legacy code without stopping the product, reviewed teammates' code. |
| **Nov&nbsp;2024&nbsp;-<br>Nov&nbsp;2025** | [KORST](https://github.com/akornew1774/KORST-project) · service marketplace | Project manager and mobile developer. Ran the backlog, sprints and releases, turned the founders' ideas into requirements, agreed API contracts, and wrote the Flutter client: catalogue, profiles, requests, chat, push. |
| **May&nbsp;-<br>Oct&nbsp;2024** | Arys · beauty | Built a [barbershop booking app](https://github.com/undemorbe/barber_booker) on my own: client, barber and admin roles with permissions on the client and in Firestore rules, realtime calendar, **20%+ fewer database reads**. |
| **Oct&nbsp;2023&nbsp;-<br>Mar&nbsp;2024** | FOODY · delivery | Search with debounce that drops stale responses, 10 screens from Figma, critical bug fixes: **crash-free sessions up 40%**. |
| **Jun&nbsp;-<br>Sep&nbsp;2023** | Startup | Internship, my first real Flutter tasks. |

## Projects

<table>
<tr>
<td width="50%" valign="top">

### [Milo Visual Lab](https://undemorbe.github.io/milostudio/)
Site of the IT studio I co-run, in two complete styles: an avant-garde one with huge type and a 3D diorama. The 3D is rendered in advance by my own path tracer and sits in the page as video, so no 3D engine loads in the browser.

`Next.js` `TypeScript` `WebGL2 / GLSL` `Cloudflare Workers` `Zod` `Playwright`
Source: [milostudio](https://github.com/undemorbe/milostudio)

</td>
<td width="50%" valign="top">

### [Neiro Peiro](https://t.me/neiro_peiro_ai)
AI studio inside Telegram: chat with LLMs, generate images, video and music, repeat trending prompts from the feed, pay with Telegram Stars. Plus a support bot and a web admin with funnels and D1/D7/D30 retention.

`Flutter Web` `Telegram Mini Apps` `Node.js` `Python` `MySQL` `Redis` `nginx` `Cloudflare` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [PORA](https://github.com/undemorbe/PORA)
Shared grocery list for couples and families. Paste a recipe link and the ingredients land in the list without duplicates; purchase history predicts when it's time to restock. Realtime sync, home widget, iOS Live Activity.

`Flutter` `MobX` `AutoRoute` `Retrofit` `Hive` `WebSockets` `GitHub Actions`
Plus [pora-ai](https://github.com/undemorbe/pora-ai): stateless FastAPI service on Ollama or any OpenAI-compatible LLM

</td>
<td width="50%" valign="top">

### [Q-Story](https://github.com/undemorbe/Q-Story)
A guide to the historical places around you. PastVu, Wikipedia, Wikidata, OpenStreetMap and two more open sources on one map; pick a place, walk to it and the app logs the find. No server, no accounts, all stats stay on the phone.

`Flutter` `Clean Architecture` `MobX` `flutter_map` `sembast` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [KORST](https://github.com/akornew1774/KORST-project)
Services marketplace: listings, responses, reputation and a built-in WebSocket messenger. Five locales, deep links, offline cache with an action queue, a dark-and-gold visual language.

`Flutter` `WebSockets` `Hive` `l10n` `Deep links`

</td>
<td width="50%" valign="top">

### [Budini](https://undemorbe.github.io/budini-coffee/) and [Flower Cup](https://undemorbe.github.io/flower-cup/)
Landing pages for a coffee shop and an eco flower startup. A 3D video scrubbed by scroll on Three.js, menu, addresses, preorder, each page with its own visual identity.

`Vue 3` `Vite` `Three.js` `scroll animation`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Wallpap](https://github.com/undemorbe/wallpap)
Video and photo wallpapers for macOS 26 and 27 that run through the system's own wallpaper agent, so nothing stays in the background. Library, online catalog from 10 sources, playback settings, CLI.

`Swift 6` `SwiftUI` `macOS` `CI releases`
[⬇ Download v1.0.0](https://github.com/undemorbe/wallpap/releases/latest)

</td>
<td width="50%" valign="top">

### [Hornet](https://github.com/undemorbe/hornet)
Image gallery that aggregates several APIs, with tag search and suggestions, view history, fullscreen viewer and custom route transitions. Smooth feed thanks to caching and rebuild control.

`Flutter` `BLoC / Cubit` `GoRouter` `GetIt` `Hive`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [dirigible.community](https://dirigible.community)
NGO website with a "knitted fabric" design system: textures, warm wool palette, the brand colors of the logo. Generated by a Python script with no dependencies, checked for broken links and missing alt text on every build.

`Python` `HTML` `CSS` `JavaScript` `GitHub Pages`

</td>
<td width="50%" valign="top">

### [Frontend Metro](https://undemorbe.github.io/frontend-roadmap/)
A frontend textbook drawn as a metro map: HTML, CSS, JavaScript, tooling and Vue. Every station is theory with live examples plus practice, 165 tasks checked automatically right in the browser.

`Vue 3` `Vite` `JavaScript` `GitHub Pages`
Source: [frontend-roadmap](https://github.com/undemorbe/frontend-roadmap)

</td>
</tr>
</table>

**More on GitHub**

- [Barber Booker](https://github.com/undemorbe/barber_booker): the Arys booking app, three roles in one Flutter codebase on Firebase
- [backend-roadmap](https://undemorbe.github.io/backend-roadmap/): my Go backend course drawn as a metro map, 19 stations with tests and labs
- [Portfolio](https://undemorbe.github.io/Portfolio/): one set of data in three styles, [metro](https://undemorbe.github.io/Portfolio/), [avant-garde](https://undemorbe.github.io/Portfolio/avant/) and [shelf](https://undemorbe.github.io/Portfolio/shelf/), RU/EN, with 3D from my own path tracer
- [ruAI](https://undemorbe.github.io/ruAI/): landing page of 14,000 particles, streaming chat and checkout for an AI service
- [Via Italia](https://undemorbe.github.io/italiano/): interactive Italian textbook from A0 to B2 with spaced repetition and speech
- [disco-elysium-gm-helper](https://github.com/undemorbe/disco-elysium-gm-helper): game master's companion for a tabletop campaign, vanilla JS with a drag-and-drop evidence board
- [catchy](https://github.com/undemorbe/catchy): V2Ray VPN client in Flutter
- [MyQuiz copy helper](https://github.com/undemorbe/MyQuiz-Copy-helper-extension): Chrome extension

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=flutter,dart,kotlin,swift,html,css,ts,vue,vite,threejs,tailwind,figma,nodejs,py,fastapi,go,mysql,redis,sqlite,firebase,supabase,docker,nginx,cloudflare,githubactions,git&perline=13" alt="Flutter, Dart, Kotlin, Swift, HTML, CSS, TypeScript, Vue, Vite, Three.js, Tailwind, Figma, Node.js, Python, FastAPI, Go, MySQL, Redis, SQLite, Firebase, Supabase, Docker, nginx, Cloudflare, GitHub Actions, Git">
</p>

| Area | Tools |
|:--|:--|
| **Mobile** | Flutter, Dart · Kotlin and Swift for platform code · SwiftUI for macOS · GoRouter, AutoRoute, deep links · FCM, local notifications, home widgets, Live Activity |
| **Architecture and state** | Clean Architecture, feature modules, MVVM · BLoC / Cubit, MobX · GetIt, freezed, json_serializable, code generation |
| **Frontend** | Flutter Web, Telegram Mini Apps (WebApp API, Stars payments) · Vue 3, TypeScript, Vite, Tailwind · Three.js, scroll-driven animation · semantic HTML and CSS, design tokens, light and dark themes, accessibility |
| **Data and network** | Dio + Retrofit, REST, WebSockets · Hive, Drift, secure storage · MySQL, Redis, SQLite · Firebase (Auth, Firestore, Crashlytics), Supabase |
| **Backend and infra** | Node.js, Python (FastAPI), Go (learning) · Docker, nginx, Cloudflare, VPS (Timeweb), systemd, supervisor · CI/CD, GitHub Actions, Fastlane |
| **Performance and quality** | Flutter DevTools, jank profiling, isolates, deferred init, caching · Talker, Crashlytics · code review |

## Now

- Launching **Milo Visual Lab**, an IT studio, as co-CEO.
- Taking web projects as a freelancer.
- Building **PORA** end to end: Flutter client, Go API, AI service.
- Working through my own [Go backend roadmap](https://undemorbe.github.io/backend-roadmap/), from SQL to Kafka and system design.
- Open to Flutter, mobile and frontend roles, and to freelance projects. Telegram is the fastest way to reach me.
