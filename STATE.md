# Current state

Last updated: 2026-12-28

## Where things stand

- **Round 0 (research) is complete.** 871 options were catalogued: 344 commercial, 222 open
  source, 272 build-it-yourself building blocks, and 33 that had already been discontinued.
  838 entered round 1.
- **Round 1 (hard requirements) is complete.** The user approved it on 2026-12-21, including the six
  rule readings in its `README.md`. 496 options cut, 342 kept: 148 products and chat engines, and
  194 building blocks and app frameworks. Applied to `data/options.csv`.
- **Round 2 (fit) is complete.** The user approved it on 2026-12-21. 126 options cut, 216 kept: 12 products
  (22 listings, because some are listed more than once) and 194 building blocks and app frameworks. Applied
  to `data/options.csv`.
- **Scope decided (2026-12-20):** the assessment chooses the engine behind the Commz tab of
  F3's own app (codename Convergence, built with Expo), not a separate app for members. No
  interim off-the-shelf app is being considered. See "Scope" in `criteria.md`.
- **The hard requirements are agreed (2026-12-21):** C1 to C21 in `criteria.md`, with C2 and C6
  withdrawn. C14 (data ownership) is flagged for the user, never cut on. C18 (message search) was
  added after round 1 and checked in round 2, step 1. C19 and C20 are the agreed round 2
  cutoffs.
- The Facts are filled in. There is no budget ceiling, volunteer-time limit or deadline: the user
  reviews each option's cost (W2) and effort to run (W3) instead.
- **The parity list is agreed (2026-12-21):** `parity.md` has features with priorities and target
  releases, for weighted criterion W1. On 2026-12-22 the user added P59 (default
  notifications set by F3 for each member) as a Must for 1.0, which makes 55 features. Members' own per-channel
  settings (P19) stay Later. Rounds 1 and 2 were not reopened.
- **The round 3 rules are agreed (2026-12-22):** see "Round 3 rules" and W4 (room for sudden growth) in
  `criteria.md`. Round 3 is in progress on branch `round-03-finalists`
  with a draft pull request.

## Next step

**Finish the round 3 write-ups.** `rounds/03-finalists/README.md` shows which entries are done. Write each one from
`assessments/_template.md`, estimate work from `rounds/03-finalists/work-guide.csv`, and have a second reviewer
check the key facts. Zulip, Discourse and Matrix are written. The user decided on 2026-12-22 that Discourse
will not be a finalist, for fit and work (W1), not for a failed requirement. F3 building its own is also
written (2026-12-28): 510 to 810 days. The other six wait for vendor replies, which the user passes on.

Round 3 has nine entries: Stream Chat, CometChat, Sendbird Chat, TalkJS, Mattermost, Rocket.Chat, Zulip,
Discourse, and Matrix (Synapse, Tuwunel, Continuwuity and Zendrite compared as one entry). F3 building its own
chat (`assessments/build-f3-native.md`) is always a finalist (rule 12). What round 3 must settle for each is in
`rounds/02-fit/README.md`, "Step 3".

The plan is:

1. **Round 2, fit.** Done.
2. **Round 3, deep assessment.** Write `assessments/<id>.md` for each survivor, including cost
   at F3's scale, and pick finalists of each kind in round 3 rule 12
   (`criteria.md`) for leadership.
3. **Recommendation.** One recommended option plus a runner-up, presented to leadership.

## Open questions for the user

- Review the 13 data ownership (C14) flags listed in `rounds/02-fit/README.md`, including Stream Chat,
  CometChat and Sendbird, and decide whether C14 becomes a knockout.
- Vendor questions were sent to Sendbird, TalkJS, Mattermost, Rocket.Chat, Stream and CometChat by 2026-12-22, by
  F3's tech team. Replies go to F3, not to this repo; ask the user for them. Do not commit quotes here. They
  were sent before W4 was added, so a question about sudden growth is held back as a possible follow-up.
- Some options appear twice because they belong to two tracks (for example Signal is listed as
  a consumer messenger and as open source). Each has its own id. Decide whether to merge them.

## Things known about the data

- 31 options have `link_check` set to `not-confirmed`: the link did not load on 2026-12-19 or
  no official site was found. Confirm these before relying on them.
- Parity, cost, upkeep and data ownership are recorded for the 85 products left in round 2
  (`rounds/02-fit/scored-options.csv`). Work days are planning estimates for comparison, not a schedule.
- Known gaps in the research are listed in `rounds/00-research/README.md`.

- To check in round 3: CometChat's Advanced plan searches only the newest messages, up to 25 per monthly user
  (50 on the plan above). At F3's size that is about 625,000 messages, or roughly two months.
  Source: https://www.cometchat.com/pricing, read 2026-12-21.

- Full message history (P49) is a Must for 1.0 (user, 2026-12-22; pull request 10, merged). Every write-up shows the cost of keeping all history. CometChat and Sendbird list only 6 months; the
  vendor questions already ask both for a price. Matrix and Zulip keep it with no limit on F3's own servers.
- To check in round 3: whether F3's server can set, for each member, which channels send alerts (P59). All 12
  products left have per-channel settings, but whether F3's server can set them is not confirmed.

- Round 2's notes ask for load tests of self-hosted options. Under round 3 rule 10 those happen after leadership
  chooses, not in round 3. F3 has no app yet to test with.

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
- 2026-12-21: The user decided that chat engines in the `build` track are assessed one by one in round 1 (rule in `CLAUDE.md`). Proposed C16.
- 2026-12-21: The user agreed C16. Created round 1 with its cutoff criteria and method; nothing assessed yet.
- 2026-12-21: Assessed all 838 options for round 1 in two passes plus a blind sample. Awaiting approval.
- 2026-12-21: The user required that one channel can hold all of F3's members. Added C17, tested at 30,000 active members (the user's choice), and cut four options on it.
- 2026-12-21: The user approved round 1. Applied it to the master list.
- 2026-12-21: The user moved message search to 1.0 as a hard requirement (C18; search built by F3 counts), set custom emoji to Later, and dropped collecting dues (P28), no-code workflows (P43), AI summaries (P44) and Slack history import (P52). They then agreed the rest of `parity.md`. No assessment work.
- 2026-12-21: The user agreed the round 2 rules, recorded in `criteria.md` with C19 and C20. Round 2 not created yet.
- 2026-12-21: Created round 2 and finished step 1. Message search cut nothing; the second look cut 38 of 49 unverified options.
- 2026-12-21: Scored the remaining products on 37 features, cut six more, and added cost, upkeep and data ownership. 85 products are ranked; awaiting the user's choice for round 3.
- 2026-12-21: The user chose the suggested nine for round 3, with the reasonable Matrix servers compared as one entry. Recorded a decision and reason for every option; awaiting approval of the round.
- 2026-12-21: The user approved round 2. Applied it to the master list.
- 2026-12-21: Drafted vendor questions for the user to review. Nothing sent.
- 2026-12-22: Recorded the agreed round 3 rules, W4 (sudden growth) and P59 (notification defaults set by F3). The user agreed not to re-run rounds 1 or 2.
- 2026-12-22: Created round 3 with its rules, work guide and write-up template. Started Zulip, Discourse and Matrix.
- 2026-12-22: Wrote the detailed looks at Zulip, Matrix (Synapse suggested) and Discourse, with a side-by-side table. Asked the user whether Discourse meets C7.
- 2026-12-22: The user pointed out that Discourse's forum API is documented. C7 is no longer used against Discourse. The user chose not to make it a finalist.
- 2026-12-22: The user raised full message history (P49) from Important to Must, in its own pull request (10).
- 2026-12-28: The user added round 3 rule 12: the finalists must include a pure SaaS, a SaaS with a self-hosted option, a self-hosted open source option, and F3 building its own. One vendor can fill the first two.
- 2026-12-28: Rewrote F3 building its own as a full round 3 write-up (510 to 810 days, about $11,100 a year), with a second reviewer's separate estimate. Added rule 12 to the round page.
- 2026-12-28: Checked message search for every entry (round 3 page, "Message search"). Mattermost probably needs a separate search server. Rocket.Chat can search several rooms, but only with a beta setting. All entries can search more than one channel.
- 2026-12-28: The user added C21: message search must cover more than one channel at a time. All 12 products left meet it, Rocket.Chat only through a beta setting.
