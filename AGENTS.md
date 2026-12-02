# Agent Instructions

## Working method
- Read this file, the README, contribution/build instructions, and the relevant source before editing. Trace the actual call path and data flow; do not infer behavior from filenames or old notes alone.
- Check the current branch, worktree status, diff, remotes, and submodules before changing anything. Preserve existing user edits and uncommitted work; never reset, clean, force-push, or overwrite it to make a task easier.
- Make small, reviewable changes. Prefer short sequential shell commands whose failures remain visible; do not use `set -e`, `exec`, or `exit` to bundle multi-step work.
- Distinguish implemented behavior from plans, guesses, and unverified hardware behavior.

## Plans, progress, and handoffs
- For substantial or multi-step work, keep the repository's plan, progress log, and engineering handoff current. Read them before work, update them as decisions or evidence change, and update the relevant documents at the end of each work session.
- Record what changed, why, exact verification performed (commands and CI run links when available), results, remaining gaps, and the next actionable steps. Do not mark work complete merely because code was written.
- Reuse the existing documentation structure. Create a new plan/progress/handoff document only when the work warrants a durable record; avoid duplicate or stale status documents.

## Verification and claims
- Before claiming success, inspect the diff and run the narrowest relevant tests, then broader build/integration checks affected by the change. Check formatting, generated outputs, and CI results where applicable.
- Add repeatable regression tests for bugs. Prefer deterministic fixtures and mocks; do not turn a test into a destructive or live-device operation.
- State exactly what passed, what failed, what was skipped, and what remains unverified. A host test, mock, or emulator result is not proof of physical-device behavior.

## Automation and upstream work
- Put repeatable, deterministic checks in CI when practical, so supported builds and regressions do not depend on a person remembering to run them. Extend existing workflows rather than adding redundant jobs.
- When fixing a defect in an upstream dependency or forked project, inspect the current upstream implementation and contribution rules. Keep local changes separable, preserve attribution and license notices, and send a focused upstream fix or backport when it is useful and accepted by that project. Do not blindly merge upstream or overwrite project-specific work.

## Project-specific guidance
This fork is a Python library and toolset for Ninebot/Xiaomi scooter communication, including BLE/serial backends and firmware operations.

- Firmware read/write, ESC/BMS access, and custom UUID behavior are device-sensitive. Test parsing and protocol logic with captured fixtures or mocks first; do not flash firmware or write scooter registers as an automated test.
- Preserve the README's ownership restriction: use tools only with devices the operator owns or is authorized to service.
- Record scooter model, firmware version, transport backend, and exact command for any real-device result. Treat unsupported models and unknown firmware layouts as unknown, not as compatible by inference.

## Regular upstream review

- This repository contains forked or adapted upstream code. At the start of work that touches inherited code, check the parent project's current development branch, recent commits, tags/releases, changelog, and contribution guidance.
- Review upstream currency at least monthly while the fork is active, and again before releases or major integrations. Record the date and exact upstream ref reviewed, relevant changes, and whether each was adopted, deferred, or rejected with a reason.
- Compare before syncing. Prefer focused backports or cherry-picks; do not blindly merge upstream or discard local adaptations. Verify API/build compatibility and run the affected tests after each adopted change.
- Send generally useful fixes to the owning upstream project when appropriate, preserving licensing and attribution. Link relevant upstream issues, pull requests, and source commits in the handoff.
