# Changelog

All notable changes to **Orrery Commutator** are documented in this file.

## [1.1.0] - 2026-12-20

### Added
- MIT `LICENSE`, `package.json` (`npm test`), and automated GitHub Actions verification workflow (`.github/workflows/verify.yml`).
- `OrreryStorage.getSummaryStats()` summary helper and JSDoc annotations across storage and audio modules.
- Ascending harmonic combo multiplier cue (`playComboUp`), ball trajectory velocity vector cue, and golden core unlock shimmer when all switches are active.
- Expanded `tests/verify.js` checks for pulse cooldown, summary stats, and CI/package metadata, plus `aria-pressed` mute state sync and ring-switch null guards.

## [1.0.0] - 2026-12-06

### Added
- 2D steampunk-space mechanical sports gameplay rendered on HTML5 Canvas.
- Three progressive playable arenas (Orbital Training, Mechanical Arena, Cosmic Championship).
- Sub-stepped circular arc collision and momentum transfer physics engine (`js/physics.js`).
- Procedural Web Audio API synthesizer and clockwork ambient music loop (`js/audio.js`).
- Persistent localStorage scoreboard, best times, and Gold/Silver/Bronze medals (`js/storage.js`).
- Automated Node.js verification suite (`tests/verify.js`).
