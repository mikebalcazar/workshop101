# De dónde salen estos skills

Mike, 1-dic-2026: «Busca estos 2 skills y el plugin e implementa en todo
suite101: ponytail.dev, Thermo-Nuclear Code Quality Review, p stack > unbloat».
Los tres son MIT. Se copiaron sin cambios salvo lo que dice cada renglón.

| Skill | Viene de | Licencia | Cambio |
| --- | --- | --- | --- |
| `ponytail` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail/tree/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10/skills/ponytail), © 2026 DietrichGebert | MIT | ninguno |
| `thermo-nuclear-code-quality-review` | [cursor/plugins, thermos](https://github.com/cursor/plugins/tree/eb55343ae3a4756eb49fee9367d1e870992414b4/thermos/skills/thermo-nuclear-code-quality-review), © 2026 Cursor | MIT | se quitó `disable-model-invocation: true`, para que `OPERAR.md` §11 pueda exigirlo en cada cambio |
| `deslop` | [cursor/plugins, cursor-team-kit](https://github.com/cursor/plugins/tree/eb55343ae3a4756eb49fee9367d1e870992414b4/cursor-team-kit/skills/deslop), © 2026 Cursor, en la versión para Claude Code de [michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude/tree/main/plugins/pstack/skills/deslop), © 2026 Michael Denyer | MIT | ninguno |
| `unbloat` | escrito para suite101 | — | corre los tres en orden |

«p stack > unbloat»: pstack no tiene un skill con ese nombre. El que quita lo
que sobra del código en esa familia es `deslop`; `unslop` limpia la redacción,
no el código, y no se trajo.

Texto de la licencia MIT, que aplica a los tres de arriba:

> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.
