# Reels Cover Generator Skill

Production-oriented skill and scripts for generating consistent Instagram Reels covers with OpenAI GPT Image 2.

The repo is designed for an agent workflow: the agent reads `SKILL.md`, studies approved cover references, checks person references, extracts frames from uploaded Reels, builds a final image prompt, generates variants, validates safe zones, and saves metadata for future iterations.

## What it does

- Generates vertical Reels covers, square covers, 4:5 posts, 16:9 banners, and Telegram post images.
- Uses `gpt-image-2` through the OpenAI Image API.
- Supports text prompts, long post descriptions, uploaded images, and uploaded videos.
- Uses `references/approved-covers/` as the main style source.
- Uses `references/people/main-person/` for face consistency.
- Extracts video frames with `ffmpeg`.
- Saves every prompt and output metadata.
- Keeps generated art in valid GPT Image 2 sizes, then exports exact target dimensions with `sharp`.

## Install

```bash
npm install
cp .env.example .env
```

Add your API key to `.env`:

```bash
OPENAI_API_KEY=your_api_key_here
```

Install ffmpeg if you plan to use video input:

```bash
# macOS
brew install ffmpeg

# Ubuntu / WSL
sudo apt-get update && sudo apt-get install -y ffmpeg
```

## Folder workflow

```text
references/approved-covers/       # put 5-30 approved covers here
references/rejected-covers/       # optional: bad covers to avoid
references/people/main-person/    # put 5-30 real photos of the person here
references/brand/logos/           # exact logos for manual or scripted overlay
inputs/videos/                    # temporary video inputs
inputs/images/                    # temporary image inputs
inputs/texts/                     # optional text files
outputs/drafts/                   # generated drafts
outputs/finals/                   # exact-size exported files
outputs/metadata/                 # prompts, frames, style profile, validation
```

The `.gitignore` keeps heavy/private input and output files out of Git by default, while preserving folder structure through `.gitkeep` files.

## Generate from text

```bash
npm run generate -- \
  --text "Пост про ИИ-агентов для бизнеса" \
  --format reels-cover \
  --variants 4 \
  --mode strict-brand
```

## Generate from video

```bash
npm run generate -- \
  --video ./inputs/videos/reel.mp4 \
  --text "Почему промпты больше не решают" \
  --format reels-cover \
  --variants 4
```

The script extracts frames to `outputs/metadata/frames/` and uses the best available frame as a pose or face reference.

## Generate from an image reference

```bash
npm run generate -- \
  --image ./inputs/images/person.jpg \
  --text "Собери ИИ-агента под свои задачи" \
  --format reels-cover \
  --variants 2
```

Uploaded images have the highest identity priority.

## Analyze approved references

```bash
npm run analyze:references
```

This creates or updates:

```text
outputs/metadata/style-profile.json
references/brand/visual-style.md
```

The current analyzer is intentionally lightweight. It scans reference files and creates an editable style profile. The agent should still inspect the actual images before generating covers.

## Extract video frames only

```bash
npm run extract:frames -- --video ./inputs/videos/reel.mp4 --count 12
```

## Validate a generated file

```bash
npm run validate -- --image ./outputs/finals/reels-cover-final.png --format reels-cover
```

## Formats

| Format | Final size | Generation size |
|---|---:|---:|
| `reels-cover` | 1080×1920 | 1088×1920 |
| `youtube-shorts-cover` | 1080×1920 | 1088×1920 |
| `instagram-square` | 1080×1080 | 1088×1088 |
| `instagram-post` | 1080×1350 | 1088×1360 |
| `youtube-16-9` | 1920×1080 | 1920×1088 |
| `telegram-horizontal` | 1280×720 | 1280×720 |

GPT Image 2 requires valid generation sizes. The final export step crops/resizes to the exact platform size.

## Modes

- `draft`: faster, looser, good for rough exploration.
- `strict-brand`: closer to approved references, fewer experiments, best default for production.
- `experimental`: bolder visual metaphors while keeping readability and safe zones.

## Reference priority

Face and identity:

1. Uploaded image from the current request.
2. Best selected frame from uploaded video.
3. Files from `references/people/main-person/`.
4. No specific face if no references exist.

Style:

1. `references/approved-covers/`.
2. `references/brand/visual-style.md`.
3. Built-in default cover style.

## Safe zones

For Reels, the key safe area is roughly:

```text
x: 80-860
y: 220-1500
```

Avoid important text in the bottom UI area and right-side action button area.

## Notes about logos

If exact logos are needed, put them in `references/brand/logos/`. Generative models often distort logos. The preferred production workflow is to generate the composition with space for the logo and overlay the original asset manually or with `sharp` later.

## Repo status

This is a starter production scaffold. It is built to be expanded after real approved covers and face references are uploaded.
