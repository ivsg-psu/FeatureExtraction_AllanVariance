# Work queue: 0_AllanVarianceRoot   (updated 2026-12-30)
Next IDs: Q005 · S001 · W007 · D004 · T001 · B001 · L001 · R001
<!-- Kit v0.9. The kit's startup hook shows Claude this file from the top down to the Item notes, Finished or Done section, each line cut at about 260 characters: keep the important parts near the top, and every card shown (the start-up text ends with "cut for length" when it is not; long sections go below Item notes). The priorities are cards: skill session-handoff and its cards.md (template, fields, rules; Kit W084). Claude updates the ID ledger in the same edit that assigns an ID. -->

## Goals
*Two to five goals: what will be true, for whom, and what shows it is reached. Every card names one. Claude drafts them marked (draft); the user confirms.*
- **G1 (draft) Sean sees the state of the seven AVAR repos, and answers their questions, in one place.** Done when: for two weeks Sean did not need to open one of the seven chats for an answer (counted in Item notes).
- **G2 (draft) A new reader finds the right AVAR repo from this README.** Done when: the README describes the AVAR topic, and each of its links opens the repo it names.

## Names
*Names a cold reader (who knows the user's projects but not this session) would not know.*
- **AVAR**: Allan variance, a measure of how a signal's noise depends on averaging time.
- **The seven repos**: AllanVarianceClassLibrary, FAVAR, MAFilter, FIRandIIRfilters, AnalysisOfPID, AnalysisOfILC, BPlusTreeImplementation.
- **The library**: AllanVarianceClassLibrary, the home of the shared `fcn_AVAR_` functions.
- **The overview**: `Documents/AllanVariance_Overview.md`.

## Priorities
*As of: 2026-12-30 15:00*
*One card per topic, its open W- and T-items inside, ranked in the user's order (#1 first); 7 cards or fewer recommended. Only this repo's own work. Fields and rules: skill session-handoff, cards.md. This order is Claude's proposal.*

### #1 The order of work for the seven repos is decided and sent
*The overview is written, and each repo's agent has checked its row: 8 of 50 statements needed a correction. No decision is made before Sean has seen it.*
- **Status:** Waiting
- **Goal:** G1
- **What:** Sean reads the overview; then the order of work goes to the repos as requests, each with its decision number.
- **Why:** Six merges, one release, 24 draft demos and nine questions have waited since 2026-12-25. Nothing is urgent: clarity and quality come first (D003).
- **How:** Overview, section 5: the proposed order, its weakest point, and Sean's part.
- **Then:** Claude logs the decisions and writes the requests (skill `coordinating-agent`, section 3).
- **Next by:** Sean
- **Next:** Answer Q004 (the order), then Q003 (the noise generators).
- **Sean's part:** Light: one page, two answers
- **Duration:** Sean 10 min, Claude 5 min
- **Can start:** now
- **Waits on:** Sean's answer to Q004
- **As of:** 2026-12-30 15:00
- **W-items:**
  - W006 (Claude, waiting): the order of work is logged and sent to the repos; Resumes when: Q004 is answered

### #2 The README leads a reader to the seven AVAR repos
*The draft is on the `claude/` branch: the layout of the FeatureExtraction root repo's README, with the AVAR topic. The section headings are new, since the old ones name other topics.*
- **Status:** Waiting
- **Goal:** G2
- **What:** Sean reads the draft; the old pictures are kept or removed.
- **Why:** The page is public, and on `main` it describes another repo.
- **How:** What was left out is listed in Item notes, W003.
- **Then:** One merge of the whole branch, when Sean wants it.
- **Next by:** Sean
- **Next:** Read `README.md` on the branch.
- **Sean's part:** Light: read the page
- **Duration:** Sean 5 min
- **Can start:** now
- **Waits on:** Sean's look
- **As of:** 2026-12-29 22:26
- **W-items:**
  - W003 (Sean, light): the README draft reads right, and its picture and links open (Claude did not open them)
  - W004 (Sean, light): the 11 pictures of laps in `Images/`, which no file here uses: keep or remove

### #3 It is known whether this agent is worth having
*For the first two weeks three things are counted, as the skill asks.*
- **Status:** Waiting
- **Goal:** G1
- **What:** Counts in Item notes: how often Sean had to open one of the seven chats, wrong rows in the overview, decisions Sean would have made differently.
- **Why:** If Sean still makes the rounds, the agent is only an extra layer.
- **Next by:** Claude
- **Next:** Fill in the counts, and propose to go on or to stop.
- **Sean's part:** Light: say when a decision was wrong
- **Duration:** Claude 5 min, Sean 5 min
- **Can start:** 2027-01-12
- **Waits on:** two weeks of use, until 2027-01-12
- **As of:** 2026-12-29 22:26
- **W-items:**
  - W005 (Claude, waiting): the counts are reported to Sean; Resumes when: 2027-01-12

## Waiting on the user
*Only what is still undecided or untested; answered items come off as soon as they are read. A BUG answer closes the test and the fix becomes a card.*
### Questions
*Self-contained: files, items, options (recommended first), what each leads to.*
- **Q001** Are there files in `0_AllanVarianceRoot` that Claude must never open? The Kit wrote "none" without asking. (A) None. (B) Yes: Sean names them.
- **Q004** (replaces Q002) Should the seven AVAR repos go on in the library-first order of the overview, section 5? Demo style on the library's four demos, the homes of the shared functions, one library release tried out in MAFilter first, then each other repo once. (A) Yes. (B) Yes, with changes: Sean names them. (C) No, another order. Fact added 2026-12-30, after the question went out: the current template is v1.11 and the seven are on v1.10, so the library's four demos move to v1.11 before Sean watches them.
- **Q003** Where should the two noise generators live, `fcn_AVAR_generateWhiteNoise` and `fcn_AVAR_generateRandomWalk`, of which six repos hold copies? (A) The library's `fcn_AVAR_synthesizeWhiteNoise` and `fcn_AVAR_synthesizeRandomWalk` replace them, after a test that the same random seed gives the same numbers; the calls in six repos change. (B) The two functions move into the library under their old names, beside the `synthesize` ones; no call changes. (C) The copies stay where they are.

### Tests to run
*T-step ranges and the design file they are in.*
- none

## Bugs (open)
*Full B-items are kept here until closed (skill debugging).*
- none

## Rules learned (to place into the kit)
*`L### (<who>, YYYY-MM-DD HH:MM) "<their words>" → proposed layer: global / skill / project`*
- none

## Item notes
*Longer records of cards, by ID, when a card would grow too long.*
- **W003, what of the old README no longer fits** and was left out: the banner picture of feature extraction (a picture from the FAVAR repo stands in its place); the thumbnail pictures and links of the other feature extraction repos; the notes on system identification and on the adjoint of a linear system, with their three article links. The first "Back to top" link pointed to a heading that did not exist.
- **W005, the counts** (from 2026-12-29): times Sean had to open one of the seven chats for an answer: 0 so far. Rows of the overview corrected: 4 of 7 (8 of 50 statements). Decisions Sean would have made differently: none made yet.

## Finished (newest first)
- 2026-12-29 W002 The seven agents checked their rows; the corrections are in the overview, section 6.
- 2026-12-29 W001 The overview of the seven repos is written.
- 2026-12-29 First session's setup (skill bc-setup): `CLAUDE.md` and the records filled in, committed as ed8565c.
- 2026-12-29 Project set up from Claude_BrennanStarterKit (core).
