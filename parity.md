# Slack and Band parity checklist

**Status: under review by the user (2026-12-21).** Priorities and target releases are proposals until
the user says the list is final. Decided so far: message search (P18) is a Must for 1.0, custom emoji
(P6) is Later, and importing Slack history (P52) is not a criterion.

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

Proposed; the user is reviewing them. Ideally the regional advisory group will check them too.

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

Ids are permanent and never reused. P52 (import existing Slack history) was withdrawn on 2026-12-21:
the user decided it is not a criterion, so do not score it.

### Communication

| Id | Feature | Slack | Band | Seen in use | Convergence plan | Priority | Target release |
|---|---|---|---|---|---|---|---|
| P1 | Group channels or rooms | Yes | Yes (chat rooms, event chats) | Yes | Commz, M2 | Must | 1.0 |
| P2 | Threaded replies | Yes | Yes (comments on posts) | Yes, two thirds of messages | Commz, M2 | Must | 1.0 |
| P3 | One-to-one direct messages | Yes | Unconfirmed | Not visible | Commz, M2 | Must | 1.0 |
| P4 | Group direct messages | Yes | Partial (chats) | Not visible | Commz, M2 | Must | 1.0 |
| P5 | Emoji reactions | Yes | Yes | Yes, used as RSVPs | Commz, M2 | Must | 1.0 |
| P6 | Custom emoji per region | Yes | No | Yes (`:hc:`, `:vq:`) | Not planned | Important | Later |
| P7 | Mention a person | Yes | Unconfirmed | Yes | Commz, M2 | Must | 1.0 |
| P8 | Alert everyone (`@channel`, `@here`), with admin control over who may | Yes, all plans | Partial (`@everyone`) | Yes | Commz, M2 (`@channel` only) | Must | 1.0 |
| P9 | Announcements or notices | Partial (pins; only `#general` can be announcement-only) | Yes (notice posts) | Yes | Elsewhere in Convergence (Home tab) | Must | 1.0 |
| P10 | See who has and hasn't read a post | No (paid only, and counts only) | Yes, for notices | No | Home tab: unread tracking | Important | Later |
| P11 | Pinned posts | Yes | Yes (notices) | No | Undecided | Important | 1.0 if possible |
| P12 | Edit and delete your own messages | Yes | Yes | Yes | Commz, M2 | Must | 1.0 |
| P13 | Basic rich text: bold, italic, underline, links, emoji | Yes | Unconfirmed | Yes, in blasts and posts | Undecided | Must | 1.0 |
| P14 | Link previews | Yes | Unconfirmed | Yes (maps, forms, videos) | Not stated | Nice | Later |
| P15 | Link to or forward a message | Yes | Unconfirmed | Yes | Not stated | Important | Later |
| P16 | Scheduled messages | Yes | Unconfirmed | Not visible | Not stated | Nice | Later |
| P17 | Personal and channel reminders (`/remind`) | Yes | Partial (event reminders) | Not visible | Q and blast reminders planned (M3) | Nice | Later |
| P18 | Full-text search of message history (hard requirement C18) | Partial (last 90 days only) | Unconfirmed | Not visible | Undecided | Must | 1.0 |
| P19 | Notification settings per channel | Yes | Yes (per band) | Not visible | Per type at M2; per channel at M5 | Important | Later |
| P53 | More rich text: bulleted and numbered lists, block quotes | Yes | Unconfirmed | Yes, in blasts | Undecided | Important | 1.0 if possible |
| P54 | Channels for an Area, Territory, Sector or the Nation | No (each region has its own workspace) | Unconfirmed | Not visible | Commz, M4 | Must | 1.0 |
| P55 | App-wide notification choice: all messages, mentions including `@channel`, direct mentions only, or none | Not checked | Unconfirmed | Not visible | Notification settings, M2 | Must | 1.0 |
| P56 | Animated GIFs play in the conversation | Not checked | Unconfirmed | Not visible | Not stated | Important | 1.0 if possible |
| P57 | Code blocks and Markdown | Not checked | Unconfirmed | Not visible | Undecided | Nice | Later |
| P58 | Interest channels tied to no org, and channels shared by several regions | No (each region has its own workspace) | Unconfirmed | Not visible | Not stated | Important | Later |

### Organizing and events

| Id | Feature | Slack | Band | Seen in use | Convergence plan | Priority | Target release |
|---|---|---|---|---|---|---|---|
| P20 | Posts from F3's systems with buttons (preblasts, backblasts, lineups) | Yes (apps) | No API confirmed | Yes, most AO posts | Commz, M2 (hard requirement C10) | Must | 1.0 |
| P21 | Group calendar of events | No (apps only) | Yes | Yes (weekly Q calendar posts) | Elsewhere in Convergence (Map/Cal tab) | Must | 1.0 |
| P22 | RSVP or HC to an event | No (apps only) | Yes, including non-members | Yes (HC button, reaction RSVPs) | Elsewhere in Convergence (HC) | Must | 1.0 |
| P23 | Attendance record | No | Yes (attendance check) | Yes (backblasts) | Elsewhere in Convergence (backblast) | Must | 1.0 |
| P24 | Polls and votes | No (apps or reaction workaround) | Yes | Not visible | Undecided | Important | Later |
| P25 | Sign-up sheets | No | Yes | Yes (links to Google Forms) | Undecided | Nice | Later |
| P26 | Group to-do lists | No (Lists paid only) | Yes | No | Not planned | Nice | Later |
| P27 | Group challenges | No | Yes | Yes (Merkin, Yeti, MABA challenges) | Later (M5 challenge hubs) | Nice | Later |
| P28 | Collect dues or payments | No | Yes (Stripe payment posts) | No | Not planned | Nice | Later |

### Photos, files and calls

| Id | Feature | Slack | Band | Seen in use | Convergence plan | Priority | Target release |
|---|---|---|---|---|---|---|---|
| P29 | Share photos | Yes | Yes | Yes, often several MB | Commz, M2 | Must | 1.0 |
| P30 | Share other files | Partial (visible 90 days, deleted after 1 year) | Yes | Not visible | Undecided | Nice | Later |
| P31 | Photo albums | No | Yes | No (photos posted loose) | Undecided | Nice | Later |
| P32 | Short video clips | Yes | Yes | Not visible | Not stated | Important | 1.0 if possible |
| P33 | Voice or video calls | Partial (one-to-one huddles only) | Yes | Not visible | Not planned | Nice | Later |
| P34 | Live streaming | No | Yes | Not visible | Not planned | Nice | Later |

### Admin and safety

| Id | Feature | Slack | Band | Seen in use | Convergence plan | Priority | Target release |
|---|---|---|---|---|---|---|---|
| P35 | Roles and co-admins | Yes | Yes | Yes (`#slt`, `#siteqs` channels) | Region admin controls, M2 | Must | 1.0 |
| P36 | Approve and remove members | Yes | Yes | Not visible | FNG approvals, M2 | Must | 1.0 |
| P37 | Control who can post in a channel | Partial (`#general` only) | Yes (Page-type bands) | Not visible | Announcements on Home tab | Important | 1.0 |
| P38 | Admins edit or delete anyone's post | Yes | Yes | Not visible | Moderation queue, M2 | Must | 1.0 |
| P39 | Report content | Partial (report to Slack; no flagging to admins) | Yes | Not visible | Required for app stores, M2 | Must | 1.0 |
| P40 | Block or hide a person | Partial (hide) | Unconfirmed | Not visible | Required for app stores, M2 | Must | 1.0 |
| P41 | Member directory and profiles | Yes | Partial | Yes (mentions, avatars) | F3 profiles, M1 | Must | 1.0 |

### Integrations and automation

| Id | Feature | Slack | Band | Seen in use | Convergence plan | Priority | Target release |
|---|---|---|---|---|---|---|---|
| P42 | Bots, apps, webhooks and API for regions' own tools | Yes (up to 10 apps) | Unconfirmed | Yes (F3 bot, calendar bot) | Undecided | Nice | Later |
| P43 | No-code workflows | No (paid only) | No | Not visible | Not planned | Nice | Later |
| P44 | AI summaries | No (paid only) | No | Not visible | Not planned (no AI-written blasts) | Nice | Later |

### Access and history

| Id | Feature | Slack | Band | Seen in use | Convergence plan | Priority | Target release |
|---|---|---|---|---|---|---|---|
| P45 | Join by invite link | Yes (30 days, 400 uses per link) | Yes | Not visible | Sign-up and FNG flow, M1 | Must | 1.0 |
| P46 | Public, private and invite-only groups | Yes | Yes (Secret, Closed, Public, Page) | Yes (`#slt`) | Commz, M2 | Must | 1.0 |
| P47 | Visitors can see some content before joining | No | Yes (public bands; non-member RSVP) | No | Public map, calendar and preblasts, M1 | Important | 1.0 |
| P48 | Belong to and follow several groups | Yes (several workspaces) | Yes | Yes (downrange cross-posts) | Following downrange regions, M4 | Important | 1.0 |
| P49 | Full history kept | No (visible 90 days, deleted after 1 year) | Chat kept per band setting; up to 1 year saved | — | Kept in F3's system | Important | 1.0 |
| P50 | Export a region's messages | Partial (public channels only) | Up to 1 year of chat | — | Not stated | Nice | Later |
| P51 | Web and desktop as well as mobile | Yes | Yes | Yes | Web at launch; desktop at M5 | Must | 1.0 |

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
