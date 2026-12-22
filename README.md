# Hi, I'm Luka

I'm a developer, and these are some of the personal projects I build in my own time, mostly to see how far I can push AI. Most of the others are private. Ribarica is a fishing guide that Claude and ChatGPT can look things up in. Transformer Lab runs GPT-2 in your browser and shows what happens inside.

---

## Ribarica: a whole product built with AI

[![Ribarica home page](assets/ribarica.png)](https://ribarica.eu/en/)

A Croatian and English guide to fish and fishing. I use AI for all of it: design, illustrations, writing, code and testing.
The code is private; the site is live at **[ribarica.eu](https://ribarica.eu/en/)**.

| Area | What to look at |
| --- | --- |
| **AI features** | An [assistant](https://ribarica.eu/en/) that answers from the site's own content, and a public [MCP server](https://ribarica.eu/en/ai-asistenti) that lets Claude and ChatGPT look up forecasts, fish and catch rules |
| **Content** | 145 fish profiles and 55 articles, each in two languages |
| **SEO** | 566 pages in the sitemap, with language links, structured data and an `llms.txt` file for AI assistants |
| **Performance** | Lighthouse: 98 on desktop, 88 on mobile |
| **Accessibility and SEO checks** | Lighthouse: 100 for both |
| **Design** | A custom visual style with painted scenes, fish illustrations, and light and dark themes |

<sub>Lighthouse scores are for the English home page, measured in December 2026.</sub>

`Cloudflare Workers` `Workers AI` `Durable Objects` `MCP` `JavaScript` `Python`

## Transformer Lab: a language model you can take apart

[![Transformer Lab, showing a 476-parameter transformer as a 3D technical drawing](assets/transformer-lab.png)](https://github.com/AgicLuka/transformer-lab)

An interactive 3D lab that runs real transformers in the browser, from a hand-built model with 476 parameters to GPT-2 small.
**[See the code](https://github.com/AgicLuka/transformer-lab)**

- **Inference engine written from scratch** in TypeScript and tested against PyTorch reference outputs.
- **Interpretability tools:** hide a word, switch off an attention head, patch activations or read the model's guess after each layer.
- **Honest numbers:** each result is labelled as computed, estimated, aggregated or illustrative.

`TypeScript` `React` `three.js` `Web Workers` `PyTorch`

---

## How I build

I work with AI coding agents. Written architecture docs, automated tests and CI keep the results in check.
