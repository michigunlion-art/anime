# Anime.js — CLAUDE.md

Anime.js is a fast, lightweight JavaScript animation library (v4.4.1). It works with CSS properties, SVG, DOM attributes, and plain JavaScript objects. The source is plain JavaScript with JSDoc annotations; TypeScript type declarations are generated from those annotations at build time.

## Repository layout

```
src/
  core/          # Internal primitives shared by everything
  timer/         # Timer class — base class for animations
  animation/     # JSAnimation class, tween composition, additive blending
  timeline/      # Timeline class + position parser
  animatable/    # Animatable (proxy-based reactive animation target)
  draggable/     # Draggable
  scope/         # Scope — isolated animation context per DOM subtree
  engine/        # Engine singleton — main rAF loop
  events/        # ScrollObserver (scroll-linked playback)
  easings/       # Easing functions: linear, steps, spring, cubic-bezier, irregular
  utils/         # stagger, random, time, number, target, chainable helpers
  svg/           # SVG drawable, morphTo, motionPath, helpers
  text/          # splitText, scrambleText
  waapi/         # Web Animations API (WAAPI) wrapper
  layout/        # AutoLayout
  types/         # Global JSDoc @typedef declarations only (no runtime code)

dist/
  modules/       # Per-module ESM + CJS output (preserves src directory structure)
  bundles/       # Single-file ESM + UMD bundles, minified and unminified

tests/
  suites/        # One .test.js per feature area (~30 files)
  setup.js       # Mocha root hook — resets DOM fixtures before every test
  utils.js       # Test helpers: chai expect, linked-list traversal helpers
  run.js         # Node test runner entry
  index.html     # Browser test runner entry

examples/        # Standalone demos (no build step, read-only reference)
```

## Core architecture

### Class hierarchy

```
Clock
  └─ Engine   (singleton, owns the rAF loop)
  └─ Timer    (base for all timed objects)
        └─ JSAnimation   (CSS/DOM/object tweening)
        └─ Timeline      (orchestrates multiple JSAnimations)
```

`Clock` provides framerate and playback-rate control and is the linked-list node container (`_head` / `_tail` / `_next` / `_prev`). Every container of children (Engine → Timers, Timeline → JSAnimations, JSAnimation → Tweens) uses this intrusive doubly-linked list instead of arrays for O(1) insert/remove.

### Internal data model

- **Tween** — smallest unit: tracks one property on one target. Contains decomposed from/to values and the easing function.
- **JSAnimation** — holds a linked list of Tweens built from user-supplied property params.
- **Timeline** — holds a linked list of JSAnimations (children), each with a `_offset` time.
- **Engine** — holds a linked list of all active Tickables; calls `tick()` on every rAF frame.

### Key singletons and global state

| Symbol | File | Purpose |
|--------|------|---------|
| `engine` | `src/engine/engine.js` | Main loop singleton |
| `defaults` | `src/core/globals.js` | User-overridable default params |
| `globals` | `src/core/globals.js` | Precision, timeScale, tickThreshold, editor hook |
| `scope.current` | `src/core/globals.js` | Active Scope during execution |

### Enums (numeric, not TypeScript enums)

Defined in `src/core/consts.js`:

```js
tweenTypes:       { OBJECT: 0, ATTRIBUTE: 1, CSS: 2, TRANSFORM: 3, CSS_VAR: 4 }
valueTypes:       { NUMBER: 0, UNIT: 1, COLOR: 2, COMPLEX: 3 }
tickModes:        { NONE: 0, AUTO: 1, FORCE: 2 }
compositionTypes: { replace: 0, none: 1, blend: 2 }
```

### Symbols used for duck-typing

`isRegisteredTargetSymbol`, `isDomSymbol`, `isSvgSymbol`, `transformsSymbol`, `proxyTargetSymbol` — all defined in `src/core/consts.js`. Used instead of `instanceof` checks to avoid coupling.

## Development workflow

Install once:
```sh
npm i
```

| Command | What it does |
|---------|-------------|
| `npm run dev` | Watches `src/**/*.js`, rebuilds ESM modules to `dist/modules/` and regenerates `*.d.ts` on every change |
| `npm run dev:test` | `dev` + browser test server running concurrently |
| `npm run build` | Full production build — deletes `dist/`, emits all module formats and all bundle variants |
| `npm run test:browser` | Launches browser-sync at `tests/index.html`; reruns on `dist/modules/` or `tests/suites/` changes |
| `npm run test:node` | Runs `tests/suites/node.test.js` via Mocha under Node.js |
| `npm run open:examples` | Serves `examples/` directory via browser-sync |

### Build outputs

`npm run dev` (incremental):
- `dist/modules/**/*.js` — ESM, one file per source module
- `dist/modules/**/*.cjs` — CJS equivalents
- `dist/modules/index.d.ts` (and sub-module `.d.ts` files) — TypeScript declarations

`npm run build` (full):
- Everything above, plus:
- `dist/bundles/anime.esm.js` / `.umd.js` — unminified bundles with embedded JSDoc types
- `dist/bundles/anime.esm.min.js` / `.umd.min.js` — minified bundles

### Module entry points

`package.json` `exports` maps each sub-path (`animejs/timer`, `animejs/animation`, etc.) to `dist/modules/<name>/index.{js,cjs,d.ts}`. `rollup.config.js` reads these exports to derive its `input` array automatically — new modules added to `exports` are picked up without editing the rollup config.

## Source conventions

### JavaScript + JSDoc (no TypeScript source)

All source files are `.js`. Type safety comes from JSDoc annotations checked by `tsc --noEmit`. Global shared types live in `src/types/index.js` (pure JSDoc, no runtime exports). Local types are defined inline in the file that uses them with `@import` tags.

```js
/**
 * @import { Tickable } from '../types/index.js'
 */
```

Run type checking:
```sh
npx tsc  # uses tsconfig.json — checkJs:true, noEmit:true
```

### Performance patterns

- **`/*#__PURE__*/`** — annotate IIFE or call expressions that are safe to tree-shake. Used on `shortTransforms`, `transformsFragmentStrings`, and similar module-level computations.
- **`Date.now` not `performance.now`** — sufficient precision for animation timings, faster, and works in Node.js.
- **`K = 1e3`** — default animation duration (1000 ms). Used throughout instead of the literal `1000`.
- **Short local variable names** in hot render/tick paths for V8 optimization; descriptive names everywhere else.
- **Linked lists** over arrays for engine/timeline children to get O(1) add/remove without index shifting.

### Type guards (helpers.js)

```js
isArr, isObj, isNum, isStr, isFnc, isUnd, isNil, isSvg, isHex, isRgb, isHsl, isCol, isKey
```

`isKey(a)` returns `true` when `a` is not a key in `globals.defaults` — i.e., it is an animatable property name rather than an animation option.

### Transform shorthands

`x`, `y`, `z` are valid shorthand aliases for `translateX`, `translateY`, `translateZ` (see `shortTransforms` in `consts.js`).

## Testing conventions

- **Framework**: Mocha (TDD interface: `suite` / `test`) + Chai (`expect` style)
- **Tests run against `dist/modules/`**, not `src/` — always build before testing
- **Browser tests** require a browser; `npm run test:browser` starts browser-sync and the page auto-reruns on file changes
- **Node tests** (`tests/suites/node.test.js`) cover non-DOM code paths

DOM fixtures are reset before every test by the `beforeEach` hook in `tests/setup.js`. Fixtures include a standard SVG element with shapes, div targets with various class names/inline styles, input elements, and text containers.

Test utility helpers (`tests/utils.js`):
- `getChildAtIndex(parent, i)` — traverse linked list to index
- `getChildLength(parent)` — count linked-list children
- `getTweenDelay(tween)` — returns `tween._delay`
- `browserIs.firefox` — UA sniff for browser-specific test conditions

When adding a new feature, add tests to the matching file in `tests/suites/` (e.g., new easing → `eases.test.js`, new SVG feature → `svg.test.js`).

## Making changes

1. Edit files under `src/`.
2. Run `npm run dev` so `dist/modules/` stays in sync.
3. Open `tests/index.html` via `npm run test:browser` and verify the relevant suite passes.
4. For Node-only changes, run `npm run test:node`.
5. Commit source changes and the rebuilt `dist/` together.

### What not to do

- Do not edit files in `dist/` by hand — they are generated.
- Do not add runtime dependencies; the library ships with zero runtime dependencies.
- Do not add TypeScript source files; all types come from JSDoc annotations.
- Do not skip the `/*#__PURE__*/` annotation on new module-level IIFE calls.
- Do not use `performance.now` — use `Date.now` (aliased as `now` from `helpers.js`).

## Branch conventions

- Upstream development happens on the `dev` branch (per `CONTRIBUTING.md`).
- PRs must target `dev`, not `main`/`master`.
- Each PR must reference an existing bug report or feature proposal issue.
