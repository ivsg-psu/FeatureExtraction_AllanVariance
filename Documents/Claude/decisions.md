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
