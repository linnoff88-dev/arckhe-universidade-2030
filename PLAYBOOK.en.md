# Playbook: from an empty folder to the Career X-ray

For anyone who wants to build their own version, for example for a school, a college prep course or another field. If you only want to use it, open the [Career X-ray](https://linnoff88-dev.github.io/arckhe-universidade-2030/raio-x/?l=en).

## The design

```mermaid
flowchart LR
  D[dados/pt.json] -->|montar.mjs| T[raio-x/textos.js]
  E[en.json and es.json] --> T
  T --> P[raio-x/index.html]
  N[nucleo.js: the rules] --> P
  N --> X[tests]
  D --> X
  P -->|copied summary| I[The person's AI]
```

The rules are kept separate from the page. That way you can test the math without opening the browser.

## The folder

```
universidade-2030/
  dados/        pt.json (the source), en.json, es.json
  raio-x/       index.html, nucleo.js, textos.js (generated)
  montar.mjs    merges the three languages and checks that they have the same shape
  testes/       nucleo.test.mjs
  fichas/       PERGUNTAS.md and FONTES.md, with en/ and es/
  guia/         the guide page, with en/ and es/
```

## Step 1: the rule

```
Create nucleo.js, with no dependencies, that works in the browser and in Node. Each task has three answers: the client solves it alone with AI; the company automates it; and a barrier (none, law, body, trust). With no barrier, the task goes to the client, then to the company. With a barrier and with AI, the AI does it and a person is accountable for it. Without AI, it stays with people. Count how many tasks can leave the person's hands. Invalid input does not become a result.
```

Done when: `node --test testes/*.test.mjs` passes for the four groups and for a task with no name.

## Step 2: the two calculations

```
Add the person-or-robot calculation (cost per productive hour and the percentage at which the two break even) and the calculation of how many professionals the market needs (today × demand ÷ productivity). Do not include market prices: the values are the person's own.
```

Done when: R$ 5,000 for 176 hours gives R$ 28.41 and R$ 2,500 for 480 hours gives R$ 5.21.

## Step 3: the degree programs

```
Write dados/pt.json with the degree programs, five tasks each, and the three starting answers. Mark "lei" (law) only on what the law reserves for the professional in your country, and check it with the professional board. Say on the page that it is a starting point, not a measurement.
```

Done when: someone in the field reads the list and corrects at most one task.

## Step 4: the page

```
Create raio-x/index.html in three languages, without sending anything to the internet. The person picks the degree program, changes the tasks, sees the result right away, chooses their step with AI and gets a 90-day project. At the end, a button copies the summary to paste into their AI. Test at 320, 390 and 1366 pixels and with the keyboard.
```

Done when: switching languages does not erase the task the person wrote.

## Step 5: publishing

The file `.github/workflows/pages.yml` publishes the whole folder to GitHub Pages on every `git push`.

## Who does what

| Task | Who |
|---|---|
| Correct the tasks for each degree program | you, with someone in the field |
| Translate `pt.json` | your AI, without changing numbers or keys |
| Check the languages and the calculations | `montar.mjs` and the tests |
| Decide what to do with the result | whoever answered |
