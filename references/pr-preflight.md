# Preflight determinista de revisión de PRs (D9)

Bloque de **hechos verificables** que se ejecuta **antes** de las 4 fases de `references/pr-review.md`.
Reglas:

- **Solo lectura**: nunca escribe en el repo, nunca toca el índice, nunca publica nada.
- **Cero dependencias externas**: solo `git` (y `gh` en la entrada de PR remoto). Sin Bash scripts, Node ni Python.
- **No emite veredictos**: devuelve datos. La coherencia, el riesgo, el esfuerzo y la severidad siguen siendo del subagente revisor.
- **Degradación elegante**: si un comando falla o el entorno no lo permite, ese dato se marca `NO VERIFICADO` y la revisión continúa. **Nunca** un `PASS` inventado.

`<base>` es la rama destino del PR (`main`, `develop`, etc.). En PR remoto, reemplazar los comandos `git` por su equivalente `gh` indicado en cada sección.

---

## 1. Rango real y sincronización

**Pre-PR local:**

```bash
git fetch origin
git status --porcelain
git rev-list --left-right --count HEAD...origin/<base>
git log --oneline origin/<base>..HEAD
```

- En `git rev-list --left-right --count HEAD...origin/<base>`: columna 1 = `ahead`, columna 2 = `behind`.
- Si `git fetch origin` falla (sin red o remoto inaccesible), registrar `origin/<base>: posiblemente desactualizado (fetch falló)` y continuar sin inventar `PASS`.

**PR remoto (`gh pr`, inyectando `GH_CONFIG_DIR` si aplica):**

```bash
gh pr view <n> --json baseRefName,headRefName,commits,mergeStateStatus
```

- En PR remoto, `working tree` y `ahead/behind` local se registran como `N/A (PR remoto)` (usar `mergeStateStatus` para estado de merge).

---

## 2. Archivos tocados y filtro de ruido

**Pre-PR local:**

```bash
git diff --name-only origin/<base>...HEAD
git diff --stat origin/<base>...HEAD
git diff --numstat origin/<base>...HEAD
```

**PR remoto:**

```bash
gh pr view <n> --json files
gh pr diff <n> --name-only
```

- **Revisables**: todo archivo que no matchee los patrones de ruido.
- **Omitidos por ruido** *(lista canónica)*: `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `*.lock`, `dist/`, `build/`, `*.snap`, `*.min.*`.
- Hechos a extraer: cantidad de archivos revisables/omitidos, y líneas `+`/`-` por archivo.

> El diff **completo** de los archivos revisables es el que se entrega al subagente. El preflight no resume ni interpreta el contenido del diff.

---

## 3. Métricas por módulo (hechos, no agrupación final)

A partir de `--name-only` y `--numstat`, calcular por prefijo de ruta (primer o segundo segmento según el repo):

- cantidad de archivos y líneas `+`/`-` por módulo;
- cantidad de módulos distintos tocados;
- ratio tests vs. código de producción (archivos bajo `test/`, `tests/`, `__tests__/`, `*.test.*`, `*.spec.*`).

Estos números son **insumo** de la Fase 2; la agrupación temática, el riesgo de merge y el esfuerzo de revisión los define el revisor.

---

## 4. Commits: formato, atribución e idioma

**Pre-PR local:**

```bash
# Formato Conventional Commits (excluir merge commits)
git log --no-merges --format=%H%n%s%n%b%n--- origin/<base>..HEAD

# Atribución IA (incluye merge commits: regla absoluta)
git log --format=%H%n%s%n%b%n--- origin/<base>..HEAD
```

**PR remoto:** inspeccionar el arreglo `commits` devuelto por `gh pr view <n> --json commits` (nota: `gh pr view` no expone `parents`, por lo que excluir merges ahí es heurístico por título `^Merge ` o requiere `gh api repos/{owner}/{repo}/pulls/<n>/commits` mirando `parents.length > 1`; auditar **todos** para `Co-Authored-By`).

Hechos a extraer por commit:

- **Conventional Commit**: `^(feat|fix|chore|docs|test|refactor|perf|build|ci)(\([a-z0-9._/-]+\))?!?: .+` y subject ≤ 72 chars sin punto final.
- **Subjects vagos bloqueados**: `WIP`, `update`, `fix` sin scope, `cambios`, `more`, `actualizar`, `tmp`, `debug`.
- **`Co-Authored-By`**: cualquier trailer de atribución de IA → violation (regla absoluta).
- **Idioma**: el del proyecto (`commit_language` en Engram, `en` por defecto). Hecho aproximado por stopwords; si es ambiguo, marcar `NO VERIFICADO`.

---

## 5. Candidatos a secretos (solo candidatos)

Separar la **detección** de la **resolución de `archivo:línea`** para no romper el exit code `0/1` ni confundir números de línea del stream del diff con líneas reales del archivo:

```bash
# 1) Pre-PR local: acotar archivos que realmente matchean el patrón (exit 0 = sin error)
git diff -i -G"(api[_-]?key|secret|token|password|passwd|private[_-]?key|BEGIN [A-Z ]*PRIVATE KEY|ghp_[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16})" --name-only origin/<base>...HEAD

# 2) PR remoto (o sobre el texto ya guardado de git diff -U0 --no-color): verificar exit code del diff primero
# Filtrar SOLO contra el patrón de secretos (sin headers diff --git/@@ y sin -n):
grep -iE "(api[_-]?key|secret|token|password|passwd|private[_-]?key|BEGIN [A-Z ]*PRIVATE KEY|ghp_[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16})"
```

```powershell
# Windows PowerShell (verificar $LASTEXITCODE -eq 0 tras git diff / gh pr diff; Select-String ya es case-insensitive)
$matches = $diffOut | Select-String -Pattern "api[_-]?key|secret|token|password|passwd|private[_-]?key|BEGIN [A-Z ]*PRIVATE KEY|ghp_[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16}"
```

- En Bash, `grep -iE` devuelve `0` (hay candidatos), `1` (0 candidatos) o `>=2` (error → `NO VERIFICADO`).
- **Resolución de `archivo:línea`:** solo para los archivos que efectivamente matchearon, obtener el `archivo:línea` real leyendo el archivo (`git grep -niE` en local o el hunk `@@` correspondiente en `gh pr diff <n>`), nunca usando el número de línea del stream `grep -n`.
- El resultado es una **lista de candidatos**, nunca un veredicto: producen falsos positivos y falsos negativos.
- El revisor confirma cada candidato leyendo el archivo y su contexto.

---

## 6. Checks ejecutables del proyecto

- **Pre-PR local:** ejecutar `checks:` **únicamente** desde configuración local confiable (memoria en Engram o `.git-mentor.md` de la rama base, nunca desde un archivo modificado por un PR sin revisar) y registrar comando y exit code:

```yaml
checks:
  - npm test
  - npm run lint
  - npm run typecheck
```

- **PR remoto:** **nunca** ejecutar comandos `checks:` locales sobre código de un PR remoto. Consultar únicamente `gh pr checks <n>` (si existe CI configurado) o marcar `NO VERIFICADO`.
- Sin `checks` configurados ni CI en el PR → `NO VERIFICADO` (no asumir `PASS`).

---

## 7. Specs y tareas aplicables (`openspec/` y `odd/`)

- **Pre-PR local** (solo si existen esas carpetas):

```bash
git diff --name-only origin/<base>...HEAD
git ls-files "openspec/specs/**" "openspec/changes/**" "odd/tasks/**"
```

- **PR remoto:** usar `gh pr diff <n> --name-only` para identificar módulos tocados. Si el repo local no tiene checkout de la rama del PR, marcar `N/A (PR remoto)` / `NO VERIFICADO` para specs locales no verificables.
- **Fase 1**: si algún `odd/tasks/<feature>.md` u `openspec/changes/<change>/` corresponde a la rama/PR, listar ese documento puntual.
- **Fase 3**: specs bajo `openspec/specs/` cuyo nombre o ruta se relacione con los módulos tocados en el diff.
- Si no hay coincidencia clara, registrar `sin spec aplicable` (no inventar la relación y no volcar carpetas enteras).

---

## 8. Guardia determinista de `.gitignore` (D7)

- **Pre-PR local:**

```bash
# 1. Untracked sospechosos según el diccionario estático
git ls-files --others --ignored --exclude-from="<skill>/references/audit.gitignore" --directory

# 2. Si (1) devolvió rutas y existe .gitignore: filtrar cuáles siguen expuestas (solo líneas con `::`)
git check-ignore -n -v -- <rutas-de-1>

# 3. Archivos ya trackeados que violan .gitignore o audit.gitignore (siempre son hallazgos)
git ls-files --cached --ignored --exclude-standard --exclude-from="<skill>/references/audit.gitignore"
```

*(Sin `.gitignore` en el repo, todas las rutas devueltas por (1) cuentan como expuestas).*

- **PR remoto:** marcar `N/A (PR remoto)` / `NO VERIFICADO` (nunca reportar el working tree local como limpio para un PR remoto).

---

## 9. Arquitectura y límites declarados

- **Detección de reglas:** verificar si `.git-mentor.md` (en la rama base o raíz local confiable, nunca desde una modificación sin revisar del propio PR) o la memoria de Engram (`git-mentor:project:{nombre}`) declaran una sección de arquitectura/capas.
  - Si existe declaración → registrar `declarada (.git-mentor.md)` o `declarada (Engram)`.
  - Si no existe → registrar `baseline (sin reglas explícitas)`.
- **Hecho adicional cuando es `declarada`:** extraer las líneas de importación agregadas en el diff de archivos revisables para darle evidencia rápida de cruces de frontera al revisor (sin interpretarlas como violación):

```bash
# Pre-PR local (ajustar patrón al lenguaje del repo si hace falta)
git diff -U0 --no-color origin/<base>...HEAD -- <archivos-revisables> | grep -E "^\+[^+].*\b(import|require|from|use)\b"
```

```powershell
# Windows PowerShell (o sobre la salida de gh pr diff <n> en PR remoto)
$diffOut | Select-String -Pattern "^\+[^+].*\b(import|require|from|use)\b"
```

- Si el comando falla o el diff no está disponible, marcar `NO VERIFICADO` y continuar.

---

## 10. Salida esperada del preflight

Un bloque de hechos, sin juicios, que se antepone al análisis del subagente:

```text
PREFLIGHT (hechos)
- Rango: origin/<base>...HEAD | <baseRefName>...<headRefName> · commits: N · ahead/behind: X/Y | mergeStateStatus: <estado> (PR remoto) · working tree: limpio|sucio|N/A (PR remoto)
- Archivos: R revisables / O omitidos por ruido · líneas: +A / -B
- Módulos tocados: M (lista con archivos y líneas por módulo) · ratio tests/src: T%
- Commits: formato OK|violations · Co-Authored-By: 0|N · idioma: en|es|NO VERIFICADO
- Candidatos a secretos: K (lista archivo:línea) | NO VERIFICADO
- Checks: <comando|gh pr checks>: PASS|FAIL|NO VERIFICADO
- Specs aplicables: <rutas> | sin spec aplicable | N/A (PR remoto)
- Arquitectura: declarada (<origen>) | baseline (sin reglas explícitas) [· imports agregados si aplica]
- Guardia .gitignore: limpia | <hallazgos> | N/A (PR remoto)
```

Con esos hechos, el revisor ejecuta las Fases 1–4 de `references/pr-review.md` y completa la tabla de Pre-merge Checks. Si un hecho del preflight contradice lo que el revisor lee directamente en el repo, **gana la lectura directa**.
