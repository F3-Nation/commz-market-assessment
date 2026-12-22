# Slack and Band parity checklist

**Status: priorities and target releases agreed by the user on 2026-12-21.** On 2026-12-22 the user added
P59 and raised P49 (full message history) from Important to Must. Both apply from round 3. The regional advisory group has not reviewed the
list.

Regions choose whether to move to Convergence or keep the Slack or Band setup they have. A region
is more likely to move if Convergence does what its members already rely on. This checklist lists
those features, so each engine that reaches the later rounds can be scored on how much of it the
engine provides and how much F3 would have to build.

It is **not used in round 1**. It feeds weighted criterion W1 in `criteria.md` and the deep
assessments (`assessments/<id>.md`).

The Convergence plan calls for a "Commz Slack/Band Parity Charter" in milestone M0, agreed with a
regional advisory group. This checklist can serve as the starting draft of that charter.

## How to score an option

For every feature, record one level and, where F3 has work to do, an effort.

| Level | Meaning |
|---|---|
| **E** (engine) | The engine provides it on the server. F3 only builds the screens. |
| **B** (building blocks) | The engine has the pieces (for example custom message data or webhooks); F3 adds the logic. |
| **F** (F3 builds) | The engine does not help; F3 builds it in its own systems. |
| **X** (not possible) | The engine prevents it, or it conflicts with how the engine works. |
| **?** | Could not verify. Treat like F until confirmed. |

Effort for B and F: **S** (days), **M** (weeks), **L** (months) of volunteer work.

Path (A), building on F3's own systems, scores F on every feature by definition, so for that
path only the effort column matters.

Features marked **Elsewhere in Convergence** are planned outside the Commz tab (for example the
calendar and HCs in the Map/Cal tab). Record them, but they do not count for or against an engine.

## Sources

- Slack: slack.com plans, pricing and Help Center pages (read 2026-12-20). **The Slack column
  describes the Free plan**, because every F3 region and the nation use Slack Free. Paid-only
  features are shown as "No (paid only)".
- Band: band.us blocks automated readers, so Band rows rest on NAVER's own App Store listing
  (apps.apple.com/us/app/id542613198), NAVER's 2026 Terms of Service report to the New York
  Attorney General, and a 2020 NAVER press release. Rows marked "unconfirmed" need checking in
  the Band help center by a person.
- "Seen in use": the F3 Douglas County and Front Range Slack workspaces, 1 to 19 December 2026.
  See "How members use it day to day" in `criteria.md`.
- Convergence plan: `planning/convergence/` on the `convergence_project_plan` branch of
  `F3-Nation/f3-nation`. "Undecided" means it is one of the items the plan's parity charter has
  still to sort into launch, later or never.

## Priority

Agreed by the user on 2026-12-21. Ideally the regional advisory group will check them too.

- **Must:** regions are unlikely to move without it.
- **Important:** noticeably missed; a region might delay moving.
- **Nice:** used by some regions; not a reason to stay.

## Target release

Priority says how much regions would miss a feature. Target release says when Convergence means to
offer it:

- **1.0:** planned for the 1.0 release (milestones up to M4 in the Convergence plan).
- **1.0 if possible:** wanted in 1.0, but first to go if leadership wants a shorter timeline.
- **Later:** after 1.0.

Replacing an engine later is expensive, so timing does not excuse one that can never support a
feature. For every **Later** feature, whatever its priority, record any engine that scores X.

## The checklist

Ids are permanent and never reused. The user withdrew these on 2026-12-21, so do
not score them: P28 (collect dues or payments), P43 (no-code workflows), P44 (AI summaries) and P52
(import existing Slack history).

### Communication

| Id | Feature | Priority | Target release | Convergence plan | Seen in use | Slack | Band |
|---|---|---|---|---|---|---|---|
| P1 | Group channels or rooms | Must | 1.0 | Commz, M2 | Yes | Yes | Yes (chat rooms, event chats) |
| P2 | Threaded replies | Must | 1.0 | Commz, M2 | Yes, two thirds of messages | Yes | Yes (comments on posts) |
| P3 | One-to-one direct messages | Must | 1.0 | Commz, M2 | Not visible | Yes | Unconfirmed |
| P4 | Group direct messages | Must | 1.0 | Commz, M2 | Not visible | Yes | Partial (chats) |
| P5 | Emoji reactions | Must | 1.0 | Commz, M2 | Yes, used as RSVPs | Yes | Yes |
| P6 | Custom emoji per region | Important | Later | Not planned | Yes (`:hc:`, `:vq:`) | Yes | No |
| P7 | Mention a person | Must | 1.0 | Commz, M2 | Yes | Yes | Unconfirmed |
| P8 | Alert everyone (`@channel`, `@here`), with admin control over who may | Must | 1.0 | Commz, M2 (`@channel` only) | Yes | Yes, all plans | Partial (`@everyone`) |
| P9 | Announcements or notices | Must | 1.0 | Elsewhere in Convergence (Home tab) | Yes | Partial (pins; only `#general` can be announcement-only) | Yes (notice posts) |
| P10 | See who has and hasn't read a post | Important | Later | Home tab: unread tracking | No | No (paid only, and counts only) | Yes, for notices |
| P11 | Pinned posts | Important | 1.0 if possible | Undecided | No | Yes | Yes (notices) |
| P12 | Edit and delete your own messages | Must | 1.0 | Commz, M2 | Yes | Yes | Yes |
| P13 | Basic rich text: bold, italic, underline, links, emoji | Must | 1.0 | Undecided | Yes, in blasts and posts | Yes | Unconfirmed |
| P14 | Link previews | Nice | Later | Not stated | Yes (maps, forms, videos) | Yes | Unconfirmed |
| P15 | Link to or forward a message | Important | Later | Not stated | Yes | Yes | Unconfirmed |
| P16 | Scheduled messages | Nice | Later | Not stated | Not visible | Yes | Unconfirmed |
| P17 | Personal and channel reminders (`/remind`) | Nice | Later | Q and blast reminders planned (M3) | Not visible | Yes | Partial (event reminders) |
| P18 | Full-text search of message history (hard requirement C18) | Must | 1.0 | Undecided | Not visible | Partial (last 90 days only) | Unconfirmed |
| P19 | Notification settings per channel, chosen by the member | Important | Later | Per type at M2; per channel at M5 | Not visible | Yes | Yes (per band) |
| P53 | More rich text: bulleted and numbered lists, block quotes | Important | 1.0 if possible | Undecided | Yes, in blasts | Yes | Unconfirmed |
| P54 | Channels for an Area, Territory, Sector or the Nation | Must | 1.0 | Commz, M4 | Not visible | No (each region has its own workspace) | Unconfirmed |
| P55 | App-wide notification choice: all messages, mentions including `@channel`, direct mentions only, or none | Must | 1.0 | Notification settings, M2 | Not visible | Not checked | Unconfirmed |
| P56 | Animated GIFs play in the conversation | Important | 1.0 if possible | Not stated | Not visible | Not checked | Unconfirmed |
| P57 | Code blocks and Markdown | Nice | Later | Undecided | Not visible | Not checked | Unconfirmed |
| P58 | Interest channels tied to no org, and channels shared by several regions | Important | Later | Not stated | Not visible | No (each region has its own workspace) | Unconfirmed |
| P59 | Default notifications set by F3 for each member: direct messages, direct mentions, and only the AOs they attend often (see "Notification defaults") | Must | 1.0 | Not stated | Not visible | Not checked | Not checked |

#### Notification defaults

Agreed by the user on 2026-12-22, from user feedback. It explains P59.

- Members can talk across AOs, regions, Areas, Sectors, Territories and the Nation, but most do not want
  alerts from all of them.
- **By default a member gets alerts only for direct messages, direct mentions, and the AOs they attend often**
  (usually one or two). Everything else stays quiet until they open it.
- F3's systems set this for each member, for example from where the member has posted. So F3's server must be
  able to turn alerts on for one channel and off for another, for each member, from 1.0.
- **Members changing the setting for each channel themselves (P19) can come later,** at M5 or after, as the
  Convergence plan already has it. In 1.0 they still have the app-wide choice (P55).

### Organizing and events

| Id | Feature | Priority | Target release | Convergence plan | Seen in use | Slack | Band |
|---|---|---|---|---|---|---|---|
| P20 | Posts from F3's systems with buttons (preblasts, backblasts, lineups) | Must | 1.0 | Commz, M2 (hard requirement C10) | Yes, most AO posts | Yes (apps) | No API confirmed |
| P21 | Group calendar of events | Must | 1.0 | Elsewhere in Convergence (Map/Cal tab) | Yes (weekly Q calendar posts) | No (apps only) | Yes |
| P22 | RSVP or HC to an event | Must | 1.0 | Elsewhere in Convergence (HC) | Yes (HC button, reaction RSVPs) | No (apps only) | Yes, including non-members |
| P23 | Attendance record | Must | 1.0 | Elsewhere in Convergence (backblast) | Yes (backblasts) | No | Yes (attendance check) |
| P24 | Polls and votes | Important | Later | Undecided | Not visible | No (apps or reaction workaround) | Yes |
| P25 | Sign-up sheets | Nice | Later | Undecided | Yes (links to Google Forms) | No | Yes |
| P26 | Group to-do lists | Nice | Later | Not planned | No | No (Lists paid only) | Yes |
| P27 | Group challenges | Nice | Later | Later (M5 challenge hubs) | Yes (Merkin, Yeti, MABA challenges) | No | Yes |

### Photos, files and calls

| Id | Feature | Priority | Target release | Convergence plan | Seen in use | Slack | Band |
|---|---|---|---|---|---|---|---|
| P29 | Share photos | Must | 1.0 | Commz, M2 | Yes, often several MB | Yes | Yes |
| P30 | Share other files | Nice | Later | Undecided | Not visible | Partial (visible 90 days, deleted after 1 year) | Yes |
| P31 | Photo albums | Nice | Later | Undecided | No (photos posted loose) | No | Yes |
| P32 | Short video clips | Important | 1.0 if possible | Not stated | Not visible | Yes | Yes |
| P33 | Voice or video calls | Nice | Later | Not planned | Not visible | Partial (one-to-one huddles only) | Yes |
| P34 | Live streaming | Nice | Later | Not planned | Not visible | No | Yes |

### Admin and safety

| Id | Feature | Priority | Target release | Convergence plan | Seen in use | Slack | Band |
|---|---|---|---|---|---|---|---|
| P35 | Roles and co-admins | Must | 1.0 | Region admin controls, M2 | Yes (`#slt`, `#siteqs` channels) | Yes | Yes |
| P36 | Approve and remove members | Must | 1.0 | FNG approvals, M2 | Not visible | Yes | Yes |
| P37 | Control who can post in a channel | Important | 1.0 | Announcements on Home tab | Not visible | Partial (`#general` only) | Yes (Page-type bands) |
| P38 | Admins edit or delete anyone's post | Must | 1.0 | Moderation queue, M2 | Not visible | Yes | Yes |
| P39 | Report content | Must | 1.0 | Required for app stores, M2 | Not visible | Partial (report to Slack; no flagging to admins) | Yes |
| P40 | Block or hide a person | Must | 1.0 | Required for app stores, M2 | Not visible | Partial (hide) | Unconfirmed |
| P41 | Member directory and profiles | Must | 1.0 | F3 profiles, M1 | Yes (mentions, avatars) | Yes | Partial |

### Integrations and automation

| Id | Feature | Priority | Target release | Convergence plan | Seen in use | Slack | Band |
|---|---|---|---|---|---|---|---|
| P42 | Bots, apps, webhooks and API for regions' own tools | Nice | Later | Undecided | Yes (F3 bot, calendar bot) | Yes (up to 10 apps) | Unconfirmed |

### Access and history

| Id | Feature | Priority | Target release | Convergence plan | Seen in use | Slack | Band |
|---|---|---|---|---|---|---|---|
| P45 | Join by invite link | Must | 1.0 | Sign-up and FNG flow, M1 | Not visible | Yes (30 days, 400 uses per link) | Yes |
| P46 | Public, private and invite-only groups | Must | 1.0 | Commz, M2 | Yes (`#slt`) | Yes | Yes (Secret, Closed, Public, Page) |
| P47 | Visitors can see some content before joining | Important | 1.0 | Public map, calendar and preblasts, M1 | No | No | Yes (public bands; non-member RSVP) |
| P48 | Belong to and follow several groups | Important | 1.0 | Following downrange regions, M4 | Yes (downrange cross-posts) | Yes (several workspaces) | Yes |
| P49 | Message history kept with no time limit, and members can scroll back through all of it | Must | 1.0 | Kept in F3's system | — | No (visible 90 days, deleted after 1 year) | Chat kept per band setting; up to 1 year saved |
| P50 | Export a region's messages | Nice | Later | Not stated | — | Partial (public channels only) | Up to 1 year of chat |
| P51 | Web and desktop as well as mobile | Must | 1.0 | Web at launch; desktop at M5 | Yes | Yes | Yes |

## What Slack and Band cost regions today

Context for the adoption question: Convergence competes with what regions already have free.

- **Slack:** every F3 region and the nation use the **Free** plan: history visible for 90 days
  and deleted after a year, one-to-one calls only, up to 10 apps, no workflows. Convergence
  keeping full history would be a visible gain for Slack regions. (For reference, Slack Pro is
  free for verified nonprofits with 250 or fewer members, but F3 does not use it.)
- **Band:** free with ads; ad-free is $1.99 a month; 100 GB extra storage is $33.99 a year.

## Assessment table template

Each deep assessment includes this table: one row per feature with a priority of Must or
Important, any Later feature that scores X, then Nice features if time allows:

| Id | Level (E/B/F/X/?) | Effort (S/M/L) | Evidence (link) | Notes |
|---|---|---|---|---|
