# eGen Commerce Studio

Codex-first ecommerce visual studio for product hero images, PDP detail image packs, ads, social posts, and campaign-consistent image prompts.

This repository is a Codex plugin. It uses Codex built-in Image Gen by default, so normal image generation does not require API keys, `.env`, apimart, or an OpenAI-compatible API.

## Install From GitHub

After the repository is published:

```powershell
codex plugin marketplace add eeeGen/egen-commerce-studio --ref main
codex plugin add egen-commerce-studio@egen-commerce-studio
```

Start a new Codex task after installing so the skill is loaded.

For updates:

```powershell
codex plugin marketplace upgrade egen-commerce-studio
codex plugin add egen-commerce-studio@egen-commerce-studio
```

## What It Does

- Builds ecommerce visual briefs and conversion-driven image strategies.
- Writes product hero, PDP, marketplace, ad, social, livestream, and campaign prompts.
- Creates multi-image Campaign Style Locks so image sets stay visually consistent.
- Generates image packs through Codex built-in Image Gen when requested.
- Keeps `scripts/generate_image.py` as an external API fallback only.

## Default Codex Workflow

Ask for an ecommerce visual task, for example:

```text
Create an Amazon PDP image pack for this product photo.
```

The skill will:

1. Diagnose the conversion driver.
2. Create a visual brief.
3. Build a Campaign Style Lock for multi-image tasks.
4. Plan the hero and PDP image sequence.
5. Generate prompts or call Codex Image Gen when you ask for images.

Project-bound generated images should be saved under:

```text
generated-images/<campaign-slug>/
```

## External API Fallback

The fallback script exists for standalone CLI workflows outside Codex or when a user explicitly asks for external API mode.

```powershell
python .\skills\egen-commerce-studio\scripts\generate_image.py --prompt "clean product hero image" --size 1:1
```

Fallback mode requires local credentials:

```dotenv
IMG_BASE_URL=https://api.example.com/v1
IMG_MODEL=gpt-image-2
IMG_API_KEY=your-api-key
```

Never commit `.env` or real API keys. `.env.example` must only contain unusable placeholders.

## Repository Layout

```text
.codex-plugin/plugin.json                 Codex plugin manifest
.agents/plugins/marketplace.json          Codex marketplace manifest
skills/egen-commerce-studio/               Codex skill
.claude/skills/ecom-details-image/         Claude/OpenClaw compatibility skill
data/                                      Example product reference images
generated-images/                          Local generated outputs, ignored by Git
```

## Safety

- Do not write, commit, or echo real API keys.
- Do not invent ratings, certifications, sales numbers, test results, reviews, brand authorization, medical claims, or performance claims.
- Use proof placeholders when the user has not provided evidence.

## License

MIT
