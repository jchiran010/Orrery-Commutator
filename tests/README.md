# Orrery Commutator Verification Tests

Run the automated verification suite from the repository root:

```bash
npm test
# or directly:
node tests/verify.js
```

## Checks Performed
1. Required project files, CI workflow, and SVG assets existence.
2. JavaScript syntax validation across all 6 modules (`audio.js`, `storage.js`, `physics.js`, `levels.js`, `renderer.js`, `main.js`).
3. Exact 3-level structure and difficulty metadata validation.
4. Full 60 Hz physics simulation solving Levels 1, 2, and 3 end-to-end.
5. Kinetic pulse cooldown guard, timed gate auto-reset, and `OrreryStorage` summary stats persistence.
