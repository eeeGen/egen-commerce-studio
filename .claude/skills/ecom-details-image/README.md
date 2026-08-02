# ecom-details-image

Compatibility skill for eGen Commerce Studio.

In Codex, use the plugin skill `egen-commerce-studio`. It generates ecommerce visual briefs, product image prompts, PDP image packs, and optional images through Codex built-in Image Gen.

## Default In Codex

- No API key is required.
- No `.env` file is required.
- Image generation uses Codex built-in Image Gen.
- Project-bound outputs should be saved under `generated-images/<campaign-slug>/`.

## External API Fallback

`scripts/generate_image.py` remains available for users who explicitly need standalone CLI generation through apimart or an OpenAI-compatible image API.

Fallback configuration example:

```dotenv
IMG_BASE_URL=https://api.example.com/v1
IMG_MODEL=gpt-image-2
IMG_API_KEY=your-api-key
```

Never commit real API keys.
