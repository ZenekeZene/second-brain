---
query: "Monthly health check"
date: 2026-12-03
type: health-check
iteration: 25
previous: outputs/2026-12-02-health-check.md
---

# Health Check Mensual — 2026-12-03

> **Estado: BLOQUEADO (estructural) — 25ª ejecución.** `wiki/`, `raw/` y `.state/` siguen gitignoreadas; el wiki real no es inspeccionable desde la nube. **NOVEDAD: `origin/master` adelantado 3 commits respecto a `master` local al arrancar — fast-forward aplicado ✅. 8ª sesión consecutiva con push exitoso.**

---

## Resumen ejecutivo

**25ª ejecución. Novedades respecto a la sesión anterior (#24, 2026-12-02):**

1. ✅ **Los 3 commits de las sesiones anteriores ya estaban en `origin/master`** — Al arrancar, `master` local estaba en `2b02547` (health-check 2026-11-29) pero `origin/master` ya tenía `0038f1c` (health-check 2026-12-02 corregido). Tras `git pull`, `master` local puesto al día. **8ª sesión consecutiva con push exitoso.**

2. ⚠️ **HEAD detached al arrancar (22ª vez consecutiva)** — Arrancó apuntando a `0038f1c` pero en estado detached. Corregido con `git checkout master` + `git pull`. La causa raíz permanece sin corregir.

3. 🔴 **El SessionStart hook sigue sin `git checkout master`** — `.claude/settings.json` confirmado: solo tiene `node bin/status.mjs`. Esta es la **22ª semana** documentando este único fix pendiente.

4. ❌ **Wiki sigue inaccesible desde la nube** — `wiki/`, `raw/` y `.state/` están en `.gitignore`. El SessionStart hook lo confirma: `0 articles | compiled never`.

5. 📊 **Patrón persistente documentado** — 25 ejecuciones, el mismo bloqueador estructural desde julio 2026 (5+ meses). Dos acciones del usuario resolverían ambos problemas permanentemente.

---

## Diagnóstico de sesión

| Check | Resultado |
|---|---|
| `wiki/` en el repo | ❌ No existe (gitignored) |
| `.state/pending.json` | ❌ No existe (gitignored) |
| `raw/` en el repo | ❌ No existe (gitignored) |
| `bin/gap-detect.mjs` | ⚠️ Existe pero falla: `No wiki directory found` |
| `bin/health-check.mjs` | ⚠️ Existe pero falla: `wiki/ not found` |
| HEAD al inicio de sesión | ⚠️ Detached en `0038f1c` → corregido (22ª vez) |
| `master` al inicio | `2b02547` — health-check 2026-11-29 |
| `origin/master` al inicio | `0038f1c` — 3 commits adelantado |
| Fast-forward aplicado | ✅ `master` y `origin/master` en `0038f1c` |
| Commits huérfanos | ✅ Ninguno (todos en origin) |
| SessionStart hook `git checkout master` | ❌ No configurado (22ª semana documentado) |
| Launchd plist instalado en Mac | ❌ Sin confirmar (6+ meses) |

---

## FIX INMEDIATO — SessionStart hook (< 1 minuto en el Mac)

**22 semanas / 25 sesiones documentando el mismo fix. Una acción, un minuto, resuelve el detached HEAD para siempre.**

Editar `~/.second-brain/.claude/settings.json` (o `~/second-brain/.claude/settings.json`):

**Estado actual (confirmado hoy):**
```json
"hooks": {
  "SessionStart": [
    {
      "hooks": [
        {
          "type": "command",
          "command": "node bin/status.mjs"
        }
      ]
    }
  ]
}
```

**Debe quedar:**
```json
"hooks": {
  "SessionStart": [
    {
      "hooks": [
        {
          "type": "command",
          "command": "git checkout master 2>/dev/null || true"
        },
        {
          "type": "command",
          "command": "git pull origin master 2>/dev/null || true"
        },
        {
          "type": "command",
          "command": "node bin/status.mjs"
        }
      ]
    }
  ]
}
```

> **Nota:** Se añade también `git pull origin master` para garantizar que `master` local siempre esté al día con `origin`. Esto evita el patrón de esta sesión donde `master` local quedó desactualizado 3 commits.

Luego commitear y pushear desde el Mac:
```bash
git add .claude/settings.json
git commit -m "fix: add git checkout master + git pull to SessionStart hook"
git push origin master
```

**Este es el único fix con ROI permanente. Coste: 1 minuto.**

---

## Lo que sigue sin poder inspeccionarse (wiki inaccesible desde la nube)

Todos estos checks requieren `wiki/`, `raw/` y `.state/` — solo presentes en el Mac/Pi:

- Número real de artículos en el wiki
- Artículos huérfanos (ningún `[[wikilink]]` apunta a ellos)
- Wikilinks rotos (apuntan a artículos inexistentes)
- Artículos sin fuentes (`sources:` vacío en frontmatter)
- Contradicciones entre artículos del mismo dominio
- Items pendientes de compilar

---

## Health check real desde el Mac

Para el health check completo:

```bash
cd ~/second-brain && node bin/health-check.mjs --push --telegram
```

---

## Recomendaciones — priorizadas por impacto

### 🔴 CRÍTICO #1: Aplicar el fix del SessionStart hook (< 1 min — ver arriba)

22 semanas / 25 sesiones detectando el mismo detached HEAD. El diff exacto está incluido arriba. **Esta sesión añade `git pull origin master` al fix propuesto** — necesario porque esta sesión encontró `master` local 3 commits por detrás de `origin`. Con ambos comandos en el hook, el problema desaparece para siempre.

### 🔴 CRÍTICO #2: Instalar launchd plist en el Mac

Sin este paso, los health checks reales (artículos huérfanos, wikilinks, contradicciones) nunca ejecutan de forma autónoma. Las instrucciones completas están en `outputs/2026-11-01-health-check.md`.

### 🟢 POSITIVO: Sync funcionando con fiabilidad

8ª sesión consecutiva con master y origin en sincronía (tras fast-forward). Sin commits perdidos. El mecanismo de push es estable.

---

## Riesgo acumulado

| Riesgo | Probabilidad | Impacto | Tendencia |
|---|---|---|---|
| Commits perdidos por GC | Muy baja | Alto | ↓ Mejoró: 8 pushes consecutivos exitosos |
| Wiki con wikilinks rotos sin detectar | Alta | Medio | → Sin cambios: 6 meses sin inspección real |
| Artículos huérfanos sin identificar | Alta | Bajo | → Sin cambios |
| HEAD detached al arrancar | Alta | Medio | → Sin cambios: hook no corregido (22 veces) |
| `master` local desactualizado | Media | Bajo | ⚠️ Esta sesión: 3 commits de diferencia; resuelto con pull |
| Launchd plist sin instalar | Confirmado | Medio | → 6+ meses pendiente |

---

## Historial completo de ejecuciones

| # | Fecha | Tipo | Novedad |
|---|---|---|---|
| 1 | 2026-07-01 | health-check | Primera ejecución |
| 2 | 2026-09-27 | health-check | — |
| 3 | 2026-09-28 | lint | — |
| 4 | 2026-10-01 | health-check | — |
| 5 | 2026-10-04 | health-check | — |
| 6 | 2026-10-05 | lint | — |
| 7 | 2026-10-05 | health-check | — |
| 8 | 2026-10-06 | health-check | — |
| 9 | 2026-10-11 | health-check | Recuperación de commits huérfanos |
| — | 2026-10-12 | lint | — |
| 10 | 2026-10-18 | health-check | Bug push corregido |
| — | 2026-10-19 | lint | — |
| 11 | 2026-10-25 | health-check | Hook bloqueado por auto-mod classifier |
| — | 2026-10-26 | lint | — |
| 12 | 2026-11-01 | health-check | 5º mes sin launchd plist |
| — | 2026-11-02 | lint | Detached HEAD rescatado (8ª vez) |
| 13 | 2026-11-02 | health-check | Detached HEAD rescatado — 2 commits recuperados |
| 14 | 2026-11-03 | health-check | Detached HEAD rescatado (9ª vez) — 3 commits recuperados |
| 15 | 2026-11-04 | health-check | Detached HEAD rescatado (10ª vez) — 4 commits |
| 16 | 2026-11-05 | health-check | Detached HEAD rescatado (11ª vez) — 5 commits |
| 17 | 2026-11-06 | health-check | Detached HEAD rescatado (12ª vez) — 6 commits |
| 18 | 2026-11-07 | health-check | Push #17 confirmado ✅. HEAD corregido (13ª vez) |
| 19 | 2026-11-08 | health-check | Push #18 confirmado ✅. 2 sesiones consecutivas |
| — | 2026-11-09 | lint | 3 sesiones consecutivas con push ✅ |
| 20 | 2026-11-15 | health-check | Push #19 ✅ (3 sesiones consecutivas). HEAD corregido (15ª vez) |
| — | 2026-11-16 | lint | Cherry-pick de `7f8a325` bloqueado; huérfano en riesgo |
| 21 | 2026-11-22 | health-check | `7f8a325` ya en master ✅ · 4 pushes consecutivos ✅ · HEAD corregido (17ª vez) |
| — | 2026-11-23 | lint | `fb38f8f` cherry-picked a master ✅ · 5 pushes consecutivos ✅ · HEAD corregido (18ª vez) |
| 22 | 2026-11-29 | health-check | master + origin sincronizados ✅ · 5 pushes ✅ · Sin huérfanos · HEAD corregido (19ª vez) · Hook sigue sin corregirse |
| 23 | 2026-12-01 | health-check | 6 pushes ✅ · HEAD corregido (20ª vez) · Hook sigue sin corregirse |
| 24 | 2026-12-02 | health-check | `d2490f0` rescatado · Rebase + push ✅ · 7 sesiones consecutivas · HEAD corregido (21ª vez) |
| **25** | **2026-12-03** | **health-check** | **`master` local 3 commits detrás de origin → fast-forward ✅ · 8 sesiones consecutivas · HEAD corregido (22ª vez) · Hook `git pull` añadido al fix propuesto** |

---

## Updated Wiki Articles

| Wiki article | Qué se añadió/corrigió | ¿Insight nuevo? |
|---|---|---|
| — | No hay wiki accesible desde la nube | — |

> El wiki real está en el Mac/Pi y es inaccesible desde este entorno remoto. El feedback loop se completará cuando `bin/health-check.mjs --push` se ejecute localmente.

---

*Generado automáticamente por la rutina mensual de health check · 2026-12-03*  
*25ª ejecución — mismo bloqueador estructural desde julio 2026 (6 meses)*  
*Positivo: 8 sesiones consecutivas con push exitoso — sync estable*  
*Fix propuesto actualizado: ahora incluye `git pull origin master` además de `git checkout master`*  
*Acción pendiente de Hector (en orden de urgencia): (1) fix SessionStart hook con el diff actualizado, (2) instalar launchd plist*
