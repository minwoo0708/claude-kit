---
name: flutter-contrib
description: Work on a flutter/flutter issue from the user's fork. Given an issue number, first check whether the issue can be worked on, then show a plan that follows all of Flutter's contribution rules, wait for the user's approval, and only then edit, commit locally, and (after a second approval) open a draft PR. Use when the user says they want to work on, investigate or fix a Flutter issue or PR, or types /flutter-contrib <issue number>.
argument-hint: "<issue number or URL>"
---

# Flutter contribution workflow

Issue to work on: `$ARGUMENTS` (if empty, ask the user which issue and do nothing else).

Reply to the user in Korean.

The flow has two gates. Nothing is edited, branched, committed or pushed before gate 1 (plan approval). Nothing is pushed and no PR is opened before gate 2 (push approval).

## Environment

- Fork clone: `C:\Users\master\Documents\GitHub\flutter`. Remotes: `origin` = the user's fork (`minwoo0708/flutter`), `upstream` = `flutter/flutter`. Default branch: `master`.
- Work on ONE issue at a time in this shared folder. Run `git branch --show-current` and `git status`; stop and tell the user if the tree is dirty.
- Never touch, reset, rebase or force-push another issue's branch (for example `docs/accessibility-reduce-motion`, PR `#196954`).
- The user-level hook `~/.claude/hooks/flutter-contrib-guard.js` enforces part of Flutter's rules in this repo. If it blocks a command, explain why and do not work around it. The hook cannot check everything below, so follow this whole file, not only what the hook blocks.

## Phase 1: Check that the issue can be worked on (read-only)

Use `gh` (read-only commands only) and the repo files. Do not edit anything in this phase.

1. **Read the whole issue.** Body, every comment, labels, state, assignees, milestone, and cross-references in the timeline.
2. **Run these checks and report each result:**
   - The issue is open, not a duplicate, and not waiting for more information from the reporter.
   - No assignee, and nobody in the comments says they are working on it or plans to (quote who and when).
   - No open or merged PR already fixes it. Search `flutter/flutter`, and also `flutter/packages` and `flutter/website`, by issue number, linked PRs and cross-references. A `has partial patch` label means a partial PR exists; read it.
   - The user's open non-draft PRs in `flutter/flutter` (`gh pr list -R flutter/flutter --author @me --state open`). Contributors without write access may have at most 2 open non-draft PRs per repository; drafts do not count. If the user is at the limit, say so.
   - Scope: whether the fix needs an RFC or design doc, is a breaking change (needs a migration guide), needs an engine build, or needs a device or platform that cannot be checked here.
3. **Verify from code.** Read the relevant code, reproduce the claim from the source where possible, and base every statement on what was read. State plainly what could not be verified (device behavior, platforms not read, tests not run).
4. **Give a verdict** in Korean: `작업 가능`, `주의 후 가능` (list the cautions), or `작업 불가` (list the reasons). On `작업 불가`, stop and do nothing else. If someone else is already on it, say so and stop.

## Phase 2: Plan, then wait (gate 1)

Before writing the plan, read the current versions of `docs/contributing/Style-guide-for-Flutter-repo.md` and `docs/contributing/Tree-hygiene.md` in the repo, plus the style or testing docs of the area being changed, so the plan follows the rules as they are today and not from memory.

Show the plan to the user in Korean with these parts:

1. **Issue summary and verdict** from phase 1.
2. **Root cause or goal**, with the code locations that support it.
3. **Planned change**: which files, what changes, and why this is the minimal change. Unrelated cleanups go into a separate PR, never into this one.
4. **Tests**: which test files will be added or changed and what they check. For a change that is exempt, name the exact automatic exemption (only comments or docs, only `.md`, only `.github` or `.ci.yaml`, or pure code removal that does not fix a bug). Code removal that fixes a bug still needs a test. Any other exemption must be granted by a reviewer or tech lead (`test-exempt` label), never assumed. If a reviewer asks for a test, a test is needed even for exempt kinds.
5. **Rules checklist**: list which of the rules below apply to this change and how the plan satisfies each.
6. **Commands and checks** that will be run (format, analyze, which tests) and what cannot be run.
7. **Draft commit message** (subject, body explaining problem and solution, `Fixes #<issue>`) and the **branch name**.
8. **Risks and unverified points.**
9. **What the user must do personally** (see "What only the user does").

End with a clear question asking for approval. **Wait. Do not edit files, create a branch or commit until the user explicitly approves.** If the user asks for changes to the plan, revise and ask again.

## Phase 3: Work (after gate 1 approval)

1. `git fetch upstream`, then `git switch -c <short-name> upstream/master`.
2. Make the minimal change from the approved plan. If the work needs to go beyond the plan, stop and ask again.
3. Run the checks from the plan:
   - Dart files: `dart format --output=none --set-exit-if-changed <files>` (fix with `dart format <files>` if it fails).
   - Engine C, C++ and Objective-C files: `buildtools/<OS>/clang/bin/clang-format --style=file -i <files>`.
   - Run the new or affected tests and analysis for the touched package where feasible. Say honestly what was not run.
4. Re-read the full diff (`git diff upstream/master`) against the rules checklist before committing. Check for trailing spaces, license headers on new files, and stray files.
5. **Commit locally.** The message has a subject, a body that explains what the problem was and what the solution is, no `@mentions`, no "Reland", and ends with `Fixes #<issue>`. Do not push.
6. **Report** in Korean: what changed, which checks were run and passed, what was not verified. Show the diff summary and, for visible changes, the screenshots (see "Emulator screenshots").

### Emulator screenshots

When the change is visible (UI, text, behavior on screen), check it on an emulator before committing and show the user screenshots. Skip this for changes with nothing to show (comments, docs, internal logic) and say why in the report. Include this step in the plan of phase 2.

1. Do not start the emulator yourself. Ask the user to turn it on, and wait for the reply.
2. Confirm the connection with `adb devices` and `bin/flutter devices`. If it is not listed, say so and ask again.
3. Run a small reproduction app or an existing example with this repo's `bin/flutter`. Keep a temporary app outside the repository.
4. Capture from Bash with `adb exec-out screencap -p > <folder outside the repo>/<name>.png` (PowerShell `>` corrupts PNG files). Take before and after shots where possible.
5. Open each image to check it, send the files to the user, and explain in Korean which screen it shows and what changed.
6. Never commit screenshots. The user attaches them to the PR.

If the screen differs from what was expected, report it and stop. If the emulator cannot be used or the user says to skip, report the screen as unverified and do not claim it was checked.

## Phase 4: Push and PR (gate 2)

Only after the user explicitly approves pushing:

1. Push to `origin` only, never to `upstream`, never to `master`. Use plain `git push -u origin <branch>`; force pushes only with `--force-with-lease` and only if the user asks (be careful with golden tests).
2. Update with `git fetch upstream` and `git rebase upstream/master`, never merge.
3. Open the PR with `gh pr create --draft`, using a body file (UTF-8) built from `.github/PULL_REQUEST_TEMPLATE.md`. Keep the whole template, including `## Pre-launch Checklist`, and include the issue link and `Fixes #<issue>`. Do not use `--fill` or an empty body.
4. Check the description against the real diff and tests; every statement must be true.
5. Tell the user the PR link and the remaining steps they must do (below).

## Rules from Flutter's contributor docs

### Process
- Contributors without write access may have at most 2 concurrent open non-draft PRs per repository. Draft PRs are exempt.
- The CLA must be signed. A failing `cla/google` check moves the PR to draft and it gets no review. The user is responsible for this.
- Large designs and breaking changes need the RFC process first. A breaking change needs a migration guide.
- Keep unrelated changes in separate PRs, because a revert reverts the whole PR.
- Rebase onto `upstream/master`; never merge. Be wary of force pushing because of golden image tests.
- Commit messages need detail (problem and solution) and no `@mentions`. No "Reland"; a re-land uses the original message plus links to the original and revert PRs. At most one "Revert" in a message.
- Every PR needs review. A normal contributor's PR needs 2 approvals from `flutter-hackers` members, at least one from a Committer or Maintainer. Reviewers (not the contributor) add the `autosubmit` label. If nobody reviews within two weeks, the user may ask in Discord (#hackers); do not nag on the PR.
- The `tree-status` and `Google Testing` checks can fail for reasons unrelated to the PR. Do not try to fix them in the PR.

### Tests
- Every change in `flutter/flutter` needs tests unless an automatic exemption applies (see Phase 2, item 4).
- Only reviewers and tech leads grant other exemptions.

### Formatting and style
- Lines must not end with spaces. Files end with a newline, no blank line at the end.
- New source files need the Flutter license header (`// Copyright 2014 The Flutter Authors. All rights reserved.` plus the BSD line; `#` comments for Python, gn, sh, yaml).
- Dart: formatted with `dart format`. Engine C, C++ and Objective-C: `clang-format --style=file`.
- A space after flow control keywords: `if (`, `for (`, `while (`, `switch (`, `catch (` (the CI analyzer checks this).
- No new in-body `new` constructor syntax until May 2027. No primary constructors for framework widgets.
- Framework code (`packages/flutter/lib`): no `print()`, avoid `part of`, avoid naming a `library`, avoid timers, timeouts and sleeps.
- TODOs look like `TODO(github-username): ... <issue link>`. A skipped test needs an issue link or `[intended]` on the same line.
- `// ignore:` comments need a bug link (temporary) or an explanation (permanent).
- Do not check in comments that ask questions.
- Deprecations use the standard `@Deprecated` form ending with "This feature was deprecated after v<version>." and need a migration guide.
- Follow the Style guide for API design (naming, documentation of every public member, avoiding unneeded abstractions) as read in phase 2.

### Dartdoc
- First paragraph is one short sentence. End sentences with a period.
- No "you" or "we". No imperative voice (prefer "Consider ..."). Never "simply", "just", "easy" or "obviously". No "Note:", "above" or "below".
- Use `[name]` for references to properties and classes. Add "See also:" breadcrumbs.

## AI policy (CONTRIBUTING.ai.md)

- Do NOT post issue or PR comments, reviews or replies. Give the user a draft instead; the user posts it themselves.
- Do NOT run `gh pr ready` or merge. The user marks the PR ready after reviewing every change.
- Leave these PR checklist boxes UNCHECKED: "I read the Contributor Guide", "I read the AI contribution guidelines", "I read the Tree Hygiene", "I read and followed the Flutter Style Guide", and "All existing and new tests are passing". Only the user can attest to them, or CI results for tests.
- Do not create planning, notes or agent files in the repository (`PLAN.md`, `NOTES.md`, `.claude/` and the like).
- Do not replace the PR template with free text. The description must match the changes.
- Verify every claim written in the PR description and never say feedback was addressed unless the change really was made.
- Do not use AI to stand in for human discussion: when a reviewer comments, give the user a short summary and a draft, and make the requested change only after the user agrees.

## What only the user does

Say these explicitly in the plan and after opening the PR:
- Sign the CLA and check that `cla/google` passes.
- Review every AI-generated line and the PR description, understand the code, and be able to discuss it with reviewers.
- Check the PR checklist boxes that attest personal reading, and mark the PR "Ready for review".
- Post comments, replies and review responses on GitHub.
- Ask for a review in Discord if nobody has reviewed after two weeks.
