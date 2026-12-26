# University 2030: you've graduated, but into which profession?

[![University 2030: a graduation cap on an empty office chair](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-universidade-2030/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

You want your years in college to turn into work, not just a diploma on the wall. Anyone starting in 2027 will graduate around 2030, and artificial intelligence is changing work faster than degree programs change. This free kit is for anyone choosing, attending or paying for college: it breaks a profession down into tasks, shows what clients can already solve on their own with AI, and helps you build a second path, with 90-day projects alongside your studies. All you need is a browser. The kit doesn't predict the future and doesn't tell anyone to drop out of college.

## 📖 User guide

Full guide: **https://linnoff88-dev.github.io/arckhe-universidade-2030/guia/en/** · Career X-ray: **https://linnoff88-dev.github.io/arckhe-universidade-2030/raio-x/?l=en** · Build it from scratch: **[PLAYBOOK.en.md](PLAYBOOK.en.md)**

## Ask your AI to do it with you

```
I want to take a look at my profession and build a second path alongside college or work. Ask one question at a time and use plain language.
1. Ask what my degree program or profession is, what year I'm in and how much free time I have per week.
2. List five tasks in this profession with me. For each one, ask: can the client already solve it on their own with AI? Do companies automate it? Do the law, physical presence or accountability require a person?
3. Show in a table what may slip out of my hands and what stays with people.
4. Propose a 90-day project to help a real person, split into 12 weeks, with one deliverable per week and a way for me to prove I learned it without the AI by my side.
5. Tell me what I can't do without a degree, a professional license or supervision.
Don't make up market data: if you quote a number, give the source and the date. A forecast is a forecast, not a fact. Don't tell me to drop out and don't promise a job or income.
If you can open links, the method is at https://github.com/linnoff88-dev/arckhe-universidade-2030
```

## How much it costs

The guide, the X-ray and the worksheets are free, with no sign-up and no usage fees. The X-ray runs in the browser, uses no AI and doesn't send what you type anywhere. To put together the 12-week plan, the free version of ChatGPT, Claude or Gemini is enough to get started.

## What's in the kit

This kit helps you find out what may change in your profession and build a second path alongside college. For that, you get:

| Piece | What it's for |
|---|---|
| [Career X-ray](https://linnoff88-dev.github.io/arckhe-universidade-2030/raio-x/?l=en) | 15 degree programs with five tasks each, or your own, with the results in four groups |
| 90-day project | one for each step with AI, with proof that you learned |
| Two calculations | person or robot, and how many professionals the market needs |
| Summary to paste into your AI | carries your answers over to build the plan |
| [12 questions for the college](fichas/en/PERGUNTAS.md) | to take on your campus visit, before enrolling |
| [Sources](fichas/en/FONTES.md) | every number, with its date and what it doesn't prove |
| [Playbook](PLAYBOOK.en.md) | how to build the X-ray from scratch |
| [11 automated tests](testes/) | check the calculations and the three languages |

---

## Technical setup

There's nothing to install to use it. To change the degree programs or publish your own version, you need Node 20 or newer, with no dependencies. Tested on Linux on December 26, 2026.

```bash
git clone https://github.com/linnoff88-dev/arckhe-universidade-2030
cd universidade-2030
node montar.mjs                      # combines dados/*.json into raio-x/textos.js
node --test testes/*.test.mjs        # 11 tests
```

Then open `raio-x/index.html` in your browser.

| File | What it is |
|---|---|
| `dados/pt.json` | the source: texts, 15 degree programs, 5 steps. `en.json` and `es.json` have the same shape |
| `montar.mjs` | generates `raio-x/textos.js`; stops with an error if one language differs |
| `raio-x/nucleo.js` | the rules: the four groups and the two calculations |
| `raio-x/index.html` | the page, with no server and no data sent |
| `guia/` | the guide, with `en/` and `es/` |

## The process, from start to finish

🧠 person · ⚙️ script · 🤖 AI

1. 🧠 Correct the tasks in `dados/pt.json` with someone from the field.
2. 🤖 Translate into `dados/en.json` and `dados/es.json`, without changing numbers or keys.
3. ⚙️ `node montar.mjs` and `node --test testes/*.test.mjs`.
4. 🧠 Open the X-ray in all three languages, on a computer and on a phone.
5. ⚙️ `git push`: GitHub Actions publishes the page.

## Goes well with

- [Professional 2030](https://linnoff88-dev.github.io/arckhe-universidade-2030/profissional-2030/en/): an open program, with a common core and four training tracks.
- [2028 Ladder](https://linnoff88-dev.github.io/arckhe-universidade-2030/guia/en/): the steps from AL1 to AL5.

[MIT](LICENSE) license. Made at [ARCKHÉ AI](https://arckhe).
