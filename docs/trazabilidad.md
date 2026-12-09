# Trazabilidad

> El "hilo" mínimo que conecta **requisitos → incrementos → revisión**, con estado.
> Inteligente = mínimo: solo se rastrea lo que ayuda a decidir. Demasiada
> trazabilidad se vuelve carga y se abandona; si rastrear algo no aporta, no lo hagas.
> **Toda marca de tiempo va en UTC** (`AAAA-MM-DD HH:MM`), tomada del reloj real
> (`date -u`), no de memoria.

## IDs y cómo se enlazan

- **Criterios de éxito:** `C1, C2…` (definidos en `docs/encuadre.md`).
- **Incrementos:** `I1, I2…` (en `docs/plan.md`).
- **Decisiones:** `ADR-###` (en `docs/decisiones.md`).
- **Alias:** todo `C#`, `I#` y hallazgo lleva un alias (slug de 2–4 palabras; ver
  `docs/convenciones.md` §Identificadores y alias). El de los `C#` y hallazgos vive
  **aquí** (columna Alias, único lugar); el de los `I#`, junto al incremento en
  `docs/plan.md`. Se cita siempre `ID «alias»`.
- **Vacíos del revisor funcional (arranque):** `R-E.<n>` (p. ej. `R-E.1`); se registran
  al cerrar el arranque y se cierran (la persona da el dato y el principal lo registra) antes del gate de diseño.
- **Hallazgos del juez (ejecución):** `R-I<incremento>.<n>` (p. ej. `R-I3.1`).
- **Hallazgos del juez de seguridad:** `R-S<incremento>.<n>` (p. ej. `R-S3.1`) por
  incremento, y **`R-SF4.<n>`** sobre el conjunto (hito o Fase 4), para que `R-S4.1` nunca
  se confunda con el incremento 4. Mismo ciclo y misma tabla que los del juez.
- **Hallazgos del juez de conjunto (hitos y Fase 4):** `R-F4.<n>` (p. ej. `R-F4.1`):
  defectos de composición que ninguna revisión por incremento podía ver. Misma tabla y
  mismo ciclo; en la columna Incr. va `F4`, y se cierran con un incremento de corrección
  de la Fase 3. El alcance de la pasada (qué hito, qué criterios) está en su recibo de
  `docs/revisiones.log`, no en el ID.
- **Numeración:** dentro de cada familia e incremento, `<n>` es consecutivo y **nunca se
  reutiliza**: una pasada nueva **continúa** desde el último `<n>` registrado (incluido el
  Histórico). Un ID con dos filas es un registro inválido (`check_docs` lo rechaza).
- **Transiciones (las exige el `commit-msg`, también en el replay):** ningún hallazgo con fila
  o entrada del Histórico desaparece; al pasar a `resuelto` o `verificado` la columna Resuelto
  lleva una **referencia que resuelve** (ruta `archivo:línea` existente en el índice, o commit
  del historial), además de la fecha UTC. Que la referencia **demuestre** la resolución lo
  juzga el revisor, no el hook.
- **Commits** enlazan en el footer: `Ref: F#` (cierre de fase — `F1`, `F2`, `F4`, `F5`),
  `Ref: I3` (incremento de la Fase 3), `Ref: hito:I1-I3` (hito), `Cierra: R-I3.1` (hallazgo del juez),
  `Cierra: R-S3.1` / `R-SF4.1` (seguridad), `Cierra: R-F4.1` (juez de conjunto) o
  `Cierra: R-E.1` (vacío del revisor funcional). Un `Cierra:` exige la fila en Estado
  `resuelto` o `verificado`.

## Cobertura de criterios

<!-- Forward: qué incremento satisface cada criterio y si está verificado.
Backward: de un criterio se llega a su incremento. Una fila por criterio.
`verificado` se marca pieza a pieza en la Fase 3, según el PASA del juez que lo comprobó (si
su reporte deja una brecha, el criterio queda `cubierto`); la Fase 4 (conjunto) no cambia
estados en ESTA tabla: su veredicto queda en la bitácora de plan.md y el commit
`Ref: F4`, y sus bloqueantes `R-F4.n` en el registro del juez, abajo.
Estado: solo los de la columna. La Nota lleva lo que caduca y no es contrato (docs/encuadre.md):
la prueba, la brecha, el defecto o lo bloqueado y su causa, con la versión observada: un commit
existente, o «el árbol de este commit» si se evaluó lo que este commit registra (no se exige el SHA
de un commit aún por hacer). La versión observada identifica qué se miró; no acredita vigencia:
reutilizar esa evidencia lo decide la regla 10 de probando-con-datos-reales. Actualizar la Nota no
es reentrada; si sustituye un diagnóstico, conserva su referencia. -->

| Criterio | Alias | Incremento(s) | Estado | Nota |
|----------|-------|---------------|--------|------|
| C1 | «…» | I_ | pendiente / cubierto / verificado | fila de ejemplo: se borra al sembrar (F2) |

## Registro de vacíos del revisor funcional (arranque)

<!-- Vacíos de completitud/consistencia del encuadre, a cierre del arranque. Ciclo:
abierto → resuelto (la persona llenó el hueco). Deben quedar todos resueltos antes
del gate de diseño; no se rastrean las sugerencias (las acogidas → backlog de plan.md). -->

| Vacío | Alias | Punto incumplido | Estado | Resuelto (cómo · AAAA-MM-DD HH:MM UTC) |
|-------|-------|------------------|--------|----------------------------------------|
| R-E._ | «…» | _…_ | abierto | — |

## Registro de revisiones del juez

<!-- Solo BLOQUEANTES, a cierre. Ciclo: abierto → resuelto (fecha + commit) →
verificado. Si la remediación es MECANIZABLE, la celda de resolución registra LA
MUTACIÓN EXACTA QUE AHORA MUERE (archivo + antes → después) y `verificado` lo marca un
revisor independiente que la re-ejecuta en una copia y añade una no nombrada; si es
decisión/proceso/ausencia, lo cierra quien lo levantó o la persona en el gate.
`verificado` NUNCA se marca a mano (AGENTS.md §2, .claude/skills/verificando-por-sabotaje/).
Incluye los de seguridad (`R-S#.n`) y los del juez de conjunto (`R-F4.n`, columna
Incr. = `F4`): misma tabla, mismo ciclo. En los de seguridad, la columna Criterio
lleva el `C#` que protege o la categoría OWASP/CWE. La Descripción empieza por el tipo
del hallazgo (`[comportamiento]`: el sistema hace algo mal; `[garantía]`: falta la prueba o el
control que lo protege; `[método]`: incumple el método): es el dato del objetivo O4. Las
sugerencias no se rastrean aquí: van como aviso al gate (las acogidas → backlog de
plan.md). -->

| Hallazgo | Alias | Incr. | Criterio | Descripción | Estado | Resuelto (AAAA-MM-DD HH:MM UTC · commit) |
|----------|-------|-------|----------|-------------|--------|------------------------------------------|
| R-I_._ | «…» | I_ | C_ | [_tipo_] _…_ | abierto | — |

## Histórico (compactado)

<!-- Hallazgos `verificado` archivados en la compactación del cierre de incremento:
UNA línea por hallazgo. El detalle completo vive en git
(`git log --grep="Cierra: R-…"`); el porqué, en los ADR. -->

- _(ejemplo)_ `R-I_._ «alias» · verificado AAAA-MM-DD · commit abc1234`
