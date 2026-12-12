# TokenScope

AI APIs charge by tokens, but most people don't know what a token is or what
their text will cost until the bill arrives.

**TokenScope** lets you paste any text and instantly see:

- the exact GPT token count (o200k_base tokenizer, running in your browser)
- estimated token counts and input cost across popular AI models
  (GPT-5, GPT-4o, Claude, Gemini, DeepSeek, and open models on
  Nebius Token Factory)
- a color-coded view of how the tokenizer splits your text into tokens
- what percentage of each model's context window your text would fill

No signup, no backend — your text never leaves the page.

## Run it

Open `index.html` in any modern browser, or serve the folder:

```bash
npx serve .
```

## Notes

- GPT counts are exact; other models are estimates scaled from the GPT
  count because their tokenizers are not public.
- Prices are per 1M input tokens, estimated as of Dec 2026. Always check
  the provider for current pricing.

Built for [Merry Shipmas](https://app.merryshipmas.com) 🎄
(Open Build + Nebius + Shelled AI)
