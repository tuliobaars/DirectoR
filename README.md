# DirectoR

**Paste a link. Get a 1080p60 launch film.** Give DirectoR a website URL, a Shiny app, a GitHub repo, or a source ZIP—it launches and explores your app like a curious user, writes a grounded storyboard and voice-over script, captures butter-smooth **60 fps footage**, composes an original royalty-free score, and cuts a punchy **sub-60-second film** with kinetic typography, camera zooms, and transitions.

Wrapped in a **Taiga Lumen** (Studio dark) Shiny studio, built on a deterministic Python + Playwright + `ffmpeg` film engine.

[![DirectoR Library](docs/features/01-library.jpg)](docs/features/01-library.jpg)

> **Watch the 30s promo:** [`media/DirectoR_teaser_30s.mp4`](media/DirectoR_teaser_30s.mp4) (1080p60, H.264/AAC).

---

## Full Autopilot — Or Direct Every Frame

Click **Direct it for me** to go from a raw URL to a finished master MP4 in one run, or step into any stage of the studio to tweak copy, camera moves, music mood, and visual polish.

| | |
|---|---|
| [![Autopilot](docs/features/08-autopilot.jpg)](docs/features/08-autopilot.jpg)<br>**Autopilot** — Scout, script, voice, capture, score, and cut with live progress | [![Source & Scout](docs/features/03-source-scout.jpg)](docs/features/03-source-scout.jpg)<br>**Source & Scout** — Auto-detects Shiny, Streamlit, Gradio, Quarto, Node & static sites |

- **Real, grounded storyboards:** Matches features from your `README.md` directly to the screens the scout discovers—no hallucinated claims (optional OpenAI, Anthropic, or local Ollama/LM Studio copywriter).
- **Zero-wait live preview:** Play your storyboard in real time with voice and music right inside the browser before spending a second rendering video.

[![Story Editor & Live Preview](docs/features/04-story.jpg)](docs/features/04-story.jpg)

---

## Architecture

![How DirectoR works](docs/images/architecture.svg)

Because headless browsers drop frames during live screen recording, DirectoR drives Playwright on a **deterministic virtual clock**—seeking CSS animations frame-by-frame while moving a real cursor for authentic hover states and smooth click-follow camera zooms.

---

## Deterministic 60 fps Shots, Original Music & Studio Look

Every recorded shot is an editable recipe of user actions (*click, hover, type, drag slider, scroll*). Pair your footage with **7 procedural royalty-free music moods** (auto-ducked behind voice-over), built-in or neural TTS (or your own mic), and broadcast-grade motion graphics in **16:9, 9:16, 1:1, or 4:5**.

| | |
|---|---|
| [![Shots](docs/features/05-shots.jpg)](docs/features/05-shots.jpg)<br>**Shots** — Hover-to-play 60 fps captures with editable action recipes | [![Look](docs/features/07-look.jpg)](docs/features/07-look.jpg)<br>**Look** — Aspect ratios, themes, browser chrome, 12 transitions & word-by-word captions |

---

## Quick Start

```r
# 1. Install R package
install.packages(c("shiny", "bslib", "jsonlite", "processx"))
devtools::install("DirectoR")          # or: R CMD INSTALL DirectoR
```

```sh
# 2. One-time film engine setup (ffmpeg + Playwright Chromium)
brew install ffmpeg                    # Ubuntu: sudo apt install ffmpeg
python3 -m pip install -r "$(Rscript -e 'cat(system.file("engine/requirements.txt", package = "DirectoR"))')"
python3 -m playwright install chromium
```

```r
# 3. Launch the studio (or try the bundled Orbit sample dashboard)
DirectoR::run_app()
DirectoR::director_doctor()            # verifies Python, Playwright & ffmpeg

# Optional: run the bundled sample app and paste http://127.0.0.1:3838 into Library
shiny::runApp(system.file("examples/orbit", package = "DirectoR"), port = 3838)
```

---

## Delivery & Design System

| Format | Status | Entry point |
|---|---|---|
| **Shiny** | ✓ Shipped | `DirectoR::run_app()`, `director_app()`, `app.R` |
| **Quarto** | Specified | Planned `dr_export_quarto(project)` press kit |
| **Standalone HTML** | Specified | Planned `dr_export_html(project)` interactive player |

Styled with **Taiga Lumen** ([`../taiga-design-system/`](../taiga-design-system/README.md)).

---

## Deep-Dive Docs

- **[Engine Setup, Pipeline & Studio Reference](docs/REFERENCE.md)** — macOS Python discovery, all 7 voice providers, deterministic capture internals, project folder layout, CLI/R scripting (`dr_run()`), reliability, safety, and tests.
- **[Design System & Full 9-Screenshot Gallery](docs/DESIGN.md)** — Studio dark tokens, all 9 feature screenshots with captions, and Taiga delivery specs.
