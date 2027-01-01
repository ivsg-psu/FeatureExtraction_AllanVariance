# Decisions: 0_AllanVarianceRoot
<!-- Kit v0.9. Append-only: add entries at the bottom; never edit an old one. To change a decision, add a new entry that says "supersedes D###". Decisions in the words of the person who made them. -->

## Entry format

```
## D### · YYYY-MM-DD HH:MM ET · <who decided>
<What was decided.>  ← <Q-ID or S-ID it answers, if any>
Why: <reason>
Affects: <W-IDs, files, skills>
```

---

## D001 · 2026-12-29 · Sean Brennan (sbrennan@psu.edu)
Set up this repo from Claude_BrennanStarterKit with profiles core.
Why: uniform behavior across projects.
Affects: CLAUDE.md, .claude/, Documents/Claude/.

## D002 · 2026-12-29 · Sean Brennan (passed on by the Kit's session, in the Kit's words; Kit Q424 A, Q425 A, Q426 A)
This repo is the home of the coordinating agent for the seven AVAR repos. The agent may decide coordination only: the order of work, the home of a shared function, which bugs come first. This repo is public, so nothing about people, private repos or private paths goes into its committed files. Merges, releases, deletions, settings, downloads and `CLAUDE.md` changes in the seven repos stay Sean's.
Why: the seven agents made no progress while nobody coordinated them.
Also in force, from earlier: AllanVarianceClassLibrary is the home of the shared `fcn_AVAR_` functions (Kit Q322 A, 2026-12-24); no release with a known issue; long simulations are not repeated without Sean's yes.
Affects: CLAUDE.md, W001 to W005.

## D003 · 2026-12-30 15:00 ET · Sean Brennan (in this chat)
"we should proceed with an ordering of fixes that maximizes clarity and quality, and does not necessarily prioritize rapid bug fixing."
Why: the AVAR libraries are not in use at the moment, so nothing is urgent.
Affects: Q002 (its options were built on speed; withdrawn, replaced by Q004), W006, the overview, section 5.

## D004 · 2026-12-30 15:04 ET · Sean Brennan (clicked in this chat)
"A: Library first". The seven AVAR repos go on in the order of the overview, section 5: the library's demos on template v1.11, then Sean's look at them; the homes of the shared functions; one library release, tried out in MAFilter first; then FAVAR, FIRandIIRfilters, AnalysisOfPID, AnalysisOfILC and BPlusTreeImplementation, one at a time, each merged once.  ← Q004
Why: clarity and quality before speed (D003); the six other repos stand on the library.
What would show it is wrong: MAFilter's test numbers or figures change with the same random seed when it runs on the new library.
Affects: W006, and the first request, REQ_0_AllanVarianceRoot_W006 to AllanVarianceClassLibrary.

## D005 · 2026-12-30 21:36 ET · Sean Brennan (in this chat)
"A, use the synthesize functions, but suggest having the RNG seed as an optional input to ensure similarity in function outputs that is driven by the user should that be chosen."  ← Q003
So the library's `fcn_AVAR_synthesizeWhiteNoise` and `fcn_AVAR_synthesizeRandomWalk` replace the copies of `fcn_AVAR_generateWhiteNoise` and `fcn_AVAR_generateRandomWalk` in six repos, and get an optional seed for the random numbers.
Why: one function per noise, with one name; a user who wants the same numbers again can ask for them.
What would show it is wrong: with the same seed, a `generate` function and its `synthesize` replacement give different numbers. That test comes before any call changes.
Affects: W006; the library's next release; 49 files in six repos.

## D006 · 2026-12-30 22:07 ET · Sean Brennan (clicked in this chat)
The seed is given by name, `Seed=5`, so old calls keep working ("A: By name, Seed=5"), and all eight `synthesize` functions that draw random numbers get it ("A: All eight random ones").  ← Q005, Q006
Why: the fourth input of the two functions is already the figure number; a seed in its place would be taken from old calls without a message. The same form in all eight, changed once.
Proposed by Claude in the request, not decided by Sean: without a seed nothing changes; with one, the function uses its own random stream and leaves MATLAB's untouched.
Affects: W007, REQ_0_AllanVarianceRoot_W007 to AllanVarianceClassLibrary.

## D007 · 2026-12-30 22:08 ET · Claude (order of work, which this agent may decide)
The library brings its 34 older test scripts into the template's form after the seed (D006) and before the trial in MAFilter.
Why: a release may leave no FAIL in the template check, and the tests of the `synthesize` functions are opened for the seed anyway.
What would show it is wrong: a number check is lost on the way (34 of 34 scripts passed theirs before), or the work holds up the release by more than a day or two.
Affects: W008, REQ_0_AllanVarianceRoot_W008 to AllanVarianceClassLibrary.

## D008 · 2027-01-01 03:09 ET · Sean Brennan (in this chat)
"A: The library". `fcn_AVAR_mseMA`, `fcn_AVAR_RDeltaRandomWalk` and `fcn_AVAR_RDeltaWhiteNoise` move into the library, in MAFilter's corrected version, in the same release as the seed. The copies in MAFilter and FIRandIIRfilters go when each repo takes that release.  ← Q007
Why: one version of each; the two copies of `fcn_AVAR_mseMA` already differ.
For `mseMA` this replaces Sean's decision of 2026-12-24 that it stays in MAFilter unless the library has it.
What would show it is wrong: with the same inputs, a moved function gives other numbers than MAFilter's.
Affects: W009, REQ_0_AllanVarianceRoot_W009 to AllanVarianceClassLibrary; later MAFilter and FIRandIIRfilters.

## D009 · 2027-01-01 03:20 ET · Sean Brennan (in this chat)
"Create a ComparisonScripts folder under the main folder, and move them there. Be sure to add this folder to the path builder options in the script_demo_ main file."  ← Q009
It concerns the library's `script_compare_fcn_AVAR_dFavar_with_fcn_AVAR_favar.m` and `script_compare_fcn_AVAR_dFavarI_with_fcn_AVAR_favarI.m`.
Still open: the template check refuses their names in the new folder too (Q011).
Affects: W009, REQ_0_AllanVarianceRoot_W009 to AllanVarianceClassLibrary.
