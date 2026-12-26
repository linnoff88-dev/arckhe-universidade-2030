# Universidad 2030: graduado, pero ¿en qué profesión?

[![Universidad 2030: un birrete de graduación en una silla de oficina vacía](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-universidade-2030/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Quieres que los años de universidad se conviertan en trabajo, y no solo en un diploma en la pared. Quien ingresa en 2027 se gradúa alrededor de 2030, y la inteligencia artificial cambia el trabajo más rápido que la carrera. Este kit gratuito es para quien elige, cursa o paga una carrera universitaria: desglosa la profesión en tareas, muestra lo que el cliente ya resuelve por su cuenta con IA y ayuda a armar un segundo camino, con proyectos de 90 días en paralelo a la carrera. Solo necesitas un navegador. El kit no predice el futuro ni le dice a nadie que abandone la universidad.

## 📖 Guía de uso

Guía completa: **https://linnoff88-dev.github.io/arckhe-universidade-2030/guia/es/** · Radiografía de la Profesión: **https://linnoff88-dev.github.io/arckhe-universidade-2030/raio-x/?l=es** · Construir desde cero: **[PLAYBOOK.es.md](PLAYBOOK.es.md)**

## Pídele a tu IA que lo haga contigo

```
Quiero analizar mi profesión y armar un segundo camino en paralelo a la universidad o al trabajo. Haz una pregunta a la vez y usa un lenguaje sencillo.
1. Pregunta cuál es mi carrera o mi profesión, en qué año estoy y cuánto tiempo libre tengo por semana.
2. Haz conmigo una lista de cinco tareas de esa profesión. Para cada una, pregunta: ¿el cliente ya la resuelve por su cuenta con IA? ¿La empresa la automatiza? ¿La ley, la presencia o la responsabilidad exigen una persona?
3. Muestra en una tabla lo que puede salir de mis manos y lo que sigue en manos de personas.
4. Propón un proyecto de 90 días para ayudar a una persona real, dividido en 12 semanas, con una entrega por semana y la forma en que demuestro que aprendí sin la IA al lado.
5. Di qué no puedo hacer sin título, registro profesional o supervisión.
No inventes datos del mercado: si citas un número, di la fuente y la fecha. Una predicción es una predicción, no un hecho. No me digas que abandone la carrera ni prometas empleo o ingresos.
Si puedes abrir enlaces, el método está en https://github.com/linnoff88-dev/arckhe-universidade-2030
```

## Cuánto cuesta

La guía, la radiografía y las fichas son gratis, sin registro y sin cobro por uso. La radiografía funciona en el navegador, no usa IA y no envía lo que escribes. Para armar el plan de 12 semanas, la versión gratuita de ChatGPT, Claude o Gemini sirve para empezar.

## Qué incluye el kit

Este kit sirve para que descubras qué puede cambiar en tu profesión y armes un segundo camino en paralelo a la universidad. Para eso, recibes:

| Pieza | Para qué sirve |
|---|---|
| [Radiografía de la Profesión](https://linnoff88-dev.github.io/arckhe-universidade-2030/raio-x/?l=es) | 15 carreras con cinco tareas cada una, o la tuya, y el resultado en cuatro grupos |
| Proyecto de 90 días | uno para cada peldaño con la IA, con la prueba de que aprendiste |
| Dos cálculos | persona o robot, y cuántos profesionales necesita el mercado |
| Resumen para pegar en la IA | lleva tus respuestas para armar el plan |
| [12 preguntas para la universidad](fichas/es/PERGUNTAS.md) | para llevar a la visita, antes de la inscripción |
| [Fuentes](fichas/es/FONTES.md) | cada número, con la fecha y lo que no demuestra |
| [Playbook](PLAYBOOK.es.md) | cómo construir la radiografía desde cero |
| [11 pruebas automáticas](testes/) | verifican los cálculos y los tres idiomas |

---

## Instalación técnica

No hay nada que instalar para usarlo. Para cambiar las carreras o publicar tu versión, necesitas Node 20 o más reciente, sin dependencias. Probado en Linux el 26/12/2026.

```bash
git clone https://github.com/linnoff88-dev/arckhe-universidade-2030
cd universidade-2030
node montar.mjs                      # une dados/*.json en raio-x/textos.js
node --test testes/*.test.mjs        # 11 pruebas
```

Después, abre `raio-x/index.html` en el navegador.

| Archivo | Qué es |
|---|---|
| `dados/pt.json` | la fuente: textos, 15 carreras, 5 peldaños. `en.json` y `es.json` tienen la misma forma |
| `montar.mjs` | genera `raio-x/textos.js`; se detiene con un error si un idioma es diferente |
| `raio-x/nucleo.js` | las reglas: los cuatro grupos y los dos cálculos |
| `raio-x/index.html` | la página, sin servidor y sin envío de datos |
| `guia/` | la guía, con `en/` y `es/` |

## El proceso, de principio a fin

🧠 persona · ⚙️ script · 🤖 IA

1. 🧠 Corregir las tareas en `dados/pt.json` con alguien del área.
2. 🤖 Traducir a `dados/en.json` y `dados/es.json`, sin cambiar números ni claves.
3. ⚙️ `node montar.mjs` y `node --test testes/*.test.mjs`.
4. 🧠 Abrir la radiografía en los tres idiomas, en la computadora y en el celular.
5. ⚙️ `git push`: GitHub Actions publica la página.

## Combina con

- [Profesional 2030](https://linnoff88-dev.github.io/arckhe-universidade-2030/profissional-2030/es/): programa abierto, con una base común y cuatro formaciones.
- [Escalera 2028](https://linnoff88-dev.github.io/arckhe-universidade-2030/guia/es/): los peldaños de AL1 a AL5.

Licencia [MIT](LICENSE). Hecho en [ARCKHÉ AI](https://arckhe).
