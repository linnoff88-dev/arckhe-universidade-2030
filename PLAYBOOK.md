# Playbook: da pasta vazia ao Raio-X da Profissão

Para quem quer construir a própria versão, por exemplo para uma escola, um cursinho ou outra área. Quem só quer usar abre o [raio-x](https://linnoff88-dev.github.io/arckhe-universidade-2030/raio-x/).

## O desenho

```mermaid
flowchart LR
  D[dados/pt.json] -->|montar.mjs| T[raio-x/textos.js]
  E[en.json e es.json] --> T
  T --> P[raio-x/index.html]
  N[nucleo.js: as regras] --> P
  N --> X[testes]
  D --> X
  P -->|resumo copiado| I[A IA da pessoa]
```

As regras ficam separadas da página. Por isso dá para testar a conta sem abrir o navegador.

## A pasta

```
universidade-2030/
  dados/        pt.json (a fonte), en.json, es.json
  raio-x/       index.html, nucleo.js, textos.js (gerado)
  montar.mjs    junta os três idiomas e confere se têm a mesma forma
  testes/       nucleo.test.mjs
  fichas/       PERGUNTAS.md e FONTES.md, com en/ e es/
  guia/         a página do guia, com en/ e es/
```

## Etapa 1: a regra

```
Crie nucleo.js, sem dependências, que funcione no navegador e no Node. Cada tarefa tem três respostas: o cliente resolve sozinho com IA; a empresa automatiza; e uma trava (nada, lei, corpo, confiança). Sem trava, a tarefa vai para o cliente, depois para a empresa. Com trava e com IA, a IA faz e uma pessoa responde. Sem IA, continua com gente. Conte quantas tarefas podem sair das mãos da pessoa. Entrada inválida não vira resultado.
```

Pronto quando: `node --test testes/*.test.mjs` passa para os quatro grupos e para tarefa sem nome.

## Etapa 2: as duas contas

```
Acrescente a conta da pessoa ou robô (custo por hora que rende e a porcentagem em que os dois empatam) e a conta de quantos profissionais o mercado precisa (hoje × procura ÷ produtividade). Não coloque preço de mercado: os valores são da pessoa.
```

Pronto quando: R$ 5.000 por 176 horas dá R$ 28,41 e R$ 2.500 por 480 horas dá R$ 5,21.

## Etapa 3: os cursos

```
Escreva dados/pt.json com os cursos, cinco tarefas cada, e as três respostas de partida. Marque "lei" só no que a lei reserva ao profissional no seu país e confira no conselho. Diga na página que é um ponto de partida, não uma medição.
```

Pronto quando: alguém da área lê a lista e corrige no máximo uma tarefa.

## Etapa 4: a página

```
Crie raio-x/index.html em três idiomas, sem enviar nada para a internet. A pessoa escolhe o curso, muda as tarefas, vê o resultado na hora, escolhe o degrau com a IA e recebe um projeto de 90 dias. No fim, um botão copia o resumo para colar na IA dela. Teste em 320, 390 e 1366 pixels e pelo teclado.
```

Pronto quando: trocar de idioma não apaga a tarefa que a pessoa escreveu.

## Etapa 5: publicar

O arquivo `.github/workflows/pages.yml` publica a pasta inteira no GitHub Pages a cada `git push`.

## Quem faz o quê

| Passo | Quem |
|---|---|
| Corrigir as tarefas de cada curso | você, com alguém da área |
| Traduzir `pt.json` | a sua IA, sem mudar números nem chaves |
| Conferir os idiomas e as contas | `montar.mjs` e os testes |
| Decidir o que fazer com o resultado | quem respondeu |
