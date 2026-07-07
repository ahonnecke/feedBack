# feedBack Migration — Master Plan (slopsmith → feedBack, native port)

> **Audience:** an LLM (or several, in parallel) executing this migration. This
> doc is self-contained — you should not need the originating chat. Read §0–§4
> fully before touching a track in §5.

---

## 0. TL;DR

- **Goal:** move the user's guitar/bass practice tooling from **slopsmith**
  (abandoned) to **feedBack** (the DMCA-clean re-release of the same codebase,
  actively maintained). feedBack is now THE platform.
- **Strategy (decided):** **PORT TO FEEDBACK-NATIVE.** Rebuild the user's
  improvements *on feedBack's own plugins/contract*. Do **NOT** run slopsmith
  plugins live in feedBack and patch gaps — that path hits an unbounded
  *semantic* integration surface (feedBack re-architected audio-input, the
  capability system, the player chrome, and its own note detector).
- **Why native is easier, not harder:** base on feedBack's **own** note_detect
  (already integrates live: audio, UI, capability, calibration) and port only
  the **algorithm** improvements into it. The live-integration nightmare
  disappears; what remains is bounded, **harness-gated code ports**.
- **feedBack and slopsmith share NO git history** (clean re-release). Port by
  **diffing + re-applying**, never `git cherry-pick`. Same code *lineage* though
  — the two codebases are recognizably the same ancestor, drifted.
- **The harness is the acceptance gate.** Every detector/scoring change is
  proven with objective numbers (§4), not by eyeballing.

**Parallelization:** Track **C (coaching suite)** is fully independent (new
plugin dirs) → give it its own LLM now. Tracks **N1/N2/N3** all edit
`feedBack-plugin-notedetect/screen.js` → they **conflict**; run them **serially**
or on separate branches with careful merges (see §6).

---

## 1. Context & the decision

feedBack = slopsmith rebranded (slopsmith→feedBack, sloppak→feedpak) and
re-released clean at `github.com/got-feedBack`. The user forked core to
`github.com/ahonnecke/feedBack`. The user's slopsmith plugins (note_detect,
coaching, drill games) target **slopsmith's** runtime contract; feedBack's
contract has **drifted** (renamed bus, dropped `playSong` wrapper, new capability
system, new player-chrome v3, its own note_detect with a different scoring
engine). Every "bug" hit while running the slopsmith plugin in feedBack was one
root cause: **contract drift.**

**Decision:** feedBack-native port (Option B). See §5 for the tracks.

---

## 2. Environment / how to run everything

### Repos (all under `/home/ahonnecke/src/`)
| Path | What | Role |
|---|---|---|
| `feedBack/` | feedBack core, fork of got-feedBack/feedBack | **platform**; branch `integration` holds local fixes, `main` tracks upstream |
| `feedBack-plugin-notedetect/` | feedBack's note_detect **1.28.0** (clone, `upstream`=got-feedBack) | **native base to port INTO**; work branch `bass-port` |
| `slopsmith-plugin-notedetect/` | user's note_detect **1.39.1** | **REFERENCE ONLY** — diff against it; source of the improvements + the harness tools |
| `slopsmith/` | legacy slopsmith core | reference; source of coaching plugins + recorded takes |

### Run feedBack (Docker, port 8001, alongside legacy slopsmith on 8000)
```
cd /home/ahonnecke/src/feedBack
docker compose -p feedback up -d          # recreate after mount/config changes
docker compose -p feedback restart web    # restart after in-place code edits to bundled plugins
# health: curl -s -o /dev/null -w '%{http_code}' http://localhost:8001/api/version   -> 200
```
- Static assets + `plugins/` + `lib/` + `server.py` are **bind-mounted** → a
  browser hard-reload (Ctrl+Shift+R) picks up JS edits; **worklets/plugins loaded
  at startup may need `restart web`**.
- note_detect is bind-mounted via `docker-compose.override.yml`:
  `/home/ahonnecke/src/feedBack-plugin-notedetect:/app/plugins/note_detect`.
- Recordings land host-reachable at `/home/ahonnecke/src/feedBack/static/note_detect_recordings/`.

### Node (for the harness/tests — NOT on PATH)
```
NODE=/home/ahonnecke/.nvm/versions/node/v20.19.5/bin/node
"$NODE" --check <file.js>        # syntax check any edit before reload
```

### Library
The 1088-song `.sloppak` library is on the NAS at
`/mnt/nasty/slopsmith/cdlc/sloppak` (host mount), served by feedBack (it reads
`.sloppak` natively). Extract a chart from any pack (it's a zip):
```
unzip -j /mnt/nasty/slopsmith/cdlc/sloppak/<pack>.sloppak arrangements/bass.json -d /tmp/
```

---

## 3. Current state (done — don't redo)

- ✅ Library migrated PSARC→sloppak, backed up to NAS, served by feedBack.
- ✅ Highway stutter root-caused + fixed (feedBack `integration` branch):
  capability_inspector per-frame rebuild guard; stems worklet under-run
  postMessage throttle; parked tuner + 3D-highway renderers (in
  `feedBack/_disabled_plugins/`) — see `feedBack/PERF-NOTES.md`.
- ✅ Varispeed slow-down + render-clock ports into feedBack core (`integration`).
- ✅ note_detect **native base** mounted (feedBack 1.28.0); `bass-port` branch created.
- ✅ Harness confirmed working in feedBack (§4).
- ✅ **Track N1 (bass) DONE** — `feedBack-plugin-notedetect` `bass-port` @ b6af81f:
  **101/286** on the Back To Black bass take (reference 99). Root cause was a
  harness string-count bug, not a detector gap; plus a +23 long-window miss
  rescue port. See Track N1 below. All 278 plugin tests pass.
- ✅ **Track N2 (drill conductor) DONE** — `bass-port` @ 19d44c3: adaptive
  speed-ladder conductor + `startDrillHere` + "🎯 Drill here" button on top of
  feedBack's existing drill foundation. 285/285 tests; harness unchanged. See N2.
- ✅ **Track N3 (small fixes) DONE** — `bass-port`, 4 commits (f918c7e clean/loose
  grade, 681a47f note-presence/silent, 0aa5c82 backward-seek re-score, 9363aa3
  input-dropout watchdog). 298/298 tests; harness 101/286. See N3.
- **All of N1+N2+N3 land on `bass-port`** (6 commits off native base a5354d0).
  Remaining: browser spot-checks (loop/speed, live reopen, dropout recovery) +
  merge `bass-port` when the user is ready. Track C (coaching) is separate/parallel.
- ✅ **Track C (coaching suite) DONE + MERGED into `integration`** (branch
  `track-c-coaching`, commits 7582a60 + dac8631, merged via `--no-ff`).
  **Key correction to the plan:** feedBack ALREADY ships the native minigame
  framework — the `minigames` plugin publishes `window.feedBackMinigames`
  (== slopsmith's `gamekit`) and is built for slopsmith back-compat (drains
  `__slopsmithMinigamesPending`, aliases `window.slopsmithMinigames = sdk`,
  serves a `/api/plugins/minigames/registry` that reads each plugin's `minigame`
  block). So **gamekit was NOT ported** (redundant) and **mute_trainer was
  dropped** (superseded by `mute_master`; would drag in gamekit + the
  `slopsmith.notes` bus). Ported the 5 native ones — near-drop-in, no shims:
  - `coaching`, `metronome_lock`, `mute_master`, `pitch_match`, `practice_journal`.
  - All load `status:ready`; 3 games appear in the minigames registry with
    metadata; coaching 66/66 unit tests pass; practice_journal backend
    records/reports/skips correctly.
  - **Two real contract-drift fixes** (both from feedBack's `window.feedBack`
    bus being an **EventTarget** — `on()` delivers a `CustomEvent`, payload on
    `.detail`, vs slopsmith's direct-payload bus):
    1. `coaching.js` `on('coaching:summary', …)` now unwraps `ev.detail` (was
       reading `p.summary` off the event → LLM summary panel never rendered).
    2. `practice_journal/screen.js` rewired off the **dead** `window.playSong` /
       `showScreen` / `setSpeed` / `loadSavedLoop` wrappers (core calls its
       LOCAL fns, never the window globals) to native `song:play/loaded/ended/
       stop` + `screen:changed` events; metadata from `highway.getSongInfo()`,
       speed from `audio.playbackRate`. Live loop-name tracking dropped (no
       loop event; `loops_used` now empty — backend already defaults it).
  - Note: `notedetect:hit/miss/session` (with `.detail`), `note:hit`/`note:miss`
    bus events, and `window.slopsmithSkillDrills` (published by coaching, the
    games' rep-engine) all already line up in feedBack — no changes needed.
  - **Runtime scaffold (removed):** during pre-merge verification the 5 worktree
    dirs were bind-mounted into the container via `docker-compose.override.yml`.
    Those mounts have been removed now that the plugins live in the real
    `plugins/` dir on `integration`; only the `note_detect` mount remains.
    (Docker had created empty root-owned mount-point dirs under `plugins/` as a
    side effect — `rmdir`'d before the merge.)
  - **Frontend-only, still needs a human eyeball** (browser + mic, not
    headless-verifiable): the 3 games scoring live pitch, and the
    failure→skill→game deep links launching. *Confirmed live:* coaching panel
    appears after a play; Practice dashboard records + renders sessions.
  - **Two live-verification fixes (post-first-commit):**
    1. `practice_journal/screen.js` — the current-song **filename** lives on
       `window.feedBack.currentSong.filename` (highway.js sets it from the WS
       path), **NOT** on `highway.getSongInfo()` (the `song_info` WS message
       carries no filename). The first port read it off `getSongInfo()` → null
       → every session start bailed → dashboard showed all-zero. Now reads
       `currentSong` first (getSongInfo / HUD DOM as fallbacks).
    2. **v3 nav placement:** v3 gives a dedicated sidebar tab only to a curated
       PROMOTED set (virtuoso/rig_builder/editor/audio_engine in
       `static/v3/shell.js`); every other plugin is reached via the single
       **Plugins** pedalboard page, grouped by `category`. So `coaching` +
       `practice_journal` (category `practice`) land on the **Practice** board
       and the 3 games (category `game`) on the **Game** board — there is no
       standalone "Practice" tab by design. User chose to leave it on the
       Plugins page (no core `shell.js` promotion).

---

## 4. THE HARNESS — your acceptance gate (read before any detector work)

The user's note_detect ships a **headless replay harness** that runs the SAME
`processFrame`/`matchNotes`/`checkMisses` pipeline the browser uses, off Node, in
seconds. Both feedBack's 1.28.0 and the user's 1.39.1 carry it in `tools/`.

### Run it
```
NODE=/home/ahonnecke/.nvm/versions/node/v20.19.5/bin/node
cd /home/ahonnecke/src/feedBack-plugin-notedetect      # or slopsmith-plugin-notedetect for the reference
"$NODE" tools/harness.js \
  --audio  /home/ahonnecke/src/slopsmith/static/note_detect_recordings/<take>.wav \
  --chart  /tmp/bass.json \
  --arrangement bass \
  --method yin \
  --av-offset-ms <ms> \
  --out /tmp/out.json
# prints e.g. "43/286 hits (15%)" to STDERR (capture 2>&1)
```
- Extra tools: `tools/bass-recall.js`, `tools/probe-bleed.js` (bass-specific,
  only in the user's 1.39.1), `tools/regression.js`, `tools/sweep-latest.sh`,
  `tools/replay-take.sh`.

### Takes (recorded audio) + charts
- Bass takes: `/home/ahonnecke/src/slopsmith/static/note_detect_recordings/note_detect_Back_To_Black_*.wav`,
  `...Arabella_*.wav` (real bass takes).
- Matching charts: extract `arrangements/bass.json` from the song's sloppak
  (Back To Black = `Amy-Winehouse_Back-To-Black_v1_p.sloppak`).

### The bass benchmark (the number to beat)
On the Back To Black bass take + its `bass.json`, `--arrangement bass --method yin`,
swept for alignment:
- **feedBack 1.28.0: 55/287 hits (peak, `--av-offset-ms 1000`)**
- **user 1.39.1:      99/286 hits (peak, `--av-offset-ms 0`)**
- **TARGET for the bass port: feedBack fork ≥ 99/286** (ideally higher — see N1).

### Harness pitfalls (these WILL bite you)
- **Record/replay only at 1.0× speed.** Half-speed takes → all-miss garbage
  (chart times are absolute).
- **Alignment matters.** The WAV arms after `song:play`, so WAV t=0 ≠ chart t=0.
  Sweep `--av-offset-ms` (feedBack harness) / `--chart-start-s` (user harness) to
  find the peak. Negative `--av-offset-ms` errors → sweep 0..+6000.
- **Flag differs by version:** feedBack 1.28.0 harness = `--av-offset-ms`;
  user 1.39.1 harness = `--chart-start-s` (+ `--av-offset-ms`). Use
  `--av-offset-ms` for cross-comparison.
- **Calibrate on `timing_error_ms_hits`, NOT all-matched** — the matcher silently
  snaps to neighbouring chart notes, so all-matched pins near constant even when
  the offset is wrong.
- The harness prints its hit line to **stderr** (capture `2>&1`).

---

## 5. Work tracks

### Track N1 — Bass detection  ✅ DONE (feedBack-plugin-notedetect `bass-port` @ b6af81f)
**Result:** feedBack **101/286** on the Back To Black bass take (reference: 99).
Acceptance (≥99, no guitar regression) MET and exceeded. All 278 plugin tests pass.

**⚠️ The original premise was FALSE.** "feedBack is 2× worse on bass (55 vs 99)"
was a **benchmark misconfiguration, not a detector deficiency.** Two independent
things, both now fixed in commit b6af81f:

1. **The harness string-count bug (the whole 55-vs-99 gap).** The harness
   defaulted `--string-count 6`. Arrangement XML pads bass tunings to six
   entries, and feedBack (unlike the older slopsmith detector) added
   `_ND_TUNING_BASS_6 = [23,28,33,38,43,48]` (B-E-A-D-G-C). So a **4-string**
   bass chart got scored against a **6-string low-B** tuning →
   `_ndStandardMidiFor('bass',6)` shifts every string down a fourth (string 1
   A1→E1, ~500¢ off) → the band peak is a fourth off → pitch-fail → miss. The
   slopsmith reference "won" only by accident: it has no `BASS_6`, so `sc=6`
   falls through to `BASS_4`. **The feedBack *app* was always correct** —
   `_syncChartStateFromHw` derives bass-padded-to-6 → 4; only the harness's
   CLI default bypassed it. Fix: harness now derives the count from the chart
   the same way (`--string-count` still overrides). At the correct sc=4,
   feedBack-live = **78** (vs the bogus 55).
2. **The long-window miss rescue (+23, 78→101).** Ported `_tryBassRescue` +
   `_ndHarmonicCombCount`/`_ndHarmonicCoherenceLow` + `_ND_HARMONIC_FALLBACK_*`
   from slopsmith 1.39.1. Before conceding a bass single-note miss, re-check its
   pitch on a **16384-pt** window centered on the note's expected chart time
   (the live 4096-pt frame can't resolve ~55 Hz). Bass-gated, purely additive →
   guitar byte-identical (no regression possible; the earlier "porting the
   `_ndConstraintCheckString` fallback alone did nothing" was right — the win is
   the 16384-pt re-scan, not the in-frame fallback).

**Dead ends now explained (don't re-walk):** the "near-disjoint hit sets" and
"feedBack peaks at +1000ms" were both the sc=6 tuning shift — every note matched
to the wrong string's band. Once sc=4 is correct, feedBack peaks at off=0 like
the reference. All scoring primitives (`_ndFftMagnitude`, `_ndConstraintCheckString`,
`_ndScoreChord`, `_ndYinDetect`, `_ndStringBandHz`, `_ndBandEnergy`) are
byte-identical between the two detectors — verified by function-level diff.

**Method that cracked it:** built two hybrids (user-harness + each screen.js),
instrumented per-note scored/committed counters, traced one note's
`_ndConstraintCheckString` result across its candidate frames → saw the detected
pitch was a fixed ~500¢ high → matched that to the `BASS_6`-vs-`BASS_4` interval.

### Track N2 — Drill conductor  ✅ DONE (`bass-port` @ 19d44c3)
**Result:** ported the full adaptive drill conductor on top of feedBack's existing
drill-iteration foundation. 285/285 tests pass (+7 ramp tests); bass harness
unchanged at 101/286 (conductor doesn't perturb scoring); headless smoke drove
`startDrill`→`loop:restart` wrap→`endDrill` with no ReferenceError.
**Added:** `_ND_DRILL_*` constants; pure `_ndDrillRampDecision` (+ `_ndDescribeMiss`,
`_ndSummarizeWindowMisses`); `drillConductor*` state; `_hostGetSpeed`/`_hostSetSpeed`
(host APIs confirmed: global `window.setSpeed`, `#speed-slider`, `#audio`);
`startDrill`, `startDrillHere`, `_drillExpandLoop`, `_drillConductorOnWrap`,
`_drillConductorTick`, `_drillInitBeats`, `_drillScheduleDueClicks`, `endDrill`,
HUD fns; the "🎯 Drill here" button; API exports
`startDrill`/`startDrillHere`/`endDrill`/`isDrilling`/`getConductorState`.
**Foundation vs conductor:** feedBack's `drillIterations`/`onLoopRestart` snapshot
foundation is KEPT untouched; the conductor adds its OWN `loop:restart` listener
(`_drillConductorOnWrap`), bound in `startDrill`, unbound + `_ndAnyDrillActive=false`
in `endDrill` (called on user/graduated/song-changed/disabled/setloop-failed).
**Honest-pass (partial):** the conductor counts a miss against the player only when
the detector actually heard the note; a no-detection blind-spot note is skipped, not
counted (so an unhearable note doesn't crawl the auto-slowdown to zero). The DEEPER
clean/loose-grade + note-presence honesty is **N3** (`_ndGradeClean` + presence).
**Skipped (not N2):** hotspot-finder saved-loop pass-marking in `endDrill` — removed
cleanly (0 dangling refs); re-add if the finder layer is ported later.
**Open risks (browser spot-check):** `getBeats`/`getBPM` on the live highway not
verified (guarded → falls back to even-spacing clicks); loop/speed/graduation not
fully exercisable headless — spot-check `setLoop`/`setSpeed` actually loop/slow in
the app.

### Track N3 — note_detect small fixes  ✅ DONE (`bass-port`, 4 commits)
298/298 tests (+13), bass harness 101/286 throughout (no scoring regression).
- ✅ **clean/loose hit grade** `f918c7e` — the false-pass fix. `_ndGradeClean`
  (pure) wired into `_ndMakeJudgment`; clean thresholds passed from
  `makeMatchedJudgment` (NOT `makeMissJudgment` — a fork caught+fixed that
  mislanding); `--clean-timing-threshold`/`--clean-pitch-threshold` harness flags;
  `clean_hits`/`loose_hits`/`clean_rate` summary. Defaults to the hit thresholds →
  additive, no behavior change unless clean thresholds set. Verified 47c/54l vs
  reference 45c/54l (+2 = feedBack's +2 total hits).
- ✅ **note-presence + silent miss attribution** `681a47f` — "you stopped" vs
  detector blind-spot. `_missAnalysisAtNote`/`_wasSilentAtNote`/`_ndDetectMuteFail`/
  `_ND_PRESENCE_MIN_COMB`; `mf`/`np`/`nc`/`sil` diagnostics. **Non-mechanical:**
  feedBack only pushed `_ndLevelSamples` on the desktop-bridge path, so the silence
  gate was DEAD in the browser/harness — ported the reference's browser-path rms
  level push into `processFrame` (faithful copy, `!usingDesktopBridge`-guarded,
  reads only `buffer` → separate array; does not touch `_rescueBuf` or scoring).
  After: silent=183 vs reference 185.
- ✅ **backward-seek re-score** `0aa5c82` — drill-loop correctness (complements N2).
  `_ndKeysToReopenOnSeek` (pure, +6 tests) + `checkMisses` reopen wiring +
  `_ndLastMissScanT` (reset in resetScoring). Harness unaffected (linear replay
  never seeks back).
- ✅ **input-dropout watchdog** `9363aa3` — browser-only, code-review-gated.
  Heartbeat stamp in `onaudioprocess`; `_bindScoringWatchdog`/`_scoringWatchdogTick`
  (1s, `.unref()`); `_bindStreamHealth` (track ended/mute); banner + telemetry;
  lifecycle bind→startAudio→stopAudio→destroy per reference.
- ✅ rescue silent-region early-out — was already in from N1's `_tryBassRescue`.

**Open risks (browser-only, untestable headless):** item 3's live reopen on a real
drill wrap / seek-back, and item 4's auto-recovery (`restartAudio`/`enable`,
throttled once/4s) — both should be spot-checked on a real rig.

### Track C — Coaching / skill-drill suite  ★ PARALLEL — independent ★
**Goal:** the user's whole practice loop (feedBack has NONE of these).
**Port from** `slopsmith/plugins/`: `coaching`, `gamekit`, `metronome_lock`,
`mute_master`, `pitch_match`, `mute_trainer`, `practice_journal`. Each is a
self-contained plugin dir (plugin.json + screen/game/routes).
**Rebuild native for feedBack:** rename bus refs `window.slopsmith`→`window.feedBack`
(a `window.slopsmith` alias exists in feedBack core, so unchanged code *runs*, but
prefer native for maintainability); wire UI via feedBack's plugin lifecycle +
`song:*` events, **NOT** the dead `playSong` wrapper (see §7); depends on
note_detect's per-note judgment events (`note:hit`/`note:miss` on the bus) — those
work once note_detect is native.
**Acceptance:** load in feedBack (`/api/plugins` shows them `status:ready`); the
coaching panel appears after a play; the failure→skill→game links resolve.
**Structure:** each as its own repo under the user's org, cloned into
`feedBack/plugins/<id>/` (feedBack bundles plugins in-tree, no submodules).

---

## 6. Coordination (multi-LLM)

- **Track C is independent** (new plugin dirs) → safe to run fully in parallel
  with everything else.
- **N1, N2, N3 all edit `feedBack-plugin-notedetect/screen.js`** → they WILL
  conflict. Options: (a) run them serially N1→N2→N3 on `bass-port`; or (b) one
  branch each off `bass-port`, small focused diffs, merge N1 first (it's the
  priority + hardest), then rebase N2/N3.
- **Never commit to `main`** in any repo (it tracks upstream for clean rebasing).
  Feature branches only. Commit each landed, harness-verified change separately
  with the harness delta in the message.
- **Fork when pushing:** the note_detect + coaching repos should be forked to the
  user's org (`ahonnecke`) before pushing; `upstream` = the got-feedBack repo.
- End commit messages with:
  `Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>`

---

## 7. Global gotchas / pitfalls

- **No shared git history** feedBack↔slopsmith → port by diff+re-apply, not
  cherry-pick. Same lineage, so structural diffs are readable.
- **Bus rename:** feedBack uses `window.feedBack.emit/.on/.setLoop/.getLoop`.
  feedBack core aliases `window.slopsmith = window.feedBack` (app.js), so
  slopsmith-targeted code runs — but write native `window.feedBack` for new work.
- **`window.playSong` wrapper is DEAD in feedBack** — core calls its *local*
  `playSong`, not `window.playSong`, so wrappers never fire. Trigger UI injection
  / per-song setup off `song:*` events (`song:loaded`, `song:play`, `song:ended`,
  `song:pause`, `song:resume`, `song:seek`, `song:position-changed`; note
  `song:ready` may NOT be emitted — `song:loaded` comes from highway.js).
- **`#player-controls` DOM anchor exists** in feedBack (index.html) — the
  `injectButton` pattern works once *called* on a live event.
- **Audio input:** feedBack's `input_setup` plugin + capability system own
  audio-input. The slopsmith note_detect opened its *own* `getUserMedia` →
  contention. Native note_detect uses feedBack's audio path — prefer it.
- **feedBack reads `.sloppak` natively** (`SONG_EXTS=(.feedpak,.sloppak)`); the
  library needs no conversion.
- **Docker:** compose merges list-valued keys — use YAML `!override` to *replace*
  (e.g. `ports`). The NAS ships setuid rsync 3.0.9 that rejects rsync-over-ssh
  after auth; use tar-over-ssh (`tar -cf - | ssh nasty "tar -xf -"`).
- **Profiler artifact:** in a CPU profile of an idle-ish app, the top self-time
  frame (`(anonymous) <- (root)`, or a trivial rAF `loop`) is the native/idle
  bucket, NOT the jank source. Jank = GC pauses + background per-frame work. Don't
  chase the 50% "busiest callback".

---

## 8. Reference — the user's improvements & where they live

All in `slopsmith-plugin-notedetect/screen.js` (the 1.39.1 reference) unless noted:
- **Bass**: `_ND_HARMONIC_FALLBACK_*` (~L299), `_ndHarmonicCombCount`,
  `_ndHarmonicCoherenceLow`, the rescue in `_ndConstraintCheckString`; plus
  whatever gives 99 vs 55 (TBD — Track N1). Bass tools: `tools/bass-recall.js`,
  `tools/probe-bleed.js`.
- **Drills**: `startDrill`, `startDrillHere`, `_drillExpandLoop`,
  `_drillConductorOnWrap`, the "🎯 Drill here" button.
- **Scoring honesty**: clean/loose grade (`_ndGradeClean`), confirmed-tool-miss
  vs player-miss, silence signal (`_wasSilentAtNote`, ~L633).
- **Coaching suite**: `slopsmith/plugins/{coaching,gamekit,metronome_lock,mute_master,pitch_match,mute_trainer,practice_journal}`.

---

*Kept in `feedBack/MIGRATION-PLAN.md`. Update the "Current state" (§3) and the
per-track findings as work lands so parallel workers stay in sync.*
