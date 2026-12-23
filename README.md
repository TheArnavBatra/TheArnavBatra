![Hi, I'm Arnav. CS, Data Science and Economics at UW–Madison. I build real-time apps and AI tools, and football stats got me into data. Graduating May 2027.](./assets/cover-v2.svg)

I'm a senior at UW–Madison, graduating May 2027, and looking for full-time roles in software, data and AI engineering in India.

**[Apps](#apps-people-actually-play-with) · [AI and data](#ai-and-data-that-do-real-work) · [Football](#football-got-me-into-data) · [Résumé ↗](https://arnavbatra.com/ArnavBatra_Resume.pdf) · [LinkedIn ↗](https://www.linkedin.com/in/batraarnav) · [Portfolio ↗](https://arnavbatra.com)**

## Apps people actually play with

![Two screens side by side: Tess and Sam move pieces on the same jigsaw, each seeing the other's cursor, until they finish it together.](./assets/interlock-live.gif)

**Interlock · Real-time jigsaw for two** · React, TypeScript, Supabase (Postgres, Realtime), Vercel

Send a friend a link and solve the same puzzle together, live. You see each other's cursor, moves and pings as they happen. There's a Daily Challenge with streaks, and you can describe a scene and play an AI-made picture.

<details>
<summary><b>What happens when both players grab the same piece?</b></summary>

One conditional `UPDATE` in Postgres decides who holds it, and the other player's piece goes back. Both browsers cut identical pieces from a shared seed, so only positions are synced. Saving only the pieces that changed cut a 500-piece solve from about 125,000 database writes to about 500.

</details>

**[Play it live ↗](https://interlock-coral.vercel.app) · [Browse the source ↗](https://github.com/TheArnavBatra/interlock)**

![Four FridgeLens screens: the shared fridge list while offline, an item's details, the household with its invite code, and weekly insights.](./assets/fridgelens.png)

**FridgeLens · Shared fridge list for roommates (Android)** · Kotlin, Jetpack Compose, Room, Firestore, ML Kit

Snap a food label, and the app reads the date and adds it to a fridge list the whole household shares. It works offline and syncs when you reconnect.

<details>
<summary><b>Locking down shared data without breaking invites</b></summary>

On a three-person team, I wrote the offline queue and the Firestore security rules. A household can be fetched by id but never listed, members can only add or remove themselves, and an invite code can only be created alongside its household, by its creator.

</details>

**[Watch the teaser and browse the source ↗](https://github.com/TheArnavBatra/FridgeLens)**

**Swipewatch · Swipe to decide what to watch** · React, Vite, Gemini, TMDB

Pick your streaming services, swipe through films, and describe your mood to get AI picks from what's actually on your services. API keys stay server-side, behind per-visitor rate limits.

**[Try it ↗](https://swipewatch-six.vercel.app) · [Browse the source ↗](https://github.com/TheArnavBatra/swipewatch)**

## AI and data that do real work

**What do developers tell their AI coding agents?** · Python, Jupyter

A mentored research project with Prof. Kaiser Pister. I sampled and cleaned 1,126 CLAUDE.md and AGENTS.md files from public GitHub repos and measured what's in them. The typical file is about 600 words, mostly headings and bullets, and has 2.3 "never" or "don't" lines for every "always" or "must".

**[Read the findings ↗](https://arnavbatra.com/research/claude-md-study) · [Browse the notebooks ↗](https://github.com/TheArnavBatra/claude-md-study)**

**Siemens Energy · Data Analyst and IT intern**

Queried manufacturing data in Snowflake and built Tableau dashboards for equipment planning. Wrote the knowledge base for a transformer-winding AI agent and mapped 34 integration points across SAP, Teamcenter and MES. Earlier, built Power BI dashboards on 15,000+ IT tickets that cut manual reporting by over 60%.

**Matchday content engine · Football community in Gurugram**

I'm building an engine that turns player and leaderboard data into ready-to-post Instagram stories and player cards for each city, with AI finding the story in each week's numbers.

## Football got me into data

Analysing La Liga player stats in school is how I found data science, and I learned Python and SQL to do it. Sports tech is still where I want to build. **[archery-analytics ↗](https://github.com/TheArnavBatra/archery-analytics)** scrapes World Archery results into a Pandas pipeline and a Streamlit dashboard.

---

Some of my work is private or for internships. More on **[LinkedIn ↗](https://www.linkedin.com/in/batraarnav)** and my **[portfolio ↗](https://arnavbatra.com)**.
