# Objetivos del método

> Qué se quiere optimizar al trabajar con este método y dónde tiene límite su rigurosidad.
> Se lee al cerrar cada ciclo (Fase 5) y antes de proponer un cambio al método. No añade
> gates ni bloquea commits.

## Principio

La rigurosidad es un medio. Un control se mantiene mientras encuentre defectos que importan.
Cuando deja de rendir se revisa con evidencia de qué cobertura se conservaría, y solo entonces
se acota. El método se mide en cada cierre y se ajusta, como mucho, en una cosa por ciclo.

## Objetivos e indicadores

| # | Qué se optimiza | Indicador | Evento o denominador | Fuente |
|---|---|---|---|---|
| O1 | Que la persona vea y pruebe avances pronto | Horas y tokens de salida desde el commit `Ref: F1` hasta la primera entrega que la persona puede ejecutar | Un valor por ciclo | La línea `primera entrega ejecutable: <commit>` de la bitácora de `docs/plan.md`, escrita cuando ocurre, y `docs/MEMORIA.md` §Consumo |
| O2 | Que las pruebas sean las necesarias | Casos de prueba por garantía del plan de pruebas | Por incremento | Salida de la suite, plan de pruebas y el motivo de las altas en la bitácora |
| O3 | Que no se repita verificación equivalente y que las pruebas se acoten al cambio | (a) Corridas base repetidas sobre la misma huella por el mismo actor; (b) horas de suite base completa; (c) mutaciones verificadas con suite acotada sobre el total, y cuántas se ampliaron a la completa | Por incremento. La corrida propia del revisor, el `pre-commit` y la corrida final sobre el árbol sano son obligatorias y se cuentan aparte | `scripts/suite.py`, `docs/revisiones.log` y la suite anotada en cada fila de `docs/trazabilidad.md` |
| O4 | Que cada revisor rinda | Hallazgos confirmados por pasada, por rol y por tipo (defecto de comportamiento, carencia de garantía, incumplimiento del método) | Pasadas del rol en el ciclo | Recibos y `docs/trazabilidad.md`: el revisor empieza la Descripción de cada fila con su tipo, `[comportamiento]`, `[garantía]` o `[método]` |
| O5 | Que el costo sea proporcional al cambio | Tokens de salida de las líneas de consumo del incremento con propósito `ejecución`, frente a líneas cambiadas del producto (sin pruebas ni `docs/`); la lectura de caché al lado, sin sumarla | Por incremento; uno sin líneas de producto se reporta aparte | `docs/MEMORIA.md` §Consumo y `git diff --stat` |
| O6 | Que la persona entienda qué decide | Gates cuya primera respuesta es una decisión y no una petición de aclaración | Gates del ciclo | La línea `gate <fase o incremento>: decisión` o `gate <…>: aclaración` de la bitácora de `docs/plan.md`, que el agente escribe al recibir la primera respuesta de la persona |
| O7 | Que el rastro sea proporcional al trabajo | Porcentaje de las líneas commiteadas del ciclo que son rastro (`docs/` y `README.md`, sin los archivos que trae la plantilla), al lado de los de producto y pruebas | Un valor por ciclo; sin umbral hasta tener dos ciclos comparables | `git log --numstat` del ciclo |

Que el trabajo se pueda retomar, también con otro modelo, no se mide: es una regla
(`AGENTS.md` §0). `docs/estado.md` conserva el próximo paso y lo pendiente en frases completas, y
`scripts/check_docs.sh` comprueba que las dos partes existan; su contenido lo juzga quien retoma.

## Cómo se usa en el cierre

- La retrospectiva de la Fase 5 reporta O3, O4, O5 y O7; los demás, cuando haya dato.
- Si un indicador no se puede calcular como está definido, se anota **«sin dato»** y qué
  registro falta. Un sustituto solo va en la nota, marcado como tal, y no se compara entre
  ciclos. Ningún «sin dato» bloquea el cierre.
- Se compara con el ciclo anterior solo sobre un alcance equivalente: el mismo tipo de
  incrementos y la misma fuente de consumo.
- El cierre deja como mucho un ajuste al método, con su mecanismo (`AGENTS.md` §7).

## Límites de la rigurosidad

- **Control que no falla:** si un rol acumula diez PASA seguidos sin FALLA en un ciclo, el
  cierre lo señala. Es un disparador para revisar una muestra de esas pasadas, no para
  recortar el control. El diez es un valor inicial, sin dato que lo respalde.
- **Ciclo que no avanza:** tres intentos sobre el mismo problema sin avance verificable
  obligan a parar y preguntar (`AGENTS.md` §3).
- **Hallazgo sin anclaje:** un hallazgo bloquea si protege un criterio acordado, una garantía
  prometida o una exigencia de la Definición de Hecho; lo demás es sugerencia (`AGENTS.md`
  §4 y §9). No alcanza a los hallazgos de seguridad, que se rigen por su propia rúbrica.

## Lo que no se sacrifica

Revisión independiente antes del commit, revisión de conjunto en hitos y Fase 4, verificación
independiente de garantías, disparadores de seguridad, verificación sobre datos reales,
vigencia del recibo y aprobación humana entre fases.
