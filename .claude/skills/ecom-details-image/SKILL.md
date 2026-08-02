---
name: ecom-details-image
description: Create ecommerce product image strategy, campaign-consistent image prompts, product hero images, PDP detail image packs, ads, social posts, and optional generated outputs. In Codex, default to built-in Image Gen without API keys; use scripts/generate_image.py only as an explicit external API fallback.
---

# ecom-details-image Skill

This is the Claude/OpenClaw compatibility entry for eGen Commerce Studio. The Codex plugin entry is `skills/egen-commerce-studio/SKILL.md`.

For Codex, default image generation uses built-in Image Gen and does not require API keys, `.env`, apimart, or OpenAI-compatible API credentials. The bundled `scripts/generate_image.py` script is an external API fallback only.

## Modes

### Brief / Prompt Mode

Use when the user asks for visual strategy, ecommerce image direction, or prompt writing.

Return:

1. Visual Brief
2. Conversion Driver Diagnosis for product or marketing tasks
3. Campaign Style Lock for multi-image tasks
4. Hero image and PDP detail image plan when applicable
5. Final Prompt or prompt set
6. Negative Constraints
7. Assumptions

### Codex Image Gen Mode

Use when the user explicitly asks to generate, render, or create images in Codex.

1. Build the final prompt first.
2. Use one shared Campaign Style Lock for multi-image packs.
3. Use Codex built-in Image Gen by default.
4. Generate one image per distinct asset or PDP screen.
5. Save project-bound outputs under `generated-images/<campaign-slug>/`.

### External API Fallback Mode

Use `scripts/generate_image.py` only when the user explicitly asks for CLI mode, apimart, OpenAI-compatible API, external API mode, or standalone script use.

Fallback requirements:

- User sets API credentials locally.
- Never ask for or echo the full API key in chat.
- Never commit `.env` or real API keys.

## Ecommerce Defaults

Choose one conversion driver before creating prompts:

- Visual-driven
- Pain-point-driven
- Emotional-value-driven

For PDP, marketplace, Amazon A+, Shopify, or full product image packs, default to:

- 5 hero/listing images
- 7 to 9 PDP detail images

Do not invent certifications, ratings, sales, reviews, test results, medical claims, performance claims, or brand authorization.

## Campaign Style Lock

For multi-image tasks, create one Campaign Style Lock and repeat it verbatim at the start of every prompt.

Default lock:

```text
Campaign Style Lock: consistent premium ecommerce visual system across the entire image set; fixed palette of clean off-white #FAFAF7 background, deep charcoal #2D2D2D text, one product-matched accent color, and one soft secondary accent; neutral-cool studio lighting; modern geometric sans-serif headline placeholders only; consistent compact info labels; consistent thin-line icon style; clean high-end product photography mixed with minimal infographic elements; stable product scale and placement; generous whitespace; no color palette changes, no mixed fonts, no random backgrounds, no inconsistent lighting, no mismatched icon styles.
```

## Template System

Use matching templates from `references/templates/`. Read only the matching template.

Common mappings:

- Product hero or packshot: `01-hero-image.json`
- Lifestyle: `02-lifestyle-scene.json`
- Flat lay: `03-flat-lay.json`
- Detail or macro: `04-detail-macro.json`
- Poster or banner: `05-poster-banner.json`
- Social media: `06-social-media.json`
- UGC: `07-ugc-style.json`
- Model showcase: `08-model-showcase.json`
- Comparison: `09-before-after.json`
- Packaging: `10-packaging.json`
- Infographic or PDP: `11-infographic.json`
- Creative concept: `12-creative-concept.json`
- Size/spec/steps: `13-size-spec.json`
- Bundle: `14-multi-product.json`
- Livestream: `15-livestream.json`
- Try-on: `16-try-on-virtual.json`
- Exploded view: `17-exploded-view.json`
- Ghost mannequin: `18-ghost-mannequin.json`
- Multi-angle grid: `19-multi-angle-grid.json`
- Magazine editorial: `20-magazine-editorial.json`
- Seasonal campaign: `21-seasonal-campaign.json`
- Luxury atmospherics: `22-luxury-atmospherics.json`
- Device mockup: `23-device-mockup.json`
- Storefront: `24-storefront.json`
- Sports campaign: `25-sports-campaign.json`

## Prompt Rules

- Default to English image prompts unless requested otherwise.
- Use hex colors.
- Specify product scale and whitespace.
- Keep in-image text short and quote exact text.
- PDP detail images must be ecommerce infographic screens.
- Add concrete negative constraints.
- Verify no real API key appears in outputs.
