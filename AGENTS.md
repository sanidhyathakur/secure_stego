# SecureStego agent instructions

## Start each task here

1. Read the user’s request and locate the relevant section of [project-walktrough.md](project-walktrough.md). For edits, inspect `git status --short` and preserve existing work. Start from the real entry point and trace its callers and data contracts.
2. Check the routing table below and search `docs/skills/index.md` when available before planning implementation. Match the task to its closest workflow. Read the selected skill or playbook and the references needed for this task. If a local skill is unavailable, search the relevant upstream checkout for its README and `SKILL.md` files. If neither applies, proceed with the engineering defaults below.
3. Keep the acceptance check concrete. For broader changes, state the behavior, affected boundary, and verification plan. Carry out in-scope edits and checks, retry recoverable failures, and report the checks and their outcomes.

| Task | Start with |
| --- | --- |
| Explain a flow or debug a defect | Trace the symptom from browser to API to helper. Use local `follow-breadcrumb` when available or the pstack `investigation.md` / `bug-fix.md` playbook. |
| Implement a feature or refactor | Use the engineering defaults below. For cross-layer design, consult pstack `feature.md` or `refactoring.md`. Use gstack `plan-eng-review` for complex plans. |
| Review a diff or PR | Use the gstack `review` workflow or local `mini-pr-review` when available. Ground findings in changed code and observable behavior. |
| Verify UI behavior | Use local `web-app-ui-validation` when available or gstack QA. Verify the affected journey in a local browser and inspect its network responses. |
| Compare behavior before and after a structural change | Use local `refactor-behavior-audit` when available or capture and compare the same outputs on both versions. |

The pstack playbooks live in `agent-resources/cursor-plugins/pstack/skills/poteto-mode/playbooks/`. Gstack is under `agent-resources/gstack/`. Apply Multica’s Karpathy-inspired guidelines from `agent-resources/andrej-karpathy-skills/CLAUDE.md` through the defaults below. Repository guidance and the user’s request govern scope. Review the selected workflow before invoking any installer, hook, script, delegation, external service, or publishing action it mentions. A cloned library is reference material. Use host-native tools for unsupported steps and keep external actions within the user’s authorization.

## Engineering defaults

- Think before coding. Read nearby callers and tests, identify assumptions, and resolve uncertainty with code or a targeted local check. Ask when product choices materially change the requested outcome.
- Keep changes surgical. Reuse existing components and helper functions, retain existing public behavior, and introduce abstractions when concrete duplication warrants them. Remove unused code introduced by the change.
- Debug from evidence. Reproduce with synthetic images, inspect the browser request or Flask response, and isolate the failing layer. Capture the baseline first when the result can be measured.
- Treat multipart names, response fields, image bytes, and output URLs as contracts. Preserve existing file compatibility when changing the image format or recovery pipeline. Keep stego artifacts lossless and keep raw recovery available when enhancing a result.
- Validate at the server boundary. Keep image decoding and transformations separate from HTTP and SMTP decisions where practical. Design disk writes and email side effects for failures, retries, and concurrent requests. Test SMTP with a stub and use disposable RSA keys.
- Keep credentials, private keys, and private images out of prompts, logs, diffs, and reports. The repository already tracks sensitive-looking historical artifacts. Use synthetic fixtures and temporary storage for new checks.

## Where to work and how to verify

- `src/pages/Encrypt.tsx` and `src/pages/Decrypt.tsx` own the browser workflows. `src/components` owns reusable UI and histogram rendering. `backend/app.py` owns Flask routes, embedding, recovery, RSA, and SMTP. `backend/clahe_enhance.py` owns CLAHE, histograms, and PSNR.
- For frontend changes, run `npm.cmd run typecheck`, `npm.cmd run lint`, and `npm.cmd run build` from the root. For browser workflows, check success, errors, and reset through the normal UI with Vite forwarding `/api` to Flask.
- For backend changes, prefer Flask’s test client with isolated upload and output paths and explicit assertions on status, payload, and output bytes. Run `backend/test_pipeline.py` in a disposable copy because it writes fixture names tracked in this repository. See the walkthrough for the command and coverage.
- Keep agents in the project root for new tasks. A new session picks up project instructions. Include the selected workflow and actual verification results in the handoff, especially if a dependency or environment blocked a check.
