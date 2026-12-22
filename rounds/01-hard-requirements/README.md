# Round 1: Hard requirements

Status: approved

Approved by: BigGillyStyle (repo owner), 2026-12-21, including the six rule readings below

## Goal

Remove every option that cannot be the engine behind the Commz tab of F3's own app, so later
rounds spend their time on the few that can.

## Options entering this round

838 options. The full list is in `input.csv`.

| Group | Options | How it is treated |
|---|---|---|
| Commercial and open source tracks | 566 | Assessed against the cutoff criteria |
| Chat engines in the build track | 49 | Assessed the same way; listed below |
| App frameworks in the build track | 28 | Checked against C16 only |
| Everything else in the build track | 195 | Kept as building blocks unless discontinued |

### Chat engines in the build track

All 33 in "Commercial chat SDKs and APIs": `stream-chat`, `sendbird-chat`, `cometchat`, `pubnub-chat`, `talkjs`, `twilio-conversations`, `agora-chat`, `social-plus-build`, `weavy`, `mirrorfly`, `quickblox`, `connectycube`, `rocket-chat-embedded`, `vonage-conversation-api`, `zegocloud-in-app-chat`, `tencent-cloud-chat`, `nexconn`, `easemob`, `mesibo`, `photon-chat`, `openim-build`, `sceyt`, `ably-chat`, `ethora`, `minchat`, `chatkitty`, `liveblocks`, `velt`, `superviz`, `infobip`, `applozic`, `netease-yunxin-im`, `apphitect`.

Another 16 that are complete chat services or servers, or the developer platform of one:
`tinode-build`, `cord`, `nakama`, `azure-communication-services`, `zulip-server`, `zulip-api`, `mattermost-server`, `mattermost-developer-platform`, `rocket-chat-server`, `rocket-chat-developer-platform`, `campfire-source`, `stoat-source`, `spacebar-source`, `huly-platform-source`, `openteam`, `chatwoot`.

## Cutoff criteria

The requirements were agreed on 2026-12-20 and 2026-12-21; the wording comes from `criteria.md`.
The user agreed the "cut when" column on 2026-12-21. C17 was added the same day,
after the first results, and tested on every product and chat engine still in. The table is
sorted by id. C2 and C6 were withdrawn, C14 is only flagged, and C16 has its own table below.

The checks were run in a different order, starting with those that rule out the most options:
C1, C7, C9, C10, C8, C15, C3, C11, C12, C13, C4, C5, then C17. An option is cut at the first one it fails.

| Id | Criterion | An option is cut when |
|---|---|---|
| C1 | Still sold or actively maintained: a release or documented update in the last 12 months. | It has been shut down, archived or closed to new customers, or its last release, code change or dated update is more than 12 months before the date checked. |
| C3 | Supports public and private group channels, threaded replies, one-to-one and group direct messages, emoji reactions, mentions, and photo uploads. | The documentation shows that any one of the listed features is missing and cannot be added using the engine's own message data. |
| C4 | Handles 30,000 monthly active members and 4,000 connected at once (planning figures from "Size of F3"). | A documented limit is below 30,000 monthly active members or 4,000 connected at once on every plan. |
| C5 | Can be contracted for or used by a US nonprofit, with English documentation. | It is not sold to or licensed for US organizations, or has no English documentation. |
| C7 | **Can sit behind F3's own app.** Offers a server API plus a client SDK or documented protocol usable from React Native (Expo) and the web, so F3 builds the screens. A product usable only through its own apps or an embedded web page fails. | Members can use it only through its own apps, web pages or an embedded page. Also cut if it is only a client app with no server or service of its own. |
| C8 | **Uses F3's accounts.** Members sign in through F3's existing sign-in, for example by F3's server issuing the engine's tokens. No separate sign-up or engine-held passwords for members. | Every member must hold a separate account or password with the engine. |
| C9 | **F3's server controls membership and permissions.** Through a server API, F3 can create and archive channels, add and remove members, and decide who can read or post in each channel. This includes managing the members and settings of private channels without an admin having to join them. | Its server API cannot create channels, or cannot add and remove members. |
| C10 | **F3's server can post, edit and delete messages with custom data.** It can post as a bot or show a member's name on a post, and attach structured data (for example a workout id and post type) that the app can read and render, including as buttons. | Its server API cannot post, edit or delete messages, cannot show a member's name on a post, or cannot carry custom data. |
| C11 | **Push fits F3's pipeline.** Either the engine sends iOS, Android and web push that F3 can control per user, or it tells F3's server about new messages (webhook or event stream) so F3 sends push itself. Either way, a member can choose all messages, mentions including `@channel`, direct mentions only, or none. | It offers neither its own mobile push nor any way to tell F3's server about new messages. |
| C12 | **Moderation is possible.** F3 can delete any message, handle reported messages (including in private channels) and block a member from contacting another, through the API or built-in tools. Needed for 1.0; extras such as limiting who may use `@channel` can follow. | Messages cannot be deleted by F3, or there is no way to stop one member contacting another. |
| C13 | **Separate test and live environments.** F3 can run a staging setup fully isolated from production (separate instance, project or keys). | The vendor allows only one environment, and a second account or server is not possible. |
| C15 | **Channels are not locked to one group.** With one account, a member can be in channels belonging to one org at any level (AO to Nation), several orgs, or no org. An engine that shuts each channel inside a single team or workspace fails, unless all of F3 can work inside one. | Channels exist only inside separate teams or workspaces, and F3 cannot fit in one of them. |
| C17 | **One channel can hold all of F3's members.** A single channel can have every F3 member in it, with its normal features. | A documented limit is below 30,000 members, or below 4,000 connected at once, on every plan, and cannot be raised by a setting or contract. |

For app frameworks only:

| Id | Criterion | An option is cut when |
|---|---|---|
| C16 | **Fits Convergence's choice of Expo.** Applies only to the "App frameworks" category: the framework must be Expo, something Expo is built on, or usable with an Expo app (including as its later desktop wrapper). | It is an alternative to Expo that an Expo app cannot use. |

Never a reason to cut:

- **C14, data ownership.** Checked only for options that pass everything else, and flagged for the
  user.
- **Cost (W2) and effort to run (W3).** Recorded in a later round for the user to review.

## Method

1. **Shut-down check first (C1),** for every option including building blocks.
2. **Then C7.** Look for developer documentation on the vendor's or project's own site.
3. **Then the remaining criteria** in the order given above, for options that are still in.
4. **Every cut has a link** to the page that supports it and the date it was checked.
5. **When the answer cannot be found,** keep the option and start the reason with "could not
   verify".

### Rule: no sign of a developer API

Most products made only for their own apps never say "we have no API". Under step 5 alone, they
would all be kept as "could not verify". **Agreed by the user on 2026-12-21:** cut under C7
when all three of these turn up no messaging API, SDK or documented protocol:

1. the product's own website, including its footer and any developer or integrations page;
2. its help center or documentation;
3. a web search for the product name with "API" or "SDK".

The reason must read "no messaging API found (site, help and search checked)". If any of the
three could not be read, keep the option as "could not verify". An API that covers only members,
events or payments does not count.

### Checking the work

Before the user reviews the round, a second pass re-checks every option kept, every option marked
"could not verify", and a random 10% of the cuts. If more than 1 in 20 of the sampled cuts is
wrong, the affected category is redone.

## Results summary

**496 of the 838 options are cut and 342 go forward.** The user approved these results on 2026-12-21.

| Group | Entered | Cut | Kept | Of those kept, main question still open |
|---|---|---|---|---|
| Commercial products | 344 | 293 | 51 | 32 |
| Open source products | 222 | 160 | 62 | 12 |
| Chat engines in the build track | 49 | 14 | 35 | 5 |
| App frameworks | 28 | 20 | 8 | 0 |
| Other building blocks | 195 | 9 | 186 | 1 |

So 148 products and chat engines remain in the running, some of them the same product listed twice.
The other 194 are parts that only matter if F3 builds its own chat.

### Why options were cut

| Reason | Options |
|---|---|
| F3 could not build its own screens on it (C7) | 320 |
| Shut down, closing or not updated in 12 months (C1) | 43 |
| F3's server could not control channels or who is in them (C9) | 40 |
| F3's server could not post, edit or delete messages as needed (C10) | 31 |
| Missing a core chat feature (C3) | 22 |
| App framework that does not fit Expo (C16) | 20 |
| Members would need their own account with the vendor (C8) | 11 |
| One channel could not hold all of F3's members (C17) | 4 |
| No English documentation (C5) | 3 |
| All of F3 could not fit in one team (C15) | 1 |
| F3 could not remove a member's message (C12) | 1 |

An option is counted once, under the first reason found. It may fail others too.

### Worth knowing

- **Slack is cut.** Its API terms do not allow building a replacement for it.
- **Microsoft Teams is cut.** One team holds at most 1,000 channels; F3 has more than 5,000 AOs.
- **Twilio, Webex, Zoho Cliq and Liveblocks are cut on channel size (C17).**
- **Band is cut.** Its API covers posts and albums, not chat.
- **Kept does not mean good.** This round only asks whether an option could work. Several kept
  options are young, small or awkward fits. Round 2 compares them.
- **Huly** passes on dates, but its own page says the project is frozen. Intabia Fusion is a fork
  that is still maintained.

### Data ownership flags for the user (C14)

Nothing was cut for these.

| Option | Concern |
|---|---|
| Stream Chat | If its AI moderation is used, its terms let it use customer data to improve its models. |
| CometChat | Listed plans keep messages for 6 months, and the terms allow deletion after that. |

This check is incomplete. Terms were not read for every kept commercial product, so no flag does
not mean a pass. Where a gap is known, the option's reason says so.

### How the shared rules were read

Reviewers first read some rules differently, so one reading was set for everyone. **These readings
need the user's agreement with the round:**

1. **Custom data (C10):** an engine passes if the message text can carry a link or id.
2. **F3's accounts (C8):** an engine passes if F3's server can create the accounts and members sign
   in through F3's own login.
3. **Controlling membership (C9):** it counts if F3's server holds a member's access and joins or
   leaves channels for them. Changing the product's source code does not count.
4. **Blocking (C12):** an engine without its own blocking passes if F3's server can control who may
   message whom.
5. **Terms of use (C7):** terms that bar replacing the vendor's own app are a cut. General wording
   about "competing products" is not, but is noted.
6. **Unpublished APIs (C7):** a product with chat that advertises an open API without saying what it
   covers is kept as "could not verify".

### How reliable this is

- A second pass re-checked every option kept in the first pass. 39 of them were then cut, and 19
  first-pass cuts were brought back, mostly because of the shared readings above.
- A separate reviewer assessed 48 randomly chosen cuts without seeing the first decision and agreed
  on 46 (96%). That is inside the 1-in-20 limit, but not by much. Both differences were restored
  as "could not verify".
- Most cuts under C7 rest on finding no messaging API, which is weaker than a vendor saying there
  is none. A few products had no public help center to check.
- Some sites block automated reading. Where an archived copy was used, the reason says so.
- phpBB and Simple Machines Forum were cut from their source code, because their sites could not be
  read.

The full per-option decisions are in `results.csv`.

### Channel size (C17)

Every kept product and chat engine was checked; `channel-size.csv` has the limit and source for each.

The user set the size at 30,000 monthly active members on 2026-12-21, not every account ever created
(up to 150,000 in three years).

**Pass, with a known ceiling.** Compare the room to grow in round 2. Sendbird needs a written figure:

| Option | Limit for one channel |
|---|---|
| CometChat | 100,000 members; unread counts and receipts switch off above 300 |
| Lark, Feishu | 50,000 members |
| grommunio Chat | 50,000 active users for the whole server |
| Sendbird | "Tens of thousands", set by plan. No exact figure is published |

**Pass only because the limit can be raised by contract or setting.** Get a written figure before
relying on these: TalkJS ("10,000+"), Agora (5,000 by default), ConnectyCube ("250+"), Symphony and
MangoApps (1,000 by default).

**Not known:** no limit could be confirmed for 54 options, including social.plus, Circle, Whop,
MirrorFly, Ethora and Weavy. For most self-hosted software, a pass means no limit was found, not that anyone has shown it
working at F3's size.

## Notes for the next round

- **Large channels lose features by default.** Mattermost turns off `@channel` above 1,000 members and
  Rocket.Chat turns off all-message notifications above 100. Both are settings. Check this for
  every finalist, and ask for proof at F3's size.
- **Time limits:** Agora can recall a message for 7 days and ZEGOCLOUD for 24 hours, which weakens
  moderation. Ably keeps history for at most 365 days.
- **Separate test environments (C13)** were confirmed for only a few hosted vendors.
- **Same product, two ids:** compare each product once, for example `mattermost` and
  `mattermost-server`.
- **Hosted services closing while the open source version continues:** InstantDB, ElectricSQL and
  PartyKit, all kept as building blocks.
- **50 options are kept only as "could not verify".** Most need a vendor conversation or a login.
