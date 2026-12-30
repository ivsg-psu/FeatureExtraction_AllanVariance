# The seven Allan variance repos: overview

*State read on 2026-12-29, 10:22 PM, from files; then corrected by the repos' own agents, 10:24 PM and later (section 6).*

**How to read it.** Each statement carries its source:
- **[F]** read in a file: code, git's own files, or a comparison of two files.
- **[R]** reported: a repo's agent wrote it in its records (handoff, work queue). Not checked here.
- **[A]** answered on 2026-12-29 by the repo's agent, after a fresh `git fetch`.
- **[I]** inferred from the others; the reason is given.

## 1. One row per repo

All seven have a `claude/` branch checked out, not `main` [F]. All seven follow IVSG template v1.10 on that branch, the current one on 2026-12-27 [F: header of each main demo script]. Nothing was merged or released since the morning of 2026-12-25 [A, all seven].

| Repo | What it is for | Latest release | Not merged | Open bugs | Waits for Sean |
|---|---|---|---|---|---|
| **AllanVarianceClassLibrary** | The library: AVAR of regular and irregular data, dynamic AVAR (a sliding window), noise coefficients, noise synthesis, confidence bounds [F, A] | AVAR_2026_12_25b, the same commit as `main` [A] | `claude/2026-12-25-release-notes`: records, README, `CLAUDE.md` and header comments; no code that runs, no merge asked for [A] | One, small, not yet in its work queue: section 2, item 1 [A] | 4 draft demos; what `sample_data.mat` holds; 3 "someday" questions [R] |
| **FAVAR** | The fast way to compute AVAR, also for irregular data and a sliding window, compared with the ordinary way [F, A] | FAVAR_2026_12_25 [A]. **It has errors that give no message**, see below | `claude/2026-12-25-library-fixes`: the fix, template, demos, library in place of 8 copies [A] | B001, B002: fixed on the branch, open until the merge [A] | One run of the main demo (it downloads the library's new release), the merge, release FAVAR_2026_12_25b, 4 draft demos, an odd old timing script [A] |
| **MAFilter** | The moving average filter judged by AVAR and by mean squared error [F] | None [A] | `claude/2026-12-24-figure-sources`: template, demos, library in place of copies [A] | None [A] | The merge, 3 draft demos [A] |
| **FIRandIIRfilters** | How filter order and cutoff change the AVAR; FIR filters that match an IIR filter [F] | None [A] | `claude/2026-12-25-figure-check`: nine new figures, two pages of results, template, demos, library [A] | None listed; two findings recorded as W016 until a test shows them: section 2, items 2 and 3 [A] | The merge, nine figures, 3 draft demos, Q012, Q013 [A] |
| **AnalysisOfPID** | P, PI, windowed PI and Clegg PI control, compared by mean squared error, AVAR and the area under the AVAR curve [F, A] | None [A] | `claude/2026-12-25-template-and-demos`: template, demos, library, an average over 100 noise draws [A] | B001: one hold of the random on/off input is too long; a fix changes figures [A] | The merge, 4 draft demos, Q005 to Q008 [A] |
| **AnalysisOfILC** | When a learning controller should be reset, from AVAR [F] | None [A] | `claude/2026-12-25-reset-rerun`: corrected reset data, template, demos, library [A] | None [A] | The merge, 3 draft demos, the README, Q009 [A] |
| **BPlusTreeImplementation** | AVAR read from the levels of a B+ tree [F] | None [A] | `claude/2026-12-25-after-merge`: template, demos, library [A] | None open; one known fault kept as W009: a comparison plot draws one point too many in R2025b [A] | The merge, 3 draft demos, Q003, Q004 [A] |

**The errors in release FAVAR_2026_12_25** [A]:
- `fcn_AVAR_favar`, `fcn_AVAR_favarI`: wrong numbers, no message, for an interval list that starts above 2 or has a gap (tested with a list starting at 4: about 115 % off).
- `fcn_AVAR_favar`: 0 in place of "no result" for an interval too long for the data (read in the code, not tested on this release). The release's README does not name this one.
- `fcn_AVAR_dFavar`, `fcn_AVAR_dFavarI`: stop with an error for a list that does not start at 1.

**Merge messages.** All six are ready: FIRandIIRfilters and AnalysisOfILC in a file, the other four only in their chats [R, A]. Five have no pull request open [A]; FAVAR's agent did not say.

**Added up:** six merges, one release, 24 draft demos and nine numbered questions wait for Sean.

## 2. Found while comparing the repos
When this page was written, none of these was in the work queue of the repo that would fix it. No study result is affected by items 2 and 3 [A].

1. **The library's input checker accepts a type name it does not know, and then checks nothing.** `fcn_AVAR_checkInputsToFunctions.m` has no branch for an unknown name [F, confirmed A]. First reported by MAFilter (REQ_MAFilter_W013, item 1).
2. **FIRandIIRfilters asks for such a name.** `fcn_AVAR_RDeltaRandomWalk.m:70` and `fcn_AVAR_RDeltaWhiteNoise.m:70` ask for 'non negative integer', which the library does not have [F, confirmed A]. So a wrong lag is accepted without a message. The formulas are not wrong, and their only caller passes right lags [A]. The repo's test of a wrong lag is switched off (`if 1==0`), so it does not show this [F, A].
3. **MAFilter's fix of the mean squared error is missing in FIRandIIRfilters.** The two copies of `fcn_AVAR_mseMA` differ: the old formula can give a negative error for a constant input at times shorter than the window [F, confirmed A by both repos]. The one study script that calls it uses a window of 1 sample; there the error is about 3 parts in a million, at the first sample only [A, calculated by hand; not run]. A small test settles it: call both copies with the inputs of MAFilter's case "BUG W006".

**The four requests to the library without a receipt** (all 2026-12-25, about AVAR_2026_12_25). State read here, and confirmed by the library's agent [F, A]:

| Request | What it asked | State |
|---|---|---|
| REQ_FAVAR_W011 | No more warnings about type texts | Settled by AVAR_2026_12_25b |
| REQ_AnalysisOfILC_W010 | The same | Settled by AVAR_2026_12_25b |
| REQ_BPlusTreeImplementation_W010 | The same, and a `dependencies.json` | Settled by AVAR_2026_12_25b |
| REQ_MAFilter_W013 | An error for an unknown type name; the warnings | Warnings settled. **The first item is open** (item 1 above) |

What is missing for the first three is only the receipt.

## 3. Functions in more than one repo

**Old copies of library functions** are off the path, in `Archive/`: FAVAR 8, MAFilter 8, FIRandIIRfilters 6, AnalysisOfILC 4, BPlusTreeImplementation 4, AnalysisOfPID 2 [F]. That holds for the branches. On `main` the old copies are still in use until the merge [A for AnalysisOfPID and AnalysisOfILC; I for the others, whose switch came after their last merge].

**Functions still held in several `Functions/` folders:**

| Function | Where | The same? | Home |
|---|---|---|---|
| `fcn_AVAR_generateWhiteNoise`, `fcn_AVAR_generateRandomWalk` | All six repos besides the library | Yes, but for the position of the plot window: one version in FAVAR, MAFilter, FIRandIIRfilters and AnalysisOfPID, the other in AnalysisOfILC and BPlusTreeImplementation [F] | None. The library's `synthesizeWhiteNoise` and `synthesizeRandomWalk` use the same formulas, under other names and with one more output [F, by reading; not run] |
| `fcn_AVAR_mseMA` | MAFilter, FIRandIIRfilters | **No:** section 2, item 3 [F] | None named |
| `fcn_AVAR_RDeltaRandomWalk`, `fcn_AVAR_RDeltaWhiteNoise` | MAFilter, FIRandIIRfilters | Same formulas, **other input check:** section 2, item 2 [F] | None named |
| The three demo functions (`..._demoPanels`, `_demoMenu`, `_demoIcon`) | All seven, each under its own name | Not compared | The IVSG template |
| Four test scripts, `script_test_fcn_AVAR_favar`, `favarI`, `dFavar`, `dFavarI` | The library and FAVAR | Not compared; which one runs depends on the path [R] | Both, on purpose or not: not known |

In one repo only, though named `fcn_AVAR_`: `avarMA` (MAFilter); `avarFIR`, `filterButterworth` (FIRandIIRfilters); `generateIrregularWhiteNoise`, `generateIrregularRandomWalk`, `plotCompareAvar2`, `plotDAVAR`, `plotDAVARrelError` (FAVAR) [F].

## 4. Which release of which library
From the folders in each `Utilities/` [F]. They are on this computer only; `main` of a repo may not use the library yet (section 3).

| Library | Installed | Behind |
|---|---|---|
| AVAR_2026_12_25b | MAFilter, FIRandIIRfilters, AnalysisOfPID, AnalysisOfILC, BPlusTreeImplementation | **FAVAR has AVAR_2026_12_25**; five of its new test cases fail on this computer until its main demo has run once [A] |
| DebugTools_2026_12_24 | All seven | None known; whether a newer one exists was not checked |

## 5. Proposed order of work
A proposal only: nothing has been decided or sent.

1. **FAVAR first:** watch its 4 demos, merge, then release FAVAR_2026_12_25b. It is the one public release known to give wrong numbers.
2. **The five other merges, in one sitting.** They do not depend on each other. Until then, their `main` keeps the old copies.
3. **The library:** receipts for the three settled requests; then an error for unknown type names, together with the missing type 'non negative integer'. Without that type, the error would stop the two functions in FIRandIIRfilters. This needs a new library release.
4. **FIRandIIRfilters** takes MAFilter's corrected `mseMA` and lag check, after a small test that shows the fault.
5. **One home for the two noise generators.** A move to the library's `synthesize` functions changes names and outputs, so that is Sean's decision. The numbers must stay the same for the same random seed; that is not tested.
6. **The repos' own questions** (section 1), a few at a time.

**The weakest point of this order** is step 1. No release goes out with a known issue, and FAVAR would be released on a library with a small open fault (section 2, item 1). FAVAR's own functions use only type names the library knows [F, by a search], so the fault does not reach them; if Sean counts it as a known issue all the same, step 3 comes first.

**Sean's part, as one list:**
1. Run `script_demo_FAVAR` once and watch its 4 demos (about 15 min); merge; release.
2. Merge the five other branches. Their demos can be watched before or after: 16 demos, about 45 min by the agents' estimates, and 4 more in the library, 10 min.
3. Decide on step 5.
4. Answer the open questions: FIRandIIRfilters Q012, Q013; AnalysisOfPID Q005 to Q008; AnalysisOfILC Q009; BPlusTreeImplementation Q003, Q004.

## 6. Corrections by the repos' agents
Each agent was sent its row as numbered statements, and checked them after a `git fetch`.

| Repo | Statements | Corrected | What was wrong | Visibility |
|---|---|---|---|---|
| AllanVarianceClassLibrary | 7 | 3, all small | Dynamic AVAR was left out; the branch also changes comments; the open fault belongs under bugs | public |
| FAVAR | 7 | 1, in part | Which functions give wrong numbers, which stop, and a third error | public |
| MAFilter | 8 | 2 | A merge message was ready, in its chat; two of the three "corrected" functions had only a new input check | public |
| FIRandIIRfilters | 8 | 0, with additions | | public |
| AnalysisOfPID | 7 | 2, and 1 made more exact | Mean squared error and Clegg PI were left out; a merge message was ready, in its chat | public |
| AnalysisOfILC | 6 | 0 | | public |
| BPlusTreeImplementation | 7 | 0 | | public |

**Added up:** 4 of 7 rows needed a correction; 8 of 50 statements.

**What this says about reading files alone:** no wrong commit, release or waiting question. The misses were things that stood only in a chat (two merge messages), and short descriptions that left something out.

## 7. Not found out
- Whether the code on `main` differs from these branches in more than the records say: only the checked-out branches were read.
- Whether the numbers reported by the agents (tests passed, figures unchanged) hold: nothing was run.
