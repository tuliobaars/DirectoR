# DirectoR — Engine Setup, Pipeline & Studio Reference

Complete reference for setting up the DirectoR Python film engine, configuring voices, running pipeline steps from R or CLI, understanding deterministic capture, and troubleshooting.

---

## One-time film engine setup

The film engine (`inst/engine`) is Python, driving Chromium via Playwright and encoding via `ffmpeg`:

```sh
brew install ffmpeg                      # macOS  (Ubuntu: sudo apt install ffmpeg)
python3 -m pip install -r "$(Rscript -e 'cat(system.file("engine/requirements.txt", package = "DirectoR"))')"
python3 -m playwright install chromium
```

In the app, click the terminal icon (bottom left) or run `DirectoR::director_doctor()` to verify versions, discovered Python interpreters, and fix commands.

**Python discovery on macOS:** R launched from RStudio or R.app often misses shell `PATH` entries, leaving `/usr/bin/python3` without packages. DirectoR automatically searches Homebrew, python.org, pyenv, conda/miniforge, and reticulate, picking the first Python that imports the engine packages. Override in the Engine Check dialog, via `DIRECTOR_PYTHON`, or with `run_app(python = "/path/to/python3")`. Homebrew's `/opt/homebrew/bin` and `/usr/local/bin` are added to the engine's `PATH` so `ffmpeg` and `git` are always found.

**Updating:** Delete the old DirectoR folder before replacing it so no stale engine files remain, then reinstall. The Engine Check verifies `DirectoR x.y.z · engine x.y.z` match.

---

## Voice providers

In **Auto** mode, DirectoR picks the best working provider on your machine and falls back cleanly if a network provider is unavailable.

| Voice | Setup | Notes |
|---|---|---|
| macOS voices | Built in | Download Premium/Enhanced voices via *System Settings › Accessibility › Spoken Content › Manage Voices* |
| Edge neural | `pip install edge-tts` | Free neural voices (requires internet) |
| OpenAI | Session API key in app | `gpt-4o-mini-tts`, follows chosen tone |
| ElevenLabs | Session API key in app | Studio quality |
| Piper | `pip install piper-tts` | Offline neural; downloads model on first use |
| Pico / eSpeak | `pip install ttspico` / `apt install espeak-ng` | Offline synthetic; great for quick drafts |
| Your own voice | Nothing | Record line-by-line in the browser or upload audio; the cut follows your timing |

---

## Studio pages in detail

| Page | Capabilities |
|---|---|
| **Library** | Paste a link or drop a zip, pick a format, optionally enable *Direct it for me* (full autopilot), and browse film posters |
| **Source** | Select source type (website, Git repo, zip, folder, or media uploads), launch options (command, start page, viewport, dark scheme, fps, sharpness), and inspect scout findings + one-click missing R package installs |
| **Story** | 5 templates (*Launch film, Teaser, Feature tour, Social vertical, Calm demo*), tone/audience, optional AI copywriter (OpenAI, Anthropic, local Ollama/LM Studio), full scene editing (*hook, title, shot, features, montage, 3-D wall, stat, quote, end card*), and zero-render live preview with music and voice |
| **Shots** | Hover-to-play recorded footage; editable action recipes (click, hover, type, select, slider, scroll, wait, key) targeting scout elements or clicked screenshot regions |
| **Sound** | Voice provider, speed, pronunciations, 7 procedural music moods (*Keys, Pulse, Bright, Drive, Ambient, Lo-fi, Cinematic*) with harmony/variation/transpose previews, tempo/ducking, custom track upload, and toggleable UI sound design |
| **Look** | Aspect ratios (`16:9`, `9:16`, `1:1`, `4:5`), themes (light, dark, brand gradient), backgrounds (aurora, mesh, grid, spotlight, solid), typography, browser chrome (macOS, minimal, glass, none), corner radius, film grain, 12 transitions, captions, and cursor style |
| **Export** | Draft (half-size, 30 fps) or Final (1080p60) plus simultaneous vertical/square cuts → MP4, captioned MP4, SRT, poster, and script |

---

## Pipeline steps & scripting

```text
scout     launch the app, explore tabs/pages/inputs/outputs; detect name, tagline, logo, colours
plan      build storyboard + VO script + shot recipes (matching README features to screens)
voice     synthesise or ingest one clip per line, cleaned and cached; stretch scenes to fit VO
capture   record each shot with a deterministic virtual clock at smooth 60 fps + cursor paths
music     compose score matched to cut points (drop, break, hits, ending) + SFX, mixed & ducked
render    render the pure-function-of-time HTML/CSS/JS motion stage frame-by-frame in Chromium
mux       loudness normalise (-14 LUFS music-only, -16 LUFS with speech), burn captions, export poster & script
```

- **CLI:** `python -m director <step> --project <folder>` (from `inst/engine`)
- **R scripting:** `dr_job_start()`, `dr_job_status()`, and `dr_run()`

### Deterministic capture

Headless Chromium cannot screen-record at steady 60 fps in real time, so DirectoR uses virtual time:
- Playwright's virtual clock controls timers, `requestAnimationFrame`, and `Date`.
- CSS animations are seeked frame-by-frame; `Math.random` is seeded.
- A drawn cursor drives the real mouse so `:hover` and active states render authentically, while storing the cursor path for smooth post-capture camera zooms.
- Server-backed apps (Shiny, Streamlit) still respond in real time; the recorder waits for idle states while replacing overly heavy blur filters with look-alike masks to preserve capture speed.

### Project folder layout

Stored in `tools::R_user_dir("DirectoR", "data")/projects` (override via `DIRECTOR_HOME` or `run_app(home = ...)`):

```text
project.json  storyboard.json  timeline.json  facts.json  scout.json  status.json  log.txt
src/  scout/  shots/<id>/f00000.jpg…  vo/  audio/  stage/  preview.html  out/
```

`storyboard.json` is plain JSON—hand-editable, version-controllable, or programmatically generated.

---

## Supported app types

- **Shiny (R):** `app.R`, `ui.R`+`server.R`, golem/rhino projects, and package apps (`inst/<dir>/app.R`) with one-click missing package installs.
- **Python apps:** Shiny for Python, Streamlit, and Gradio (using installed dependencies in the launch Python).
- **Web & Docs:** Quarto projects (requires `quarto`), Node apps (`npm run dev`/`start`, auto `npm install` on first launch), and static sites (`index.html` in root, `docs/`, `dist/`, `build/`, `public/`, `_site/`).
- **Git URLs:** GitHub, GitLab, Bitbucket, and Codeberg URLs—including `…/tree/<branch>/<subfolder>` paths.
- **Custom & Responsive:** Any launch command with `{port}` in *Source › Advanced*, live URLs, or uploaded recordings. Mobile viewports automatically open hamburger menus to reach collapsed tabs.

---

## Reliability, safety & limits

- **Reliability:** Waits patiently for slow apps (5+ min start-up patience), drops stalled third-party CDN/font requests after 8 s, restarts stuck browser workers, and degrades gracefully in autopilot (e.g., music-only if voice fails, screenshot fallback if a shot fails). Every step logs to `log.txt`.
- **Safety:** DirectoR executes the repo/zip code you point it at—only film code you trust. Session API keys stay strictly in memory and are never written to disk.
- **Limits:** Films cap at ~60 s (overlong synthetic VO speeds up gently with a warning). Built-in copywriter sticks strictly to observed app/README facts (use AI copywriter or manual edits for punchier hooks). Login-gated pages require an authenticated start URL/command or uploaded recordings. Typical capture takes 1–3 min; a Final 45 s 1080p60 render takes a few minutes on a laptop.

---

## Tests & credits

```sh
python3 tests/engine/test_engine.py            # copy, detection, timeline, music, captions, e2e render
Rscript -e 'testthat::test_dir("tests/testthat")'
```

Inter typeface by Rasmus Andersson (SIL Open Font License, base64-encoded in `inst/engine/stage/inter.woff2.b64`). Music and sound effects are synthesised from scratch (royalty-free). Built on the QuantSkill promo pipeline.
