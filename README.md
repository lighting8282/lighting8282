## Hi, I'm Jon — @lighting8282

I build things that extract structured data from systems that were never designed
to hand it over: public APIs, scraped HTML tables, and raw game memory. Most of my
work is in **Python**, **C#**, and **Lua**.

I'm focused on data analysis and working toward data analyst and data science roles.

---

### 📊 Data & Analysis

**[Destiny 2 Player Retention](https://github.com/lighting8282/D2-Retention-Analysis)** · `Python` `pandas` `lifelines` `Quarto`
A product-analytics case study: do players who keep playing with the same group
in their first two weeks stay longer, and should the game build features to
create those groups? 1,000 players sampled from the Bungie API and followed for
two years, with cohort retention, a churn definition, a social funnel, survival
models, and propensity matching to separate the group's effect from the kind of
player who forms one. Validation checks re-run on every render, and the
conclusions went through an adversarial review. The answer: don't fund such
features yet, since the data show no clear benefit, and run a cheap randomised
test to settle the rest. [Read the report](https://lighting8282.github.io/D2-Retention-Analysis/)

**[Battle of the Agents: Single vs. Multi](https://github.com/lighting8282/Battle-of-the-Agents-Single-vs-Multi)** · `Python` `OpenAI` `statsmodels` `Plotly` `Quarto`
The follow-up to the benchmark below. Having established that an agent beats a
plain LLM, this asks which kind of agent wins: one agent holding all three tools
against a three-role system — planner, solver, reviewer — over the same 100 real
search queries. Paired hypothesis tests and interactive plots across latency,
correctness, token cost and error recovery. The single agent turns out faster per
query and the multi-agent more accurate, with coordination overhead driving cost
up sharply. [Read the report](https://lighting8282.github.io/Battle-of-the-Agents-Single-vs-Multi/)

**[LLM Agent vs. Baseline LLM](https://github.com/lighting8282/LLM-Agent-vs-Baseline-LLM)** · `Python` `Groq` `statsmodels` `Quarto`
Benchmarks an agentic LLM pipeline — planning, tool use, self-assessment, and
error recovery — against a single-shot baseline running on the same underlying
model, so agentic capability is the only variable. Every tool call is logged with
its latency and failure mode, then regressions measure how total latency scales
with task complexity, tool count, and API difficulty. Packaged as a reproducible
Quarto report that builds from committed results without calling a live API.

**[Historical Stock & Revenue Dashboard](https://github.com/lighting8282/Analyzing-Historical-Stock-Revenue-Data-and-Building-a-Dashboard)** · `Python` `pandas` `BeautifulSoup` `Plotly`
Pulls full price histories for TSLA and GME through the `yfinance` API, scrapes
quarterly revenue from HTML tables with BeautifulSoup, cleans and normalizes both
into pandas DataFrames, and renders shared-axis Plotly dashboards comparing share
price against revenue over time.

---

### 🔧 Tooling & Reverse Engineering

Open-source tools for the [Archipelago](https://archipelago.gg) multi-game
randomizer community — **47 tagged releases** across six projects.

| Project | What it does | Stack |
|---|---|---|
| **[Pokémon Snap Tracker](https://github.com/lighting8282/Pokemon-Snap-AP-Pop-Tracker)** | Reads live emulator memory to auto-track run progress in real time | `Lua` `Python` |
| **[Kirby Air Ride Tracker](https://github.com/lighting8282/KAR-Poptracker)** | Maps GameCube memory layout to a logic-aware progress tracker | `Lua` |
| **[Animal Crossing: New Horizons Tracker](https://github.com/lighting8282/Animal-Crossing-New-Horizons-Auto-tracking-Pop-tracker)** | Auto-tracking pack with its logic generated from the game's Archipelago world | `Lua` `Python` |
| **[Unfair Flips Tracker](https://github.com/lighting8282/Unfair-Flips-PopTracker)** | Auto-tracking pack with item and location logic | `Lua` |
| **[AP_10](https://github.com/lighting8282/AP-Phase10)** | Phase 10 as an Archipelago game: rules engine, world, and a desktop client | `Python` |
| **[Fable AP Mod Work](https://github.com/lighting8282/Fable_AP_Mod_Work)** | Reverse-engineered game data definitions to support another developer's project | `C++` `Python` |

The common thread with the analysis work: find the signal in an undocumented
format, validate it against known behavior, and package it so that people who
didn't write it can rely on it.

---

### 🎮 Games

Games I design and build, tested with real players.

| Game | What it is | Play |
|---|---|---|
| **AP Calc** | A calculator duel game in Unity: build an expression that hits the target before your opponent does. Playtest feedback, and what changed because of it, is logged in **[AP-Calc-Playtesting-Feedback](https://github.com/lighting8282/AP-Calc-Playtesting-Feedback)**. | Invite-only playtest |
| **[AP Bo](https://github.com/lighting8282/AP-Bo)** | A stockpile card game for Archipelago, against computer opponents | [In the browser](https://lighting8282.github.io/AP-Bo/) |
| **[Chiya Pasal](https://github.com/lighting8282/chiya-pasal-adult)** | Run a tea stall while learning romanized Nepali | [In the browser](https://lighting8282.github.io/chiya-pasal-adult/) |

---

### 🛠 Working with

`Python` · `pandas` · `NumPy` · `statsmodels` · `Jupyter` · `Quarto` · `Plotly` · `BeautifulSoup` · `SQL` · `C#` · `Unity` · `Lua` · `Git`

📫 jon.trnka@gmail.com

<img width="25" height="25" alt="image" src="https://github.com/user-attachments/assets/9e886b69-56d2-4815-b65e-9dd674e6e7a9" /> https://www.linkedin.com/in/jonathan-trnka-310b8aa3/
