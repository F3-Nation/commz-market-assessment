# Commz market assessment

**Results site: <https://f3-nation.github.io/commz-market-assessment/>**

F3 Nation is choosing a replacement for the Slack workspaces used for member messaging. This
repo holds the whole assessment: every option researched, each round of trimming with its
criteria and results, and the final recommendation.

- **To read the results:** open the [published site](https://f3-nation.github.io/commz-market-assessment/) (GitHub Pages, served from `docs/`), or
  browse `docs/index.md` here.
- **To see where things stand:** read [STATE.md](STATE.md).
- **To work on the assessment with Claude Code:** start a session in this folder. The
  instructions in [CLAUDE.md](CLAUDE.md) load automatically.

## Layout

| Path | Contents |
|---|---|
| `STATE.md` | Current state and next step |
| `criteria.md` | F3's requirements |
| `data/options.csv` | Every option and its current status |
| `rounds/` | One folder per round: criteria, options entering, and results |
| `assessments/` | Detailed write-ups of the finalists (later rounds) |
| `docs/` | The generated public site |
| `scripts/assess.py` | Tooling: `status`, `new-round`, `apply`, `build`, `check` |

## Commands

```bash
python3 scripts/assess.py status
```

```bash
python3 scripts/assess.py build
```
