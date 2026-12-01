---
name: unbloat
description: >
  Corre los tres skills de calidad de suite101 en orden: ponytail (el cambio
  más chico que resuelve todo), deslop (quitar del diff el código de relleno)
  y thermo-nuclear-code-quality-review (revisión estricta de estructura). Úsalo
  cuando Mike diga «UNBLOAT», «unbloat», «desinfla» o pida los tres juntos,
  sobre el diff de la rama o sobre el repositorio, carpeta o archivo que nombre.
---

# UNBLOAT: ponytail + deslop + thermo-nuclear

Mike lo pidió el 1-dic-2026: «Necesito un skill de los 3 que cuando te diga
UNBLOAT signifique usar los 3». Es la misma regla que `OPERAR.md` §11 exige en
cada cambio, pero corrida a propósito y completa.

## Alcance

- Sin más datos: el diff de la rama contra `main`, con lo que no está en commit.
- Si Mike nombra un repositorio, carpeta o archivo: eso entero. En un
  repositorio entero, empieza por lo que más pesa (archivos más grandes,
  dependencias, código sin quien lo llame) y avanza por partes que se puedan
  medir y fusionar solas.

## Pasos, en este orden

1. **ponytail** (nivel full, `.claude/skills/ponytail/SKILL.md`). Lee el código
   y lista qué sobra: código muerto, abstracciones que nadie pidió,
   dependencias que se pueden quitar, duplicados de un helper que ya existe.
   Todo lo que escribas en los pasos siguientes va con sus reglas.
2. **deslop** (`.claude/skills/deslop/SKILL.md`) sobre el diff: comentarios de
   más, `try/catch` y validaciones raras en caminos de confianza, `any` y casts
   para callar al compilador, anidación que se arregla con retornos tempranos.
3. **thermo-nuclear** (`.claude/skills/thermo-nuclear-code-quality-review/SKILL.md`)
   sobre el resultado. Aplica tú los hallazgos que conservan el comportamiento
   y caben en el mismo trabajo. Lo grande (reestructurar varios archivos,
   cambiar una API, un esquema o un contrato entre repositorios) no se aplica
   solo: se le propone a Mike con botones, una cosa por vez (`OPERAR.md` §0).
4. **Medir** (`OPERAR.md` §7). Las mismas pruebas antes y después, y el mismo
   resultado. Lo que rompa una prueba se revierte; no se cambia la prueba para
   que pase.
5. **Entregar** como cualquier cambio (`OPERAR.md` §5): rama, commit en español
   con qué, por qué y cómo se probó, PR, merge, muro y post en `wall101`.

## Lo que no hace

- No cambia comportamiento, salvo un error claro, y lo dice.
- No toca secretos, nombres de infraestructura viva ni datos de producción
  (`OPERAR.md` §8).
- No parte por sistema los archivos que ya pasan de 1,000 líneas: la regla es
  no hacerlos crecer sin razón. Partir uno grande es una propuesta para Mike.

## Qué se le reporta a Mike

En español y con números: líneas antes y después, qué se quitó, qué pruebas
corrieron y con qué resultado, y qué quedó como propuesta. Al final, una o dos
líneas con lo que no se revisó y el riesgo que deba saber.
