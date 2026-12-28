# F3 builds its own chat: detailed look

Round 3 write-up. Checked on 2026-12-28. Work days are planning estimates for comparing options, not a schedule.
Based on F3's code, the Convergence plan and published documentation. Nothing was built or tested. Under round 3 rule 12 this
is always a finalist. It has no row in `data/options.csv`.

## At a glance

| Question | Answer |
|---|---|
| What it is | F3 writes its own chat: channels, messages, search, alerts and moderation, stored in F3's own database. No chat vendor is involved. |
| Who runs the servers | F3 |
| Work for F3 before 1.0 | About 510 days, if shared groundwork is counted once. Up to about 810 if every feature is counted on its own. |
| Yearly cost at 25,000 members | About $11,100 for hosting (estimate), including a standby database. No licence fee. |
| Upkeep | High. F3 fixes every fault and security problem itself. |
| Does F3 own the data (C14)? | Yes |
| Proven at F3's size? | No. It does not exist yet. The main parts it would use look able to handle it. |
| Room for sudden growth (W4) | Likely, by adding servers. It depends on how well F3 builds it. |
| Biggest strength | Exactly the features F3 wants, and no vendor that can raise prices, change terms or close. |
| Biggest risk | The most work of any option, and it relies on a few volunteers staying to finish and maintain it. |

## What F3 would have to build

| Part | Choice | Days | Why (link) |
|---|---|---|---|
| Missing 1.0 features | 1 at 60 days, 12 at 15 days, 12 at 3 days | 276 | All 25 features in the table below. P20, P51 and P55 are counted in the rows under this one. |
| Chat screens | api | 180 | No maintained kit covers F3's needs. See "Chat screens". |
| Sign-in | easy | 3 | Members already sign in with F3's own service. |
| Channel membership | easy | 3 | F3's own database decides who is in each channel. |
| Posts from F3's systems | easy | 3 | F3 designs the message, so workout data and buttons fit from the start. Includes P20. |
| Phone alerts | hard | 30 | F3 works out who to alert and sends every alert. Includes P55. |
| Server setup | medium | 15 | A live-update server and a small Redis store, plus staging. F3 already runs a Postgres database. |
| **Total** | | **510** | |

Features wanted for 1.0 if possible (P11, P32, P53, P56) would add about 24 days.

### Why this differs from round 2's 750 days

Round 2 gave every feature its full size as if it were built alone, and left out the screens. That was fair for ranking many
products quickly, but it counts the same groundwork several times. Once channels exist, a direct message is a channel with two
people in it.

| Way of counting | Features | Screens and the other parts | Total |
|---|---|---|---|
| Round 2 method | about 750 | not counted | about 750 |
| Round 3 parts, every feature at full size | 576 | 234 | **810** |
| Round 3 parts, shared groundwork counted once | 276 | 234 | **510** |

**The lower figure is a judgement, and the least certain estimate in this round.** A product's missing features are few, so there
is little to misjudge. Here, everything is missing. Use 510 to 810 as the range, not 510 alone. A second reviewer sized
the features separately before seeing ours and got 276 days. Our first figure was 228. We raised four sizes after that
review, which brings ours to the same total. Neither total includes load tests, a security review, or fixing problems that show up only with thousands of real
members. The reviewer would add 30 to 60 days for those.

### What F3 already has

Read from the `main` branch of `F3-Nation/f3-nation` on 2026-12-28:

- **Useful:** member accounts and sign-in, roles, the org tree from AO to Nation, workouts and attendance, and photo upload with resizing.
  That photo storage is for public pictures such as logos. Photos in private channels need new, protected storage.
- **Missing:** no tables for channels, messages or phones, no live updates and no phone alerts. The
  [Convergence plan](https://github.com/F3-Nation/f3-nation/blob/convergence_project_plan/planning/convergence/02-monorepo-gap-analysis.md) says the same.

### Live updates

New messages must appear at once. F3's API runs as several separate copies, so a shared service has to pass messages between them.

| Route | Cost | Notes |
|---|---|---|
| Centrifugo, run by F3 | Servers only | **Basis for the estimate.** Open source ([Apache 2.0](https://github.com/centrifugal/centrifugo)). Its library [works in React Native](https://github.com/centrifugal/centrifuge-js), it [resends missed messages](https://centrifugal.dev/docs/getting-started/introduction), and it [spreads over several servers](https://centrifugal.dev/docs/server/engines) using Redis. |
| Pusher Channels | [$299 a month](https://pusher.com/channels/pricing/) for up to 5,000 connected | Less to run, but a vendor again. Limit of 10 million messages a day. If each delivery to each phone counts, a busy day could pass that. How it counts was not confirmed. |
| Ably | About $1,549 a month at 25,000 members | From its [price list](https://ably.com/pricing): $349 if paid yearly, plus $0.05 for each member over 1,000. |

Centrifugo's phone alerts are [only in its paid version](https://centrifugal.dev/docs/pro/overview). F3 would send alerts itself, so it does not need that.

### Chat screens

Two open source kits were checked. Neither is a safe base:

- [Gifted Chat](https://github.com/FaridSafi/react-native-gifted-chat) is in maintenance mode, with no new features. Its page lists reactions and a message view, but
  no channel list, unread counts, search or mention picker.
- [Flyer Chat](https://github.com/flyerhq/react-native-chat-ui) says it is not maintained.

F3 could copy parts of either to save some time. The same is true for Zulip and Matrix, so all are estimated the same way.

## Default notifications set by F3 (P59)

**Yes.** The settings would be in F3's own database, next to the attendance records that show which AOs a member attends often.
F3 can set and change them for any member and channel. Nothing about this depends on a vendor.

## Cost

Hosting is an **estimate** from the same Google Cloud Iowa prices as the Matrix write-up, checked 2026-12-22, plus the Redis price,
checked 2026-12-28. The server sizes are a judgement.

| Cost | Pilot (500 monthly active members) | Today (25,000) | Planning figure (30,000) | Source and date |
|---|---|---|---|---|
| One-time: purchase, licence or setup fee | $0 | $0 | $0 | F3's own code |
| Yearly: licence or subscription | $0 | $0 | $0 | F3's own code and open source parts |
| Yearly: hosting, storage and bandwidth | $1,700 | $10,400 | $10,600 | Estimate; arithmetic below |
| Yearly: add-ons needed (staging) | $700 | $700 | $700 | Estimate |
| Nonprofit discount, if any (already applied above?) | Not checked | Not checked | Not checked | Google's nonprofit offers were not checked |
| **First-year total** | **$2,400** | **$11,100** | **$11,300** | Estimate |
| **Three-year total** | **$7,300** | **$34,400** | **$35,200** | Estimate; stored photos grow each year |

**Arithmetic for 25,000 members** (8,760 hours a year):

| Item | Sum | A year |
|---|---|---|
| Two servers for the chat API and live updates, 4 cores and 16 GB each | 2 × [$0.13402](https://cloud.google.com/products/compute/pricing/general-purpose) an hour | $2,348 |
| Database with a standby copy, 4 cores and 16 GB | (4 × [$0.0826](https://cloud.google.com/sql/pricing) + 16 × $0.014) an hour | $4,857 |
| Database disk (200 GB) and backups (400 GB) | As in the Matrix write-up | $1,200 |
| Redis with a standby copy, 1 GB | [$0.064](https://cloud.google.com/memorystore/docs/redis/pricing) an hour | $561 |
| Server disks, 200 GB | As in the Matrix write-up | $240 |
| Load balancer | As in the Matrix write-up | $219 |
| Photo storage, year 1 | As in the Matrix write-up | $192 |
| Data sent to phones | As in the Matrix write-up | $770 |
| Staging | As in the Matrix write-up | $707 |
| **Total** | | **$11,094** |

- Round 2's rougher figure was $3,000 to $7,000 a year. This one adds a standby database, staging and data sent to phones.
- The 30,000 column multiplies photos and data by 1.2. The pilot uses one server, as in the Matrix write-up.
- Keeping all message history (P49) costs nothing extra beyond disk space.
- Sharing F3's existing database would cost less, but a busy chat morning could then slow the map and the Slackbot.
- **What drives the price:** how many people are connected at once, and photos. No contract and no overage charge, unless F3 pays
  for a live-update service.

**The real cost is people's time,** which this table does not show.

## Effort to run

All hours are estimates.

| Work | Estimate | Basis |
|---|---|---|
| Initial setup, staging and production (hours) | About 120 | The 15 days in the work table, at 8 hours |
| Routine upkeep: updates, backups, monitoring (hours a month) | 15 to 25 | Servers, plus fixing faults, phone system changes and spam or abuse problems in F3's own code |
| Major upgrades (hours each, how often) | 8 to 16, about once a year | PostgreSQL, Redis and live-update server upgrades |
| Who responds if it fails at 5:30 AM (F3 or the vendor) | F3 | No vendor or outside community knows this code |
| Skills needed (for example Kubernetes, PostgreSQL, Elixir) | TypeScript, React Native, PostgreSQL, live updates, phone alerts | F3's API and database already use TypeScript and PostgreSQL |
| Servers or services F3 must run | Chat API, live-update server, Redis, PostgreSQL, alert sender, photo storage | Work table |

## Data ownership

- **(a) Ownership in the terms:** met. No vendor has a claim on the content.
- **(b) Full export at any time:** met. F3 has the whole database and all files.
- **(c) Vendor deletes its copy:** does not apply. No vendor holds one.
- **(d) No advertising or AI training use:** met.

Alerts still pass through Apple and Google. F3 can choose to leave the message text out of them.

## Support and staying power

- **Who is behind it:** F3's volunteer tech team. No paid staff.
- **If a vendor closes:** not a risk for the chat itself. Centrifugo is open source, so F3 could keep running it or replace it.
- **If the people leave:** this is the real risk. With Matrix or Zulip, outside developers keep fixing the software. Here nobody else
  would. F3 would need at least two or three people who know the code, for as long as chat is used.
- **App store rules fall on F3 with any engine,** but here F3 builds every part. Apple asks for [filtering, reporting, blocking and
  published contact details](https://developer.apple.com/app-store/review/guidelines/). Google asks for [terms members accept, reporting and blocking](https://support.google.com/googleplay/android-developer/answer/9876937).

## Size and growth

**30,000 members in one channel, 4,000 connected.** No published example was found of a small team's own chat with a channel this
size. The parts look able to do it:

- **Live updates:** a 2020 test by Centrifugo's makers held [one million connections](https://centrifugal.dev/blog/2020/02/10/million-connections-with-centrifugo). It
  used the library inside Centrifugo, in ideal conditions, so it shows headroom, not proof.
- **Messages:** F3's estimate is 10,000 to 20,000 messages a day, which is small for a Postgres database.
- **Search:** Postgres has [built-in text search](https://www.postgresql.org/docs/current/textsearch-indexes.html) with indexes made for it.
  F3 would have about 18 to 36 million messages after five years, and speed at that size is untested. F3 could keep it fast by
  searching a member's own channels and recent messages first, and add a small search server later if needed.
- **Phone alerts:** Expo's service sends [up to 600 a second](https://docs.expo.dev/push-notifications/sending-notifications/), so alerting all 30,000 takes about 50 seconds. Google's
  own service allows [600,000 a minute](https://firebase.google.com/docs/cloud-messaging/throttling-and-quotas). P59 means most messages alert far fewer people.

**The design matters more than the parts.** F3 must avoid writing one record for each member every time someone posts. In a
30,000-member channel that would be 30,000 records a message.

**60,000 members, 8,000 connected (W4):** add servers and move to a larger database, with a short restart. If F3 used Pusher
instead, it would need the [$499 a month](https://pusher.com/channels/pricing/) plan.

## Proven and unproven

- **Proven:** F3 has the accounts, roles and org tree. The open source parts exist and are maintained.
- **Not proven:** the work estimate, a channel of 30,000, and whether enough volunteers would commit to building and then maintaining it.

## Open questions

- How many volunteers would commit to this, and for how long after launch?
- Would F3 accept a paid live-update service to cut upkeep?
- Could F3 launch with fewer features? That would shrink this option more than any other.

## Feature table

Every feature is level F by definition. "Alone" is the size used in round 2. "Shared" counts groundwork once.

| Id | Feature | Level | Alone | Shared | Note |
|---|---|---|---|---|---|
| P1 | Channels | F | L | L | Carries the groundwork: storage, live updates, catching up after a lost signal, unread counts |
| P2 | Threads | F | L | M | Replies point to a parent message |
| P3 | Direct messages | F | M | M | A private channel with two people, plus finding people and rules on who may write to whom |
| P4 | Group direct messages | F | M | S | The same, with more people |
| P5 | Reactions | F | M | S | |
| P7 | Mentions | F | M | M | Feeds unread counts and alerts |
| P8 | Alert everyone | F | M | S | Built on mentions and roles |
| P12 | Edit and delete own messages | F | M | S | |
| P13 | Basic rich text | F | M | S | |
| P18 | Message search | F | L | M | Postgres text search, limited to channels the member can see |
| P20 | Posts with buttons | F | L | counted above | In "Posts from F3's systems" |
| P29 | Photos | F | M | M | Private photos need protected storage, which F3 does not have |
| P35 | Roles | F | M | M | F3's roles must be turned into channel permissions down the org tree |
| P36 | Approve and remove members | F | M | M | |
| P37 | Control who can post | F | M | S | |
| P38 | Admins edit or delete posts | F | M | S | |
| P39 | Report content | F | M | M | Includes a review queue |
| P40 | Block a person | F | M | M | Must apply to messages, alerts and search |
| P41 | Profiles | F | S | S | F3 has the member records |
| P45 | Invite links | F | M | S | |
| P46 | Public, private and invite-only | F | M | M | One set of access rules used everywhere |
| P47 | Visitors see some content | F | M | M | Access without signing in needs its own careful rules |
| P48 | Several regions | F | M | S | One account and database already cover every region |
| P49 | Full history | F | L | S | F3 simply does not delete it |
| P51 | Phone and web | F | L | counted above | In "Chat screens" |
| P54 | Channels above region level | F | L | M | The org tree exists. The work is making very large channels fast |
| P55 | Notification choice | F | L | counted above | In "Phone alerts" |
| P59 | Default notifications | F | S | S | Added after round 2 |
| P11 | Pinned messages (if possible) | F | M | S | Not in the total |
| P32 | Video clips (if possible) | F | M | M | Not in the total |
| P53 | Lists and quotes (if possible) | F | M | S | Not in the total |
| P56 | Animated GIFs (if possible) | F | M | S | Not in the total |
