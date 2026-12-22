# Discourse: detailed look

Round 3 write-up. Checked on 2026-12-22. Work days are planning estimates for comparing options, not a schedule.
Read from Discourse's website, forum and source code (links go to the exact version read). Nothing was installed or tested.

## At a glance

| Question | Answer |
|---|---|
| What it is | Open source forum software with a chat feature built in. F3 would use only the chat part. |
| Who runs the servers | F3 in the main case. Discourse also sells hosting. |
| Work for F3 before 1.0 | About 282 days. Most of it (180) is building the chat screens from nothing. |
| Yearly cost at 25,000 members | About $11,900 for hosting (estimate). No licence fee. |
| Upkeep | Medium to high. Monthly releases, frequent security fixes, and F3's app must be rechecked after each update. |
| Does F3 own the data (C14)? | Yes, when F3 runs it. |
| Proven at F3's size? | The forum, yes. The chat, no. The busiest chat found had 378 people writing in a month. |
| Room for sudden growth (W4) | Partly. Web servers can be added. The database and "alert everyone" messages are the likely limits. |
| Biggest strength | F3's server can act as any member, including setting that member's alerts for each channel. Moderation is strong. |
| Biggest risk | The chat connection is not documented, and the makers say their API changes over time. |

**Decision (2026-12-22): not a finalist.** The user chose this because of fit and work, not because Discourse fails a
hard requirement.

**Discourse has two separate systems, and only one is documented.**

- **Chat** works like Slack, and is what this write-up assesses. The [published API description](https://docs.discourse.org/openapi.json) has no chat calls. A staff
  member [confirmed in February 2024](https://meta.discourse.org/t/296218) that there was no official chat API documentation. The calls can be read in the open
  source code.
- **The forum** (categories, topics, posts and private messages) is [documented](https://docs.discourse.org/). See "The forum route" below.

Because the forum route is documented, C7 is not used as a reason against Discourse.

### The forum route

F3 could build on the forum instead of the chat. This was looked at briefly, not assessed in full.

- **For it:** the calls are documented, and the forum is proven far beyond F3's size. A backblast with replies fits a
  forum topic well.
- **Against it:**
  - It is not built for quick chat. By [default](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/site_settings.yml) a topic title needs 15 characters, a post needs 20, and a member
    waits 5 seconds between posts. F3 could change these.
  - The natural setup is one category for each AO, about 5,900. Discourse was ["not designed to handle thousands of
    categories"](https://meta.discourse.org/t/353920/2).
  - Private messages are titled topics with invited people, closer to email than to direct messages.
  - F3 would still build every screen, and the published description does not cover live updates.

## What F3 would have to build

| Part | Choice | Days | Why (link) |
|---|---|---|---|
| Missing 1.0 features | 1 at 15 days, 3 at 3 days | 24 | P51 (15), P8 (3), P45 (3), P59 (3). P20 and P55 are counted below, not here. |
| Chat screens | api | 180 | No screens to reuse. The only client library handles live updates alone. |
| Sign-in | easy | 3 | [OpenID Connect sign-in is included](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/official_plugins.json), and [member keys](https://meta.discourse.org/t/48536) are documented. |
| Channel membership | hard | 15 | Works, but through undocumented calls made as each member, plus groups and categories. |
| Posts from F3's systems | hard | 15 | Buttons work only on bot posts and cannot be changed later. Includes P20. |
| Phone alerts | medium | 15 | Discourse decides who to alert and sends it to F3's relay. Includes P55. |
| Server setup | high | 30 | Web servers, database, cache, file storage and a load balancer, plus staging. |
| **Total** | | **282** | |

Two judgement calls: a simpler two-server setup would be "medium" (15 days less). P51 (working without a kit or documents)
overlaps a little with the chat screens row, but it is kept so options are compared the same way.

### How stable is the chat API?

- **What the makers say.** In April 2025 co-founder Sam Saffron [wrote](https://meta.discourse.org/t/362648/12) that the API is their internal one and that it
  "evolves and changes shape as months pass". He said this makes it tricky to rely on for critical work. A proper versioned
  API is wanted, but he called it a massive project. No sign of one for chat was found.
- **What changed in the last year.** The [chat address list](https://github.com/discourse/discourse/commits/main/plugins/chat/config/routes.rb) changed 9 times from 2025-12-22 to 2026-12-22. Nearly all were
  additions, such as pinned messages in February. One address was removed, 19 days after it was added. None of the
  basic calls (read, post, edit, react, join, alert settings) was removed or renamed.
- **What is harder to see.** The chat code as a whole had 739 changes in that year. The contents of replies and live updates can
  change without the address changing. There is no version number or warning period.
- **In practice:** F3 should stay on one release, run automatic checks of every call it uses, and only then update.

### Live updates in a React Native app

Discourse does not use websockets. Its MessageBus holds a web request open until something happens, then the app asks
again. React Native can make such requests, so this is possible without Discourse's screens. Three catches:

- The [official library](https://registry.npmjs.org/message-bus-client) (version 5.1.0, November 2026) is written for browsers. It reads the browser's page object as
  soon as it loads, which React Native does not have. F3 would have to adapt it or write a small one. This comes from
  reading the code; it was not run.
- Discourse's own phone app is [built with React Native](https://github.com/discourse/DiscourseMobile), but it shows the website inside the app. It is
  proof for sign-in and alerts, not for chat screens.
- Live updates stop when the phone puts the app to sleep. Only [the last 100 updates](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/global_settings.yml#L210-L211) per channel are kept by default, so the app must
  reload messages when it wakes.

For the web app, F3 must turn on access from another web address ([off by default](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/global_settings.yml#L182-L184)).

### Sign-in

F3's own sign-in can be connected with OpenID Connect or DiscourseConnect. The app then needs a key for each member:

| Route | Status |
|---|---|
| Member approves the app on a Discourse web page, once per device | [Documented](https://meta.discourse.org/t/48536). An extra screen for members. |
| F3's server asks for the key while acting as the member, so no screen appears | The [current code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/app/controllers/user_api_keys_controller.rb#L707-L712) appears to allow it, and a comment says other programs rely on it. But staff [said in 2017](https://meta.discourse.org/t/73669/3) that it needs a plugin. **Needs a test.** |

Default limits are [50 requests a minute and 4,000 a day](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/global_settings.yml#L245-L249) for each member key, and 60 a minute for F3's server in total. F3 must raise
them. On its own servers it can.

### Channels and members

- Every channel belongs to a "category", which sets who can see and post. A private channel needs its own category and
  group. Several channels with the same access can share one category.
- The call that adds other people [works only for direct messages](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/services/chat/add_users_to_channel.rb). For normal channels, F3's server must
  [join as the member](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/controllers/chat/api/channels_current_user_membership_controller.rb), or let a group join automatically. Removing a member is a direct administrator call.
- Someone who can read but not post [cannot be a member of the channel](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/lib/chat/guardian_extensions.rb), so gets no unread count or alert. For an announcement
  channel, F3 can "close" it instead: members stay in, and only Discourse staff accounts can post.

### Threads, buttons and data

- **Threads** are complete: replies, unread state and alert levels. They are switched on for each channel.
- **Buttons ("blocks").** Only [bot accounts can post them](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/services/chat/create_message.rb). Each has an id F3 chooses, up to 255 characters, and the app can read it. The
  separate hidden value [is not sent to the app](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/serializers/chat/blocks/elements/button_serializer.rb). The [edit call](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/services/chat/update_message.rb) changes text and photos, not buttons.
- **A plugin is not strictly needed.** A press inside Discourse stays there. But F3 builds the app, so F3's button can call
  F3's server directly, using the id.
- **Best fit:** put a workout link in the text and let F3's app draw the buttons. Then F3's server can post under the member's own
  name and edit later. This is the basis for the estimate.
- **Mentions are capped.** A message with more than [5 mentions (10 at most)](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/settings.yml) [alerts none of the people named](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/lib/chat/notifier.rb). A backblast often names
  more than 10 men. F3 would send those alerts itself or change the code.

### Phone alerts to F3's own app

This is better than round 2 suggested. When a member's key includes a "push address", Discourse
[sends each alert to that address](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/app/services/hub_push_notification_pusher.rb), with the member's device id, title, text and channel. F3's relay passes it to Apple and Google.
Discourse has already applied the channel's alert level, mutes and blocks. The address must be on an
allowed list, which is a [hidden setting](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/site_settings.yml#L4670) changed on the server. F3's web app needs its own
browser alerts through the same relay.

## Default notifications set by F3 (P59)

**Yes, for each member and each channel, and F3 can change it later.**

1. F3's server calls `PUT /chat/api/channels/CHANNEL_ID/notifications-settings/me`
   ([address](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/routes.rb), [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/controllers/chat/api/channels_current_user_notifications_settings_controller.rb)).
2. It sends `notifications_settings` with `notification_level` set to `always` for channel A, and `mention` or `never` for channel B.
3. The same call changes it again.

- **Whose credentials:** one administrator API key made for "all users", with the member named in the request header (by username or
  [F3's own user id](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/lib/auth/default_current_user_provider.rb)). Discourse treats the call as coming from that member. There is no call where an administrator
  names another member in the address, and no narrower key for this call.
- **Account type:** the member's normal account. No paid plan is needed. The member must already be in the channel.
- **The starting point already fits F3.** New channel members [start at "mention"](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/models/chat/user_chat_channel_membership.rb) and direct messages start at "always". So F3 only changes
  the one or two AOs each man attends.
- **One adjustment:** "mention" includes `@all` and `@here`. To limit it to direct mentions, F3 also turns on the member's
  ["ignore channel-wide mentions" option](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/plugin.rb#L101). That applies to all of the member's channels.
- One call covers one channel. At the default 60 calls a minute, setting 30,000 members takes over 8 hours, so raise the limit.

## Cost

Discourse is free to run. Hosting figures are **estimates** from DigitalOcean's published prices, read on 2026-12-22. F3 uses
Google Cloud, so this needs redoing there. No published sizing for chat was found, so the server sizes are a guess.

| Cost | Pilot (500 monthly active members) | Today (25,000) | Planning figure (30,000) | Source and date |
|---|---|---|---|---|
| One-time: purchase, licence or setup fee | $0 | $0 | $0 | [Open source](https://github.com/discourse/discourse), 2026-12-22 |
| Yearly: licence or subscription | $0 | $0 | $0 | Same |
| Yearly: hosting, storage and bandwidth (estimate) | $636 | $11,324 | $13,353 | [Servers](https://www.digitalocean.com/pricing/droplets), [databases](https://www.digitalocean.com/pricing/managed-databases), [load balancers](https://www.digitalocean.com/pricing/load-balancers), [files](https://www.digitalocean.com/pricing/spaces-object-storage), 2026-12-22 |
| Yearly: add-ons needed (staging) (estimate) | $288 | $576 | $576 | [Servers](https://www.digitalocean.com/pricing/droplets), 2026-12-22 |
| Nonprofit discount, if any (already applied above?) | None | None | None | Applies to Discourse's own hosting only |
| **First-year total** | **$924** | **$11,900** | **$13,929** | |
| **Three-year total** | **$2,772** | **$36,071** | **$42,229** | Adds photo storage growth |

How the monthly figures add up:

| Item | Pilot | 25,000 | 30,000 |
|---|---|---|---|
| Web servers | 1 at $48 (8 GB, everything on it) | 2 at $168 (8 processors, 16 GB) = $336 | 3 at $168 = $504 |
| Database (16 GB) with a standby copy | included above | 2 at $244.35 = $488.70 | $488.70 |
| Cache (4 GB) | included above | $60 | $60 |
| Load balancer | none | 2 nodes at $12 = $24 | $24 |
| File storage | $5 | $5 | $5 |
| Extra downloads (3,000 GB guess) | none | $30 | $30 |
| Staging server | $24 | $48 | $48 |
| **Monthly** | **$77** | **$991.70** | **$1,159.70** |

- Photos: a guess of 1,500 a day at 1 MB each for 25,000 members, 20% more for 30,000. Storage past 250 GB costs $0.02 per GB a month.
  At 25,000 that adds about $124 in year two and $246 in year three.
- The standby is assumed to cost the same as the main database. Without it, 25,000 members would cost about $9,000 a year.
- Not included: F3's own alert relay, email, tax, support contract or paid help.

**Discourse's own hosting** ([prices](https://www.discourse.org/pricing)):

| Plan | Price | Note |
|---|---|---|
| Pro | $100 a month | 500,000 page views and 100,000 emails a month |
| Business | $500 a month, $3,000 a year after 50% off | Members and chat are unlimited. 300,000 emails a month. |
| Enterprise | Quote needed | Custom plugins, 99.9% uptime promise |

The 50% discount needs a 501(c)(3) letter and covers Pro and Business only. Hosting would remove most server work.
But F3 could not change the hidden alert setting or raise request limits itself, and no published answer was found on whether Discourse would. No
published plan promises 4,000 people connected to chat at once.

## Effort to run

All figures are estimates.

| Work | Estimate | Basis |
|---|---|---|
| Initial setup, staging and production (hours) | 60 to 120 | Several services, limits, alert relay settings and backups |
| Routine upkeep: updates, backups, monitoring (hours a month) | 10 to 16 | [Monthly releases, each supported for about two months](https://releases.discourse.org/) |
| Major upgrades (hours each, how often) | 8 to 16, twice a year | Longer-support releases come every 6 months and last about 8 months |
| Who responds if it fails at 5:30 AM (F3 or the vendor) | F3 | F3 runs it |
| Skills needed (for example Kubernetes, PostgreSQL, Elixir) | Linux, Docker, PostgreSQL, Redis; some Ruby to read the code | [Install guide](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/docs/INSTALL.md) |
| Servers or services F3 must run | Web servers, PostgreSQL, Redis, file storage, load balancer, F3's alert relay | See Cost |

## Data ownership

For servers F3 runs:

- **(a) F3 or its members own the content:** Yes. It sits in F3's database. No vendor terms apply.
- **(b) Export everything:** Yes. F3 has the full database and files, including private channels and direct messages.
- **(c) Vendor deletes its copy:** Not needed. The vendor has no copy.
- **(d) No advertising or AI training:** Yes. The vendor does not receive the content. F3 should leave outside AI services off.

For Discourse's own hosting, (d) needs a flag. Its [privacy notice](https://www.discourse.org/privacy) says customer data is not given to outside AI companies for
training, but may be used to improve Discourse's own AI models as far as the customer contract allows.

Two settings matter. Channel messages are [deleted after 90 days by default](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/settings.yml); F3 must set this to 0, which staff [confirm](https://meta.discourse.org/t/377186/3) keeps them
forever. Direct messages are kept by default.

## Support and staying power

- **Owner:** Civilized Discourse Construction Kit, Inc., founded in 2013. It reports [79 team members](https://www.discourse.org/about).
- **Funding:** paid hosting, plus [$20 million from investors in 2021](https://blog.discourse.org/2021/08/discourse-series-a). It then reported over $10 million a year in revenue.
- **Licence:** [GPL 2.0](https://github.com/discourse/discourse). F3 may run and change it freely. If F3 gives a changed copy of the server to others, it must share that source code. F3's
  app talks to it over the network and contains none of its code. F3 should have this confirmed if it copies any.
- **Activity:** 8,243 changes from about 127 named contributors (some are robots) in the last year. Version 2026.11.0 came out on 2026-11-24.
- **Security:** handled openly, but there is a lot of it. Discourse published [187 security notices](https://github.com/discourse/discourse/security/advisories) in the last 12 months: 1 critical, 36
  high. Two high ones let live chat messages reach signed-in people who should not have had them
  ([May](https://github.com/discourse/discourse/security/advisories/GHSA-j7wq-rf5c-8783), [September](https://github.com/discourse/discourse/security/advisories/GHSA-gh4f-qr62-vx8q)). F3 must update promptly, which pulls against staying on one tested version.
- **Help:** a busy public forum. Paid support comes with hosting. No support contract for self-run servers was looked into.
- **If it shut down:** F3 keeps the code, servers and data. But F3 could not maintain it alone for long.
- **Focus:** chat is a side feature of a forum product.

## Size and growth

| Question | Documented | Reported by others or public counts | Not found |
|---|---|---|---|
| 30,000 members in one channel | No limit in the code for public and category channels. Automatic joining [stops at 10,000](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/services/chat/auto_join_channels.rb), a [hidden setting](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/settings.yml) F3 can raise; it also skips people not seen for 30 days. | None | Any test, or any named site with thousands in one channel |
| 4,000 connected at once | MessageBus says it can handle ["thousands of concurrent long polls"](https://github.com/discourse/message_bus). That is a general claim, not a chat test. | See below | Any chat load test |
| About 5,900 channels | No channel limit found. Staff call [500 to 1,000 categories safe](https://meta.discourse.org/t/57022/2), and said Discourse was ["not designed to handle thousands of categories"](https://meta.discourse.org/t/353920/2). | One site shows 10,830 open chats, but that count includes direct messages | A site with thousands of group channels |
| Group direct messages | [20 people, 100 at most](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/settings.yml) | | |

"No limit found" does not mean it can handle it. In August 2025, asked about 150 to 200 channels and up to 10 million messages, staff
[said](https://meta.discourse.org/t/377186/9) they could not speak with certainty, because few customers use chat at that scale.

**Public counts read on 2026-12-22.** The forum is proven far beyond F3's size. The chat is not.

| Site | People active in 30 days (whole site) | People who wrote in chat in 30 days | Chat messages in 30 days |
|---|---|---|---|
| [Cfx.re](https://forum.cfx.re/about.json) | 619,525 | Not shown | Not shown |
| [Roblox developers](https://devforum.roblox.com/about.json) | 103,109 | Not shown | Not shown |
| A public forum with adult content (not named or linked here) | 38,101 | 378 | 4,035 |
| [OpenAI](https://community.openai.com/about.json) | 25,232 | 22 | 5,405 |
| [Discourse's own forum](https://meta.discourse.org/about.json) | 1,772 | 49 | 1,817 |

F3 expects 10,000 to 20,000 messages a day. That is over 50 times the busiest chat in this sample. About 30 public sites were checked and most show no chat
counts, so busier ones may exist, including private ones. None of these sites shows how many people are in one channel.

**Keeping categories under the safe figure.** F3 has about 580 regions. One category for each region, with its open AO channels inside,
stays near 600. But every private channel with its own member list needs its own category. If most AOs wanted one, F3
would pass 1,000 quickly.

**Adding capacity (W4: 60,000 members, 8,000 connected).**

- Web servers can be added behind a load balancer while the site runs. Discourse's [guide](https://github.com/discourse/discourse_docker) says separate containers allow
  several servers and shorter update breaks.
- Moving to a bigger database usually means a short break (general knowledge, not from Discourse's documents).
- Doubling the web servers from three to six would add about $504 a month. The database might also need to grow; that is not priced.

**What would probably break first** (from reading the code, not a test):

1. **`@all` in a channel holding everyone.** The server [handles members one by one](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/jobs/regular/chat/notify_mentioned.rb): a permission check, a saved notice and an alert for each. With 30,000
   members, alerts would go out over time, and other background work could wait behind them.
2. **Live updates under load.** When requests queue for more than [a tenth of a second](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/global_settings.yml#L284), the server turns live updates away for 30 to 150 seconds to protect
   itself. At 5:30 AM, chat would look frozen just when it is needed.
3. **The database.** One main PostgreSQL server takes all writes.

## Proven and unproven

**Proven from code or documents**

- F3's server can act as any member, and can set each member's alert level for each channel.
- Threads, reactions, search, reporting, blocking and message removal exist on the server.
- Alerts can be sent to an address F3 controls, after Discourse applies the member's settings.
- The forum side runs at many times F3's size.

**Unproven**

- 30,000 members in one chat channel, or 4,000 connected to chat at once.
- Thousands of channels and their categories.
- Live updates and chat screens in an Expo app. No example was found.
- Getting a member's key without an approval page.
- How often an update would break F3's app.
- The server sizes and cost.

## Open questions

1. Settled: C7 is not used against Discourse, because the forum API is documented (2026-12-22).
2. Can F3's server create a member's key silently? A small copy of the server could answer this.
3. How many private channels does F3 need? This decides whether the category limit matters.
4. Would Discourse, if it hosted F3, set the alert address and raise the limits, and what would Enterprise cost?
5. Does Discourse plan a versioned chat API?
6. Is any customer running chat with thousands of people in one channel?

## Feature table

Days: S is 3, M is 15, L is 60. E means the engine provides it, B means it has the pieces, F means F3 builds it.

| Id | Feature | Level | Effort | Note | Evidence |
|---|---|---|---|---|---|
| P1 | Group channels | E |  | Each belongs to a category. History is kept once the 90-day setting is changed. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/routes.rb) |
| P2 | Threaded replies | E |  | Switched on for each channel. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/routes.rb) |
| P3 | One-to-one direct messages | E |  | New members (trust level 0) cannot start one until F3 changes a setting. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/settings.yml) |
| P4 | Group direct messages | E |  | 20 people by default, 100 at most. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/settings.yml) |
| P5 | Emoji reactions | E |  | Up to 30 different emoji on a message. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/lib/chat/message_reactor.rb) |
| P7 | Mention a person | E |  | More than 5 mentions (10 at most) in a message alerts nobody named. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/lib/chat/notifier.rb) |
| P8 | Alert everyone, with control over who may | B | S | `@all` and `@here` are on or off for a whole channel. F3's app or server must limit who uses them. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/lib/chat/notifier.rb) |
| P12 | Edit and delete own messages | E |  |  | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/routes.rb) |
| P13 | Basic rich text | E |  | Underline uses `[u]` tags. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/frontend/discourse-markdown-it/src/features/bbcode-inline.js) |
| P18 | Message search | E |  | Covers channels the member has joined and direct messages. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/services/chat/search_message.rb) |
| P20 | Posts with data and buttons | B | M | Bots only; buttons cannot be edited. Counted in the posts row. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/services/chat/create_message.rb) |
| P29 | Photo upload | E |  | 10 MB limit by default. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/site_settings.yml#L2581) |
| P35 | Roles | E |  | Groups, category permissions, moderators and administrators. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/lib/chat/guardian_extensions.rb) |
| P36 | Join requests and full removal | E |  | Groups take join requests. Suspending an account shuts it out everywhere. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/routes.rb) |
| P38 | Admins edit or delete any message | E |  |  | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/lib/chat/guardian_extensions.rb) |
| P39 | Report a message | E |  | Reports go to a review queue. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/services/chat/flag_message.rb) |
| P40 | Block a member | E |  | Server stops direct messages and alerts. Members need trust level 2 for "ignore" until F3 changes a setting. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/site_settings.yml#L3027) |
| P41 | Profiles | E |  |  | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/routes.rb) |
| P45 | Invite links | B | S | Links add people to the site and groups. F3 connects groups to channels. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/routes.rb) |
| P46 | Public, private and invite-only channels | E |  | A private channel needs its own category and group. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/models/chat/category_channel.rb) |
| P51 | Client kits or documented protocol | B | M | No chat kit and no chat documentation. See C7 above. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/routes.rb) |
| P54 | Channels at any org level | E |  |  | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/models/chat/category_channel.rb) |
| P55 | App-wide alert choice | B | M | No single switch. F3 stores the choice and applies it in its relay or channel by channel. Counted in the phone alerts row. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/jobs/regular/chat/notify_watching.rb) |
| P37 | Read-only channels | E |  | "Closed" channels: members read, only Discourse staff accounts post. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/lib/chat/guardian_extensions.rb) |
| P47 | Reading without joining | E |  |  | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/lib/chat/guardian_extensions.rb) |
| P48 | One account in many regions | E |  |  | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/models/chat/user_chat_channel_membership.rb) |
| P49 | History without a time limit | E |  | Set channel retention to 0. The default is 90 days. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/settings.yml) |
| P59 | Default notifications set by F3 | B | S | One call per member and channel. See above. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/controllers/chat/api/channels_current_user_notifications_settings_controller.rb) |
| P11 | Pinned messages (1.0 if possible) | E |  | Added February 2026. Must be turned on. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/settings.yml) |
| P32 | Video (1.0 if possible) | E |  | F3 must allow video files and raise the size limit. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/site_settings.yml#L2586) |
| P53 | Lists and quotes (1.0 if possible) | E |  |  | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/models/chat/message.rb) |
| P56 | Animated GIFs (1.0 if possible) | E |  | As uploaded pictures or links. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/models/chat/message.rb) |
| P6 | Custom emoji (later) | E |  | For the whole site, not one region. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/config/routes.rb) |
| P10 | Who has read a message (later) | B | M | The server stores each member's last read message but does not show it to others. Needs a plugin. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/models/chat/user_chat_channel_membership.rb) |
| P15 | Link to or forward a message (later) | E |  |  | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/config/routes.rb) |
| P19 | Alert level per channel (later) | E |  | Never, mentions or always, plus timed mute. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/controllers/chat/api/channels_current_user_notifications_settings_controller.rb) |
| P24 | Polls (later) | F | M | Polls exist for forum posts, not chat. | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/models/chat/message.rb) |
| P58 | Channels tied to no org (later) | E |  |  | [code](https://github.com/discourse/discourse/blob/2a49113860a18f456538df9b41ffa5f4cfdbfecb/plugins/chat/app/models/chat/category_channel.rb) |

### Corrections to round 2

| Item | Round 2 said | Now |
|---|---|---|
| P20 | F3 must add a plugin for button presses | Not strictly. F3's app can call F3's server directly. New limits found: bots only, and buttons cannot be edited. |
| P55 | F3 needs its own push | Discourse can send ready-made alerts to F3's relay, with its settings applied. |
| P7 | No note | Mentions stop alerting above 5 names (10 at most). |
| P37 | No note | Read-only members cannot be channel members; use "closed" channels. |
| P49 | F3 changes the setting | Confirmed. 0 means keep forever. |
| Channel size | Automatic joining stops at 10,000 | Confirmed. It also skips people not seen for 30 days. |
| Yearly cost | $3,000 to $7,000 | About $11,900 at 25,000 members, with a standby database (estimate). |
| Plan | Self-host because F3 needs a plugin | The plugin reason is weaker. Hosting is still limited by hidden settings, request limits and the data flag. |

No feature level (E, B or F) changed.
