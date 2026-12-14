# Robert Petillo Portfolio

An AI-native portfolio: visitors can ask the site about Robert's work, and it answers from his verified record.

- `public/index.html`: the whole site (no build step)
- `netlify/functions/ask.mjs`: Netlify function at /api/ask that calls Claude Haiku 5.5
- `lib/facts.mjs`: the only facts the ask box may use. Edit this file to change what it knows.
- `public/assets/`: photos and logos

## Setup on Netlify
The ask box uses Netlify AI Gateway, so no API key is needed. To bill your own Anthropic account instead, add `ANTHROPIC_API_KEY` in Netlify.
Without it, the ask box still works using built-in offline answers.
