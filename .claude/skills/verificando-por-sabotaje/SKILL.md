---
name: verificando-por-sabotaje
description: "Cómo demostrar que una garantía o un aserto de verificación existen de verdad: deshacer la garantía a propósito en una copia del árbol y comprobar que la suite se pone en rojo, o forzar el escenario de fallo del aserto antes de publicarlo. Úsala al cerrar cada incremento (toda garantía nueva se sabotea antes del commit), al pasar un hallazgo de `resuelto` a `verificado` (la regla escalonada de AGENTS.md §2 exige la mutación que lo mata, escrita en su fila), al escribir o modificar cualquier comprobación que respalde un criterio, y cuando un juez o una revisión afirma que algo está protegido. Incluye el arnés reutilizable y las trampas conocidas (mutar siempre en una copia, mediciones no deterministas, guardas con falso negativo)."
allowed-tools: Read, Grep, Glob, Bash
---
# Skill: Verificando por sabotaje

> Una garantía que ninguna prueba puede romper es un comentario. La forma de saber cuál de
> las dos cosas es: **romperla a propósito y ver si la suite se entera.** Cuesta una corrida
> de la suite por mutación y es la diferencia entre creer y saber. Nació de dos proyectos reales que
> pagaron caro no tenerlo: garantías que ningún test rompía (cinco veces en uno), asertos
> que no podían fallar (tres veces en el otro, dos *después* de escrita la lección —saber
> la regla no la ejecuta; hace falta el paso mecánico—).

## Cuándo usarla

- **Al cerrar cada incremento**, antes del commit: cada garantía nueva se sabotea. No es
  opcional (`docs/convenciones.md` §Pruebas).
- **Al pasar un hallazgo de `resuelto` a `verificado`**: es la vía normal para
  remediaciones mecanizables (`AGENTS.md` §2). Quien resuelve **escribe en la fila la
  mutación que ahora muere**; quien verifica la re-ejecuta **y añade una que el autor no
  nombró**.
- **Al escribir o modificar cualquier comprobación que respalde un criterio** (asertos de
  un script de verificación, checks de la DoD, tests de propiedad): protocolo del aserto
  falsable, abajo.
- **Cuando alguien afirma que algo está protegido** —un juez, una nota de trazabilidad, un
  comentario en el código—. Esa afirmación es una hipótesis hasta que una mutación la mata.

## Pasos (sabotear una garantía)

1. **Escribe la mutación como texto**, no como intención: qué archivo, qué cadena exacta
   antes y qué cadena después. Si no puedes escribirla, no tienes una garantía: tienes una
   idea.
2. **Ponla en un spec JSON** y córrelo con el arnés (usa la suite del stack vía
   `scripts/check.sh`, o pásale otra con `--suite`):

   ```sh
   python .claude/skills/verificando-por-sabotaje/scripts/sabotear.py mutaciones.json
   ```

   ```json
   [{"label": "el filtro de frescura sobre la ventana",
     "file": "src/consolidar.py",
     "before": "if item.seen_at >= window_start:",
     "after":  "if True:"}]
   ```
3. **Lee el veredicto y el código de salida.** `DIES` es lo que buscas. `SURVIVES` es un
   hallazgo: la garantía no existe y hay que escribir la prueba que falta. **Si la suite completa
   tarda más de unos 10 s, acota con `--suite`:** el mismo comando de pruebas de la completa, con
   sus filtros y su entorno, limitado a los archivos de prueba que importan el archivo mutado o los
   módulos que lo consumen. Con la suite acotada, solo un `DIES` vale; todo otro veredicto
   (`SURVIVES`, `UNVERIFIED`, `INVALID`, `TIMEOUT`) se repite con la completa antes de contarlo,
   porque la acotada puede dejar fuera la prueba que mata o la que se rompe. Queda un caso abierto:
   un `DIES` acotado cuya completa habría dado `INVALID` (el mutante rompe un import que solo
   prueban archivos fuera del selector). `ANCHOR LOST`
   (el texto `before` ya no está), `MISSING` (el archivo no existe) y `ESCAPES` (la ruta sale
   de la copia, p. ej. un enlace simbólico) son mutaciones **no aplicadas**; `INVALID` (el
   mutante no compila o no importa: la suite se puso roja **por la razón equivocada**, no
   porque un test detectara el comportamiento), `TIMEOUT` y `UNVERIFIED` (la suite se puso
   roja pero su salida **no trae la firma de un aserto fallido** —`AssertionError`, `FAILED
   test…`, `not ok`, `Expected:`, el `Failed: DID NOT RAISE` de `pytest.raises`…—: un `exit 1` mudo, un parser que rechaza el mutante o
   un traceback genérico (`RuntimeError` de un helper, un error de preparación) no
   acreditan nada, porque no dicen que una prueba comprobó el comportamiento; cuenta la
   **causa terminal**, no el código fuente que el traceback cita: `assert helper()` en una
   línea citada no es un aserto fallido si lo que explotó fue el helper, y en una cadena
   (`raise … from`) cuenta la última excepción, no un `AssertionError` intermedio) son
   mutaciones **inválidas**. Todas se cuentan aparte, nunca como muertas, y el arnés sale
   con código **2**. `DIES` exige esa evidencia positiva: si tu runner imprime otra firma,
   pásala con `--kill-pattern`; `--trust-exit-code` acepta cualquier rojo y lo deja dicho
   en el resumen (es una decisión declarada, no un default). Cada `DIES` trae las últimas
   líneas de la salida de la suite: la evidencia de **por qué** se puso roja. Solo
   el código **0** (todas aplicadas, válidas y muertas) acredita; **1** = hay
   supervivientes; **2** = spec rancio, inseguro o inválido, arréglalo —no es un permiso
   para dar la garantía por buena—.
4. **Copia la mutación a la fila del hallazgo** en `docs/trazabilidad.md`, en la celda de
   resolución. Cuesta una línea y convierte tu convicción privada en un artefacto que otro
   re-ejecuta sin conocer tu sesión. **Anota al lado con qué suite corrió:** `suite: completa`,
   `suite: <selector>` si se acotó con `--suite`, o `suite: <selector> → completa` si hubo que
   ampliarla. Sin ese dato no se puede medir cuánto se acotan las pruebas al cambio
   (`docs/objetivos-del-metodo.md`, O3).

## Protocolo del aserto falsable (antes de publicar una comprobación)

1. **Escribe primero el escenario de fallo** que la comprobación debe distinguir: "si X se
   rompe, este valor cambia así". Si no puedes nombrarlo, la comprobación no verifica
   nada — no la publiques.
2. **Pregunta si el aserto es cierto por construcción.** Recorre quién produce el dato:
   ¿existe alguna rama del código capaz de generar el valor que lo haría fallar? Si
   ninguna sentencia puede producirlo, es tautológico.
3. **Hazlo fallar una vez antes de publicarlo.** Fuerza el caso (reduce la ventana, quita
   el filtro, inyecta la fila mala, rompe el módulo a propósito — en una copia) y confirma
   el rojo. Registra cómo lo forzaste: esa corrida es el artefacto de que la verificación
   verifica.
4. **Lee el mensaje de fallo en voz alta**, y escríbelo para los dos desenlaces: un
   mensaje de fallo que describe el éxito manda a buscar donde no está. Síntoma típico de
   aserto vacío: **la cifra interesante se imprime y el aserto comprueba otra.**

## Notas / trampas

- **Siempre en una copia, nunca en el árbol de trabajo.** Con varias revisiones en vuelo,
  una mutación sin commitear pone la suite en rojo para todos. El arnés copia solo y se
  niega a mutar a través de un enlace simbólico o de una ruta que salga de la copia; si
  escribes el tuyo, verifica el `cwd` antes de mutar. Y una instrucción de sabotaje sin
  decir **dónde** es una instrucción incompleta.
- **Entradas externas.** Las carpetas declaradas en la tabla de entradas externas de
  `docs/convenciones.md` (p. ej. el entorno virtual) se **enlazan** en cada copia, con las mismas
  reglas del `pre-commit`: ignoradas, sin versionados, sin instalación editable ni enlaces hacia el
  árbol original (ejecutarían código sin mutar). `--suite` se parte respetando comillas, sin shell.
- **Cada corrida va vigilada** (`scripts/suite.py` del repositorio REAL, nunca el de la copia): la
  base y cada mutante con el plazo común de `docs/convenciones.md` o `--timeout`. `TIMEOUT` es un
  vencimiento (el guardián terminó el grupo; si 30 s después sigue abierta, un respaldo pide
  `terminar` y espera, con un único margen de 40 s): nunca cuenta como detección. Si la corrida queda
  abierta, incompleta, no comprobable, bloqueada por otra, anidada o sin identificar (el lanzador no
  la registra en 45 s), el sabotaje **se detiene** (`STOPPED`, exit 2) sin arrancar otro mutante y
  sin enviar señales a nada cuya identidad no conoce. La carpeta de trabajo se **reclama** antes de
  lanzar nada: si hay que conservarla, `suite.py` la recupera sola cuando la ejecución cierre y el
  sabotaje y sus lanzadores hayan terminado. `SABOTAJE_RESPALDO="<tras>,<espera>,<identificación>"`
  acorta esos márgenes, solo para las pruebas del propio respaldo.
- **RAM: una suite a la vez.** La copia excluye dependencias, builds y todo `.env*`
  (salvo `.env.example`) y se niega por encima de `--max-mb` (500 por defecto; `--force`
  si sabes por qué). Las mutaciones corren en serie con pistas de un solo worker en el
  entorno (`SABOTAJE_SERIE=1` y los knobs comunes; `scripts/check.sh` debe respetarlas,
  ver `docs/convenciones.md` §Recursos). **Nunca** lances el sabotaje con otra suite, un
  mutation testing o un segundo subagente corriendo: dos suites en paralelo es como se
  queda sin memoria la máquina (lección aprendida a precio completo).
- **Una herramienta de medición se valida corriéndola dos veces y comparando:** si no da
  lo mismo, lo que mide no existe. Trampa conocida en Python: CPython valida el `.pyc`
  contra el mtime del fuente truncado a segundos, así que un bucle de mutación reutiliza
  bytecode viejo sin `PYTHONDONTWRITEBYTECODE=1` (el arnés ya lo pone). Otros stacks
  tienen sus cachés equivalentes: compruébalo.
- **Verificar contra un commit exige que lo verificado esté en el commit.** Pedir
  "verifícalo contra `git archive HEAD`" con la remediación sin commitear produce falsos
  negativos con aspecto de rigor. El arnés usa el árbol de trabajo por defecto;
  `--commit` cuando de verdad quieres el commit (el valor se resuelve con `git rev-parse`
  antes de ejecutar nada; si no nombra un commit, el arnés sale con 2). En ese modo aplica las **mismas
  exclusiones y el mismo tope** que en el árbol (poda tras extraer) y **avisa si el commit
  versiona un `.env`**: eso es un hallazgo de seguridad, no un detalle del arnés.
- **Las cachés de bytecode y de compilación mienten sobre un mutante.** Una mutación del mismo
  tamaño escrita en el mismo segundo que la corrida base deja intacta la clave `tamaño+mtime`
  de un `.pyc` (o de un build incremental): el runner ejecuta el código ORIGINAL y el mutante
  «sobrevive» sin haber corrido (medido en el piloto: `python3 -I` ignora
  `PYTHONDONTWRITEBYTECODE`). El arnés no copia cachés a la copia del mutante y adelanta el
  mtime del archivo mutado; si usas otro arnés, borra `__pycache__`/`build/` antes de cada
  corrida.
- **Con fallos previos declarados, el comparador decide.** Si `check.sh` envuelve
  `scripts/fallos_previos.py comprobar`, cuenta como muerte solo un `fallo NUEVO`, y el resumen dice si
  cayó por aserción o por una EXCEPCIÓN dentro de la prueba (puede ser el defecto; compruébalo). Una
  suite que no se completa (importación, recolección) es `INVALID`, y arreglar el fallo declarado no
  es una detección.
- **Un guarda con falso negativo es peor que uno ausente**, porque da permiso. Cuando un
  chequeo afirma algo sobre texto ("no hay `DELETE`"), sabotéalo con la forma que el
  lenguaje admite y tu regex no: palabra al final de la cláusula, otra indentación,
  mayúsculas. Y acota las aserciones sobre texto por la **estructura** (líneas, comas de
  nivel de tope), nunca por un número de caracteres.
- **Añade una mutación que el autor no nombró.** Es la cláusula que hace funcionar la
  regla escalonada: re-ejecutar solo lo que la fila dice es marcarse la tarea con el
  examen que uno eligió.
- **Trampa nueva → al reporte.** Si el sabotaje revela un obstáculo operativo nuevo (un
  caché que miente, un flag necesario, un entorno que se comporta distinto), repórtalo
  en la sección **Obstáculos** de tu veredicto: el principal lo suma a estas Notas o a
  `docs/convenciones.md`. La skill se afina con el uso; un obstáculo no reportado se
  redescubre a precio completo.
- **Lo que no es mecanizable no se sabotea, se declara.** Ninguna mutación mata "elegimos
  A sobre B". Ahí aplica la otra vía de `AGENTS.md` §2 (identidad o gate humano). Lo que
  **sí** puedes sabotear de un ADR son sus **opciones descartadas**: si implementar la
  opción rechazada deja la suite en verde, el ADR está sin proteger.
