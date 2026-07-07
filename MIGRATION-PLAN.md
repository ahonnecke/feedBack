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
- ✅ **Track C (coaching suite) ported** (branch `track-c-coaching` off `integration`).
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
  - **Runtime scaffold:** the 5 worktree dirs are bind-mounted into the running
    `feedback` container via `docker-compose.override.yml` for pre-merge
    verification. **Remove those 5 mounts once the branch merges into
    `integration`** (the real `plugins/` dir will carry them; leaving the mounts
    double-mounts the same paths).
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

### Track N1 — Bass detection  ★ PRIORITY ★
**Goal:** feedBack's note_detect matches or beats the user's low-bass recall.
**Acceptance:** harness (§4) on the Back To Black bass take ≥ **99/286**, and no
regression on a guitar take (run a guitar take + `lead.json` before/after).
**Base/branch:** `feedBack-plugin-notedetect`, branch `bass-port`.
**Reference:** `slopsmith-plugin-notedetect/screen.js` (the 99 detector).

**Findings so far (don't repeat these dead ends):**
- Back To Black bass is **entirely low-bass** (all 289 notes ≤140 Hz, in the
  blind spot). Every feedBack miss is `dx:None` (nothing detected) — i.e. notes
  die at the **fundamental-band energy gate** (`_ndConstraintCheckString`:
  `if (bandEnergy < energyThreshold) return {hit:false}`), because a bass DI's
  fundamental is weaker than its 2nd harmonic.
- The user's isolated `_ND_HARMONIC_FALLBACK_*` + `_ndHarmonicCombCount` rescue
  (in `_ndConstraintCheckString`, after the energy gate) — **porting it alone did
  NOTHING** (0 change): the misses never reach the rescue (killed at the gate).
- `_ndStringBandHz`, `_ND_VERIFY_*_BASS` constants (2.0 / 0.08 / 0.3 / 60),
  `energyThreshold = 0.03` are **IDENTICAL** between the two detectors.
- Per-note diff at offset 0 showed near-**disjoint** hit sets (both-hit=1,
  user-only=98, feedBack-only=42) — **either an alignment artifact OR the two
  methods genuinely catch different notes** (user YIN+rescue vs feedBack's
  harmonic-comb NoteVerifier). **First real step: re-run both at their true peak
  offsets and match per note by (string `s`, fret `f`, nearest time `t`)** to
  learn whether the win is *combine* or *replace*. feedBack catching 42 the user
  misses means blindly replacing could regress.

**Where the bass logic lives (both files):**
- `_ndConstraintCheckString(...)` — per-string energy+pitch check (browser path
  via `_ndScoreChord`). The energy gate is here.
- `_ndFftMagnitude`, `_ndBandEnergy`, `_ndStringBandHz` — spectrum + bands.
- feedBack ALSO has a "harmonic-comb NoteVerifier" (see the ~line-245 comment) —
  desktop-engine path, uses `harmonicSnr/fundamentalRatio/presenceRatio` from
  `_ndVerifyParamsFor`. Confirm which path the harness/browser bass scoring
  actually takes (line ~103: "browser path calls `_ndScoreChord`").
- Likely levers to investigate (harness-gated, one at a time): FFT frame size /
  window; the energy gate for low-bass (run the harmonic comb *before/instead of*
  the gate when `expectedHz` is low); YIN buffer sizing for low bass
  (`_ND_MIN_YIN_SAMPLES` / the bass override); `matchNotes` tolerance.
**Method:** change ONE lever → run harness → keep if hits↑ & guitar unaffected →
commit with the delta in the message. Iterate to ≥99.

### Track N2 — Drill conductor  (serial after/with N1 — same file)
**Goal:** the user's adaptive drill loop on feedBack's note_detect.
**Port from** `slopsmith-plugin-notedetect/screen.js`: `startDrill` speed/goal
conductor, `startDrillHere` (center-anchored "Drill here" — windows the bar under
the playhead + expands as earned; note-less-region guard), the "🎯 Drill here"
button, `_drillExpandLoop`, `_drillConductorOnWrap`.
**feedBack base already has** a drill iteration counter (`drillIterations` off
`loop:restart`) to build on. feedBack's drill is only that counter — none of the
conductor/ladder/Drill-here exists.
**Acceptance:** driving a drill loop slows→ramps→graduates; `startDrillHere`
windows the correct bar; harness/behavior check that a passage the player does
NOT clear does not falsely graduate (the user reported false-passes — verify the
pass criterion is honest; a note the detector doesn't hear must count as a miss,
not a "tool-miss" freebie that inflates the pass).

### Track N3 — note_detect small fixes  (serial — same file)
Port each from `slopsmith-plugin-notedetect`, harness/behavior-gate each:
- input-dropout detect+recover (detection silently dies without it)
- rescue silent-region early-out (`_rescueWindows`, ~84% FFT cut on poor plays)
- clean/loose hit grade (fixes lenient scoring — a 95 ms-late note is a "loose"
  hit, not clean — directly relevant to the false-pass complaint)
- silent / note-presence miss signal ("you stopped here" — player-stopped vs
  detector blind-spot; `_wasSilentAtNote`, `judgment.silent`)
- backward-seek re-score (browser path) — drill-loop scoring correctness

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
