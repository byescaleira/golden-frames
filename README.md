<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/header-dark.svg">
  <img src="docs/readme/header-light.svg" alt="golden-frames. Spec-driven cinematic video editing by Claude" width="100%">
</picture>

<p align="center">
<img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10+-62626a?labelColor=232227&logo=python&logoColor=white">
<img alt="ffmpeg" src="https://img.shields.io/badge/ffmpeg-required-62626a?labelColor=232227&logo=ffmpeg&logoColor=white">
<img alt="Claude Code skill" src="https://img.shields.io/badge/claude%20code-skill-62626a?labelColor=232227">
<img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-62626a?labelColor=232227">
</p>

<p align="center">
Spec-driven cinematic video editing by Claude: point it at a folder of your footage and a song, and it edits a warm, calm, square video.<br>
Nothing is generated with AI. It only cuts, frames, retimes, grades and titles the real footage.
</p>

<p align="center">
<a href="#-status">Status</a> · <a href="#-features">Features</a> · <a href="#-getting-started">Getting started</a> · <a href="#-documentation">Documentation</a> · <a href="#-license">License</a>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Status

A personal project. Early version: one commit on `main`, no tags or releases yet.

| | |
| --- | --- |
| Runs on | Python 3.10 or later and ffmpeg, driven by Claude Code |
| Built with | Python (librosa, NumPy, Pillow) and ffmpeg filters |
| Delivers | A square video: 1080 in H.264 for social media and a 2160 master in 10-bit HEVC |
| Made for | Short videos from your own footage and music: anniversaries, trips, vlogs |

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Features

- **Reads the whole footage folder.** It probes every clip for length, frame rate and format, and builds contact sheets with three frames per clip.
- **Cuts on the song's phrases.** It measures the song's energy, onsets and tempo, and proposes cuts where a phrase starts, not on every beat.
- **One look for mixed footage.** Each shot gets its own correction (black and white points, exposure, white balance, saturation), flat LOG clips are flagged, and then one warm film look goes on every shot: a soft S-curve, teal shadows and warm highlights, halation, vignette and fine grain.
- **Film title cards.** Opening and closing titles are drawn at the output resolution, so the 4K master gets sharp type.
- **Checks before delivery.** The review counts the frames against the edit, measures loudness and builds a sheet with one frame per shot. Metadata and one chapter per shot are added without re-encoding.
- **Styles from references.** It measures videos you like (cut rhythm, cuts on the music, color) so Claude can propose a new style from the numbers.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Getting started

1. Put `ffmpeg` and `ffprobe` on your `PATH`. The "full" build with `libx265` is recommended; the 2160 master uses it.
2. Install the Python packages:

   ```sh
   pip install -r requirements.txt
   ```

3. For the default titles, install Bodoni MT, Gill Sans MT and Garamond. They come with Windows and Microsoft Office. Without them, the style falls back to Georgia or Times.
4. Open [Claude Code](https://claude.com/claude-code) in this repository and describe the video:

   ```text
   /golden-frames anniversary video, 45 s, footage in D:/osmo, music D:/music/theme.mp3
   ```

Claude writes the project spec from `specs/project.template.md` and asks only for what is missing. Then it runs the steps of the skill and shows contact sheets and previews where a decision is needed.

Each step is also a script you can run from the repository root:

| Step | Command | What it does |
| --- | --- | --- |
| Inventory | `python tools/scan.py <project>` | Probes every clip and builds contact sheets |
| Music | `python tools/music.py <project> [--write]` | Maps the song and suggests cuts; `--write` saves them to `project.json` |
| Picks | `python tools/picks.py <project> <index>:<frame> ...` | A grid of candidate frames to compare |
| Color | `python tools/grade.py <project> [--preview]` | Measures and corrects each shot, adds the look; `--preview` shows before and after |
| Titles | `python tools/titles.py <project> [--size 1080]` | Opening and closing title cards as transparent PNGs |
| Render | `python tools/render.py <project> --size 1080` or `--size 2160` | Renders the edit with music, titles and fades |
| Review | `python tools/review.py <project> <video> [--titles]` | Frame count, loudness and a sheet with one frame per shot |
| Metadata | `python tools/metadata.py <project> <video>` | Tags and chapters, remuxed without loss |
| References | `python tools/reference_profile.py <video> --name <name>` | Measures a reference video into `styles/refs/<name>.profile.json` |

Project work folders (`projects/*/work/`), media files and the frame sheets of reference videos stay out of git.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> Documentation

| Document | What it holds |
| --- | --- |
| [Rules](specs/rules.md) | Fixed rules for every project: no AI-generated content, framing, continuous music, duration exact to the frame, privacy |
| [Style](specs/style.md) | The default style: story, rhythm, framing, color and typography |
| [Style numbers](styles/golden-frames.json) | The same style as the numbers the tools read |
| [Project template](specs/project.template.md) | The form for each new video |
| [Example project](projects/example/project.json) | An anonymized example: 45 seconds, 20 shots |
| [Skill](.claude/skills/golden-frames/SKILL.md) | The steps Claude follows to edit a video |
| [Agents](CLAUDE.md) | Rules for Claude in this repository |
| [Docs index](docs/README.md) | Everything above in one list |

The specs are in English. The skill and `CLAUDE.md` stay in Portuguese.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg"><img src="docs/readme/mark-light.svg" alt="" width="24"></picture> License

MIT. See [LICENSE](LICENSE). No fonts, music or footage are included in this repository. The music and footage you use in your projects still belong to their owners.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/footer-dark.svg">
  <img src="docs/readme/footer-light.svg" alt="byescaleira" width="100%">
</picture>

<p align="center"><sub>Part of <a href="https://byescaleira.com">byescaleira</a></sub></p>
