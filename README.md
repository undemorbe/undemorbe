<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Boris Stankov, Flutter developer: mobile and frontend">
</picture>

<p align="center">
  <a href="https://undemorbe.github.io/Portfolio/"><img src="https://img.shields.io/badge/Portfolio-0175C2?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://t.me/undemorbe"><img src="https://img.shields.io/badge/Telegram-@undemorbe-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://www.linkedin.com/in/stankov-boris"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:stankovb08@gmail.com"><img src="https://img.shields.io/badge/stankovb08@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://drive.google.com/file/d/1Ag2p9i02TyCG4S95Gn93LD3-IXcocto_/view"><img src="https://img.shields.io/badge/Resume-PDF-555?style=flat-square&logo=googledrive&logoColor=white" alt="Resume"></a>
</p>

Flutter developer from Saint Petersburg, studying Mobile & Network Technologies at ITMO.
For 2+ years I've been shipping apps for clients in delivery, logistics, beauty, culture, medtech and AI, mostly on mobile and more and more on the web.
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
  <img src="assets/stats-light.svg" width="100%" alt="2+ years commercial · 7 teams · −50% launch time · +40% stability">
</picture>

## Experience

| When | Where | What I did |
|:--|:--|:--|
| **Oct&nbsp;-<br>Nov&nbsp;2026** | [Neiro Peiro](https://t.me/neiro_peiro_ai) · AI, Telegram | Took a Telegram Mini App for an existing AI bot from zero to production in three weeks. Flutter Web client with chats and a studio for image, video and music generation; payments in Telegram Stars. A Python bridge reuses the bot's MySQL, Redis, prices and payment logic, a Node service runs the feed, analytics and a web admin with roles. Hosted on Timeweb behind nginx and Cloudflare, Docker for the dev stand, CI/CD with health checks. |
| **2026** | [dirigible.community](https://dirigible.community) · web | Rebuilt an NGO website from a Craftum CMS export into a zero-dependency Python static generator: semantic mobile-first markup, an original design system, build-time link and accessibility checks, auto-deploy to GitHub Pages. |
| **Dec&nbsp;2025&nbsp;-<br>May&nbsp;2026** | Freelance · medtech | Cognitive-training app for elderly users. Moved games from WebView to native Flutter, built deferred startup (**−50% launch time**) and data caching (**up to +30% performance**), added AI features and analytics, migrated legacy code, reviewed teammates' code. |
| **Jun&nbsp;-<br>Sep&nbsp;2025** | ЦСиГН · culture | [Q-Story](https://github.com/undemorbe/Q-Story): designed the client architecture from scratch (Clean Architecture, feature modules, MVVM). QR scanning, proximity triggers, maps and walking routes, REST integration. **−30% cold start.** |
| **May&nbsp;-<br>Oct&nbsp;2024** | Arys · beauty | Built a barbershop booking app on my own: client, barber and admin roles with permissions on client and server, realtime calendar on Firestore, database optimized by **20%+**. |
| **Oct&nbsp;2023&nbsp;-<br>Mar&nbsp;2024** | Freelance · delivery | Search with debounce and concurrency handling, 10 screens from Figma, fixes that raised app stability by **40%**. |
| **Jun&nbsp;-<br>Aug&nbsp;2023** | SKian · logistics | Internship: deep links, an ad-banner system, async UI flows. |

## Projects

<table>
<tr>
<td width="50%" valign="top">

### [Neiro Peiro](https://t.me/neiro_peiro_ai)
AI studio inside Telegram: chat with LLMs, generate images, video and music, repeat trending prompts from the feed, pay with Telegram Stars. Plus a support bot and a web admin with funnels and D1/D7/D30 retention.

`Flutter Web` `Telegram Mini Apps` `Node.js` `Python` `MySQL` `Redis` `nginx` `Cloudflare` `Docker`

</td>
<td width="50%" valign="top">

### [PORA](https://github.com/undemorbe/PORA)
Shared grocery list for couples and families. Paste a recipe link and the ingredients land in the list without duplicates; purchase history predicts when it's time to restock. Realtime sync, home widget, iOS Live Activity.

`Flutter` `MobX` `AutoRoute` `Retrofit` `Hive` `WebSockets` `GitHub Actions`
Plus [pora-ai](https://github.com/undemorbe/pora-ai): stateless FastAPI service on Ollama or any OpenAI-compatible LLM

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Q-Story](https://github.com/undemorbe/Q-Story)
Scan a QR code near a landmark and get the story of the scientist behind it; the map builds walking routes between the city's science spots. Commercial project, client architecture by me.

`Flutter` `Clean Architecture` `MVVM` `flutter_map` `REST`

</td>
<td width="50%" valign="top">

### [KORST](https://github.com/akornew1774/KORST-project)
Services marketplace: listings, responses, reputation and a built-in WebSocket messenger. Five locales, deep links, offline cache with an action queue, a dark-and-gold visual language.

`Flutter` `WebSockets` `Hive` `l10n` `Deep links`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Budini](https://undemorbe.github.io/budini-coffee/) and [Flower Cup](https://undemorbe.github.io/flower-cup/)
Landing pages for a coffee shop and an eco flower startup. A 3D video scrubbed by scroll on Three.js, menu, addresses, preorder, each page with its own visual identity.

`Vue 3` `Vite` `Three.js` `scroll animation`

</td>
<td width="50%" valign="top">

### [Wallpap](https://github.com/undemorbe/wallpap)
Video and photo wallpapers for macOS 26 and 27 that run through the system's own wallpaper agent, so nothing stays in the background. Library, online catalog from 10 sources, playback settings, CLI.

`Swift 6` `SwiftUI` `macOS` `CI releases`
[⬇ Download v1.0.0](https://github.com/undemorbe/wallpap/releases/latest)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Hornet](https://github.com/undemorbe/hornet)
Image gallery that aggregates several APIs, with tag search and suggestions, view history, fullscreen viewer and custom route transitions. Smooth feed thanks to caching and rebuild control.

`Flutter` `BLoC / Cubit` `GoRouter` `GetIt` `Hive`

</td>
<td width="50%" valign="top">

### [dirigible.community](https://dirigible.community)
NGO website with a "knitted fabric" design system: textures, warm wool palette, the brand colors of the logo. Generated by a Python script with no dependencies, checked for broken links and missing alt text on every build.

`Python` `HTML` `CSS` `JavaScript` `GitHub Pages`

</td>
</tr>
</table>

**More on GitHub**

- [Barber Booker](https://github.com/undemorbe/barber_booker): the Arys booking app, three roles in one Flutter codebase on Firebase
- [backend-roadmap](https://undemorbe.github.io/backend-roadmap/): my Go backend course drawn as a metro map, 19 stations with tests and labs
- [Portfolio](https://undemorbe.github.io/Portfolio/): Vue + TypeScript + Tailwind, RU/EN, dark and light themes without a flash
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

- Just shipped **Neiro Peiro**, an AI Mini App in Telegram, and keep improving it.
- Building **PORA** end to end: Flutter client, Go API, AI service.
- Working through my own [Go backend roadmap](https://undemorbe.github.io/backend-roadmap/), from SQL to Kafka and system design.
- Open to Flutter, mobile and frontend roles, and to freelance projects. Telegram is the fastest way to reach me.
