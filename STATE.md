# Current state

Last updated: 2026-12-21

## Where things stand

- **Round 0 (research) is complete.** 871 options were catalogued: 344 commercial, 222 open
  source, 272 build-it-yourself building blocks, and 33 that had already been discontinued.
  838 remain in consideration.
- No trimming round has started.
- **Scope decided (2026-12-20):** the assessment chooses the engine behind the Commz tab of
  F3's own app (codename Convergence, built with Expo), not a separate app for members. No
  interim off-the-shelf app is being considered. See "Scope" in `criteria.md`.
- **The hard requirements are agreed (2026-12-21):** C1 to C15 in `criteria.md`, with C2 and C6
  withdrawn. C14 (data ownership) is flagged for the user, never cut on.
- The Facts are filled in. There is no budget ceiling, volunteer-time limit or deadline: the user
  reviews each option's cost (W2) and effort to run (W3) instead.
- `parity.md` (draft) lists 58 features with draft priorities and target releases, for weighted
  criterion W1. The user is reviewing the priorities. Round 1 does not need them.

## Next step

Get the user's answer on how round 1 treats the `build` track (first open question below). Then
start round 1 on a new branch from `main`, once the pull request that agreed the requirements is
merged: `python3 scripts/assess.py new-round hard-requirements`.

Expect C7 ("can sit behind F3's own app") to cut most of the commercial track, since most of
those products work only through their own apps.

After that, the suggested plan (not yet agreed with the user) is:

1. **Round 1, hard requirements.** Cut anything that fails a must-have or is abandoned. Expect
   this to remove most of the list.
2. **Round 2, fit.** Score the survivors on parity (W1) and record cost (W2) and effort to run
   (W3) for the user to review; cut the weak ones.
3. **Round 3, deep assessment.** Write `assessments/<id>.md` for each survivor, including cost
   at F3's scale, and pick the short list for leadership.
4. **Recommendation.** One recommended option plus a runner-up, presented to leadership.

## Open questions for the user

- How should round 1 treat the `build` track? The default in `CLAUDE.md` keeps all 272 rows
  untouched, but it was written before the engine-only scope. Some rows are now real candidates
  for the engine, above all the 33 in "Commercial chat SDKs and APIs" (path C) and the complete
  chat backends among the 43 in "Open source backends, SDKs and UI kits" (path B). Proposed:
  assess those one by one in round 1 like any other option, and keep the remaining building
  blocks for path (A). Also decide what to do with the 28 app frameworks, since Convergence has
  already chosen Expo.
- Some options appear twice because they belong to two tracks (for example Signal is listed as
  a consumer messenger and as open source). Each has its own id. Decide whether to merge them.

## Things known about the data

- 31 options have `link_check` set to `not-confirmed`: the link did not load on 2026-12-19 or
  no official site was found. Confirm these before relying on them.
- Links were checked only for loading. No option has been assessed for features, cost or fit.
- Many association, church and sports tools in the commercial track may offer only
  announcements or forums, not real chat.
- Known gaps in the research are listed in `rounds/00-research/README.md`.

## Late additions

None.

## Reinstatement requests

None.

## Session log

- 2026-12-19: Researched the market, built this repo, recorded round 0.
- 2026-12-20: Added the site link to the README and search, filter and sort to the all-options page. No assessment work; the next step is unchanged.
- 2026-12-20: Protected `main` and moved all work to pull requests (see CLAUDE.md). No assessment work; the next step is unchanged.
- 2026-12-20: Read the Convergence planning documents and the Slackbot; recorded the engine-only scope; drafted Facts and hard requirements in `criteria.md` (not agreed).
- 2026-12-20: Measured F3's size and growth from read-only production database queries and estimated message volume from the DOCO Slack workspace; added to Facts in `criteria.md`.
- 2026-12-20: Added a second region (Front Range) to the message-volume sample; estimate is about 10,000 messages and 10,000 reactions a day, up to 20,000 each.
- 2026-12-20: Added `parity.md` (Slack and Band feature checklist) and weighted criterion W1 for parity; build now publishes it.
- 2026-12-21: Removed the deadline question from Facts at the user's direction; timing will come from a later "1.0 release plan" for leadership.
- 2026-12-21: Withdrew C6 (budget ceiling); added W2 (cost), W3 (effort to run) and C14 (data ownership, flag only), with cost and effort tables in `assessments/README.md`.
- 2026-12-21: Added the F3 tech leads' requests: C15 (channels not locked to one group), changes to C3, C9, C11 and C12, target releases and P53 to P58 in `parity.md`. Traced in `criteria.md`.
- 2026-12-21: The user agreed all open hard requirements. Raised a new question about how round 1 treats the `build` track.
