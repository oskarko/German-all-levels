# Alemán de cero a C2 (German-all-levels)

Curso de alemán de A1 a C2 para un adulto hispanohablante de España que empieza de cero. Está hecho de **mapas mentales en PDF**, uno por tema. Cada mapa explica el tema «para tontos», con pronunciación figurada, trucos, humor, ejercicios y solucionario. En el mismo repo van la **gramática** (mapas `grammar`, «Así funciona») y la **fonética** (mapas `sound`, «Así suena»).

Toma como modelo la colección inglesa `English-all-levels` del mismo autor y usa el mismo motor JSON → PDF, adaptado al alemán.

> **Estado a 2026-12-09:** **82 de 103 mapas** escritos; 74 PDFs generados.
> - Revisados: A1 y A2.
> - Revisión en curso: B1.
> - A medias: B2 y C1.
> - Sin empezar: C2.
>
> El trabajo se paró a petición del usuario. Este README sirve para que otra persona o IA lo termine. Lee primero la sección **«Cómo terminarlo»**.

---

## 1. Qué hay en el repo

```
CURRICULUM.md          Temario completo: 103 mapas con ID, kind, slug, título y alcance (qué entra y qué no)
SCHEMA.md              Formato JSON, reglas de la pronunciación figurada (say), IPA, marcado, colores de género, estilo
content/<NIVEL>/       Un JSON por mapa: content/A1/A1-06-ch-ich-ach.json
pdf/<NIVEL>/           PDFs generados (A4 apaisado), uno por mapa
output/png/            PNG por página (solo con --png; sirve para comprobar el resultado a ojo)
output/html/           HTML intermedio
tools/build.mjs        JSON → PDF (puppeteer-core + Chrome del sistema)
tools/validate.mjs     Validador: estructura, claves, reglas de figurada, solucionario
tools/engine.js/.css   Motor de maquetación (mapa, explicación, ejercicios, repaso, solucionario)
tools/levels.json      Definición de niveles
fonts/, emoji/         Fuentes (OFL) y emojis SVG embebidos
docs/agents/           Briefs de los agentes redactor y revisor, y las notas pendientes para el revisor
LICENSE                MIT (código) · LICENSE-CONTENT.txt CC BY 4.0 (contenido)
```

### Estructura de cada PDF
1. **Mapa mental**, en 1 página: óvalo central, 6 cajas, «Error común», QR de audio y mini ejercicio.
2. **Explicación**: 12-18 bloques bilingües 🇪🇸/🇩🇪 a dos columnas. Incluye tablas, ejemplos, trucos y anclas españolas en los sound.
3. **Ejercicios**: 13-16 ejercicios de al menos 8 tipos, con 100 ítems o más.
4. **Repaso**: lista de «Lo sé decir» o «Lo sé hacer».
5. **Solucionario**: se genera solo a partir de las respuestas.

### Convenciones clave (los detalles están en SCHEMA.md)
- El texto alemán va en claves `de`, `title_de`, `why_de` y `note_de`, **nunca** en `en`.
- **Figurada** (`say`, o `<code>…</code>` dentro de un texto): sale en letra manuscrita roja.
  - La sílaba fuerte lleva tilde, salvo cuando la vocal es ü u ö.
  - Las vocales largas se escriben dobles (`aa`).
  - La schwa se escribe `ə`; la r vocalizada, `a`; la ich-Laut, `ç`; la ach-Laut, `j`.
  - La s sonora se escribe `<u>s</u>`; `sch` se escribe `sh`.
- **Género por colores:** `<der>`, `<die>`, `<das>` y `<pl>`.
- **Personaje recurrente:** Mehmet, entre otros. No se usan personas reales.
- En A1-A2, casi todo el alemán lleva figurada. Desde B1, solo las palabras difíciles; en los mapas sound, siempre.

---

## 2. Comandos

Requisitos: Node 18 o superior, `npm install` y Google Chrome instalado (puppeteer-core usa el Chrome del sistema).

```bash
node tools/validate.mjs content/A1/A1-06-ch-ich-ach.json      # tiene que terminar en ✓ sin ERROR ni warn
node tools/validate.mjs content                               # valida todo
node tools/build.mjs content/A1/A1-06-ch-ich-ach.json --png   # PDF + PNG por página
node tools/build.mjs content/B1 --book                        # un nivel entero + libro del nivel
node tools/build.mjs all --book                               # todo (npm run build)
```

El build no debe imprimir ningún aviso: `MAP TOO FULL`, `MINI EXERCISE TOO LONG`, `MAP TITLE TOO LONG`, `SQUEEZED block`, `MISSING EMOJI` ni `RULE ORDER`.

Quirks conocidos del validador y del motor:
- El validador parte los `say` por guiones y avisa por cada trozo. Usa un espacio en su lugar (`baadən vürtəmberk`).
- Una `z` en la figurada da aviso: en alemán, z suena ts. La s sonora se escribe `<u>s</u>`.
- La IPA no admite vocales nasales (`ã`).
- Las etiquetas QR largas de `listen` desbordan; hay que usar palabras cortas.
- En los títulos en mayúsculas, la ß sale como «SS».

---

## 3. Estado mapa a mapa

Leyenda:
- ✅ **Revisado**: escrito, validado, con PDF y pasado por un revisor que corrigió errores.
- ✍️ **Escrito**: validado y con PDF, falta la revisión.
- ⚠️ **A medias**: el fichero existe, pero el autor no terminó el paso VERIFICAR.
- ⬜ **Falta**: no existe.

| Nivel | Total | Estado |
|---|---|---|
| **A1** | 29 | ✅ Los 29 (A1-01…A1-29) revisados. Pendiente: la pasada de coherencia de figurada (§5). |
| **A2** | 20 | ✅ Los 20 (A2-01…A2-20) revisados. |
| **B1** | 19 | ✍️ Los 19 escritos con PDF. La revisión empezó en 4 lotes (01-05, 06-10, 11-15, 16-19), pero el límite de uso la cortó a medias. Hay que **repetir o terminar la revisión de los 19**. Puede que algún archivo tenga ya correcciones parciales; eso no es un problema. |
| **B2** | 15 | ✍️ **Escritos con PDF:** B2-01, 03, 05, 09, 11, 13. Ojo: sus autores se cortaron por el límite y quizá no acabaron VERIFICAR, así que hay que repetirlo.<br>⚠️ **B2-07:** valida, sin PDF.<br>⚠️ **B2-10:** valida con un warn (`möökliçavaizə` usa z), sin PDF.<br>⬜ **Faltan:** B2-02, 04, 06, 08, 12, 14, 15. |
| **C1** | 11 | ⚠️ **C1-03** y **C1-09** existen y validan, pero no tienen PDF (el autor se cortó).<br>⬜ **Faltan:** C1-01, 02, 04, 05, 06, 07, 08, 10, 11. |
| **C2** | 9 | ⬜ Faltan los 9 (C2-01…C2-09). |

Cuántos son los mapas sound:
- A1: 10 (A1-01…10)
- A2: 3 (A2-01…03)
- B1: 3 (B1-01…03)
- B2, C1 y C2: 1 cada uno (B2-01, C1-01, C2-01)

Para ver el estado real en cualquier momento:
```bash
for f in content/*/*.json; do node tools/validate.mjs "$f" 2>&1 | tail -1 | cut -c1-100; done
ls content/*/ ; ls pdf/*/
```

---

## 4. Cómo se ha hecho (el método)

1. **Temario y formato.** Primero se escribieron `CURRICULUM.md` (103 mapas, con el alcance de cada uno para que no se pisen) y `SCHEMA.md` (formato y reglas de figurada).
2. **Piloto.** Dos mapas de referencia, aprobados por el usuario:
   - `content/A1/A1-06-ch-ich-ach.json` (sound)
   - `content/A1/A1-15-der-die-das.json` (grammar)

   Son el listón de calidad. Sus PNG están en `output/png/A1-06-*.png` y `output/png/A1-15-*.png`.
3. **Redacción en paralelo.** Se lanzaron agentes redactores (modelo Opus), cada uno con 2 o 3 mapas. Todos usan el mismo brief: **`docs/agents/writer-brief.md`**. El prompt literal era:
   ```
   Lee y sigue al pie de la letra las instrucciones de docs/agents/writer-brief.md. Tus mapas (B2-02,B2-04): B2-02 y B2-04 según CURRICULUM.md.
   ```
   El brief pide lo siguiente:
   - Leer SCHEMA, CURRICULUM y los dos mapas de referencia.
   - Escribir el JSON.
   - Hacer el paso VERIFICAR:
     - validate limpio;
     - build `--png` sin avisos;
     - mirar los PNG del mapa, de la explicación y del solucionario;
     - releer el solucionario como un examinador.
   - Entregar un informe breve.

   También tiene una cláusula **MAPAS A MEDIAS**: si el fichero ya existe, se completa y se verifica, no se reescribe.
4. **Revisión.** Agentes revisores (Opus), de 4 a 7 mapas cada uno, con **`docs/agents/review-brief.md`**. Prompt literal:
   ```
   Lee y sigue al pie de la letra las instrucciones de docs/agents/review-brief.md. Tus mapas: B1-01, B1-02, B1-03, B1-04, B1-05 (en content/B1/).
   ```
   Prioridades del revisor, por orden:
   1. Errores de alemán.
   2. Solucionario único y correcto.
   3. Afirmaciones falsas.
   4. Figurada e IPA.
   5. Español neutro de España.
   6. Coherencia con el temario.
   7. Nada de personas reales.

   Corrige con cambios mínimos y vuelve a hacer validate y build. En A1 y A2 cada lote tuvo entre 15 y 30 correcciones, así que **la revisión es imprescindible**.
5. **Notas para el revisor.** Las dudas que los redactores dejan en su informe se apuntan en **`docs/agents/review-notes.md`**, y el revisor las comprueba.
6. **Límites de uso.** Cuando un agente se corta por el límite, se le reanuda con un mensaje, o se lanza otro con el mismo prompt (la cláusula MAPAS A MEDIAS lo cubre).

Reglas para los agentes:
- No tocar `tools/`, `SCHEMA.md` ni `CURRICULUM.md`.
- No usar git.
- No tocar mapas ajenos.
- Si el motor falla, informar en vez de parchearlo.

---

## 5. Cómo terminarlo (en este orden)

1. **Terminar B2.**
   - Lanzar redactores con `writer-brief.md` para los que faltan: B2-02, 04, 06, 08, 12, 14, 15.
   - Lanzar uno más para «completar y VERIFICAR» B2-07 y B2-10 (arreglar el warn de z).
   - Repetir VERIFICAR (build `--png` y revisión de PNG y solucionario) en B2-01, 03, 05, 09, 11 y 13, porque sus autores se cortaron.
2. **Terminar C1.**
   - Completar y verificar C1-03 y C1-09.
   - Escribir C1-01, 02, 04, 05, 06, 07, 08, 10 y 11.
3. **Escribir C2:** C2-01…09.
   - C2-04 y C2-08 mencionan autores y figuras culturales. Se puede hablar de ellos como cultura, pero sin ponerles frases inventadas en la boca ni usarlos como personajes de los ejemplos.
4. **Revisar B1, B2, C1 y C2** con `review-brief.md`, en lotes de 4 a 6 mapas.
   - Antes, añadir a `review-notes.md` las dudas de los informes de los redactores.
   - Comprobar las notas que ya hay ahí sobre B1 (B1-03…B1-19).
5. **Pasada global de coherencia de la figurada.** La misma palabra tiene que sonar igual en todos los mapas. Busca con `grep -rn '"say"' content` y unifica:
   - du → `du` o `duu`: elegir una forma y aplicarla en todos los mapas.
   - gibt → `guiipt` (/ɡiːpt/), no `guipt`.
   - Mehmet: unificar `méhmet` y `méemet`.
   - Prefijo ver- → `fea-`. Algunos mapas tienen todavía `fer-`.
   - Prefijo ge- → `gə` o `guə`: elegir uno. Lo correcto es /ɡə/, así que `gə` ya se lee bien; añadir la regla a SCHEMA.
   - **Saltillo (golpe de glotis `'`):** hoy es incoherente. Unos mapas lo marcan entre palabras (`dii 'árbait`, `du 'áinən`) y otros no (A1-11…13). Wochenende sale con ' y sin ella. Hay que decidir un criterio, escribirlo en SCHEMA §1 y aplicarlo en todos. Propuesta: marcarlo solo en los mapas sound y en las frases de ejemplo de A1-A2.
   - Revisar el resto de las notas «CONSISTENCY» y «ENGINE» de `review-notes.md`, por ejemplo la ß de los títulos en mayúsculas (A1-07) y la tabla ancha partida de B1-11.

   Después de cada cambio, ejecutar validate y build del fichero tocado.
6. **Build final.** Ejecutar `node tools/build.mjs all --book`: genera los PDFs de los 103 mapas y un libro por nivel. Comprobar que no sale ningún aviso.
7. **Ampliar este README.** Añadir la parte para el lector final, siguiendo el modelo de `English-all-levels/README.md`:
   - qué es;
   - cómo usar los mapas: orden recomendado y cómo combinar sound y grammar;
   - estadísticas reales (páginas, ejercicios, ítems; se sacan de la línea ✓ del validador);
   - capturas;
   - licencia.
8. **Git y GitHub.**
   - Hacer `git init` y un commit con la identidad del usuario, cuenta oskarko. El commit termina con `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
   - **Preguntar al usuario antes de crear o subir el repo público a GitHub.**
   - Decidir si `output/` (PNG y HTML intermedios) va en `.gitignore`. Lo normal es ignorarlo y subir solo `pdf/`.

---

## 6. Calidad: qué se ha corregido en la revisión (para calibrar)

Errores típicos que encontraron los revisores en A1 y A2. Conviene buscarlos también en B1-C2:
- **Ejercicios con dos respuestas válidas.** Por ejemplo, `order` con dos órdenes posibles, `fill` donde caben dos preposiciones, o una frase correcta marcada como error («Mehmet arbeitet nicht am Freitag»).
- **Reglas absolutas falsas:** «siempre», «nunca», «con du siempre -st» (pero du heißt).
- **Figurada incoherente con SCHEMA:** tildes, vocales largas, r vocalizada.
- **Lecturas que se contradicen** de una pregunta a otra.
- **Personas reales en anclas o ejemplos:** se cambian por algo neutro.
- **Giros que no son de España** y comparaciones con el inglés que no ayudan.
- **Gramática de niveles posteriores** sin avisar con «→ ID».

---

## 7. Licencia

Código (`tools/`): MIT. Contenido (`content/`, `pdf/`): CC BY 4.0. Fuentes: OFL (ver `fonts/`). Autor: Óscar R. Garrucho (oskarko).
