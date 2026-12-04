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

```bash
git fetch origin
git status --porcelain
git rev-list --left-right --count origin/<base>...HEAD
git log --oneline origin/<base>..HEAD
```

Hechos a extraer: working tree limpio o no; commits ahead/behind respecto de `origin/<base>`; lista de commits del PR.

---

## 2. Archivos tocados y filtro de ruido

```bash
git diff --name-only origin/<base>...HEAD
git diff --stat origin/<base>...HEAD
git diff --numstat origin/<base>...HEAD
```

- **Revisables**: todo archivo que no matchee los patrones de ruido.
- **Omitidos por ruido**: `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `*.lock`, `dist/`, `build/`, `*.snap`, `*.min.*`.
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

```bash
git log --format=%H%n%s%n%b%n--- origin/<base>..HEAD
```

Hechos a extraer por commit:

- **Conventional Commit**: `^(feat|fix|chore|docs|test|refactor|perf|build|ci)(\([a-z0-9._/-]+\))?!?: .+` y subject ≤ 72 chars sin punto final.
- **Subjects vagos bloqueados**: `WIP`, `update`, `fix` sin scope, `cambios`, `more`, `actualizar`, `tmp`, `debug`.
- **`Co-Authored-By`**: cualquier trailer de atribución de IA → violation (regla absoluta).
- **Idioma**: el del proyecto (`commit_language` en Engram, `en` por defecto). Hecho aproximado por stopwords; si es ambiguo, marcar `NO VERIFICADO`.

---

## 5. Candidatos a secretos (solo candidatos)

Sobre el diff sin contexto (`-U0`):

```bash
# Bash / Zsh
git diff -U0 --no-color origin/<base>...HEAD | grep -nE "(api[_-]?key|secret|token|password|passwd|private[_-]?key|BEGIN [A-Z ]*PRIVATE KEY|ghp_[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16})"
```

```powershell
# Windows PowerShell
git diff -U0 --no-color origin/<base>...HEAD | Select-String -Pattern "api[_-]?key|secret|token|password|passwd|private[_-]?key|BEGIN [A-Z ]*PRIVATE KEY|ghp_[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16}"
```

- El resultado es una **lista de candidatos**, nunca un veredicto: producen falsos positivos y falsos negativos.
- El revisor confirma cada candidato leyendo el archivo y su contexto.
- Si el pipe falla o no hay soporte, marcar `NO VERIFICADO` y seguir.

---

## 6. Checks ejecutables del proyecto

Si `.git-mentor.md` (o la memoria del proyecto) define comandos de verificación, ejecutarlos y registrar su exit code:

```yaml
checks:
  - npm test
  - npm run lint
  - npm run typecheck
```

Hechos a extraer: comando, exit code y resumen. Sin `checks` configurados → `NO VERIFICADO` (no asumir que pasó).

---

## 7. Specs y tareas aplicables (`openspec/` y `odd/`)

Solo si existen esas carpetas:

```bash
git diff --name-only origin/<base>...HEAD
git ls-files "openspec/specs/**" "openspec/changes/**" "odd/tasks/**"
```

Hechos a extraer:

- **Fase 1**: si algún `odd/tasks/<feature>.md` u `openspec/changes/<change>/` corresponde a la rama/PR, listar ese documento puntual.
- **Fase 3**: specs bajo `openspec/specs/` cuyo nombre o ruta se relacione con los módulos tocados en el diff.
- Si no hay coincidencia clara, registrar `sin spec aplicable` (no inventar la relación y no volcar carpetas enteras).

---

## 8. Guardia determinista de `.gitignore` (D7)

```bash
git ls-files --others --ignored --exclude-from="<skill>/references/audit.gitignore" --directory
git ls-files --cached --ignored --exclude-standard --exclude-from="<skill>/references/audit.gitignore"
```

Hechos a extraer: archivos expuestos o trackeados indebidamente (vacío = limpio).

---

## 9. Salida esperada del preflight

Un bloque de hechos, sin juicios, que se antepone al análisis del subagente:

```text
PREFLIGHT (hechos)
- Rango: origin/<base>...HEAD · commits: N · ahead/behind: X/Y · working tree: limpio|sucio
- Archivos: R revisables / O omitidos por ruido · líneas: +A / -B
- Módulos tocados: M (lista con archivos y líneas por módulo) · ratio tests/src: T%
- Commits: formato OK|violations · Co-Authored-By: 0|N · idioma: en|es|NO VERIFICADO
- Candidatos a secretos: K (lista archivo:línea) | NO VERIFICADO
- Checks: <comando>: PASS|FAIL|NO VERIFICADO
- Specs aplicables: <rutas> | sin spec aplicable
- Guardia .gitignore: limpia | <hallazgos>
```

Con esos hechos, el revisor ejecuta las Fases 1–4 de `references/pr-review.md` y completa la tabla de Pre-merge Checks. Si un hecho del preflight contradice lo que el revisor lee directamente en el repo, **gana la lectura directa**.
