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

In progress. Step 1 is finished; scoring has not started.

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

## Notes for the next round

To be written.
