# 0_AllanVarianceRoot   (project code AVRT)
<!-- Kit v0.9 (DRAFT), roles per KIT-D029. Made from Claude_BrennanStarterKit profiles: core on 2026-12-29. Fill in every <...>; delete sections that don't apply. Keep under ~100 lines: this file loads in every session in this repo. -->

**Owner: Sean Brennan (sbrennan@psu.edu)**   <!-- The repo owner (KIT-D029): reviews and merges into main (in branch mode Claude makes its own claude/ branches, KIT-D053; in owner-commits mode the owner makes them), approves exceptions, deletions and copies between repos. Skills say "the repo owner" and mean this person. -->

**Session marker: 🧭 0_AllanVarianceRoot**   <!-- One icon per project, from the list in the kit README; no two projects share one (KIT-D022). Every message starts with it, then the time. A second session on this project at the same time adds its role: 🧭 0_AllanVarianceRoot·UI. -->

**This file and `Documents/Claude/` are this project's rules and record.** Nothing else holds project rules (no copies in a Claude app project, no stray how-we-work files). If another document disagrees with this one, say so to the user.

## Never open   <!-- KIT-D042. Files and folders Claude must never read, search, copy or check, even when asked indirectly. Each line here ALSO gets deny rules in .claude/settings.json, so Claude Code enforces it: "Read(/<path>)", "Edit(/<path>)" and "Bash(*<distinctive part of the name>*)" (a single leading / means "from the repo root"; use /<folder>/** for a whole folder). Never "//C:/...": with the colon it matches nothing (sandbox test 2026-12-07). The Read rule stops Claude's file tools and cat; only the Bash rule stops Windows type and Get-Content; the rule in the global CLAUDE.md covers everything else (scripts, MATLAB, wildcard names). Delete this section only if the repo has no such files. -->
- None known. "None" was assumed by the Kit when it set up this repo (2026-12-29); Sean has not said it. The other repos' own lists hold too: read them before reading there.

## Git
- GitHub: ivsg-psu/FeatureExtraction_AllanVariance
- **Git mode: branch mode**   <!-- "branch mode" (default: Claude commits and pushes only claude/… branches; the repo owner merges into main) or "owner commits" (opt-out: Claude never commits). The two modes differ in .claude/settings.json. To switch modes, the repo owner runs the kit's update_repo_kit.ps1 -GitMode branch (or owner): it changes this line and the settings together, keeping the repo's own rules. Details: skill git-workflow. -->
- File sizes: under 20 MB may be committed; over 20 MB goes to `LargeData/` (never committed) unless the repo owner approves an exception, recorded in `Documents/Claude/style_exceptions.md` (KIT-D030). (GitHub warns at 50 MB and refuses 100 MB.) No `LargeData/` folder yet.
- **This repo is public** (GitHub, checked 2026-12-29), and so are its records in `Documents/Claude/`. Nothing about people, private repos, private paths or unpublished plans goes into a committed file. Visibility is checked at each session start: `gh repo view --json visibility`.

## Purpose
The root repo of the Allan variance (AVAR) topic: a README that leads to the seven AVAR repos, and the home of their **coordinating agent** (skill `coordinating-agent`: its job and its limits). The agent collects what the seven repos need, decides the order of work, the home of a shared function and which bugs come first, and brings Sean the rest in one place. It changes no code and never writes in another repo.
- State: `README.md` was a copy of the FeatureExtraction root repo's README, put here by Sean for its layout and style; the AVAR version is a draft on a `claude/` branch (2026-12-29).

## Start here
- State: `Documents/Claude/handoff.md`, `work_queue.md`, `decisions.md` (the kit's start-up hook, installed on each computer, shows Claude the top of the handoff and the open work at session start).
- Paths on this computer (where this repo is, Claude's work folder `Project_0_AllanVarianceRoot`, git, MATLAB version): `CLAUDE.local.md`, one per computer, not committed. If it is missing, ask the user and create it from the kit's template.
- Design and reference docs: `Documents/Documentation_0_AllanVarianceRoot_<topic>.md`.
- Using the Claude app instead of Claude Code: paste `Documents/Claude/claude_app_project_instructions.md` into the app project's instructions.

## Commands
none: this repo holds no code.

## Layout (only what differs from the profile's standard)
- `Documents/AllanVariance_Overview.md`: one page on the state of the seven repos.
- `Images/`: 11 pictures of laps and zones that came with the first commit; nothing here uses them. (from the file names and a search of README.md)
- `dependencies.json`: an empty list. (from the file)

## Single sources ("one list in one place")
- Which repos are coordinated, and what the agent may decide: skill `coordinating-agent`, sections 1 and 2.
- The state of each repo: its own `Documents/Claude/`. The overview is a dated summary of them, never the record.
- Decisions that belong to no single repo: `Documents/Claude/decisions.md` here.

## Conventions for this repo
- Each statement of the overview says where it comes from: read in a file, or reported by an agent.
- A repo's folder shows the branch checked out there (`.git/HEAD`), not always `main`.
- Decisions reach a repo as a request with the line `Decision: AVRT-D<nnn>` (skill `coordinating-agent`, section 3).

## Related repos
- Change requests to any repo go to the shared folder `%USERPROFILE%\Desktop\Claude\Requests\<that repo>\`, never into that repo (skill `change-requests`, KIT-D052).   <!-- kit line: update_repo_kit.ps1 keeps it current -->
- The seven coordinated repos, read only from here, beside this folder: AllanVarianceClassLibrary (the home of the shared `fcn_AVAR_` functions), FAVAR, MAFilter, FIRandIIRfilters, AnalysisOfPID, AnalysisOfILC, BPlusTreeImplementation.
- FeatureExtraction: the root repo above this one; its README is the model for the layout here.

## Glossary
- AVAR: Allan variance, a measure of how a signal's noise depends on averaging time. FAVAR: the fast way to compute it; also a repo's name. (from the AllanVarianceClassLibrary and FAVAR READMEs)

## Gotchas
- A repo's name on GitHub can differ from its folder's name (MAfilter, BplusTreeDatabaseImplementation, and the long name of AnalysisOfILC): take links from the `GitHub:` line of that repo's `CLAUDE.md`.
- `git fetch` runs only in each repo's own session: from here, `origin/main` of the seven is as old as their last fetch.
