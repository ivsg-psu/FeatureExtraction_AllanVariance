# Work queue: 0_AllanVarianceRoot   (updated 2027-01-01)
Next IDs: Q013 · S001 · W011 · D010 · T001 · B001 · L001 · R001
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
*As of: 2027-01-01 20:26*
*One card per topic, its open W- and T-items inside, ranked in the user's order (#1 first); 7 cards or fewer recommended. Only this repo's own work. Fields and rules: skill session-handoff, cards.md. This order is Claude's proposal.*

### #1 The seven repos are led through the library-first order of work
*Sean chose the order on 2026-12-30 (D004). Done in the library, not released: template v1.11, the input checker, the optional seed, the older test scripts, three functions from MAFilter (D008), the folder ComparisonScripts (D009). Left before the trial: two name questions and the demos.*
- **Status:** Now
- **Goal:** G1
- **What:** Each step goes to its repo as a request with a decision number; Claude checks the result before the next step goes out.
- **Why:** Six merges, one release, 24 draft demos and nine questions have waited since 2026-12-25. Nothing is urgent: clarity and quality come first (D003).
- **How:** Overview, section 5; requests as skill `coordinating-agent`, section 3, says.
- **Then:** The trial in MAFilter, on a scratch copy of the library; then the library's release.
- **Next by:** Sean
- **Next:** Choose a clearer name for the library's test runner (Q010).
- **Sean's part:** Light: Q010, Q011, and the library's four demos
- **Duration:** Sean 2 min, and 10 min for the demos
- **Can start:** now
- **As of:** 2027-01-01 20:26
- **W-items:**
  - W010 (Sean, light): the test runner has a clear name (Q010), and the template check has no FAIL left for script names (Q011); the release needs both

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
- **Q010** What should the library's `script_test_AVAR_runAllTests.m` be called? It runs the test script of every library function and prints PASS or FAIL for each. (Follows Q008; Sean: "Not clear from name what it actually does - the name is too generic.") (A) `script_AVAR_runTestScriptsOfAllFunctions.m`. (B) The function `fcn_AVAR_runTestScriptsOfAllFunctions`, which fits the template's name rule; the switch for the examples becomes an input, and it needs its own test script. About 30 files that mention the old name change too.
- **Q011** The template check also refuses the names of the two comparison scripts in `ComparisonScripts`, and the release needs a check without a FAIL. (A) Sean's exception for these files by name, recorded in the library. (B) The Kit's check learns the folder `ComparisonScripts` and the name `script_compare_...`, for all IVSG repos. With Q010 A, the runner needs an exception too.

### To do by Sean
- none

### Tests to run
*T-step ranges and the design file they are in.*
- AllanVarianceClassLibrary T001: the pace, words and order of the library's four demos (`script_demo_AVAR`, about 10 min). Ready since W009 is done (2027-01-01).

## Bugs (open)
*Full B-items are kept here until closed (skill debugging).*
- none

## Rules learned (to place into the kit)
*`L### (<who>, YYYY-MM-DD HH:MM) "<their words>" → proposed layer: global / skill / project`*
- none

## Item notes
*Longer records of cards, by ID, when a card would grow too long.*
- **W003, what of the old README no longer fits** and was left out: the banner picture of feature extraction (a picture from the FAVAR repo stands in its place); the thumbnail pictures and links of the other feature extraction repos; the notes on system identification and on the adjoint of a linear system, with their three article links. The first "Back to top" link pointed to a heading that did not exist.
- **W005, the counts** (from 2026-12-29): times Sean had to open one of the seven chats for an answer: 1 so far (2027-01-01, the approval for MAFilter's folder, which only Sean can give there). Rows of the overview corrected: 4 of 7 (8 of 50 statements). Decisions Sean would have made differently: none made yet.

## Finished (newest first)
- 2027-01-01 W009 Three functions from MAFilter are in the library (its commit a9ba619), and the comparison scripts are in `ComparisonScripts` (0bb4ab3, e1d775f). Checked here by reading: the formulas are the same line for line, a wrong lag still stops with an error, the folder is on the demo's path list. Its report: 1,260 calls exactly equal; 37 of 37 test scripts, 330 checks; 4 FAILs left in the template check. For the trial: MAFilter's own copies must come off the path first, or they hide the library's.
- 2027-01-01 W008 The library's older test scripts follow the template (its commit 468f5de). Its report: 244 number checks before and after; 4 FAILs left, three script names and the main demo's history entry. Not checked here beyond the names.
- 2027-01-01 W007 The optional seed is in the library's eight random functions (its commit fc3b296). Checked here by reading: the seeded stream in all eight, the seed tests of `synthesizeWhiteNoise`. Its report: the same numbers as the copies' formula in 192 of 192 cases.
- 2026-12-30 W006 The library's first step is done (its commits e60b357, 28a18b2, 9366d18). Checked here by reading: the input checker, the template line, the demos' axis labels, the receipts. Its test counts (37 of 37 scripts, 34 of 34 number checks) are its own report.
- 2026-12-29 W002 The seven agents checked their rows; the corrections are in the overview, section 6.
- 2026-12-29 W001 The overview of the seven repos is written.
- 2026-12-29 First session's setup (skill bc-setup): `CLAUDE.md` and the records filled in, committed as ed8565c.
- 2026-12-29 Project set up from Claude_BrennanStarterKit (core).
