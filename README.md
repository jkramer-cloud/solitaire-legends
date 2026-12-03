# Solitaire Legends v0.6 — Complete Edition (release candidate)

A standalone, offline-capable PlayForge solitaire collection. Seven games, ten rule configurations, 17 face collections, 21 card backs (including four achievement rewards), 19 tables, and 86 in-game WebP assets. All previous art, game modes, scoring systems, comfort features, seasonal decks, achievements and atmosphere controls remain available.

## Run and host

- Open `index.html` alongside the `assets/` folder, or open the separately supplied standalone HTML file with embedded artwork. No server, accounts, or network libraries are required.
- For GitHub Pages, upload the full contents of this ZIP to the new repository root. Suggested repository slug: `solitaire-legends`. The intended game URL is `https://jkramer-cloud.github.io/solitaire-legends/` **after** the repository and Pages are configured; it is not confirmed live.
- The included `playforge-card.webp` is a promotional arcade card; it is not a screenshot or an in-game card face. The additional dragon on the cover is illustrative. `playforge-listing.json` supplies listing metadata for the separate homepage integration. The existing Back to PlayForge link targets `https://jkramer-cloud.github.io/?return=1`.
- No public repository creation, deployment or live homepage modification was performed during this build. Do not replace the homepage with this game's `index.html`.

## New in v0.6

- 51 certified winnable deals across all seven modes and eight rule configurations. New paths are replayed using the game's real move, draw, and King-removal functions, with state validation at every step. See `verified-solutions.json` and `verification-format.md` for reproducibility. Two- and four-suit Spider remain playable but do not have certified puzzles.
- Historical daily seeds through 2026-12-03 are unchanged. From 2026-12-04, configurations with verified pools use them. Two- and four-suit Spider daily challenges remain unverified. Dates are based on the device's local calendar. New separate verified slots for Klondike draw-one/draw-three and Spider difficulty; old Golf/TriPeaks slots retain their keys.
- Save manager can discard inactive saved games after confirmation. Completed records remain. Discarding an unfinished started competitive attempt counts as abandoned. Invalid stored game states and mismatched undo snapshots are filtered on startup; ordinary valid saves use the existing storage key. Export backups before upgrading, especially across file paths or browser origins. No automatic sync.
- Compact normal-mode layout on short desktop viewports; comfort mode and manual larger card sizing take precedence. Lazy gallery images and touch-friendly card interaction. The board can still scroll for long stacks or larger accessibility settings. Audio and animation remain optional; audio is quiet initially.

## Previous features

Klondike draw 1/3, Spider 1/2/4 suits, FreeCell, Pyramid, TriPeaks, Golf, Yukon. Classic, speed, efficiency and unranked relaxation scoring. Hints, undo, conservative foundation-only auto finish, local personal bests, separate saves, large-print Comfort Mode, left-handed mode, fullscreen, 30-day challenge calendar, 12 achievements, four unlockable backs, up to 200 recent competitive outcomes, JSON export/import, five procedural ambient soundscapes, three original synthesized music arrangements, card sounds, themed particles and victory effects.

## Limitations and release checklist

Read `QA-REPORT.md` for the tests actually run in this release. Native origin navigation and native localStorage testing remain blocked in the automated environment, so storage tests used simulated localStorage. A real browser download of a JSON backup succeeded. Physical Chromebook testing, native save recovery across reloads, subjective audio quality, extended performance measurement and final homepage publication are outstanding. Normal random deals are not guaranteed solvable; the verified library contains only the tested seeds. Competitive data is local and editable, not an anti-cheat or online leaderboard. Daily bonus targets are design objectives, not proven achievable on every deal.

The release is a candidate for classroom testing, not a claim of exhaustive gameplay or hardware certification. Do not erase earlier saves without a verified backup.
