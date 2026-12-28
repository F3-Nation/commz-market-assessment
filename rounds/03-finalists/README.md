# Round 3: a detailed look at the nine entries

Status: draft

Approved by: (name and date, filled in when the user approves)

## Goal

Narrow the nine entries left after round 2 to finalists that show F3 leadership each way of running chat (rule 12). With
F3 building its own, that is three or four finalists.

## Options entering this round

216 options. The full list is in `input.csv`.

- **Nine entries, 12 products (22 listings):** Stream Chat, CometChat, Sendbird Chat, TalkJS, Mattermost,
  Rocket.Chat, Zulip, Discourse, and Matrix (Synapse, Tuwunel, Continuwuity and Zendrite compared as one entry).
- **194 building blocks and app frameworks.** They stay in, unscored, because they only matter if F3 builds its own
  chat. That approach (`assessments/build-f3-native.md`) is always a finalist (rule 12).

## Cutoff criteria

Agreed by the user on 2026-12-22 ("Round 3 rules" in `criteria.md`), before any entry was assessed.
Rule 12 (one finalist of each kind) was added on 2026-12-28, after Zulip, Discourse and Matrix were written up. It cuts
nothing by itself.

| Id | Criterion | An option is cut when |
|---|---|---|
| C1 to C13, C15 to C21 | The hard requirements in `criteria.md`. | Evidence, including a vendor's written answer, shows that it fails one. Missing information or no reply is never a cut. |
| C14 | F3 owns its data. | Never, unless the user makes it a requirement after seeing the terms side by side. |
| W1 | The user's choice of finalists. | The user does not choose it as a finalist from the side-by-side comparison. |

Cost (W2), effort to run (W3) and room for sudden growth (W4) are compared. They never cut an option.

## Method

1. Each entry gets a write-up in `assessments/`, from `assessments/_template.md`.
2. Work is estimated the same way for every entry, from `work-guide.csv`. Unlike round 2, it includes the chat
   screens, connections to F3's systems and server setup. The days are planning estimates for comparing options,
   not a schedule.
3. The four Matrix servers are compared first and one is suggested to represent Matrix.
4. Facts that could cut an option or decide a finalist are checked at the source by a second reviewer.
5. An entry whose vendor has not answered two weeks after a follow-up is on hold. It cannot be a finalist until the
   answer arrives.
6. No app, phone alert or load test is part of this round. Each write-up says what is still unproven.

7. The finalists must include one of each kind (rule 12). One vendor can fill the first two.

| Kind | Entries that could fill it | Status |
|---|---|---|
| 1. Pure SaaS | Stream Chat, Sendbird Chat, CometChat, TalkJS | Waiting on vendors |
| 2. SaaS with a self-hosted option | CometChat, TalkJS, Mattermost, Rocket.Chat | Waiting on vendors |
| 3. Self-hosted open source | Matrix, Zulip | Both written |
| 4. Build our own | F3's own build | Written |

## Results summary

In progress.

| Entry | Write-up | Waiting on the vendor? |
|---|---|---|
| Zulip | [Written](../../assessments/zulip.md) | No |
| Discourse | [Written](../../assessments/discourse.md). Not a finalist. | No |
| Matrix (Synapse suggested) | [Written](../../assessments/matrix.md) | No |
| F3 builds its own | [Written](../../assessments/build-f3-native.md). Always a finalist. | No |
| Stream Chat | Not started | Yes |
| CometChat | Not started | Yes |
| Sendbird Chat | Not started | Yes |
| TalkJS | Not started | Yes |
| Mattermost | Not started | Yes |
| Rocket.Chat | Not started | Yes |

### Side by side so far

Work days and costs are planning estimates for comparing options. Nothing was installed or tested.

| Question | Matrix (Synapse) | Zulip | Discourse | F3 builds its own |
|---|---|---|---|---|
| Work before 1.0 (days) | 183, or 243 if the phone library fails | 273 | 282 | 510 to 810 |
| Of that, chat screens (days) | 120, or 180 | 180 | 180 | 180 |
| Hosting a year at 25,000 members | About $17,700, including a standby database | About $13,000, no standby | About $11,900, including a standby database | About $11,100, including a standby database |
| Upkeep | High | Medium | Medium to high | High |
| F3's server can set each member's alerts (P59) | Yes, from the code | Yes | Yes | Yes |
| F3 holds all its data (C14) | Yes | Yes | Yes | Yes |
| Evidence for 30,000 members in one channel | Not found. A test with 5,000 took half a second a message. | Not found. The project's own figure suggests about 15 seconds a message. | Not found | None. It does not exist yet. |
| Hard requirement in doubt | None proven | None proven; C10, C11, C12 and C17 are weak | None proven; the chat calls are not documented (C7), though the forum's are | None, if F3 builds it all |
| Biggest risk | The React Native library, and a maker that steers organizations to a paid version | Slow posts in a channel holding everyone, and phone alerts through an unofficial route | An internal chat API that can change without notice | The most work, and it relies on a few volunteers staying |

The hosting figures come from different cloud price lists and server choices, so small differences mean little.

### Message search

Checked on 2026-12-28 from documentation and source code, for C18 and C21 (search covers more than one channel, added that day). Every
entry meets both. Nothing was tested. F3 expects 10,000 to 20,000 messages a day, so
about 4 to 7 million a year, or 18 to 36 million after five years with nothing deleted.

| Entry | Searches several channels at once? | Separate search server at F3's size? |
|---|---|---|
| Matrix (Synapse) | Yes, the rooms a member is in | No. It uses [its database's own search](https://github.com/element-hq/synapse/blob/HEAD/synapse/storage/databases/main/search.py). |
| Zulip | Yes | No. It uses [its database's own search](https://zulip.readthedocs.io/en/latest/subsystems/full-text-search.html). |
| Discourse | Yes, every channel a member can see | Not checked |
| F3 builds its own | Yes, if F3 builds it that way | Not at the start |
| Mattermost | [Yes, one team or all teams](https://raw.githubusercontent.com/mattermost/mattermost/HEAD/api/v4/source/posts.yaml) | **Probably yes.** It [recommends Elasticsearch or OpenSearch](https://docs.mattermost.com/administration-guide/scale/enterprise-search.html) above 2.5 million posts. F3 would pass that in about 4 to 8 months. |
| Rocket.Chat | Yes, with a setting that is [off by default and in beta](https://docs.rocket.chat/docs/configure-message-search). It covers every room the member is in. | None offered. It uses its database's own search. |
| Stream Chat | [Yes, up to 500 channels a search](https://getstream.io/chat/docs/react/search/) | No, the vendor runs it |
| Sendbird Chat | [Yes, up to 100 channels a search](https://docs.sendbird.com/docs/chat/platform-api/v3/message/message-search/search-messages) | No, the vendor runs it |
| CometChat | Yes, but on the Advanced plan only [the newest messages](https://www.cometchat.com/pricing), about two months at F3's size | No, the vendor runs it |
| TalkJS | [Yes, on the Growth plan or higher](https://talkjs.com/docs/features/conversations/search.md) | No, the vendor runs it |

- **Mattermost's write-up must include a search server** in its cost and upkeep.
- **Rocket.Chat's wide search has limits.** Its [settings](https://github.com/RocketChat/Rocket.Chat/blob/HEAD/apps/meteor/server/lib/search/provider/DefaultProvider.ts) warn that it could slow the server. Its documented web call
  still [searches one room at a time](https://developer.rocket.chat/apidocs/search-message.md), so F3's app would have to use an older kind of call. Its write-up must settle whether
  that is supported.
- **Search speed is unproven for every option F3 would run.** Mattermost says its database search slows at about 2 to 2.5 million
  posts. No published figures were found for Zulip, Matrix or Rocket.Chat at 18 million or more. The tests after leadership chooses
  should load about five years of made-up messages and time typical searches.

### Decisions so far

**Discourse will not be a finalist** (user, 2026-12-22). The reason is fit and work, not a failed hard requirement: it needs
the most work of the three, and no evidence was found of its chat being used near F3's size. Its chat API is not
documented. Its forum API [is](https://docs.discourse.org/), but a forum is a poor match for quick chat and for about 5,900 AOs. See
"The forum route" in its write-up. The cut takes effect when the user approves the round.

### Facts checked a second time (2026-12-22)

- **Zulip:** one second of send time for every 2,000 active members; alert settings change only for the member making the
  call; F3's server can fetch a member's key; the move to a foundation and the leadership change.
- **Matrix:** the open Android crash report and the lack of official React Native support; "not for use in production
  environments" on Element's pricing page; the 5,000-member timing.
- **Discourse:** no chat calls in the published API; the staff statements above; "not designed to handle thousands of
  categories"; the alert settings call.

### Facts checked a second time (2026-12-28)

- **F3 builds its own:** F3's code has no chat, live updates or phone alerts today; the Pusher, Ably, Expo, Google and Redis
  figures; the state of the two open source screen kits. A second reviewer also sized the features separately, which raised our
  estimate from 462 to 510 days.

## Notes for the next round

To be written.
