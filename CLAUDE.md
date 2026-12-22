# pad-core

## This repo is
Theory calculations, data definitions, and pad rendering pure functions library.
**SSOT for the entire pad ecosystem.**

## Dependencies
None.

## Depends on me
- 64-pad-visualizer (Web)
- master-rhythm-chart (Web)
- 64-pad-clap (future: CLAP plugin)
- 64-pad-vst (future: VST3/AU/Standalone)

## Build type
Library (ES module + script tag compatible via conditional `module.exports`)

## Module structure
| File | Content |
|------|---------|
| `data.js` | Constants: SCALES, KEY_SPELLINGS, BUILDER_QUALITIES, TENSION_ROWS, GRID, etc. |
| `theory.js` | Pure theory functions: voicing, chord naming, parent scale search, etc. |
| `render.js` | SVG pad rendering: grid, boxes, degree names. Uses `PAD = GRID` alias. |

## Conventions
- All shared functions use `pad*` prefix (padPitchClass, padCalcVoicingOffsets, etc.)
- All functions are **pure** — no global state reads, state passed as arguments
- Internal helpers use `_` prefix (_psKeyName, _getParentScaleAbsPCS)
- Browser: loaded via `<script>` tag, functions become globals
- Node: `if (typeof module !== 'undefined') module.exports = {...}`

## Theory & Notation Rules
- **UST**: educational "shell + upper triad" notation only; do not label voicings without a shell as UST.
- **Root-relative pc8**: separate harmonic roles rather than collapsing by pitch class alone — clean aug/`#5` is structural, plain triad + pc8 is `b6` color, and `b13` applies only in seventh/altered-tension contexts containing `b7` (avoid `addb13` in auto-detection; prefer complete conventional inversions over unexplained `b6`/`b13` color; do not hard-suppress valid `minor7+b13` candidates, rank as lower-confidence).
- **Spelling & markers**: limit `△` to the major triad marker inside UST fraction displays (keep `maj`/`Maj` for normal chord display). Prefer flat spelling when natural in key context (e.g. `Bb` over `A#`).

## Testing
```
npm test        # vitest run
npm run test:watch  # vitest watch mode
```

## Referential integrity rules
- **This repo is the SSOT for theory calculations.** Write changes here only.
- Changes here affect all dependent apps. Run their tests too.
- App-side code must NOT redefine theory functions. Use thin adapters that call pad-core.
- Integration method: git submodule only. No npm, no copy.
