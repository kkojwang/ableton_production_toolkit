# Ableton Production Toolkit

Three Python tools for kickstarting Ableton Live projects. No paid dependencies, no accounts required.

## The Tools

| Tool | What it does |
|------|-------------|
| **Session Templater** | Generate `.als` session files from YAML/JSON configs, with optional sample picking |
| **Euclidean Rhythm Generator** | Create MIDI files from Euclidean rhythm patterns, with weather sonification |
| **Sample Picker** | Scan your sample library and organize drum picks into project-ready folders |

The Session Templater includes the Sample Picker built-in, so for most workflows you only need two files.

---

## Quick Start

### 1. Session Templater + Sample Picker

Generate a fully structured Ableton session with curated drum samples in one command.

```bash
# First time: generate a config to customize
python3 session_templater.py --create-config --style techno

# Edit template_techno.yaml to taste, then generate:
python3 session_templater.py \
    --base default.als \
    --config template_techno.yaml \
    --samples ~/Splice/sounds \
    --vibe dark \
    --picks 4 \
    -o my_project/session.als
```

This creates:
```
my_project/
├── session.als              ← open in Ableton
└── session_samples/
    ├── kick/                ← 4 kick options to audition
    ├── snare/               ← 4 snare/clap options
    ├── hat/                 ← 4 hat/cymbal options
    ├── perc/                ← 4 percussion options
    └── sample_map.txt       ← source paths for reference
```

Open the `.als`, add the samples folder to Ableton's browser sidebar, drag and audition.

**Getting a base .als file:** Open Ableton, create a blank set with at least 1 MIDI track, 1 Audio track, and 1 Group track. Save As → `default.als`. This becomes your template.

### 2. Euclidean Rhythm Generator

Generate MIDI drum patterns from Euclidean algorithms.

```bash
# Manual layers
python3 euclidean_rhythm_gen.py --layer kick 4 16 --layer hat 7 16 --layer snare 3 8

# Use a preset
python3 euclidean_rhythm_gen.py --preset afrobeat --verbose

# Weather sonification (requires internet)
python3 euclidean_rhythm_gen.py --weather toronto --verbose
```

Drag the output `.mid` file into your Ableton session.

---

## Session Templater Reference

### Style Presets

```bash
python3 session_templater.py --list-styles
```

| Style | BPM | Tracks | Description |
|-------|-----|--------|-------------|
| `default` | 120 | 9 | Drums, bass, synth, vocal |
| `hiphop` | 90 | 11 | Beat production layout |
| `techno` | 130 | 13 | Electronic production |
| `ambient` | 80 | 8 | Textural / atmospheric |
| `mixing` | 120 | 20 | Stem groups for mixing |
| `live-performance` | 126 | 13 | DJ hybrid set |

Each style has a default vibe for sample picking (techno→dark, hiphop→trap, ambient→texture).

### Sample Picking Flags

| Flag | Description |
|------|-------------|
| `--samples DIR` | Path to your sample library (e.g. `~/Splice/sounds`) |
| `--vibe KEYWORD` | Filter samples by keyword (lofi, trap, dark, vinyl, acoustic...) |
| `--picks N` | Options per drum slot (default: 3, max: 10) |
| `--exclude WORDS` | Keywords to exclude (e.g. `--exclude acoustic orchestral`) |
| `--seed N` | Random seed for reproducible picks |
| `--scan-samples DIR` | Just scan a directory and report counts |

### Config Format

Configs are YAML or JSON. Here's the structure:

```yaml
bpm: 130
time_signature: 4/4
tracks:
  - name: Drums
    type: group       # midi, audio, or group
    color: dark_orange
  - name: Kick
    type: midi
    color: orange
    group: Drums       # nests under the Drums group
  - name: Bass
    type: midi
    color: purple
returns:
  - name: Reverb
    color: blue
  - name: Delay
    color: cyan
```

### Colors

```bash
python3 session_templater.py --list-colors
```

50+ named colors including semantic aliases: `kick`, `snare`, `hihat`, `bass`, `synth`, `vocal`, `fx`, `pad`, `guitar`, `piano`, `strings`, `brass`, `drums`, `percussion`, `bus`, `master`.

### Inspecting Existing Sessions

```bash
python3 session_templater.py --inspect my_session.als
```

Shows tracks, types, colors, groups, BPM, and time signature.

---

## Euclidean Rhythm Generator Reference

### Basic Usage

```bash
python3 euclidean_rhythm_gen.py --layer kick 4 16 --layer snare 3 8 --layer hat 7 16
```

Each `--layer` takes: name, hits, steps. Common drum names auto-map to GM MIDI notes.

### Presets

```bash
python3 euclidean_rhythm_gen.py --list-presets
```

`tresillo`, `four-on-floor`, `afrobeat`, `bossa`, `halftime`, `polymetric`, `minimal`

### Weather Sonification

```bash
python3 euclidean_rhythm_gen.py --weather toronto --verbose
python3 euclidean_rhythm_gen.py --weather "new york" --weather-mode stormy
python3 euclidean_rhythm_gen.py --list-weather-modes
```

Fetches live weather from Open-Meteo (free, no API key) and maps conditions to rhythm:

| Weather | Rhythm Parameter |
|---------|-----------------|
| Temperature | BPM |
| Wind speed | Hit density |
| Cloud cover | Step meters (even vs odd) |
| Humidity | Swing |
| Precipitation | Accent probability |
| Air pressure | Velocity |
| Hourly variance | Humanize |
| Wind gusts | Pattern rotation |

Weather modes: `auto`, `stormy`, `calm`, `breezy`, `humid`

### Key Flags

| Flag | Description |
|------|-------------|
| `--layer NAME HITS STEPS` | Add a rhythm layer |
| `--rotate NAME N` | Rotate a pattern by N steps |
| `--preset NAME` | Use a built-in preset |
| `--bpm N` | Set tempo |
| `--bars N` | Number of bars (default: 4) |
| `--swing 0.0-1.0` | Swing amount |
| `--accent 0.0-1.0` | Accent probability |
| `--humanize N` | Velocity randomization ±N |
| `--seed N` | Reproducible randomness |
| `--verbose` | Print pattern grid |

---

## Requirements

- Python 3.7+
- **No required dependencies** — everything works with the standard library
- Optional: `pyyaml` for YAML config support (`pip install pyyaml`), otherwise use JSON
- Weather sonification requires internet access

---

## Example Workflow

```bash
# 1. Create a techno session config
python3 session_templater.py --create-config --style techno

# 2. Generate the session with dark drum samples from Splice
python3 session_templater.py \
    --base default.als \
    --config template_techno.yaml \
    --samples ~/Splice/sounds \
    --picks 4 \
    -o techno_project/session.als

# 3. Generate some Euclidean rhythms
python3 euclidean_rhythm_gen.py --preset four-on-floor --bpm 130 -o techno_project/rhythm_main.mid
python3 euclidean_rhythm_gen.py --preset polymetric --bpm 130 -o techno_project/rhythm_poly.mid

# 4. Generate a weather-driven pattern for inspiration
python3 euclidean_rhythm_gen.py --weather toronto --verbose -o techno_project/rhythm_weather.mid

# 5. Open session.als in Ableton
#    - Add techno_project/ to browser sidebar
#    - Drag samples from session_samples/ onto drum tracks
#    - Drag .mid files onto MIDI tracks
#    - Swap, tweak, produce
```
