# Work queue: 0_AllanVarianceRoot   (updated 2026-12-29)
Next IDs: Q002 · S001 · W006 · D003 · T001 · B001 · L001 · R001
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
*As of: 2026-12-29 22:21*
*One card per topic, its open W- and T-items inside, ranked in the user's order (#1 first); 7 cards or fewer recommended. Only this repo's own work. Fields and rules: skill session-handoff, cards.md. This order is Claude's proposal.*

### #1 The overview of the seven repos is right, and Sean has seen it
*The seven repos were set up on 2026-12-24 and worked through the next night. Since then they wait. No decision is made for them before Sean has seen the overview.*
- **Status:** Now
- **Goal:** G1
- **What:** One page with the state of each repo, the shared functions, the releases in use and a proposed order of work; then each repo's agent corrects its own row.
- **Why:** Reading files alone can be wrong; the number of corrections shows how far it can be trusted.
- **How:** Skill `coordinating-agent`, section 5.
- **Then:** Sean reads it; then the first decisions go out as requests.
- **Next by:** Claude
- **Next:** Write the page.
- **Sean's part:** Light: read one page, answer up to three questions
- **Duration:** Sean 10 min
- **Can start:** now
- **As of:** 2026-12-29 22:21
- **W-items:**
  - W001 (Claude, now): the overview page is written
  - W002 (Claude, waiting): each row is corrected by its repo's agent, and the corrections are counted; Resumes when: the receipts are in this repo's mailbox

### #2 The README leads a reader to the seven AVAR repos
*README.md is a copy of the FeatureExtraction root repo's README, put here by Sean as the model for layout and style.*
- **Status:** Now
- **Goal:** G2
- **What:** Same layout and headings, with the AVAR topic and links to the seven repos in place of the feature extraction content.
- **Why:** The page is public and now describes another repo.
- **How:** Text only from the seven public READMEs.
- **Then:** Sean reviews it with the merge.
- **Next by:** Claude
- **Next:** Write the draft on the `claude/` branch.
- **Sean's part:** Light: read the page
- **Duration:** Sean 10 min
- **Can start:** now
- **As of:** 2026-12-29 22:21
- **W-items:**
  - W003 (Claude, now): the README draft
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
- **As of:** 2026-12-29 22:21
- **W-items:**
  - W005 (Claude, waiting): the counts are reported to Sean; Resumes when: 2027-01-12

## Waiting on the user
*Only what is still undecided or untested; answered items come off as soon as they are read. A BUG answer closes the test and the fix becomes a card.*
### Questions
*Self-contained: files, items, options (recommended first), what each leads to.*
- **Q001** Are there files in `0_AllanVarianceRoot` that Claude must never open? The Kit wrote "none" without asking. (A) None. (B) Yes: Sean names them.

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
- **W005, the counts** (from 2026-12-29): times Sean had to open one of the seven chats for an answer: 0 so far. Rows of the overview corrected: not known yet. Decisions Sean would have made differently: none made yet.

## Finished (newest first)
- 2026-12-29 First session's setup (skill bc-setup): `CLAUDE.md` and the records filled in, committed on a `claude/` branch.
- 2026-12-29 Project set up from Claude_BrennanStarterKit (core).
