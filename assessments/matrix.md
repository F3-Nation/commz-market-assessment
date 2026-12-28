# Matrix: detailed look

Round 3 write-up. Checked on 2026-12-22. Work days are planning estimates for comparing options, not a schedule.

Matrix is an open standard for chat, not one product. Several free servers speak it. This entry first compares four of
them (Synapse, Tuwunel, Continuwuity and Zendrite), then fills in the rest for the one suggested: **Synapse**.

## At a glance

| Question | Answer |
|---|---|
| What it is | Synapse, the original Matrix chat server, written mostly by a company called Element. F3 would build all the screens. |
| Who runs the servers | F3's volunteers. |
| Work for F3 before 1.0 | About 183 days. About 243 if the React Native library does not hold up. |
| Yearly cost at 25,000 members | About $17,700 in the first year (hosting estimate; no licence fee). Element's paid version: quote needed. |
| Upkeep | High. Several programs, a database, and an update about every two weeks. |
| Does F3 own the data (C14)? | Yes. F3 holds all of it. |
| Proven at F3's size? | Partly. Matrix servers with far more members exist. One room with 30,000 members who all belong to one server was not found. |
| Room for sudden growth (W4) | Can add server processes, but the free version must restart to pick them up. One room cannot be split across the processes that save messages. |
| Biggest strength | Nearly every launch feature is there, including alerts F3's server can set for each member and channel. |
| Biggest risk | Two together: no officially supported React Native library, and a maker that says its free server is "not for use in production environments". |

## Which Matrix server

| | Synapse | Tuwunel | Continuwuity | Zendrite |
|---|---|---|---|---|
| Size evidence | **Best of the four.** Runs matrix.org, with [234,000 daily active users](https://matrix.org/foundation/reports/2025%20Public%20Annual%20Report.pdf). See "Size and growth". | [Says](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/README.md) it is deployed for Swiss citizens; no user count found. One [independent test](https://doi.org/10.5753/sbrc.2026.19722), with [200 users at once](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/docs/funding.md). | None found. | Its own [failover test](https://docs.zendrite.xyz/development/ha-qualification-report/) used 100 users and rooms of three. |
| Adding capacity | [Extra processes on extra machines](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/workers.md), sharing one database | One program on one machine. Its docs say it [does not support](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/docs/deploying/kubernetes.md) spreading over several. Clustering is a [future plan seeking sponsors](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/docs/funding.md). | One program. No way to spread found. | [One active server](https://docs.zendrite.xyz/administration/high-availability/), with optional standbys marked experimental |
| Admin API | [Full](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/admin_api/user_admin_api.md) | [69 of 100](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/docs/development/compliance/synapse-admin.md) of Synapse's admin calls | [Two room calls](https://forgejo.ellis.link/continuwuation/continuwuity/raw/branch/main/src/api/router.rs); the rest are [chat commands](https://continuwuity.org/reference/admin) | [Small](https://docs.zendrite.xyz/administration/adminapi/) |
| Blocking and reporting | Server hides blocked people. Reports go into a [queue F3 can read](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/admin_api/event_reports.md). | Server hides blocked people. Reports arrive as [chat messages in an admin room](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/src/api/client/report/report_event.rs). | Same as Tuwunel (round 2 finding) | Blocking works; [room and user reports](https://docs.zendrite.xyz/administration/adminapi/) can be read by API |
| Upkeep | High: several processes, PostgreSQL, Redis, push relay | Medium: one program with a built-in database, push relay | Medium, same shape | Medium: one program, PostgreSQL, push relay |
| Cost a year at 25,000 (hosting estimate) | About $17,700 | About $7,000 on one large machine with no standby | Same shape as Tuwunel | Between the two; not priced |
| Who maintains it | [Element](https://raw.githubusercontent.com/element-hq/synapse/HEAD/README.rst), a company. At least seven people made the last 100 changes. | Mainly one person: [99 of the last 100 changes](https://api.github.com/repos/matrix-construct/tuwunel/commits?since=2026-09-22T00:00:00Z&per_page=100). Partly [funded by the Swiss government](https://matrix.org/blog/2025/11/07/this-week-in-matrix-2025-11-07/). | [Volunteers](https://forgejo.ellis.link/continuwuation/continuwuity/raw/branch/main/README.md) and donations | [One person](https://codefloe.com/api/v1/repos/pat-s/zendrite/commits?limit=50) |
| Licence | [AGPL-3.0](https://raw.githubusercontent.com/element-hq/synapse/HEAD/README.rst), or a paid one from Element | Apache-2.0 | Apache-2.0 | [AGPL-3.0](https://codefloe.com/pat-s/zendrite/raw/branch/main/README.md), or a paid one from Element |
| Security record | [28 published notices](https://github.com/element-hq/synapse/security/advisories). Five critical ones on 17 December 2026, about links to other servers. | [No published notices](https://github.com/matrix-construct/tuwunel/security/advisories), but its release notes describe severe fixes in December 2025 and January 2026 | [Three published notices](https://github.com/continuwuity/continuwuity/security/advisories), and many security releases in 2026 | Not checked in detail |
| Age | [Over ten years](https://element.io/blog/synapse-pro-slashes-costs-for-running-nation-scale-matrix-deployments) | Since [2025](https://github.com/matrix-construct/tuwunel); continues an older project | Since 2025; continues the same older project | Copied from Dendrite in [February 2026](https://codefloe.com/pat-s/zendrite/raw/branch/main/README.md) |

**Suggestion: Synapse should represent Matrix.** It is the only one of the four that can spread its work over several
machines. It has by far the most evidence at size. It has a full admin API and a company behind it.

It is not a clear win. It costs more, is harder to run, and its maker steers professional users to a paid version.

**What would change this:**

- **To Tuwunel:** a named operator showing it running at F3's size, or a finished way to run it on more than one machine.
  F3 might also prefer it if simple upkeep matters more than proof. An open report says it can
  [hang on start after a crash](https://github.com/matrix-construct/tuwunel/issues/653), which should be settled first.
- **To Synapse Pro (paid):** a quote F3 can afford. It removes the main size limits and adds support.
- **Away from Matrix:** a trial in which the React Native library fails on F3's version of Expo.

Continuwuity and Zendrite are not suggested. Neither shows evidence near F3's size, and each leans on a few people.
Zendrite's own [FAQ](https://docs.zendrite.xyz/faq/) recommends it to a "confident power user".

### Is free Synapse discouraged for production?

Yes, by Element's sales pages, though the licence and the software do not stop it.

- Element's [pricing page](https://element.io/pricing) says the community edition is "not for use in production
  environments". It lists the free bundle for 1 to 100 users.
- The free bundle's [own FAQ](https://raw.githubusercontent.com/element-hq/ess-helm/HEAD/README.md) is softer. There is no user
  limit, but it is tuned for about 100 users and F3 "might have to accept degraded performance" beyond that.
- Element's [engineering post](https://element.io/blog/scaling-to-millions-of-users-requires-synapse-pro/) says the design is fine
  for a "reasonably large" server, giving about 50,000 people connected at once as its example. The limits it describes are
  for traffic about three times higher.
- F3 would install Synapse itself with extra processes, not the free bundle. The
  [scaling guide](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/workers.md) covers this, but Element gives no support without a subscription.

## What F3 would have to build

| Part | Choice | Days | Why (link) |
|---|---|---|---|
| Missing 1.0 features | 3 small | 9 | Invite links (P45, 3), reading without joining (P47, 3) and notification defaults (P59, 3). See the feature table. |
| Chat screens | library | 120 | No ready-made screens. A [community library](https://raw.githubusercontent.com/unomed-dev/react-native-matrix-sdk/HEAD/README.md) covers iOS and Android. **Low confidence:** see below. |
| Sign-in | easy | 3 | Accepts [F3's own OAuth or OIDC sign-in](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/openid.md) or [signed tokens](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/jwt.md) from F3's server. |
| Channel membership | easy | 3 | F3's server can create rooms and [add members](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/admin_api/room_membership.md). Its service account must be in each room; no human admin has to be. |
| Posts from F3's systems | easy | 3 | An ["application service"](https://spec.matrix.org/latest/application-service-api/) can post and edit under a member's name, with F3's own data attached. |
| Phone alerts | medium | 15 | F3 runs [Sygnal](https://raw.githubusercontent.com/element-hq/sygnal/HEAD/README.md), a small relay that passes alerts to Apple and Google using F3's keys. |
| Server setup | high | 30 | Synapse with extra processes, PostgreSQL, Redis, photo storage and Sygnal, for staging and production. |
| **Total** | | **183** | 243 if the screens need the "api" choice (180 days) instead. |

Nothing is counted twice. P59's three days are only the logic that picks each member's channels. The relay is under phone
alerts. Buttons in posts (P20) are part of the posts and screens rows.

**Tuwunel instead:** setup would be "medium" (15 days), for a total of 168.

### Does it truly work in React Native with Expo?

Partly. This is the weakest point of the Matrix entry.

**Official web library (matrix-js-sdk).** It is active and meant for browsers and Node.js.

- React Native is not supported. In January 2025 a maintainer [wrote](https://github.com/matrix-org/matrix-js-sdk/issues/657)
  that most of it could probably be made to work with extra code. They also said there are no tests for it, the team does not
  use React Native, and a fix is "unlikely to stay fixed for long".
- One developer did [run it on Expo 55](https://github.com/matrix-org/matrix-js-sdk/issues/5309) in April 2026. Sending
  messages broke after an update until they added a workaround.

**Community library for iOS and Android (`@unomed/react-native-matrix-sdk`).** It wraps the official
Matrix library written in Rust.

- Two people wrote [nearly all of it](https://api.github.com/repos/unomed-dev/react-native-matrix-sdk/commits?per_page=100).
  The [latest release](https://github.com/unomed-dev/react-native-matrix-sdk/releases) is 0.10.2, from 30 September 2026.
- Release 0.10.1 [could not make any network request](https://github.com/unomed-dev/react-native-matrix-sdk/issues/61). It was
  fixed two days later.
- It is [built against React Native 0.76](https://raw.githubusercontent.com/unomed-dev/react-native-matrix-sdk/HEAD/package.json).
  The current Expo uses [0.88](https://docs.expo.dev/versions/latest/). A report of
  [Android crashes on 0.80 and later](https://github.com/unomed-dev/react-native-matrix-sdk/issues/47) is still open, though other
  users [report](https://github.com/unomed-dev/react-native-matrix-sdk/issues/55) running it on 0.81 with Expo 54.
- It has almost no documentation. It needs a custom Expo build, because it includes native code.
- It has no finished web version, so F3 would need matrix-js-sdk for the web. That means **two libraries to learn**.

**Live updates and background.** Matrix clients ask the server for news and wait for the answer, so no websocket is needed.
When the phone puts the app to sleep, alerts come through Apple and Google by way of Sygnal.

## Default notifications set by F3 (P59)

**Yes. F3's server can turn alerts on for channel A and off for channel B, for one member, and change it later.**

Each member has a list of alert rules on the server ("push rules"). F3's server would make these standard calls:

| Step | Call |
|---|---|
| Quiet by default | `PUT /_matrix/client/v3/pushrules/global/underride/.m.rule.message/enabled` with `{"enabled": false}` |
| Alerts on for channel A | `PUT /_matrix/client/v3/pushrules/global/room/{roomA}` with `{"actions": ["notify"]}` |
| Alerts off for channel A later | `DELETE` on the same address |

Channel B needs no call, because everything starts quiet. Mentions and one-to-one messages have
[separate built-in rules](https://raw.githubusercontent.com/element-hq/synapse/HEAD/rust/src/push/base_rules.rs) that stay on. The room-wide mention (`@channel`) also stays on unless F3
turns it off. Group direct messages of three or more look like ordinary rooms, so F3 must switch alerts on for each one.

**Whose credentials?** The calls act on the member who makes them. Synapse has
[no admin call](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/push_rule.py) that takes another member's name. F3's server has two ways to act as the member:

1. **Application service (recommended).** This is a trusted program registered in the server's settings, with its own secret
   token. F3 adds `?user_id=@member:server` to each call. Synapse
   [checks](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/api/auth/base.py) that the member already exists and falls inside the pattern F3 registered.
2. **Admin login token.** A server admin account asks for a [token for that member](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/admin_api/user_admin_api.md) and uses
   it. This is switched off when Matrix's separate sign-in service (MAS) is in use, which has its own version.

**Tuwunel:** both ways exist there too ([application service](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/src/api/router/auth/appservice.rs),
[admin login](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/src/api/admin/users/login_as.rs)).

This comes from reading the source code. It has not been tried.

## Cost

No licence fee. Hosting is an **estimate** from Google Cloud's published Iowa prices, checked 2026-12-22 (F3 already uses Google
Cloud). No published sizing for F3's case was found, so the server set is a judgement. It is close to a
[Hetzner guide](https://www.hetzner.com/blog/self-hosted-matrix-messaging-with-synapse/) that suggests 16 to 32 cores and 64 to 128 GB of
memory for thousands of active users.

| Cost | Pilot (500 monthly active members) | Today (25,000) | Planning figure (30,000) | Source and date |
|---|---|---|---|---|
| One-time: purchase, licence or setup fee | $0 | $0 | $0 | [AGPL licence](https://raw.githubusercontent.com/element-hq/synapse/HEAD/README.rst), 2026-12-22 |
| Yearly: licence or subscription | $0 | $0 | $0 | Same. Synapse Pro: [quote needed](https://element.io/pricing) (priced per seat per month) |
| Yearly: hosting, storage and bandwidth | $1,700 | $17,000 | $17,200 | Estimate; arithmetic below |
| Yearly: add-ons needed (staging) | $700 | $700 | $700 | Estimate; Sygnal is free and runs on the same machines |
| Nonprofit discount, if any (already applied above?) | None found | None found | None found | Element lists none. Google's nonprofit offers were not checked. |
| **First-year total** | **$2,400** | **$17,700** | **$17,900** | Estimate |
| **Three-year total** | **$7,300** | **$54,400** | **$55,200** | Estimate; stored photos grow each year |

**Arithmetic for 25,000 members** (8,760 hours a year):

| Item | Sum | A year |
|---|---|---|
| Two servers for Synapse, 8 cores and 32 GB each | 2 × [$0.26805](https://cloud.google.com/products/compute/pricing/general-purpose) an hour | $4,696 |
| Database with a standby copy, 8 cores and 32 GB | (8 × [$0.0826](https://cloud.google.com/sql/pricing) + 32 × $0.014) an hour | $9,713 |
| Database disk (200 GB) and backups (400 GB) | $0.000465753 and $0.000109589 per GB an hour | $1,200 |
| Server disks, 200 GB | [$0.000136986](https://cloud.google.com/compute/disks-image-pricing) per GB an hour | $240 |
| Load balancer | [$0.025](https://cloud.google.com/load-balancing/pricing) an hour | $219 |
| Photo storage, year 1 | average 802 GB at [$0.02](https://cloud.google.com/storage/pricing) per GB a month | $192 |
| Data sent to phones | 6,400 GB at [$0.12](https://cloud.google.com/vpc/network-pricing) per GB | $770 |
| Staging, one small server with everything on it | $0.06701 an hour plus 100 GB disk | $707 |
| **Total** | | **$17,737** |

- Photo guess: 1,500 photos a day at 3 MB, each seen 40 times as a 0.3 MB preview. The 30,000 column multiplies this by 1.2.
- Pilot: one 4-core, 16 GB server ($1,174), disk and backups ($300), load balancer ($219), staging ($707) and about $20 for photos.
- Without a standby database, the bill falls by about $5,000 a year. A one-year commitment on servers and database would save
  about $3,700.
- **What drives the price:** how many people are connected at once and how large the busiest rooms are. The number of accounts
  matters little. There is no contract and no overage charge.

## Effort to run

All figures in the first three rows are estimates.

| Work | Estimate | Basis |
|---|---|---|
| Initial setup, staging and production (hours) | About 240 | The 30 days in the work table, at 8 hours |
| Routine upkeep: updates, backups, monitoring (hours a month) | 10 to 20 | A [new version about every two weeks](https://github.com/element-hq/synapse/releases), plus urgent security updates |
| Major upgrades (hours each, how often) | 8 to 16, about once a year | PostgreSQL upgrades and changes in the [upgrade notes](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/upgrade.md) |
| Who responds if it fails at 5:30 AM (F3 or the vendor) | F3 | Element gives [no support without a subscription](https://raw.githubusercontent.com/element-hq/synapse/HEAD/README.rst) |
| Skills needed (for example Kubernetes, PostgreSQL, Elixir) | Linux or containers, PostgreSQL tuning, web traffic routing, Matrix itself | [Scaling guide](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/workers.md) |
| Servers or services F3 must run | Synapse main process and extra processes, PostgreSQL, Redis, Sygnal, photo storage, load balancer | Same |

Synapse is not a fit for Cloud Run as F3 uses it, because its processes stay on and hold data in memory.

**Two settings F3 should choose on day one:**

- **Turn off links to other servers ("federation").** Set
  [`federation_domain_whitelist: []`](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/usage/configuration/config_documentation.md), which the manual names as the way to disable it. All five critical holes of December 2026
  came from other servers. The one read in detail does [not affect servers that do not federate](https://api.github.com/repos/element-hq/synapse/security-advisories/GHSA-x5rg-w87j-96q7).
- **Leave encryption between phones off.** It is [off by default](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/usage/configuration/config_documentation.md), and F3 needs it off so the server can search and moderate. An
  app could still switch it on for a room, so F3's app must not, and rooms should reserve that permission for F3. Tuwunel can
  [forbid it outright](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/tuwunel-example.toml).

With both set, F3's server can read, search and moderate every room, including private ones and direct messages. Members should
be told this plainly.

## Data ownership

- **(a) Ownership in the terms:** met. F3 runs the server, so no vendor has a claim on the content.
- **(b) Full export at any time:** met. F3 has the whole database and all files.
- **(c) Vendor deletes its copy:** does not apply. No vendor holds one.
- **(d) No advertising or AI training use:** met. [Usage statistics](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/usage/administration/monitoring/reporting_homeserver_usage_statistics.md)
  sent to the makers are a choice, and hold counts, not messages.

Alerts still pass through Apple and Google. Sygnal can send [only a message number](https://raw.githubusercontent.com/matrix-org/sygnal/HEAD/docs/applications.md)
instead of the text.

## Support and staying power

- **Who is behind it:** Element, a company formed by the people who created Matrix. It says it has written
  [more than 90% of Synapse](https://element.io/blog/scaling-to-millions-of-users-requires-synapse-pro/).
- **Funding:** paid versions, mostly sold to governments and health bodies.
- **Activity:** very active. Version [1.167.1](https://github.com/element-hq/synapse/releases) came out on 17 December 2026.
- **Direction:** new features for very large servers go [only into the paid version](https://element.io/blog/scaling-to-millions-of-users-requires-synapse-pro/).
  General fixes and security work stay in the free one.
- **Licence duties (AGPL):** if F3 changes Synapse and lets members use the changed version over a network, it must offer them the
  source of those changes. Running it unchanged, or calling it from F3's app, is generally not seen as triggering this. Sygnal
  has the same licence. A lawyer should confirm.
- **Security:** well reported, but busy: [17 notices](https://github.com/element-hq/synapse/security/advisories) on two days in 2026 alone.
  Turning off links to other servers removes much of that risk, not all.
- **If Element stopped:** F3 could keep running its copy. Because Matrix is a standard, other servers exist. Moving is not easy:
  Tuwunel [cannot yet import](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/README.md) from Synapse.

## Size and growth

F3 needs 30,000 members in **one** room with 4,000 connected. Total accounts on a server is a different and easier measure.

### Whole servers

| Who | Size | In one room? | Notes |
|---|---|---|---|
| [matrix.org](https://matrix.org/foundation/reports/2025%20Public%20Annual%20Report.pdf) | 234,000 daily active users | Not stated | Runs on Synapse, with [some paid Synapse Pro parts](https://element.io/blog/scaling-to-millions-of-users-requires-synapse-pro/). An Element engineer put it at [about 170 processes](https://ftp.fau.de/fosdem/2025/k4201/fosdem-2025-5773-state-of-synapse-where-we-re-at-matrix-2-0-and-the-future.vtt) in early 2025. |
| [FOSDEM 2021](https://matrix.org/blog/2021/02/15/how-we-hosted-fosdem-2021-on-matrix), a conference | Almost 30,000 local users, mostly read-only guests; 8,060 joined rooms | No. About 1,000 rooms. | Free Synapse with 23 extra processes. Good evidence for the server as a whole. One overload caused trouble on the first morning. |
| [German armed forces](https://element.io/case-studies/bundeswehr) | More than 100,000 active users | Not stated | Vendor's figure. The page does not name the server software. |
| [French Tchap](https://acteurspublics.fr/articles/la-messagerie-de-letat-tchap-a-franchi-les-500-000-utilisateurs-actifs-mensuels/) | 500,000 monthly active users (December 2026) | Not stated | Built on Matrix. How many servers share the load was not confirmed. |
| [German health insurers](https://element.io/blog/large-scale-multi-tenancy-hosting-for-ti-messenger-and-beyond/) | Available to 74 million insured people | Not stated | People who **may** use it, not users. Element presents its paid version for this. |
| Swiss government (Tuwunel) | Not found | Not found | Only the [project's own statement](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/README.md). |
| Mozilla | Not found | See below | |

### One room

| Room | Members | What it shows |
|---|---|---|
| [Matrix Community](https://matrix-client.matrix.org/_matrix/client/v1/room_summary/%23community:matrix.org) | 37,912 | The largest found, but it is a "space": a folder of rooms, not a chat. Members come from many servers. |
| [Language Exchange](https://matrix-client.matrix.org/_matrix/client/v1/room_summary/%23rfe-languages:matrix.org) | 16,703 | The largest chat room in that listing. It is linked to a Discord server, so many members may not be Matrix users. |
| [Largest on Mozilla's server list](https://mozilla.modular.im/_matrix/client/v3/publicRooms?limit=20) | 9,206 | Members come from many servers. |
| [BlackArch room](https://github.com/matrix-org/synapse/issues/14119) | "more than 30k" (2022) | Reported by an operator whose server struggled after joining it. The trouble came from links to other servers. |
| [Element test](https://ftp.fau.de/fosdem/2025/k4201/fosdem-2025-5773-state-of-synapse-where-we-re-at-matrix-2-0-and-the-future.vtt) | 5,000 local users | **The closest match to F3's case.** Sending one message took 3 seconds, later cut to half a second, on an old laptop. |

- **Documented:** how to add processes. No official member limit or sizing table was found.
- **Reported by others:** the figures above.
- **Not found:** any published test of one room with 30,000 members on one server, or of 4,000 connected in one room.

### Reading this for F3

The five-thousand-member test matters most. When a message is sent, Synapse works out who should be alerted
[among all local members of the room](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/push/bulk_push_rule_evaluator.py). If that grew in a straight line, half a second at 5,000 would be about
3 seconds at 30,000. That is our estimate, on old hardware. It would be fine for announcements and poor for a busy chat. F3's
region and AO channels are far smaller.

F3's overall traffic is modest. Its high plan is 40,000 messages and reactions a day. If all fell within two hours, that would be about
6 a second. Element describes [40 events a second](https://element.io/blog/scaling-to-millions-of-users-requires-synapse-pro/) as fine for the free version.
Typing notices and read marks would add to F3's figure.

### Sudden growth (W4): 60,000 members, 8,000 connected

- **How to add capacity:** start more processes, add a machine, or move to a larger database.
- **Downtime:** yes, short. Element says the free version [must restart to pick up new processes](https://element.io/blog/scaling-to-millions-of-users-requires-synapse-pro/).
  Resizing the database also interrupts service. The paid version adds processes without a restart.
- **What breaks first:** probably the largest room. Only [one process at a time can save messages for a room](https://matrix.org/blog/2020/11/03/how-we-fixed-synapse-s-scalability/),
  so more machines do not help it. After that, the shared database.
- **Cost:** about $33,000 to $35,000 a year if servers and database both double (estimate).
- **Tuwunel:** the only step is a larger machine, with a stop to move.

## Proven and unproven

**Proven, from documents, code or named operators**

- The free server has handled tens of thousands of users at a public event.
- Nearly every launch feature exists in the server.
- F3's server can act for any member, including setting alerts for each channel (read in the code, not tried).
- Links to other servers can be turned off, and encryption can be left off.

**Unproven**

- One room with 30,000 members on one server, with 4,000 connected (C4 and C17).
- The React Native library on a current version of Expo.
- F3 volunteers running a multi-part server at 5:30 AM.
- The server size used in the cost estimate.
- Search speed after several years of messages (18 to 36 million after five years). It needs no separate search server.

No proof was found that Matrix **fails** a hard requirement.

## Open questions

1. Does the community library run on the Expo version Convergence uses, on real iPhones and Android phones?
2. What would Synapse Pro cost for 25,000 to 30,000 members at a nonprofit? (Quote needed; would need the user's approval to ask.)
3. How long does one message take to send in a room of 30,000 members on one server?
4. How would the rule "a newcomer may post only in one preblast thread" work? Matrix permissions cover a whole room. Synapse allows
   add-on code that can refuse a message, but one such hook is marked
   ["very experimental"](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/modules/third_party_rules_callbacks.md). F3's app could enforce it, which is weaker.
5. If quiet channels send no alerts, does the server still give F3's app the unread counts it needs? Not checked.
6. How many people use Tuwunel in Switzerland, and in which service?

## Corrections to round 2

- **Tuwunel's admin tools** are no longer "mostly chat commands". It now serves
  [69 of 100 Synapse admin calls](https://raw.githubusercontent.com/matrix-construct/tuwunel/HEAD/docs/development/compliance/synapse-admin.md). Reading reports by API is still missing.
- **Zendrite's documentation** could be opened this time. It confirms one active server at a time and reports readable by API.
- **P51 (libraries)** stays at E by the guide's definition, but the note was too kind. The official library's makers do not support
  React Native.
- **Sygnal** has [moved](https://github.com/element-hq/sygnal) from the Matrix Foundation to Element. The licence changed from Apache-2.0 to AGPL-3.0.
- **Synapse hosting** was $8,000 to $18,000 a year. With named servers and a standby database it is near the top: about $17,700.
- **P41 (member search)** needs a setting changed to find people who share no room.

No feature level changed.

## Feature table

Levels: E = the engine provides it; B = building blocks, F3 finishes it; F = F3 builds it. Scored for Synapse. The other three
servers had the same levels in round 2; the differences are in "Which Matrix server".

| Id | Feature | Level | Effort | Note | Evidence |
|---|---|---|---|---|---|
| P1 | Group channels or rooms | E |  | Every channel is a Matrix "room". The server keeps its history. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P2 | Threaded replies | E |  | Replies are grouped on the server, with a thread list per room. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/relations.py) |
| P3 | One-to-one direct messages | E |  | A direct chat is an ordinary private room flagged as direct in account data. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P4 | Group direct messages | E |  | A private room with three or more people. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P5 | Emoji reactions | E |  | Each reaction is stored as an event with its sender; the app adds up the counts. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/relations.py) |
| P7 | Mention a person | E |  | The server matches mentions against each member's alert rules. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/push_rule.py) |
| P8 | Alert everyone (`@channel`, `@here`), with admin control over who may | E |  | The @room alert is limited by the room permission "notifications.room". | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/push_rule.py) |
| P12 | Edit and delete your own messages | E |  | An edit is a new event that replaces the old one; the app shows the latest version. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P13 | Basic rich text: bold, italic, underline, links, emoji | E |  | Stored as a limited set of HTML next to plain text. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P18 | Full-text search of message history (hard requirement C18) | E |  | Encrypted rooms are not searchable, so F3 would leave encryption off. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/usage/configuration/config_documentation.md) |
| P20 | Posts from F3's systems with buttons (preblasts, backblasts, lineups) | E |  | Posts can carry F3's own data. F3's app draws the buttons, which call F3's own API. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P29 | Share photos | E |  | The server stores uploads and makes smaller previews. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/media.py) |
| P35 | Roles and co-admins | E |  | Roles are numeric power levels set per room; F3 maps its own roles to them. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P36 | Approve and remove members | E |  | Join requests use "knock"; the admin API lists a member's rooms or deactivates them, which removes them everywhere. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/admin_api/user_admin_api.md) |
| P38 | Admins edit or delete anyone's post | E |  | Admins can delete any message, or all of one member's; editing works only when F3 acts as the author. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/admin_api/user_admin_api.md) |
| P39 | Report content | E |  | Reports go into a queue F3 can read through the admin API. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/admin_api/event_reports.md) |
| P40 | Block or hide a person | E |  | Hides the blocked person's messages from the blocker in shared rooms too. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/handlers/sync.py) |
| P41 | Member directory and profiles | E |  | Works. Set `search_all_users` to true so members can find people they share no room with. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/usage/configuration/config_documentation.md) |
| P45 | Join by invite link | B | S | The engine has direct invites and public room links, but no invite codes; F3 makes the codes and adds the member. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P46 | Public, private and invite-only groups | E |  | Join rules cover public, invite-only and ask-to-join rooms. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P51 | Web and desktop as well as mobile | E |  | Documented standard, which meets the guide's definition. **But support in React Native is weak:** see "Chat screens". | [source](https://raw.githubusercontent.com/unomed-dev/react-native-matrix-sdk/HEAD/README.md) |
| P54 | Channels for an Area, Territory, Sector or the Nation | E |  | Rooms belong to no workspace, so any mix of members works. A room of 30,000 is unproven. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P55 | App-wide notification choice: all messages, mentions including `@channel`, direct mentions only, or none | E |  | All four choices can be set with each member's alert rules on the server. F3 runs the small push relay. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/push_rule.py) |
| P37 | Control who can post in a channel | E |  | Set the power level needed to post. It applies to the whole room, not to one thread. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P47 | Visitors can see some content before joining | B | S | Works for signed-in non-members when a room is world-readable; F3's server would fetch it for anonymous visitors. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/api/auth/base.py) |
| P48 | Belong to and follow several groups | E |  | Rooms do not belong to a region, so one account can be in any of them. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P49 | Message history kept with no time limit | E |  | Kept forever by default; deletion happens only if F3 turns on a retention policy. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/docs/message_retention_policies.md) |
| P11 | Pinned posts | E |  | Stored in the room. F3's app shows them. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P32 | Short video clips | E |  | Stored and served as uploaded; no transcoding, so the app should send playable formats. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/media.py) |
| P53 | More rich text: bulleted and numbered lists, block quotes | E |  | Lists and block quotes are in the standard's allowed HTML. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P56 | Animated GIFs play in the conversation | E |  | Uploaded GIFs are stored as images; a GIF search service would be F3's to add. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/media.py) |
| P6 | Custom emoji per region | E |  | Room image packs are in the current standard. F3's screens would have to show them. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P10 | See who has and hasn't read a post | E |  | Read receipts per member; untested in very large rooms. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/receipts.py) |
| P15 | Link to or forward a message | E |  | Any message can be fetched by its id for links; forwarding is the app re-sending the content. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P19 | Notification settings per channel, chosen by the member | E |  | Same calls as P59, made by the member's own app. | [source](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/push_rule.py) |
| P24 | Polls and votes | B | M | No polls in the Matrix standard; F3 would use custom events and count votes itself. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P58 | Interest channels tied to no org, and channels shared by several regions | E |  | Rooms need no parent group. | [source](https://spec.matrix.org/latest/client-server-api/) |
| P59 | Default notifications set by F3 for each member: direct messages, direct mentions, and only the AOs they attend often | B | S | F3's server sets it for each member with standard calls. F3 writes the logic that picks the channels. | [push rule code](https://raw.githubusercontent.com/element-hq/synapse/HEAD/synapse/rest/client/push_rule.py) |
