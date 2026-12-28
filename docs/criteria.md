# Requirements and criteria

**Status: hard requirements agreed by the user on 2026-12-21.** They can be used to cut options,
except C14, which is flagged for the user and never cut on. How the
survivors are ranked was agreed the same day ("Round 2 rules"). The rules for the detailed look were agreed on
2026-12-22 ("Round 3 rules").

## Scope: what this assessment chooses

F3 is building its own mobile and web app, codename **Convergence** (Expo, for iOS, Android and
web), inside the `F3-Nation/f3-nation` repo. Messaging ("Commz") is one of its four tabs. This
assessment chooses the **engine behind that tab**. It does not choose a separate app for members
to install. The user decided this on 2026-12-20 ("engine only"); no interim off-the-shelf app is
being considered.

The Convergence plan names three paths for the engine, to be settled in its decision record
ADR-0009:

- **(A) Build on F3's own systems:** F3's Postgres database and APIs plus a realtime layer.
- **(B) Self-host an open source chat server** (for example Matrix or Mattermost) behind the app.
- **(C) Use a managed chat service** that offers an SDK and API.

Sources: the Convergence planning documents on the `convergence_project_plan` branch of
`F3-Nation/f3-nation` (`planning/convergence/`, by evanpetzoldt), especially section 7 of
`02-monorepo-gap-analysis.md` and section 2.5 of `01-stage-feature-matrix.md`; and the current
Slackbot (`apps/slackbot` in the same repo).

## Facts

Known facts come from the Convergence plan unless noted. Blank answers are still needed from F3.

| Question | Answer |
|---|---|
| What must the members use? | The Convergence app (iOS, Android and web, built with Expo). The engine's own apps, if any, are not used. |
| Must it appear in the app stores under F3's own name? | Yes, as Convergence. Apple and Google require report, block and moderation tools for apps with member posts. |
| How do members sign in? | With their existing F3 account (F3's sign-in service at auth.f3nation.com). Members are identified by F3's own user id. |
| What F3 systems must it work with? | F3's Postgres database (users, the six-level org tree from AO up to Nation, workouts and attendance), F3's APIs, Google Cloud Storage, and the push notification pipeline Convergence will share with reminders and nudges. |
| Where does F3 run its software? | Google Cloud Run, with several stateless copies of the API running at once. |
| Who would run it? | F3's volunteer tech team. No paid staff named. |
| Which Slack plan do regions use? | Free, in every region and the nation (user, 2026-12-20): history visible for 90 days and deleted after a year, up to 10 apps. |
| Which regions are in scope? | Regions on Slack today and regions on Band or no chat tool. Slack regions move over one way, with no sync bridge. |
| Does Slack history need to be migrated? | No, and it is not a criterion (user, 2026-12-21). The Convergence plan lists importing Slack exports as an optional later item (M5), but no option is judged on it. Workout, Q and badge history already lives in F3's database and carries over. |
| Which messaging features does launch need? | Region channels, AO channels, workout preblast and backblast threads, one-to-one and group direct messages, reactions, mentions, image uploads, announcements, unread counts and push. Org-level rooms (Area to Nation) and following other regions come at nationwide launch (M4). |
| Which features are still undecided? | None. The user agreed a priority and target release for every feature in `parity.md` on 2026-12-21. |
| Are there separate test and live environments? | Required. Staging must be fully separate so test messages never reach real members. |
| When is the busiest time? | Around 5:30 to 6:30 AM local time nationwide, when workouts start and backblasts are posted. |
| How many members need accounts, now and in three years? | About 25,000 men posted at least once in the last 90 days (November 2026); about 107,000 people are linked to F3 Slack accounts and 115,000 user records exist. Plan for 25,000 to 30,000 monthly active members and up to 150,000 accounts in three years. See "Size of F3" below. |
| How many people might be using chat at the same moment at peak? | Estimate only: 2,000 to 4,000, from about 4,200 men posting on an average day and the 5:30 to 6:30 AM local peak spread across US time zones. See "Size of F3". |
| How many regions? | 580 active regions and 5,298 active AOs listed (December 2026). 333 regions and about 3,200 AOs posted at least one backblast in November. 383 regions are linked to a Slack workspace. |
| Is there a budget ceiling? | No figure will be set in advance (user, 2026-12-21). Leadership cannot give one. The user will judge prices once they can see each option's purchase and ongoing costs. See W2. |
| How much volunteer time is available to run and upgrade a server? | No figure will be set in advance (user, 2026-12-21). The user will judge once they can see the time each option needs. See W3. |
| Any data ownership requirements? | F3 leadership would most likely require F3 to own all of its data (user, 2026-12-21). See C14. No data-location requirement has been raised. |
| Is there a deadline? | No (user, 2026-12-21). The team is all volunteers and does not commit to dates. Later, F3 leadership will be offered a "1.0 release plan" with a timeline estimate, and can approve it or remove content to shorten it. Do not cut or score an option on a delivery date; do record build effort, which feeds that estimate. |

### Size of F3

Read-only queries against F3's production database on 2026-12-20. Counts are for each calendar
month of 2026; December covers only the 1st to the 19th. Only totals were read, no member
details.

| Month | Regions listed | AOs listed | Regions posting backblasts | AOs posting backblasts | Men posting (month) | Men posting (last 90 days) | Backblasts | Preblasts | FNGs | Slack workspaces linked |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-01 | 502 | 3,854 | 274 | 2,468 | 16,791 | 21,307 | 17,656 | 7,421 | 1,572 | 179 |
| 2026-02 | 512 | 4,143 | 283 | 2,626 | 16,674 | 21,209 | 16,645 | 9,348 | 1,380 | 242 |
| 2026-03 | 518 | 4,396 | 290 | 2,835 | 17,525 | 21,797 | 17,850 | 13,706 | 1,712 | 295 |
| 2026-04 | 525 | 4,556 | 293 | 2,907 | 18,118 | 22,511 | 17,745 | 16,144 | 1,967 | 308 |
| 2026-05 | 532 | 4,683 | 303 | 3,019 | 18,821 | 23,369 | 17,715 | 16,736 | 2,236 | 321 |
| 2026-06 | 542 | 4,787 | 306 | 3,037 | 19,002 | 24,235 | 18,539 | 17,166 | 2,503 | 331 |
| 2026-07 | 550 | 4,893 | 317 | 3,099 | 19,467 | 24,877 | 19,531 | 17,839 | 2,439 | 344 |
| 2026-08 | 561 | 5,004 | 323 | 3,159 | 20,465 | 25,467 | 19,528 | 18,327 | 2,595 | 354 |
| 2026-09 | 570 | 5,112 | 332 | 3,188 | 20,089 | 25,795 | 19,278 | 18,439 | 2,022 | 365 |
| 2026-10 | 571 | 5,175 | 331 | 3,199 | 19,939 | 25,730 | 19,772 | 19,106 | 1,953 | 373 |
| 2026-11 | 575 | 5,247 | 333 | 3,203 | 19,324 | 25,228 | 18,516 | 18,042 | 1,604 | 378 |
| 2026-12 (to the 19th) | 580 | 5,298 | 333 | 3,115 | 17,632 | 24,136 | 12,544 | 13,517 | 949 | 383 |

How to read it:

- **"Listed" counts** are regions and AOs that exist and are active today, by the month they were
  created. **"Posting" counts** are those with at least one backblast logged that month, a
  better measure of real activity.
- **User records are not members.** User records rose from 51,500 to 115,400 during the year, but
  most of the rise (January to March) came from Slack workspaces joining F3 Nation's system
  (179 to 383), not from new men. Men posting is the reliable measure.
- **Posts per man:** about 6.5 posts a month (126,000 attendance records from 19,300 men in
  November), so about 4,200 men post on an average day.

#### Growth

- **Organic growth is about 5% a year.** In the 255 regions that posted in both November 2025 and
  November 2026, men posting rose from 16,563 to 17,409 (+5.1%). In the 268 regions active in
  both January and November 2026, it rose 6.6%.
- **The platform is growing faster than F3** because existing regions keep joining F3 Nation's
  system: regions posting backblasts rose 22% (274 to 333) and AOs posting rose 30% from January
  to November.
- **Seasonality:** activity peaks in late summer (August) and dips in winter and around holidays.
- **Three-year outlook:** organic growth alone gives about 22,000 to 24,000 men posting each
  month by 2029. If most remaining listed regions start posting too, 25,000 to 30,000 monthly
  active members is a reasonable planning figure.

#### Messages per day (estimate)

F3's database does not hold chat messages, so this is scaled up from two whole regions.

**Sample:** every channel in two Colorado Slack workspaces, 1 to 19 December 2026 (19 days).
Direct messages could not be counted. The bot's audit lines in each region's logging channel are
left out: they are for admins, not members.

| | Douglas County (DOCO) | Front Range | Both |
|---|---|---|---|
| AOs | 11 | 11 | 22 |
| Men posting in November | 62 | 50 | 112 |
| Slack members | 127 | 378 | 505 |
| Channels (with any posts) | 18 (14) | 21 (17) | 39 (31) |
| Backblasts | 28 | 24 | 52 |
| Member messages, top level | 148 | 51 | 199 |
| Member thread replies | 229 | 155 | 384 |
| **All member messages** | **377** | **206** | **583** |
| Member messages per backblast | 13.5 | 8.6 | 11.2 |
| Member messages per posting man per day | 0.32 | 0.22 | 0.27 |
| Posts by F3's bot (blasts, Q lineups, calendars, welcomes, anniversaries) | 87 | 94 | 181 |
| Reactions | 640 | 162 | 802 |
| Reactions per backblast | 22.9 | 6.8 | 15.4 |

The two regions are the same size but differ a lot: DOCO members write about half again as much
and react more than three times as often. In both, threads carry most of the conversation
(two thirds of member messages are thread replies).

**Scaled to the nation** (about 640 backblasts a day and 19,300 men posting each month), using
each region's rates as the low and high ends:

| Estimate per day, nationwide | Low | Middle | High |
|---|---|---|---|
| Member messages in channels | 4,200 | 6,000 | 8,600 |
| Plus direct messages (+25% / +50% / +100%) | 5,300 | 9,000 | 17,200 |
| Posts by F3's systems | 2,000 | 2,200 | 2,500 |
| **Total messages** | **7,000** | **11,000** | **20,000** |
| Reactions | 4,300 | 10,000 | 14,700 |

So plan for **about 10,000 messages and 10,000 reactions a day, with headroom to 20,000 each**, if
every region used Commz, clustered around 5 to 7 AM local time.

**Caveats:** two similar-sized Colorado regions, in winter (activity peaks in August). Direct
messages are a guess.

### How the Slackbot uses Slack today

Read from `apps/slackbot` on 2026-12-20. These are the behaviours Convergence has to carry over,
so they shape requirements C9 and C10.

- **Posts on a member's behalf.** Preblasts and backblasts are posted by the bot but shown under
  the Q's name and photo ("Q name (via F3 Nation)").
- **Posts carry structured data.** Each blast message stores the workout and its details with the
  message, so it can be found and edited later.
- **Posts are edited after the fact.** A backblast is posted, then updated (for example to add an
  Edit button once the workout is saved), and can be edited again by the Q.
- **Buttons inside posts.** Preblasts have HC and Un-HC buttons; tapping one updates attendance
  and can add a reply in the preblast's thread.
- **Private notices.** Some replies are visible only to the person who tapped (for example why an
  HC failed), and reminders arrive as direct messages from the bot.
- **Scheduled automatic posts.** An hourly job sends Q reminders, preblast and backblast nudges,
  automatic preblasts, Q lineups and badge announcements.
- **Cross-region posts.** Backblasts can also be posted into another region's workspace for
  downrange PAX.

### How members use it day to day

Read from the F3 Douglas County (DOCO) Slack workspace on 2026-12-20: the `#1st_f` region
channel and the `#ao_parker` AO channel, about six weeks of messages each. No member details are
copied here.

- **Bot posts dominate the AO channel.** Most posts in `#ao_parker` are preblasts, backblasts and
  a weekly Q lineup. Blasts appear under the name of the member who submitted them, "(via F3
  Nation)", with the bot's buttons: HC/Un-HC on preblasts; Edit, New backblast and Connect to
  Strava on backblasts.
- **Blasts are rich.** A preblast holds date, time, a map link, event type and tag, the Q, the HC
  list with mentions, a free-text plan and an image. A backblast adds the PAX list, FNG names,
  count, weather, the write-up and a photo. Members who are not on Slack yet appear as plain
  names, not mentions.
- **Reactions are used as RSVPs.** Preblasts list emoji meanings (bringing coffee, drinking
  coffee, out of town, can't make it) and members answer by reacting. The region uses custom
  emoji (for example `:hc:`, `:vq:`, `:yeti:`).
- **Threads carry the conversation.** Replies under a preblast cover who is out sick, praise for
  the Q and follow-up photos.
- **Real-time logistics before dawn.** Messages like "running 3 minutes late, can someone leave a
  sandbag" are posted around 5:10 AM and answered within minutes, so delivery and push must be
  prompt at that hour.
- **Scheduled region-wide posts.** Every Saturday night the bot posts this week's and next week's
  Q sheet as images, with Open Full Calendar and Nearby Special Events buttons and links straight
  to special-event preblast threads. AO channels get a weekly Q lineup with the Qs' photos, and a
  monthly attendance summary image with a link to PAX Vault.
- **Downrange cross-posts.** When a member posts at another region's workout, that backblast is
  copied into the home region's channel ("Cross-posted from The Fort for PAX: ...").
- **General chat.** Members share photos (often several MB from phones), challenge sign-up
  links, prayer requests, carpool offers and shout-outs; use `@here` and `@channel`; and link or
  forward messages from other channels.

## Hard requirements (an option failing any of these is cut)

Agreed by the user: C10 on 2026-12-20, the rest on 2026-12-21. Ids are permanent: C2 and C6 are
withdrawn, not reused. Change the wording only with the user's agreement.

Path (A), building on F3's own systems, meets C7 to C15 by design. Its building blocks are judged
as part of a build approach, as `CLAUDE.md` describes, not one by one against this table.

| Id | Requirement (pass or fail) | Why | Agreed? |
|---|---|---|---|
| C1 | Still sold or actively maintained: a release or documented update in the last 12 months. | Abandoned engines cannot pass app store and security upkeep. | yes, 2026-12-21 |
| C2 | *Withdrawn 2026-12-20.* Was "native iOS and Android apps, plus web". Members use Convergence, not the engine's apps; C7 replaces it. | | withdrawn |
| C3 | Supports public and private group channels, threaded replies, one-to-one and group direct messages, emoji reactions, mentions, and photo uploads. | Core of the Commz tab at launch. DOCO uses reactions as RSVPs and shares phone photos constantly. | yes, 2026-12-21 |
| C4 | Handles 30,000 monthly active members and 4,000 connected at once (planning figures from "Size of F3"). | 5:30 AM nationwide peak. | yes, 2026-12-21 |
| C5 | Can be contracted for or used by a US nonprofit, with English documentation. | Basic availability. | yes, 2026-12-21 |
| C6 | *Withdrawn 2026-12-21.* Was "total yearly cost fits the budget ceiling". There is no ceiling to test against; W2 records costs for the user to review instead. | | withdrawn |
| C7 | **Can sit behind F3's own app.** Offers a server API plus a client SDK or documented protocol usable from React Native (Expo) and the web, so F3 builds the screens. A product usable only through its own apps or an embedded web page fails. | Commz is a tab in Convergence. | yes, 2026-12-21 |
| C8 | **Uses F3's accounts.** Members sign in through F3's existing sign-in, for example by F3's server issuing the engine's tokens. No separate sign-up or engine-held passwords for members. | One login; F3's user id is the key. | yes, 2026-12-21 |
| C9 | **F3's server controls membership and permissions.** Through a server API, F3 can create and archive channels, add and remove members, and decide who can read or post in each channel. This includes managing the members and settings of private channels without an admin having to join them. | Region membership, the FNG rule (a newcomer may post only in the preblast thread of a workout they HC'd to) and the @channel policy all come from F3's database. | yes, 2026-12-21 |
| C10 | **F3's server can post, edit and delete messages with custom data.** It can post as a bot or show a member's name on a post, and attach structured data (for example a workout id and post type) that the app can read and render, including as buttons. | In DOCO nearly every AO-channel post is a blast posted by the bot under a member's name, edited later, with HC and Edit buttons. | yes, 2026-12-20 |
| C11 | **Push fits F3's pipeline.** Either the engine sends iOS, Android and web push that F3 can control per user, or it tells F3's server about new messages (webhook or event stream) so F3 sends push itself. Either way, a member can choose all messages, mentions including `@channel`, direct mentions only, or none. | One notification pipeline for chat and for reminders. | yes, 2026-12-21 |
| C12 | **Moderation is possible.** F3 can delete any message, handle reported messages (including in private channels) and block a member from contacting another, through the API or built-in tools. Needed for 1.0; extras such as limiting who may use `@channel` can follow. | Apple guideline 1.2 and Google Play rules for apps with member posts. | yes, 2026-12-21 |
| C13 | **Separate test and live environments.** F3 can run a staging setup fully isolated from production (separate instance, project or keys). | Test messages must never reach real members. | yes, 2026-12-21 |
| C14 | **F3 owns its data. Flag for the user; do not cut.** All of: (a) the terms say F3 or its members own the content; (b) F3 can export every message, file and membership record, including private channels and direct messages, in a usable format, at any time and when leaving; (c) the vendor deletes its copy on request; (d) the vendor does not use the content for advertising or AI training. | Leadership would most likely require it. Expected to become a knockout after the user has seen which options fail and why. | yes, as a flag, 2026-12-21 |
| C15 | **Channels are not locked to one group.** With one account, a member can be in channels belonging to one org at any level (AO to Nation), several orgs, or no org. An engine that shuts each channel inside a single team or workspace fails, unless all of F3 can work inside one. | Area-to-Nation channels are needed for 1.0. Interest channels and multi-region events come later, but the structure must allow them. | yes, 2026-12-21 |
| C16 | **Fits Convergence's choice of Expo.** Applies only to the "App frameworks" category: the framework must be Expo, something Expo is built on, or usable with an Expo app (including as its later desktop wrapper). | Convergence has already chosen Expo, so competing frameworks are not needed. | yes, 2026-12-21 |
| C17 | **One channel can hold all of F3's members.** A single channel can have every F3 member in it, with its normal features. "All" means 30,000 monthly active members, with 4,000 connected at once (user, 2026-12-21). | F3 needs to reach everyone in one place. | yes, 2026-12-21 |
| C18 | **Members can search message history.** Full-text search across the channels and direct messages a member can see. The engine provides it, or lets F3 build it by giving F3's server the message text (through an API, webhook, event stream or its database). Cut only an engine that allows neither. | The user moved search to 1.0 and made it a reason to eliminate an option. Added after round 1, so round 2 checks it first. | yes, 2026-12-21 |
| C19 | **Enough public information to judge.** Applies in round 2, only to options round 1 kept as "could not verify". Cut one if, after a second try, public sources still do not show whether it meets the hard requirement in doubt, or most Must features in `parity.md` cannot be scored. | An option nobody can read about cannot be scored or recommended fairly. The user made this exception to the rule against cutting on missing information. | yes, 2026-12-21 |
| C20 | **Every Must feature is possible.** Applies from round 2. Cut an option if a feature marked Must in `parity.md` could never work with it, even with work from F3 (level X). Features planned elsewhere in Convergence do not count. | Regions are unlikely to move without the Must features. Having to build one is not a reason to cut. | yes, 2026-12-21 |
| C21 | **Search covers more than one channel.** Applies from round 3. A member can search several channels and direct messages at once, not only one at a time. As with C18, the engine provides it, or lets F3 build it. Cut only an engine that allows neither. | The user made it an absolute requirement. Members should not need to know which channel a message was in. | yes, 2026-12-28 |

### Channel access rules belong to Convergence

C9 and C15 only ask whether an engine lets F3 apply its own rules. The rules themselves (which
roles in which orgs can see or manage a channel) still need designing, as part of Convergence.
Working assumptions until then, accepted by the user on 2026-12-21:

- Channels "open to everyone" are open to approved PAX, not to FNGs awaiting approval.
- Admins manage the members and settings of private channels. They do not read messages in
  channels they have not joined, except messages that were reported.

### Requests from the F3 tech leads

Collected 2026-12-20 and 2026-12-21. This shows where each request landed.

| Request | Their timing | Where it is |
|---|---|---|
| One-to-one, group and channel messaging, public and private | Must for 1.0 | C3, P1, P3, P4, P46 |
| Threads | Must for 1.0 | C3, P2 |
| Emoji reactions (a short preset list is enough to start) | Must for 1.0 | C3, P5 |
| Photos | Must for 1.0 | C3, P29 |
| Bold, italic, underline, links, emoji | Must for 1.0 | P13 |
| Channels for an Area, Territory, Sector and so on | Must for 1.0 | C15, P54 |
| App-wide notification choices | Must for 1.0 | C11, P55 |
| Admins can manage private channels | Not stated | C9 |
| Bulleted and numbered lists, block quotes | 1.0 if possible | P53 |
| Video | 1.0 if possible | P32 |
| Animated GIFs | 1.0 if possible | P56 |
| Admins edit or delete posts, limit `@channel`, create and change channels | 1.0 if possible | Deleting posts and managing channels are hard requirements (C12, C9), because app stores require moderation. The rest is P8 and P38. |
| Channels tied to several orgs or none | Later, but the structure must allow it | C15, P58 |
| Third-party bots and API | Later | P42 |
| Code and Markdown | Later | P57 |
| Text search | Later; moved to 1.0 by the user on 2026-12-21 | P18, C18 |
| Link previews and link safety | Later | P14 |

## Round 2 rules

Agreed by the user on 2026-12-21. Goal: narrow the 148 products and chat engines to about 8 to 12.

1. Check message search (C18) first.
2. Try again to verify the 50 options kept as "could not verify"; cut those that fail C19.
3. Score the rest on every Must and Important feature in `parity.md` (W1).
4. Cut an option if a Must feature is impossible (C20).
5. Rank by how much F3 would have to build for 1.0; less is better. There are no weights.
6. Record cost (W2) and effort to run (W3) for each option. Never cut or rank on them.
7. Check data ownership (C14) and flag problems. Never cut on it.
8. Score building chat on F3's own systems the same way, for comparison. It has no row in
   `data/options.csv`; write it up as `assessments/build-f3-native.md`.
9. Score a product with two ids once and give both the same result.
10. The user chooses which options go to round 3 from the ranked table.

Building blocks and app frameworks stay in, unscored: they are judged as part of a build approach.

## Round 3 rules

Agreed by the user on 2026-12-22. Rule 12 was added on 2026-12-28. Goal: narrow the nine entries left after round 2
to finalists that show F3 leadership each way of running chat (rule 12). With F3 building its own, that is three or
four finalists.

**What is looked at**

1. Every entry gets the same write-up: features, cost, server upkeep, data ownership, support, and the risk of
   the product shutting down. F3 building its own chat gets the same write-up and is always a
   finalist (rule 12).
2. The work estimate covers everything F3 would build: missing features, the chat screens, connecting to F3's
   systems, and setting up servers. Round 2 counted missing features only.
3. Cost is shown for a 500-person pilot, 25,000 members and 30,000 members, with one-year and three-year totals.
4. The four Matrix servers are compared first, and one is suggested to represent Matrix.
5. Every entry is checked for sudden growth (W4) and for notification defaults (P59 in `parity.md`): whether F3's
   server can set, for each member, which channels send alerts. Every write-up also shows what it costs to keep
   all message history with no time limit (P49). A paid add-on is acceptable. If an engine cannot do it at any
   price, the estimate includes F3 storing and showing older messages itself.

**How options are cut**

6. Cut only on proof: evidence, including a vendor's written answer, that an option fails a hard requirement.
7. No answer is not a no. If a vendor has not replied two weeks after a follow-up, the option is on hold. It
   cannot be a finalist until the answer arrives.
8. The user decides on data ownership (C14) before finalists are picked, from a side-by-side view of the terms.

**How finalists are picked**

9. The user chooses from a side-by-side comparison, without scores or weights. The session recommends finalists
   and explains why.
10. Finalists are checked from documentation, published results and organizations already using them at a similar
    size. For finalists F3 would run itself, the session may also try a small copy of the server on one computer,
    with the user's OK. No app, phone alert or load test is needed in round 3. The recommendation says what is
    still unproven, and those tests happen after leadership chooses, before regions move over.
11. Anything that could cut an option or decide a finalist is confirmed at the source by a second reviewer.
12. The finalists must include one of each kind below, so leadership can weigh speed against depending on a vendor:

    | Kind | What it means | Entries that could fill it |
    |---|---|---|
    | 1. Pure SaaS | The vendor runs the servers | Stream Chat, Sendbird Chat, CometChat, TalkJS |
    | 2. SaaS with a self-hosted option | A vendor's paid product that F3 can run on its own servers | CometChat, TalkJS, Mattermost, Rocket.Chat |
    | 3. Self-hosted open source | F3 runs it, with no license fee | Matrix, Zulip |
    | 4. Build our own | F3 writes and runs its own chat | F3's own build |

    - One vendor can fill both 1 and 2 if it offers both. Its write-up then shows cost, work and upkeep for each.
    - Kind 2 is compared as F3 would run it: on F3's servers, with the paid license.
    - Work for building our own is estimated again with the round 3 method, so it can be compared with the others.
      Round 2's figure of about 750 days used a different method.
    - If nothing suitable is left for a kind, for example because vendors have not replied (rule 7), the session
      tells the user, who decides what to do. A weak option is not added just to fill the place.

**Order of work:** Zulip, Discourse and Matrix first, because they do not depend on vendor replies.

### Later input that did not reopen earlier rounds

On 2026-12-22 the user passed on three suggestions from other users and agreed not to re-run round 1 or 2:

| Suggestion | Decision | Why |
|---|---|---|
| Plan for sudden, dramatic growth | Added as W4 | A higher bar cannot bring back an option already cut |
| Sensible notification defaults | P59 added as a Must for 1.0; members' own per-channel settings (P19) stay Later | All 12 products left have per-channel settings of some kind. Round 3 checks that F3's server can set them |
| Consider projects idle for 12 to 18 months as a base to fork | C1 stays at 12 months | Only five options were in that range (LumenIM, Pager, Acter, OpenTeam, Triplit), and none is a strong base. F3's small team could not maintain a fork. Tuwunel and Zendrite, which others maintain, already carry on older projects |

On 2026-12-28 the user added C21 (search covers more than one channel). No earlier round is affected: a stricter rule cannot
bring back an option already cut, and all 12 products left can do it. Rocket.Chat needs a [beta setting](https://docs.rocket.chat/docs/configure-message-search) that is off by default.

On 2026-12-22 the user also raised P49 (message history kept with no time limit) from Important to Must. It is not a
hard requirement, so it never cuts an option by itself. No earlier round is affected: round 2 counted Must and
Important features the same way.

## Weighted criteria (used to rank the survivors)

Ids are permanent, like the C ids. The user agreed on 2026-12-21 to rank without weights.

| Id | Criterion | How it is scored | Weight | Agreed? |
|---|---|---|---|---|
| W1 | **Slack and Band parity.** How much of what regions rely on today the engine provides, and how much F3 would have to build. | Score every feature in `parity.md` with a priority of Must or Important: E (engine provides it), B (building blocks), F (F3 builds it), X (not possible). Rank by the total work F3 would have to do for 1.0. An X on a Must feature is a cut (C20). Record F3's build effort for B and F; it also feeds cost. Features planned elsewhere in Convergence do not count. | none; sets the ranking | yes, 2026-12-21 |
| W2 | **Cost.** Purchase price plus every ongoing cost. | Fill in the cost table in `assessments/README.md`. **For the user to review; do not cut or score an option on cost until they have.** | none; shown only | yes, 2026-12-21 |
| W3 | **Effort to run.** People's time to set up and maintain the engine. | Fill in the effort table in `assessments/README.md`. **For the user to review; do not cut or score an option on effort until they have.** | none; shown only | yes, 2026-12-21 |
| W4 | **Room for sudden growth.** Whether the engine could take F3 doubling in a few months, for example after a social media moment: 60,000 monthly active members with 8,000 connected at once (twice the planning figures). | Engines F3 runs: can servers be added, how quickly, and with what downtime. Vendor engines: hard limits, what happens on passing them, and the price at that size. **Compare options on it; do not cut on it.** | none; shown only | yes, 2026-12-22 |

Other points worth noting for finalists, from the Convergence plan and the Slackbot (not scored):

- Fit with F3's hosting: works with stateless Cloud Run, or is fully managed.
- Control over unread counts (for example announcements, mentions and DMs count; event chatter does not).
- Custom message types and buttons inside posts (HC, Edit).
- Private, visible-to-one-person messages.
- Custom emoji for a region.
- Linking to or forwarding a message from another channel.
- `@here` (notify members who are active) as well as `@channel`.
- Vendor or project stability.
