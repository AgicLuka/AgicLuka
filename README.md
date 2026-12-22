# Hi, I'm Luka

I build software powered by AI, with whatever stack fits the job. I made Ribarica, a fishing guide that Claude and ChatGPT can look things up in, and Transformer Lab, which runs GPT-2 in your browser and shows what happens inside.

📍 Osijek, Croatia, working remotely · [LinkedIn](https://www.linkedin.com/in/luka-agic-508703252/) · [Email](mailto:agic.luke@gmail.com)

---

## Ribarica: a live product that AI assistants can use

[![Ribarica home page](assets/ribarica.png)](https://ribarica.eu/en/)

A Croatian and English fishing guide with species profiles, fishing rules, exam practice and river forecasts.
The code is private; the product is live at **[ribarica.eu](https://ribarica.eu/en/)**.

- **Public MCP server.** Assistants such as Claude and ChatGPT can call five read-only tools for forecasts, best fishing times, fish profiles, catch rules and locations. Connect it at `https://ribarica.eu/mcp` ([setup guide](https://ribarica.eu/en/ai-asistenti)).
- **Grounded AI assistant.** Retrieval runs in the browser. The server checks the retrieved passages against its own copy of the knowledge base, then streams an answer based on them.
- **Built for real costs and failures.** There are daily AI limits per visitor and for the whole site. When the AI is unavailable, users still get search results.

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

## How I work

I build with AI coding agents. Written architecture docs, automated tests and CI keep the results in check.

**I've built with:** TypeScript, JavaScript, Python, React, Astro, three.js, Cloudflare, C#/.NET, PHP and SQL
