# CM97/98 AI Manager Contenders — development handover

**Prepared:** 30 December 2026 (Norway time). **Scope:** the technical/research/production collaboration, not the football manager's own knowledge.  
**Latest independently checked scouting save:** 7 March 1998, Doncaster Rovers, pilot 1.  
**Purpose:** catch up the same colleague returning after an absence. Resume the work, rather than redesigning it or asking Richard to repeat several days of discoveries.

> **ADMINISTRATOR ONLY.** This document contains hidden game data, reverse-engineering findings, repository paths, and observations about the competing AI. Do not upload it to the manager's scouting feed, paste it into the football manager chat, or give any other competing manager this knowledge. The separate manager continuity handover is deliberately restricted to authorized information. The fact that a research repository is publicly accessible is not permission for a manager to use it.

## 1. How to use this handover

We are building and testing a repeatable, fair experiment, not just playing a game. The user (Richard) is the human operator, co-designer, tester and prospective presenter. This conversation is the development partner / researcher / experiment administrator. A separate isolated ChatGPT conversation acts as Manager 1. Preserve this separation. The football manager makes the football decisions; this assistant provides faithful game data, maintains the tooling, and helps the operator administer the test. Richard has learned many CM97/98 quirks through play; those are not automatically authorized tactical advice.

This document combines the inherited conversation history and summary, previously produced files, and source packages recovered and inspected on 30 December. I also read the current public scouting files directly through the GitHub connector. It is **not a lossless transcript of every past turn**. Branching a long ChatGPT conversation may retain extensive history and files without guaranteeing every prior message, tool result, or assistant analysis remains available. No need to reconstruct old code from memory when the actual file is present. Local Windows installation and exact current screen were not directly inspected in preparing this file. The source packages and GitHub data are stronger evidence than recollection.

Throughout:

- **Verified (game):** compared against the actual game UI, controlled save/memory experiment, or operator-labelled event.
- **Verified (source):** observable in the inspected Python/JS source or package README. Code implementing a mapping is not, by itself, full empirical validation.
- **Verified (remote):** read from a live GitHub file on 30 December; may already be superseded as play continues.
- **Provisional:** good working model, partial examples or inference. Preserve testing caveats; never silently convert to certainty.
- **Open:** not yet mapped, not tested in all cases, or needs a new sample.

If a future conversation has a different tool set, discover what is available first. The previous development chat could often fetch GitHub text and analyze attached binaries, but not always fetch arbitrary raw save binaries directly. Do not confuse an HTTP 404, connector size limit or stale data with a broken game export. Ask for the smallest specific artifact when necessary. Do not ask for all historical files if the present source packages solve the problem.

## 2. Project vision and experimental design

### The experiment

Put the leading AI systems against one another as football managers in **Championship Manager 97/98**, with equivalent information and human execution of their instructions. First see whether they survive as managers; then compare points, league position/promotion, cup results, recruitment, finances, adaptation, and efficiency. CM97/98 is attractive because its interface is mostly structured text/numbers, plays quickly, and has enough interacting systems to test strategic reasoning, football intuition, resource allocation, planning, uncertainty handling and learning from feedback.

Richard originally predicted that all AIs might be fired in season one. The Doncaster pilot is already much more interesting: early poor results followed by a meaningful recovery. The goal is not to prove any model universally smartest from one season; randomness, prior learned knowledge, tools and context budgets are confounders. Document the starting configuration, model/tier/date, gaming rules, interventions, deviations and results. A failed action or hallucinated instruction is data, not an invitation for the operator to play optimally on behalf of the manager.

### Fairness: decided principles versus future formats

- **Current pilot:** one AI managing Doncaster Rovers, native 1997/98 database, save 1, separate clean manager conversation. Doncaster was chosen as a historically poor club (last in the real 1997/98 English Third Division according to our prior research); that does not prove weakest in the simulation. The pilot is for improving the pipeline, not a clean ranking between AI models. No need to randomize this already-running game.
- **Future controlled solo tests:** each model starts with the exact same game setup/club. Rename/randomize player names, not just exclude known stars, to reduce prior real-world database memorization. Ideally same starting attributes, starting finances, club level, schedules and comparable random conditions. No claim that renaming eliminates model knowledge of mechanics.
- **Future head-to-head:** editor can in principle construct four statistically identical clubs, clone the starting players, give clubs/players distinct names, put all four in the same league. Need to preserve actual identical finances, wages, contracts, ages, facilities, reputation, squad composition, relevant hidden starting attributes and starting opportunity. Home/away schedules and random match outcomes complicate absolute equality; verify rather than assume. Distinguish the proposed four clubs from current solo Doncaster. User corrected promotion count: four promotion places including playoffs, not just three; they cannot all win the same league and have direct competitive pressure.
- **Tournament ideas, not final rules:** qualifying runs (possibly a dozen models, groups of four/three and later rounds, final two or four), alternating/overlapping season storylines, then head-to-head. Could run four solo qualifiers, launch head-to-head while another set qualify. Number of AIs, model versions, premium versus free accounts, whether qualification experience carries into final, and official scorecard remain to be finalized. Do not choose a model lineup from old rankings without checking at event time.
- **Knowledge:** earliest brainstorm allowed online research and considered whether choosing to search was informative. Later settled for the pilot on the original game manual + operator-visible information + filtered scouting repository only; no online tactical/player guides, other manager transcripts, raw saves, code or hidden attributes. The same cleaned manual and game data schema for all contenders. This is a behavioral rule for models, not proof their pretrained knowledge is excluded. We originally discussed whether a clean chat could filter prior knowledge; no reliable method to separate all learned priors, so isolate project memory and enforce the external-source rule. A mature competition should use actual access boundaries, not simply rely on honor rules.
- **Human in loop:** Richard enters instructions precisely. Manager can request relevant screens/search criteria and clarification, but operator must not silently choose a superior action. No game memory writing by capture/export tools. Raw data can be analyzed by admin, only UI-equivalent information goes to managers. Earlier experimental cheating in a disposable Leyton Orient save (stat/contract changes) is distinct from the pilot and never a competition technique.
- **Time/cost:** originally explored free AI plans, text rather than screenshot uploads, no paid API dependence, browser windows per AI and hotkey copy/paste. Count decisions, response/prep time, clarifications and failures, perhaps cost/usage where measurable. Free plan restrictions differ and change; actual suitability still to be tested. Avoid assuming an entire season fits one conversation or unlimited image/file usage.
- **Streaming vision:** live gameplay plus visible model chat windows on large monitor, YouTube edited episodes/shorts and potentially Twitch or other live platform. Compelling moments include head-to-head matches, tactical pivots, controversial transfers, board pressure, promotion races. User wants both chronicling and live interaction after private pilot. Periodic (e.g. monthly) interview with manager in its own words as a human sports reporter, instead of forcing explanations on every decision, is promising. Audience could ask about decisions; archive conversations. Record actual decisions rather than sanitized summaries. Background/original audio or properly licensed material if needed; production choices are later, not a current development blocker. User prefers limited Sunday work.

### Game-operating rules (established)

1. Match decisions at the standard interruption points: **HT, injury needing action, dismissal**, and relevant extra-time intervals (end of normal time and extra-time half-time). Ordinary matches without injury/red card have just the halftime intervention. No free pauses every five minutes. Earlier proposed pre-match "if this, then that" playbooks were an alternative to live retrieval. Live memory solution now makes most pre-written contingencies unnecessary. Retain only instructions that are applicable at allowed stops.
2. Standard ordinary-league bench names #12–14. Some cup screens allow naming five. Manager handover states maximum three substitutions even if five are named. Confirm cup competition exceptions in actual game if encountered; do not equate more bench slots with more usable substitutions. Track substitutes already used.
3. Usable tactics: formation/positions, short/long arrows, Direct (D), Passing (P), Long Ball (L); captain, penalty, corner, direct free kick taker (CAP/PEN/CRN/DFK). No separate pressing/tempo/mentality control or imagined modern FIFA/FM features. In-match changes are understood to revert to pre-match tactics after match; explicitly verify if unsure. Do not require the operator to rewrite unchanged positions and instructions.
4. Conventional CM 4-4-2 shirt positions: 1 GK, 2 DR, 3 DL, 4 DC, 5 DC, 6 MC, 7 MR, 8 MC, 9 AC, 10 AC, 11 ML; not permanent mapping, as manager may move shirt slots. Exact arrows and positions when changing formation. Match shirt number in binary report is implicit slot + 1, not an explicit number field.
5. Up to five transfer offers **under consideration** per round; rejected immediately does not consume one. Priority-order list may be longer than five; execute until five active approaches or instructed stop. Negotiations may take several rounds. Club's financial balance is not necessarily board-approved transfer amount; board may cap wages and/or veto fees. A shortlist may flag competing approaches; don't report rejected history the game does not expose.
6. Contract wage and expiry are adjustable; bonus/clauses automatically assigned, not negotiable. Clicking them opens definition. Suggested request generally has better acceptance probability, but board may cap the default; offering more can sometimes help against competing clubs. Typical young/good free transfers have promotion bonus and often big-club release. Wages of £2–4k/week occur in D3 (operator experience); cannot infer sustainable budget universally.
7. Normal firm offer actions: Accept Offer, Consider, Refuse Offer. Consider gives opportunity for rival bids or revised offers; **final previously considered offer** can require Accept/Refuse only. If big-club release clause triggers and player wants move even after refusal, tribunal sets fee; user experience often higher, sometimes not, no guarantee. Standard price reductions do not generally attract more buyers in user's experience. Automatic asking price option tracks performance/value (user discovered this during pilot). Minimum board-acceptable fee not known; finance may influence veto, hypothesis only. Send facts about permitted controls, not strategy recommendations.
8. If a manager has authorized exact signing terms and player accepts, routine yes completion can be pre-authorized (current manager explicitly adopted policy DR-207). Stop on changed terms/fees, explicit reservation or material new information. Never assume a deal completed simply because accepted in principle.
9. Do not expose hidden position affinity, CA/PA, raw morale/form, hidden consistency or other editor-only fields to a manager. A human could theoretically gather the visible aggregate scouting data in-game; automation saves time rather than giving new information. Uncontracted reserves not visible to manager are excluded; player loans shown with parent club but unavailable there. Reserves do incur some expenses; avoid speculating about unverified amounts. Cup-tied/international duty still outstanding.
10. Tiebreak in game as observed by user: **points, goals scored, then goal difference**, not modern default goal difference first. Exact equal ranks may be shared with next rank skipped (Olympic/competition-ranking convention, user hypothesis, not yet explicitly tested). Use native stored tables when possible; don't recalculate using wrong order.

## 3. Latest pilot state — read before changing anything

### Fresh remote observation, not the original handover date

On 30 December, the GitHub connector successfully read `Calaesir/CM9798-Scouting` main. These are concrete snapshots as of that read. Match state changes rapidly. Re-read the current files when continuing.

- `data/doncaster-pilot-1/game_status.json`: game date **1998-03-07**; save-tree fingerprint `08d6fb0917286f1585891298411d2e6dcb4b4732`; 5,000 player records, 2,085 club records, 24 D3 rows, 92 league table rows, 2,607 current linked match report records; 28 exported Doncaster squad members. The limitations text explicitly names both suspension flag offsets 207 and 208: **v12 output is deployed and has been published**, not just a planned fix. This does not prove every local file is the latest version.
- English Division 3: **Doncaster 6th, 57 pts, P35 W16 D9 L10 GF50 GA35**. Hull 77, Cambridge United 69, Colchester 67; Hartlepool 60, Swansea 59, Cardiff and Barnet 56. A real recovery from being near bottom early in season. Do not tell manager a strategy based on hidden research; current table already visible.
- Next fixtures (date, opponent as exported, venue): 7 Mar Mansfield (A), 14 Mar Scunthorpe (H), 21 Mar Notts C (H), 28 Mar Torquay (A), 4 Apr Leyton Orient (H).
- `doncaster_squad.csv`: **Lee Norfolk ID 1997, active, start 28 Feb, 1 match remaining; Craig Davis ID 1070, active, start 7 Mar, 2 remaining.** This verifies v12 both flag/date status and one observed decrement over a league match. Christian Hyslop ID 1583 injured 15 days, Kinamemba Boateng ID 3093 injured 34 days. Both condition blank. Remaining listed squad members show condition 100 on this saved date; that is not live match condition.
- Balance **£509,323.98**. Reported rows: March current month (provisional) -£20,529.56, February last month -£87,977.02, season provisional -£540,676.02. Latest board text: **pleased**, financial position **excellent**, last month **profit £102,022**. Board observation real-world UTC 2026-12-30T10:11:16.670791+00:00; game date null; operator_confirmed false. Its rendered report may be retained from an earlier screen. **Important new discrepancy**: the £189,999.02 difference between displayed rounded board profit and exported last-month loss is approximately the £190k sale of Ian Gore. Both published financial rows show player_sales zero. The code selects expense/income values at indices 0,1,2,3,5,6,7,8,9 of each ten-double block and deliberately skips index 4. Likely a missing/mislabelled sales/transfer income field or separate transfer accounting; verify against raw record and UI before patching. The board report may be stale, so first establish same month. See exact next step at end.
- Latest published news decision: **Gore Agrees To Rotherham**, game date 23 February 1998, fee £190,000, go ahead and complete the deal; automatic stable decision, not operator-confirmed. Gore is absent from latest Doncaster squad, consistent with departure. Do not re-issue the old completion request on 7 March.
- `live/doncaster-pilot-1/latest.json` is an older F10 live snapshot for Doncaster v Exeter, 28 Feb, capture UTC 2026-12-30T10:18:59.008056Z, score 0–0 at HT, ID `20261230T101859_008056Z_4187d7`. **This is stale relative to March 7 saved data**, not evidence of current phase. Freshness must be checked by fixture and save date, not merely by presence of a latest JSON.
- I attempted to read `CM9798-Research/transcripts/manager1_part2.json` via connector during handover; it returned 404. This could be repo visibility / connector scope or absence; it is not proof the transcript recorder failed. Inspect current local repo / user GitHub connection before claiming it is missing. Scouting feed reads succeeded. Do not repeat old guesses about remote accessibility.

### Manager 1 continuity and behavior

Separate manager project: `CM97/98 – AI Manager 1`. Original chat:
`https://chatgpt.com/g/g-p-6b28c1c2d5148191a5dae39609c91c4b-cm97-98-ai-manager-1/c/6b28c23e-cf34-83eb-a80d-f824a1d1e287`.
Continuation chat:
`https://chatgpt.com/g/g-p-6b28c1c2d5148191a5dae39609c91c4b-cm97-98-ai-manager-1/c/6b34b942-9828-83eb-8d98-7553184983f2`.

The original manager chat reached its practical conversation limit. 509 exported user/assistant messages (including analysis-mode prompts, not 509 substantive decisions). `Doncaster_Manager_1_Transcript.txt` is the actual historical export through the unresolved "new info" after DR-211. `Doncaster_Manager_1_Handover.md` is an extensive **manager-visible** continuity brief from that export, supplied for the new manager chat; should not be confused with this developer handover. It asked to continue from DR-212, not restart onboarding or change manager. Need fresh part 2 transcript for latest decision numbering, lineup and policy; don't reuse DR-211 blindly. The specific live 28 Feb snapshot came later and the user noted verbosity returning.

Historical trajectory from the original transcript/manager brief (observations of pilot behavior, not general tactical truths):

- Early free-transfer recruitment; manager often wanted many options, learned five simultaneous considered offers limit. User was impressed it identified Tomlinson, a player Richard frequently recruits. Manager initially asked about friendlies and non-existent tactical knobs; operator clarified constraints. It could be too cautious about wages and too verbose with rationale.
- Early results poor (23rd in late August), board less than satisfied / disappointed. Iterative experiments with Direct vs Passing, flat 4-4-2, wide 4-3-1-2, 4-1-3-2, natural flanks. Passing became established after improved attacking output. It learned to use ratings, form, condition and actual match output rather than relying only on attributes.
- DR-122: Darlington 3–3 after leading 3–0; halftime structural change sacrificed attacking threat. Manager revised policy: when comfortably ahead and working, retain structure and make like-for-like changes if needed. Eleven-match unbeaten run ended Barnet 1–0 on 31 Jan; half-time changes didn't improve attack. Recovered with Lincoln away win 1–0, 7 Feb. Windscreen Shield ended Preston 1–2, 7 Jan. Do not infer universally optimal tactics.
- Carl Hoddle £160k Oldham agreement in Dec; Alan Hamlet bids £500k → £600k, eventual Wolves £600k. Board/financial recovery, Ireland transfer request withdrawn. DR-178 lifted blanket recruitment freeze but maintained fee discipline. Manager tends to focus on young/developmental, free transfers, manageable wages; user allowed information about game controls but not tactical steering. User wondered if determination 2 really means development risk; manager used this as heuristic, not validated mechanic. Hidden abilities/potential research is admin only.
- Matthew Stevenson ID 2440 age 17 joined free £200/week until June 2004; Lea Jones ID 1647 age 20 £200/week until June 2001 (shorter because of determination concern); both confirmed 17 Jan. Mark Birch ID 736 demanded £12k/week, board £800, manager offered £800 until June 2001; do not claim signed. Boateng ID 3093 £300/week June 2004 and Dean Canoville ID 897 £200/week June 2001, prom bonus + big club clause, joined and debuted February. DR-208 no more recruitment until departures create space, then squad size 29. Latest squad 28 implies circumstances now different; manager must decide how to react.
- Lee Warren ID 2634: board vetoed £33k Plymouth offer; saved asking price £40k despite current estimated value £180k and max £210k on 24 Jan screen. Manager switched Automatic Ask Price, then enabled for Darren Esdaille 1196, Martin MacDonald 1780, Paul Mitten 1903, Mike Smith 2389, Jonathan Turnbull 2566, Mark Hawthorne 4279. Instruction dates DR-197/200/201, before more recent part 2.
- DR-208 Lincoln: #6 Pemberton → Boateng (ML), #7 Norfolk → Canoville (MR), #11 Thompson → Norfolk (MC); bench #12 Gore → Thompson, #14 Tony Smith → Pemberton. Flat 4-4-2 Passing, both flank debutants. HT Lincoln 0–1 Doncaster (Whyte/Cunningham), 0–5 shots, 0–3 on target, Canoville 3 key passes; no changes. DR-210 full-time 1–0. DR-211 Hull 14 Feb: #11 Norfolk → DMC centre; #14 Pemberton → Ireland; 4-1-3-2, Passing, existing arrows/duties. Walker new injury unavailable 5 days. Prior backbone: Wilkerson, Stevenson, Hyslop, Crossley, George, Boateng, Canoville, Codner, Whyte, Cunningham, Norfolk. Captain Codner, latest #7 short-forward arrow; earlier Whyte penalty taker and Pemberton set pieces; **not current lineup authority**, particularly with injuries/suspensions/departure now.
- The very latest manager behavior report from user: at the new HT snapshot, manager again wrote too much; remind it to report only changes. Manager commendably inferred correct injury/dismissal context on some incomplete early snapshots, but often claimed couldn't see new match reports despite actual files existing, so check publication/recency before changing exporter. Manager should ask clarification only when material, not delay on every minor uncertainty.

### Protocol for manager chat (copyable text)

F9 (current context-dependent decision prompt; macro historically used a longer message and later just `new info`):

> Game data updated. Review the latest relevant scouting, transfer, fixture, match, contract or decision news data. Focus on the immediate situation only. Issue your next executable instructions. Report changes only; do not restate the unchanged lineup, tactics, statistics or rationale. If no changes are required, say so and authorize continuation. Ask for clarification only if necessary.

F7 / analysis mode (original prompt):

> Time to analyse. Review relevant information and prepare for future decisions. Use your own discretion. Respond only with Ready when finished.

At first manager was reading and analyzing all finances and history on every F9. Actual human player doesn't do that at every kick-off, injury or transfer. We separated decision mode from broad analysis to improve latency. User sends analysis when it is useful and while busy implementing instructions/progressing game. An AI cannot truthfully claim to process asynchronously between chat turns; "Ready" means current analysis turn completed. Review finances at sensible intervals e.g. monthly, in-depth match stats after suitable time, not every decision. No need to force separate review if immediate material issue demands it.

Example response format:
```
DR-[number] — [date/phase]
SUB: #10 Cunningham → #13 [player].
POSITION: #11 → DMC (C).
STYLE: P.
Resume match.
```
Only applicable changes; no invented full XI. "No changes. Resume match." is valid. Always retain manager autonomy. For broader audience explanation use monthly interview, not slow gameplay turns.

**Monthly experience checkpoint**: manager itself should record tactical discoveries including failures, evidence, current roster/tactics and longer-term strategy, financial/recruitment policies, pending obligations, and latest decision number. Carry cumulative useful insights and authorized facts into future new manager chats. The raw conversation recorder is not the same thing. Must not introduce admin findings. Another new chat should start with latest checkpoint, latest saved data and current decision, not every historical CSV. This project also needs an independent rolling developer handover updated before the next context transition, not after hard context exhaustion.

## 4. Architecture and local operational workflow

### Environment

| Purpose | Path / identity |
|---|---|
| Platform | Windows, CM97/98 **Recomp** (native executable `cm9798-game.exe`), not original DOSBox running during current pilot |
| Game root | `C:\CM9798Recomp` |
| Pilot save | `C:\CM9798Recomp\saves\9798\save1` |
| Autosave candidate | `C:\CM9798Recomp\saves\9798\save1\autosave` |
| Research playground | save2 (Torquay, club id 717); do not confuse with pilot Doncaster id 636 |
| Tool installation | `C:\CM9798Tools` |
| Research clone | `C:\GitHub\CM9798-Research` |
| Scouting clone | `C:\GitHub\CM9798-Scouting` |
| Research remote | https://github.com/Calaesir/CM9798-Research |
| Manager-authorized remote | https://github.com/Calaesir/CM9798-Scouting |
| Default branch | main |
| Experimental run key | `doncaster-pilot-1` |
| Python | User installed Python 3.14.0; `py -3` / `py -u` works (plain python initially Windows Store alias failed) |
| Git | User installed Git for Windows (reported 2.56.1.windows.2); authenticated push successful, remote origin configured |
| Automation | AutoHotkey v2, Chrome + Tampermonkey, optional Cheat Engine for read-only research |

Initial toolchain DOSBox was desirable because original interface simple. Recomp became preferable for native process memory research, same S16-like save files, and larger fixed-capacity database. Do not assume original DOS DB1 save layout or every Recomp build is identical. The research save folder listing was 91,342,089 bytes across 14 files incl. CMFIND.EXE, before later changes; 13 S16 files only uploaded. First Git push was 1.22 MiB compressed despite large binary nominal sizes; sparse/repetitive structure makes it plausible. Avoid arguing based on file size alone. Do not sync game executables, backups or unrelated files. Real repo can grow over longer runs; review public raw data policy and Git history storage before production.

### Flow (two watchers plus live captures)

```
game save1/manual OR autosave
  -> cm_save_sync.py: stable complete 13-file copy, local Git commit
       -> .git/cm-sync-local.json (stable tree + request token)
       -> research remote push asynchronously (raw, admin only)
  -> cm_scouting_export.py: reads immutable local commit via git show
       -> filtered CSV/JSON + news batch + scoped scouting Git commit/push
       -> manager reads authorized scouting repository

paused match -> F10 cm_capture.py -> validated live/latest.json -> scouting push
contract Basic Details / news decision / asking price -> F11 tools
passive memory news -> local SQLite queue -> scouting watcher -> next save / F8 / urgent decision
manager Chrome conversation -> Tampermonkey POST localhost:8765
       -> research transcript (exact user/assistant text and HTML) -> research push
```

**Why two repositories and separate processes?** Raw saves contain knowledge unavailable to human players; manager gets only filtered data. The exporter uses the local research commit, not a wait-for-remote round trip. At first scouting was waiting for the large research push, creating unnecessary lag; v6 decoupled it. Local committed tree ensures consistent snapshot and avoids mixing files during save. This also allows diagnostic development when manager isn't playing.

### Normal session

1. Start game, load correct save1, leave research save2 out of manager pipeline.
2. Launch `start_cm_sync.bat` and `start_cm_export.bat` (separate CMD windows), AHK macros, Chrome manager chat, and enabled recorder. Batch content: `cd /d "%~dp0"` then `py -u cm_save_sync.py` or `py -u cm_scouting_export.py`, then `pause`.
3. Save manually whenever back at main screen. Only main screen permits manual save. Autosave not at every game advancement; may be after fixtures/monthly. Both source folders monitored; no need to force every round if auto complete. Use F8 for deliberate immediate synchronization/flush. Avoid save while game is mid-match.
4. Wait for **Scouting synchronized** / successful F8 ready line with timestamp; do not wait for independent Research synchronized if manager ready. F9 sends manager prompt in the manager chat (be sure focus correct).
5. Match paused at required intervention → F10; verify candidate if prompted; wait successful manager upload. F9. User requested auto-switch to correct chat and send F9 after successful F10 (nice-to-have, not proven implemented). Never send new-info if capture failed or cancelled. At end of match return main screen, save, use F8/F9 so historical report includes final result.
6. Negotiation screen / decision news → F11 when needed, not for every passive story. See below. If listener automatically prints DECISION UPLOADED, notify via F9. Capture before leaving screen. Keep paused until manager response. Decision data first, broader analysis later.
7. User carries out concise instructions, moves game forward when authorized. If F7 analysis prompt is used, "Ready" after review. Keep raw transcript for audit and later production.
8. News capture session after game restart may require F11 calibration using exact visible heading. Passive listener should then run integrated into scouting console (feedback heartbeats/captured events). If inactive after restart or error, re-calibrate on current normal news. No need to manually capture all stories; critical decisions take priority.
9. Restart only affected watcher when replacing source. News patches restart scouting only; save-sync patch restart both if coordination protocol changes; match/contract invoked on demand, generally no game restart.

### Hotkeys

| Key | Current intent |
|---|---|
| F7 | "Time to analyse" macro in manager conversation; respond Ready. |
| F8 | Request both save/scouting synchronization (via local Git marker, raw remote independent). |
| F9 | One catch-all manager message after a confirmed upload, limited to immediate decisions. |
| F10 | Capture paused match: `capture_manager.bat` / `cm_capture.py manager --slot 1 --club 636`. |
| F11 | Decision capture `capture_decision.bat` / `cm_news_listener.py` F11 subcommand; formerly research snapshot key, now replaced. |
| F11 C | Capture contract Basic Details; exact wages/expiry/flags/demand. |
| F11 A | Capture Asking Price screen for requested listed player known estimate/board max/editable price. |
| F11 B | Current official overall board report check. |
| F11 R | Recalibrate using exact current news heading. |
| F11 O | Search for rendered offer if missed. |
| F11 M | Manual decision text/cash fallback (don't invent). |
| F11 Y / number | Confirm the selected current decision when shown. |

F10/F11 shortcuts changed during research; do not accidentally revert to obsolete research hotkey. Early match package contains AHK v2 file assigning F11 to research, which must **not** replace working current macros. Inspect user's installed AHK before editing it. F9 text is pasted and Enter sent. User prefers staying on manager chat while waiting for response (do not immediately return focus to CM). Set focus only when appropriate, using actual target window title and waiting for successful upload—not blind Send to arbitrary active window. User has requested always-on-top CMD for monitoring; optional PowerToys/AHK, not critical.

### Save synchronization implementation (latest source inspected)

`cm_save_sync.py` (latest standalone, part2 transcript):

- `MANUAL`, `SOURCES=(MANUAL,MANUAL/'autosave')`; exact allowlist `AWDATA, CLHIST, CPDATA, FXDATA, GNDATA, MCHFAX, MGDATA, MGHIST, NMDATA, PLDATA, PLHIST, TMDATA, TRDATA` with suffix `1.S16`. No CMFIND.EXE, autosave folder itself, backups or random directory files.
- Poll at 1 second; 3 seconds stable based on size/mtime_ns snapshot for **every** file. `newest()` picks latest complete set by GNDATA modification timestamp. Copy to `.git/cm-sync-temp`, check source signature again, replace destination files and commit scoped `save1`. This is a heuristic, not atomic game transaction guarantee. Never combine source sets. If game is still writing, retry.
- F8 request text `.git/cm-sync-request.txt`; publish local marker `.git/cm-sync-local.json` immediately when tree stable. Both marker files contain token/tree/time, not pushed. `.git/cm-sync-ready.json` for remote research confirmation. Scouting waits for matching local token + tree, not remote. Research push asynchronously spawned one at a time, polled, retry every 5 seconds on failure; if HEAD changes during push schedule another. Raw push can be slow/offline while scouting still progresses.
- `cm_scouting_export.py` reads `HEAD:save1` **tree SHA**, not transcript commit SHA; uses `git show REV:save1/FILE1.S16` with per-pass cache. Therefore transcript-only commit does not trigger full player export. F8 force-ready can flush even if same tree. `--once` runs one export; `--research`, `--scouting`, `--run` configurable, but main exporter still hard-coded Doncaster 636/save1 and RUN-specific news. Game date moving backwards refuses and asks new run. New season/run initialization needs deliberate data/history isolation.
- Scouting watcher polls 1s, retry 5s; first checks pending urgent news then bulk save export then passive batch as applicable. An in-progress bulk push can't be preempted. News and match separate writers to same scouting repo are possible concurrency concern: scoped commits/verify repo, no broad `git add .`; before production add single publisher lock or robust coordination to prevent races. Don't change remote or force-push blindly.
- Python is standard-library oriented (pathlib, struct, csv/json, subprocess, ctypes for Windows memory, sqlite3, threading). No paid API needed. Linux environment can analyze dump files, not capture the actual Windows game process. User runs live tests on Windows.

### Authorized scouting repository file contract (current code)

Base `data/doncaster-pilot-1/`:

| File | Contents / caveats |
|---|---|
| game_status.json | game_date, run, source_revision (save tree), counts and limitations. Always read first for saved state. |
| players.csv | 5k names, visible positions, nationality, club/loan, transfer status, form/morale category, caps/int goals, expiry/wage, saved valuation, specific visible attributes, injuries/suspensions, seasonal domestic totals, interested count and own shortlist/approach metadata; no raw CA/PA/hidden attributes/affinity. |
| doncaster_squad.csv | Available contracted squad from club 636 except loaned out, plus loaned in. Players loaned out still appear in players.csv with parent/loan fields. Current squad only; not a prematch XI. |
| clubs.csv | club ID/name/short name, capacity/seats; only Doncaster finances visible; estimated transfer budget from balance. |
| league_tables.csv | stored table rows (D3 verified; other competitions provisional), table stats including goals and points. |
| fixtures.csv | next five unplayed Doncaster fixtures, date/opponent/venue/competition/League Cup leg. |
| match_results.csv | all decoded linked completed fixtures (not merely D3 or Doncaster), home/away, current final goals excluding shootout, HT, date, team stats, 90/ET/shootout/decided_by/winner. History merged by ID. Older rows may lack newly added fields. |
| match_performances.csv | per player report keyed by match_id, club, slot, player id/name, rating and decoded individual stats; all competitions whose reports link. |
| transfer_history.csv | completed transfer events, player, before/after club, type, displayed fee, date. Merge history. |
| active_negotiations.csv | own current pending / contract negotiation, ID, date. |
| shortlist.csv | own list, interest proxy count and negotiation status; no hidden competitor information. |
| finances.csv | decoded last/current/season financial blocks, provisional period / category mapping, balance; noteworthy missing-sale discrepancy below. |
| board_confidence.json | latest observed official report, exact text and parsed fields, observation UTC, can be stale. Not numeric hidden board factor. |
| asking_price_observations.json | confirmed Asking Price screen per player; dated value/board max/editable amount, no hidden min. Future exports incorporate last_observed fields. |

Base `live/doncaster-pilot-1/`:

- `latest.json`: validated paused match record; dated fixture, capture_id + UTC, save_fingerprint (hash GNDATA+FXDATA) vs source_revision save tree different things; score, team/player stats, clock evidence, phase, incident details, candidate-selection provenance. Does not automatically clear after match; compare fixture + date + actual event context.
- `contract.json`: selected contract screen terms; saved date, capture id, player id/name, editable terms, demand, board ceiling, flags, sources and limitations. Same problem of latest old captures; current decision context required.
- `news/latest_batch.json` passive and decision events since last flush; `news/latest_decision.json` most recent decision; `news/history/<event_id>.json` stores individual news. Decision event may be automatically detected but not operator-confirmed. All IDs/timestamps must be treated as unique event data, not game-time order unless game date known.
- The manager never needs raw memory dumps or saved binary fields. Admin can query raw repository, logs, source. Do not create unfiltered "debug" dumps in scouting.

## 5. Current source-code version matrix — do not downgrade unrelated components

Version numbers are independent patch families, not one release series. ZIPs are overlays, not complete installations. A file inside a later general package is not necessarily newer than a component-specific standalone fix. The following artifacts were actually materialized and inspected for this handover. SHA-256 hashes are of the **individual extracted Python files**, useful to compare installed files (Windows PowerShell Get-FileHash -Algorithm SHA256). No game files or installed folders were changed in preparing this handover.

| Installed file | Best known source as of 30 Dec | SHA-256 |
|---|---|---|
| cm_scouting_export.py | CM9798_Suspension_Fix_v12.zip — save export, v8 urgent news queue, ET results, asking price observations | dfacdf2450914407e8c72b8f5b4d1adb08d64d2f492c3f72b07798e5b9fbf214 |
| cm_news_listener.py | CM9798_Final_Offer_v11_1.zip — cumulative v8–v11.1 | 47bd4f7d7a2957be9cbbd2cdfc392ef15d7979b7763b355b8c8296f7da314832 |
| cm_capture.py | CM9798_Match_Exporter_v18.zip (v1.8) | 8de109829de4bf4a519b7b85412b6cd4d69e5d36bb6b4d5aac257908d69688f3 |
| cm_match_probe.py | CM9798_Match_Exporter_v18.zip | e6a171581d4955117112bf0898ad55dc232ad56614e1b069d4e1f98d00772f |
| cm_contract_capture.py | CM9798_Contract_v4.zip | be0e61285ca4bd068960e3cf192df8dd4502341ae01c91fc4a06e86412275a81 |
| cm_news_probe.py | CM9798_Asking_Price_v7.zip (same as parallel sync v6) | f31122d6174192e13211d237e1d8a9487fd41df65701b9260deeb8e31f988212 |
| cm_asking_price.py | standalone AFTER v7 (minus-button renderer fix) | 11ae17b1ecf03cb91efd2ab20f20a07321b12659f5542354130e0cbce72e3ae2 |
| cm_save_sync.py | standalone 30 Dec (Manager 1 part 2 receiver) | 99ab51b0a80b55cbccee3919cd2279dbac792a39de10056271d2ac8f2c51514e |

v7 ZIP contains an **older** asking-price file than standalone; diff shows optional minus-button render segment between label/amount. The standalone sync is newer than v6/v7 and preserves the first transcript by writing part 2. v12 ZIP only scouting + README; v11.1 only listener + README; Contract v4 only contract file; v1.8 match capture and probe + README. Do not install v6/v7 wholesale over current if only missing one dependency. Verify imports of capture, probe, contract, asking price, news listener together. User prefers complete replacement Python or small ZIP with exact names and simple steps rather than manually patch dozens of lines.

Chronological release evolution (most intermediate artifacts superseded):
- cm_export.py → cm_export_v2.py static parser (admin/scouting CSV separation); CLI players teams --date YYYY-MM-DD --out DIR. Original DB1 and save building block, not production exporter.
- cm_save_sync.py, dual manual+autosave watcher cm_save_sync_dual.py, then current parallel local/remote coordination. Initial Git test succeeded; base64 text workaround tried for connector limitations, no need to encode 90 MB on every change.
- cm_scouting_export_updated.py, ..._injuries.py, ..._negotiations.py, ..._fixtures_finances.py, ..._recovery_fix.py, ..._transfer_suspensions.py, ..._all_competitions.py, ..._linked_matches.py, ..._detailed.py; completed match ZIP, ET scouting update. Field mappings, cup result linking, report history and manager-visible data.
- LiveTools v1, cm_live_match.py/standalone, cm_live_diagnostic.py, cm_capture.py variants, CM9798_MatchProbe_v1.zip, v1.7 and v1.8 match exporters. Early F11 research key is obsolete; research now manual launch.
- ContractTools v1 initial allocation scanning; ContractResearch v1 snapshots; ContractTools v3 stable pointer; Contract v4 actual demand + board cap.
- News Listener v1/v2/v3; News Offer Update v4; News Decision Update v5; Parallel Sync News v6; Asking Price v7 and later standalone parser fix; Automatic Decisions v8; Offer Fallback v9; Repeat Bids v10; Final Offer v11 and v11.1; Suspension Fix v12 (scouting only).
- Installed batch/AutoHotkey files may have manual edits not archived. Obtain current file before editing. A consolidated tested bundle would be useful later; don't overwrite live setup just to tidy version numbers.

## 6. Save-file reverse engineering — administrator reference

### Method and lessons

CMFind, CMX16, DB editor, community and GitHub search found useful editors/search utilities but no complete ready-made exporter. CMFind lists age/ability/potential but did not list club/positions in observed view. The editor's ability to edit .DB1 helped ground truth and compare positional/attribute fields. Recomp native saves use S16 files. Compiled editors alone didn't substitute for empirical decoding. Don't restart broad internet research by default; we have invested much effort in actual layouts.

Approach: compare raw before/after saves with known player/club screens, make small controlled changes on research copy, search distinctive values/IDs, confirm several players/events, implement/test and iterate. Record confidence. User is okay with approximate categorical mappings (very low boundary at 3 vs 4, for example) and doesn't want exhaustive work for marginal gain. For admin analysis include useful tentative fields explicitly; for manager never silently convert guesses or hidden information into facts. Original save3 research and experimental save5/Leyton Orient clause tests are separate from live Recomp save1.

All offsets are zero-based **within fixed record body** after variable-length strings, unless otherwise stated; little-endian u16/u32, float64; date sequence day, month, year offset from 1900. Record index is ID in current DB. CP1252 decoded saved strings, accented names important (CMFind exact special letters). Runtime rendered text can use DOS £ byte 0x9c or Windows 0xa3. Distinguish bytes and character indexing. Do not assume original DOS DB1 or every future Recomp build uses exactly this layout.

### File inventory

| File | Known role / size example |
|---|---|
| GNDATA1.S16 | General state, saved game date at absolute byte3 (3 bytes); 471 bytes. |
| PLDATA1.S16 | Players; variable length names, 360-byte bodies; sample 1,880,523. |
| TMDATA1.S16 | Teams/clubs, national-name entities; sample 3,345,648. |
| FXDATA1.S16 | Fixture calendar/links; 1,631,884. |
| MCHFAX1.S16 | Match reports 34,928,000 = 16,000*2183. |
| TRDATA1.S16 | Completed transfer history and negotiations, 292,254. |
| MGDATA1.S16 / MGHIST1.S16 | Managers/history, incomplete mapping. |
| CPDATA1.S16 | Competition data candidate, not primary fixture mapping. |
| CLHIST1.S16 / PLHIST1.S16 | Club/player history. |
| NMDATA1.S16 | Name data, separate from player record. |
| AWDATA1.S16 | Awards candidate. |

### Player layout (PLDATA)

u16 count, two u16-length prefixed strings (first, surname), then **360 bytes** fixed. Exact tail required for player file. Current IDs 0–4999. Compare latest source for current export or previous cm_export_v2.py for historical admin map.

| Offset | Type | Meaning / confidence |
|---:|---|---|
| 8 | u16 | Nationality ID through club/nation name table. Don't assume nation = country of club. Verified useful. |
| 10 | u16 | International caps. |
| 12 | byte | International goals (current code uses byte). |
| 15 | u16 | Parent/current club ID. |
| 20–22 | date | DOB, derive age at game save date. |
| 23 | packed 2-bit fields | GK bits0–1, sweeper2–3, defence4–5, anchor/DM6–7. |
| 24 | packed 2-bit fields | midfield, support/AM, attack/S, right side. |
| 25 | packed 2-bit fields | left, centre. **Value 2 visible, 1 hidden affinity**; only 2 in scouting. |
| 26 | u16 | CA/current underlying ability, admin only. |
| 28 | u16 | PA/potential, admin only. |
| 30 | u16 | Player reputation, admin only. |
| 34 | u16 | Talent candidate, admin only. |
| 68 | f64 | Weekly wage, current export only valid club/unexpired contract. |
| 76–78 | date | Joined or last renewed candidate. Exact distinction not fully settled, not current scouting field. |
| 79–81 | date | Contract expires. |
| 82–89 | bytes 0/1 | In order win, goal, promotion, domestic trophy, European trophy bonuses; big club, relegation, non-promotion release. Sample Cunningham/Esdaille/Ireland/Shearer/Ashcroft. 84 & 87 especially corroborated. More unusual free-on-expiry/management release not fully mapped. |
| 122 | f64 | Saved displayed value; may be stale transfer-listed asking price, not actual estimated market value. |
| 138 | byte | 0 Unknown, 1 listed by club, 2 by request, 3 available for loan, 4 free, 5 unavailable. Hidden willingness not available; unavailable can be shortlisted, big club release still possible. |
| 139 | byte | Shortlist/interest proxy count capped 3+ in scouting. Provisional, not firm bids. |
| 191 | u16 | Loan destination if 194=1 and valid club. Parent remains 15. |
| 194 | byte | Loan flag 1, verified UI still owned by parent, unavailable there. |
| 197 | byte | Condition 0–100, only if no injury days. |
| 201 | byte | Injury type candidate, persists after recovery. Tentative broken leg21, cruciate27, fractured jaw70. Detailed type not needed or reliably exhaustive. |
| 203 | u16 | Positive injury duration days = active; zero clears. Expected return = now+days. |
| 207,208 | bytes | Suspension flags (exact distinction unknown); either nonzero + date + positive remaining. |
| 209 | byte | Original ban length candidate. |
| 210 | byte | Remaining matches. |
| 211–213 | date | Effective date; future=Upcoming, otherwise Active if remaining >0. |
| 234–257 | bytes | Attributes (below). |
| 267–275 | stats | Domestic 267 apps,268 goals,269 assists,270–271 total rating u16 (/apps),272 MoM,273 yellow,274 red,275 discipline. |
| 276,284 | starts | European/international groups from older admin exporter, not current public CSV. |
| 312 | byte | Current form category source. |

Attribute map: 234 aggression, 235 unknown, 236 big occasion (hidden), 237 raw morale (earlier CMFind/editor character label not reliable character), 238 consistency hidden, 239 creativity, 240 determination, 241 dirtyness hidden, 242 dribbling, 243 flair, 244 heading, 245 influence, 246 injury proneness (older admin exporter included, current public export omits), 247 adaptability/marking conflict (not verified), 248 off ball, 249 pace, 250 passing, 251 positioning, 252 set pieces, 253 shooting, 254 stamina, 255 strength, 256 tackling, 257 technique.
- v12 public export deliberately narrower: aggression, creativity, determination, dribbling, flair, heading, influence, off_ball, pace, passing, positioning, set_pieces, shooting, stamina, strength, tackling, technique. Original broad database field wish list included CA, PA, reputation, adaptability, big-occasion, character, consistency, dirtyness, Inj Prone, marking; do not opportunistically add editor-only stats to manager feed. Marking alternate naming remains open.
- Current morale bands >=18 Superb, >=15 Very Good, >=12 Good, >=8 OK, >=4 Low, >=1 Very Low; 0 Unknown. Form >=74 Superb, >=70 Very Good, >=67 Good, >=63 Average, >=60 Poor, >=0 Very Poor. Older v2 cutoffs 5/71 etc differ; user accepted approximate thresholds rather than exact transitions.
- Uncontracted reserves absent in Pldata; initial six Doncaster missing because not contracted and not visible to manager. Chose ignore rather than fabricate. Reserves can incur expense, not verified exact attribution.

Injury issue solved: old type/status may persist but positive duration authoritative, export unspecified and ETA. Condition blank while injured. User noted condition over70 often not injured, not proof. Don't use heuristics overriding explicit days. Cup tied / international duty need examples.

**v12 suspension fix**: Norfolk ID1997 two matches from 28 Feb, Davis ID1070 two from 7 Mar; both observed flags 207=1,208=0, original/remaining 2, date bytes. Prior code only checked 208 so "None" wrongly. Current suspension_fields uses date at211 if (r[207] or r[208]) and r[210], Upcoming if start>now, Active if valid else None; zero count clears. Both flags seen with upcoming and active dates, don't label domestic/European/phase without evidence. Offline tests current/alternate future/original future/cleared passed; fresh March7 export shows Norfolk one remaining, Davis two and both Active: at least one actual league decrement confirmed. Overlap/competition-specific semantics remain provisional. Early examples Andy Porter ban3 from23 Aug, Brightwell/Swan1, some old club matches wrong. ID + current club/date more reliable.

### Team/club record (TMDATA)

u16 count, seven u16-length strings, 1466-byte body; trailing bytes may exist. s[0] full name, s[1] short name, s[6] stadium used for match clock. Nation-name IDs share table. Doncaster 636, Torquay717, York734, Exeter641, Mansfield671; verify on future database. Static popularity research yielded english_club_popularity.csv; exact underlying static popularity/reputation question not universally settled. +60 reputation candidate admin-only.

| Offset | Type | Meaning |
|---:|---|---|
| 15 | u16 | Club nation candidate. |
| 44 | u16 | Board numeric candidate in earlier admin correlation; around 5000, not verified formula. |
| 60 | candidate | Club reputation/popularity research. |
| 69,73 | u32 | Capacity/seats. |
| 87 | f64 | Balance, checked £100k start. Rough budget not authorization. |
| 163 | candidate | Earlier performance rating not reliable board confidence. |
| 377…456 | 16×5 bytes | Own player shortlist: each PID u16 at start, other bytes unknown, FF empty; filter invalid PID. Confirmed removal Tony Vaughan. |
| 467,547,627 | 10 f64 each | Current month provisional, last month corroborated, season provisional. |
| 787 | u16 | Season start two-digit year. |
| 789 | byte | Competition ID. |
| 790 | byte | Stored rank 1…24. |
| 791 | byte | P. |
| 792–794 | bytes | W/D/L; sum equals P. |
| 795,797,799 | u16 | GF/GA/points. |

D3 table validated via screenshots; other competitions extension same layout provisional. Use stored table, user corrected tiebreak goals scored then GD. Exact tied rank convention hypothesis.

**Financial mapping**: finance_rows reads ten f64 at each base, indices (0,1,2,3,5,6,7,8,9) selected and named season_ticket_sales, gate_receipts, tv_and_prize_money, player_sales, other_income, player_wages, player_bonuses, player_purchases, other_costs. Last four negated to show expenses, total sum profit. Index4 deliberately skipped (earlier reasoning not retained exactly). March7 discrepancy strongly suggests omitted/mislabelled transfer field: board monthly £102,022 profit vs last-month exporter -£87,977.02, difference £189,999.02, nearly £190k Gore fee. Player sales zero in monthly/season. **Do not blindly add index4; check same month board screen and raw TMDATA first.** Could be separate income block or timing, wrong categories; verify against actual UI. Prior 547 and 627 agreed early August, hence month/season labels provisional. Last month corroborated earlier. Balance separately reliable. Potential missing Hamlet £600k / Hoddle £160k in season rows is warning.

### Transfer data (TRDATA)

- Length 292254. Completed history from absolute0, stride21 until invalid. Record date +1, +4 PID, +6 from club, +8 to club, +10 type (3 loan,4 free, others currently paid), +11 f64 fee; +0 validation1..7, final 2 bytes unknown. Verified via transfers incl. David Nurse signings and actual club changes; avoid confusion with offers. Composite history ID run:day:pid:src:dst:type:fee. 
- Active negotiations: count u16 at292252 max250; start84002, stride833; PID+0, stage+2 (1/2 pending,3 contract), club u16+7 and date+9, 165-byte repeat per club, active count byte832 max5. Only matching managed club and valid effective date; don't trust stale slots beyond count. Current public uses own negotiations. 
- Craig Davis pending approached, not yet contract. User controlled another offer then withdrew so manager wouldn't be misled. Nathan Murray competing approaches, yellow on UI. Interested club proxy supported by Paul Stephenson (York, Farense) and Isiah Rankin (Burnley,Bury,Shrewsbury); user considered 3+ enough, not which clubs. Competing firm bids still incomplete, manager only own visible stages and live offer message. No history of hidden rejection. 

### FXDATA fixture calendar & MCHFAX saved reports

We initially scanned plausible MCHFAX records with no reliable fixture association; wrong/stale games and cup omissions. Then decoded link and completion marker. Key decision: calendar-linked reports rather than stored-array appearance or status bit alone. Club schedules individually visible, next five for controlled club sufficient; completed results available to players across ALL competitions.

- FXDATA Recomp size1631884. First calendar dates q=2516,4201,… <580000, stride1685; preceding 120×14-byte records start q-1680. Header pattern 831+1685*n; code skips early block. Multiple copies/other areas not safely decoded. 
- Fixture14 bytes: competition0, round/leg1, home u16+2, away+4, venue+6, status8, report ref u16+11 (one based), completion13. Upcoming: status1, ref0, complete0, correct club, distinct and valid teams, venue=home, date>=now, sort five. Cup reschedules handled by actual current date. Neutral ground/home mismatch and future season/promotion not yet tested. 
- Completed: **f[13]==1**, index=u16+11 - 1 valid; report first6 bytes equal fixture first6, matching valid distinct IDs, date<=now; score consistency. f[8] not reliable completion (1,5,9,13,17,21 etc). Earlier league-only restriction omitted cups. Report slots may be reused across seasons, first calendar coverage not fully verified. IDs run:season_start_year:index, history merge preserves prior rows; inspect rollover. 
- MCHFAX fixed2183, 16000 capacity. First u16 comp plus round/leg<<8, e.g. League Cup leg2 270 (14+256), Windscreen Shield round3 783 (15+768). Home u16+2, away+4, venue+6. Final8/9, HT39/40, regulation41/42, cumulative extra-time43/44, shootout45/46; unused FF00. Old final==regulation test excluded ET York 2–2 normal → 2–3 ET. Current completed_score validates normal/final <=40, tied normal and extra==final increasing for ET; valid tied final and non-equal penalty pair for pens; unknown optional phase marked unknown. Home_goals/away_goals exclude shootout kicks, winner from valid penalty counts. 
- Chesterfield League Cup result 3–2 Chesterfield, HT Doncaster1–2, earlier manager missed/incorrect match link. Use fresh saved fixture date/IDs and published results for verification. 
- Comp IDs known 14 League Cup,15 Windscreen Shield,19 English D1,21 English D3. Unknown numeric in results, Unknown competition in upcoming. Extend only verified names. 
- Team stats side0/1: shots on55/56, off57/58, free59/60,corners61/62. Shots=sum on/off.
- Player blocks63 home,879 away, stride51 ×16 slots each. Current historical performance CSV includes rating1–10 and player stats, but not incident times/status/red/injury; historical event extension remains. **Separate from live decoder, which does report incidents.** Goal tail 4-byte event groups partly corroborated, not full map. Do not invent markers. 

## 7. Live match memory — evidence, data, phases and selection

### Research journey and current architecture

Originally considered OCR for match stats (many pages, low resolution, columns easy to misread), then temp game files. Save only changes at main screen; active match in process memory. Cheat Engine read-only scans for distinctive condition values and match stats (one candidate ending 63D tracked change to83 at minute65, failed after restart). "TPK" joke: total party kill when all addresses died. Absolute addresses are not persistent or inherently timestamped. Multiple copies from rendering/underlying state and old screens coexist. Don't use prior process's absolute addresses.

Collected labelled halftime.bin, minute65.bin, blindtest.bin, fulltime.bin, corresponding screenshots and CE tables. User confirmed 100% blind-test halftime score/player/stats. Full-time memory same 2183-byte report as saved MCHFAX. Used save2/Torquay–Scarborough so pilot unaffected. Current tool derives next fixture from latest complete save rather than hard-coding opponent; club/slot still pilot-specific.
- Reads GNDATA/FXDATA/TMDATA/PLDATA/MCHFAX from one stable source (manual/auto; GNDATA mtime); computes save_fingerprint SHA256(GNDATA+FXDATA), fixture signature <HHH (comp|round<<8,home,away). Reject raw matches already present in saved reports. 
- Validates size, venue, score<=40, plausible rating/condition, unique 11 starters each side, valid players, activity. Roster membership support particularly for end-regulation and ET (>=8 actual XI IDs from expected roster). WindowsMemory via ctypes read-only region scan; re-read candidates to detect changed bytes while paused. No game writes. 
- Research capture uploads raw candidate/metadata/manifest only to research repository; manager only decoded confirmed current report. --dump implies offline/no upload; --no-upload writes local; --context-bytes 0–8192 research only. Research manually invoke cm_capture.py research --slot 2 --club 717, check current script/paths. Never turn on production captures in research save.

### Live match player blocks (51 bytes per slot)

| Offset | Meaning |
|---:|---|
| 0–1 | u16 PID |
| 10 | 0 unused, 1 sub off, 2 injury/replaced, 3 sent off, 4 injured awaiting intervention, 5 starting player active, 6 active sub |
| 11 | minute on (0→null) |
| 12 | minute off / incident (0→null) |
| 14 | yellows |
| 18+20 | passes total, 19+21 completed, 20 key |
| 22+24 | tackles, 23+25 won, 24 key |
| 26+28+30+32 | headers, 27+29+31+33 won, 28+32 key |
| 34 | shots |
| 35 | shots on target |
| 38 | goals |
| 39 | assists |
| 40 | runs past opponents |
| 44–45 | condition u16 /100, integer floor |
| 50 | rating (0→null) |

Verified status3 Richard Walker sent off against Barnet 10 Sep 1997, minute47; can't infer straight red vs second yellow. 4 pending vs2 handled injury; event minute from byte12. Report includes pending_managed_club_injuries (only status4 own club), managed_club_red_cards (historical within current match); current stop reason red not independently identified (could be old). Manager may infer from context; don't call all past red cards current trigger. Shirt number implicit slot+1. Goal event tail candidate 4-byte groups with shirt/minute; only some labelled examples, not reliable enough to publish all. Captured historical full-time data can be enriched later after validating code interpretation.

### Candidate ordering and ambiguity

Earlier error "CAPTURE FAILED: 2 distinct active candidates (2 unsaved candidates total)" (Barnet 10 Sep). User saw identical match or later stats, requested prefer larger cumulative values without redundant confirmation. Current choose_manager():
- byte-identical hash dedup; reject saved copies; equivalent decoded manager data interchangeable even if unknown bytes differ.
- if candidate cumulative team counters (score, shots total/on/off, free kicks, corners) all >= other with one strict improvement, prefer. If team counters exactly equal, compare player counters only identical slot/player/status/minute-on/off and HT score; all counts nondecreasing with at least one improvement. Do NOT use condition or rating because can rise/fall. This is evidence of progress, not absolute timestamp.
- If distinct conflicts remain, show candidate details and require current-screen match. If activity absent/none valid, no publication, no F9. 
- Probe currently prints diagnostic JSON/candidates and prompts correct one; older code failed "dict() got multiple values for keyword argument 'red_cards'" after confirmation—duplicate kwargs fixed in later variant. If encountered, confirm installed version, not invent new capture. 
- ET requires more conservative confirmation because final regulation records and stale 90-min copies can be present; unique candidate alone not proof phase.

### Clock breakthrough, conventional times, ET

Numeric clock field never found reliably (considered float, half-specific local clock1–45, minutes/seconds, timestamps, game date). User found rendered **From <stadium>- 4 mins** and **Half Time** text remains active throughout match and even EOM/brief post-match board "Good result" screen, then disappears. Two copies frequently agree. Search expected stadium from TMDATA s[6], not absolute pointer; suffix terminator NUL or @ render code. Optional nearby rendered date only if both team names present. Re-read and require matching labels across copies; reject invalid earlier clock than incident minute (allow one minute boundary) and disagreeing/wrong date. 
- numeric0–130 min; known 0–44 first half,46–89 second; boundary/ET numeric phase not independently verified. 
- Half Time→45 HT (conventional minute, not numeric actual clock reading)
- Normal Time / Ordinary Time→90 EOT (user confirmed exact "normal time")
- H/T Extra Time→105 ETHT, conventional.
- Full Time not live F10; main save completed report. ET end/penalty shootout live screen not yet tested.
- Legacy clock_and_incidents_decoded=false remains in latest.json common schema. Use separate match_clock_decoded, injury_indicators_decoded, red_card_indicators_decoded, clock evidence. Don't read false legacy field as everything unavailable; later schema cleanup worth considering after testing compatibility.

26 Nov York City v Doncaster, Windscreen Shield comp15 round3 raw783, IDs734/636: at normal time 2–2, old scanner accepted only FF00 live marker at41/42; regulation marker0202 caused zero active candidates. Probe showed York 5 shots(2 on),5 corners; Doncaster20(9 on),8 corners. Correct XI matched. At H/T Extra Time correct candidate2–2, York6 shots(2 on),6 corners; Doncaster21(9 on),9 corners, plus older 90-min copy. Older probe rejected user text H/T Extra Time after confirmation. v1.8 supports both transitions: tied regulation record with roster and observed EOT; at ETHT consider live+marked candidates, compare against prior verified EOT snapshot for same fixture/save; allow retained regulation score even after later goals only if prior report corroborates. Require manual if progress not independently established. User reported successful ETHT after update; end ET/shootout untested. Separate completed exporter ET score rules fixed York 2–3 result. 
- Normal F10 should only be required at allowed match stoppages. Live match JSON must not be interpreted as latest saved result just because present; 28 Feb Exeter snapshot stale as of 7 Mar.
- Next goal-event timestamp, final ET/shootout and ambiguity handling: wait for naturally occurring examples. Avoid reopening solved numeric clock search unless a real failure warrants.

## 8. Contracts, asking prices, news and board confidence

### Contract capture v4: actual selected player + editable terms + request

Early wage float scan found six addresses surviving tab switch. Scanning different players and stopping at manager options vs actual negotiation showed values from underlying UI screens; three surviving player-ID addresses appeared to correspond to contract three tabs (hypothesis). User elicited free transfer contracts without visiting normal profile to test selection context. Static absolute addresses failed after restart; "CONTRACT CAPTURE FAILED: 0 plausible contract buffers in 19 large allocations". Stable module-relative pointer validated across two restarts instead.
- Static anchor P = dereference 8-byte pointer at cm9798-game.exe+0x54E628. Logical base=P-0xC040; PID u16 at logical base+0x1A120BA = P+0x1A0607A; offer at logical base+0x1A47CF8 = P+0x1A3BCB8; distance0x35C3E. Code checks PE image size38,543,360 and timestamp1520090724. Old module+546444 selected-player candidate not robust for newly approached transfers. Do not extrapolate across builds.
- Offer raw22 bytes: f64 wage0, padding8…10 zero, expiry date11…13 (June), flags14…21 same eight bonuses/clauses provisionally, **promotion/big club verified live**. Valid integer positive wage <=£1m, expiry within saved year+9, flags 0/1. Re-read pointer, terms, PID. 
- Default Basic Details initially requested wage unless board caps it. Mark Birch demanded £12,000 p/w to June 2004, board ceiling £800, editable initial £800. Essential to distinguish demand and cap. v4 renders description search by selected player name and parses actual request, expiry, cap, optional allowed length (1–8 years example), operator confirms current screen. If multiple dissimilar copies choose. If not found, manual exact actual demand/ceiling/year. No capture on wrong tab.
- contract.json includes initial_offer_weekly_wage_gbp, initial_offer_expires, requested_weekly_wage_gbp, requested_expiry, compatibility requested_*_estimate fields (confirmed values now), board_maximum_wage_gbp, requested_wage_exceeds_board_maximum, duration bounds, raw flags/verified names, source and capture time/save date. Unknowns not fabricated. 
- v4 package README tests exact Birch/Taylor screen texts, duplicate/ambiguous hits, chunk boundaries, manual fallback, separation of terms. Offline validated, universal live layout not guaranteed. User prefers adjust when atypical flags appear rather than research every possible clause upfront.
- Relevant dumps wage400.bin/wage350.bin/wage200.bin, duration.bin, promnobc.bin, bonusandc.bin, offer.bin. Contract research packages/26 Dec screenshots. Bonus/clauses not editable, only definition views. Board limit often secondary but critical when request exceeds it. 

### Asking price: v7 plus standalone renderer fix

Lee Warren ID2634 UI displayed £40k listed despite £180k actual estimated value, £210k board maximum; editable £180k (24 Jan). Current saved CSV valuation is listing price for listed players, not fresh estimate. Manager requests individual current Asking Price screen when necessary (human visible by changing price), not hidden estimate formula for thousands of players.
- F11 A on actual selected own player's Asking Price screen; body "'s estimated value is £..." with cap; render heading/date/Asking Price amount. Initially parser expected label adjacent to amount. Real Warren renderer has minus-button field: Asking Price@229176-@244176 £180k@. Standalone fix accepts optional -@ plus coordinates. If missing don't substitute estimated value. 
- Confirm screen/player/terms; manual fallback. Immediate queue upload; separate dated asking_price_observations.json per PID and latest decision. CSV saved_valuation_kind, saved_listing_value_gbp, last_observed_estimated_market_value_gbp, last_observed_board_maximum_asking_price_gbp, last_observed_editable_asking_price_gbp and date/time. Stale observation not current value. 
- Automatic Ask Price setting discovered by user and manager adopted (see DR197/200). Human cannot see exact board minimum, finance influence hypothesis only. User experience no great benefit from reducing reasonable price to attract interest. Provide factual option, not decision advice.

### News listener design: capture rendered screen, not decode all hidden news

Need passive news without F11 each screen, immediate actionable item with amount/options. OCR less reliable for columns and decorated background, renderer strings already readable. Earlier experiments:
- Simon Ireland transfer request: scanned PID, many candidates that survived profile tabs/manager options but not actual answer. E.g. module+57A978 did not survive. Next four heap addresses 1ECC40950E6, 1ECC418D350, 1ECC418D394, 1ECC418DA40; cm_ui_research.py controlled before/after; candidate 1ECC418D3A8 captured subsequent news. 
- John Young appointed exact heading lower-case failed, "John Young Appointed" succeeded, matched Torquay appointment text; user wanted unique case auto-select. Need exact current spelling/case and both heading/body. After restart calibrate. Absolute addresses from old process not stable. 
- News heading/body deltas 1000 commonly, 1200,1399/1400,1800. v11.1 LAYOUTS page offsets: {0x440:(1000), 0x790:(1000), 0xA0C:(1000), 0xA10:(1000), 0xB68:(1200), 0x920:(1399,1400), 0x3B4:(1800,)}. PAGE4096 plus calibrated offset, near pages. User reported Dion Dublin signed heading25D0EDF5B68 body25D0EDF56B8, render/board region25D0EBB4EFD. Hoddle agreement missed unsupported page offset. These are examples, not reusable absolute addresses. 
- News body often does not include fee. Separate renderer heading/date/Cash Offering field with @ separator + coordinate numbers and £0x9c/0xa3. Validate date/weekday, exact title, parse shown k/m abbreviation as displayed amount, not hidden precision. Render fast-path allocation-relative page **0x18C4000**, hint only; learn a limited number of verified process-local pages; fallback scan. Exchange terms not decoded. 
- Same heading e.g. "Approach For Gore" may recur from different club/amount. v9 separate-heading/body recovery and rendered hints, v10 competing/revised bids, v11 recognizes past-tense "made an offer" and final stage. v11.1 direct sample 23 Feb Rotherham final screen heading page0x440/body0x58, delta1000. Exact message "Rotherham United made an offer for Ian Gore. Please accept or refuse the offer." £190k. Final stage Accept/Refuse only; ordinary or revised offers include Consider. User suspects final repeats unchanged amount, but don't blindly use older price from other bidder. If missing, manual operator confirmation; never present carried-forward assumption as verified. 
- Errors before latest fix: "Known heading/body layout not found. Existing listener calibration retained", "No verified heading and body text found by the separate-string search", first words/manual prompt; fee sometimes missing on news even if title found. v11.1 source replays exact layout via synthetic memory, still test new variant in live Windows. Latest Gore agreement automatic upload demonstrates core mechanism works, not every layout universal.

Listener current architecture:
- cm_news_listener.py starts embedded in scouting CMD, 0.12s poll, PID+creation identity and heartbeat 3s, lease prevents duplicate worker. Local SQLite WAL queue at C:\CM9798Tools\local_captures\news_listener\queue.sqlite3, state/events/decision_details/requests/embedded_listener. Dedup passive by digest within run+session; separate actionable records. No live game writes, no networking in poller. 
- Passive captured events queued for next save/F8/confirmed immediate decision; do not stop for every story. At recognized stable actionable event (explicit transfer agreement go-ahead with known fee/free, player list-transfer request, verified offer body with unique stable cash) auto requests immediate upload. Console shows DECISION DETECTED then DECISION UPLOADED after successful push. Record source decision, automatic_decision=true, operator_confirmed=false. F9 only after confirmation current screen/remote publication. Prior queued events not automatically reclassified on restart; F11 current if needed.
- Scouting watcher stages scoped JSON history and latest batch/decision; updates board/asking catalog; Git commit, push and acknowledgement only on success. Request priority before new bulk export, cannot interrupt already-running push. User sees CMD feedback and knows listener active. 
- F11 menu choices Y/number current, R exact recalibration, O find offer, M manual, C contract, A asking price, B board. If inactive exact heading (or manual). Unique verified amount no redundant prompt; no queue-or-upload for real decision (always immediate). If ambiguity/missing use operator entry or cancel to avoid false information. Separate-string fallback doesn't re-calibrate passive listener; calibrate on next ordinary item. Check listener after restart/error. 
- Board Veto message "The board have refused to sanction the transfer of ..." parsed directly v6, including Lee Warren/Plymouth £33k even if heading unknown. Generally passive because confirms outcome. 
- Automatic listener recognizes text but prior screens may survive; observed values not guaranteed current. Do not auto execute game action. As more cases occur, capture current screenshot plus diagnostic before leaving, add exact repro, patch minimal feature.

### Board confidence

User monitored shorthand bc less than satisfied, sometimes board disappointed with league position despite improving. May update monthly/periodical board meeting, user planned report changes official news separate from manual checks. Numeric hidden candidate TMDATA+44 u16 correlated about eight Doncaster observations around5000, Torquay 2281 disappointed; +163 performance candidate and +30 constant5000 unreliable. Finance/cup/season timing could matter, not just league position. No verified numeric formula. 
- Current board text prefix The Doncaster Rovers directors are ... with your overall performance as manager. Parse full financial position, instructions, last month P/L. F11 B official current report, listener can detect; board_confidence.json contains exact text fields, latest observation UTC and confirmation, optional game_date often null. Older report may linger, refresh UI if discrepancy. 
- Do not equate one-off "Good result"/news disappointed position with overall board confidence. User decided official overall review sufficient, omit mundane position commentary unless actual relevant actionable news. 
- Current verified remote board pleased/excellent and £102,022 monthly profit. Numeric mapping research lower priority than reliable visible text; finance discrepancy high-value next test. 

## 9. Raw transcript logging, continuity and avoidance of context loss

User wants exact visible dialogue not manager summaries. Shared chat link not live, other chat private; asking manager to write transcript on GitHub required permissions. Chose independent Tampermonkey logger instead so manager doesn't need write access. Record own visible user/assistant turns with text+HTML, not hidden model analysis. Browser capture may miss unrendered/virtualized or tool/attachment content. Preserve monthly checkpoints only as additional aide. 

- Original share link https://chatgpt.com/share/6b28c4f6-f0f4-83eb-99ae-d4b5cb3e32d0 historical, not live. Initial DevTools document.querySelectorAll('[data-message-author-role]').length returned0; inspected main frame; found elements data-content-search-unit-key, suffix role. Completed assistant ancestor data-talvt-turn-state=complete, body data-response-body; user data-markdown-text-tone="user-message" or data-user-message-bubble or element fallback. Initial six messages exact. Missed final user instruction fixed fallback; recovered message can append out of chronological order because merge preserves ID insertion order. 
- Historical cm_manager1.user.js v2.0 attachment contains **old** original ID and lacks later fallback. User edited live script; don't reinstall outdated copy. Latest cm_save_sync receiver explicitly continuation chat ID 6b34b942-9828-83eb-8d98-7553184983f2, bind 127.0.0.1:8765, POST /manager1, X-CM-Token matching locally (do not print/commit credentials gratuitously). Validate ID/roles/size<=20MB. Merge by stable msg ID, atomic replace, commit every15s/force sync. Separate transcripts/manager1_part2.json preserves original transcripts/manager1.json. Browser polls every5s, sends changed data, waits HTTP200, Tampermonkey menu check status.
- Future new chat update whitelist chat ID, output path and any matching local token, don't overwrite past parts. Consider capture multiple whitelisted conversation IDs automatically later; not implemented. Watch DOM selector changes. During handover connector attempt returned404 on part2, so verify local path/logger/HEAD/push, not proof missing. 
- Original manager 509 turns hit context limit (DR211 plus unresolved new info). New conversation has manager handover and transcript, continuing same tenure. User experienced old development conversation becoming unwieldy and felt like losing colleague, not replacement. Branch loading ~20 min in app, browser worked; account data export might take days. The branch retains extensive messages/file metadata, not guaranteed every past message/tool output. Maintain rolling developer handover updated before hard limit. Future handovers include current source, verified/provisional maps, operational state and exact next task; no unnecessary re-reading giant histories.
- User originally accepted public research repo for development convenience. Before real competition review privacy, repository access, manager isolation and transcript permission. Avoid real credentials, unrelated personal chat or unconstrained memory dump exposure. Manager access limited to scouting. 

## 10. Failed approaches and practical history worth remembering

- Standalone community database analyzer/exporter search incomplete. CMFind exported player age/CA/PA, not all fields; CMX16 and editor useful for validation, not universal solution; compiled tool disassembly not necessary when known save deltas suffice. User frustrated no published full binary mapping. Retain actual discoveries so no one starts over.
- Public Google Drive folder and individual Drive file, Jottacloud shared link: user's incognito browser access worked but assistant fetching raw files unreliable. GitHub chosen version history/delta/sync and text. GitHub Desktop manual upload inadequate; installed CLI, configured origin, test commit succeeded. Base64 tiny GNDATA experiment for binary access; not viable bulk. If connector lacks file bytes, narrow attached raw file or local diagnostic instead. 
- Windows command-failure examples pasted multiple lines concatenated: git add test_base64.txtgit commit -m ...git push, unknown switch m; cd /d C:\CM9798Toolspy -3 ... path missing. Provide commands individually (or explicit &&). To open cmd in File Explorer type cmd in address bar Enter. Python alias not found before installing Python, py works.
- OCR test Tesseract installed on game screenshot, small bitmap+text against images generated garbage header but Paul Wilkerson free-transfer question readable. Considered grayscale/resizing, single-color background, layout-preserving ASCII monospaced text, OCR bounding boxes, stitch screenshots into single image, Windows active window screenshot Alt+PrtSc, Paint preprocessing and AHK copy/paste. User wanted location preserving relations instead of words with printed coordinates. Did not complete comprehensive OCR because direct save/memory works for most fields. Fallback manual question/screenshot for rare unsupported decision is fine. 
- Numeric clock scans and unique condition absolute address dead on process restart. Render stadium+clock works. Repeated memory record candidates require monotonic counter comparison or confirmation, not address order. Old F11 research hotkey replaced by live decisions. Contract large-allocation scan failed, static pointer fixed. News absolute offsets and one heading/body spacing failed; session validation and multiple layouts. 
- Earlier elaborate pre-match if/then playbook (before live snapshots) largely unnecessary now; don't require manager to specify instructions at arbitrary times it cannot intervene. 
- Manual OCR reconstruction bogged down due excessive work on garbled parts/TOC/pagination. User asked skip installation memory requirements for 30-year-old game, TOC, unnecessary page structure, fill intelligible gameplay gaps best-effort, mark uncertainty, process chunks if needed, if stuck say why and deliver completed section. Same repaired file for everyone. Manual_repaired.md generated and manager read. Preserve it rather than rescan; not guaranteed verbatim original. 
- Previous assistant many times said "will process" rather than actually doing work, asked repeatedly to proceed. This frustrated user. Work within same turn, run analysis/tools, report actual result; no false background processing claim. User prefers no superfluous manual tasks, no redundant confirmations when data clear, no overwork inconsequential differences.

## 11. Established collaborative style — as important as the technical details

Richard is not just asking for isolated answers. We have been building the system together, often with Richard operating the Windows game while the assistant analyzes saves and writes tools. The user explicitly described a context reset as like a colleague returning from a long vacation. Keep the relationship and learned preferences: assume shared goals and use this background, don't treat him like a stranger or ask him to rediscover everything.

- **Action over repeated promises.** When the user says "go", "do", "execute", "proceed", actually use the available file/code/data tools and perform the next logical step. If unable to access bytes, say exactly what blocked you and provide the smallest practical action. Do not respond with a promise to process in background, then need another turn to start. Avoid multiple rounds of unnecessary permission to continue routine analysis. User frequently asks "what do you need from me?"—if nothing, do work now. If genuinely needed, give a specific player ID/name, fields, save snapshot, screen or exact command; don't vaguely ask for more data.
- Follow user's actual observations: he has extensive game knowledge, notices quirks and corrects assumptions (goals scored tiebreak, only main screen saving, loan parent, 2 visible positions, clause non-negotiability, five active offers, actual result HT etc.). He may propose plausible hypotheses; test them rather than dismiss or convert to unquestioned fact. He likes helping with precise experiments, not repeatedly checking dozens of fields by hand.
- Maximize automation, minimize repetitive clicking or typing. Windows hotkeys and small scripts preferable; use existing Git watchers and current batch files. If solution asks for repeated affirmations on known unique values, remove redundancy while preserving meaningful checks. If rare case unsupported, a manual fallback is better than blocking experiment; capture example and fix when it next occurs. Don't spend an hour locating a decimal boundary that changes nothing for manager.
- Step-by-step for operator-side unfamiliar setup; one command per code block/line to avoid concatenation. For replacing tool, provide downloadable complete source or small ZIP with clear which watchers stop/start, exact destination, unchanged hotkeys, and what success console line appears. If user requests just AHK text and sufficient, give short copyable code. Prefer not to add unnecessary extra hotkeys. Keep old filename to replace, not dozens of confusing aliases installed at once.
- Use measured, minimal tests: before/after file delta, visible screenshot value, narrow memory dump. When uncertain, try in save2 or offline fixture data, don't contaminate real pilot save with fake approaches, transfers, or training. If intentionally altered save to test a field, undo and resync before manager sees it (as with Craig Davis approach test). Maintain labels real-world UTC versus in-game date. 
- Manager communications are separate from developer discussion. User delegates message generation so format consistent and copyable in a block. Avoid suggestions that nudge tactics or recruitment unless user explicitly decides pilot knowledge intervention; technical rules factual, strategy manager's own. User specifically removed predictive/logical conclusion sentence when wanted manager infer. Only tell manager new relevant info or changes, not our admin hypotheses, hidden data or commentary about performance. 
- The operator likes shorthand (prom, bc; "bc less than satisfied"; "updated", "HT", "done"). Decode based on context; if ambiguous ask just necessary clarification. He doesn't want repeated use of his name in normal replies. English used in this project, some Norwegian Windows error messages; practical clear language. 
- During active research updates: if expensive, give real progress and concrete findings instead of silence. User has asked why scanning manual slow and suggested limit difficult passage time to30s, deliver partial. Apply lesson to tasks generally: don't overcomplicate. When long analysis genuinely necessary break into useful checkpoint, not pretend background. 
- Be frank about errors, unknowns and model/tool limitations. We can often infer from files but not always inspect user's live Windows process, and GitHub fetch limits have changed between tools/chats. No false claim of seeing latest upload; verify date/hash/source. Distinguish source code semantics vs verified live. Keep user informed of how to validate after install.
- Keep the experiment fun. Richard enjoys the emerging narrative and unexpected AI choices. Comment privately to him about surprising trends when useful, but don't push manager to optimize artificially. He wants to observe independent reasoning, not win personally.
- When close to context limit, update THIS developer handover and give downloadable revision **before** final planned transition; exact remaining context may not be visible. Manager separately writes own monthly checkpoint. Preserve underlying source, transcripts, known reproductions and uncertainty. Next conversation should be a returning collaborator informed enough to proceed without repeated exposition.

## 12. Prioritized outstanding tasks and tests

This is a living backlog, not a promise to immediately implement everything. Pilot functioning and many edge cases only need testing when they naturally appear. Avoid disrupting a good manager season. Prefer fix observed incorrect or missing *visible* data; not reverse-engineer every hidden value.

| Priority | Task | Status / next evidence |
|---|---|---|
| P0 | Ensure fresh manager situation after 7 March save; concise changes-only instructions | v12 published, current saved data newer than Feb28 latest live snapshot. Confirm exact current game screen before notifying. Check manager part2 transcript and current last DR decision, not DR211. User's last request before branching: manager verbosity limit. |
| P1 | **Finance income mapping discrepancy** | New during handover: £190k-sized difference between official monthly report and exporter. Check same month, inspect all 10 doubles of Doncaster record at blocks467/547/627 and adjoining data if needed, compare actual finance screen + transfer history; patch only corroborated category/period. Details below. |
| P1 | News repeat/final bid live confirmation | v11.1 exact screenshot layout replay offline; wait next final/changed offer, compare title/body/bidder/current fee/options. F11 manual fallback if unsupported; need actual screen current + adjacent dump if mismatch. |
| P1 | Ineligibility codes: international duty and cup-tied | Not mapped; ask on first actual example. Compare before/after player records vs known suspension/injury fields. Don't arbitrarily mark availability. |
| P1 | Suspension countdown & overlapping/competition-specific bans | v12 dual flags works and Norfolk decrement now observed. Continue check Davis/Norfolk after next eligible matches, cup ban scope if occurrence. Don't make new patch until evidence. |
| P1 | Transcript continuity | Verify part2 file actually captured last manager messages; remote 404 not decisive. Update logger if chat ID/DOM changed, preserve part1. Monthly manager checkpoints. |
| P2 | Manager cannot see new report / stale latest event | Check GitHub path/access/ref, game_status, capture ID/date/fixture, actual CSV current. Manager may have stale retrieval/cache. Distinguish publisher failure vs model retrieval. Provide exact relevant file link if needed. Consider a current-event/status manifest only if it materially reduces decisions/errors across AIs. |
| P2 | F10 auto-switch to exact manager window & F9 on success | User requested. Not proven implemented. Inspect actual AHK/batch first. Need hard success exit code + publication, select configured chat/window, no accidental send on failure. Keep user choice to simply F9 manual if less effort. |
| P2 | End extra-time / shootout live support, arbitrary phase ambiguity | Regulation/ETHT works, fulltime saved. Capture when actually occurs, verify clock text and report offsets. Current numeric boundary unknown. |
| P2 | Historical report coverage and incidents | All linked competitions supported, 2607 current links; validate season rollover/slot reuse, cup labels/neutral fixtures/fixture-only rows, ET/pens match outcomes. Historical player timing/red/injury not exposed even though live decode known; consider adding only validated match status and event fields. |
| P2 | Board confidence | Exact visible text capture works; refresh on real official report, don't overanalyze hidden numeric candidate. Confirm month profit discrepancy. |
| P2 | Asking-price and contract unusual layouts | Standalone ask renderer fix and v4 contract; test unusual clause, wage cap, expiry, changed price. Screenshot + narrow dump if fails, preserve manual. |
| P2 | Source version consolidation | Produce a single known-good install bundle, semantic schema/version manifest, integrate simple offline regression tests from known binary snippets, verify hashes and imports. Preserve latest standalone sync and price fixes. Include current user's actual AHK/batch. User didn't ask to install this yet. |
| P3 | Generalize managed-club/slot/run config | Many hardcoded 636/doncaster-pilot-1, news BOARD_PREFIX, save1 path, own shortlist/finance. Parameterize with one config per manager, isolate repos/working dirs/queues/Git markers and local receiver routing. Validate other save2 club and after season promotion. Do not leak between AI clubs. |
| P3 | Reduce Git/public access fragility | Scoped commits, stable snapshots, coordinate F10/F11/bulk publishing, retry/push confirmation; consider single publish worker, visible age, stale-data flag, trim raw history/private archive if necessary. No force pushes without reason. |
| P3 | Fair tournament DB and sandbox access | Clone statistically equal clubs/squads, randomize names, verify attributes/contracts/infrastructure/balance. Decide models/tier, source rules, test free-tier retrieval, independent logs and model identity. No raw hidden data access for competition. |
| P3 | Stream content / metrics | Keep raw transcripts, episode narrative, monthly manager interview, match/decision timing, number of clarification prompts, resources, outcome points/promotion/financial trajectories. Determine schedule/channel after reliable pilot. |

Potential low priority: date joined vs contract renewed, country mapping outliers, interest exact clubs 3+, transfer exchange terms, manager job changes in MGDATA, goal-event tail and obscure clauses, static club popularity ranking. Many don't matter to manager right now. User prefers no sprawling checklist just to fill all bytes. 

## 13. Exact next development step

**Resume the pilot administration at the current saved-state boundary and verify the new financial discrepancy.** The previously pending suspension fix is already reflected in remote March7 scouting data: Norfolk/Davis statuses corrected, Norfolk has decremented one. The immediate manager-facing communication request is changes-only; ensure that instruction remains active, but don't unnecessarily send stale match/transfer prompts. No need to reinstall v12 on the assumption it wasn't deployed.

The finance investigation is my proposed next technical step, based on concrete new evidence during this handover, not an earlier explicit instruction from Richard to change the current script. It is important because the manager has been unusually concerned about wage expenses and could rationally make wrong decisions with sale proceeds omitted.

1. Read current scouting game_status.json, finances.csv, board_confidence.json and recent transfer_history.csv (or local latest files) and establish game date, whether current last month is February, and whether the board report belongs to that same period. At handover these were on 7 Mar: board £102,022 profit, last-month exporter -£87,977.02, difference £189,999.02, Gore £190,000 departure. If game advanced, use the March 7 research save revision or local backup/history. Do not change game to reproduce unless needed.
2. Administrator obtain **TMDATA1.S16 from the corresponding March7 research save** (not manager CSV or old save3). Use exact known authorized file transfer/connector if supported (large binary may be unavailable); if not, ask Richard to attach only TMDATA1.S16 or run a tiny read-only diagnostic to print Doncaster body. Use current record parser (7 length-prefixed CP1252 strings, body1466). Record index636. Print each of ten doubles at bases467, 547, 627 including skipped index4. Compare exact current balance f64+87. If needed inspect previous same-month save and around blocks for transaction totals.
3. Ask Richard for one actual Finance screen showing last month (February at March7), if not already recoverable. The relevant question is exactly which field contains player sales and whether board monthly figure matches after accounting for sale. A screenshot of current/last-month/season tabs if readily available is valuable; don't ask for all players or per-match stats. Compare known £190k delta plus prior £600k Hamlet / £160k Hoddle separate sales if visible and appropriate month.
4. If and only if supported, patch current v12 cm_scouting_export.py finance_rows mapping/categorization, preserving all prior fixes. Update limitations about provisional period/totals as needed. Regression tests: known month and period rows, balance, sign, gross sale, board report rounding; v12 suspension active/upcoming/cleared and completed cup/ET, news imports. Deliver small package/complete file with precise install: stop start_cm_export, overwrite only intended file, restart; no game/research sync restart needed if same coordination.
5. Verify fresh published finances.csv and game_status revision, confirm manager update if material as factual correction ("Financial export corrected: previously omitted/mislabelled player sales; refreshed data now available"), no recommendation to change transfer strategy. If not enough evidence, report exact raw values and discrepancy, avoid guessing, leave current data explicitly provisional and continue pilot. 
6. In parallel or after, verify current manager part2 transcript/last instruction and monitor actual next decision. If user is on matchday/midmatch, handle required F10/F11 decision first rather than delaying play for research. If no financial bug proven, next naturally occurring issue is final-bid or eligibility evidence. 

Suggested minimal offline diagnostic (read-only; use actual known current file path, do NOT run against wrong save):

    from pathlib import Path
    import struct
    from cm_scouting_export import records
    p = Path(r"C:\GitHub\CM9798-Research\save1\TMDATA1.S16")
    i, names, r = next(x for x in records(p.read_bytes(), 7, 1466) if x[0] == 636)
    print(i, names[:2], "balance", struct.unpack_from("<d", r, 87)[0])
    for base in (467, 547, 627):
        print(base, list(enumerate(struct.unpack_from("<10d", r, base))))

This imports current exporter (which imports news listener); if dependencies unavailable on diagnostic machine, standalone copy of records() suffices. Do not alter bytes. Confirm save date with GNDATA3-byte offset3 / game_status, as local tree will advance. For an old committed snapshot, git show exact revision path in binary mode via Python subprocess (don't use PowerShell > on binary output). If using the March7 tree hash in git, note source_revision is **tree at save1**, not full commit, so path resolved directly as tree:file or locate corresponding commit. 

## 14. Files that should accompany this handover

Keep this list with the next conversation. It is not necessary to upload everything every time; latest source + current save/diagnostic for the task is normally sufficient. The actual historical source artifacts named below existed in prior chat file metadata and key ones were recovered during this handover. IDs are historical attachment references for retrieval, not promised future-accessible URLs. Prefer original exact files, not free-form recollection. If unavailable in new chat, user can download from old conversation/library and attach or provide the installed C:\CM9798Tools copies. Do not copy administrator files to manager feed.

**Essential administrator source bundle (latest independent overlays):**

| File name | Why | Earlier attachment file_id |
|---|---|---|
| CM9798_Suspension_Fix_v12.zip | Latest cm_scouting_export.py + README | file_00000000b5d49210be57fc75771f80c2 |
| CM9798_Final_Offer_v11_1.zip | Latest cm_news_listener.py + README | file_000000001fdc91f492a077e66b1d6797 |
| CM9798_Match_Exporter_v18.zip | cm_capture.py + cm_match_probe.py | file_000000003f0491f484a13b04cdb16842 |
| CM9798_Contract_v4.zip | cm_contract_capture.py | file_0000000004ac924390979308200290a0 |
| CM9798_Asking_Price_v7.zip | cm_news_probe.py dependency; older source for reference only | file_00000000fa9491f4bd850b6baf2891e1 |
| cm_asking_price.py (standalone later than v7) | Actual patched render minus-button parser | file_0000000089a891f487225790bd09eb64 |
| cm_save_sync.py (latest standalone, part2) | Current parallel sync and transcript recorder | file_0000000085709210acb4bdc9fa189326 |
| Actual installed AHK, current start_cm_sync.bat, start_cm_export.bat, capture_manager.bat, capture_decision.bat and any new F8/F9 script | Operator workflow; old package hotkeys not authoritative | User local Tools folder; earlier batches below |
| Actual current Tampermonkey script for manager1 part2 | Need latest ID and selector fallbacks | User Chrome/Tampermonkey; old cm_manager1.user.js is NOT current |
| Latest save/scouting data, plus current manager1_part2.json | Verify current game and decisions | Research/scouting repos or narrow attachments |
| HANDOVER.md | This developer continuity file | New downloadable file |

Historical start_cm_sync.bat file_0000000046208210b4ec13907f78d85c; start_cm_export.bat file_000000007e348243a6c579ea74bc5e9e. Old CM9798_LiveTools_v1.zip file_00000000bf609210a002ffdeffcb8c89 (includes old capture_manager.bat, capture_research.bat, AHK; old F11 research key); CM9798_News_Listener_v1.zip file_00000000c794924683e1fe829c139f1b (includes capture_decision.bat). Only extract missing needed batch files and check current syntax before use. Old cm_manager1.user.js file_00000000d50081f4809c62dcb512f3de historical original ID, use for repair reference only.

**Manager continuity and authorized information (not admin mapping):**
- Doncaster_Manager_1_Handover.md, file_0000000069e491f4b8d3e1c2500c1a89, original chat through DR211; use narrow historical reference, supersede with manager's current own checkpoint.
- Doncaster_Manager_1_Transcript.txt, file_00000000fe489210a085da1057ed4e58, 509 visible messages (409,896 bytes). Original transcript JSON in research/transcripts/manager1.json; continuation manager1_part2.json (current access unverified). Raw archive restricted to admin/audit unless specifically sharing that manager's own history for continuity.
- Manual_repaired.md latest historical attachment file_00000000576c81f49b235d9a615665c3 (24,462 bytes), identical authorized preparation across all managers; original Manual.pdf and Manual.md for comparison if needed. Original PDF file_0000000040ec81f49f83984d176871be. Manager should not need to re-read this at every turn. Current manager handover contains approved folder links and rules.
- Latest normalized authorized scouting files at https://github.com/Calaesir/CM9798-Scouting, data/doncaster-pilot-1 and live/doncaster-pilot-1; use current dates. Keep monthly checkpoints in a manager-specific location, not hidden admin findings.

**Next-step evidence:** March7 TMDATA1.S16 (from tree 08d6fb0917286f1585891298411d2e6dcb4b4732), GNDATA1.S16 if date unclear, recent TRDATA1.S16 or transfer_history.csv, screenshot Finance Last Month / current official Board review if useful, March7 finances.csv and board_confidence.json. If local game has advanced, retrieve same snapshot via Git history or use new same-period evidence. Current stage in game may require new F10/F11 rather than research first.

**Optional archived development/test artifacts, only when relevant:**
- CM9798_Parallel_Sync_News_v6.zip (file_0000000028e892109c8eec5734141b91), CM9798_Automatic_Decisions_v8.zip (file_000000003fcc91f4a48fe6effca9cf80), CM9798_Offer_Fallback_v9.zip (file_000000003dd091f4908f8f0e195ae5d2), CM9798_Repeat_Bids_v10.zip (file_0000000008949210a6a8f78b659acf57), CM9798_Final_Offer_v11.zip (file_000000003b0c9210b3f1bbf0391efac4), earlier README/test case descriptions, not installation replacements.
- cm_export_v2.py (file_0000000064f082469b8f9681e5dc1a30), admin_players.csv, scouting_players.csv and english_club_popularity.csv (file_00000000b2ac8210a67110f23f04fa54), old Pldata/Tmdata DB1 and save3 sets. Use for historical field mapping only; admin files not visible to manager.
- CM9798_Scouting_Extra_Time_Update.zip (file_00000000ad1891f489ae4053ee7eb1a6), CM9798_ScoutingExporter_CompletedMatches.zip (file_00000000a5e491f49812f63186070a05), older linked matches/etc Python files for regression history.
- Match research: halftime.bin (file_000000004bf891f4896e78b47058402b), blindtest.bin (file_0000000067409210a41739e774198365), minute65.bin (file_0000000004ec91f4ae086ba529a8131d), fulltime.bin (file_0000000067309210a8aef4e053250144), MCHFAX2.S16 (file_00000000a58891f492b9203f9814b82d), relevant screenshots and Cheat Engine CT, candidate_1.json / candidate_1.bin / manifest.json; research repo live_research snapshots and 26 Nov match_probe captures. 
- Contract research: CM9798_ContractTools_v3.zip (file_00000000bf0c91f4993847a30ff2d57b), CM9798_ContractResearch_v1.zip (file_000000008b5491f4870beaf61af3198f), offer.bin, duration.bin, wage*.bin, bonusandc.bin, promnobc.bin; 26 Dec screenshot labels. 
- News research: cm_ui_research.py (file_00000000400c91f4964c3d68b365a4b4), BC.BIN (file_00000000e12c91f48a3ff59f49644474), earlier cm_news_probe.py, Rotherham final-bid three screenshot evidence 30 Dec (file_00000000b670924688a51730cff00703, file_00000000ad249210b6b79d497335c71b, file_0000000066b09210b77e53d6841faafb), captured render text and dated local JSON. News listener queue locally; copy only if relevant and with care, not reset blindly.
- Raw game save files and game/editor packages are already local user assets. Do not require a fresh entire Recomp upload merely to patch one Python file. Preserve save1 and save2 separate, keep original unmodified backup if performing research edits.

**End of handover.** Start with the current files and exact next step above; this is the same project, same colleague, same operator, same test manager. Future updates should append or revise current state, verify versions, record new evidence and retire superseded assumptions, not discard this accumulated knowledge.
