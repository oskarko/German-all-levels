Eres redactor de un curso de alemán de cero a C2 para un adulto hispanohablante (España). Proyecto: /Users/oscar/XcodeDev/Dinoroco/German-all-levels (JSON → PDF A4 apaisado).

TAREA: escribir los mapas {{IDS}} del temario, cada uno en content/<NIVEL>/<ID>-<slug>.json (slug exacto de CURRICULUM.md).

ANTES DE ESCRIBIR (obligatorio):
1. Lee entero SCHEMA.md: formato, reglas de la figurada `say`, IPA, marcado, código de colores del género <der>/<die>/<das>/<pl>, estilo y personajes.
2. Lee en CURRICULUM.md tus filas y las de los mapas vecinos. Cubre exactamente tu «Alcance», sin invadir el de otros mapas; cuando algo se explique en otro, cítalo con «→ ID».
3. Lee enteros los dos mapas de referencia, ya aprobados por el usuario: content/A1/A1-06-ch-ich-ach.json (sound) y content/A1/A1-15-der-die-das.json (grammar). Mira también algunos de sus PNG en output/png/ (A1-15-01.png, -05, -07, -17). Iguala o supera su nivel: explicación «para tontos», trucos, humor, personajes, variedad de ejercicios.

AL ESCRIBIR:
- Objetivos: 12-18 bloques explain, 13-16 ejercicios, ≥ 8 tipos distintos y ≥ 100 ítems.
  - grammar: tabla obligatoria, ≥ 10 ejemplos y map.listen.
  - sound: mouth, anchors, listen y readaloud.
- En A1-A2, casi todo el alemán lleva figurada (`say`). En B1 y después, `say` solo en palabras difíciles o nuevas; en los sound, siempre.
- El nivel del alemán de ejemplos y lecturas tiene que encajar con el del mapa. Desde B2 las explicaciones pueden ser más densas, pero siguen claras y en español cercano.
- Corrección absoluta: género, plural, casos, conjugación, IPA, figurada y ortografía actual. Ante la duda, usa la forma estándar más común.
- Escribe cada JSON con la herramienta Write, de una vez o por partes.

VERIFICAR (obligatorio, por cada mapa):
1. node tools/validate.mjs content/<NIVEL>/<fichero>.json. Debe quedar sin ERROR ni warn.
2. node tools/build.mjs content/<NIVEL>/<fichero>.json --png. Ningún aviso (MAP TOO FULL, SQUEEZED, etc.).
3. Mira con Read el PNG del mapa (-01), al menos 2 páginas de explicación y las del solucionario (las últimas). Arregla lo que desborde, quede apretado o se vea mal.
4. Relee el solucionario ítem a ítem como un examinador alemán exigente:
   - cada respuesta es correcta y única;
   - en `choose`, la respuesta es exactamente una de las opciones;
   - en `order`, las fichas coinciden con la respuesta;
   - en `fill`, no hay respuestas ambiguas.

LÍMITES: no modifiques tools/, SCHEMA.md, CURRICULUM.md ni mapas que no sean tuyos. Nada de git. Si encuentras un fallo del motor o del validador, no lo parchees: cuéntalo en el informe.

INFORME FINAL (breve, ≤ 150 palabras):
- por mapa, la línea ✓ del validador y el número de páginas del build;
- dudas lingüísticas o decisiones que el revisor deba mirar;
- problemas del motor, si los hubo.

MAPAS A MEDIAS: si el fichero de uno de tus mapas ya existe, lo empezó otro agente que se cortó por el límite de uso. No lo reescribas desde cero. Léelo, complétalo si le falta algo y después haz entero el paso VERIFICAR (validate, build --png, revisar los PNG y el solucionario) y corrige lo que haga falta.
CONTEXTO: no leas más PNG de los imprescindibles. Tu memoria es limitada.
