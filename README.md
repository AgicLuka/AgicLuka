<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hello-dark.svg">
  <img src="assets/hello-light.svg" width="100%" alt="Hi, I'm Luka. An animated drawing of a small transformer that reads the words Hi, I'm and predicts Luka.">
</picture>
</p>

I'm a developer, and these are some of the personal projects I build in my own time, mostly to see how far I can push AI. Most of the others are private. Ribarica is a fishing guide that Claude and ChatGPT can look things up in. Transformer Lab runs GPT-2 in your browser and shows what happens inside.

## Ribarica: a whole product built with AI

<a href="https://ribarica.eu/en/"><img src="assets/ribarica.png" width="100%" alt="Ribarica home page"></a>

A Croatian and English guide to fish and fishing. I use AI for all of it: design, illustrations, writing, code and testing.
The code is private; the site is live at **[ribarica.eu](https://ribarica.eu/en/)**.

It was also a test of how far I could take technical SEO. Pages are pre-built as plain HTML, the Croatian and English versions point to each other, and structured data tells search engines whether they're reading about a fish, an article or a common question. There's also an `llms.txt` file that guides AI assistants.

Some of the questions I had in mind while building it:

- **What if the AI makes something up?** The assistant answers only from the site's own content and links to the pages it used.
- **What if the AI is down?** A second model is ready to step in. If that fails too, you still get the best matching pages.
- **What if people ask ChatGPT or Claude instead of visiting?** They can look things up on Ribarica directly, through its [MCP server](https://ribarica.eu/en/ai-asistenti).
- **What if a fishing rule is missing?** The site never treats that as permission to keep a fish.
- **What if the forecast data stops updating?** A monitor checks it every few minutes and emails me.
- **Who is it for?** Children and older people too, so it has plain language, large buttons, two languages, and light and dark themes.
- **What does it need to know about you?** Very little. There are no accounts, cookies or ad tracking.
- **What if I break something?** Automated tests run before every release.

`Cloudflare Workers` `Workers AI` `Durable Objects` `MCP` `JavaScript` `Python`

## Transformer Lab: a language model you can take apart

<a href="https://github.com/AgicLuka/transformer-lab"><img src="assets/transformer-lab-words.webp" width="100%" alt="Transformer Lab: GPT-2 small as a row of glass blocks, with threads of light from its word table to a map where words used alike stand close together"></a>

An interactive 3D lab that runs real transformers in the browser, from a hand-built model with 476 parameters to GPT-2 small.
The site is live at **[transformer-lab.pages.dev](https://transformer-lab.pages.dev)**. **[See the code](https://github.com/AgicLuka/transformer-lab)**

- **Inference engine written from scratch** in TypeScript and tested against PyTorch reference outputs.
- **Interpretability tools:** hide a word, switch off an attention head, patch activations or read the model's guess after each layer.
- **Honest numbers:** each result is labelled as computed, estimated, aggregated or illustrative.

`TypeScript` `React` `three.js` `Web Workers` `PyTorch`

---

## How I build

I work with AI coding agents. Written architecture docs, automated tests and CI keep the results in check.
