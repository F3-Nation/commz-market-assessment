# Round 2: fit with what regions use today

Status: draft

Approved by: (name and date, filled in when the user approves)

## Goal

Narrow the 148 products and chat engines left after round 1 to about 8 to 12 for a detailed look, by
how much of what regions rely on today each one provides and how much F3 would have to build.

## Options entering this round

342 options. The full list is in `input.csv`.

- **148 products and chat engines** (51 commercial, 62 open source, 35 in the build track). These are
  checked and scored.
- **194 building blocks and app frameworks.** These stay in, unscored, because they are judged as part
  of a build approach.

## Cutoff criteria

Agreed by the user on 2026-12-21, before any option was assessed. The wording comes from `criteria.md`.

| Id | Criterion | An option is cut when |
|---|---|---|
| C1 to C17 | The round 1 hard requirements. | The second look at an option round 1 "could not verify" shows that it fails one, under round 1's "cut when" rules. |
| C18 | **Members can search message history.** The engine provides it, or lets F3 build it. | It has no message search and gives F3's server no way to get the message text. |
| C19 | **Enough public information to judge.** Only for options round 1 kept as "could not verify". | After a second try, public sources still do not show whether it meets the requirement in doubt, or most Must features cannot be scored. |
| C20 | **Every Must feature is possible.** | A feature marked Must in `parity.md` could never work with it, even with work from F3. |

Cost (W2), effort to run (W3) and data ownership (C14) are recorded and shown. They never cut an option.

## Method

Follows "Round 2 rules" in `criteria.md`.

1. **Message search and second look.** Every product and chat engine is checked for C18. The options
   round 1 "could not verify" get a second try on the requirement that was in doubt (C19).
2. **Scoring.** What is left is scored on every Must and Important feature in `parity.md`, and ranked by
   how much F3 would have to build for 1.0. Building chat on F3's own systems is scored the same way.
3. **Cost, effort and data ownership** are recorded for each scored option.
4. **The user chooses** which options go to round 3 from the ranked table.

Products with two ids are checked once and get the same result.

Round 1 kept 50 options as "could not verify". One of them, Scaledrone, is a building block, so the
second look covers the other 49.

## Results summary

Scoring is finished. **148 products and chat engines entered; 45 listings are cut and 85 products (103 listings, because some are
listed twice) remain.** The user then chose nine entries (12 products) for round 3. Nothing is final until the user approves the round.

### Step 1: message search and second look

**38 of the 148 products and chat engines are cut and 110 go on to scoring** (22 commercial, 56 open
source, 32 in the build track). Per-option findings and links are in
`step-1-search-and-second-look.csv`.

**Message search (C18) cut nothing.** Of the 110, 81 have a search of their own and 29 would need F3 to
build some or all of it. Weak points to weigh when scoring:

- Daccord, Haven and Strafe encrypt some private messages so the server cannot read them. They pass
  because F3 could use private channels instead.
- Rocket.Chat, Stoat, NodeBB, Backspace, Wimi and QuickBlox search one channel at a time.
- Search needs a higher plan on Tencent, Sendbird, CometChat, TalkJS and possibly Stream. Tencent's may
  not cover its largest channel type, the one that passed C17.

**Second look:** of the 49 options round 1 could not verify, 11 now meet the requirement in doubt and
38 are cut.

| Why cut | Options |
|---|---|
| Not enough public information (C19), 28 | Fleep, Convo, Cisco Jabber, ArmorText, Olvid, Citadel Team, Unily, Haiilo, WorkJam, iTacit, Keephub, vBulletin, MemberClicks, GrowthZone, StarChapter, memberplanet, DACdb, PeopleGrove, TeamPlus, Clubee, OpenSports, Teamgram, Bonfire, Session, SimpleX, mesibo, ChatKitty, Apphitect |
| Missing a core chat feature (C3), 3 | Khoros Communities, Invision Community, HumHub |
| F3's server cannot edit messages (C10), 2 | Viva Engage, Jostle |
| No chat in its API (C7), 2 | Appy Pie, Appspace |
| Largest channel too small (C17), 1 | WeCom |
| Members need their own account (C8), 1 | Klubraum |
| F3's server cannot control membership (C9), 1 | Kandan |

Now confirmed and still in: Nifty, Ando, Whaller, Sceyt, NetEase Yunxin, Macro, Carbonio, DCTS, Roomy,
Prose and Hylo. The evidence for Sceyt, NetEase and DCTS is thin.

A C19 cut says nothing bad about the product, only that F3 cannot judge it from public sources. Talking
to a vendor could reopen one.

### Step 2: scoring

**Six more products are cut, which leaves 85.**

| Product | Criterion | Why |
|---|---|---|
| Daccord | C5 | The server F3 would have to run has no licence. Its README points to a licence file that does not exist, and the project's own table lists no licence for it, so nothing gives F3 the right to use it. |
| Huly | C1 | Its own page says the code is frozen and no longer actively maintained, and that the hosted service has shut down. |
| Infomaniak kChat | C20 | The largest plan allows at most 1,000 public and 1,000 private channels. F3 needs about 5,900, one for each AO and region, and no way to raise the limit is described. |
| Rainbow | C17 | Rainbow's current feature list (October 2026) caps a group chat at 300 people on its largest plans. F3 needs one channel that can hold 30,000. |
| Strafe | C15 | Apart from private groups of up to 50 people, every channel sits inside a separate space, and the source code fixes a space at 500 channels. F3 needs about 5,900, so it cannot fit in one space. |
| Swit | C10 | Swit's own API reference lets F3's server create and delete a channel message but has no call to edit one. Only direct and group chats have an edit call, and those cannot stand in for channels: there is no call to remove a member and no new-message notice for them. |

**No Must feature is impossible on any product,** so C20 cut nothing on features. It cut Infomaniak kChat
because the channels regions rely on would not fit.

**How to read the ranking.** "Est. days for 1.0" adds up planning estimates for the 1.0 features a
product lacks (`scoring-guide.csv`: small 3 days, medium 15, large 60). It compares options; it is not a
schedule. It counts missing features only, so it says nothing about whether a product is proven at F3's size.
A few places' difference means little; use the groups.

- **Run by:** who keeps the servers running. "Either" means a hosted version also exists.
- **App screens:** whether ready-made chat screens exist for F3's kind of app (React Native). Without them
  F3 builds every chat screen, which the days do not count.
- **Yearly cost:** list prices for 25,000 monthly members, or hosting estimates for software F3 runs.
- **Upkeep:** low is up to about 4 volunteer hours a month, medium 5 to 12, high more than 12 (estimates).
- **Data ownership:** "Flag" means the vendor's terms fall short of C14. Flags never cut an option.

**For comparison, F3 building its own chat** comes to about 750 days on the same estimates (see
`assessments/build-f3-native.md`).

#### Group 1: least to build, up to 45 days (18)

| Rank | Option | Est. days for 1.0 | Run by | App screens | Yearly cost | Upkeep | Data ownership | Main concern |
|---|---|---|---|---|---|---|---|---|
| 1 | Continuwuity | 6 | F3 | No | $3,000 to $7,000 | Medium | OK | Volunteer project with no evidence of running at F3's size (C4 and C17 unproven); admin tools are mostly chat commands, not an API. |
| 1 | Stream Chat | 6 | Vendor | Yes | $22,530 to $41,808 | Low | Flag | Its AI moderation terms let the vendor use data to improve its models, and price rises with monthly users. |
| 1 | Synapse | 6 | Either | No | $8,000 to $18,000 | High | OK | F3 must run a multi-part server; Element aims its free bundle at up to 100 users and sells Synapse Pro for scale, so rooms of 30,000 need a load test. |
| 1 | Tuwunel | 6 | F3 | No | $3,000 to $7,000 | Medium | OK | No published figures for one room of 30,000 members, so C4 and C17 need a load test; admin tools are mostly chat commands, not an API. |
| 1 | Zendrite | 6 | F3 | No | $3,000 to $7,000 | Medium | OK | No size limit is documented and it is actively released (4.0.0 on 13 December 2026), but it is a one-person fork of Dendrite, whose own README talks about hundreds of users. Size is unproven, not ruled out. |
| 6 | Conduit | 21 | F3 | No | $3,000 to $7,000 | Medium | OK | Calls itself beta, does not enforce blocking on the server, and gives no evidence of running at F3's size (C4 and C17 unproven). |
| 7 | Fluxer | 24 | Either | No | $600 to $1,800 | Medium | OK | Less than a year old and changing several times a day (58 contributors, thousands of automatic releases), and it has no message buttons. |
| 7 | Mattermost | 24 | Either | No | Quote needed, plus $8,000 to $18,000 hosting | High | OK | Free servers stop at 250 users, so F3 must buy Enterprise; member reports (P39) need Enterprise Advanced, the top plan, and there is no member block. |
| 9 | Dendrite | 27 | F3 | No | $3,000 to $7,000 | Medium | OK | Its README says it is expected to work well for tens or hundreds of users and it gets only security fixes. That is a warning, not a set maximum, so it is not a documented limit; F3 is roughly 100 times larger. |
| 10 | Gryt | 33 | F3 | No | $600 to $1,800 | Medium | OK | No channel or server size limit that F3 cannot change was found, and F3 can run its own sign-in. It runs on one small database, and F3 can read direct messages only if its app sends them unencrypted. |
| 10 | Rocket.Chat | 33 | Either | Partly | Quote needed, plus $8,000 to $18,000 hosting | High | OK | Free plans stop at 50 users, or 100 connected at once, so F3 needs the Commercial plan, whose price is by quote only. |
| 12 | CometChat | 42 | Either | Yes | $20,388 to $37,788 | Low | Flag | History is kept for 6 months unless F3 pays for more, and unread counts stop in groups above 300 members. |
| 12 | grommunio Chat | 42 | F3 | No | $3,000 to $7,000 | Medium | OK | The server stops at 50,000 active accounts, which is above the 30,000 monthly members required. F3 plans up to 150,000 accounts, so it would have to deactivate people who stop using chat. |
| 12 | Leafen | 42 | F3 | No | $600 to $1,800 | Medium | OK | No limit below F3's size is documented; its own test simulated 30,000 people, but on pages rather than chat. An administrator deleting any member's message was not confirmed, so F3 may have to delete in the author's name. |
| 12 | Mostlymatter | 42 | F3 | No | $3,000 to $7,000 | Medium | OK | A small volunteer team maintains it; it has no reports, no read-only channels and no paid support, so C12 (moderation) rests on F3's own work. |
| 12 | Spacebar | 42 | F3 | No | $3,000 to $7,000 | Medium | OK | Push and reporting are unfinished; 107 contributors since 2020, but a small volunteer team and no numbered releases. |
| 17 | Nerimity | 45 | Either | No | $3,000 to $7,000 | Medium | OK | No threads or group direct messages, only stand-ins. Only 6 contributors and 14 releases, the last in April 2025. |
| 17 | Sendbird Chat | 45 | Vendor | Yes | From $16,788; quote needed | Low | Flag | Large channels hold "up to tens of thousands" of members depending on the plan. No published limit is below 30,000, so F3 needs a written figure. Push also slows to one alert every ten minutes once a channel has 100 or more members. |

#### Group 2: 46 to 75 days (18)

| Rank | Option | Est. days for 1.0 | Run by | App screens | Yearly cost | Upkeep | Data ownership | Main concern |
|---|---|---|---|---|---|---|---|---|
| 19 | Discourse | 51 | Either | No | $3,000 to $7,000 | Medium | OK | The chat API is not in the published docs, so F3 would work from source code and need a plugin for button presses. |
| 20 | Tinode | 57 | F3 | No | $3,000 to $7,000 | Medium | OK | Reactions are missing, but messages carry free-form data that F3 can use for them. Groups stop at 128 members by default; that is a setting, and 30,000 is unproven. |
| 21 | Buzz | 60 | F3 | No | $3,000 to $7,000 | Medium | OK | Push is still experimental, but workflows can call F3's server when messages arrive and F3 runs the database, so it can send its own push. F3 would have to create and hold a digital key for every member. |
| 22 | MangoApps | 63 | Vendor | No | Quote needed | Low | Flag | The server can edit a message for only 15 minutes, which is a limit and not a missing feature; text can carry a link or id. No chat webhook is documented, but new messages arrive over a documented live connection that F3's server could hold for its members. |
| 23 | Agora Chat | 66 | Vendor | Yes | From $17,388; quote needed | Low | Flag | Groups hold 5,000 by default on Enterprise, but that number is listed as customizable, so F3 needs 30,000 in writing. Deleting is better than first reported: a "force" option removes messages past the 7-day limit. |
| 23 | Nextcloud Talk | 66 | F3 | No | $8,000 to $18,000 | High | OK | F3's server can post, edit and delete as a user, but edits are refused after 24 hours, so late backblast changes would need a delete and repost. There is no member block; F3 would control who can start conversations. |
| 23 | TalkJS | 66 | Either | Yes | From $5,748; quote needed | Low | OK | Listed plans stop at 300 members per channel, but the Enterprise plan is custom ("e.g. 10,000+") and the vendor invites requests for more. F3 needs 30,000 in writing. Threads can be built as linked conversations. |
| 23 | Tigase | 66 | F3 | No | $3,000 to $7,000 | Medium | OK | F3 would write threads, reactions and deletion for its app, and some of the English documentation could not be opened. |
| 23 | Zulip | 66 | Either | No | $3,000 to $7,000 | Medium | OK | Messages cannot carry custom data and are grouped by topic, so F3's buttons and threads need workarounds; C10 (custom data) is only partly met. |
| 28 | NetEase Yunxin IM | 69 | Vendor | No | Quote needed | Low | Unknown | English docs exist (over 1,000 archived page addresses, 2022 to 2025), but the live sites refused connections. The 2022 English server menu shows no call to edit a message; the current phone kit does have one. The current server API, group limit and US terms could not be checked. |
| 28 | PubNub Chat | 69 | Vendor | Partly | Quote needed | Low | Unknown | The vendor stores a member list of only 5,000 per channel. The same page says subscribers per channel are unlimited, so F3 would keep the full member list itself for large channels. |
| 30 | Chatto | 72 | F3 | No | $600 to $1,800 | Medium | OK | Reports and blocking are only proposals, but F3 can turn off direct messages and create the conversations itself. In a direct message, moderation needs someone who is in it, so F3 would have to take part or act as the author. |
| 30 | OpenIM | 72 | F3 | No | Quote needed | High | OK | Reactions and threads can be stored in custom messages. The free edition has no call to edit a message; the paid Enterprise edition does, so F3 would have to buy it. |
| 30 | Sceyt | 72 | Either | Partly | $26,028 to $30,828 | Low | Unknown | The vendor's guide shows the server creating channels and sending messages, and its web kit can add or remove members and edit or delete messages. The detailed server pages are empty, and React Native use and channel size are unproven. |
| 30 | Zoom Team Chat | 72 | Vendor | No | Quote needed | Low | Unknown | Every member needs a Zoom account, and there is no live connection for F3's app, so F3 must build its own delivery layer. |
| 34 | Stoat | 75 | F3 | No | $3,000 to $7,000 | High | OK | No threads or message buttons, and all-message push is off above 1,000 members by default; 66 contributors and 76 releases, still version 0.x. |
| 34 | Trycord | 75 | F3 | No | $600 to $1,800 | Medium | OK | Only about three months old: 16 contributors, 8 releases and no stars on GitHub. Alert-everyone stops at 250 people. |
| 34 | Weavy | 75 | Either | Partly | $2,390 to $2,988 | Low | Unknown | A documented web API covers members, messages with custom data, edits, deletes and new-message webhooks, so F3's app can work through it. No live-update kit for React Native was found, and F3 must build threads from custom data. |

#### Group 3: more than 75 days (49)

Main concerns for these are in `scored-options.csv`.

| Rank | Option | Est. days for 1.0 | Run by | App screens | Yearly cost | Upkeep | Data ownership |
|---|---|---|---|---|---|---|---|
| 37 | ConnectyCube | 78 | Either | No | From $2,388; quote needed | Low | Flag |
| 37 | Hylo | 78 | Either | No | $3,000 to $7,000 | Medium | OK |
| 37 | Prosody | 78 | F3 | No | $600 to $1,800 | Medium | OK |
| 40 | Ando | 81 | Vendor | No | $4,500,000 | Low | Flag |
| 40 | Prose | 81 | F3 | No | $1,285,440 to $1,543,608 | Medium | OK |
| 40 | Roomy | 81 | F3 | No | $600 to $1,800 | Medium | OK |
| 40 | SAMA | 81 | F3 | Partly | $3,000 to $7,000 | Medium | OK |
| 40 | Snikket | 81 | F3 | No | $600 to $1,800 | Medium | OK |
| 40 | WuKongIM | 81 | F3 | No | $3,000 to $7,000 | Medium | OK |
| 46 | Haven | 84 | F3 | No | $600 to $1,800 | Medium | OK |
| 47 | ejabberd | 87 | F3 | No | $3,000 to $7,000 | Medium | OK |
| 47 | Google Chat | 87 | Vendor | No | Quote needed | Low | OK |
| 47 | Intabia Fusion | 87 | F3 | No | $8,000 to $18,000 | High | OK |
| 50 | MongooseIM | 90 | F3 | No | $3,000 to $7,000 | Medium | OK |
| 50 | VoltChat | 90 | F3 | No | $600 to $1,800 | Medium | OK |
| 52 | Raven | 93 | Either | No | $3,000 to $7,000 | Medium | OK |
| 53 | Backspace | 96 | F3 | No | $600 to $1,800 | Medium | OK |
| 53 | Carbon Voice | 96 | Vendor | No | $3,900,000 | Low | Flag |
| 53 | Outpost Chat | 96 | F3 | No | $600 to $1,800 | Medium | OK |
| 56 | MirrorFly | 99 | Either | No | Quote needed | High | OK |
| 57 | DCTS | 102 | F3 | No | $600 to $1,800 | Medium | OK |
| 57 | Macro | 102 | Either | No | $8,000 to $18,000 | High | OK |
| 57 | Sharkord | 102 | F3 | No | $600 to $1,800 | Medium | OK |
| 57 | Tencent Cloud Chat | 102 | Vendor | Yes | $15,588 to $24,936 | Low | Unknown |
| 61 | NodeBB | 105 | Either | No | $3,000 to $7,000 | Medium | OK |
| 62 | social.plus | 108 | Vendor | Yes | Quote needed | Low | Unknown |
| 63 | Cord | 111 | F3 | Partly | $8,000 to $18,000 | High | OK |
| 64 | Nexconn | 114 | Vendor | Partly | $31,620 to $53,220 | Low | Unknown |
| 65 | Openfire | 117 | F3 | No | $3,000 to $7,000 | Medium | OK |
| 66 | Databag | 120 | F3 | No | $600 to $1,800 | Medium | OK |
| 66 | Ethora | 120 | Either | Yes | From $7,188; quote needed | Low | OK |
| 68 | Venator | 123 | F3 | No | $3,000 to $7,000 | Medium | OK |
| 69 | QuickBlox | 126 | Either | Partly | From $7,764; quote needed | Low | Flag |
| 70 | Lark | 129 | Vendor | No | Quote needed | Low | Unknown |
| 70 | ZEGOCLOUD In-app Chat | 129 | Vendor | No | $14,688 to $17,676 | Low | Unknown |
| 72 | Ably Chat | 141 | Vendor | Partly | $7,188 to $14,388 | Low | OK |
| 72 | Pachca | 141 | Vendor | No | $1,441,220 | Low | OK |
| 74 | Carbonio CE | 147 | F3 | No | $8,000 to $18,000 | High | OK |
| 74 | Flarum | 147 | F3 | No | $600 to $1,800 | Medium | OK |
| 76 | Nakama | 150 | Either | No | $600 to $1,800 | Medium | OK |
| 77 | Symphony | 162 | Vendor | No | Quote needed | Low | Unknown |
| 77 | Whaller | 162 | Vendor | No | Quote needed | Low | Unknown |
| 79 | Whop | 177 | Vendor | Partly | $0 listed, not promised at this size | Low | Flag |
| 80 | Circle | 180 | Vendor | No | $95,616 to $164,976 | Low | Flag |
| 81 | Troop Messenger | 195 | Either | Partly | Quote needed | Medium | Flag |
| 82 | Nifty | 201 | Vendor | No | $6,276 to $7,776 | Low | Unknown |
| 82 | Wimi | 201 | Vendor | No | Quote needed | Low | Unknown |
| 84 | Beekeeper | 204 | Vendor | No | Quote needed | Low | Unknown |
| 85 | ClickUp Chat | 219 | Vendor | No | Quote needed | Low | Flag |

### Data ownership flags for the user to review

Plain readings of public terms, not legal advice. Exact notes and links are in `scored-options.csv`.

| Option | What the terms say |
|---|---|
| Stream Chat | (d) Terms of Service, last update October 2024, section 11.1: Stream may use data its AI moderation processes "to develop and improve the applicable AI Services and Stream's underlying technologies and models", even after the contract ends. Avoidable by not turning on Stream's AI moderation; no opt-out setting is described. Separately, section 6.1 lets Stream use de-identified, combined data to improve its service, with no opt-out published; only a separately signed agreement would replace these terms. (a) Customer owns its data. (b) Server-side export of channels, messages and users is documented. (c) The data processing addendum (3 November 2026) promises return or deletion of personal data within 60 days of the service ending. ([source](https://getstream.io/legal/)) |
| CometChat | (b, c, d) Terms of Service, undated (read 2026-12-21): F3's data may be used for "maintaining, improving and developing the Services", and this is not limited to de-identified data. No opt-out is published; the terms mention separate agreements only for retention, so F3 would have to negotiate. The terms also say that at termination CometChat need not return the data and may, but need not, delete it, and messages may be deleted after 6 months. The separate data processing addendum (undated) softens this: personal data is returned or deleted within 180 days of the end or of a written request. (a) The terms exclude customer data from what CometChat owns. Self-hosting may avoid most of this; its terms are not published. ([source](https://www.cometchat.com/legal-terms-of-service)) |
| Sendbird Chat | (d) Terms of Service, updated 27 July 2026, section 4.1: Sendbird gets a permanent, irrevocable licence to de-identify F3's usage data and use it for any lawful business purpose; no opt-out is published. The same terms say inputs to its AI services are not used to train AI. (a) F3 keeps control of its data, though ownership is not stated in so many words. (b) Data export is a Pro feature. (c) The data processing agreement (13 August 2026) covers return or deletion. ([source](https://sendbird.com/terms-of-service)) |
| MangoApps | Part b: the customer owns the content, but the published self-serve terms warn that export may not cover all customer data. The terms rule out advertising and general AI training, though de-identified data is exempt; a negotiated contract could differ. ([source](https://www.mangoapps.com/legal/dpa)) |
| Agora Chat | (a, d) Terms of Service, updated 2 June 2022, section 6.2: F3 keeps its copyright, but gives Agora an irrevocable, transferable licence to use, change and distribute the content in any media, not limited to running the service. The privacy policy (22 June 2026) says data is deleted when the customer ends the service, and its no-AI-training promise names only other Agora products, not Chat. (b) No full export promise was found. ([source](https://www.agora.io/en/terms-of-service/)) |
| ConnectyCube | (d) Terms of Use, updated September 2018: F3's content stays its property, but ConnectyCube may collect data generated by use of the app and use it at any time for marketing and to improve its service; no opt-out is published. (b, c) No full export or deletion promise was found in the terms. ([source](https://connectycube.com/terms-of-use/)) |
| Ando | Part b: the owner's export gives messages and members but only file metadata, not the files, and does not say whether private chats are included. Ownership, deletion, and no advertising or AI training are all stated. ([source](https://docs.ando.so/llms-full.txt)) |
| Carbon Voice | Part d: the terms say non-identifiable information might be used to improve its AI, and the data agreement allows AI training on aggregated, de-identified data. The workspace owner owns the content and can have it returned or deleted. ([source](https://www.getcarbon.app/dpa)) |
| QuickBlox | (d) Terms of Service, updated 15 September 2026, sections 7.3 and 7.4: QuickBlox may use data from F3's app for marketing, and gets a permanent licence to use anonymised data for any commercial purpose; no opt-out is published. (a) F3 owns its data. (b, c) At the end F3 must request a backup at least 5 business days ahead, or QuickBlox may destroy the data. ([source](https://quickblox.com/terms-of-service/)) |
| Whop | Part b: the terms say Whop has no obligation to make any data available for export or download. Members keep ownership but give Whop a broad license, and the privacy policy allows de-identified data to be used for marketing and advertising. ([source](https://whop.com/tos/)) |
| Circle | Part d, and part c for de-identified copies: Circle takes a permanent right to use content, in a form that does not identify the author, to improve its products and for other business purposes. It will return and delete identifiable data at the end if asked within 30 days. ([source](https://circle.so/terms)) |
| Troop Messenger | (c) The privacy policy says a member's information may stay in the vendor's archive after the account is deleted. The vendor does not claim to own messages. Hosting it on F3's servers would avoid most of this. ([source](https://www.troopmessenger.com/privacy-policy)) |
| ClickUp Chat | Part d: the terms let ClickUp place advertising on or alongside customer content and look at content to improve the service. Customers keep ownership and data is deleted at the end; no full chat export was found (part b). ([source](https://clickup.com/terms)) |

Terms could not be read or do not say: NetEase Yunxin IM, PubNub Chat, Sceyt, Zoom Team Chat, Weavy, Tencent Cloud Chat, social.plus, Nexconn, Lark, ZEGOCLOUD In-app Chat, Symphony, Whaller, Nifty, Wimi, Beekeeper.

### Step 3: chosen for round 3

On 2026-12-21 the user chose the suggested nine, with the reasonable Matrix servers compared as one entry.
That is **nine entries covering 12 products**.

| Option | Why look closer | What round 3 must settle |
|---|---|---|
| Stream Chat | Least to build, with app screens and vendor-run servers | AI and data terms; price at F3's peak |
| CometChat | App screens, vendor-run, published price | Data terms; unread counts stop above 300 members; 6-month history |
| Sendbird Chat | App screens, vendor-run | Written quote for a 30,000-member channel |
| TalkJS | App screens and the cleanest terms of the paid services | Written quote for 30,000 members; threads are a workaround |
| Matrix (Synapse) | Few features to build, free, F3 holds the data | Load test with a 30,000-member room; heavy upkeep; compare the lighter Tuwunel server |
| Mattermost | Closest to Slack, widely used | Price: free edition stops at 250 users |
| Rocket.Chat | Close to Slack | Price: free plans stop at 50 users |
| Zulip | Free with every feature, moderate upkeep | Topics instead of threads; no custom data on messages |
| Discourse | Free, moderate upkeep, forum included | Chat API is not in the published docs |

**The Matrix comparison** covers four servers that all speak the same open chat standard:

| Server | Why it is in |
|---|---|
| Synapse | The most complete and proven, but the heaviest to run |
| Tuwunel | Lighter to run; its project page says the Swiss government sponsors it and uses it for citizens |
| Continuwuity | Lighter to run; scored the same as Tuwunel |
| Zendrite | The active continuation of Dendrite; young, and kept up by one person |

Three Matrix servers are left out: Conduit (calls itself beta and does not enforce blocking), Dendrite
(security fixes only, meant for tens or hundreds of users) and Venator (says it is not ready for use).

**The other 73 products are cut,** each with its own reason under "Results" and in `results.csv`. They are
recorded under W1 because the user chose from the W1 ranking (round 2, rule 10). No product was cut on
cost, upkeep or data ownership. Fifteen products that ranked level with or above the lowest-ranked choices were passed
over mainly because they are new, unproven at F3's size, or variants of a chosen option.

### How the scores were checked

- A second reviewer scored ten leading options without seeing the first scores. 350 of 370 matched (95%).
  The largest change to any total was 18 days.
- The 20 differences were read one by one. Eight scores were changed.
- 39 scores were aligned where reviewers had read the same situation differently.
- The six cuts were each confirmed at the source. Prices and terms for Stream and CometChat were re-read at
  the vendor's site; most other prices and terms were read once.

## Notes for the next round

- Written quotes are needed from Sendbird, TalkJS, Mattermost and Rocket.Chat. The user must approve any vendor contact.
- Mattermost's and Rocket.Chat's nonprofit programs list 1,000 users ($250 and $300 for three years) and require no
  religious affiliation. Mattermost reviews larger groups case by case.
- Mostlymatter is a build of Mattermost with the user limit raised. Mattermost's write-up should mention it.
- No self-hosted option publishes proof of one 30,000-member channel, so each needs a load test.
