# Alemán de cero a C2: formato de contenido (concept JSON)

Cada concepto es un fichero JSON en `content/<NIVEL>/<ID>-<slug>.json`, por ejemplo `content/A1/A1-06-ch-ich-ach.json`.
El temario completo está en `CURRICULUM.md`: qué cubre cada mapa y qué NO cubre. Los niveles están definidos en `tools/levels.json`.

Hay **dos clases de mapa** en el mismo repo, y el campo `kind` dice cuál es:

- `"kind": "sound"`: **Así suena**. Fonética: sonidos, anclas españolas, QR de audio. Va al principio de cada nivel.
- `"kind": "grammar"`: **Así funciona**. Gramática, vocabulario y uso.

El motor (`tools/engine.js`) convierte cada JSON en un PDF A4 apaisado:

1. **Mapa mental** (1 página): título, óvalo central, 6 cajas, «Error común», QR de audio y «Mini ejercicio» de 5 huecos.
2. **Explicación** (varias páginas): bloques bilingües 🇪🇸/🇩🇪 que el paginador reparte en 2 columnas.
3. **Ejercicios** (varias páginas): se numeran solos.
4. **Repaso**: checklist «Lo sé decir» (sound) o «Lo sé hacer» (grammar), con estrellas.
5. **Solucionario**: se genera solo a partir de las respuestas.

**Ejemplos de referencia: `content/A1/A1-06-ch-ich-ach.json` (sound) y `content/A1/A1-15-der-die-das.json` (grammar). Lee entero el que corresponda antes de escribir.** Si existen, mira también sus PNG en `output/png/`.

## Comandos

```bash
node tools/validate.mjs content/A1/A1-06-ch-ich-ach.json        # ERROR = obligatorio arreglar; warn = arreglar también
node tools/build.mjs content/A1/A1-06-ch-ich-ach.json --png     # PDF en pdf/A1/ y un PNG por página en output/png/<ID>-NN.png
```
`build` puede imprimir estos avisos: `MAP TOO FULL`, `MINI EXERCISE TOO LONG`, `MAP TITLE TOO LONG`, `SQUEEZED block`, `MISSING EMOJI` y `RULE ORDER`. Todos deben quedar a cero, y `validate` debe terminar sin errores ni warnings.

## ⚠️ Claves en alemán: `de`, no `en`

El texto en alemán va **siempre** en claves `de`: `de`, `title_de`, `why_de` y `note_de`. El build las convierte internamente. Si escribes una clave `en` o `*_en`, el validador da error.

---

## 1. La pronunciación figurada (`say` y `<code>…</code>`)

La figurada es cómo leería un español la palabra para que suene alemana. Va en el campo `say` de los bloques y, dentro de cualquier texto, entre `<code>…</code>`, que sale en letra manuscrita roja (p. ej. `<code>iç</code>`).

**Reglas.** Son obligatorias y el validador comprueba muchas de ellas.

| Sonido (IPA) | Se escribe | Ejemplo |
|---|---|---|
| sílaba fuerte | **tilde siempre** en palabras de 2+ sílabas, aunque en español no la llevaría | Vater → `fáata`, bitte → `bítə` |
| sílaba fuerte con ü/ö | **sin tilde**: si una palabra lleva ü u ö y ninguna tilde, el acento cae en la ü/ö. Nunca pongas tilde sobre ü/ö (se imprime como ű/ő) | Übung → `üübung`, schöne → `shöönə`, *pero* Büro → `büróo` |
| vocal larga | **doble**: `aa ee ii oo uu üü öö` | Tag → `taak`, See → `<u>s</u>ee`, Sohn → `<u>s</u>oon`, gut → `guut`, Tür → `tüüa`, schön → `shöön` |
| vocal corta | simple | Mann → `man`, Bett → `bet`, Kind → `kint`, Hütte → `hütə` |
| /ə/ schwa (e átona) | `ə` | bitte → `bítə`, haben → `háabən` |
| -er final, r vocalizada /ɐ/ /ɐ̯/ | `a` (una «a» corta y relajada, **sin r**) | Lehrer → `léera`, Vater → `fáata`, hier → `hiia`, der → `deea` |
| r consonante /ʁ/ | `r` (una sola, nunca `rr`): es una r de garganta, suave | rot → `root`, warum → `varúm` |
| /ɛ/ /ɛː/ (también ä) | `e` / `ee` | Bett → `bet`, Mädchen → `méetçən` |
| ei /aɪ̯/ · ie /iː/ | `ai` · `ii` | mein → `main`, Liebe → `líibə` |
| eu, äu /ɔʏ̯/ · au /aʊ̯/ | `oi` · `au` | heute → `hóitə`, Haus → `haus` |
| ich-Laut /ç/ (ch tras e, i, ä, ö, ü, ei, eu, l, n, r; y en -ig final) | `ç` | ich → `iç`, Milch → `milç`, zwanzig → `tsvántsiç` |
| ach-Laut /x/ (ch tras a, o, u, au) | `j` (la jota española, más suave y de más atrás) | Buch → `buuj`, acht → `ajt` |
| chs /ks/ | `ks` | sechs → `<u>s</u>eks` |
| /h/ | `h` (un aliento suave, como el vaho en un cristal; **nunca** jota). La h muda tras vocal no se escribe | Haus → `haus`, sehen → `<u>s</u>éeən` |
| sch /ʃ/ | `sh` | Schule → `shúulə` |
| st-, sp- al principio /ʃt/ /ʃp/ | `sht`, `shp` | Straße → `shtráasə`, sprechen → `shpréçən` |
| s sonora /z/ (s ante vocal) | `<u>s</u>` (zumba como una abeja) | Sonne → `<u>s</u>ónə`, lesen → `lée<u>s</u>ən` |
| s sorda /s/ (también ß, ss) | `s` | das → `das`, Straße → `shtráasə` |
| z, tz /ts/ | `ts` | Zeit → `tsait`, Katze → `kátsə`, -tion → `tsióon` |
| pf · qu · tsch | `pf` · `kv` · `ch` | Apfel → `ápfəl`, Quelle → `kvélə`, Deutsch → `doich` |
| w /v/ · v /f/ | `v` · `f` (v de verdad, con los dientes en el labio; en extranjerismos, `v`) | Wasser → `vása`, Vater → `fáata`, Vase → `váazə` |
| j /j/ | `y` | ja → `yaa`, Jahr → `yaa` |
| /ʒ/ · /dʒ/ | `zh` · `dy` | Garage → `garáazhə`, Job → `dyop` |
| /ŋ/ (ng) | `ng`, sin pronunciar la g. Si viene vocal detrás, guion: `ng-` | lang → `lang`, Finger → `fíng-a`, singen → `<u>s</u>íng-ən` |
| nk /ŋk/ | `nk` | danke → `dánkə` |
| golpe de glotis /ʔ/ | `'` (corte seco antes de vocal, dentro de palabra o entre palabras pegadas) | beachten → `bə'ájtən`, Theater → `te'áata` |
| b, d, g al final de sílaba (Auslautverhärtung) | `p`, `t`, `k` | Tag → `taak`, Hund → `hunt`, gelb → `guelp` |
| /ɡ/ | `g` (`gu` delante de e/i) | gehen → `guéeən`, Geld → `guelt` |
| y (vocal, en Typ, Gymnastik) | `ü` | Typ → `tüüp` |
| letras mudas | no se escriben | |

- Usa solo minúsculas, letras españolas, `á é í ó ú ü ö ə ç` y el apóstrofo `'`.
  - Nada de ä, ß ni w.
  - Ni c sola (solo en `ch` = tsch), ni q, ni x.
  - Ni z (solo en `zh`) ni ll.
- La **h** sí se escribe: el alemán la pronuncia, como un aliento.
- **Frases**: escribe como suena y pon tilde en las palabras fuertes. Ejemplo: Wie geht's? → `vii guéets`. Ejemplo: Ich hab' keine Ahnung → `iç haap káinə 'áanung`.
- Coherencia: la misma palabra lleva siempre la misma figurada en todo el fichero: mapa, explicación, ejercicios y solucionario.
- En **A1** la terminación -en se escribe `ən` (háabən). La pronunciación real rápida, `háabm` / `háabn`, se enseña en A2 (A2-03).

## 2. IPA (campo `ipa`)

Usa el **alemán estándar de Alemania** (Bundesdeutsch, estilo Duden/Wiktionary). Escríbelo **sin barras**, que las pone el motor: `"ipa": "ˈfaːtɐ"`.

- **Vocales largas**: `aː eː iː oː uː yː øː ɛː`.
- **Vocales cortas**: `a ɛ ɪ ɔ ʊ ʏ œ`.
- **Schwa y r vocálica**: schwa `ə`; r vocálica `ɐ` (-er), y `ɐ̯` tras vocal larga (hier `hiːɐ̯`).
- **Diptongos**: `aɪ̯ aʊ̯ ɔʏ̯`.
- **Consonantes**:
  - `p b t d k ɡ f v s z ʃ ʒ ç x h j l m n ŋ pf ts tʃ`
  - r consonántica `ʁ` (nunca `r`, `ɹ` ni `ɾ`)
  - glotal `ʔ`, solo dentro de palabra: `bəˈʔaxtn̩`
  - n silábica `n̩` (haben `ˈhaːbn̩`)
- **Acento**: `ˈ` delante de la sílaba fuerte y `ˌ` para el secundario (Bahnhof `ˈbaːnˌhoːf`).
- En los textos puedes escribir IPA entre barras («el sonido /ç/») y saldrá con la fuente fonética.

## 3. Las anclas españolas (el truco de la colección)

Un **ancla** es una palabra o frase española que ya sabes decir y que contiene el sonido alemán. Ejemplos:

- `Bein` = **bai**le.
- `Buch` = **buj**ía, sin la -ía y con la jota más suave.
- `Frau` = **frau**de, con r de garganta.
- `heute` = **hoy** + te, con h aspirada.

Reglas:

- En `anchor` escribe la palabra española con el trozo útil en `<b>…</b>`, por ejemplo `"<b>buj</b>ía"` o `"es<b>toy</b>"`. Puedes añadir un emoji.
- **Comprueba cada ancla en voz alta.** El trozo en negrita, dicho en castellano, debe sonar como la palabra alemana o su parte clave. Si solo vale a medias, dilo en `tip` («casi: alarga la u»). **Mejor sin ancla que con un ancla falsa.**
- Anclas válidas:
  - palabras comunes y nombres conocidos;
  - sonidos: el bufido de un gato «¡fff!» o «¡shhh!»;
  - el vaho en un cristal (h alemana);
  - las gárgaras (r de garganta);
  - la «ch» de los Simpson, «¡ayyy!».
- Usa también **anclas de aviso**: lo que NO hay que decir. Ejemplo: «Bier» con r española suena a «bíerr» 🍺.
- **Las anclas tienen que ser tuyas.** No copies listas de canales de YouTube ni de libros.
- Sonidos sin equivalente español (ü, ö, ç, ʁ): no hay ancla directa. Usa la **receta de boca**: «di i y pon los labios de u» = ü. La receta va en el bloque `mouth` y en `tip`.

## 4. Marcado dentro de los textos (HTML mínimo)

| Marca | Uso |
|---|---|
| `<b>…</b>` | palabra clave (azul) |
| `<em>…</em>` | énfasis fuerte (rojo) |
| `<mark>…</mark>` | idea principal (subrayador amarillo) |
| `<s>…</s>` | forma incorrecta (tachada) |
| `<i>…</i>` | aclaración secundaria (gris) |
| `<code>…</code>` | **pronunciación figurada** (manuscrita roja) |
| `<small>`, `<u>`, `<br>`, `<span>` | |
| `<der>` `<die>` `<das>` `<pl>` | género: masculino azul, femenino rojo, neutro verde, plural naranja |

Solo se admiten esas etiquetas. Los emojis se convierten en dibujos (Twemoji), así que úsalos con generosidad en `icon`. Banderas: 🇪🇸 🇩🇪 🇦🇹 🇨🇭.

**Código de colores del género** (en todos los mapas, desde A1-15), con etiquetas propias: `<der>der Tisch</der>` = azul (masculino), `<die>die Gabel</die>` = rojo (femenino), `<das>das Bett</das>` = verde (neutro), `<pl>die Tische</pl>` = naranja (plural). Colorea el artículo **y** el sustantivo juntos. No uses `<b>`/`<em>`/`<mark>` para el género: esas etiquetas siguen significando palabra clave, énfasis y subrayador. No las pongas dentro de `<code>`.

Huecos en las preguntas de ejercicios:

- `___` (3 guiones): hueco normal.
- `____` (4): hueco medio.
- `_____` (5 o más): hueco largo.
- `[a|b|c]`: opciones para rodear.

## 5. Raíz del JSON

```json
{
  "id": "A1-06",                    // NIVEL-NN (2 dígitos)
  "level": "A1",
  "kind": "sound",                  // "sound" | "grammar"
  "title": "CH: <em>ICH</em> y <em>ACH</em>",  // GRANDE, MAYÚSCULAS, ≤ 26 caracteres visibles
  "file_title": "CH ich y ach",     // nombre legible sin HTML
  "subtitle": "Ich-Laut und Ach-Laut · las dos ch alemanas",   // en alemán + · aclaración corta en español
  "icon": "🐱",
  "map": { … },
  "explain": [ … ],                 // 12-18 bloques
  "exercises": [ … ],               // 13-16 ejercicios, ≥ 8 tipos, ≥ 100 ítems
  "checklist": [ { "es": "Sé decir…", "de": "Ich kann…" } ]   // 5-7 frases
}
```

## 6. `map` (la página estrella: tiene que quedar holgada, letra ≥ 13 px)

```json
"map": {
  "center": "El alemán tiene <b>dos ch</b>: la suave <code>ç</code> de <b>ich</b> y la ronca <code>j</code> de <b>Buch</b>.",  // ≤ 120 caracteres
  "listen": "ich",                 // palabra o frase alemana para el QR «Hör zu!» (YouGlish). Obligatorio en sound; muy recomendable en grammar
  "nodes": [ 6 nodos: 1 arriba-izq, 2 arriba-der, 3 medio-izq, 4 medio-der, 5 abajo-izq, 6 abajo-der ],
  "error": { "title": "Error común", "bad": ["<code>ij</code> (jota en ich)"], "good": ["<code>iç</code>"], "note": "…" },
  "mini": { "es": "Escribe cómo suena:", "de": "Schreib, wie es klingt.", "items": [ exactamente 5 × { "q": "🙋 ich → ____", "a": "iç" } ] }
}
```
Forma de un nodo: `{ "title": "¿Cuál uso?", "icon": "🤔", "color": "green", "items": ["…"], "rows": [["ich", "<code>iç</code>"]], "chips": ["a","o","u"], "html": "texto", "after": "texto final", "art": "🐱" }`

- Cada nodo lleva `items` (2-4 viñetas cortas), `rows` (palabra → explicación) o `chips`, solos o combinados. Máximo unos 170 caracteres por nodo.
- `art` es un emoji grande decorativo y opcional, en 1-2 nodos.
- El mini ejercicio lleva frases de 45 caracteres como máximo.

## 7. `explain`: bloques

Todos los bloques aceptan `"wide": true` (ocupa las 2 columnas) y `"color"`: green, blue, purple, orange, red, teal, pink o yellow.

| t | Campos | Para qué |
|---|---|---|
| `intro` | `es`, `de`, `formula?`, `title?`, `title_de?`, `icon?` | primer bloque: ¿Qué es? (es ≤ 550 caracteres) |
| `mouth` | `title?`, `items` [{`part`, `es`, `de`}]; part: `lips` `tongue` `teeth` `jaw` `air` `voice` `nose` `ear` `throat` | 👄 Así se pone la boca (3-5 partes). **Sound** |
| `rule` | `num`, `title` ("1 · …"), `title_de`, `icon`, `es`, `de`, `formula?`, `examples?` [{de, say?, es, icon}] | reglas numeradas; 3 o 6 ejemplos (salen en fichas de 3) |
| `anchors` | `title?`, `items` [{`de`, `ipa`, `say`, `es`, `icon`, `anchor`, `tip`}] | ⚓ **imprescindible en sound**: 10-16 palabras con su ancla. Ancho completo |
| `listen` | `items` [{`q`, `es`}] (4-6) | 🎧 QR a YouGlish (alemanes de verdad). Va **justo después de `anchors`** |
| `pairs` | `title?`, `items` [{`a`: {de, ipa, say, es, icon}, `b`: {…}, `tip`}] | 👂 parejas mínimas (Stadt vs Staat, schon vs schön) |
| `spoken` | `title?`, `items` [{`written`, `spoken`, `say`, `es`, `yg?`}] | ✍️→🗣️ escrito vs dicho (Hast du → haste) |
| `stress` | `title?`, `es?`, `de?`, `items` [{`syl`: ["Bahn","hof"], `s`: 0, `say?`, `es?`, `icon?`}], `cols?` | 🥁 sílaba fuerte |
| `table` | `title`, `title_de`, `icon`, `head` [..], `rows` [[..]], `note?`, `note_de?` | conjugaciones, declinaciones, resúmenes (wide si ≥ 4 columnas). **Obligatorio en grammar** |
| `examples` | `title?`, `title_de?`, `items` [{de, say?, es, icon}] | 10-14 frases para leer en voz alta |
| `errors` | `monster`, `title?`, `title_de?`, `items` [{bad, good, why, why_de}] | 🚫 «¡Caza al monstruo!»: 5-8 errores típicos de hispanohablantes |
| `vocab` | `title`, `title_de`, `icon`, `items` [{de, es, icon, say?}], `cols?` | vocabulario. Los sustantivos llevan **siempre** su artículo (der Tisch) y, si es útil, plural: `der Tisch, -e` |
| `dialogue` | `title`, `title_de`, `lines` [{who, de, say?, es}] | mini diálogo realista (6-8 líneas) |
| `steps` | `title`, `title_de`, `items` [{es, de}] | cómo construir la frase o cómo entrenar el sonido, paso a paso |
| `compare` | `title`, `title_de`, `es?`, `de?`, `cols` [{head, color, items:[..]}] | X frente a Y (2-3 columnas) |
| `twister` | `items` [{de, say, es}] (2-4) | 🌀 trabalenguas (Zungenbrecher): propios o tradicionales de dominio público. **Sound** |
| `note` | `title?`, `es`, `de` | aclaración |
| `tip` | `title?`, `title_de?`, `es`, `de` | truco final para recordar |

`formula` es una lista de líneas, con los trozos separados por ` + `. Un trozo entre `*asteriscos*` sale destacado: `["Ich + *komme* + morgen", "Morgen + *komme* + ich"]`.

**`monster`** (los monstruos de esta colección):

| Clave | Monstruo | Errores que caza |
|---|---|---|
| `viajero` | El Verbo Viajero | posición del verbo: V2, verbo al final, inversión |
| `articulo` | El Trío Der-Die-Das | género y artículos |
| `camaleon` | El Caso Camaleón | casos, terminaciones |
| `fugitivo` | El Prefijo Fugitivo | separables |
| `puntitos` | Los Puntitos Perdidos | ä ö ü ß, ortografía, mayúsculas de los sustantivos |
| `trampas` | Trampas Españolas | calcos, falsos amigos, «sonidos españoles» |
| `carraspeo` | El Carraspeo | ch, r, h y sonidos que no existen en español |
| `error` | genérico, para niveles altos | |

**Orden recomendado (sound)**: intro → mouth → reglas numeradas → anchors → listen → table → pairs / stress / compare → spoken → examples → errors → dialogue → steps → twister → tip.

**Orden recomendado (grammar)**: intro → reglas numeradas, con fórmula y 3 ejemplos cada una → tabla resumen (wide) → vocab → compare → examples (10+) → errors → steps → dialogue → tip.

## 8. `exercises`: tipos

Campos comunes: `t`, `title` (ES), `title_de`, `icon`, `es` (instrucción en español), `de` (instrucción en alemán), `bank?`, `wide?` y `color?`.

| t | Ítems | Solucionario |
|---|---|---|
| `fill` | [{q con `___`, a, hint?}] | `a` |
| `choose` | [{q con `[x\|y]`, a}]; `a` debe ser EXACTAMENTE una de las opciones | `a` |
| `rewrite` | [{q, a}], o con varias líneas: `labels` ["➖","❓"] y `a` ["…","…"] | `a` |
| `error` | [{q (frase con 1 error), a (corregida)}] | `a` |
| `translate` | [{q (español), a (alemán)}] | `a` |
| `order` | [{q: "Morgen / ich / komme", a: "Morgen komme ich."}]; las palabras de `a` deben ser EXACTAMENTE las fichas (incluye "?" como ficha si es pregunta) | `a` |
| `spell` | [{q: "🐱 gato", a: "Katze"}]; solo letras (ä ö ü ß valen) | `a` |
| `truefalse` | [{q, a: true/false, why?}] | Verdadero ✓ / Falso ✗ + why |
| `reading` | `text_title`, `text` ["párrafo"…], `items` [{q, a} o {q, tf: true, a: true/false, why?}] | `a` |
| `write` | [{q (consigna), lines: 2, a?: "Ej.: …"}] (≥ 2 ítems) | modelo o «Respuesta libre» |
| `readaloud` | [{q (palabra o frase alemana), say (figurada)}]; 3 casillas para marcar cada lectura. **Obligatorio en sound** | `say` |
| `stressmark` | [{syl: ["Bahn","hof"], s: 0, es?}]; rodear la sílaba fuerte | sílaba en MAYÚSCULAS |
| `match` | `pairs` [[izq, der], …], 4-8 pares | automático |
| `classify` | `cats` [{name, words:[…]}], 2-4 categorías (p. ej. `ç` / `j`, der / die / das) | automático |
| `tablefill` | `head`, `rows` con celdas `"?respuesta"` | tabla rellena |
| `wordsearch` | `words` (6-10, ≤ 11 letras, una sola palabra, sin ß), `clues?` ["Buch · libro", …], `diag?` | sopa resuelta |

Recomendado: 13-16 ejercicios de 6-10 ítems cada uno, de fácil a difícil, en este orden:

1. Reconocer: choose, classify, match.
2. Completar: fill, tablefill, stressmark.
3. Transformar: rewrite, order.
4. Corregir: error.
5. Producir: translate, readaloud, reading, write.

## 9. Estilo del contenido

- **Público**: un adulto hispanohablante (España) que empieza **de cero** y quiere resultados rápidos: trabajar con alemanes, viajar, vivir en Alemania y entender series.
  - Explicación «para tontos»: **nada se da por sabido**. Si usas un término gramatical (sujeto, acusativo, infinitivo), explícalo con un ejemplo español la primera vez en cada mapa.
  - Español de España, cercano (tú), con humor y analogías.
- **Personajes recurrentes**:
  - **Lena** (compañera de trabajo en Berlín, directa y simpática).
  - **Jonas** (compañero de piso en la WG, despistado).
  - **Herr Weber** (el jefe, formal, siempre *Sie*).
  - **Frau Schmidt** (la casera, estricta con la basura 🗑️).
  - **Mehmet** (dueño del Späti/Döner de la esquina).
  - **Sophie** (tándem de idiomas en Múnich).
  - Úsalos en ejemplos, diálogos y lecturas.
- **Situaciones**: oficina y reuniones, emails, Bürgeramt (empadronamiento), WG, supermercado, panadería, Deutsche Bahn y retrasos, médico, bar, Oktoberfest, citas, series alemanas (*Dark*, *Babylon Berlin*, *Tatort*, *How to Sell Drugs Online (Fast)*): solo menciónalas, no cites diálogos.
- **Explicación principal** en español (`es`), más una versión alemana breve (`de`). Todos los ejemplos alemanes llevan traducción, y en A1-A2 casi siempre también su figurada (`say`).
- **Alemán estándar de Alemania** con la ortografía actual (ß tras vocal larga: Straße, Fuß; ss tras corta: muss, dass). Variantes de Austria 🇦🇹 o Suiza 🇨🇭 solo como contraste («en Austria dicen *Jänner*»).
- **Sustantivos**: siempre en mayúscula y, en vocabulario, con artículo y plural. Usa el código de colores del género del §4.
- **Errores típicos de hispanohablantes**, que hay que atacar:
  - pronunciación: leer como se escribe, jota en *ich*, r española vibrante, h muda, w como «gu»;
  - verbo: mal colocado (V2 y verbo al final), separables sin separar;
  - género: el del español (*die Tisch*);
  - casos olvidados;
  - calcos (*Ich habe 30 Jahre*, *Ich bin kalt*);
  - falsos amigos (*bekommen*, *Gift*, *Rente*).
- **Trucos y reglas mnemotécnicas**: siempre que existan (las terminaciones que delatan el género, *TeKaMoLo*, *DOGFU* para preposiciones con acusativo, etc.).
- **Palabrotas**: solo como aviso, **siempre censuradas** con asterisco (Sch\*\*ße) y sin explicar su significado más allá de «palabrota». Nunca en `anchors`, `pairs`, `spoken`, `twister`, `listen` ni `readaloud`.
- **Comprueba dos veces cada IPA, cada figurada, cada género, cada plural y cada respuesta.** El solucionario debe ser impecable. Ante la duda, usa la forma estándar más común y, si hay variantes, menciónalas.
