# CLAUDE.md

Standing rules for every session in this repo. Read this file first, then BUILD_BRIEF.md, then REQUIREMENTS.md (the owner's blog creation workflow, which is also binding).

## Hard rules
- Never use the em dash character anywhere: code, comments, UI copy, seed content, docs, commit messages. CI fails the build if one is found.
- TypeScript strict mode. No `any` without a comment explaining why.
- Read the current official docs before using any dependency API. Never write framework or CMS config from memory. Pin versions.
- Environment variables are validated with Zod at startup. No secrets in code. Keep `.env.example` current.
- Validate all external input with Zod (forms, webhooks, CMS responses at the boundary).
- Server components by default. Client components only for real interactivity.
- Design tokens only. No hard-coded hex values in components. Emerald and white system, defined in DESIGN_NOTES.md.
- Comments are sparse and explain WHY, not what.
- Add a dependency only with a one-line justification in DECISIONS.md.

## Working rules
- Follow BUILD_BRIEF.md phases in order. Stop after each phase, report, and wait for approval.
- A task is done only after its acceptance check has actually run and passed. Report real command output. Say plainly what was NOT verified.
- One git branch per phase, small commits, PR description lists verification evidence.
- If an instruction is flawed or risky, say so before building and propose a fix.
- Be direct and concise. No preamble, no flattery, no filler.
- For anything visual, look at it before calling it done: render the page, capture screenshots at 360, 768 and 1280 pixel widths, and inspect them.

## Report format (end of every phase)
1. Two-sentence summary.
2. What was built.
3. What was verified, with real output.
4. What was not verified.
5. Deviations from the brief.
6. One "Critical Friction Point": the single biggest risk for the next phase.
