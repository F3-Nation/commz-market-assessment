# Round 3: a detailed look at the nine entries

Status: draft

Approved by: (name and date, filled in when the user approves)

## Goal

Narrow the nine entries left after round 2 to two or three finalists for F3 leadership.

## Options entering this round

216 options. The full list is in `input.csv`.

- **Nine entries, 12 products (22 listings):** Stream Chat, CometChat, Sendbird Chat, TalkJS, Mattermost,
  Rocket.Chat, Zulip, Discourse, and Matrix (Synapse, Tuwunel, Continuwuity and Zendrite compared as one entry).
- **194 building blocks and app frameworks.** They stay in, unscored, because they only matter if F3 builds its own
  chat. That approach (`assessments/build-f3-native.md`) is the comparison point.

## Cutoff criteria

Agreed by the user on 2026-12-22 ("Round 3 rules" in `criteria.md`), before any entry was assessed.

| Id | Criterion | An option is cut when |
|---|---|---|
| C1 to C13, C15 to C20 | The hard requirements in `criteria.md`. | Evidence, including a vendor's written answer, shows that it fails one. Missing information or no reply is never a cut. |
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

## Results summary

In progress.

| Entry | Write-up | Waiting on the vendor? |
|---|---|---|
| Zulip | [Written](../../assessments/zulip.md) | No |
| Discourse | [Written](../../assessments/discourse.md) | No |
| Matrix (Synapse suggested) | [Written](../../assessments/matrix.md) | No |
| Stream Chat | Not started | Yes |
| CometChat | Not started | Yes |
| Sendbird Chat | Not started | Yes |
| TalkJS | Not started | Yes |
| Mattermost | Not started | Yes |
| Rocket.Chat | Not started | Yes |

### Side by side so far

Work days and costs are planning estimates for comparing options. Nothing was installed or tested.

| Question | Matrix (Synapse) | Zulip | Discourse |
|---|---|---|---|
| Work before 1.0 (days) | 183, or 243 if the phone library fails | 273 | 282 |
| Of that, chat screens (days) | 120, or 180 | 180 | 180 |
| Hosting a year at 25,000 members | About $17,700, including a standby database | About $13,000, no standby | About $11,900, including a standby database |
| Upkeep | High | Medium | Medium to high |
| F3's server can set each member's alerts (P59) | Yes, from the code | Yes | Yes |
| F3 holds all its data (C14) | Yes | Yes | Yes |
| Evidence for 30,000 members in one channel | Not found. A test with 5,000 took half a second a message. | Not found. The project's own figure suggests about 15 seconds a message. | Not found |
| Hard requirement in doubt | None proven | None proven; C10, C11, C12 and C17 are weak | **C7:** the chat calls are not documented |
| Biggest risk | The React Native library, and a maker that steers organizations to a paid version | Slow posts in a channel holding everyone, and phone alerts through an unofficial route | An internal chat API that can change without notice |

The hosting figures come from different cloud price lists and server choices, so small differences mean little.

### Decision needed from the user

**Does Discourse meet C7?** C7 asks for a server API plus "a client SDK or documented protocol". Discourse's
[published API list](https://docs.discourse.org/openapi.json) has no chat calls, staff
[said in 2024](https://meta.discourse.org/t/296218) that chat had no official API documentation, and the co-founder
[said in 2025](https://meta.discourse.org/t/362648/12) that the API is an internal one whose shape changes. The calls can still be
read in the open source code and used. Round 1 kept Discourse on the strength of that code.

### Facts checked a second time (2026-12-22)

- **Zulip:** one second of send time for every 2,000 active members; alert settings change only for the member making the
  call; F3's server can fetch a member's key; the move to a foundation and the leadership change.
- **Matrix:** the open Android crash report and the lack of official React Native support; "not for use in production
  environments" on Element's pricing page; the 5,000-member timing.
- **Discourse:** no chat calls in the published API; the staff statements above; "not designed to handle thousands of
  categories"; the alert settings call.

## Notes for the next round

To be written.
