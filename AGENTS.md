# AI Agent Instructions — ROCKEY WAR CHESS

Read README.md and this file before changing code. Follow the shared DORI Professional Development System proposed in https://github.com/Rockey-Jason/doldol-site/pull/75; existing game rules and compatibility requirements remain authoritative.

## Product invariants
- Preserve the 12×12 board, all established piece movement/attack rules, special abilities, turn timing, status effects, victory conditions, undo/redo behavior, and existing saved-state contracts.
- Treat README's explicitly locked rules as compatibility requirements. Do not rebalance or reinterpret them unless the user explicitly requests it.
- Preserve the persistent board DOM, incremental rendering, requestAnimationFrame scheduling, real-piece animation, and worker-based AI boundaries unless a measured reason and regression tests justify a change.
- Do not introduce paid infrastructure or expose secrets.

## Workflow and verification
- Inspect engine, UI, AI worker, tests, and deployment setup before editing.
- Work on a feature branch; make small, reversible changes.
- Run the existing `test-engine.mjs` and any relevant browser/build checks.
- Add regression tests for every changed rule and state transition.
- Test mouse, touch, responsive layouts, animation, and AI responsiveness where applicable.

## Quality bar
Verify visual alignment, legal move/attack indicators, interaction feedback, animation continuity, mobile usability, and performance. Report what was actually tested; local WebRTC tests do not prove reliable real-world online play.
