# Commz market assessment: instructions for every session

F3 Nation (a non-profit) is choosing a replacement for the Slack workspaces it uses for member
messaging. The options are a commercial product, open source software, or building our own.
This repo holds the whole assessment: every option researched, each round of trimming, and the
final recommendation. Work happens in separate sessions with no shared memory, so **the files in
this repo are the only source of truth.** Never rely on anything that is not written here.

## Start of every session

1. Run `python3 scripts/assess.py status`.
2. Read `STATE.md`. It says what is done, what is in progress, and the single next step.
3. Read `criteria.md`.
4. If a round is in progress, read that round's `README.md`.

Do not read `rounds/00-research/source-list.md` or the `docs/` folder to find out where things
stand. The first is a historical record; the second is generated output.

## Where things live

| Path | What it is | Who edits it |
|---|---|---|
| `STATE.md` | Current state and the next step | You, at the end of every session |
| `criteria.md` | F3's requirements and weights | Only with the user's agreement |
| `data/options.csv` | Every option and its current status. The master list | Only `assess.py apply` |
| `rounds/00-research/` | Frozen record of everything researched | Nobody. Never edit |
| `rounds/NN-slug/` | One folder per trimming round | You, while that round is a draft |
| `assessments/<id>.md` | Deep write-up of one surviving option | You, in later rounds |
| `docs/` | The public GitHub Pages site | Only `assess.py build` |
| `scripts/assess.py` | Tooling (standard-library Python) | Rarely |

## How a round works

A round takes every option still in consideration, applies written cutoff criteria, and records
a keep or cut decision for each one.

1. `python3 scripts/assess.py new-round <slug>` creates `rounds/NN-slug/` with:
   - `input.csv`: the options entering the round. Frozen; never edit.
   - `results.csv`: one row per option, decisions blank.
   - `README.md`: from the template.
2. Write the round's `README.md` **before** assessing anything: the goal, the exact cutoff
   criteria, and the method. Criteria must be testable ("has native iOS and Android apps"), not
   impressions ("feels dated"). Get the user's agreement on the criteria.
3. Fill in `results.csv`. For every option:
   - `decision`: `keep` or `cut`.
   - `criterion`: the id of the criterion that caused a cut (for example `C2`). Required for cuts.
   - `reason`: one plain sentence. Required for cuts.
   - `evidence_url`: the page that supports the decision. Expected for cuts.
   - `checked_on`: the date you checked, as YYYY-MM-DD.
4. Write the results summary in the round's `README.md`.
5. Stop and ask the user to approve the round. Only after they say yes: set `Status: approved`
   in the round's `README.md`, record who approved and when, then run
   `python3 scripts/assess.py apply NN` followed by `python3 scripts/assess.py build`.
6. Update `STATE.md`.

A large round can span several sessions. Rows with a blank `decision` are the remaining work;
say in `STATE.md` how far you got.

## Rules

- **Never delete a row** from `data/options.csv`, and never add one. The list of options was
  fixed in round 0. Eliminated options stay, with their status changed. If a genuinely new
  option turns up, record it under "Late additions" in `STATE.md` and ask the user.
- **Never edit `data/options.csv` by hand.** Decisions go in a round's `results.csv`; `apply`
  copies them to the master list.
- **Never edit a finished round.** If an earlier cut was wrong, say so in `STATE.md` under
  "Reinstatement requests" and ask the user. Do not quietly reverse it.
- **Do not cut on missing information.** If you cannot find out whether an option meets a
  criterion, keep it and say "could not verify" in `reason`. Cut only on evidence.
- **Verify against the vendor's or project's own site**, not memory. Products in this market are
  renamed, acquired and shut down often.
- **Run `python3 scripts/assess.py build` before finishing.** It validates everything and stops
  with a list of problems if the files disagree with each other.
- **Do not hand-edit `docs/`** apart from `docs/_config.yml`.
- Leadership readers are not technical. Summaries in round READMEs should be in plain language.

## Option tracks

Each option belongs to one track (`track` column):

- `commercial`: a product F3 would buy or subscribe to.
- `open-source`: software F3 would host or have hosted.
- `build`: a building block for developing our own app. These are ingredients, not finished
  options. A "build" candidate in the final short list will be a combination of them (for
  example a chat SDK plus an app framework), so compare build approaches, not single parts.
- `discontinued`: products that had already shut down when research was done. Listed so nobody
  proposes them again.

## End of every session

Update `STATE.md`: what you did, what is unfinished, and the single next step. Write it for a
reader who knows nothing about this session.
