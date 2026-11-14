# Copilot instructions — Second Draft

## What this is
Second Draft is a writing-focused application (built for the Clover team's hackathon entry and kept as a living product): a Python package in `second_draft/`, tests in `tests/`, and a static front page at `index.html`. Read `README.md` first — it is the product's own description of what it does — and `RUN-TRANSCRIPT.md` for how it has actually been exercised.

## Working rules
- Keep changes small, focused, and reviewable. This codebase values working software over architecture for its own sake: fix or build the thing in front of you, in the style already present.
- Every behavior change needs a test in `tests/` (pytest). Run `python -m pytest -q` before proposing a PR and report the real result — never claim a pass you did not run.
- The Python package and the static front page are separate surfaces: a change to one does not imply the other works. Verify each surface you touch.
- Do not invent integrations. If a feature depends on an external service, model, or API that is not wired in the repo, implement an explicit unconfigured seam and say so plainly rather than simulating success.
- Match existing naming and structure in `second_draft/`; prefer the standard library unless a dependency is already in use.

## Guardrails
- Never commit credentials, API keys, tokens, or personal data. Secrets belong in environment variables only.
- Spending, publishing, external messaging, deletion, and release actions require the repo owner's explicit approval. Work through pull requests; no automatic merges.
- Report in the form: what changed, what evidence verifies it (test output, commit), what remains stubbed or blocked.
