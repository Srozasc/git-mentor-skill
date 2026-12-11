# Revisión de PRs y Pre-PR Audit (D8)

Flujo analítico de solo lectura para auditar cambios antes de abrir un PR o revisar PRs de terceros/clientes en GitHub. **No usa el formato de "plan de comandos git"** salvo que luego el usuario decida aplicar cambios o ejecutar acciones sobre el repo.

---

## 1. Dos entradas, un mismo motor

| Entrada | Fuente de verdad | Cuándo delegar a subagente | Qué se hace con los fixes (Fase 4) |
|---|---|---|---|
| **Pre-PR (cambios propios)** | `git fetch origin` + `git diff origin/<base>...HEAD` (o `--cached` / working tree) + commits locales o descripción. *(En `solo`, combinar con la auditoría commit por commit de `references/profile-solo.md`)* | **Siempre** (elimina sesgo del autor) | Se pueden aplicar en la rama local si el usuario aprueba los hallazgos |
| **PR remoto (`gh pr`)** | `gh pr view <n> --json title,body,baseRefName,headRefName,files,commits` + `gh pr diff <n>` | Si el diff es mediano/grande o si el usuario/agente participó en la PR | Salen como reporte + prompts listos para el autor o para comentar (nunca postear sin OK explícito) |

---

## 2. Prioridad de reglas locales y credenciales

### Orden de prioridad de reglas del proyecto
1. `.git-mentor.md` en la raíz del repositorio (reglas compartidas del equipo/cliente).
2. Memoria en Engram (`git-mentor:project:{nombre}`).
3. Defaults de `git-mentor`.

> **Repos de clientes:** si las reglas son solo personales y el cliente no usa `.git-mentor.md`, guardarlas en Engram o ignorarlas en `.git/info/exclude` — nunca commitear archivos propios sin permiso.

### Declaración opcional de arquitectura
Si el proyecto sigue un estilo y límites de capas definidos, puede declararlos en `.git-mentor.md` o en Engram (`git-mentor:project:{nombre}`), por ejemplo:

```yaml
architecture:
  style: hexagonal # clean | layered | vertical-slice
  layers:
    domain: [] # no importa otras capas ni SDKs externos
    application: [domain]
    infrastructure: [application, domain]
```

Si no hay declaración explícita, la Fase 3 aplica el modo **baseline** de arquitectura limpia (criterios universales de bajo acoplamiento sin exigir carpetas o patrones que el repo no usa).

### Aislamiento de credenciales (clientes)
- **Git / SSH**: usar carpetas dedicadas con `includeIf` en `~/.gitconfig` (en Windows: `gitdir/i:C:/clientes/cliente-a/` con forward slashes y `/` final) apuntando a identidad y clave SSH propias.
- **GitHub CLI (`gh`)**: usar `GH_CONFIG_DIR` por cliente con ruta absoluta o `$HOME` (nunca `~` dentro de comillas, porque ni el shell ni `gh` lo expanden):
  - **Bash / Zsh**: `GH_CONFIG_DIR="$HOME/.config/gh-cliente-a" gh pr diff 42`
  - **PowerShell**: `$env:GH_CONFIG_DIR="$HOME\.config\gh-cliente-a"; gh pr diff 42`
  **Nunca** guardar tokens en Engram ni imprimir `GH_TOKEN` en comandos o reportes. Si la memoria del proyecto tiene `gh_config_dir`, debe ser una ruta absoluta para inyectarla de forma segura.

---

## 3. Paso 0 determinista (antes de revisar)

Antes de enviar el diff al subagente o analizarlo, cargar `references/pr-preflight.md` y ejecutar su bloque de **hechos** (solo lectura, cero dependencias):
1. Listar archivos tocados con `git diff --stat origin/<base>...HEAD` o `gh pr diff <n> --name-only`.
2. Excluir del diff principal los archivos que coincidan con la lista canónica de ruido de `references/pr-preflight.md` (Sección 2) para no quemar contexto. Reportarlos solo como *"archivos omitidos por ruido"*.
3. Registrar los hechos del preflight (rango, commits, módulos, formato de commits, candidatos a secretos, checks, specs aplicables, arquitectura declarada/baseline, guardia `.gitignore`). Si un comando falla, marcar ese dato `NO VERIFICADO` y continuar: nunca un `PASS` inventado.

> El preflight **no emite veredictos**: riesgo, esfuerzo, coherencia y severidad siguen siendo del revisor.

---

## 4. Delegación al subagente revisor (contexto limpio)

Al delegar con la herramienta de subagente del entorno (ej. `subagent_run` en Pi; si el agente anfitrión no soporta subagentes, ejecutar las mismas 4 fases inline manteniendo el filtro del Paso 0):
- **Entregar únicamente**:
  1. Intención (título/descripción de la PR o mensajes de commit/tarea).
  2. Diff filtrado (Paso 0), **completo** para los archivos revisables.
  3. Reglas aplicables (`.git-mentor.md` > Engram > defaults).
  4. Bloque de hechos del preflight (`references/pr-preflight.md`).
- **Permiso read-only sobre el repo**: el subagente puede leer archivos vecinos, tipos y callers para verificar contexto y evitar falsos positivos, pero **tiene prohibido editar archivos o ejecutar acciones destructivas**.

---

## 5. Flujo de revisión en 4 fases

### Fase 1 — Coherencia (Intención vs. Diff)
- Contrastar lo que promete la descripción de la PR (o el ticket/commits) contra lo que realmente hace el diff.
- Si existe un documento de cambio activo en `odd/tasks/<feature>.md` o `openspec/changes/<change>/` para esta rama/PR, usarlo como fuente de verdad de la intención (solo ese cambio puntual, nunca toda la carpeta).
- Marcar explícitamente: requisitos faltantes, cambios ocultos fuera de alcance (*scope creep* / funcionalidad no diseñada) o discrepancias entre título/descripción y código.

### Fase 2 — Agrupación por temas e impacto
- Agrupar los archivos cambiados por módulo o responsabilidad (no por orden alfabético).
- Estimar el **riesgo de merge** (`Bajo` | `Medio` | `Alto`) con justificación breve (superficie tocada, contratos públicos, migraciones, concurrencia, cobertura de tests).
- Estimar el **esfuerzo de revisión** (`1/5` a `5/5` + tiempo aproximado para un revisor humano) según complejidad y superficie del diff, usando las métricas del preflight como piso, no como veredicto.
- Incluir un diagrama Mermaid chico **solo si** el cambio cruza 3+ módulos o modifica flujos/contratos críticos.

### Fase 3 — Auditoría técnica, arquitectura y reglas locales
- Buscar: bugs lógicos, casos borde sin cubrir, problemas de seguridad (secretos, validación, permisos, inyección), regresiones y violaciones a las reglas locales.
- Si el repo usa `openspec/specs/`, contrastar los cambios contra las specs vivas **únicamente de los módulos tocados en el diff** (nunca volcar carpetas enteras ni historial) para detectar cambios técnicamente prolijos que alteran contratos o decisiones sin diseño previo.
- **Auditoría de arquitectura limpia** (según el modo reportado en el preflight):
  - **Con capas declaradas** (`.git-mentor.md` o Engram): verificar cruces de frontera prohibidos (imports/dependencias entre capas usando los hechos del preflight como pista), fugas de DTOs o modelos de infraestructura hacia el dominio, e instanciación directa de adaptadores concretos donde el repo usa puertos/interfaces, además de los 4 criterios base.
  - **Sin reglas explícitas (modo baseline):** auditar únicamente 4 invariantes universales (sin exigir carpetas o patrones que el proyecto no usa):
    1. *Lógica de negocio separada del transporte y el I/O:* evitar reglas de negocio o cálculos complejos dentro de handlers HTTP, componentes de UI, comandos CLI o queries.
    2. *Dependencias externas en los bordes:* evitar llamadas directas a DB, HTTP, filesystem, variables de entorno o SDKs mezcladas dentro de lógica pura cuando pueden inyectarse o encapsularse.
    3. *Fronteras de datos:* no usar payloads crudos de request ni filas directas de DB como modelo central de negocio, ni exponer estructuras internas sin validación/mapeo en el borde.
    4. *Cohesión práctica:* evitar funciones o módulos nuevos que mezclen parseo de entrada, reglas de negocio, persistencia y formateo de salida en un solo bloque.
- **Regla anti-ruido**: reportar solo hallazgos con **evidencia concreta** (`archivo:línea` + escenario de falla real, frontera violada o impacto en acoplamiento/testabilidad). En modo baseline, marcar como **Mayor** solo cuando acopla un módulo clave o impide testear la lógica sin infraestructura, y como **Menor** cuando es una mejora clara de separación. Evitar nitpicks cosméticos o pedidos de reestructuración de carpetas sin impacto.

### Fase 4 — Hallazgos accionables
Presentar los hallazgos ordenados por severidad:
- **Crítico** (bloqueante: bug seguro, vulnerabilidad, pérdida de datos, contrato roto)
- **Mayor** (alto riesgo: edge case probable, falta de test en lógica clave, violación de regla local o frontera de arquitectura importante)
- **Menor** (mejora clara sin riesgo de bloqueo)

Para cada hallazgo **Crítico** y **Mayor**, incluir:
1. Ubicación (`archivo:línea`) y explicación concreta del problema.
2. **Prompt exacto de corrección**, listo para copiar o ejecutar sobre ese archivo/función.

### Pre-merge Checks (resumen estructurado)
Cerrar el reporte con una tabla breve de estado:

| Check | Estado | Notas |
|---|---|---|
| Coherencia PR ↔ Diff | `PASS` / `FAIL` | — |
| Tests / Lint / Types | `PASS` / `FAIL` / `NO VERIFICADO` | Indicar qué corrió o qué falta |
| Revisión técnica / Bugs | `PASS` / `FAIL` | Hallazgos Críticos o Mayores de lógica/edge cases (0 bloqueantes = `PASS`) |
| Seguridad y secretos | `PASS` / `FAIL` | — |
| Arquitectura | `PASS` / `FAIL` / `N/A` | Declarada (`<origen>`) o baseline; `N/A` si no toca código ejecutable |
| Reglas locales | `PASS` / `FAIL` / `N/A` | `.git-mentor.md` / Engram |

---

## 6. Cierre según entrada

- **Pre-PR (cambios propios)**: preguntar si el usuario quiere aplicar alguno de los prompts de corrección en su rama local antes de abrir el PR.
- **PR remoto**: entregar el reporte y los prompts listos para el autor, y **ofrecer explícitamente la opción de publicar el comentario en el PR** (`gh pr comment <n> --body-file -` o `gh pr review <n> --comment --body-file -` por stdin para no dejar archivos temporales en el repo, inyectando `GH_CONFIG_DIR` si aplica). Si el usuario acepta:
  1. Redactar un comentario claro y colaborativo **siempre en español** (resumen + hallazgos con `archivo:línea` y prompts de corrección; opcionalmente apoyado en `comment-writer`).
  2. Mostrar el comando `gh` exacto junto al texto completo del comentario como vista previa y pedir **confirmación explícita** antes de publicarlo.

> **Regla incondicional:** **Nunca** publicar comentarios, aprobar ni mergear en GitHub sin confirmación explícita. El OK sobre la vista previa autoriza únicamente publicar ese comentario exacto.
