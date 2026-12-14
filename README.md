# Robert Petillo Portfolio

An AI-native portfolio: visitors can ask the site about Robert's work, and it answers from his verified record.

- `index.html`: the whole site (no build step)
- `api/ask.js`: Vercel serverless function that calls Claude Haiku 5.5
- `api/_facts.js`: the only facts the ask box may use. Edit this file to change what it knows.
- `assets/`: photos and logos

## Setup on Vercel
Add one environment variable in the Vercel project: `ANTHROPIC_API_KEY`.
Without it, the ask box still works using built-in offline answers.
