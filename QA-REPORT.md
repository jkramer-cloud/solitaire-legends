# v0.6 validation report

## Passed

- Chromium DOM execution: 40 seeded layouts (4 seeds × 10 configurations) equal to v0.5.
- 365 historical daily challenge specifications match v0.5 through December 3, 2026.
- All 51 stored solution witnesses reached the real victory condition via game move/draw/King functions; each intermediate state passed the card identity/count and metadata validator.
- Wins by configuration: Golf 16, TriPeaks 16, Pyramid 5, Klondike draw-one 3, Klondike draw-three 3, FreeCell 3, Yukon 3, Spider one-suit 2.
- Verified library displayed 51 playable entries; independent save switching and confirmed inactive-save removal; backup structural validation.
- Mobile-width test at 390 × 844; compact layout at 1366 × 768; touch stock and tableau-to-foundation input on Chromium's simulated touch device.
- Actual JSON backup download event and file content inspection under the simulated-storage page; audio activation and silent-mode controls.
- No JavaScript page errors during these tests.
- All 86 previous in-game WebP assets are byte-identical; all 32 previous verified witnesses preserved.

## Not completed

- Two- and four-suit Spider certified winning paths; exhaustive state-space or all-seed validation.
- Native file or HTTP origin navigation/storage/reload (blocked by environment policy); physical Chromebook/iPhone tests and long-running hardware performance measurements; subjective listening quality.
- Live public repository or homepage integration. The packaged game and arcade listing assets are ready for a separate deployment step.

Engine replay tests bypassed visual rendering and persistence for speed while invoking the actual move logic and validation. UI tests independently exercised rendering and controls. The absence of reported errors is limited to the executed tests.
