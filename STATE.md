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
- `criteria.md` holds a first-pass draft of Facts and hard requirements (C1 to C15, C2
  and C6 withdrawn), taken from the Convergence planning documents and the current Slackbot. Only C10
  (F3's server can post under a member's name, with custom data) is agreed, as a knockout.

## Next step

Review the first-pass draft in `criteria.md` with the user and agree or change each
open hard requirement. The Facts are filled in. Budget and volunteer time will not get a fixed
figure: the user reviews each option's cost (W2) and effort to run (W3) instead. Data ownership
(C14) is flagged for the user, not cut. Do not start round 1 until the hard requirements
are agreed.

`parity.md` (new, draft) lists 58 features with draft priorities and target releases, for weighted
criterion W1 in later rounds. Its priorities also need the user's agreement, ideally with input
from regional leaders.

Expect C7 ("can sit behind F3's own app") to cut most of the commercial track, since most of
those products work only through their own apps.

After that, the suggested plan (not yet agreed with the user) is:

1. **Round 1, hard requirements.** Cut anything that fails a must-have or is abandoned. Expect
   this to remove most of the list.
2. **Round 2, fit.** Score the survivors against the weighted criteria; cut the weak ones.
3. **Round 3, deep assessment.** Write `assessments/<id>.md` for each survivor, including cost
   at F3's scale, and pick the short list for leadership.
4. **Recommendation.** One recommended option plus a runner-up, presented to leadership.

## Open questions for the user

- How should the `build` track be handled? Its 272 entries are building blocks, not finished
  options. The default in `CLAUDE.md` is to carry them through round 1 untouched and compare two
  or three complete build approaches against the surviving products later. With the engine-only
  scope, a build approach is path (A) in `criteria.md`. Confirm or change.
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
