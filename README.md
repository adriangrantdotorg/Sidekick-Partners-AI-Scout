# 🤝🏾🔭 Sidekick Partners AI Scout

> A demo AI scout that finds and tracks Premium Consumer Brands, Consumer Health, E-Commerce Software, Vertical SaaS and Tech-Enabled Roll-Up startups that fit Sidekick Partners' thesis.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE.txt) [![Version](https://img.shields.io/github/v/release/adriangrantdotorg/Sidekick-Partners-AI-Scout?color=orange&label=Version)](https://github.com/adriangrantdotorg/Sidekick-Partners-AI-Scout/releases) [![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/) [![Neon](https://img.shields.io/badge/Database-Neon_Postgres-00e599.svg)](https://neon.tech/) [![Vercel](https://img.shields.io/badge/Hosted_on-Vercel_Hobby-000000.svg)](https://vercel.com/) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/adriangrantdotorg/Sidekick-Partners-AI-Scout/pulls)

**VIEW LIVE DEMO →** [sidekick.adriangrant.org](https://sidekick.adriangrant.org)

<sub>An independent demo. Not affiliated with or endorsed by Sidekick Partners.</sub>

---

## ✨ Page Features

![The Today page: Start Here with today's three best picks, then Must See, the highest-fit startup in the news](docs/media/today.jpg)

- 🎯 **Today** — The morning read: one Must See startup, the Shortlist by thesis fit, everything else On the Radar
- 🗂️ **Pipeline** — Every thesis-friendly startup in one Fit Table, with a light CRM from New to Reached Out
- 🗓️ **IC Meeting** — The Monday partner meeting starter pack: the week's top startups, trends and fund moves
- 📈 **Trends** — Ideas two or more outlets raised this week, each inside one of Sidekick's five industries
- 🔔 **Tracking** — The companies, trends and people you follow, plus custom alerts, checked every morning
- ⏪ **Backtest** — How early Scout would have had each deal: Seven Sundays 2,660 days, Crown Affair 868, SafeGuard Privacy 709
- 💵 **Filings** — Fresh SEC Form D and Form C filings inside the thesis, flagged when no press has covered them yet
- 🏘️ **Co-Investors** — What Sidekick's 49 co-investors (M13, QED Investors, Nyca Partners …) just backed
- 🤝🏾 **Synergistic Funds** — 29 funds with a Sidekick-style thesis across all five industries, and who they back now
- 📝 **Draft the Memo** — A first investment memo from what Scout found, every data point linked, every gap a founder question
- 🏦 **Likely Acquirers** — Buyers and comps per industry, flagged Buyer Already Invested when a buyer's venture arm is on the cap table

---

## 🗓️ What Runs Each Day

| **Job** | **When** |
| ------- | -------- |
| Co-investor watch | 1 AM ET |
| Synergistic Funds watch | 2 AM ET |
| The people Scout tracks | 3 AM ET |
| Startup signals: SEC filings, Y Combinator, Hacker News, GitHub, App Store charts, funding and trade news | 4 AM ET |
| Scoring, "why it fits", portfolio check | 5 AM ET |
| Alerts | 6 AM ET |
| Trends | 8 AM ET |
| Funds Raised, websites and pictures, the startup filter, the AI Thesis Check | 10 AM ET |
| News links opened to the outlet's own page | 11 AM ET |
| The Monday brief | Sundays, 11 PM ET |
| Weekly upkeep: the portfolio from Sidekick's own page, link checks, the backtest | Sundays, 1 AM ET |

<sub>Times in Eastern Standard Time; each runs an hour later in summer.</sub>

---

## 🤖 AI Inside

| **Feature** | **Model** | **What it does** |
| ----------- | --------- | ---------------- |
| 🧪 AI Thesis Check | GPT-5 mini (OpenAI) | Reads every new startup and says whether it sits inside Sidekick's thesis, and why |
| 📝 Draft the Memo | GPT-5 (OpenAI) | Writes the first investment memo from what Scout found, up to 4 a day |
| ✅ Daily on/off check | Gemini 2.5 Flash-Lite (Google) | Confirms the AI answers before the jobs lean on it |

---

## ⚠️ Demo Limits

- **Once a day** — Each job runs once a day (Vercel Hobby); Refresh Now pulls fresh news any time
- **Proof needs a report** — A round counts only when a news story or the startup's own page names it
- **Trends need two outlets** — Trends hides itself on a quiet week
- **Links only** — X, Instagram, LinkedIn and PitchBook are links only

---

## 🚀 Installation

Sidekick's Scout on your own free Vercel account. **Nothing to set up in advance:** the Vercel sign-in page creates a free account if you need one. You need macOS or Linux (Windows through [WSL](https://learn.microsoft.com/windows/wsl/install)), git and [Node.js](https://nodejs.org/) 20 or newer.

```bash
git clone https://github.com/adriangrantdotorg/Sidekick-Partners-AI-Scout.git sidekick-scout
cd sidekick-scout/Engine
npm run launch
```

Six steps, each shown on the progress page that opens and in the terminal:

| **Step** | **What happens** |
| -------- | ---------------- |
| 1. Setup | Vercel sign-in and Neon's terms, then install, link the Vercel project and set the environment |
| 2. Database | Creates the tables and loads 49 co-investors, 29 Synergistic Funds and 86 portfolio companies |
| 3. Build and Tests | One production build, the unit tests, a real call to each AI feature, the browser suite |
| 4. Deploy | Uploads the build that was just tested |
| 5. Fill the Site | The first pull, 12 months of funding news, the AI Thesis Check, the backtest |
| 6. Open | Checks the live site, then opens it |

**The only moments it needs you,** all in the first minutes:

- Signing in to Vercel, and clicking Accept on Neon's terms
- Typing a contact email for the SEC, which asks one of every filing request (Return skips filings, or set `SEC_CONTACT_EMAIL=you@example.com`)

**AI features:** Vercel's free AI credit asks for a card on file (nothing is charged on the free credit). Without one, launch with `LAUNCH_SKIP_AI=1 npm run launch` and the site runs with AI off.

**If a step fails,** it prints the way past it. Resume with `npm run launch -- --from <step>`.

**Keeping it current:** `npm run update` builds the newest version, deploys it and checks the live site.

---

## 💡 Usage

Change Scout in **Settings** on the site, or ask your AI coding agent.

| You say | Scout does |
| --- | --- |
| "Turn off a source" | Switches it off, same as **Settings › Sources**, which shows how often each source proved a round |
| "Change the scoring weights" | Rebalances the **Settings › Scoring** sliders to keep 100 |
| "Add this trade publication's feed to Scout" | Adds the feed, runs the checks and redeploys |

**Another firm:** Scout is one shared app (`Engine/`) plus one folder per firm with its thesis, sources, fund lists, look and copy. Copy `Example Firm/`, fill its `profile.ts` and `brand/`, add it to `FIRMS` in `Engine/firm.config.mjs`, then run `NEXT_PUBLIC_SCOUT_FIRM=<its id> npm run launch`.

---

<div align="center">
  <sub>Built with ❤️ for the venture community & founders worth finding early ✌🏾</sub>
</div>
