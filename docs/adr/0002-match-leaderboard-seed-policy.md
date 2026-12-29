# Match the leaderboard bot's seed policy

Status: Accepted

## Context

Frontier previously tested seeds 0 through 999, a fresh 5,000-seed range, and registered Regression Seeds. The leaderboard bot's [`TISValidator`](https://github.com/zachtronics-leaderboards/zachtronics-leaderboard-bot/blob/main/src/main/java/com/faendir/zachtronics/bot/tis/validation/TISValidator.java) instead uses a deterministic 100,000-seed suite: a consecutive range starting at 100000 and each puzzle's explicit witness seeds from [`TISPuzzle`](https://github.com/zachtronics-leaderboards/zachtronics-leaderboard-bot/blob/main/src/main/java/com/faendir/zachtronics/bot/tis/model/TISPuzzle.java). The two systems could therefore disagree about whether a save passes, even when they use the same simulator and puzzle specification.

## Decision

Use the bot's seed policy for seed-dependent puzzles. If a puzzle has `n` registered Regression Seeds, configure the inclusive range `100000..(199999 - n)` and each registered seed separately. This gives 100,000 configured seeds. Continue recording the exact ranges and regression-list digest in each receipt.

Keep Fixed-Output Puzzles on fixed tests only. Their outputs do not depend on the seed, so random tests add no coverage; Frontier retains its prior behavior even though the bot configures a seed range for these puzzles.

The simulator's total-cycle limit is Frontier-specific and can stop execution before every configured seed runs. Accept the simulator's successful validation result and record the actual run count; invalid seeds may also be skipped for Exposure Mask Viewer.

Keep the witness seeds in Frontier's checked-in `regressions.json` rather than fetching the bot source during verification. This keeps verification deterministic and offline-capable.

## Consequences

- New submissions and reverified seed-dependent saves use the same deterministic seed selection as the leaderboard bot, subject to Frontier's total-cycle limit.
- The previous fresh random sample and seeds 0 through 999 are no longer part of verification.
- Adding or changing Regression Seeds changes the tested suite and its receipt digest. Any seed-suite policy change requires re-verifying saved entries and reviewing resulting frontier and archive changes.
- Exposure Mask Viewer may execute fewer than 100,000 tests because invalid seeds are skipped.
