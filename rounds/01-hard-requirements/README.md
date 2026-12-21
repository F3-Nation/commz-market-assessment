# Round 1: Hard requirements

Status: draft

Approved by: (name and date, filled in when the user approves)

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
The user agreed the "cut when" column on 2026-12-21. Checks
run in this order, and an option is cut at the first one it fails.

| Id | Criterion | An option is cut when |
|---|---|---|
| C1 | Still sold or actively maintained: a release or documented update in the last 12 months. | It has been shut down, archived or closed to new customers, or its last release, code change or dated update is more than 12 months before the date checked. |
| C7 | **Can sit behind F3's own app.** Offers a server API plus a client SDK or documented protocol usable from React Native (Expo) and the web, so F3 builds the screens. A product usable only through its own apps or an embedded web page fails. | Members can use it only through its own apps, web pages or an embedded page. Also cut if it is only a client app with no server or service of its own. |
| C9 | **F3's server controls membership and permissions.** Through a server API, F3 can create and archive channels, add and remove members, and decide who can read or post in each channel. This includes managing the members and settings of private channels without an admin having to join them. | Its server API cannot create channels, or cannot add and remove members. |
| C10 | **F3's server can post, edit and delete messages with custom data.** It can post as a bot or show a member's name on a post, and attach structured data (for example a workout id and post type) that the app can read and render, including as buttons. | Its server API cannot post, edit or delete messages, cannot show a member's name on a post, or cannot carry custom data. |
| C8 | **Uses F3's accounts.** Members sign in through F3's existing sign-in, for example by F3's server issuing the engine's tokens. No separate sign-up or engine-held passwords for members. | Every member must hold a separate account or password with the engine. |
| C15 | **Channels are not locked to one group.** With one account, a member can be in channels belonging to one org at any level (AO to Nation), several orgs, or no org. An engine that shuts each channel inside a single team or workspace fails, unless all of F3 can work inside one. | Channels exist only inside separate teams or workspaces, and F3 cannot fit in one of them. |
| C3 | Supports public and private group channels, threaded replies, one-to-one and group direct messages, emoji reactions, mentions, and photo uploads. | The documentation shows that any one of the listed features is missing and cannot be added using the engine's own message data. |
| C11 | **Push fits F3's pipeline.** Either the engine sends iOS, Android and web push that F3 can control per user, or it tells F3's server about new messages (webhook or event stream) so F3 sends push itself. Either way, a member can choose all messages, mentions including `@channel`, direct mentions only, or none. | It offers neither its own mobile push nor any way to tell F3's server about new messages. |
| C12 | **Moderation is possible.** F3 can delete any message, handle reported messages (including in private channels) and block a member from contacting another, through the API or built-in tools. Needed for 1.0; extras such as limiting who may use `@channel` can follow. | Messages cannot be deleted by F3, or there is no way to stop one member contacting another. |
| C13 | **Separate test and live environments.** F3 can run a staging setup fully isolated from production (separate instance, project or keys). | The vendor allows only one environment, and a second account or server is not possible. |
| C4 | Handles 30,000 monthly active members and 4,000 connected at once (planning figures from "Size of F3"). | A documented limit is below 30,000 monthly active members or 4,000 connected at once on every plan. |
| C5 | Can be contracted for or used by a US nonprofit, with English documentation. | It is not sold to or licensed for US organizations, or has no English documentation. |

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
3. **Then the remaining criteria** in the order above, for options that are still in.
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

Provisional: the first pass is done and the second-pass check is under way. Do not rely on these
results yet.

## Notes for the next round

None yet.
