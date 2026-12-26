# Universidade 2030: formado, mas em qual profissão?

[![Universidade 2030: um capelo de formatura numa cadeira de escritório vazia](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-universidade-2030/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Você quer que os anos de faculdade virem trabalho, e não só um diploma na parede. Quem entra em 2027 se forma por volta de 2030, e a inteligência artificial muda o trabalho mais depressa do que o curso. Este kit gratuito serve para quem escolhe, faz ou paga uma faculdade: ele abre a profissão em tarefas, mostra o que o cliente já resolve sozinho com IA e ajuda a montar um segundo caminho, com projetos de 90 dias junto com o curso. Você só precisa de um navegador. O kit não prevê o futuro e não manda ninguém largar a faculdade.

## 📖 Guia de uso

Guia completo: **https://linnoff88-dev.github.io/arckhe-universidade-2030/guia/** · Raio-X da Profissão: **https://linnoff88-dev.github.io/arckhe-universidade-2030/raio-x/** · Construir do zero: **[PLAYBOOK.md](PLAYBOOK.md)**

## Peça para a sua IA fazer com você

```
Quero olhar a minha profissão e montar um segundo caminho junto com a faculdade ou o trabalho. Faça uma pergunta por vez e use linguagem simples.
1. Pergunte qual é o meu curso ou a minha profissão, em que ano estou e quanto tempo livre tenho por semana.
2. Liste comigo cinco tarefas dessa profissão. Para cada uma, pergunte: o cliente já resolve sozinho com IA? A empresa automatiza? A lei, a presença ou a responsabilidade exigem uma pessoa?
3. Mostre numa tabela o que pode sair das minhas mãos e o que continua com gente.
4. Proponha um projeto de 90 dias para ajudar uma pessoa real, dividido em 12 semanas, com uma entrega por semana e como eu provo que aprendi sem a IA do lado.
5. Diga o que eu não posso fazer sem diploma, registro ou supervisão.
Não invente dados do mercado: se citar número, diga a fonte e a data. Previsão é previsão, não fato. Não me mande largar o curso nem prometa emprego ou renda.
Se você conseguir abrir links, o método está em https://github.com/linnoff88-dev/arckhe-universidade-2030
```

## Quanto custa

O guia, o raio-x e as fichas são grátis, sem cadastro e sem cobrança por uso. O raio-x roda no navegador, não usa IA e não envia o que você escreve. Para montar o plano de 12 semanas, a versão grátis do ChatGPT, do Claude ou do Gemini serve para começar.

## O que vem no kit

Este kit serve para você descobrir o que pode mudar na sua profissão e montar um segundo caminho junto com a faculdade. Para isso, você recebe:

| Peça | Para que serve |
|---|---|
| [Raio-X da Profissão](https://linnoff88-dev.github.io/arckhe-universidade-2030/raio-x/) | 15 cursos com cinco tarefas cada, ou o seu, e o resultado em quatro grupos |
| Projeto de 90 dias | um para cada degrau com a IA, com a prova de que você aprendeu |
| Duas contas | pessoa ou robô, e quantos profissionais o mercado precisa |
| Resumo para colar na IA | leva as suas respostas para montar o plano |
| [12 perguntas para a faculdade](fichas/PERGUNTAS.md) | para levar à visita, antes da matrícula |
| [Fontes](fichas/FONTES.md) | cada número, com a data e o que ele não prova |
| [Playbook](PLAYBOOK.md) | como construir o raio-x do zero |
| [11 testes automáticos](testes/) | conferem as contas e os três idiomas |

---

## Instalação técnica

Não há o que instalar para usar. Para mudar os cursos ou publicar a sua versão, você precisa do Node 20 ou mais novo, sem dependências. Testado em Linux em 26/12/2026.

```bash
git clone https://github.com/linnoff88-dev/arckhe-universidade-2030
cd universidade-2030
node montar.mjs                      # junta dados/*.json em raio-x/textos.js
node --test testes/*.test.mjs        # 11 testes
```

Depois, abra `raio-x/index.html` no navegador.

| Arquivo | O que é |
|---|---|
| `dados/pt.json` | a fonte: textos, 15 cursos, 5 degraus. `en.json` e `es.json` têm a mesma forma |
| `montar.mjs` | gera `raio-x/textos.js`; para com erro se um idioma estiver diferente |
| `raio-x/nucleo.js` | as regras: os quatro grupos e as duas contas |
| `raio-x/index.html` | a página, sem servidor e sem envio de dados |
| `guia/` | o guia, com `en/` e `es/` |

## O processo, do início ao fim

🧠 pessoa · ⚙️ script · 🤖 IA

1. 🧠 Corrigir as tarefas em `dados/pt.json` com alguém da área.
2. 🤖 Traduzir para `dados/en.json` e `dados/es.json`, sem mudar números nem chaves.
3. ⚙️ `node montar.mjs` e `node --test testes/*.test.mjs`.
4. 🧠 Abrir o raio-x nos três idiomas, no computador e no celular.
5. ⚙️ `git push`: o GitHub Actions publica a página.

## Combina com

- [Profissional 2030](https://linnoff88-dev.github.io/arckhe-universidade-2030/profissional-2030/): programa aberto, com base comum e quatro formações.
- [Escada 2028](https://linnoff88-dev.github.io/arckhe-universidade-2030/guia/): os degraus de AL1 a AL5.

Licença [MIT](LICENSE). Feito no [ARCKHÉ AI](https://github.com/linnoff88-dev/arckhe-universidade-2030).
