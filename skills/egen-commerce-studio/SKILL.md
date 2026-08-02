---
name: egen-commerce-studio
description: Create ecommerce product image strategy, campaign-consistent image prompts, product hero images, PDP detail image packs, ads, social posts, and optional Codex Image Gen outputs. Use when the user asks for ecommerce visuals, product photography prompts, PDP image planning, marketplace listing images, or direct image generation for product marketing. Defaults to Codex built-in Image Gen; external API scripts are fallback only.
---

# eGen Commerce Studio

Use this skill for ecommerce visual strategy, product image prompts, marketplace hero images, PDP detail image packs, ad creatives, social visuals, and direct image generation through Codex.

This is a Codex-first plugin. The default generation path is the built-in `image_gen` tool and does not require any API key. The bundled `scripts/generate_image.py` script is an external API fallback only.

## Modes

### Brief / Prompt Mode

Use this mode when the user asks for strategy, prompt writing, creative direction, or a visual plan without explicitly asking to generate images.

Return:

1. Visual Brief
2. Conversion Driver Diagnosis for product or marketing tasks
3. Campaign Style Lock when the task has multiple images
4. Image Pack Plan for PDP, marketplace, or multi-image requests
5. Final Image Prompt or prompt set
6. Negative Constraints
7. Assumptions

### Codex Image Gen Mode

Use this mode when the user explicitly asks to generate images, render images, produce assets, or create an image pack.

Default behavior:

1. Build the visual brief and final prompt first.
2. For multi-image tasks, create one Campaign Style Lock and reuse it verbatim in every image prompt.
3. Use Codex built-in `image_gen` for generation.
4. Generate one image per distinct asset or screen. Do not collapse a PDP image pack into one stitched image unless the user explicitly asks for a collage.
5. If the output is project-bound, save the generated files under `generated-images/<product-or-campaign-slug>/`.
6. If the output is only for preview or brainstorming, inline display is enough.

Reference images:

- If the user provides a local product image path, inspect it first with `view_image` so it is visible in the conversation, then use it as a reference for `image_gen`.
- Label image roles explicitly: product reference, style reference, edit target, or supporting reference.

### External API Fallback Mode

Use `scripts/generate_image.py` only when one of these is true:

- The user explicitly asks for CLI mode, external API mode, apimart, OpenAI-compatible API, or `generate_image.py`.
- Codex built-in `image_gen` is unavailable and the user explicitly confirms fallback use.
- The user needs a standalone script workflow outside Codex.

Fallback requirements:

- Requires the user to set API credentials locally through `.env` or environment variables.
- Never ask the user to paste an API key in chat.
- Never write, commit, or echo a real API key.
- Keep `.env.example` values as unusable placeholders only.

## Ecommerce Workflow

For product and marketing image tasks, first choose one primary conversion driver:

- Visual-driven: appearance, quality, texture, giftability, style match, premium feel.
- Pain-point-driven: inconvenience, risk, time loss, discomfort, repeated friction.
- Emotional-value-driven: identity, confidence, belonging, status, care, delight, novelty.

For PDP, Amazon A+, Shopify product pages, marketplace listing packs, or full product image sets, default to:

- 5 hero/listing images: opening claim, texture or mechanism, use scene, comparison or proof, offer/trust/CTA.
- 7 to 9 PDP detail images: first-screen continuation, pain-point expansion, mechanism explanation, benefits infographic, steps, scenarios, comparison, trust proof, FAQ or CTA.

Do not invent certifications, test results, ratings, sales numbers, reviews, trademark rights, or medical/performance claims. If proof is missing, use clear placeholders such as proof placeholder or user-provided evidence needed.

## Campaign Style Lock

For any multi-image task, write one Campaign Style Lock before the image prompts and repeat it verbatim at the start of every prompt.

Include:

- Visual direction
- Fixed palette with hex colors
- Warm, cool, or neutral tone
- Typography system
- Background system
- Lighting system
- Layout system
- Icon or infographic style
- Stable product scale and angle rules
- Drift prevention list

Default lock:

```text
Campaign Style Lock: consistent premium ecommerce visual system across the entire image set; fixed palette of clean off-white #FAFAF7 background, deep charcoal #2D2D2D text, one product-matched accent color, and one soft secondary accent; neutral-cool studio lighting; modern geometric sans-serif headline placeholders only; consistent compact info labels; consistent thin-line icon style; clean high-end product photography mixed with minimal infographic elements; stable product scale and placement; generous whitespace; no color palette changes, no mixed fonts, no random backgrounds, no inconsistent lighting, no mismatched icon styles.
```

## Prompt Rules

- Default to English image prompts unless the user asks otherwise.
- Use hex color codes instead of vague color names.
- Specify product scale as percentages.
- Specify whitespace explicitly.
- Keep image text short and quote exact text.
- Use different camera angles across image packs.
- PDP detail images must be ecommerce infographic screens, not just product photos from different angles.
- Add concrete negative constraints: no fake logos, no watermark, no extra text, no invented certification, no clutter.

## Template System

Use templates from `references/templates/` when they match the task. Read only the matching template file.

Common mappings:

- Hero image, white background, packshot: `01-hero-image.json`
- Lifestyle scene: `02-lifestyle-scene.json`
- Flat lay: `03-flat-lay.json`
- Detail or macro: `04-detail-macro.json`
- Poster or banner: `05-poster-banner.json`
- Social media: `06-social-media.json`
- UGC: `07-ugc-style.json`
- Model showcase: `08-model-showcase.json`
- Before and after: `09-before-after.json`
- Packaging: `10-packaging.json`
- Infographic or PDP: `11-infographic.json`
- Creative concept: `12-creative-concept.json`
- Size/spec/steps: `13-size-spec.json`
- Bundle or multi-product: `14-multi-product.json`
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

If there is no clear match, use `01-hero-image.json` as the base.

## Output Format

Brief / Prompt mode:

1. Matched Template
2. Visual Brief
3. Conversion Driver Diagnosis
4. Campaign Style Lock when applicable
5. Image Pack Plan when applicable
6. Final Prompt or Prompt Set
7. Negative Constraints
8. Assumptions

Codex Image Gen mode:

1. Matched Template
2. Final Prompt or Prompt Set
3. Campaign Style Lock when applicable
4. Generated Files or inline images
5. Assumptions / Notes

Fallback mode:

1. Explain that external API fallback was explicitly selected.
2. List required local environment variables without asking for the key value.
3. Run or provide the `scripts/generate_image.py` command as appropriate.
4. Return generated file paths.

## Safety Checks

Before final output, verify:

- No real API key appears in prompts, docs, or generated files.
- Product claims do not invent proof.
- Multi-image prompts share the same Campaign Style Lock.
- PDP detail prompts contain infographic structure.
- Generated project-bound images are saved in the workspace, not only in Codex's default generated image location.
