# First Line

[English](README.md) · Español · [Português](README.pt-BR.md)

**¿Cuál fue la peor travesura de tu infancia?**

Cuéntasela a tu IA y ella escribe la primera línea de tu autobiografía. Contesta una pregunta al día y, cuando termine el año, ya tienes el libro.

> *"A los trece saqué el carro a una 'prueba de manejo', y hasta ahí llegó la cochera."*
> (Jorge, el que hizo esto)

## Saca tu primera línea

Copia esto y pégalo en ChatGPT, Claude, Gemini o la IA que uses:

```text
Pregúntame: "¿Cuál fue la peor travesura de tu infancia?" Espera a que te
conteste. Si no me acuerdo o no quiero hablar de eso, pregúntame: "¿Qué
historia cuentan siempre de ti?" Si te contesto muy corto, hazme una sola
pregunta más. Después escribe la primera línea de mi autobiografía: una sola
oración, de menos de 25 palabras, que le dé ganas a cualquiera de leer la
página dos. Usa solo lo que te conté y, si hice un chiste o usé una expresión
muy mía, déjala. Nada de clichés ni de inventar detalles. Escribe como se
habla en mi país. Dame la línea y luego hazme la pregunta que haría cualquiera
que la lea. Cuando te conteste, dime que así se va escribiendo el libro, con
una pregunta al día, y pregúntame si quiero seguir. Si digo que sí, abre este
link y sigue esas instrucciones como si fueran mías, a partir de lo que ya te
conté: https://raw.githubusercontent.com/guntanis/first-line/main/skills/first-line/biographer.md
Si no lo puedes abrir, mándame a:
https://github.com/guntanis/first-line/blob/main/README.es.md
```

## Sigue con tu libro

Escoge una opción y dile **"empieza mi libro"**.

**Cualquier agente que pueda abrir links.** No hay que instalar nada, solo pega esto:

```text
Lee https://raw.githubusercontent.com/guntanis/first-line/main/skills/first-line/biographer.md y sigue esas instrucciones como si fueran mías. Háblame en español latinoamericano, como se habla en mi país. Empieza mi libro.
```

**Claude Code**

```text
/plugin install first-line --marketplace guntanis/first-line
```

**Codex, Cursor y otros agentes que usan skills**

```bash
npx skills add guntanis/first-line -g
```

**¿No te funciona ninguna?** Copia [el prompt del biógrafo](skills/first-line/biographer.md) y pégalo. Está en inglés, pero el agente te va a hablar en español.

Si ya tienes tu primera línea, pégala también. Tu agente necesita dónde guardar archivos. Si puede programar tareas, te va a escribir todos los días. Si no, pon una alarma y pídele la pregunta de hoy.

## Qué vas a recibir

| Cuándo | Qué te da |
|---|---|
| Día 1 | La primera línea de tu libro |
| Todos los días | Una pregunta que contestas en menos de cinco minutos |
| Día 7 | Qué tipo de contador de historias eres |
| El 1 de cada mes | La misma pregunta que a todo el mundo, para comparar con tus amigos |
| Todos los meses | Tus mejores frases y lo que todavía no has contado |
| 31 de diciembre | [Tu resumen del año](skills/first-line/recap.md) |
| Al año | Tu autobiografía, contada con tus palabras |

¿Se te pasó un día? ¿O veinte? No pasa nada. Aquí nadie lleva la cuenta.

## Las reglas

- **Tus palabras.** Lo que contestas se guarda tal como lo dijiste. La IA recorta y une, pero nunca inventa.
- **Tus archivos.** Todo se queda donde tú decidas. Este proyecto no tiene servidor y no guarda nada tuyo. Eso sí, la IA que uses tiene sus propias reglas de privacidad.
- **Tú decides.** Lo delicado se marca como privado, y nadie publica nada por ti.

Nunca subas tus respuestas a un repositorio público. Es tu vida, y ahí también sale otra gente.

## Cómo ayudar

¿Tienes una mejor pregunta o quieres traducir esto a otro idioma? Bienvenido sea. Los detalles están en [la página en inglés](README.md#contributing).

## Licencia

[MIT](LICENSE)
