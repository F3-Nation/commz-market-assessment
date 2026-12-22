# Commz market assessment: instructions for every session

F3 Nation (a non-profit) is choosing a replacement for the Slack workspaces it uses for member
messaging. The options are a commercial product, open source software, or building our own.
This repo holds the whole assessment: every option researched, each round of trimming, and the
final recommendation. Work happens in separate sessions with no shared memory, so **the files in
this repo are the only source of truth.** Never rely on anything that is not written here.

## Start of every session

1. Set up your branch as described under "Branches and pull requests" below. Never work on
   `main`.
2. Run `python3 scripts/assess.py status`.
3. Read `STATE.md`. It says what is done, what is in progress, and the single next step.
4. Read `criteria.md` (and `parity.md` once rounds use weighted criteria).
5. If a round is in progress, read that round's `README.md`.

Do not read `rounds/00-research/source-list.md` or the `docs/` folder to find out where things
stand. The first is a historical record; the second is generated output.

## Branches and pull requests

Every change reaches `main` through a pull request, so there is a reviewable record of what
changed and why. `main` is protected: only the repo owner can merge, and a direct push is
rejected.

At the start of a session:

1. Run `git fetch origin`, then `gh pr list`.
2. If an open pull request already holds unfinished work (for example a round in progress),
   tell the user and continue on that branch: `git worktree add .claude/worktrees/<branch>
   <branch>`. Read `STATE.md` from that branch, not from `main`.
3. Otherwise start a new branch from the latest `main`:
   `git worktree add .claude/worktrees/<name> -b <name> origin/main`. Name it after the work
   (`round-01-hard-requirements`, `criteria`).

At the end of a session:

1. Run `python3 scripts/assess.py build`, update `STATE.md`, and commit.
2. Push the branch and open a pull request with `gh pr create`, or push to the existing one.
   Say in the description what changed and what the reviewer should look at. Give the user
   the link.
3. Never merge a pull request yourself. The user reviews and merges.
4. After a pull request is merged, remove its worktree and delete its branch.

Keep one pull request to one piece of work: a round, a change to `criteria.md`, or a tooling
change. A round that spans several sessions stays on one branch and one pull request until the
user approves the round. Do not start new work on top of an unmerged branch unless the user
asks; wait for the merge so `main` stays the single source of truth.

Pushing a branch does not change the public site. The site is rebuilt from `main`, so work is
published when the user merges.

## Where things live

| Path | What it is | Who edits it |
|---|---|---|
| `STATE.md` | Current state and the next step | You, at the end of every session |
| `criteria.md` | F3's requirements and weights | Only with the user's agreement |
| `parity.md` | Slack and Band features regions rely on, with ids `P1`, `P2`..., used for criterion W1 | Only with the user's agreement |
| `data/options.csv` | Every option and its current status. The master list | Only `assess.py apply` |
| `rounds/00-research/` | Frozen record of everything researched | Nobody. Never edit |
| `rounds/NN-slug/` | One folder per trimming round | You, while that round is a draft |
| `assessments/<id>.md` | Deep write-up of one surviving option | You, in later rounds |
| `docs/` | The public GitHub Pages site | Only `assess.py build` |
| `scripts/assess.py` | Tooling (standard-library Python) | Rarely |
| `scripts/site/head-custom.html` | The contents list and "Back to top" link on every page of the site. Built from the page's headings, so never write a contents list by hand | Rarely |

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
   - `decision`: `keep` or `cut`. In the final rounds also `shortlist` (goes to leadership) and
     `recommend` (the final pick); `apply` records these in the master list.
   - `criterion`: the id of the criterion that caused a cut (for example `C2`). Required for cuts.
   - `reason`: one plain sentence. Required for cuts. For a keep it is optional, except when
     the option is kept only for lack of evidence: then start it with "could not verify".
   - `evidence_url`: the page that supports the decision. Expected for cuts.
   - `checked_on`: the date you checked, as YYYY-MM-DD.
4. Write the results summary in the round's `README.md`.
5. Stop and ask the user to approve the round, with the round's pull request open so they can
   read the results there. Only after they say yes: set `Status: approved`
   in the round's `README.md`, record who approved and when, then run
   `python3 scripts/assess.py apply NN` followed by `python3 scripts/assess.py build`.
6. Update `STATE.md`.

A large round can span several sessions. Work through `results.csv` in file order, one category
at a time (the category of each option is in `input.csv`). Rows with a blank `decision` are the
remaining work; say in `STATE.md` which categories are done.

### Criteria ids

`criteria.md` is the one place criteria are defined. Ids there are permanent and never reused:
`C1`, `C2`... for hard requirements, `W1`, `W2`... for weighted criteria. A round's `README.md`
lists which of those ids the round applies, with the same wording. Do not invent a criterion in
a round; add it to `criteria.md` first, with the user's agreement.

### The build track in early rounds

The `build` track mixes chat engines with parts. In the hard-requirements round (user decision,
2026-12-21):

- **Chat engines are assessed one by one,** like any other option: every row in "Commercial chat
  SDKs and APIs", and any other `build` row that is itself a complete chat service or server,
  meaning it stores and delivers channel messages (for example `tinode-build` or
  `mattermost-server`). List the chosen ids in the round's `README.md`.
- **App frameworks** are checked against C16 only.
- **Everything else is a part.** Give it `keep` with the reason "building block; judged as part of
  a build approach", cutting it only if it is discontinued.

Complete build approaches (for example "chat toolkit X with app framework
Y") are written up as `assessments/build-<name>.md` in a later round and compared against the
surviving products there. They do not get rows in `data/options.csv`.

### Cost, effort and data ownership: report, do not cut

The user reviews these before they eliminate anything:

- **Cost (W2) and effort to run (W3):** record both for every option that passes the hard
  requirements, using the tables in `assessments/README.md`.
- **Data ownership (C14):** for an option that fails or partly fails, use `keep` with a reason
  starting "C14 flag:", say which part (a to d) fails, and give the evidence link. List every
  flagged option in the round's `README.md` for the user. If the user makes C14 a knockout,
  update `criteria.md` first.

### Slack and Band parity

`parity.md` lists the Slack and Band features regions rely on today. It is not used in the
hard-requirements round. From the first round that applies weighted criteria, score each option
against it as `parity.md` describes (levels E, B, F, X, ?; effort S, M, L), and include its
assessment table in every `assessments/<id>.md`. Feature ids are permanent and never reused.
Verify Band features in the Band help center where you can; band.us blocks automated readers,
so say "could not verify" rather than guessing.

### Options listed twice

A few products appear in two tracks with two ids (for example `signal` and
`signal-open-source`). Assess both the same way. Never cut one for being a duplicate.

### Links marked not-confirmed

Check these first. If the product turns out to be gone, cut it under the "still sold or
maintained" requirement with evidence.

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
  The one exception is C19 in round 2, agreed by the user.
- **Verify against the vendor's or project's own site**, not memory. Products in this market are
  renamed, acquired and shut down often.
- **Run `python3 scripts/assess.py build` before finishing.** It validates everything and stops
  with a list of problems if the files disagree with each other. Use
  `python3 scripts/assess.py check` to validate mid-session without rebuilding the site.
- **Set `Status: approved` and run `apply` together.** Between the two, validation fails on
  purpose; never end a session in that gap.
- **All work goes through a pull request.** Never commit to `main` or push to it. See
  "Branches and pull requests". The repo is public, so do not commit anything private.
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
reader who knows nothing about this session. Then commit, push, and open or update the pull
request as described under "Branches and pull requests".
