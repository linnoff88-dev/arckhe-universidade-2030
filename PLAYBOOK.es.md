# Playbook: de la carpeta vacía a la Radiografía de la Profesión

Para quien quiere construir su propia versión, por ejemplo para una escuela, un curso preuniversitario u otra área. Quien solo quiere usarla abre la [radiografía](https://linnoff88-dev.github.io/arckhe-universidade-2030/raio-x/?l=es).

## El diseño

```mermaid
flowchart LR
  D[dados/pt.json] -->|montar.mjs| T[raio-x/textos.js]
  E[en.json y es.json] --> T
  T --> P[raio-x/index.html]
  N[nucleo.js: las reglas] --> P
  N --> X[pruebas]
  D --> X
  P -->|resumen copiado| I[La IA de la persona]
```

Las reglas están separadas de la página. Por eso se puede probar el cálculo sin abrir el navegador.

## La carpeta

```
universidade-2030/
  dados/        pt.json (la fuente), en.json, es.json
  raio-x/       index.html, nucleo.js, textos.js (generado)
  montar.mjs    une los tres idiomas y verifica que tengan la misma forma
  testes/       nucleo.test.mjs
  fichas/       PERGUNTAS.md y FONTES.md, con en/ y es/
  guia/         la página de la guía, con en/ y es/
```

## Etapa 1: la regla

```
Crea nucleo.js, sin dependencias, que funcione en el navegador y en Node. Cada tarea tiene tres respuestas: el cliente la resuelve solo con IA; la empresa la automatiza; y una traba (nada, ley, cuerpo, confianza). Sin traba, la tarea pasa al cliente, después a la empresa. Con traba y con IA, la IA la hace y una persona responde. Sin IA, sigue en manos de la gente. Cuenta cuántas tareas pueden salir de las manos de la persona. Una entrada no válida no se convierte en resultado.
```

Listo cuando: `node --test testes/*.test.mjs` pasa para los cuatro grupos y para una tarea sin nombre.

## Etapa 2: los dos cálculos

```
Agrega el cálculo de persona o robot (costo por hora útil y el porcentaje en el que ambos empatan) y el cálculo de cuántos profesionales necesita el mercado (hoy × demanda ÷ productividad). No pongas precios de mercado: los valores son los de la persona.
```

Listo cuando: R$ 5.000 por 176 horas da R$ 28,41 y R$ 2.500 por 480 horas da R$ 5,21.

## Etapa 3: las carreras

```
Escribe dados/pt.json con las carreras, cinco tareas cada una, y las tres respuestas iniciales. Marca "lei" solo en lo que la ley reserva al profesional en tu país y verifícalo en el colegio profesional. Di en la página que es un punto de partida, no una medición.
```

Listo cuando: alguien del área lee la lista y corrige como máximo una tarea.

## Etapa 4: la página

```
Crea raio-x/index.html en tres idiomas, sin enviar nada a internet. La persona elige la carrera, cambia las tareas, ve el resultado al instante, elige el peldaño con la IA y recibe un proyecto de 90 días. Al final, un botón copia el resumen para pegarlo en su IA. Prueba en 320, 390 y 1366 píxeles y con el teclado.
```

Listo cuando: cambiar de idioma no borra la tarea que la persona escribió.

## Etapa 5: publicar

El archivo `.github/workflows/pages.yml` publica la carpeta entera en GitHub Pages con cada `git push`.

## Quién hace qué

| Paso | Quién |
|---|---|
| Corregir las tareas de cada carrera | tú, con alguien del área |
| Traducir `pt.json` | tu IA, sin cambiar números ni claves |
| Verificar los idiomas y los cálculos | `montar.mjs` y las pruebas |
| Decidir qué hacer con el resultado | quien respondió |
