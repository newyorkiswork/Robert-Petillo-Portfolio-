# Robert Petillo Portfolio

An AI-native portfolio: visitors can ask the site about Robert's work, and it answers from his verified record.

- `public/index.html`: the whole site (no build step)
- `netlify/functions/ask.mjs`: Netlify function at /api/ask that calls Claude Haiku 5.5
- `lib/facts.mjs`: the only facts the ask box may use. Edit this file to change what it knows.
- `public/assets/`: photos and logos

## Setup on Netlify
Add one environment variable in the Netlify project: `ANTHROPIC_API_KEY`.
Without it, the ask box still works using built-in offline answers.
