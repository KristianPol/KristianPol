# Hi, I'm Kristian Polimac

I'm a 4th-year student at **HTBLA Leonding** in Austria. I like building things people can actually use, from small study tools for my class to a full-stack browser game with real players' scores, songs and profiles behind it.

C# is my main language, and Oracle SQL is the database I've worked with most.

My biggest project so far is **Hit the Lights**, a free rhythm game where I lead the backend and look after design and security. On my own, I built **Lean Ledger**, a private calorie tracker for Android and iPhone.

## What I work with

| Area | Tools |
|------|-------|
| **Languages** | C#, TypeScript, JavaScript, Java, Kotlin, SQL, HTML, CSS/SCSS |
| **Frontend** | Angular, Bootstrap |
| **Backend** | Node.js, Express |
| **Mobile** | Android (Kotlin, Material 3), Progressive Web Apps |
| **Data & storage** | Oracle SQL, PostgreSQL (Neon), Cloudflare R2 |
| **Testing & tooling** | Jest, Vitest, Maven, Gradle, Vite, Git |
| **Hosting** | Render, GitHub Pages |

## Featured projects

### [Hit the Lights](https://github.com/KristianPol/Hit-the-Lights) · [play it at hitthelights.xyz](https://hitthelights.xyz)

A free rhythm game that runs entirely in the browser. Players upload their own songs, play falling-note charts on four lanes and compete for high scores, with no download required.

**My role:** Backend Lead, Design & Security, in a team of three with Alex Mukhin (DevOps, global infrastructure and chart tooling) and Aniket Tripathi (UI/UX design).

**Gameplay**
- Four-lane gameplay with precise timing windows and responsive keyboard input
- Easy to Expert difficulties for each song, plus custom chart uploads
- Live HUD showing accuracy, combo and max combo
- Four score ranks: Radiant, Shining, Glimmer and Shattered
- Remappable controls and note fall speed from 0.5x to 2.5x

**Community**
- Public and private song library with cover art
- Global leaderboards per difficulty, plus personal bests
- Friend requests, in-game messaging, score sharing, song likes and comments
- Achievements in Skill, Progression and Social categories, which can be pinned to a profile
- Custom profile pictures, playtime tracking and analytics
- Guest play, with progress that syncs on registration
- Six UI themes, including a light mode

**Stack:** Angular 21, TypeScript and SCSS on the frontend; Node.js and Express on the backend; Neon (serverless PostgreSQL) for data; Cloudflare R2 for storage; hosted on Render.

### [Lean Ledger](https://github.com/KristianPol/Lean-Ledger-Calorie-Counter-) · [try the web app](https://kristianpol.github.io/Lean-Ledger-Calorie-Counter-/) · [download the APK](https://github.com/KristianPol/Lean-Ledger-Calorie-Counter-/releases/latest)

A private calorie and macro tracker I built for myself. It runs as a native Android app and as a web app for iPhone, and all data stays on the phone: no accounts, no server, no ads and no analytics.

- A setup quiz estimates calorie and macro targets with the Mifflin-St Jeor equation, with safeguards so under-18s and underweight users never get a calorie deficit
- Food search through the Open Food Facts database, a barcode scanner, Quick Add, plus custom foods, saved meals and recipes on Android
- Daily diary with a calorie ring and macro bars, along with water, exercise, steps (from Health Connect on Android), weight and a fasting timer
- Workout log with personal records and an estimated one-rep max, body measurements and progress photos
- One backup ZIP format shared by both apps, plus CSV export

**Stack:** Kotlin and Material 3 for Android; TypeScript and Vite for the web app (a PWA with no UI framework); Open Food Facts for food data; GitHub Actions deploys the web app to GitHub Pages.

## More projects

### [EuropaMap](https://github.com/KristianPol/EuropaMap)

A team school project with Ostap Malanyak and Oleksandr Mukhin. It started as a clickable map of Europe, where each country leads to a page with facts such as its capital and population, along with its flag, photos and a Wikipedia link.

We then added a web application, first planned as a productivity tool and later reworked into a **travel planner**. It stores destinations, plans and expenses as JSON, lets you mark plans as done across page refreshes, and compares each trip's budget with its estimated costs to show how much money is left.

**Stack:** HTML, CSS, JavaScript, Bootstrap, JSON

### Where it started

[First-Website](https://github.com/KristianPol/First-Website) and [ActualFirstWebsite](https://github.com/KristianPol/ActualFirstWebsite) are my first steps with HTML. I'm keeping them here as a reminder of how far things have come since then.

---

Want to talk about a project? [Try Hit the Lights](https://hitthelights.xyz) or open an issue on any of my repos.
