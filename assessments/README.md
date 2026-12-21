# Assessments

One file per option that reaches the deep-assessment round, named `<id>.md` after its id in `data/options.csv`. Build approaches are named `build-<name>.md`. Empty until then.

Each assessment includes the Slack and Band parity table from `parity.md` ("Assessment table template"), scored for that option.

## Cost and effort tables

F3 has no budget ceiling and no fixed amount of volunteer time to test options against. The user
decides after seeing the figures, so every option that passes the hard requirements needs both
tables below, filled in the same way so options can be compared side by side.

Rules for both:

- Give a source link and the date checked for every figure. Mark your own estimates "estimate"
  and say how you got them.
- If a vendor does not publish a price, write "quote needed" and what would have to be asked. Do
  not guess, and do not contact a vendor without the user's approval.
- Do not cut or score an option on cost or effort until the user has reviewed the figures.

### Cost (W2)

| Cost | Pilot (500 monthly active members) | Today (25,000) | Planning figure (30,000) | Source and date |
|---|---|---|---|---|
| One-time: purchase, licence or setup fee | | | | |
| Yearly: licence or subscription | | | | |
| Yearly: hosting, storage and bandwidth | | | | |
| Yearly: add-ons needed (push, moderation, support plan, staging) | | | | |
| Nonprofit discount, if any (already applied above?) | | | | |
| **First-year total** | | | | |
| **Three-year total** | | | | |

Also note what drives the price (monthly active members, peak connections, messages, storage),
what happens on going over a limit, and the shortest contract. Use the message and reaction
volumes in `criteria.md`, "Size of F3". Reactions are about as frequent as messages.

### Effort to run (W3)

| Work | Estimate | Basis |
|---|---|---|
| Initial setup, staging and production (hours) | | |
| Routine upkeep: updates, backups, monitoring (hours a month) | | |
| Major upgrades (hours each, how often) | | |
| Who responds if it fails at 5:30 AM (F3 or the vendor) | | |
| Skills needed (for example Kubernetes, PostgreSQL, Elixir) | | |
| Servers or services F3 must run | | |

This covers running the engine. Time to build features on top of it is recorded separately in
the parity table.
