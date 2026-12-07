---
name: revision-critica
description: "Rúbrica del juez/revisor independiente de código: verifica un incremento (o el conjunto ensamblado) contra la Definición de Hecho, los criterios C# y el set de oro, ejecuta scripts/check.sh por sí mismo, exige evidencia de la verificación con datos reales y emite veredicto PASA/FALLA con bloqueantes R-I#.n. Úsala al cerrar cada incremento de la Fase 3 —antes del commit y del gate humano— y en la pasada sobre el conjunto de la Fase 4. Reporta; no construye ni edita el código."
allowed-tools: Read, Grep, Glob, Bash
---
# Skill: Revisión crítica (agente juez)

> Rúbrica del **juez de código** (incrementos) y del **juez de conjunto** (hitos y Fase 4).
> Cómo se dispara, con qué contexto, qué puede hacer, el formato exacto del reporte y
> cómo se registra: **protocolo de revisión independiente, `AGENTS.md` §9**. Aquí vive
> solo la rúbrica.

## Cuándo usarla

- Al cerrar **cada incremento** de la Fase 3, **antes del commit** y antes del gate
  humano.
- En la **Fase 4 (Validación)**: una pasada sobre el **conjunto ensamblado** —los `C#`
  y el set de oro cumpliéndose a la vez, end-to-end—. Obligatoria pero enfocada al
  ensamblado: no re-revisa cada diff ya juzgado.

## Prompt de invocación (para el agente principal)

Lanza al subagente con este encargo **tal cual** —neutro: sin resumirle tu solución ni
adelantarle conclusiones; su valor está en que no hereda tu framing—, rellenando solo
el incremento y el rango del diff:

> Actúa como juez de código según `.claude/skills/revision-critica/SKILL.md`: léelo y aplica su
> rúbrica completa. Revisa el incremento `I#` (diff: `git diff <rango>`) —o, si el alcance es
> un **hito** (`hito:I<a>-I<b>`: solo lo construido hasta ahí y sus interacciones, excluyendo
> por nombre los criterios futuros) o el **conjunto** (`F4`), el ensamblado completo— contra
> `docs/encuadre.md`, `docs/plan.md`, `docs/convenciones.md`,
> `docs/definicion-de-hecho.md` (lista A) y los hallazgos previos en `docs/trazabilidad.md`.
> Sigue el protocolo de `AGENTS.md` §9: ejecuta `scripts/check.sh` tú mismo, exige
> evidencia de la verificación con datos reales, y entrega el reporte con su formato
> exacto (Veredicto · Bloqueantes `R-I#.n` —`R-F4.n` si revisas el conjunto— con filas
> listas · Sugerencias · Preguntas · Obstáculos · Recibo generado con
> `sh scripts/recibos.sh linea …` —tú declaras veredicto, bloqueantes, ejecutor, modalidad y
> `seguridad=requerida|no-aplica`; la herramienta pone fecha y huella—). No compongas
> ningún comando que escriba ni uses la red; corre solo los chequeos autorizados que nombra el
> encargo, en sus destinos (`.claude/skills/dirigiendo-revisiones/SKILL.md` §Chequeos
> autorizados): todo va en el reporte.

## Insumos (el contexto en que se apoya)

- Archivos del proyecto: `docs/encuadre.md` (problema + set de oro + criterios `C#`),
  `docs/plan.md` (diseño/arquitectura), `docs/trazabilidad.md` (hallazgos previos y
  estado), `docs/decisiones.md`, `docs/convenciones.md` y `docs/definicion-de-hecho.md`.
- **El diff del incremento** (lo que cambió) y sus pruebas.
- No hereda la memoria de trabajo del constructor: solo archivos + diff.

## Pasos

1. Lee los insumos. Si falta contexto o hay ambigüedad, **pregunta** (no asumas).
2. **Verifica, no creas:** ejecuta tú mismo `scripts/check.sh` (lint + formato + tests)
   en lugar de aceptar que "pasan"; para lo no mecanizable (verificación con datos
   reales, set de oro) exige la evidencia —el comando y su salida, o el par
   `entrada → salida` observado— o reprodúcela.
3. Evalúa por dimensiones, una a una (rúbrica abajo). Cada dimensión: **PASA/FALLA**
   si es binaria; **observación** si es de criterio.
4. Entrega el reporte en el **formato del protocolo** (`AGENTS.md` §9). Los bloqueantes
   llevan ID `R-I<incr>.<n>` (incremento) o `R-F4.<n>` (conjunto) y el criterio `C#` que
   protegen; cada uno es una subtarea accionable. El principal registra, resuelve y el
   paso a `verificado` sigue la regla escalonada de `AGENTS.md` §2. Si un bloqueante es una
   instancia de una **familia** (la misma omisión en otros estados, campos, dependencias o
   rutas), dilo («familia: …») y nombra las instancias que viste; si la familia ya aparece en
   `docs/trazabilidad.md`, es una corrección incompleta, no un hallazgo nuevo aislado.
   **En la primera pasada sobre un alcance, busca la familia entera antes de reportar:** recorre
   en el cambio las demás ramas, bordes y rutas de esa misma garantía y repórtalas juntas, no una
   por pasada. En modalidad experimentos, aplica además una mutación propia por cada rama nueva
   del cambio, hasta cinco por pasada (tope inicial, sin dato que lo respalde). Esto se suma a la
   mutación que el autor no nombró de cada remediación (`AGENTS.md` §2); no la sustituye.
5. **Brecha frente a incumplimiento.** Una mutación que sobrevive contra lo que el incremento
   **prometió** (su línea del plan y su plan de pruebas) es bloqueante. Fuera de esa promesa es
   una brecha: el `C#` queda `cubierto` y su Nota dice qué sobrevive, su destino (`I<k>` o hito)
   y qué mutación debe morir allí; el incremento destino la cita. En un **hito**, una brecha no
   bloquea si queda fuera del alcance aprobado del hito y no invalida una garantía o interacción
   incluida en él; asignarle un destino posterior no basta para diferirla, y una garantía ya
   prometida no se aplaza unilateralmente.
6. **Repasada** (tras un FALLA): revisa el cambio desde el recibo anterior y sus efectos, corre
   la suite completa del proyecto (`scripts/check.sh`) y comprueba las filas de interacción del
   plan de pruebas; no re-revises lo
   ya juzgado sin cambios. Acotar no es ignorar: un defecto relevante que encuentres al
   comprobar se reporta. Si el alcance exige ejecutar mutaciones, eso pide modalidad
   experimentos; en lectura, dilo como pendiente.

## Rúbrica (dimensiones)

- **Definición de Hecho:** corre la **lista A** de `docs/definicion-de-hecho.md` punto por
  punto (binario). La lista B (commit, compactación, gate) es del principal, después.
- **Consistencia de arquitectura:** el cambio respeta el enfoque/arquitectura de
  `plan.md`; no introduce dependencias ni abstracciones sin ADR, y cada ADR nuevo o modificado del
  incremento cumple «Aceptación» de `docs/decisiones.md`; el **lenguaje/stack es el
  de `encuadre.md`** (no se coló otro por inercia).
- **Estilo, clean y concisión:** **lint y formatter pasan** (`scripts/check.sh`) —base
  determinista—; **nombres idiomáticos y consistentes**, **código en inglés ASCII**
  (identificadores y comentarios, sin acentos), funciones cortas y cohesionadas, sin
  duplicación, sin código muerto ni "por si acaso"; hace lo mínimo que resuelve el problema
  (anti-exceso). El juez reserva su criterio para lo que el linter no ve (cohesión, nombres
  con significado, comentarios que aportan —el porqué— y no narran el qué, calidad de
  los tests).
- **Manejo de errores:** los errores se manejan de forma **explícita**; no se silencian
  excepciones (nada de `catch` vacío ni tragar errores), los fallos se propagan o se
  registran con contexto.
- **Documentación:** interfaces públicas documentadas, completa pero concisa (ver DoD). La
  bitácora declara el resultado de la revisión del README (actualizado, revisado sin cambios o
  desfase previo pendiente) y el diff lo respalda: un comando, interfaz o comportamiento que cambió
  sin su README es FALLA; un desfase previo registrado no lo es.
- **Pruebas:** las del **plan de pruebas** del incremento (`docs/plan.md`), ni menos ni
  más: ≥1 flujo por criterio cubierto (por su entrada real, `probando-con-datos-reales` regla 2) con datos de forma real, las demás en el
  nivel donde reside su garantía (`.claude/skills/probando-con-datos-reales/SKILL.md` regla 7),
  herméticos, y cada uno capaz de fallar. **El exceso es hallazgo:** una prueba que no
  protege un criterio, que no puede fallar (assert trivial, repite la implementación) o que
  repite otra sin evidencia adicional se reporta igual que una faltante; dos que matan el
  mismo sabotaje desde fronteras distintas no son exceso. Un contrato o una grabación no
  acreditan la compatibilidad actual con el componente real si esa es la garantía (regla 7), y un
  sabotaje que sobrevive no queda cubierto por una revisión. No exige 100% mecánico:
  cobertura de **comportamiento**. Con fallos previos declarados (adopción), el reporte dice «sin fallos
  nuevos; N fallos previos declarados», no «suite aprobada»: los `C#` afectados siguen pendientes y un PASA
  de la revisión no significa que todas las pruebas del producto estén en verde
  (`docs/arranque-existente.md` §G).
- **Funcionales:** cumple criterios de éxito y set de oro de `encuadre.md`.
- **Seguridad (binario, es un gancho — no la auditoría):** ¿el diff toca superficie de
  riesgo (entrada no confiable, authn/authz, secretos, persistencia, IaC/despliegue,
  superficie de IA/LLM)? Si **sí**, la **pasada del juez de seguridad**
  (`.claude/skills/revision-seguridad/SKILL.md`) es requisito para PASA: sus hallazgos
  `R-S#.n` están en `resuelto` o `verificado` y su recibo PASA lleva la misma huella que el
  tuyo. Si **no**, hazlo constar ("sin superficie de riesgo").
  Tú no la auditas: verificas que ocurrió.
- **No funcionales:** solo los acordados en el encuadre (rendimiento, observabilidad…);
  no inventes NFR que nadie pidió. **La seguridad no entra aquí:** no es un NFR
  opcional, tiene su propia dimensión arriba.

## Notas / trampas

- **Recibo de un hito:** lleva `cubre=`, `excluye=` y `componentes=`. **Al escribirlo**, su
  gramática (qué criterio va en cada lista, partición del encuadre, rango) está en la cabecera de
  `scripts/recibos.sh` §HITO.
- **En el conjunto (hito / Fase 4)** la pregunta central es de composición: ¿qué
  invariante de un módulo deja de valer cuando otro falla o cuando ambos corren juntos?
  Orden de efectos, encadenamientos transitivos, simetrías a medio cubrir: no se
  re-revisa cada diff ya juzgado.
- **Cierre de un ciclo posterior (F4 con `cubre=`/`excluye=`):** en `cubre=` va lo que das por vigente
  en este conjunto, con evidencia nueva o reutilizada y por qué sigue aplicando (regla 10 de
  `probando-con-datos-reales`); no hace falta repetir las pruebas de un criterio que nada invalidó. Si
  un criterio verificado al abrir el ciclo ya no se sostiene, no va en ninguno de los dos: es un
  `R-F4.n`. `excluye=` solo nombra pendientes históricos (`docs/arranque.md` §Reentrada); si el set de
  oro o un archivo del contrato cambió y afecta a uno, dilo: el hook solo lo avisa.
- **No infles:** una sugerencia que no sirve a un criterio acordado es gold-plating.
- Se afina con el tiempo: si una verificación se repite, súmala a la rúbrica.
