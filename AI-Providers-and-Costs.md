# AI Providers and Costs

## What it costs

Recording and encoding run on your machine and cost nothing. Each app owner pays their AI provider for their own use, with their own key.

The studio shows an estimate before you generate, and each video records what it actually cost, from the token counts the API returns. A video's cost adds up across every attempt and is never reset, including when you update the package.

Estimates for an app with about 80 routes:

| Model, effort | 30 seconds | 1 minute | 2 minutes |
| --- | --- | --- | --- |
| Claude Opus 5.5, high | ~$0.54 | ~$0.63 | ~$0.90 |
| Claude Opus 5.5, medium | ~$0.37 | ~$0.45 | ~$0.66 |
| Claude Sonnet 5.5, high (the default) | ~$0.27 | ~$0.32 | ~$0.45 |
| Claude Sonnet 5.5, medium | ~$0.19 | ~$0.23 | ~$0.33 |
| Claude Haiku 5.5, high | ~$0.02 | ~$0.02 | ~$0.03 |

Sample data adds a little: the AI reads the access rules and adds records. Two real 30-second Sonnet videos on sample data cost $0.21 and $0.22.

Real videos land close to these: a 30-second Haiku video cost $0.015 and a 90-second Opus video with two versions cost $0.67, both including two repairs. "Complete with AI" costs about a cent.

Costs are worked out from the token counts the API returns and the prices in the config, which match [Anthropic's price list](https://platform.claude.com/docs/en/about-claude/pricing), per million tokens:

| Model | Input | Cache write (5 min / 1 hour) | Cache read | Output |
| --- | --- | --- | --- | --- |
| Claude Opus 5.5 | $4 | $5 / $8 | $0.20 | $20 |
| Claude Sonnet 5.5 | $2 | $2.50 / $4 | $0.10 | $10 |
| Claude Haiku 5.5 | $0.10 | $0.125 / $0.20 | $0.01 | $0.50 |

Haiku charges five times these prices for a request whose prompt (cached tokens included) is over 100K tokens, and the package counts that. Thinking is billed as output. Update the prices in the config if your provider's change.

**The default model** is the cheapest one marked `reliable` whose provider has a key: Claude Sonnet 5.5 out of the box. Set `VIDEO_DEMO_MODEL` to choose your own.

## Keeping costs down

- **Set a spending limit** on each video. Every video starts at $0.50; change that with `VIDEO_DEMO_MAX_COST`. The AI plans within it and stops before going over. The limit is for each attempt: **Try again** gets the same budget again, and the video's cost adds every attempt up.
- **Use Sonnet, or medium effort.** Try Haiku for short, simple videos.
- **Keep videos short** and **cap the steps**.
- **Give a start page** and a precise description, so the AI reads less code.
- **Narrow `ai.code.paths`** to the folders that matter, and put facts the code doesn't show in `ai.notes`.
- **Re-record instead of re-planning** after a design change: free.
- **Improve with AI before planning again.** A cent or two to sharpen the description from how the last attempt went can save a failed plan and its repairs.
- **Add versions, not videos.** Screens share one plan.
- **Stop** a video the moment it is going wrong.

The package keeps requests cheap already: each plan is [rehearsed](The-Studio#the-plan-is-rehearsed-before-it-is-recorded) without recording before it is recorded, at no AI cost, so a broken step is fixed before a recording is wasted; the AI [looks at a page](The-Studio#the-ai-can-look-at-a-page) only when the code doesn't settle a label, about a cent a look, at most three per video; the conversation is cached, long recordings use the one-hour cache so repairs still hit it, and a failed step sends only the part of the page around it.

## Providers

Claude, through the official Anthropic SDK, is the default and gets the most out of the package: prompt caching, effort control, strict tool schemas, and fallbacks when a request is declined.

Other providers go through [Prism](https://github.com/prism-php/prism): OpenAI, Gemini, Mistral, DeepSeek, Groq, xAI, OpenRouter, and local models with Ollama.

```bash
composer require prism-php/prism:^0.100
php artisan vendor:publish --tag=prism-config
```

Set the provider's key in `.env`, as Prism reads it, and choose the model:

```dotenv
# OpenAI
OPENAI_API_KEY=sk-...
VIDEO_DEMO_MODEL=gpt-6.1-sol

# Google Gemini
GEMINI_API_KEY=...
VIDEO_DEMO_MODEL=gemini-3.8-flash

# Ollama, on your machine: no key, no cost
OLLAMA_URL=http://localhost:11434
VIDEO_DEMO_MODEL=qwen3-coder
```

Then add the model to `ai.models` in `config/video-demo.php`, with its provider and, for cost estimates, its prices in US dollars per million tokens:

```php
'models' => [
    // ...the Claude models
    'gpt-6.1-sol' => ['label' => 'GPT-6.1 Sol', 'provider' => 'openai', 'reliable' => true, 'input' => 2.00, 'output' => 10.00, 'cache_read' => 0.10],
    'gemini-3.8-flash' => ['label' => 'Gemini 3.8 Flash', 'provider' => 'gemini', 'reliable' => false, 'input' => 0.75, 'output' => 3.75, 'cache_read' => 0.075],
    'qwen3-coder' => ['label' => 'Qwen3 Coder (local)', 'provider' => 'ollama', 'reliable' => false, 'input' => 0, 'output' => 0],
],
```

The planner reads code and calls tools many times per video, so weaker models write plans that fail more often and need more repairs. Mark a model `reliable` once it has made a few videos well. A model without prices still works, but shows its cost as unknown.
