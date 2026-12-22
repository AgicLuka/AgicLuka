<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Hi, I'm Luka. An animated drawing of a small transformer that reads the words Hi, I'm and predicts Luka.">
</picture>
</p>

I'm a developer who likes doing the whole thing: how it looks, how it feels to use, and everything running behind it. These are some of the personal projects I build in my own time, mostly to see how far I can push AI. Most of the others are private.

I draw both the same way. The front view is what you see. The back view is what makes it work.

<p>
<a href="https://ribarica.eu/en/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sheet-ribarica-dark.svg">
  <img src="assets/sheet-ribarica-light.svg" width="100%" alt="Ribarica, front and back. Front: the home page, with search first, a river or sea switch and today's best fish. Back: pages, an AI assistant and an MCP server share fish data and a live forecast, watched by a monitor.">
</picture></a>
</p>

A Croatian and English guide to fish and fishing. I use AI for all of it: design, illustrations, writing, code and testing. **[Visit ribarica.eu](https://ribarica.eu/en/)** (the code is private)

**Questions about the design**

- **Who is it for?** Children and older people too, so it has plain language, large buttons, and light and dark themes.
- **River or sea?** One switch changes the fish, the colours and the painted scenes.
- **What if a fishing rule is missing?** The site never treats that as permission to keep a fish.

**Questions about the engineering**

- **What if the AI makes something up?** The assistant answers only from the site's own content and links to the pages it used.
- **What if the AI is down?** A second model steps in. If that fails too, you still get the best matching pages.
- **What if people ask ChatGPT or Claude instead?** They can look things up on Ribarica directly, through its [MCP server](https://ribarica.eu/en/ai-asistenti).
- **How far can I take technical SEO?** Pre-built pages, linked language versions, structured data, and an `llms.txt` file for AI assistants.
- **What if the forecast stops updating?** A monitor checks it every few minutes and emails me.

<p>
<a href="https://github.com/AgicLuka/transformer-lab"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sheet-transformer-lab-dark.svg">
  <img src="assets/sheet-transformer-lab-light.svg" width="100%" alt="Transformer Lab, front and back. Front: a 3D transformer you can touch and explore. Back: your words go through a tokenizer and an engine written from scratch and compared with PyTorch, and every step feeds the 3D machine, numbers and experiments.">
</picture></a>
</p>

An interactive 3D lab that runs real language models, from a tiny one built by hand to GPT-2 small. **[See the code](https://github.com/AgicLuka/transformer-lab)**

**Questions about the design**

- **Can someone follow it without the maths?** The tour uses plain words first and brings in the symbols later.
- **What makes you want to keep playing?** Hide a word and the model's guess changes in front of you.
- **Where did that number come from?** In the tour, click it and see the calculation behind it.

**Questions about the engineering**

- **Is the maths right?** The engine is written from scratch and tested against PyTorch's results.
- **Will it freeze the page?** GPT-2 runs in the background, separate from the interface.
- **Does it need a server?** Not to run the model. That happens in your browser.
- **Can you trust what it shows?** Each result says whether it was computed, estimated or only illustrated.
- **Can the engine stand on its own?** Yes. It knows nothing about the interface, so it can be tested without one.

---

I build with AI coding agents. Written architecture docs, automated tests and CI keep the results in check.
