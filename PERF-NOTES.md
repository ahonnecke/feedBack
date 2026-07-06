# Local perf fixes + parked plugins (migration from slopsmith)

Context: this is ahonnecke's fork of got-feedBack/feedBack, running the existing
`.sloppak` library (read natively) off the NAS on `:8001` alongside legacy
slopsmith on `:8000`. During bring-up the highway stuttered where slopsmith was
smooth on the same box. Root-caused via Chrome traces (parser in the slopsmith
scratch tooling). All big hogs eliminated; feedBack now plays as smooth as
slopsmith.

## Code fixes (committed)

- **`plugins/capability_inspector/screen.js`** — `render()` now bails when the
  panel is off-screen (`content.offsetParent === null`) and `scheduleRender()`
  rate-caps to ~4Hz. `feedBack:capabilities:changed` fires every frame during
  playback; feedBack rebuilt the whole capability-graph `innerHTML` (+ ran the
  expensive `snapshot()`) each time even with the panel closed. (ported slopsmith 33ebe2a)
- **`plugins/stems/assets/stretch-worklet.js`** (separate repo) — rate-limit the
  under-run "urgent" `pos` nudge. It was posting per 128-sample quantum (~344Hz)
  during buffer under-runs, flooding the main thread and *starving* the refill
  pump — a positive-feedback stutter loop. Trace #1: `postMessage` was 33% / 5.4s.
- **`static/highway.js` + `static/app.js`** — ported slopsmith's render-clock
  (`_knownRate` + slewed `_renderClock` + `window.feedBack.isPlaying`-aware pause
  gate) and `setSpeed → highway.setPlaybackRate(rate)` wiring (slopsmith 8b458af/d9fea9c).
  Secondary smoothness fix; not the dominant stutter cause here.

## Parked plugins (moved to ../_disabled_plugins/, gitignored) — NEED PROPER GATING

Disabled diagnostically because each did background work during normal playback.
Re-enable ONLY after fixing the underlying bug, or the stutter returns:

- **`tuner`** — "tune-to-song" auto-opens on song load and its mic YIN detection
  kept running through playback (trace #2: `yin.js` 33% / 8s). FIX: stop
  `window._tunerAudio` on `song:play` / when the panel closes (its "persist"
  path leaks the audio session).
- **`highway_3d`, `drum_highway_3d`, `keys_highway_3d`** — each runs a
  `ScriptProcessor` audio tap + a 60Hz `postMessage({frame: latest.slice(0)...})`
  feed to its viz worklet. When switched away from (feedBack defaults to 3D, then
  you pick 2D) the feed isn't torn down → runs in the background allocating every
  frame (GC churn). FIX: stop the pcm/level loops + disconnect the ScriptProcessor
  on renderer deactivate.

## Remaining (accepted for now)

Occasional GC pauses (~47–60ms) from steady stems-pump allocation churn — "a
little stutter", judged as smooth as slopsmith. Not chased further.
