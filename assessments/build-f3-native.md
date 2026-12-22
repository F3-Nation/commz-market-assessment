# F3 builds its own chat

Scored in round 2 for comparison with the products and chat engines (path A in `criteria.md`, "Scope"). It
has no row in `data/options.csv`.

## What it means

F3 would keep channels, messages, reactions and unread counts in its own Postgres database, serve them
through its own API, and add a live-update layer so new messages appear at once. F3 would also write the
push, search and moderation parts. No chat vendor would be involved.

## Parity score

By definition every feature scores **F** (F3 builds it), so only the effort matters. Using the same
planning estimates as every other option (`rounds/02-fit/scoring-guide.csv`):

| Target release | Features | Estimated work days |
|---|---|---|
| 1.0 | 27 | about 750 |
| 1.0 if possible | 4 | about 60 |
| Later | 6 | about 90 |

**This is for comparing options, not a schedule.** It adds up each feature on its own. Several share the same
groundwork (channels, direct messages and group messages are nearly one thing), so the real figure is
probably lower. About 78 of the 750 days are roles, approvals, profiles, invites, visitor access and
following regions, which Convergence largely plans to build whichever engine is chosen. It also leaves
out fixing problems at scale, which chat engines have already done.

## Cost and effort to run

| Item | Estimate | Basis |
|---|---|---|
| Licences | $0 | F3's own code |
| Hosting, a year | $3,000 to $7,000 | Estimate: the "medium" class used for self-hosted options; a paid live-update service would add to it |
| Upkeep | High: more than 12 hours a month | Estimate: F3 fixes every fault and security problem itself, including at 5:30 AM |

## Data ownership

F3 holds all the data.

## Main strength and main risk

- **Strength:** exactly the features F3 wants, no vendor, and one database for workouts and chat.
- **Risk:** by far the most work of any option for a volunteer team, and F3 alone would have to keep it
  running as it grows.
