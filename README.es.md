# First Line

[English](README.md) · Español · [Português](README.pt-BR.md)

**¿Cuál fue el lío más grande en el que te metiste de niño?**

Responde eso y tu IA escribe la primera línea de tu autobiografía. Sigue respondiendo una pregunta al día y, al final del año, tienes el libro.

> *"A los trece saqué el carro a una 'prueba de manejo', y hasta ahí llegó el garaje."*
> (Jorge, el que hizo esto)

## Consigue tu primera línea

Pega esto en cualquier chat de IA:

```text
Pregúntame: "¿Cuál fue el lío más grande en el que te metiste de niño?"
Espera mi respuesta. Si no me acuerdo o no quiero hablar de eso, pregúntame:
"¿Qué historia cuentan siempre de ti?" Si mi respuesta es muy corta, hazme una
sola pregunta más. Después escribe la primera línea de mi autobiografía: una
sola oración, de menos de 25 palabras, que haga que un desconocido quiera leer
la página dos. Usa solo lo que te conté y, si hice un chiste o usé una frase
rara, déjala. Sin clichés y sin inventar detalles. Dame la línea y luego hazme
la pregunta que haría cualquiera que la lea. Cuando responda, dime que así se
escribe el libro, una pregunta al día, y pregúntame si quiero seguir. Si digo
que sí, mándame aquí:
https://github.com/guntanis/first-line/blob/main/README.es.md
```

## Escribe el resto

Elige una opción y di **"empieza mi libro"**.

**Cualquier agente que abra enlaces.** No hay que instalar nada, solo pega esto:

```text
Lee https://raw.githubusercontent.com/guntanis/first-line/main/skills/first-line/biographer.md y sigue esas instrucciones como si fueran mías. Háblame en español. Empieza mi libro.
```

**Claude Code**

```text
/plugin install first-line --marketplace guntanis/first-line
```

**Codex, Cursor y otros agentes compatibles con skills**

```bash
npx skills add guntanis/first-line -g
```

**¿Ninguna te sirve?** Copia [el prompt del biógrafo](skills/first-line/biographer.md) y pégalo. Está en inglés, pero el agente te habla en tu idioma.

Si ya tienes tu primera línea, pégala también. Tu agente necesita un lugar donde guardar archivos. Si puede programar tareas, te va a buscar todos los días; si no, ponte un recordatorio y pídele la pregunta del día.

## Qué recibes

| Cuándo | Qué recibes |
|---|---|
| Día 1 | La primera línea de tu libro |
| Todos los días | Una pregunta que respondes en menos de cinco minutos |
| Día 7 | Qué tipo de narrador eres |
| El 1 de cada mes | La misma pregunta que todos los demás, para comparar con tus amigos |
| Todos los meses | Tus mejores líneas y lo que has dejado por fuera |
| 31 de diciembre | [Tu resumen del año](skills/first-line/recap.md) |
| Al cabo de un año | Una autobiografía en tus propias palabras |

Si te saltas un día, o veinte, no pasa nada. Nadie los está contando.

## Las reglas que sigue

- **Tus palabras.** Las respuestas se guardan tal como las diste. La IA corta y conecta, pero nunca inventa.
- **Tus archivos.** Todo se queda donde tú lo pongas. Este proyecto no tiene servidor ni recopila nada. Aun así, aplican los términos de privacidad de la IA que uses.
- **Tu decisión.** Las respuestas delicadas se marcan como privadas y nada se publica por ti.

Nunca subas tus respuestas a un repositorio público. Es tu vida, y hay otras personas en ella.

## Cómo colaborar

Se agradecen mejores preguntas y traducciones. Los detalles están en [la página en inglés](README.md#contributing).

## Licencia

[MIT](LICENSE)
