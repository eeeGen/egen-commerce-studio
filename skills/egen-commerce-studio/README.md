# eGen Commerce Studio

Codex-first ecommerce visual studio for product hero images, PDP detail image packs, ads, social posts, and campaign-consistent image prompts.

The default image path is Codex built-in Image Gen. It does not require `IMG_API_KEY`, `.env`, apimart, or an OpenAI-compatible API key.

## Default Codex Workflow

1. Describe the product, platform, audience, and goal.
2. The skill creates a visual brief, conversion driver diagnosis, Campaign Style Lock, and image prompt set.
3. When you ask to generate images, Codex uses built-in Image Gen.
4. Project-bound outputs should be saved under `generated-images/<campaign-slug>/`.

## External API Fallback

`scripts/generate_image.py` remains available only for standalone CLI use outside Codex or when you explicitly ask for external API mode.

Fallback requires local environment variables:

```dotenv
IMG_BASE_URL=https://api.example.com/v1
IMG_MODEL=gpt-image-2
IMG_API_KEY=your-api-key
```

Never commit `.env` or real API keys.
