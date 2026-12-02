# AGENTS.md

These are the shared working rules for this repository. Read the nearest applicable AGENTS.md files: nested files add or specialize rules for their subtree. Follow the repository's CONTRIBUTING/build/security documentation as well; do not assume this file replaces it.

## 1. Establish the real state before changing anything

- Read this file, the README, the relevant architecture/design docs, contribution instructions, build/test instructions, and the source paths involved. Trace the real call path, data flow, ownership boundaries, and externally visible contracts before proposing a change.
- Inspect the current branch, upstream/tracking refs, recent commits, worktree status, staged and unstaged diffs, untracked files, relevant ignored/generated files, remotes, and submodules. Do not assume the default branch is the active development branch.
- Preserve existing user work. Never use reset, clean, forced checkout, force-push, or overwrites to make the worktree convenient. Do not silently stash, discard, or rewrite someone else's changes. Fetching references is not permission to merge or rebase them.
- Confirm which source tree, dependency version, generated artifact, board revision, game/ROM revision, or runtime configuration is actually in use. Old notes, filenames, branch names, chat summaries, and third-party claims are leads to verify, not ground truth.

## 2. Make evidence-led, reviewable changes

- Prefer the smallest change that solves the demonstrated problem. Follow existing architecture, APIs, naming, formatting, memory, timing, and compatibility constraints; avoid speculative abstractions or unrelated cleanup.
- Do not invent facts, measurements, pinouts, register meanings, protocol behavior, version support, or performance results. Check the source where possible. Distinguish source-backed facts, direct measurements, derived calculations, estimates, hypotheses, and plans.
- Preserve existing behavior unless a deliberate compatibility change is required. For changes to file formats, wire protocols, APIs, binary layouts, persistent data, or cross-repository contracts, identify consumers and migration/compatibility consequences first.
- Add focused regression coverage for confirmed bugs. Keep unrelated refactors separate so failures and review scope remain understandable.

## 3. Keep plans, progress, and handoffs current

- For substantial or multi-step work, first read the repository's existing plan, progress/status log, decisions, and handoff. Continue the existing record instead of creating competing documents.
- Update the plan when priorities, dependencies, scope, or sequencing change. Update progress as meaningful findings and verification arrive. At the end of each work session/turn that advances the project, update the relevant progress and handoff records.
- A useful progress entry records the date, what changed, why, exact files/commits, commands and CI run links, observed results, unresolved questions, and what remains unverified.
- A handoff must be independently actionable without chat history: current branch/ref and commit, worktree caveats, repository state, authoritative docs, verified facts, failed/blocked checks, artifacts/log locations, remaining risks, and ordered next steps.
- Do not create a plan/progress/handoff document for every trivial edit. Use the existing documentation structure and keep status statements consistent across README, roadmap, issue, plan, progress, and handoff.

## 4. Verify the actual target, not just the host build

- Identify the intended architecture, OS, toolchain, SDK/framework, board/device revision, runtime, and configuration before choosing verification. Run the narrowest relevant test first, then the broader build/integration checks affected by the change.
- Inspect test output and exit status, not just whether a command or CI job was started. Run applicable formatting, lint, static analysis, sanitizers, unit tests, integration tests, packaging checks, generated-file checks, and diff/whitespace checks.
- Use the most accurate and performant emulator available for the target when the required hardware/peripherals are modeled. Fidelity takes priority over raw speed. Prefer tests that run the real target firmware/software image over host-only approximations when that is supported.
- For ESP32 firmware, use qemu_esp32 for ESP32-S3 and ESP32-C5 paths when its SoC, board, and peripherals cover the test. Preserve chip-specific differences; do not assume a model for one ESP32 family member proves another. Add/run device-model tests as well as real-firmware integration checks where appropriate.
- For Game Boy Advance software, use mGBA or another validated GBA emulator for gameplay/reference behavior. For other non-native targets, select an emulator that models that actual architecture and peripherals; do not use an unrelated emulator merely because it is available.
- A host build, x86-64 CI run, mock, simulator, emulator, static analysis result, or PCB ERC/DRC pass proves only what that method covers. Use real hardware for electrical, analog, RF, thermal, acoustic, mechanical, sensor-accuracy, or timing behavior that the emulator does not faithfully model.
- Report exactly what passed, failed, was skipped, and remains unverified. Never turn a successful compile into a claim of runtime, compatibility, safety, or performance validation.

## 5. Use CI to make repeatable verification routine

- Put deterministic, repeatable checks in CI where practical. Extend existing workflows and matrices before creating overlapping jobs. Keep hardware-dependent and long-running performance tests separate from fast regression gates.
- Add a regression test and CI coverage when a defect can be reproduced reliably. Use fixtures/mocks for external services and hardware in routine CI; do not make workflows depend on live third-party endpoints or destructive device operations.
- For targets unavailable on standard x86-64 runners, use the appropriate emulator, cross-toolchain, container, or correctly configured self-hosted runner. State the limits of that lane.
- When changing a build matrix, toolchain, emulator, or generated artifact, verify the resulting workflow on the actual PR/branch head and inspect logs/artifacts. A workflow file existing or a job being queued is not a passing test.
- Consider scheduled CI for recurring upstream/version checks or drift detection when the repository has meaningful external dependencies; avoid noisy jobs that do not lead to actionable updates.

## 6. Review upstream and dependency changes regularly

This section applies whenever the repository is a fork or contains copied/vendored code, submodules, patches, generated code, or dependencies whose behavior/API materially affects this project.

- At least monthly while the integration is active, and before releases or major integration work, check the authoritative upstream project for changes: supported branches, commits, tags/releases, changelogs, security advisories, compatibility notes, and fixes for locally known issues.
- When starting work that touches an upstream-derived component, check again rather than relying on the last monthly review. Compare the exact local pinned/vendor/submodule revision with the current relevant upstream revision. Check the project's actual parent/source repository, not a similarly named project.
- Record the review date, upstream repository and exact refs/versions inspected, meaningful changes, and whether each was adopted, deferred, or rejected (with a reason). Keep this in the existing upstream/dependency notes, plan, progress log, or handoff; add a dedicated tracking file only when it is useful.
- Do not blindly merge or update to latest. Preserve local adaptations and patch provenance, review diffs and API/ABI changes, keep intentional pins, and adopt changes in focused, reversible units. Explain why a newer version is not yet safe to use.
- Run the upstream component's relevant tests plus this repository's integration/regression checks after adopting an update. Recheck license/copyright notices and security implications.
- When a fix belongs to an upstream project, contribute a focused patch/PR there when useful and welcome. Record the upstream issue/PR/commit and local backport/adaptation. Do not leave generally useful fixes indefinitely as unexplained private divergence.

## 7. Keep provenance, safety, and claims auditable

- For technical claims, retain useful provenance: source repository/path and commit or release, datasheet/document revision and page/table, firmware/model hash, tool version, measurement setup, or reproducible command. Give units and uncertainty where relevant.
- Keep raw observations separate from interpretation. Preserve negative results and contradictions; resolve them or label them unresolved rather than silently choosing the convenient result.
- Do not commit credentials, tokens, private keys, proprietary firmware/BIOS, copyrighted ROMs/assets, personal device data, or generated artifacts that the repository's policy excludes. Use synthetic fixtures or documented local inputs when possible.
- For physical or destructive operations, default to read-only and simulated checks. Require explicit authorization for writes, flashing, calibration, high-current tests, or other irreversible/risky actions; document the exact target, action, safe state, and recovery path.
- Review the final diff, generated files, status, and relevant tests before describing the result. Be precise about evidence and remaining limitations.

## 8. Terminal and Git workflow

- Prefer short, sequential terminal commands with visible outputs and clear failure points. Avoid hiding multi-step work in long shell chains or using set -e, exec, or exit to bundle ad hoc commands.
- Do not switch branches, merge, rebase, commit, or push unless the task and repository workflow call for it. Never force-push shared branches. Follow the repository's contribution process and preserve reviewable history.
- When reporting commands, use paths and options that exist in this checkout; verify capitalization and branch/ref names before relying on them.

## Project-specific rules

This fork is a Python library and toolset for Ninebot/Xiaomi scooter communication, including BLE/serial backends and firmware operations.

- Firmware read/write, ESC/BMS access, and custom UUID behavior are device-sensitive. Test parsing and protocol logic with captured fixtures or mocks first; do not flash firmware or write scooter registers as an automated test.
- Preserve the README's ownership restriction: use tools only with devices the operator owns or is authorized to service.
- Record scooter model, firmware version, transport backend, and exact command for any real-device result. Treat unsupported models and unknown firmware layouts as unknown, not as compatible by inference.

## Upstream and dependency maintenance

Fork parent: etransport/py9b.

Apply the monthly/major-work review procedure above to every fork parent, vendored or copied component, submodule, and material external dependency used here. Record the exact upstream refs and decisions in the existing project records.
