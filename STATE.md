# Current state

Last updated: 2026-12-20

## Where things stand

- **Round 0 (research) is complete.** 871 options were catalogued: 344 commercial, 222 open
  source, 272 build-it-yourself building blocks, and 33 that had already been discontinued.
  838 remain in consideration.
- No trimming round has started.
- `criteria.md` is a draft. F3 has not yet agreed its requirements.

## Next step

Agree F3's requirements with the user and write them into `criteria.md`. The open questions are
listed there. Do not start round 1 until the hard requirements are agreed.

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
  or three complete build approaches against the surviving products later. Confirm or change.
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
