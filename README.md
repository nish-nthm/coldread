# Cold Read

**VALORANT scouting that tells you how sure it is.**

Cold Read is a scouting tool for Cloud9's VALORANT and Game Changers coaches. It shows where an opponent places its utility and how it uses the Operator, and it labels every spot with **how much evidence backs it up and where that evidence came from**: the opponent's own matches, its current players' matches on earlier teams, or what the league usually does.

Entry for **Category 1 (VAL/GC)** of the [Cloud9 x JetBrains: Sky's The Limit Hackathon 2026](https://cloud9.devpost.com/).

> **Status:** early development (December 2026). Sections marked *planned* describe work that hasn't been built yet.

---

## The problem

Scouting tools build their picture from an opponent's past matches. For most of the opponents Cloud9 actually faced, the official data had very few of those:

| Cloud9 team | Maps where the opponent had **fewer than 5 earlier games on that map** |
| --- | --- |
| Cloud9 GC (Game Changers) | **18 of 21** |
| Cloud9 (VCT Americas) | **31 of 45** |

A heatmap built from two games looks exactly as confident as one built from forty. A coach can't tell a real habit from a fluke. Game Changers makes this worse: rosters change often, and new teams appear every split.

*Note:* these counts describe the hackathon dataset, which starts in January 2025. Some opponents have footage elsewhere. The point is that **data-driven tools go blank on most opponents**, and they don't tell you when they have.

## What Cold Read does differently

Every estimate mixes three sources of evidence and says how much each one contributed:

| Source | What it is | Strength |
| --- | --- | --- |
| **Team history** | This team's own rounds on this map and side | Strongest, but often only 2–4 games |
| **Players' history** | The current roster's rounds on this map, including with earlier teams | Fills gaps after roster changes |
| **League typical** | What every team does with that ability on this map | Always available, least specific |

Each spot then gets an evidence level:

| Label | Means | What a coach does with it |
| --- | --- | --- |
| **Strong** | Mostly this team's own rounds, with enough of them | Prepare for it |
| **Some** | A mix: a few team rounds plus the players' history | Expect it, check early in the match |
| **Guess** | Mostly the league typical | Don't build a strat around it |

The cut-offs between levels, and how much each source counts, are set by backtesting on past matches, not by feel.

## What the coach sees

1. **Utility map:** heatmaps on the minimap, sentinel utility first (trips, alarm bots, cameras, walls), then recon, smokes, mollies and flashes. Filters for side, time in round (buy phase, 0–20 s, 20–40 s, 40 s+), player, agent and ability. Every hot spot carries its evidence label.
2. **Operator profile** (*planned*): how often they buy it by side and round type, who holds it and when it changes hands, where they stand early in rounds, and how their opening duels go.
3. **Scouting brief** (*planned*): the top five findings on one printable page, each with its sample size and a counter written by our team.
4. **Self-scout** (*planned*): the same screens pointed at Cloud9 and Cloud9 GC.
5. **Track record** (*planned*): for past Cloud9 matches, what Cold Read would have predicted using only earlier data, next to what actually happened. Misses included.

## Evidence so far

A first, exploratory backtest on 1.5 million ability casts. For each sentinel cast by a team with little data, we predicted the spot using only earlier matches, then scored the share of actual casts landing in the predicted top five spots:

| Prediction | Hit rate |
| --- | --- |
| League typical only | 20.7% |
| + team history | 26.0% |
| + players' own history | 27.6% |
| + "style twins" (similar teams), tested separately | worse than league only; idea dropped |

How to read this honestly:
- The fair comparison for the players' layer is against team history, **+1.6 points**, not against the league.
- History from players' **earlier teams** alone doesn't beat the league typical. It only helps when mixed in.
- This first test didn't separate attack from defence, and it picked its weights on the same data it was scored on.

A proper retest is in progress: tuned on older matches, scored on newer ones, sides separated, with confidence intervals. The results will replace this section.

## How it works

```
GRID match files ─▶ pipeline ─▶ DuckDB ─▶ estimates ─▶ data files ─▶ website ─▶ coach
 (official data)    (Python)              (Python)     (small JSON)   (React)
```

- **Pipeline** (runs once, on a strong machine): reads every match file and gives each ability cast, kill and player position its round, side, time in round, player, team and agent.
- **Estimates:** for every opponent, map and side, mixes the three sources, assigns evidence labels and runs the backtest.
- **Data files:** small, aggregated JSON files (counts and percentages only). This is all the website reads.
- **Website:** a static React site, with no server to fail during judging.

| Folder | What lives there | Status |
| --- | --- | --- |
| `pipeline/` | Match files → round, side and time for every event → DuckDB | planned |
| `estimates/` | Source mixing, evidence labels, backtest, export of data files | planned |
| `web/` | The coach-facing site (React + TypeScript + Vite) | planned |
| `docs/` | Methodology, decisions log, JetBrains and AI workflow notes | planned |

## Getting started

### 1. Get the data (every team member does this themselves)

The match data is the official hackathon dataset from GRID. Clone it **next to** this repo, never inside it:

```
your-folder/
├── stl-hackathon-2026-grid-starter/   ← data (never commit)
└── cold-read/                         ← this repo
```

```bash
git clone https://github.com/cloud9esports/stl-hackathon-2026-grid-starter.git
```

Our code finds the data through the `STL_DATA_DIR` environment variable, which defaults to `../stl-hackathon-2026-grid-starter`.

### 2. Requirements

- **Python 3.14+**. It reads the compressed `.zst` files with no extra packages; on older versions, `pip install zstandard`.
- **Node.js 22+** and npm, for the website.
- A **JetBrains IDE**: PyCharm for the pipeline and estimates, WebStorm for the website, DataGrip for the database.

### 3. Run it

*Planned.* Commands for each stage will go here as each part lands. The full pipeline run is heavy, so run it on the strongest machine; everyone else can work from the small data files it produces.

## Data licence: read before your first commit

The GRID data is licensed **only for this hackathon**, and redistribution is not allowed. In practice:

- **Never commit data:** no `.zst` or `.jsonl` files, no extracts, no CSV/Parquet/DuckDB/SQLite files built from it. Our `.gitignore` blocks the usual formats, but check anyway.
- **Never share it outside the team.** Teammates clone it themselves.
- Charts, screenshots and **aggregated** results (counts, percentages) are fine.
- If an AI tool lets you opt out of training on your inputs, turn that on.

Run this before every push. It should print nothing:

```bash
git ls-files | grep -Ei '\.(zst|jsonl|parquet|sqlite|duckdb)$|stl-hackathon-2026-grid-starter'
```

If data was ever committed, deleting it in a new commit is **not** enough, because it stays in the history. Stop and tell the team before pushing.

## How we work

- **Each part has one owner** with the final say on it. Big decisions are made by team vote, with one agreed tiebreaker, and written down in `docs/DECISIONS.md`.
- **Every change goes on its own branch and through a pull request**, reviewed by one other person before it's merged. No direct pushes to `main`.
- Code is written in **JetBrains IDEs**, with AI coding agents (JetBrains Air, Junie, Claude) where useful. The ideas, decisions, design and testing are ours.
- `.idea/`, `.junie/` and `.air/` are committed as evidence of how we built it. Don't add personal files from them, such as `workspace.xml`.
- Add one line a day to `docs/AI_WORKFLOW.md` about how JetBrains tools and AI agents helped. It feeds the bonus-prize write-up.

## Built with

PyCharm · WebStorm · DataGrip · JetBrains Air · Junie · Python · DuckDB · React · TypeScript · Vite

## Credits and notices

- Match data: [GRID](https://grid.gg), provided for the hackathon by Cloud9 Esports. The GRID event feeds are © GRID eSports GmbH and Riot Games, Inc.; the ability supplement and metadata are © Cloud9 Esports, Inc.
- Minimap images and map coordinates: [valorant-api.com](https://valorant-api.com).
- VALORANT is a trademark of Riot Games, Inc. Cold Read isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties.

## Licence

Code: [MIT](LICENSE). The data isn't part of this repository and has its own licence.
