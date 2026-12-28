# Zulip: detailed look

Round 3 write-up. Checked on 2026-12-22. Work days are planning estimates for comparing options, not a schedule.
Read from Zulip's documentation and source code. Nothing was installed or tested.

## At a glance

| Question | Answer |
|---|---|
| What it is | An open source team chat server. Every conversation in a channel has a named topic. |
| Who runs the servers | F3. Zulip also sells hosting (Zulip Cloud), but no way was found to get phone alerts from it into F3's own app. |
| Work for F3 before 1.0 | About 273 days. Most of it (180) is building the chat screens from nothing. |
| Yearly cost at 25,000 members | About $13,000 in the first year for hosting (estimate). About $18,600 if a third of members open chat every day. No licence fee. |
| Upkeep | Medium. An update about once a month, sometimes urgent, and two big upgrades a year. |
| Does F3 own the data (C14)? | Yes, when F3 runs it. |
| Proven at F3's size? | No. The largest figures found are more than 15,000 accounts (mostly inactive), and "over 1,000" people online at once. |
| Room for sudden growth (W4) | Partly. More capacity can be added with short restarts. Posts to a channel holding everyone would get slower. |
| Biggest strength | Fully open source. F3's server can control accounts, channels and each member's alerts. |
| Biggest risk | One channel with 30,000 active members. Zulip's own figure suggests about 15 seconds to send each post there. |

## What F3 would have to build

| Part | Choice | Days | Why (link) |
|---|---|---|---|
| Missing 1.0 features | 2 at 15 days, 4 at 3 days | 42 | P2 (15), P40 (15), P13 (3), P36 (3), P45 (3), P59 (3). P20 and P55 are counted below, not here. |
| Chat screens | api | 180 | No screens to reuse, and [zulip-js](https://raw.githubusercontent.com/zulip/zulip-js/HEAD/README.md) only wraps web requests. |
| Sign-in | easy | 3 | F3's server can [get a member's Zulip key with a signed token](https://zulip.com/api/jwt-fetch-api-key). |
| Channel membership | easy | 3 | One [documented call](https://zulip.com/api/subscribe) creates channels and adds members. |
| Posts from F3's systems | hard | 15 | No supported way to attach custom data. Includes P20. |
| Phone alerts | medium | 15 | F3 runs a small relay. Zulip decides who to alert. Includes P55. |
| Server setup | medium | 15 | An app server and a database server, plus staging. |
| **Total** | | **273** | |

Pinned messages (P11), wanted for 1.0 if possible, would add 15 days.

**Threads.** A topic can do the job of a thread. F3 would create one topic for each backblast. Replies then go into that
topic. F3's app must show the topic as a thread and handle renamed topics. Two limits:

- Zulip sets who can post for a whole channel, not one topic. F3's rule that a newcomer may post only in one preblast
  thread would need another approach, such as sending newcomers' posts through F3's server.
- Topics cannot be nested, so a backblast in an AO channel cannot have threads within its thread.

**Buttons and data.** There are three ways, and none is ideal:

1. **Put a link or workout id in the message text.** F3's app finds it, loads the workout and draws the buttons. This is
   supported and the post can be edited later. It is the basis for the estimate.
2. **Zulip's own button format ("zform").** It exists, but the setting is [marked as not yet documented](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/views/message_send.py), only
   [one fixed layout](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/lib/validator.py) is accepted, and [such messages cannot be edited](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/actions/message_edit.py). F3 edits its posts, so this does not fit.
3. **Attach a hidden data record ("submessage").** The code lets a message's author [attach any JSON data](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/views/submessage.py)
   to it. From the code, the message should stay editable if F3 uses its own type name. Zulip calls this
   [experimental](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/openapi/zulip.yaml), so it could change. It is worth a try on a small copy.

F3's server can post as the real member, using that member's key, so posts show the right name and photo. The same key
is needed to edit the post, because [only the author can edit the text](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/actions/message_edit.py).

**Chat screens.** Zulip's old phone app [was built with React Native](https://raw.githubusercontent.com/zulip/zulip-mobile/HEAD/README.md), so the approach is possible. But Zulip
replaced it in June 2025 with an app in another language and calls the old one unsupported. Its code is open and can be
studied, but it uses [Expo 45 and React 17](https://raw.githubusercontent.com/zulip/zulip-mobile/HEAD/package.json), which are years old. The JavaScript library had its
[last package release in October 2024](https://registry.npmjs.org/zulip-js). It does not manage live updates, storage or retries. Zulip sends live
updates by [holding a web request open](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/subsystems/events-system.md), not by websocket. Ordinary React Native web requests can do that. It
stops when the phone puts the app to sleep, so alerts must cover that time.

**Phone alerts.** Zulip's alert service reaches only Zulip's own app. These are the options for F3's app:

| Route | Works? |
|---|---|
| Watch new messages with a bot | Poor fit. It does not say who should be alerted. F3 would have to work that out. |
| Outgoing webhook | No. It fires only when [the bot is mentioned or messaged directly](https://zulip.com/api/outgoing-webhooks). |
| Zulip sends straight to Apple and Google with F3's keys | The [code allows it](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/lib/push_notifications.py). The [settings comment](https://raw.githubusercontent.com/zulip/zulip/HEAD/zproject/default_settings.py) mentions it for a rebuilt app, but there is no current guide. |
| Point Zulip's relay address at F3's own relay | **Best fit, and the basis for the estimate.** Zulip works out who to alert and [sends the relay the member, the phones and the text](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/lib/push_notifications.py). F3's alert system does the rest. |

Four cautions:

- Neither of the last two routes is a supported product feature. The relay must answer Zulip's own checks as well as send
  alerts, and the format can change with any upgrade.
- The simple way to register a phone is [marked for removal](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/openapi/zulip.yaml). Its replacement encrypts each alert, so F3's app would have to
  decrypt it. That could add work beyond the 15 days.
- Zulip has no alerts for a closed web browser. F3's relay would have to provide them.
- Zulip normally alerts only members who seem to be away. If the app closes without telling the server, an alert can
  arrive [up to 10 minutes late](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/tornado/event_queue.py). At 5:30 AM that matters. F3's app must sign off cleanly, or F3 can turn on alerts
  for members who are online.

## Default notifications set by F3 (P59)

**Yes, for each member and each channel, and F3 can change it later.** But F3's server must act as the member. An
administrator cannot change another member's settings.

1. F3's server asks for the member's key: [`POST /api/v1/jwt/fetch_api_key`](https://zulip.com/api/jwt-fetch-api-key), with a token signed by a secret that only
   F3's servers hold. This must be [turned on in the server settings](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/production/authentication-methods.md).
2. With that key it calls [`POST /api/v1/users/me/subscriptions/properties`](https://zulip.com/api/update-subscription-settings). It sends
   `push_notifications` as true for channel A and false for channel B. One call can cover many channels.
3. The same calls change it again later.

- **Whose credentials:** the member's own. The [code](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/views/streams.py) changes only the settings of the person making the call.
- **Account type:** a normal member account. No administrator account or paid plan is needed.
- **Direct messages and mentions** are separate settings, so they can stay on while channels are quiet.
- **New in Zulip 13:** an administrator can make a channel [start with phone alerts on for new subscribers](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/overview/changelog.md). That applies to
  everyone who joins, so it does not replace the call above.

## Cost

F3 would use the free edition. Every feature is included, and paid plans mainly buy Zulip's alert service (for Zulip's
own app) and support. Hosting figures are **estimates** built from Amazon's published prices, US East, pay as you go,
read on 2026-12-22. F3 uses Google Cloud, whose price tables could not be read automatically, so this needs redoing there.

| Cost | Pilot (500 monthly active members) | Today (25,000) | Planning figure (30,000) | Source and date |
|---|---|---|---|---|
| One-time: purchase, licence or setup fee | $0 | $0 | $0 | [Plans](https://zulip.com/plans/), 2026-12-22 |
| Yearly: licence or subscription | $0 | $0 | $0 | [Plans](https://zulip.com/plans/), 2026-12-22 |
| Yearly: hosting, storage and bandwidth (estimate) | $1,608 | $11,596 | $15,604 | [Servers](https://aws.amazon.com/ec2/pricing/on-demand/), [disks](https://aws.amazon.com/ebs/pricing/), [files](https://aws.amazon.com/s3/pricing/), 2026-12-22 |
| Yearly: add-ons needed: staging server (estimate) | $715 | $1,430 | $1,430 | [Servers](https://aws.amazon.com/ec2/pricing/on-demand/), 2026-12-22 |
| Nonprofit discount, if any (already applied above?) | None needed | None needed | None needed | [Billing](https://zulip.com/help/self-hosted-billing), 2026-12-22 |
| **First-year total** | **$2,323** | **$13,026** | **$17,034** | Sum of the rows above |
| **Three-year total** | **$6,985** | **$40,238** | **$52,492** | Photos add up each year |

**Servers used** (hourly price x 730 hours x 12 months):

| | Pilot | 25,000 | 30,000 |
|---|---|---|---|
| App server | m7g.xlarge, 16 GB, $0.1632 (also holds the database) | m7g.4xlarge, 64 GB, $0.6528 | m7g.4xlarge, 64 GB, $0.6528 |
| Database server | none | r7g.2xlarge, 64 GB, $0.4284 | r7g.4xlarge, 128 GB, $0.8568 |
| Staging server | m7g.large, 8 GB, $0.0816 | m7g.xlarge, 16 GB, $0.1632 | m7g.xlarge, 16 GB, $0.1632 |
| Servers for a year | $2,144 | $10,901 | $14,654 |
| Disks, backups and traffic for a year | $174 | $1,932 | $2,148 |
| Photos in year 1 | $5 | $193 | $232 |

- **Why these sizes.** Zulip advises [32 GB for the app and 32 GB for the database at 2,000 daily users](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/production/requirements.md), then "roughly
  linear". About 4,200 men post on an average day, which gives about 67 GB each. If 8,000 members open chat daily, it is
  about 128 GB each: $18,566 in the first year and $56,857 over three years.
- **Disks and traffic (estimate).** At 25,000: 700 GB of disk at $0.08 a GB, 300 GB of backups at $0.05 a GB, and 1 TB of
  downloads a month at $0.09 a GB, so $161 a month.
- **Photos (estimate).** 640 backblasts a day with two 3 MB photos each is about 1.4 TB a year, at $0.023 a GB a month.
- **Not included:** a standby server, paid support, F3's alert relay, or discounts for paying ahead.

**What drives the price:** members active each day, then the total number of accounts and messages. There is no limit to go over and no
contract. Zulip's free Community plan covers [nonprofits with no paid staff](https://zulip.com/help/self-hosted-billing). F3 would not need it.

**Zulip Cloud** lists at [$6.67 a user a month](https://zulip.com/plans/), or $2,001,000 a year for 25,000. Zulip says most large
nonprofits get a discount, so a real price needs a quote.

## Effort to run

All hours are estimates.

| Work | Estimate | Basis |
|---|---|---|
| Initial setup, staging and production (hours) | 60 to 120 | The "medium" choice (15 days) in the work guide |
| Routine upkeep: updates, backups, monitoring (hours a month) | 6 to 12 | [Maintenance releases about monthly](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/overview/release-lifecycle.md), tried on staging first |
| Major upgrades (hours each, how often) | 8 to 16, twice a year | [Two major releases a year](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/overview/release-lifecycle.md). F3's alert relay must be retested each time. |
| Who responds if it fails at 5:30 AM (F3 or the vendor) | F3 | Free edition has community help only |
| Skills needed (for example Kubernetes, PostgreSQL, Elixir) | Linux and PostgreSQL; some Python | [Requirements](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/production/requirements.md) |
| Servers or services F3 must run | App server, database server, staging server, file storage, alert relay | [Requirements](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/production/requirements.md) |

An update usually means [under 30 seconds of downtime](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/production/upgrade.md), unless the database needs a large change.

## Data ownership

For a server F3 runs:

- **(a) Who owns the content:** F3 and its members. No vendor holds it.
- **(b) Full export:** Yes. The server administrator can [export all public and private data](https://zulip.com/help/export-your-organization), and F3 has the database itself.
- **(c) Deletion by the vendor:** Not applicable. There is no vendor copy.
- **(d) Advertising or AI training:** Not applicable. If F3 signed up for Zulip's own alert service, [basic details about the
  organization](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/production/mobile-push-notifications.md) would go to Zulip. F3 does not need that service.

On Zulip Cloud, a full export including direct messages needs [a paid plan and a request to support](https://zulip.com/help/export-your-organization). The
[Cloud terms](https://zulip.com/policies/terms) were not reviewed in depth, because Cloud does not suit F3.

## Support and staying power

- **Who is behind it.** Kandra Labs makes Zulip. In May 2026 it was [given to a new nonprofit, the Zulip Foundation](https://blog.zulip.com/2026/05/15/announcing-zulip-foundation/), with no
  other owners and no debt.
- **A big leadership change.** On the same day the founder and three senior leaders left to join Anthropic. The product,
  mobile and infrastructure leads were among them. Three of them sit on the [five-person board](https://zulip.com/team/). An interim president was named, and the post
  expected slower development for a quarter. (This write-up was prepared with Claude, which Anthropic makes.)
- **Funding.** Hosting and support customers, and now donations. It says it has [no venture capital](https://zulip.com/help/self-hosted-billing). The foundation's
  budget was not found.
- **Activity since then.** Strong. Zulip 13.0 came out on 2026-11-12 and 13.5 on 2026-12-11 ([releases](https://api.github.com/repos/zulip/zulip/releases?per_page=30)). In the past year, 86
  of the 500 contributors GitHub lists [made changes](https://api.github.com/repos/zulip/zulip/stats/contributors). Several of the busiest were among those who left.
- **Licence.** [Apache 2.0](https://raw.githubusercontent.com/zulip/zulip/HEAD/LICENSE). F3 can use, change and run it for free. If F3 shares copies of the software, it must keep the
  licence and notices and mark changed files. It does not have to publish its own code.
- **Security.** Problems are published openly: [55 notices since 2021, 28 of them in 2026](https://api.github.com/repos/zulip/zulip/security-advisories?per_page=100). In November 2026
  one was critical: [any user could read or delete files on the server and possibly take it over](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/overview/changelog.md). It affected
  servers keeping uploads on local disk, not those using S3-type storage. F3 must be able to update within days.
- **Help for F3.** A public community chat, or a paid plan. Phone support is only in the Enterprise plan, which needs a quote.
- **If it shut down.** F3 would keep the server, data and code, but would need someone else to fix security problems.

## Size and growth

**Documented by Zulip**

- One of Zulip's live-update processes handles [1,000 to 1,500 people at once](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/production/system-configuration.md). A large organization can be spread over
  several. By that figure, 4,000 connected needs three or four, and 8,000 needs six to eight.
- Saving a post takes about [one second for every 2,000 active members in the channel](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/subsystems/sending-messages.md). At 30,000 active members
  that is **about 15 seconds**. At 60,000 it is about 30 seconds. This is our arithmetic, not a test. Members away for a few
  weeks do not count. Zulip says such channels suit occasional announcements.
- First loading can take [several seconds in open organizations with tens of thousands of users](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/subsystems/performance.md). Zulip calls anything over
  one second a bug. F3's app can [ask for less data](https://zulip.com/api/register-queue), and should.
- The size guide is written for "several thousand" daily users. It gives a rule for growing beyond that, not a tested setup.

**Reported by others or in case studies**

| Organization | Size | In one channel? |
|---|---|---|
| Zulip's own community | [More than 15,000 accounts, several hundred active in recent weeks](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/subsystems/performance.md). At [12,000 accounts](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/production/requirements.md) it ran on one 16 GB server. | Zulip mentions public channels with over 10,000 subscribers, mostly inactive |
| FHIR health data community | [About 11,000 registered, in 2020](https://chat-archive.fhir.org/stream/179238-Zulip/topic/how.20to.20describe.20zulip.3F.20Any.20stats.3F.html) | Not stated |
| Technical University of Munich | [4,400 users, over 1,000 online at once](https://zulip.com/case-studies/tum/). High processor use then needed a fix from Zulip. | Not stated |
| GUT contact, a call center | [Over 1,000](https://zulip.com/case-studies/gut-contact/) | Not stated |

**Not found**

- Any published load test.
- Any named organization with 30,000 active members, or 4,000 connected at once. Zulip's site says only
  ["thousands of users online at once"](https://zulip.com/for/events/).
- Any figure for 5,900 channels in one organization. No limit was found, but that is not proof that it works.
- Any channel with 30,000 active members.

**Sudden growth (W4: 60,000 members, 8,000 connected)**

- **How to add capacity:** move to larger servers and start more live-update processes. The second needs
  [a restart](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/production/system-configuration.md), so expect short downtime. Moving to a larger server also means stopping it.
- **Spreading over several app servers** is possible, but Zulip says [care is needed for one organization](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/production/requirements.md) and advises a
  standby instead.
- **What is likely to break first:** posts to very large channels, because each one writes a record for every active member.
  Then showing who is online, which Zulip calls its [largest steady load](https://raw.githubusercontent.com/zulip/zulip/HEAD/docs/subsystems/performance.md). F3 can leave that feature out.
- **Cost:** roughly double the 30,000 figure (estimate).

## Proven and unproven

**Shown by documentation or code**

- F3's server can create accounts, sign members in, manage channels, and post and edit as members.
- F3's server can set each member's alerts for each channel.
- Search, photos, reactions, group messages and reporting are built in.

**Unproven**

- One channel with 30,000 active members, and 4,000 people connected at once.
- 5,900 channels in one organization.
- F3's own alert relay with F3's own app.
- Attaching data to messages through the experimental route.
- Zulip in a current Expo app.
- Search speed after several years of messages (18 to 36 million after five years). It needs no separate search server.

**Hard requirements to watch.** No proof was found that Zulip fails one. Four are weak:

- **C17 (everyone in one channel):** allowed, but likely slow, as above.
- **C10 (custom data):** met only by a workaround.
- **C11 (alerts):** met only through a relay that Zulip does not document for this use.
- **C12 (blocking):** muting is built in. Stopping a person from sending needs F3's work.

## Open questions

1. Is a delay of about 15 seconds acceptable for national announcements? If not, F3 could show those posts from its own system.
2. How long does a post really take with 30,000 active members? A small copy with made-up accounts could measure this without an app.
3. Does attached data ("submessage") work as the code suggests, including after an edit?
4. Will Zulip keep the relay format stable, or support other apps officially?
5. Who will lead Zulip after the interim president, and how is the foundation funded?
6. How will F3 stop members using their own Zulip key to go around F3's rules? The key lets a member do anything their account can.

## Feature table

Levels: E = the engine has it, B = F3 builds on what the engine offers, F = F3 builds it all, X = impossible, ? = unknown.

| Id | Feature | Level | Effort | Note | Evidence |
|---|---|---|---|---|---|
| P1 | Group channels with stored history | E |  | Channels ("streams" in the code). | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/openapi/zulip.yaml) |
| P2 | Threaded replies | B | M | No replies under a parent message. F3 creates one topic per backblast and stores which topic belongs to which post. Topics cannot sit inside topics. | [source](https://zulip.com/help/introduction-to-topics) |
| P3 | One-to-one messages | E |  | Yes. | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/openapi/zulip.yaml) |
| P4 | Group direct messages | E |  | Yes. | [source](https://zulip.com/help/direct-messages) |
| P5 | Reactions | E |  | Several emoji per message, with who reacted. | [source](https://zulip.com/api/add-reaction) |
| P7 | Mentions | E |  | The server records who was mentioned. | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/lib/notification_data.py) |
| P8 | Alert everyone, with a permission | E |  | A wildcard mention, with a setting for who may use it. | [source](https://zulip.com/help/restrict-wildcard-mentions) |
| P12 | Edit and delete own messages | E |  | Allowed by settings, with an optional time limit. | [source](https://zulip.com/help/restrict-message-editing-and-deletion) |
| P13 | Bold, italic, underline, links, emoji | B | S | **Corrected from E.** Zulip has bold, italic, strikethrough, links and emoji, but no underline. F3's app would need its own marker for underline. | [source](https://zulip.com/help/format-your-message-using-markdown) |
| P18 | Search | E |  | Full-text search over what the member can see. | [source](https://zulip.com/help/search-for-messages) |
| P20 | Server posts with data and buttons | B | M | F3 puts a link or workout id in the text and its app draws the buttons. Work counted once, under "Posts from F3's systems". | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/views/message_send.py) |
| P29 | Photos | E |  | Upload, storage and thumbnails. | [source](https://zulip.com/help/share-and-upload-files) |
| P35 | Roles set through the API | E |  | User groups and per-channel permissions. | [source](https://zulip.com/help/user-groups) |
| P36 | Join approval and full removal | B | S | F3 can deactivate an account by API. F3 builds the approval step. | [source](https://zulip.com/api/create-user) |
| P37 | Read-only or restricted channels | E |  | Yes, for each channel. Not for each topic. | [source](https://zulip.com/help/channel-posting-policy) |
| P38 | Admins edit or delete any message | E |  | **Note corrected.** Admins can delete a message they can see, but nobody can edit another person's text. F3's server would edit as the author. | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/actions/message_edit.py) |
| P39 | Report a message | E |  | Reports go to a private moderation channel. | [source](https://zulip.com/api/report-message) |
| P40 | Block a member | B | M | **Note corrected.** Muting hides someone's messages and stops their alerts, on the server. It does not stop them sending. The direct-message permissions apply to the whole organization, not to a pair, so a true block needs a small change to the server or sending through F3's server. | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/starlight_help/src/content/docs/mute-a-user.mdx) |
| P41 | Profiles and list | E |  | Names, photos and custom fields. | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/openapi/zulip.yaml) |
| P45 | Invite links | B | S | Links are for new accounts. F3 builds its own link that adds an existing member to a channel. | [source](https://zulip.com/help/invite-new-users) |
| P46 | Public, private, invite-only channels | E |  | Yes. | [source](https://zulip.com/help/channel-permissions) |
| P47 | Read without joining | E |  | Public web channels. Turning them on also exposes all users' names and channel names on the internet, so F3 may prefer to serve this content itself. | [source](https://zulip.com/help/public-access-option) |
| P48 | One account, many regions | E |  | Yes, in one organization. | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/openapi/zulip.yaml) |
| P49 | Message history kept with no time limit | E |  | Kept unless F3 sets a limit. | [source](https://zulip.com/help/message-retention-policy) |
| P51 | Client library or documented protocol | E |  | Passes on the documented API. **Evidence corrected:** the JavaScript library is not a real chat client library (see Chat screens). | [source](https://zulip.com/api/register-queue) |
| P54 | Channels at any org level | E |  | Yes. Channels are not tied to a team. | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/openapi/zulip.yaml) |
| P55 | All, mentions, direct mentions or none | B | M | Zulip holds these settings and decides who to alert. F3 builds delivery. Work counted once, under "Phone alerts". | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/lib/notification_data.py) |
| P59 | Default notifications set by F3 | B | S | F3's server sets them, acting as the member. See the section above. | [source](https://zulip.com/api/update-subscription-settings) |
| P11 | Pinned messages (1.0 if possible) | F | M | Still an open request. F3 keeps the pinned list itself. | [source](https://api.github.com/repos/zulip/zulip/issues/20745) |
| P32 | Video (1.0 if possible) | E |  | Upload and playback. | [source](https://zulip.com/help/image-video-and-website-previews) |
| P53 | Lists and block quotes (1.0 if possible) | E |  | Yes. | [source](https://zulip.com/help/format-your-message-using-markdown) |
| P56 | Animated GIFs (1.0 if possible) | E |  | Yes. | [source](https://zulip.com/help/animated-gifs) |
| P6 | Custom emoji (later) | E |  | Yes. | [source](https://zulip.com/help/custom-emoji) |
| P10 | Who has read a message (later) | E |  | Yes. | [source](https://zulip.com/help/read-receipts) |
| P15 | Links to messages (later) | E |  | Yes. | [source](https://zulip.com/help/link-to-a-message-or-conversation) |
| P19 | Members' own per-channel settings (later) | E |  | Yes. | [source](https://zulip.com/help/channel-notifications) |
| P24 | Polls (later) | E |  | Built on an API that Zulip calls experimental. | [source](https://zulip.com/help/create-a-poll) |
| P58 | Channels tied to no group (later) | E |  | Yes. | [source](https://raw.githubusercontent.com/zulip/zulip/HEAD/zerver/openapi/zulip.yaml) |

