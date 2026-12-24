![Hi, I'm Arnav. CS, Data Science and Economics at UW–Madison. I build real-time apps and AI tools. Graduating May 2027.](./assets/cover-v2.svg)

I'm a senior at UW–Madison, graduating May 2027, and looking for full-time roles in software, data and AI engineering.

**[Projects](#projects) · [Experience](#experience) · [Résumé ↗](https://arnavbatra.com/ArnavBatra_Resume.pdf) · [LinkedIn ↗](https://www.linkedin.com/in/batraarnav) · [Portfolio ↗](https://arnavbatra.com)**

## Projects

![Two screens side by side: Tess and Sam move pieces on the same jigsaw, each seeing the other's cursor, until they finish it together.](./assets/interlock-live.gif)

**Interlock · Real-time jigsaw for two** · React, TypeScript, Supabase (Postgres, Realtime), Vercel

Send a friend a link and solve the same puzzle together, live. You see each other's cursor, moves and pings as they happen. There's a Daily Challenge with streaks, and you can describe a scene and play an AI-made picture.

<details>
<summary><b>What happens when both players grab the same piece?</b></summary>

One conditional `UPDATE` in Postgres decides who holds it, and the other player's piece goes back. Both browsers cut identical pieces from a shared seed, so only positions are synced. Saving only the pieces that changed cut a 500-piece solve from about 125,000 database writes to about 500.

</details>

<details>
<summary><b>How does Imagine turn a sentence into a safe puzzle?</b></summary>

Describe a scene, pick a style, and play the AI-made picture as a jigsaw. The description is checked before anything is generated, and the finished picture is checked again before you see it. If either check can't run, no picture is shown. Postgres enforces the daily limits, so retrying or opening another tab can't get around them.

Built with FLUX.1 schnell on Cloudflare Workers AI and OpenAI moderation.

</details>

**[Play it live ↗](https://interlock-coral.vercel.app) · [Browse the source ↗](https://github.com/TheArnavBatra/interlock)**

![Bar chart: 74% of files contain a "never" or "don't" instruction, and 61% contain an "always" or "must".](./assets/study-chart.svg)

**What do developers tell their AI coding agents?** · Python, pandas, Jupyter

A research project mentored by Prof. Kaiser Pister. I sampled and cleaned 1,126 CLAUDE.md and AGENTS.md files from public GitHub repos and measured what's in them. The typical file is about 600 words. Across all of them, there are 2.3 "never" or "don't" lines for every "always" or "must".

**[Read the findings ↗](https://arnavbatra.com/research/claude-md-study) · [Browse the notebooks ↗](https://github.com/TheArnavBatra/claude-md-study)**

![Four FridgeLens screens: the shared fridge list while offline, an item's details, the household with its invite code, and weekly insights.](./assets/fridgelens.png)

**FridgeLens · Shared fridge list for roommates (Android)** · Kotlin, Jetpack Compose, Room, Firestore, ML Kit

Snap a food label, and this Android app reads the date and adds it to a fridge list the whole household shares. It works offline and syncs when you reconnect. I built it with two teammates, and it has over 250 automated tests.

<details>
<summary><b>How do you lock down shared data without breaking invites?</b></summary>

I wrote the offline queue and the Firestore security rules. A household can be fetched by id but never listed, members can only add or remove themselves, and an invite code can only be created alongside its household, by its creator.

</details>

**[Watch the teaser and browse the source ↗](https://github.com/TheArnavBatra/FridgeLens)**

**Swipewatch · Swipe to decide what to watch** · React, Vite, Gemini, TMDB

Pick your streaming services, swipe through films, and describe your mood to get AI picks from what's actually on your services.

**[Try it ↗](https://swipewatch-six.vercel.app) · [Browse the source ↗](https://github.com/TheArnavBatra/swipewatch)**

## Experience

**Siemens Energy, Data Analyst and IT intern** (2025–2026)
- Built Power BI dashboards on 15,000+ IT tickets, cutting manual reporting by over 60%.
- Automated a device-recovery workflow tracking 2,000+ devices, saving an estimated $100K.
- Wrote the knowledge base for a transformer-winding AI agent and mapped 34 integration points across SAP, Teamcenter and MES.
- Queried manufacturing data in Snowflake and built Tableau dashboards for equipment planning.

**SPAN Lab, UW–Madison, research assistant** (2026–present)
- Building Tone Training, a React Native app that scores pronunciation with machine learning. Learners are testing it now.

**AI Club at UW–Madison, Head of Industry and Campus Outreach** (2026–present)
- Main contact for employers and campus groups.

---

**Hiring for software, data or AI?** Email me at [batra7@wisc.edu](mailto:batra7@wisc.edu) or message me on [LinkedIn ↗](https://www.linkedin.com/in/batraarnav).
