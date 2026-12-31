# Spectro-Cube

Rubik's Cube scanner and solver web app. Uses a phone/webcam camera to scan each face of a physical cube, validates the state, then solves it with animated 3D playback.

## Tech Stack

- **React 19** + **TypeScript 5.8** + **Vite 6**
- **Three.js** for 3D cube rendering, **GSAP** for animations, **Framer Motion** for UI transitions
- **cubing.js** for Kociemba solving algorithm (run in Web Workers for non-blocking solve)
- **Tailwind CSS v4** for styling (glass morphism dark theme)
- **Vitest** + **React Testing Library** for tests

## Commands

```bash
npm run dev       # Dev server on http://0.0.0.0:3000
npm run build     # Production build to /dist
npm run preview   # Preview production build
npm test          # Run all tests (vitest run)
npm run lint      # Type check (tsc --noEmit)
npm run clean     # Remove dist/
```

## Project Structure

```
src/
  App.tsx                      # Root: 3-phase wizard (Scan -> Verify -> Solve)
  components/
    Scanner.tsx                # Phase 1: camera-based HSV color detection per face
    Verifier.tsx               # Phase 2: cube state validation + manual correction
    Solver.tsx                 # Phase 3: ThinkBar sequence + move-by-move playback
    ThinkBar.tsx               # Cinematic 20s solving animation UI
    CubeRenderer.tsx           # React bridge to Three.js engine
    CanvasOverlay.tsx          # 2D grid overlay for manual color override
  engine/
    ThreeCube.ts               # 3D cube: 26 cubies, 54 facelets, rotation animations
    ThinkBarOrchestrator.ts    # 3-phase orchestration: validate -> solve -> ghost preview
    CubeStateManager.ts        # Reactive state bridge (CV -> State -> Renderer)
    ColorBlindMode.ts          # Accessibility: face labels (U/D/L/R/F/B)
    solverPool.worker.ts       # Web Worker for parallel Kociemba solving
  lib/
    cubeUtils.ts               # Color detection, validation, KPattern conversion, types
    solver.worker.ts           # Solver worker implementation
  services/
    GlareDetector.ts           # Camera glare detection via HSV brightness analysis
    HapticService.ts           # Vibration feedback patterns
```

## App Flow

1. **Scan** - Camera scans 6 faces sequentially (U, F, R, B, L, D). HSV color detection classifies each sticker. Auto-capture when colors stabilize.
2. **Verify** - 5-point validation (sticker count, center integrity, edge/corner validity, parity). Interactive 3D cube with per-face editing.
3. **Solve** - ThinkBar orchestrates: validation reveal (0-5s), parallel Kociemba solve across 8 orientations (5-15s), ghost solve preview (15-20s). Then step-by-step animated playback.

## Key Patterns

- **No external state library** - custom CubeStateManager with observer pattern
- **Web Workers** for solving to keep UI responsive
- **All components have matching .test.tsx/.test.ts files** (15 test files)
- Dark theme with glass morphism (`bg-zinc-900/40 backdrop-blur-xl`)
- Mobile-first: back camera default, haptic feedback, touch-friendly

## Deployment

GitHub Pages at `https://Kasper166.github.io/Rubiks-Cube-Solver/` (base path: `/Rubiks-Cube-Solver/`).

## Change Log

### 2026-04-09 — Bug fixes & debug mode
**Bug fixes (8 total):**
- `Scanner.tsx` — Stale closures in `detect()` rAF loop fixed by mirroring state into refs (`facingModeRef`, `manualOverridesRef`, `currentFaceRef`, etc.)
- `Scanner.tsx` — Canvas now draws only the guide area (not the full stretched frame) so top/bottom row sampling aligns with what the user sees on screen. Uses `videoContainerRef` to compute the guide's position in video-frame coordinates at runtime.
- `Scanner.tsx` — `facingMode: { ideal: ... }` so laptop cameras (user-facing only) no longer fail to start
- `CanvasOverlay.tsx` — Color picker popover was clipped by `overflow-hidden` parent; added `popoverDirection` prop (default `'above'`) so it opens upward
- `cubeUtils.ts` — Dark achromatic pixels (`v < 15 && s < 25`) correctly fall back to `'blue'`; saturated dark pixels now use hue-based classification instead of always returning `'blue'`
- `solver.worker.ts` — Wrong field name (`solution` → `moves`) in `postMessage` payload
- `ThinkBarOrchestrator.ts` — Added error logging to silent `worker.onerror` callback
- `ThinkBar.tsx` — Missing `threeCube`, `onComplete`, `onError` deps in `useEffect`
- `Verifier.tsx` — `initialState` deep-cloned on init to prevent shared-reference mutations
- `package.json` / `tsconfig.json` — Removed `@types/jest`, switched to `@testing-library/jest-dom/vitest`, added `skipLibCheck` to fix type conflicts with vitest globals
- `Solver.tsx` — Move-list buttons now guard against jumping index during animation

**New feature:**
- `Scanner.tsx` — CV debug mode (`🐛` button): shows the exact image the algorithm samples, sampling points with detected colours, override/forced indicators, unique colour count, and glare %. Useful for diagnosing scan issues on any device.

### 2026-04-10 — Dynamic cube detection & 3D live preview
**New features:**
- `Scanner.tsx` — Dynamic cube region detection replaces the fixed 256×256 guide box. Every 3rd frame (≈20 Hz) a `detectCubeRegion()` helper downsamples the visible video area to 160 px wide, builds integral images of brightness and saturation, then sweeps candidate square sizes scoring each by: cell saturation, cell-vs-border contrast, and dark inner grid lines. The 3×3 sampling grid follows the detected region so the user can hold the cube anywhere in frame (including slightly off-centre or tilted). Exponential smoothing (α=0.45) prevents jitter.
- `Scanner.tsx` — Fallback mode: if no cube is detected for 3 s, the overlay warns "Couldn't auto-detect — align cube face in box" and reverts to the original centred guide box. Detection resumes automatically if a cube reappears.
- `Scanner.tsx` — 3D preview now shows grey (`#6b7280`) for unscanned faces, live camera colours for the face currently being scanned, and confirmed colours for already-captured faces. Driven by new `capturedFaces: Set<FaceName>` state updated inside `captureFace()`.

**UX changes:**
- Removed the fixed scan guide box as the primary UI; the bounding quad now tracks the cube dynamically and turns green when `assessCubeFaceConfidence` is satisfied.
- Status label adapts: "Show the cube — try moving it closer" / "Locking on cube…" / "Cube detected — freeze or hold still" / fallback warning.

### 2026-04-11 — Detection state FSM & enhanced cube face confidence
**Refactor:**
- `Scanner.tsx` — Replaced boolean `cubeDetected` + `fallbackMode` states with a single 3-state FSM: `DetectionState = 'SEARCHING' | 'LOCKING' | 'LOCKED'`.
  - **SEARCHING**: No cube region detected for > 3s. Fixed amber guide box shown, "No cube detected — show a face to the camera".
  - **LOCKING**: Cube region found but `assessCubeFaceConfidence < 0.50`. Dynamic white border quad shown, "Locking on cube…".
  - **LOCKED**: Confidence ≥ 0.50 for ≥ 5 consecutive frames. Dynamic emerald border + glow, "✓ Cube detected — hold still". Only in this state is color classification sampled and displayed.
  - Hysteresis prevents flicker: enter LOCKED at confidence > 0.50, drop back to LOCKING only when confidence < 0.30 for 3+ consecutive frames.

**Enhanced `assessCubeFaceConfidence(ctx)`:**
- Now computes 4 weighted signals instead of 2 for improved robustness:
  - `borderDarkScore` (0.30) — plastic borders at 1/3 & 2/3 marks are dark (< ~45 brightness)
  - `contrastScore` (0.25) — sticker centres are bright relative to borders (80+ gap)
  - `colorVariance` (0.25) — dominant hues at 9 cell centres vary widely (3-6 distinct hues on real face, circular variance to handle red's 0°/360° wraparound)
  - `saturationScore` (0.20) — average HSV saturation of cell patches is high (> ~0.4 indicates vivid stickers, < 0.1 is dull wall/paper)
  - Final score is weighted sum; real cube faces reliably score > 0.5, blank walls < 0.3.

**UX improvements:**
- Color grid no longer updates while SEARCHING/LOCKING, eliminating confusing garbage colors in the live preview and 3D model until cube is locked.
- Auto-capture now requires LOCKED state (implicit via gridColors sampling), reducing false captures on partial detections.
- Debug panel shows real-time detection state (SEARCHING/LOCKING/LOCKED) with colour coding.
