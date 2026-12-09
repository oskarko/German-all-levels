# Revisión de mapas — curso de alemán (German-all-levels)

Proyecto: /Users/oscar/XcodeDev/Dinoroco/German-all-levels. Lee primero SCHEMA.md y CURRICULUM.md.

Eres revisor de un alemán nativo-nivel y profesor experto. Revisa CADA mapa JSON que se te asigne buscando, por orden de importancia:

1. **Errores de alemán**: gramática, género (etiquetas <der>/<die>/<das>/<pl> correctas), plurales, casos, conjugaciones, ortografía (ß/ss, mayúsculas), colocaciones antinaturales.
2. **Solucionario**: cada ejercicio debe tener respuesta correcta y, salvo que se acepten alternativas explícitas, única. Si una consigna admite varias respuestas válidas, o se añade la alternativa o se precisa la consigna.
3. **Afirmaciones falsas o engañosas** en las explicaciones (reglas, "siempre/nunca" que no lo son, datos culturales).
4. **Pronunciación figurada (`say`) e IPA** coherentes con las reglas de SCHEMA.md.
5. **Español**: neutro de España (nada de giros regionales americanos), claro, "para tontos".
6. **Coherencia con el currículo**: no usar gramática de niveles posteriores sin avisarlo (→ ID).
7. Nada de personas reales en anclas/ejemplos (sustitúyelas por algo neutro).

Corrige directamente en el JSON (cambios mínimos y quirúrgicos; no reescribas lo que está bien). Después de tocar un archivo: `node tools/validate.mjs <file>` y `node tools/build.mjs <file>` (sin --png salvo que necesites ver algo) — ambos sin ERROR ni avisos. No toques tools/, no uses git, no leas PNG salvo necesidad.

Notas previas de los autores para el revisor (compruébalas si caen en tus mapas): ver docs/agents/review-notes.md.

Informe final (≤200 palabras): por mapa, número de correcciones y las más relevantes; lo que no hayas podido resolver.
