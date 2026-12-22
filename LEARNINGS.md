# Echo — Learnings

Running log of decisions, gotchas, and non-obvious findings from the build.
Newest at the bottom of each section.

---

## Decisions with rationale

### Session 5 — speed, boundary trim, spectrogram axes, sample library (2026-07-08)

**Part A — pyin speed (the real "Failed to fetch" fix).** `librosa.pyin` is ~99%
of extraction time and its cost scales with the pitch-bin count. `PYIN_RESOLUTION
= 0.25` (25 cents, vs librosa's default 0.1) cut a 60 s clip's pyin from **37 s
→ 6.5 s** (full extract 8.5 s) for only ~6 cents mean / 15 cents p95 pitch shift
— imperceptible, invisible in the viz. `0.5` was too coarse (octave errors).
Single-threaded tuning alone beat the 15 s target, so the multiprocessing/
chunking lever was NOT built. The earlier LEARNINGS note (~24 s for a 5 s clip)
was ~5× my isolated numbers — the Pi was clearly loaded then; budget for that
variance. **Timeout chain:** uvicorn has no request-processing timeout (only
idle keep-alive); cloudflared has none per-service; the real ceiling is
Cloudflare's edge ~100 s (HTTP 524) on the free plan — not configurable, so the
fix is to stay far under it, not to reconfigure.

**Part B — boundary-only silence trim, adaptive (`extraction.py`).** Reinstated
leading/trailing trim (interior HELD, never cut) with an ADAPTIVE threshold:
signal must exceed the clip's own noise floor (10th-pct RMS) by `TRIM_MARGIN_DB
= 8`, capped so it never rises within `TRIM_MIN_SNR_DB = 25` of the peak. The cap
is the whole point — the old `top_db=30` failure was a loud transient inflating
the peak so boundary signal >30 dB below it got eaten; a floor-relative threshold
with an SNR cap keeps real signal even then. Frame times get `trim_offset` added
back so the untrimmed opus still scrub-syncs (trail simply has no points during
the trimmed silence). Tunables: `TRIM_FLOOR_PCT/MARGIN_DB/MIN_SNR_DB/PAD_FRAMES`.
Regression clip `25bd6d1c` is genuinely 1.55 s digital silence + 1.24 s call →
correctly 141→64 frames (all real signal kept); its old 141 count WAS the origin
cluster. Self-check density now measured over the analyzed span, not file length.

**Part C — spectrogram axes + crisp scaling (`Spectrogram.jsx`).** Offscreen
native image → bilinear `drawImage` onto a ResizeObserver-sized canvas (× dpr≤2)
= fills any width, no pixelation (dropped `image-rendering: pixelated`). Hz axis
positions come from the backend: `compute_spectrogram` now returns `freq_ticks`
(`_mel_tick_positions`, Slaney mel) so the frontend needs no mel math. Time axis
reuses the linear scrubber scale. **Feature-JSON schema grew a `freq_ticks` key
in the spectrogram dict** — old clips without it still render (frontend defaults
to []); re-migrate to populate.

**Part D — sample library = static store, NOT a clips-table flag.** `samples/`
(audio/ + features/ + samples.json) is served by dedicated `/samples*` endpoints
and never enters the `clips` table, so retention can't evict it *by construction*
(cleaner than a "don't-evict" flag in the retention query). Seeded by
`verification/seed_samples.py`; attribution parsed from the fixtures MANIFEST.md.
Committed to git as product assets (gitignore negation `!/samples/audio/*.opus`).
Public serving of CC BY-NC-SA clips → attribution is shown in the UI (drawer
cards + an in-view credit line), not just the repo manifest.

### Fixed world scale, density fix, smoothing, visual overhaul (2026-07-08, post-launch)

**Part A — density bug root cause.** The `librosa.effects.trim` added the prior
session shrank the frame *timeline* for clips with quiet passages, so a clip
with silence emitted ~9 pts/sec of its real duration instead of ~50 (a 2.8 s
clip → 54 points). **Fix: removed trimming entirely.** Quiet frames are HELD
(not dropped), which already prevents the origin spikes, so density is now
~50 pts/sec of the full clip for all clips (verified 45–55 across lengths),
downsampling only past the 3000-point / 60 s ceiling.

**pyin range raised.** `FMAX` 2093 → **4000 Hz** (and `FMIN` 65 → 50) so high
birdsong (the reference clip is ~2.5 kHz) is actually detected instead of
collapsing to the unvoiced 220 Hz fallback. Aligned with the fixed pitch scale.

**Part B — fixed world scale (tunables in `extraction.py`).** Every axis now
means the same range for every clip (comparable across the gallery). Each raw
feature is transformed, clamped to fixed bounds, and mapped into a `[-WORLD,
WORLD]` cube with `WORLD = 3`:
- **pitch** = `log2(Hz)` over `PITCH_HZ_RANGE = (50, 4000)` Hz
- **timbre** = `log2(centroid/55)` over `TIMBRE_RAW_RANGE = (2, 8)` (from data:
  p50≈4.8, p95≈6.5)
- **motion** = `log1p(onset_strength)` over `MOTION_RAW_RANGE = (0, 3)` — onset
  is heavy-tailed (p50/p95/p99 ≈ 0.5/3.3/10.4), so log-compressed then clamped
  to the box edge; this puts the steady baseline near the floor with transient
  spikes reaching up (matches the reference).
Out-of-range values clamp to the box edge (never stretch the scale). The
frontend plots these stored coords directly — **no per-clip normalization**.
Axis layout: X = pitch, Y(up) = motion, Z = timbre.

**Part C — smoothing.** `SMOOTH_WINDOW = 5` (~100 ms) odd-window moving average
on pitch/timbre/motion; `AMP_SMOOTH_WINDOW = 3` light touch on amplitude (keep
transient peaks — it drives point size). Reduced frame-to-frame zigzag (mean
2nd-difference) by ~78 % on a test clip while preserving overall shape.

**Migration.** `verification/migrate_features.py` re-extracts every history
clip's stored features from the on-disk audio into the new space (overwrites
`data/features/<id>.json`, no schema change). Ran on all 21 clips.

**Part D — scene visuals (`Scene.jsx`).** Monochrome **teal** single hue,
brightness/size from amplitude (no rainbow). One `THREE.Points` + a custom
shader with a radial-gradient sprite and **additive blending** for cheap glow
(no post-processing bloom → mobile-safe), so 3000 points stay one draw call.
Faint teal connecting `Line` (opacity ~0.16). Fixed world box: wireframe edges
+ gridded floor/back/left walls + integer ticks (`-3..3`) + billboarded axis
names. Playhead restyled to a larger teal-white additive glow sprite (not a
hard white ball). **Framing** sets camera *distance* from the viewport aspect
so the box fills `FILL = 0.78` of the **shorter** dimension in any orientation
(direction + polar angle stay locked — the no-pole-flip guarantee holds).

### Mobile camera + trail-spike bug fixes (2026-07-08, post-launch)
Three mobile bugs from Job's phone testing. Tunables worth revisiting:
- **Locked polar angle = `POLAR_ANGLE` ≈ 1.130 rad (64.7°)** in `Scene.jsx`,
  derived at load from the initial camera position
  `[EXTENT*2.1, EXTENT*1.4, EXTENT*2.1]` via `acos(y/‖pos‖)`. `min` and `max`
  polar are both pinned to it, so vertical drag can't flip past the pole. If
  the default camera framing is ever changed, this recomputes automatically.
- **Zoom and pan are disabled** (`enableZoom={false}`, `enablePan={false}`,
  `target=[0,0,0]`) — a deliberate lock for now. Disabling zoom also removes
  the "camera dollies inside the geometry → white screen" path. Do not
  re-enable without revisiting a near-plane/`minDistance` clamp.
- **Axis labels are billboarded** (drei `<Billboard>`) so they stay upright and
  correctly-oriented (never mirrored) at any azimuth — the mirrored-label
  symptom had two causes (pole flip *and* orbiting to the back); the polar lock
  fixes the first, billboarding the second.
- **`dpr` capped at 2** and a `<Resizer>` (ResizeObserver on the canvas parent +
  a delayed re-apply on `orientationchange`) keeps the drawing buffer synced to
  the container across resizes/rotations. Canvas is wrapped in an
  `absolute inset-0` div so it has a real non-zero size before first render.
- **Silence trim `top_db = 30`** (`TRIM_TOP_DB`) — trims leading/trailing
  silence before extraction so the trail can't spike to the origin at the clip
  boundaries. Lower = more aggressive; raise if it ever eats soft signal.
- **Quiet-frame hold `SILENCE_RMS_FRAC = 0.06`** — a frame whose RMS is below
  6% of the clip's peak RMS holds the previous pitch/timbre/motion (all three,
  not just pitch) instead of collapsing an axis to 0. Amplitude still reflects
  the real low energy (small/dim point), so a pause reads as a held cluster,
  not a needle to the origin. Frame times keep the *original* timeline (trim
  offset added back) so the untrimmed playback copy still scrub-syncs.

### Layout — backend at repo root (Phase 0)
Python backend (`main.py`, `extraction.py`, `db.py`, `storage.py`) lives at the
repo root rather than a `backend/` subfolder, so systemd can run
`uvicorn main:app` with `WorkingDirectory=~/projects/echo` and StaticFiles can
resolve `frontend/dist` with a simple relative path. Frontend is its own Vite
app in `frontend/`.

### timbre = log2 spectral centroid (Phase 1)
Chosen over MFCC(13)→PCA scalar. The centroid is deterministic, needs **no
per-clip model fit** (PCA would have to be fit per clip, making the axis mean a
different thing for every clip — bad for a spatial axis you compare across
history), is cheap, and maps cleanly to a spatial axis. Raw centroid in Hz has
a very wide range, so it's passed through `log2(centroid / 55Hz)` to get a
compact, perceptually-even scalar (typically ~3–5 for real audio).

### motion = onset-strength envelope (Phase 1)
Chosen over frame-to-frame RMS delta. Onset strength is **spectrally aware**: a
steady loud tone reads as *low* motion, a chirp/transient reads as *high*
motion — which matches the intuitive meaning of a "motion" axis. RMS-delta only
sees loudness change and would call a steady loud note high-motion. Normalized
0–1 per clip for a stable axis.

### pitch carry-forward (Phase 1)
`librosa.pyin` returns NaN on unvoiced frames. Those are replaced with the last
voiced value (leading gap back-filled with the first voiced value; a fully
unvoiced clip falls back to a neutral 220 Hz). This keeps the 3D trail a
continuous line instead of teleporting to 0 Hz on every silent/noisy frame.

### Session 6 (v1.5) — feature-schema versioning + extended spectral panel (2026-07-19)

**Part 0 — permanent fix for feature-schema drift (the real point of the session).**
Three prior sessions each changed what's inside a stored feature JSON and relied
on *remembering* to re-run a migration — discipline, not design. Fixed with a
stamped-version + verifiable-audit system:
- `extraction.FEATURE_SCHEMA_VERSION` (now `2`) is the single source of truth for
  "what the current extractor produces". `extraction.FEATURE_FIELDS` is the exact
  per-frame key tuple it's contracted to emit.
- Every stored payload records `schema_version` (in the feature JSON **and** the
  `clips.schema_version` column, added in-place by `db._ensure_columns()` for the
  already-deployed DB — `create_all` never alters existing tables). Samples carry
  it in their JSON (no DB row).
- `schema_audit.py` is a **real check, not a claim**: it reads every stored clip
  (history + samples) and reports current vs. stale, where *current* ⇔
  `version == FEATURE_SCHEMA_VERSION` **and** key-set `== FEATURE_FIELDS`. The
  second condition catches field drift even if someone changes fields but forgets
  to bump the version. Three surfaces: `python schema_audit.py` (CLI, exit 1 if
  stale), `GET /api/schema-audit` (JSON), `tests/test_schema.py` (SCHEMA-005 goes
  red on the Pi the moment extraction changes without a migration).
- `migrate_schema.py` is the ONE supported migration path: re-extract from on-disk
  audio, rewrite JSON with the stamp, update the DB column — history + samples,
  idempotent. The old `verification/migrate_features.py` now just delegates to it.
- Why root-level, not `verification/`: that dir is gitignored, so a "permanent
  system" living there wouldn't survive a fresh checkout. `schema_audit.py` +
  `migrate_schema.py` + `tests/test_schema.py` are committed at the repo root.
- **Workflow enforced in CLAUDE.md:** change extraction output → bump
  `FEATURE_SCHEMA_VERSION` → `python migrate_schema.py` → `python schema_audit.py`
  must report zero stale. Dogfooded immediately: the six-new-field migration was
  the first run through this system (38 clips: 35 history + 3 samples, all v1→v2).

**Part A — extended spectral descriptors (formulas + judgment calls).** Six new
per-frame descriptors + a composite, all from ONE shared STFT (`_extended_
descriptors`), held through quiet frames on the same `loud` mask as the spatial
axes (silence makes flatness/HNR wild), clamped to fixed ranges, ~100 ms smoothed:
- **Spectral Spread** — `librosa.feature.spectral_bandwidth` (Hz).
- **Spectral Crest** — peak-magnitude ÷ RMS-magnitude of the frequency bins per
  frame (RMS = `sqrt(mean(S²))`); no librosa helper. A pure tone is peaky (~high),
  flat noise ~1.
- **Spectral Contrast** — `librosa.feature.spectral_contrast` is (n_bands+1)×T;
  reduced to one scalar per frame by the **mean across all bands** (a simple,
  symmetric summary of overall peak/valley structure).
- **Spectral Slope** — direct linear-regression slope of `log(magnitude)` vs
  frequency (Hz) per frame: `(Σ f'·(logS - meanlogS)) / Σ f'²` with `f' = f - mean(f)`.
  Negative = energy tilts down toward high frequencies (the usual case).
- **Spectral Flatness** — `librosa.feature.spectral_flatness` (0..1).
- **HNR** — via `librosa.decompose.hpss` on the complex STFT (NOT
  `librosa.effects.hpss`, which returns time-domain signals needing a second STFT
  to get per-frame values). Frame-aligned harmonic H / percussive P magnitudes →
  `10·log10(Σ|H|² / Σ|P|²)` dB.
- **Tonality** — no canonical formula, so defined here as a composite in [0,1]:
  `0.6·(1 − flatness_norm) + 0.4·hnr_norm`, where `_norm` maps each into 0..1 over
  its fixed range. High when the spectrum is both peaky (low flatness) and periodic
  (high HNR). Weights `TONALITY_FLAT_W/HNR_W` are tunables.
- **Reused, not recomputed:** the panel exposes existing `timbre` as "Spectral
  Centroid" and `motion` as ≈"Spectral Flux" in the trail's own view; the JSON
  field names stay `timbre`/`motion` for backward compat with the 3D trail and all
  stored data.

**Fixed ranges (derived from the real corpus, ~5.7k loud frames across all history
+ sample clips; percentiles → clamp bounds), in `extraction.py` as tunables and
mirrored in `frontend/src/lib/panelFeatures.js`:** spread `(0, 4000)` Hz
(p95≈3543), crest `(1, 30)` (p99≈26), contrast `(10, 35)` dB, slope `(-0.001,
0.0002)`, flatness `(0, 0.25)` (p99≈0.11 — tighter than the natural 0..1 so the
lane has visible range), hnr `(-30, 65)` dB (p5≈-28/p99≈62; silence artifacts to
-126 dB are held+clamped away), tonality `(0, 1)`. Stored in **physical units**
(clamped) so the panel's hover readout shows a meaningful number; the frontend
normalizes each lane against the same range. Same fixed-scale-with-clamping
philosophy as the session-5 world box — comparable across the gallery.

**Part C — the panel.** Second view via a header tab toggle (`3D Trail` /
`Spectral Panel`), NOT merged into the 3D scene. SVG multi-line chart with a fixed
viewBox stretched to the container (`preserveAspectRatio="none"` +
`vector-effect: non-scaling-stroke` keeps line weight crisp under the stretch);
text/legend/readout are HTML over the SVG so they never distort. Shared time state:
the teal playhead line is driven by the same `playheadSec` App state as the
scrubber + spectrogram (dragging the transport moves all three); a separate dashed
cursor + tooltip gives the required per-line hover readout (physical value + unit).
Colours are the dataviz reference categorical palette (dark steps), validated
colourblind-safe on this surface; legend + readout name every line so identity is
never colour-alone. Legend chips toggle individual lines. Default `sample.json`
regenerated (asian-koel, 380 pts) so the panel isn't empty on first boot.

**Deliberately deferred (NOT forgotten):** the reference's second 3D scene
(Spread/Centroid/Crest cube) is a clean follow-up, out of scope this session per
the prompt. The data it needs already ships in every v2 payload.

**Timing:** the extra STFT + `decompose.hpss` add ~1.5 s to a 60 s clip (≈8.5 s →
≈10 s full `extract_features`), still ~10× under Cloudflare's ~100 s edge limit.

### Session 7 — shadcn/ui component polish (2026-07-19)

**The `shadcn` CLI's default target moved to Tailwind v4 — pin to v2.10.0 for
this app.** `npx shadcn@latest` (currently 4.13.1) is a rewritten "universal"
CLI whose `init` writes Tailwind v4 CSS (`@theme inline`, `@custom-variant`,
`oklch()` colors) and interactive-only style/preset prompts with no
non-interactive escape hatch for a Vite+JS project. This app is pinned to
Tailwind v3.4 (JS `tailwind.config.js`, `@tailwind base/components/utilities`)
— migrating to v4 was far outside "component polish" scope and would have
risked the whole app's rendering. Fix: **`npx shadcn@2.10.0`** (the last
pre-rewrite major) generates the classic, Tailwind-v3-compatible components
(`bg-primary`, `bg-background`, HSL CSS vars) this app actually needs. Its
`init` still has an interactive style prompt with no working flag override in
this version, but `add <component>` **skips the wizard entirely if
`components.json` already exists** — so the fix is to hand-write
`components.json` (schema is simple and stable) and go straight to `add`.

**Map shadcn's CSS vars to the app's OWN existing colors, don't invent a new
theme.** Grepped the codebase for hex values before writing any `:root` var —
found `--primary` (indigo-500 `#6366f1`) was ALREADY the app's interactive
accent (seek-slider `accent-indigo-400`, Gallery/Samples "selected" ring,
Samples' Visualize button), so shadcn's Button/Select/Tooltip inherit it
correctly instead of introducing a second accent color. `--border`/`--input`/
`--muted`/`--accent` are `0 0% 100%` (plain white) with the alpha value baked
directly into the `tailwind.config.js` color function
(`hsl(var(--border) / 0.1)`) rather than left opaque — this reproduces Echo's
existing `bg-white/10`-over-dark overlay convention exactly (same rendered
pixels), not a new flat gray. Verified with an actual pixel diff (`PIL`,
crop-and-compare), not eyeballing: 0/1,024,000 px differ after all of Part A's
CSS/config changes, before touching any component.

**A design-system swap doesn't have to break existing e2e tests — but check
which locators are testing DURABLE behavior vs. implementation details
first.** The pre-existing History/Samples drawers were tested via
`page.locator('aside', {hasText:...})` and `.toHaveClass(/translate-x-full/)`
— both incidental to the OLD hand-rolled always-mounted-and-translated
implementation, not anything a Radix-based `Sheet` (which unmounts on close
and renders `role="dialog"` via a Portal) could or should reproduce.
Re-targeted those two specs at `getByRole('dialog', {name})` +
`.toBeHidden()` (passes for a genuinely-removed element too) instead of
forcing the new Sheet to fake the old DOM shape — the right call once you
recognize the OLD assertions were testing "is this specific old component's
CSS class present," not "does the drawer behave like a drawer."

**`vi.mock('module')` auto-mocks EVERY export, including ones you add later
that a test never configured.** Adding `friendlyError()` to `lib/api.js` and
having `Gallery.jsx`/`Samples.jsx` route their inline error-state text through
it broke `Gallery.test.jsx`'s "shows an error state when getHistory rejects"
test — not because the logic changed, but because that test file does
`vi.mock('../lib/api.js')` (blanket auto-mock), so `friendlyError` silently
became a stub returning `undefined` inside the test, `setErr(undefined)` is
falsy, and the expected text never rendered. Fix: kept the pre-existing
inline `err` state on the ORIGINAL plain `e.message || 'Failed to load …'`
(unaffected by the new helper) and reserved `friendlyError()` for the new
toast-copy call sites only, which no existing test touches. Lesson: a new
helper function threaded into a component that's covered by a blanket
`vi.mock()` needs either an explicit mock configuration in the test or to
stay out of the code paths that test already asserts on.

**A newly-visible error can look like a new bug — verify against a clean
baseline before assuming a regression.** Wiring up `startRecording()`'s
try/catch (to fix a previously-*silent* `getUserMedia` rejection) coincided
with `recording-fake-device.spec.mjs` failing ("Recording failed / Not
supported" toast, `MediaRecorder` rejecting the negotiated mime type under
`--use-fake-device-for-media-capture`). Confirmed via `git stash -u` (full
revert to session start) + rebuild + re-run: **the same spec fails
identically on unmodified `main`** — a pre-existing Chromium/fake-device
codec-negotiation issue in this environment, unrelated to the session's
changes. `git stash`/`git stash pop` is the fast way to get a real yes/no
answer here instead of guessing from a diff.

**shadcn's generated `sonner.jsx` wrapper assumes Next.js (`next-themes`).**
It calls `useTheme()` from `next-themes` to pick light/dark — meaningless (and
an extra runtime dependency) in a plain Vite app with no theme provider and
exactly one (dark) theme. Removed the import, hardcoded `theme="dark"`.

**Radix Tooltip doesn't fit a crosshair-follow readout.** The v1.5
AnalysisPanel's hover readout tracks the pointer continuously across a
1000-unit SVG viewBox (see session 6) — Radix Tooltip anchors to one fixed
trigger element and can't do that. Kept the custom positioning mechanism,
restyled it onto the same `bg-popover`/`border-border` tokens (+ a matching
`animate-in fade-in-0 zoom-in-95` entrance) so it *looks* consistent with the
Tooltip elsewhere in the app without pretending to *be* one.

### Sessions 8–9 — sample library: multi-provider expansion + empirical coverage-fill (2026-07-25)

**Sample storage/attribution pattern extended to a second provider, not
replaced.** Session 5's `samples/` store (audio + features + `samples.json`
manifest, never a `clips` DB row, immune to retention — see Part D above)
was built assuming one source (Xeno-canto). Adding Freesound as a second
source meant the manifest schema needed a way to say *which* provider and
*which* provider-specific id a given entry came from, without breaking the
3 existing Xeno-canto entries or inventing a parallel structure. Fix: two
new manifest fields, additive only — `provider` (`"xeno-canto"` /
`"freesound"`) and the provider-specific id (existing `xc_id`, new
`freesound_id`, `null` on the entries that don't apply). `samples.py`'s
`_SUMMARY_KEYS` and the frontend (`Samples.jsx`/`App.jsx`) both key off
`provider` to pick the right source-link label and copy, defaulting to
`xeno-canto` when the field is absent — so the 3 original entries never
needed to be rewritten, just tagged. New sibling script
`verification/fetch_freesound_samples.py` owns the Freesound side
(download preview → transcode to opus → merge into `samples.json`);
`verification/seed_samples.py` still owns the Xeno-canto side, untouched.
Both funnel through the same `migrate_schema.py` for feature extraction +
schema-version stamping — no parallel migration path was created.

**Reject imitation/synthesized clips before download, not after — this is
now a standing practice, not a one-off catch.** Session 8's wolf-howl
search surfaced two top-rated results that were human vocal imitations
("Got tired of not being able to find any so I made my own" /
"Pretending sth like wolf howling"). Session 9's broader candidate search
caught three more of the same category by the same method — read the
description before trusting the title/tags — including one explicitly
AI-generated clip ("This sound was generated using an AI model
(elevenlabs). No real-world recording was used.") and a hose-and-funnel
"elephant trumpet" prop imitation. Two-for-two across two independent
sessions means this isn't an edge case to special-case around: **any
Freesound sourcing pass for this library must read the full description of
a candidate before downloading it**, not just the title/tags/rating —
tags and star ratings don't distinguish a real recording from a
convincing fake or a joke upload.

**New tool: `verification/coverage_gap.py` — quantifies which regions of
the fixed `[-3, 3]` world box are genuinely unoccupied, per axis.** Built
for Session 9 because "the pitch axis has a gap" turned out to be a
guess worth checking, not a fact: the assumption going in (from a prior
read of the data) was that the empty region was the *middle* of the pitch
axis. Binning every stored frame into 0.25-wide bins and checking for
zero-count bins showed the real, much bigger gap was actually the **low
end** (pitch < world -1.5, i.e. under ~150 Hz) — the middle was already
well covered. Selection then proceeded from the *measured* gap, not the
assumed one: 11 real candidates were downloaded and run through
`extract_features` directly, combinations were tested against the same
occupancy check, and only the 4 that measurably closed the empty range
were kept (pitch coverage went from 4.46 to 5.99 of the box's 6.0-wide
range). Reusable for any future "does this fill a real gap" question on
any of the three axes, not sample-library-specific.

---

### Session 16 — public launch (v1.7, 2026-11-12/13)

Brief and Job's decisions L1–L9: `docs/LAUNCH.md`. What was decided while building it:

**Analysis runs in its own process (Job chose "option B").** Putting the
pipeline in a worker *thread* stopped uploads freezing the server outright, but
one health check still took **5.1 s** during a 60 s clip: part of the pitch
analysis holds Python's global lock, and every other request waits for it. In a
separate long-lived process (`analysis_worker.py`) the worst health check during
the same clip is **56 ms**, and **27 ms** during a 5-upload burst. Two things a
thread can't give came with it: a stuck job is killed after 60 s and a fresh
worker takes over, and a crash in an audio library loses one upload, not the
site. The web process picks the clip ID before the job starts so it can remove
whatever a killed job left behind.

**The memory cost was underestimated twice.** First guess "+300 MB", then a
bare-imports measurement said "+65 MB"; the real total is **about 420 MB** (web
96 MB, worker 315 MB after a long clip, Python's process helper 11 MB) against
about 300 MB before, so **+120 MB**. Job accepted 420 MB with the numbers in
hand. Measure the running service, not an import.

**Short clips never produce the "busy" 503.** A typical clip takes about 3 s, so
five at once simply queue inside the 20 s wait and all succeed. "1–2 processed,
the rest 503" only appears with long clips (two 60 s clips fit in 20 s; the
other three are turned away). That is the intended behaviour, not a gap.

**Retention runs in-process, not from a systemd timer.** A timer would need a
second unit file, which the scoped sudo setup doesn't cover. The pass
runs at startup, on every save and from a 24-hour loop in the app.

**The 1 GB cap measures clip data**: playback copies + feature files + the
SQLite file. Not the samples, and not the 2.5 MB numba cache that also lives in
`data/`.

**A 503 is refunded against the upload limit; a failed or rejected file is not.**
Being turned away because Echo is busy shouldn't cost a visitor one of their ten.

**The CSP allows `blob:` in `script-src`, and nothing weaker.** The first policy
(`script-src 'self'`) passed every pytest check and left the 3D view blank: the
axis-label library (troika, via drei `<Text>`) runs a worker that loads its own
code with `importScripts(blobURL)`. `'unsafe-eval'` did not fix it; `blob:` did.
A blob URL can only be minted by script already running on the page.

**The History delete button takes two presses** (the first arms it, moving focus
away disarms it). A confirm dialog inside a sheet is heavier than the risk
needs, and one accidental tap on a phone shouldn't lose a recording.

**Existing clips were dropped, not migrated (L7).** 44 ownerless clips (42 from
before, 2 from this session's own checks) were deleted at deploy.

## Gotchas & platform quirks

### pyin is slow on the Pi (Phase 1 → FIXED session 5)
`librosa.pyin` dominates extraction time (~99%). It was the "Failed to fetch"
cause on longer clips. **Fixed in session 5 by `PYIN_RESOLUTION = 0.25`** (25
cents vs the default 0.1): a 60 s clip's extraction dropped from ~37 s to ~8.5 s
for only ~6 cents mean pitch shift. `/upload` and `/capture` are still
long-running requests (single-digit seconds), so the frontend keeps a clear
processing state — but they now clear well inside every timeout in the chain.
The old measurement (~24 s for a 5 s clip) was the Pi under heavy load; budget
for that variance. Further headroom if ever needed: chunk pitch detection across
the Pi's 4 cores (measured unnecessary at 0.25).

### Cloudflare Tunnel has a hard ~100 s edge timeout (constraint to remember)
Nothing in Echo's request chain (uvicorn, cloudflared) imposes a request-
processing timeout — uvicorn's `--timeout-keep-alive` is idle-only, and the
`echo` ingress has no per-service timeout. **But Cloudflare's edge enforces a
~100 s origin-response limit (HTTP 524) on the free plan, and it is not
configurable.** Any synchronous endpoint served through `*.job-joseph.com` must
respond within that window or the browser sees a dropped connection
("Failed to fetch"). This is *the* ceiling that bounds Echo's synchronous
`/upload` + `/capture`; keep extraction far under it (Part A does — worst case
tens of seconds). If a future feature genuinely needs longer, it must move to an
async job-status pattern, not a config tweak.

---

### `systemctl status` is not in the sudo allowlist (Phase 8)
The scoped sudo list does not include `status`. `sudo -n systemctl status echo` prompts for a password (would hang an
unattended run). `systemctl status echo` **without** sudo works fine for
read-only inspection — use that.

### Foreground `sleep` is blocked in this harness (Phase 6)
A bare `sleep N` in a Bash tool call gets killed (exit 144), which also killed a
server started in the same `&`-backgrounded line. Fix: start long-running
servers via the harness's `run_in_background`, and wait on readiness with a
poll loop (`until curl -s … ; do :; done`) instead of `sleep`.

### Don't use broad `pkill` patterns on this shared Pi (Phase 8 cleanup)
Cleaning up the echo dev server, `pkill -f "node.*vite"` **also killed a
stock-dashboard vite** running on :5173 (another project). The deployed `echo`
systemd service was unaffected (it's not a vite process), but this crossed the
"echo only" scope. Kill by exact pid or a project-specific path
(`pkill -f "projects/echo/frontend"`), never a generic runtime name.

### Three.js bundle size (Phase 8)
The production JS bundle is ~1.15 MB (332 KB gzipped) — almost entirely
three.js + drei. Fine for v1 over the tunnel; if it ever matters, code-split
the `Scene` behind a dynamic `import()`. Noted, not optimized.

### Spectrogram computed server-side, carried in the feature JSON (Phase 6)
Chosen over a client-side WebAudio FFT and over a separate PNG file/endpoint.
`extraction.compute_spectrogram` builds a 64-mel × ≤256-col spectrogram,
quantizes to uint8 (0–255), and returns a compact column-major flat list
(~16 KB for a 5 s clip). It rides inside the same `{features, spectrogram}`
JSON the clip already stores, so: no browser opus-decoding (which is flaky
headless), no extra endpoint, and it's cleaned up by the *same*
retention rule (one file per clip; a single limit of 50 at the time, replaced
in v1.7 by the limits in CLAUDE.md). The React `<Spectrogram>` paints it to a
canvas via `putImageData`. Backward-compat: `/history/{id}` still reads the
older plain-array files (spectrogram = null).

### Scrub-driven highlight sync (Phase 6)
Playback highlight is driven by a single `playheadSec` state, updated by BOTH
the `<audio>` `timeupdate` event AND the seek `<input>`. Deriving the
highlighted 3D point from the scrubber (not only from live audio) means the
sync is verifiable headlessly — no autoplay permission needed — and scrubbing
feels responsive. Nearest point found by binary search over t-ordered frames.

### MediaRecorder mime negotiation (Phase 4)
The record button negotiates a mime type the browser supports, in order:
`audio/webm;codecs=opus` (Android Chrome), `audio/webm`, `audio/mp4` (iOS
Safari), `audio/ogg;codecs=opus`. Whatever the browser produces is POSTed to
the same `/upload`, and the backend transcodes it to WAV with ffmpeg before
extraction — so no format assumptions leak into the pipeline. iOS Safari's
`audio/mp4` path is untested on a real device (see follow-ups).

### SPA route vs StaticFiles ordering (Design v2 S1)
`StaticFiles(html=True)` mounted at `/` serves `index.html` only for `/` (and
real directories) — it does not fall back for unknown paths, so `/app` 404s
without an explicit route. The `/app` + `/app/{rest:path}` route must be
registered **before** the mount (a `/` mount matches every path it's asked
for, so anything added after it is unreachable) and after the API routes. It
lives inside the same `if FRONTEND_DIST.exists():` block. Also: a `@app.get`
route doesn't answer `HEAD` — `curl -I /sw.js` falls through to StaticFiles
and shows different headers than a real GET. Check headers with
`curl -s -D - -o /dev/null`.

### Service worker navigation fallback would hijack API URLs (Design v2 S1)
Echo's API lives at root paths (`/history`, `/samples`) on the same origin as
the SPA. Workbox's default `navigateFallback` answers **every** page
navigation with the precached `index.html`, so opening `/history` in a browser
tab would show the app instead of JSON once the worker is installed (curl
never sees this — only a browser does). `vite.config.js` sets
`navigateFallbackAllowlist` to just `/` and `/app*`. The allowlist regexes are
matched against pathname **plus query string**, so they must allow
`?record=1`. Guarded by `routing.spec.mjs`. Any new root-level SPA path needs
adding to the allowlist; any new API path needs nothing.

### Cloudflare edge-caches `sw.js` for 4 hours (Design v2 S1)
Cloudflare caches `*.js` by extension, so `/sw.js` came back
`cf-cache-status: HIT, max-age=14400`: after a deploy, installed PWAs would
keep the previous build's precache list for up to 4 hours. `main.py` serves
`/sw.js` with `Cache-Control: no-cache`; the edge then revalidates on every
request (`cf-cache-status: EXPIRED`). Cloudflare still rewrites the header the
browser sees to `max-age=14400` (its Browser Cache TTL), which is harmless:
browsers bypass the HTTP cache when checking the worker script for updates.
Hashed `/assets/*` files are fine to cache; `index.html` is not edge-cached.

### Testing against a missing `frontend/dist` (Design v2 S1)
The plain `client` fixture does **not** mean "no frontend": with
`ECHO_FRONTEND_DIST` unset, `main.py` falls back to the real `frontend/dist`,
which exists on this machine. To test the no-dist case, point the seam at a
nonexistent directory (`_reload_backend(..., frontend_dist=tmp/"nope")`).

### PWA icons are placeholders, rendered from `favicon.svg` (Design v2 S1)
*(Superseded 2026-11-12: the icons are now drawn and rendered by
`node e2e/build-icons.mjs`; edit that script, not the PNGs.)*

`frontend/public/pwa-*.png` and `apple-touch-icon.png` were rendered once from
`frontend/public/favicon.svg` with Playwright's Chromium (no image library is
installed in the venv). The maskable/apple versions use a square background
with the mark scaled to 72% for the safe zone. Replace all five when the real
wordmark mark is built.

### Additive blending erases a colour ramp (Design v2 S2)
The teal trail used `THREE.AdditiveBlending`: overlapping sprites sum toward
white, which was the point when brightness was the only signal. With D4's
green → amber → cream loudness ramp, any dense loud passage summed to a white
blob and the ramp was unreadable. The points now use normal premultiplied
blending (`CustomBlending`, `OneFactor` / `OneMinusSrcAlphaFactor` — the
fragment shader already outputs premultiplied colour), plus `renderOrder={1}`
so they draw over the connecting line. Don't switch back to additive without
re-checking a loud sample (Lion is a good one).

### `npm run build` is the deploy for static files (Design v2 S2)
FastAPI's StaticFiles reads `frontend/dist` from disk on every request, so a
rebuild is live at `echo.job-joseph.com` immediately — before any
`systemctl restart`. Only `main.py` changes need the restart. Don't run a
half-finished build on the Pi expecting it to stay private; build when the
work is ready to be seen (or build to another outDir).

### Tailwind token clashes with shadcn and built-ins (Design v2 S2)
- `amber: { DEFAULT: '#E8B04B' }` under `theme.extend.colors` adds `bg-amber`
  while keeping Tailwind's `amber-50…950`; a bare string would replace the
  whole scale.
- The brief's `muted` (a text colour) can't be a top-level token: shadcn owns
  `muted` as a surface (`bg-muted`). It is `text-muted-foreground`.
- `ink` changed meaning (old app background → the brief's landing text
  colour). Nothing in the app should use `bg-ink`; the app surface is `night`.

### Render one layout, don't hide one (Design v2 S2)
The sample credit lives in the sidebar on desktop and in a chip below it.
Rendering both and hiding one with CSS leaves the same text twice in the DOM,
which breaks Playwright's strict `getByText(/rec\./)` and is read twice by
screen readers. `useMediaQuery` picks one to render.

### Fonts: precache only what is used (Design v2 S2)
`@fontsource/*` latin-only CSS (`latin-400.css`) keeps the build to the files
actually needed; the variable Fraunces package has no per-subset CSS, so its
latin-ext/vietnamese files are emitted but excluded from the service worker
precache (`globPatterns` + `globIgnores` in `vite.config.js`). The 3D axis
labels (drei `<Text>`) still fetch their default font from a CDN at runtime —
an existing behaviour, and the one thing in the app shell that isn't offline.

### One recorder, owned above the layouts (Design v2 S3)
The recorder used to live in the header `Controls`. The phone has no header:
its record button is on the home screen and the recording UI is a full
screen, so the hook had to move up. `lib/useClipActions.js` (upload, record,
Pi capture, the hidden file input's ref) is created once in `App` and passed
to whichever layout is showing. Rotating a phone mid-recording swaps layouts
without touching the recording. Don't call `useRecorder` from a layout
component again — two instances means two mics.

### Level meter rules (Design v2 S3)
The level bars read an `AnalyserNode` attached to the SAME `MediaStream` as
the `MediaRecorder` — never a second `getUserMedia`. The `AudioContext` is
closed in the recorder's `cleanup()`, alongside stopping the tracks, so the
"mic switches off as soon as you stop" promise holds. It is wrapped in
try/catch: no Web Audio means flat bars, not a failed recording.

### Iterate on a scratch build, not `dist` (Design v2 S3)
Because a build into `frontend/dist` is live immediately, UI iteration now
goes: `npx vite build --outDir <scratch>` → uvicorn on a spare port with
`ECHO_FRONTEND_DIST=<scratch>` and a temp `ECHO_DATA_DIR` → screenshot →
repeat; then one real `npm run build`. Kill the scratch uvicorn by PID.

### Faking the mic for screenshots and wiring tests (Design v2 S3)
Chromium's fake-device capture fails on this Pi (no audio session), but an
init script that replaces `navigator.mediaDevices.getUserMedia` (returning an
oscillator → `MediaStreamDestination` stream, or an empty `MediaStream`) and
`window.MediaRecorder` with a small class works, and Web Audio itself runs
fine headless. That is enough to exercise the recording screen, Cancel and
Stop. It does not test real capture or codecs — that stays a phone check.

### No Suspense boundary above the R3F Canvas (Design v2 S4)
react-three-fiber's `<Canvas>` re-throws suspensions from inside the 3D scene
into the DOM tree (its internal `Block`), and drei `<Text>` suspends while its
font loads. With `React.lazy(() => import('./App.jsx'))` under a `<Suspense>`,
React therefore replaced the WHOLE app with the fallback every time the scene
mounted (first load, and each phone↔tablet layout switch). Symptom: `canvas`
is visible, then `boundingBox()` is null — only in full e2e runs, never when
the spec ran alone. With no boundary above it React keeps the current UI on
screen instead. So the app chunk is loaded with a plain
`import('./App.jsx').then(render)` in `main.jsx`. Don't wrap `<App>` or
`<Scene>` in `<Suspense>` without re-running the whole e2e suite.

### Landing art is generated and committed (Design v2 S4)
`build_landing_art.py` is the only source of `frontend/src/assets/landing/*`.
It is deterministic, so `tests/test_landing_art.py` can regenerate the SVGs in
memory and compare byte-for-byte; a re-extraction or a library change fails
the test until the script is re-run and its output committed (now step 4 of
CLAUDE.md's schema rule). The SVGs are imported with `?raw` and inlined, not
used as `<img>`, because an `<img>` SVG cannot use the page's fonts for its
labels. PNGs are written with `zlib` + `struct` — no Pillow in the venv.

### Page weight depends on who compresses (Design v2 S4)
uvicorn's StaticFiles sends JS/CSS uncompressed; Cloudflare compresses them at
the edge. The landing page is 142 KB through the tunnel and 350 KB straight
from `:8014`. If Echo is ever served without Cloudflare in front, add
compression at the origin (e.g. Starlette's `GZipMiddleware`) before trusting
any weight budget.

### Tools that must be downloaded may be blocked (Design v2 S4)
`npx lighthouse` was refused by the session's permission check (running
freshly downloaded code). Don't plan a "done when" around a tool that isn't
already in `node_modules`; either add it as a devDependency with Job's OK or
have Job run it.

### Running Lighthouse on the Pi (Design v2 S4)
`npm run lighthouse` (root `package.json`) audits the landing page's
accessibility on mobile and desktop using Playwright's Chromium
(`CHROME_PATH=chromium.executablePath()`), so no system Chrome is needed.
Default target is the live local service; set `ECHO_LH_URL` for another.
Two things it taught: an `aria-label` must CONTAIN the element's visible text
(`label-content-name-mismatch` — append detail as `sr-only` text instead of
replacing the label), and Playwright's `getByRole(..., { name: 'a: b' })`
string match can miss a name assembled from adjacent text nodes — use a regex.

### Opt-in tests rot quietly (Design v2 S5)
`test_HW_005` asserted "3 samples" for four months after the library grew to
14, because tunnel-marked tests are excluded from the default run and nobody
ran it. Opt-in tests should compare against something in the repo (here, the
sample manifest), never a number that product work will change. When a
session changes anything a marked test touches, run that one test if it is
read-only (`pytest -m tunnel -k HW_005` writes nothing).

---

### E2E-010 was a typo, not the Pi's audio stack (2026-11-12)
For four months `recording-fake-device.spec.mjs` was written off as "no audio
session on the Pi, pipewire is masked". The real cause: the Playwright config
passed `--use-fake-device-for-media-capture` and
`--use-fake-ui-for-media-capture`. Neither flag exists. Chromium ignores
unknown flags silently, so the fake mic was never enabled and `getUserMedia`
went looking for real hardware. The real names end in `-for-media-stream`
(only `--use-file-for-fake-audio-capture` ends in `-capture`). Lessons: a
plausible environment story is not a root cause until the simplest input (the
flag spelling) has been checked, and an ignored flag fails silently — when a
browser switch seems to do nothing, check its name first.

### 3D text needs a font file, or it calls a CDN (2026-11-12)
drei's `<Text>` (troika-three-text) downloads a default font from a CDN when
no `font` prop is given, so labels inside the canvas don't work offline even
though the page's CSS fonts do. Pass a URL to a local file — and it must be
`.woff`/`.ttf`/`.otf`, since troika can't read `.woff2`. `@fontsource`
packages ship a `.woff` next to every `.woff2`
(`import url from '@fontsource/…/files/…-normal.woff?url'`). The service
worker only precached `.woff2`, so that one `.woff` is listed by name in
`vite.config.js`. `app-boot.spec.mjs` fails if `/app` requests anything from
another origin.

### History is shared, so stored filenames are public (2026-11-12)
`/history` has no accounts: every visitor sees every clip. Since uploads now
keep their filename for the list, a filename is visible to anyone using the
site. `main._display_name` strips directories and control characters and caps
it at 80 characters, but it does not hide the name itself.

### `MemoryMax` does nothing on this Pi (session 16)
The kernel boots with `cgroup_disable=memory` (Raspberry Pi OS default), so the
memory controller doesn't exist and systemd silently ignores `MemoryMax=`.
`systemctl show echo -p MemoryCurrent` reading `[not set]` is the tell.
`CPUQuota=` works (the cpu controller is on). The unit keeps `MemoryMax=1G` for
the day it's enabled and relies on `OOMScoreAdjust=500` meanwhile: under memory
pressure the kernel kills Echo first and systemd restarts it. Enabling the
controller means adding `cgroup_enable=memory` to `/boot/firmware/cmdline.txt`
and rebooting the Pi (Job's call).

### librosa needs a writable numba cache under `ProtectHome=read-only` (session 16)
librosa's numba functions cache compiled code next to their source in `.venv`.
With the home folder read-only numba finds no place to write and librosa fails
to import. The unit sets `NUMBA_CACHE_DIR=…/data/.numba-cache`. A cold cache
costs about **24 s** on the first analysis; it is warm now and survives
restarts. If `data/.numba-cache` is ever deleted, the first clip after that is
slow once.

### uvicorn rewrites the client address from `X-Forwarded-For` (session 16)
By default uvicorn trusts forwarded headers from 127.0.0.1, which is where
cloudflared connects from, so `request.client.host` becomes the visitor's IP.
Echo's rule "believe `CF-Connecting-IP` only when the peer is localhost" needs
the real socket peer, hence `--no-proxy-headers` in the unit.

### FastAPI saves the whole upload to disk before the route runs (session 16)
The 20 MB check inside `/upload` only runs after the multipart body has been
spooled to `/tmp`. Through Cloudflare a body is capped at 100 MB; from the LAN
there is no cap. The upload guard middleware refuses on `Content-Length` (and
on the rate limit) before any of the body is read.

### Cloudflare Access only adds its header on the paths the app covers (session 16)
`Cf-Access-Jwt-Assertion` is present on `/me`, `/capture` and
`/api/schema-audit`, not on `/api/me`. The browser does send the
`CF_Authorization` cookie (the same signed token) to every path, so `/api/me`
reads that. And when the Access session expires, `/capture` does not return
Echo's 404: Cloudflare answers with a redirect to its sign-in page, which
`fetch` reports as a network failure unless `redirect: 'manual'` is set. The app
treats a redirect, 404, 401 or 403 from `/capture` as "signed out".

### Secure cookies and plain-http test hosts (session 16)
- Chromium sends a `Secure` cookie over plain http only to the hostname
  `localhost`. On `127.0.0.1` it stores the cookie and never sends it, so every
  request looks like a new browser. The Playwright base URL is `localhost`.
- httpx (FastAPI's TestClient) only returns a `Secure` cookie over https, so
  the test clients use `https://testserver`. It also silently drops a cookie
  set by hand with `domain="testserver"`; `conftest.set_cookie` sets one that
  is really sent. A test that sets a cookie the client never sends passes for
  the wrong reason.
- Opening Echo directly at `http://<pi>:8014` on the LAN therefore gives a
  browser with no lasting history. Only the tunnel URL is supported.

### A response with `Set-Cookie` isn't edge-cached (session 16)
Cloudflare won't cache a response that sets a cookie, so `echo_vid` is set only
on the app page and the clip routes, never on `/`, `/assets/*`, samples or
`/api/health`.

### Cloudflare injects its Web Analytics script; the CSP allows exactly that (session 16)
The zone adds `static.cloudflareinsights.com/beacon.min.js` to HTML pages at the
edge (it is not in Echo's build, so no local test ever sees it). The first
launch CSP refused it: one console error per page load, and Echo's page views
stopped being counted from the deploy until the fix about an hour later.
**Job's decision (2026-11-13): keep the analytics.** The CSP now allows
`https://static.cloudflareinsights.com` in `script-src` (the beacon script) and
`https://cloudflareinsights.com` in `connect-src` (where the beacon posts page
views). Why this is acceptable: it is Cloudflare's cookieless page-view
counter, already running on the zone before the launch; it sets no cookie and
doesn't touch `echo_vid` or any clip. These are the only two third-party
origins in the policy (SEC-004 pins the list), so anything else Cloudflare or
anyone else injects is still refused. If the injection is ever turned off in
the dashboard, remove both origins.

### The test suite's first import touched the real database (session 16)
`tests/test_schema.py` (SCHEMA-005) audits the real `data/`, which runs
`init_db()` on it. So the live DB gained the `owner_id` / `last_seen_at`
columns during development, before the deploy. Harmless here (nullable columns
the old code ignored), but worth knowing: a schema change reaches the real DB
the first time pytest runs, not at deploy.

### Pi mic capture hang: cause not reproduced (session 16, 2026-11-13)
**Symptom.** After signing in at `/me`, "Pi mic · 10 s" spun for about five
minutes and then failed with the generic "check your connection". Twice.

**What the evidence showed.** Echo had recorded and saved both clips (a 10 s
one at 13:23:33, a 60 s one at 13:38:41), so the mic, `~/bin/rec`, the sandbox
and the analysis were all fine. The recordings *started* about five minutes
after the button press, right when the browser gave up; cloudflared logged
`/capture` as "Incoming request ended abruptly: context canceled" at that
moment. So the request did not reach Echo's route until then. A local test
showed one way that can happen on Echo's side: FastAPI reads the whole request
body before the route runs, so a body whose end arrives late delays everything,
and Echo then records and answers a client that has already left.

**The hypothesis, and why it did not hold up.** `/capture` was the app's only
request with a body on a path behind Cloudflare Access (JSON, 15 bytes), so the
working theory was "the end of that body was held upstream". The app was changed
to send the duration in the URL with no body, and Job's retries then worked
(phone 6.5 s; desktop Chrome over HTTP/3, 12.25 s at Echo). **But** Job then
sent the old JSON-body form again from the same signed-in desktop browser
(16:11:53 IST), and it also worked: the trace shows `content-length=14`, body
complete at +0.00 s, rec started at +0.00 s, 200 at +2.90 s. So a JSON body by
itself does not cause the stall.

**Honest status: the cause was not reproduced and is not known.** What is
established: both failures were requests that reached Echo's route minutes
late, not a fault in rec, the sandbox, the analysis slot or the worker. What is
not: where the request was held (browser, Cloudflare's edge with Access, or
cloudflared) and why. There was no trace log during the failures, so the
headers those two requests arrived with were never seen. Both failures were in
the first minutes after the Access application was created and `access.env`
was filled in (service restarts at 13:09 and 13:25:58), which may or may not
matter. It has not happened since: every capture in the trace starts within
2 ms of arriving.

**What stays in place because of it.**
- **Parameters in the URL, no request body, for anything behind Access**
  (`POST /capture?duration=`, `DELETE /capture?action=`). It removes the one
  mechanism known to delay a route, and costs nothing.
- **The `/capture` trace log stays on.** If a stall happens again, the first
  line shows when the request arrived and what it carried
  (`content-length`, `transfer-encoding`, `expect`), and whether the body
  completed. Read it with `journalctl -u echo -o cat | grep '^capture'`.
- **The app gives up at recording time + 75 s** and then looks in History for
  the clip, because in both failures the clip had in fact been saved.

**Guards added so a hang can't be silent again.**
- `rec` runs in its own process group and the whole group is killed at
  recording time + 10 s (`REC_GRACE_S`). The old `subprocess.run(timeout=…)`
  killed only the wrapper script; `arecord` would have survived, holding the
  mic and the output pipes, and `run()` would have blocked on those pipes.
- Mic failures carry a reason in `X-Echo-Error` (`mic_busy`, `mic_not_found`,
  `mic_timeout`, `mic_failed`) and a plain message.
- The app aborts at recording time + 75 s and says what happened; on its own
  timeout it adds that the clip may still have been saved.
- `capture_trace.py` logs a timeline for every `/capture` request (and nothing
  else): headers received, body complete, rec start/end, analysis, response
  sent, client disconnected. No IPs, visitor IDs or token values.
  Read it with `journalctl -u echo -o cat | grep '^capture'`.

**Lesson.** With the access log off, a request that never reaches the route
leaves no trace at all. Any route that can run long needs its own timeline.
"Device or resource busy" during the investigation was Job's own 60 s
recording holding the mic, not a fault.

### Pi mic cancel / stop, and what an interrupted `rec` leaves behind (session 16)
Checked before building "stop early, keep what's recorded": `~/bin/rec` run the
way Echo runs it (own process group) and interrupted after 3 s of a 10 s take.
**SIGINT:** arecord exits in about 0.1 s, rewrites the WAV header to the real
length, and the file decodes cleanly (2.88 s); rec exits 1 with "Aborted by
signal Interrupt". SIGTERM leaves a valid file too. SIGKILL leaves a file whose
header still claims the full length, which is why Cancel (SIGKILL) discards the
file and Stop (SIGINT) keeps it.

- **A first attempt at this check was wrong, usefully.** Started as a shell
  background job (`rec … &`), arecord *ignores* SIGINT: a non-interactive shell
  starts background jobs with SIGINT ignored, and the child inherits that. It
  kept recording and held the mic. Echo starts rec with `Popen`, not through a
  shell job, so the signal is delivered. If rec is ever launched differently,
  re-check this.
- **One capture at a time is tracked by the server** (`_capture` in `main.py`),
  not left to ALSA. A second request gets an immediate "busy"; DELETE finds the
  process to signal; and a cancel hands the mic to the next capture straight
  away, waiting (up to 3 s) until rec has really exited, so "cancel, then
  record" never meets a busy mic.
- **Races are settled by one lock and one rule:** the first cancel/stop wins,
  every later one is a no-op, and a signal is only ever sent to a rec that is
  still running. A cancel that arrives after rec has finished can't kill
  anything, so it marks the clip to be discarded after the analysis. CAP-017
  fires both actions at 18 offsets around the end of a recording.
- **A locked phone or backgrounded app loses the answer, not the recording.**
  The Pi finishes and saves regardless. The app remembers what History held
  before the capture; if the answer is lost it looks for a new Pi-mic clip and
  shows it, and it refreshes the clip lists whenever the page becomes visible.
  It only does this when the capture had been running for 3 s or more: a
  failure in the first moments means the request never left, and searching
  History for 30 s would only delay saying so.

### Multi-select delete in History (session 16)
`POST /history/delete` takes `{"ids": […]}` (at most 100) and answers
`{"deleted": n}`. Each ID is owner-checked; IDs that are someone else's,
unknown or repeated are skipped without comment, so the answer never confirms
that an ID exists. It takes a JSON body, unlike `/capture`: it is not behind
Cloudflare Access, and a list of IDs doesn't belong in a URL. In the sheet,
Escape leaves selection first and closes the sheet only on a second press;
changing the selection withdraws a pending "delete for good?" confirm.

### Known gap: iOS Safari is untested (2026-11-13)
Nobody has run Echo on an iPhone. Browser recording there uses `audio/mp4`
(the code handles the mime type, and ffmpeg decodes it), the PWA install path
differs, and Safari's handling of the Secure cookie and of `<dialog>` has not
been seen. Android Chrome is confirmed by Job: browser recording (Record,
10 s), the Pi mic, and the installed PWA. Treat any iOS report as a first
test, not a regression.

### A path-scoped Access app is not a boundary (2026-12-22)
Cloudflare Access matches its paths on the URL as sent. Echo's server decodes
the URL before routing, so some requests skip the Access login and still reach
the route behind it. Found by sending read-only GETs without signing in:

- `/api%2Fschema-audit`: Access does not read `%2F` as a slash, uvicorn does.
  The same goes for `%2f`.
- `/me%0A`, `/capture%0A`, `/api/schema-audit%0A`: a trailing encoded newline
  is not part of the path to Access, but Starlette's route patterns end in `$`,
  which matches before a final newline. This reaches even the one-segment
  paths, so "no slash to encode" is not a defence.

Nothing protected was reachable: every gated route checks the signed token
itself (`access.require_owner`) and answers 404. A live 404 cannot tell you
which layer refused, because a request that matches no route falls through to
StaticFiles and gets the same `{"detail":"Not Found"}`. The proof is in-process:
the encoded path answers 200 with a valid token and 404 without one (ACC-011).

`main._odd_path` now refuses any path with an encoded slash or a control
character, in `_security_headers` so the 404 still carries the headers. Echo
never needs either in a path. Rules for later work:

- Keep the owner check on every gated route. It is the gate; Access is a second
  layer in front of it.
- Never rely on a path-scoped Access app alone for a new route, and test any
  new gated route with an encoded variant and a valid token.
- Query strings are not part of the path, so `?next=a%2Fb` is fine.
- Still open, and only reachable from behind Access or the host itself: a
  `POST /capture` with a malformed JSON body and a JSON content type answers
  422 before the owner check runs, because FastAPI parses the body first.
  ACC-010 only covers a body with no JSON content type.

## Manual follow-ups for Job

Tidied 2026-12-22: open items first, finished ones kept below with who and when.

### Still open

- **iPhone / iOS Safari:** nobody has run Echo on an iPhone (no device
  available). Browser recording there uses `audio/mp4`, and the PWA install
  path, the Secure cookie and `<dialog>` are all unseen. See "Known gap: iOS
  Safari is untested". When someone tests it, note any quirks in this file.
- **Optional hardening from the v1.7 launch** (none of it blocks anything).
  Checked 2026-12-22:
  - `MaxRetentionSec=14day` for journald: **not set** (the journal has no time
    limit; Echo no longer logs IP addresses).
  - Enabling the memory cgroup: **still off** (the kernel boots with it
    disabled, so `MemoryMax` in the unit does nothing).
  - A Cloudflare rate-limiting rule on `/upload` as an outer guard: **not
    checked** (it lives in the Cloudflare dashboard).
- **Decision for Job (2026-12-22):** `POST /capture` with a malformed JSON body
  and a JSON content type answers 422 before the owner check runs. Details and
  the fix in "A path-scoped Access app is not a boundary".

### Done

- **Browser recording from an Android phone (Phase 4):** the `MediaRecorder`
  flow (tap Record, 60 s countdown, auto-stop, POST, render) cannot run in
  headless Chromium (no real mic), so its wiring was verified by driving a real
  file upload through the identical `uploadAudio → /upload → render` path.
  Confirmed live on Android Chrome by Job, 2026-11-13 (Record button, 10 s).
- **PWA install (Design v2 S1):** installs on Android Chrome, opens at `/app`,
  and `/app?record=1` starts recording. Job, 2026-11-12.
- **Phone app (Design v2 S3):** records end to end on the Android phone, and
  Cancel discards. Job, 2026-11-12.
- **Lighthouse on the landing page (Design v2 S4):** the "accessibility ≥ 95"
  score was not measured at first. 2026-11-12: Lighthouse added as a dev
  dependency; `npm run lighthouse` scores 100 on mobile and desktop.
- **Public launch (v1.7):**
  - Cloudflare Access application for `echo.job-joseph.com` covering `/me`,
    `/capture` and `/api/schema-audit` (Allow, owner's email only, one-time
    PIN, session 1 month), with the AUD tag and team domain in the private
    Access env file. Created 2026-11-13; all three paths still show the Access
    login, checked 2026-12-22. (Until it exists the Pi mic is off for
    everyone, the owner included.)
  - Signed in at `https://echo.job-joseph.com/me` and recorded with the Pi mic:
    Job, 2026-11-13, phone and desktop.
  - Cloudflare Web Analytics: decided 2026-11-13 to keep it; the CSP allows its
    two origins.
  - Free uptime check on `https://echo.job-joseph.com/api/health`: Job set it
    up 2026-11-13; it reports OK.
