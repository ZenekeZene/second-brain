---
query: "Monthly health check"
date: 2026-12-07
type: health-check
iteration: 28
previous: outputs/2026-12-05-health-check.md
---

# Health Check Mensual — 2026-12-07

> **Estado: BLOQUEADO (estructural) — 28ª ejecución.** `wiki/`, `raw/` y `.state/` siguen gitignoreadas; el wiki real no es inspeccionable desde la nube. **Esta sesión: `master` y `origin/master` ya sincronizados ✅. HEAD detached corregido (25ª vez). Commit de lint 2026-12-07 rescatado de HEAD detached y cherry-pickeado a master.**

---

## Resumen ejecutivo

**28ª ejecución. Novedades respecto a la sesión anterior (#27, 2026-12-05):**

1. ⚠️ **HEAD detached al arrancar (25ª vez consecutiva)** — Esta vez con una particularidad: HEAD apuntaba a `9169502` (lint 2026-12-07), que estaba 1 commit por delante de `master` local. El lint de hoy creó un commit en un HEAD detached, dejándolo huérfano. Corregido: `git checkout master` + `git cherry-pick 9169502`. **Commit rescatado y en master.**

2. ✅ **`master` local ya estaba al día con `origin/master`** — Al arrancar, `master` local apuntaba a `3cb1070` (health-check 2026-12-05) = mismo commit que `origin/master`. **11ª sesión con sincronía al arrancar.**

3. 🔴 **El SessionStart hook sigue sin `git checkout master` ni `git pull`** — Documentado desde la sesión #3. **25ª semana** sin corregir. Es el único fix que rompe el ciclo perpetuo de commits huérfanos.

4. ❌ **Wiki sigue inaccesible desde la nube** — `wiki/`, `raw/` y `.state/` están en `.gitignore`. El SessionStart hook lo confirma: `0 articles | compiled never`.

5. ⚠️ **Patrón nuevo detectado**: el lint y el health check de hoy se dispararon en la misma sesión (dos scheduled tasks distintos), pero el lint creó su commit en un HEAD detached que el health check luego rescató. Este race condition es consecuencia directa del hook sin corregir.

---

## Diagnóstico de sesión

| Check | Resultado |
|---|---|
| `wiki/` en el repo | ❌ No existe (gitignored) |
| `.state/pending.json` | ❌ No existe (gitignored) |
| `raw/` en el repo | ❌ No existe (gitignored) |
| `bin/gap-detect.mjs` | ⚠️ Falla: `No wiki directory found` |
| HEAD al inicio de sesión | ⚠️ Detached en `9169502` → corregido (25ª vez) |
| Commit lint huérfano | ⚠️ `9169502` rescatado con cherry-pick ✅ |
| `master` local al inicio | `3cb1070` — health-check 2026-12-05 |
| `origin/master` al inicio | `3cb1070` — mismo commit ✅ |
| Fast-forward necesario | No — ya sincronizados |
| SessionStart hook `git checkout master` | ❌ No configurado (25ª semana documentado) |
| SessionStart hook `git pull` | ❌ No configurado |
| Launchd plist instalado en Mac | ❌ Sin confirmar (6+ meses) |

---

## FIX INMEDIATO — SessionStart hook (< 1 minuto en el Mac)

**25 semanas / 28 sesiones documentando el mismo fix. Ahora con consecuencias más visibles: hoy el lint creó un commit huérfano porque arrancó en HEAD detached.**

Editar `~/.second-brain/.claude/settings.json` (o `~/second-brain/.claude/settings.json`):

**Estado actual (confirmado múltiples sesiones):**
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

25 semanas / 28 sesiones detectando el mismo detached HEAD. Hoy con consecuencia visible: el commit de lint quedó huérfano. **El ciclo se rompe con un cambio de 3 líneas en settings.json.**

### 🔴 CRÍTICO #2: Instalar launchd plist en el Mac

Sin este paso, los health checks reales (artículos huérfanos, wikilinks, contradicciones) nunca ejecutan de forma autónoma. Las instrucciones completas están en `outputs/2026-11-01-health-check.md`.

### 🟢 POSITIVO: Sync funcionando con fiabilidad

11ª sesión consecutiva con master y origin en sincronía al arrancar. El commit de lint fue rescatado sin pérdida de datos.

---

## Riesgo acumulado

| Riesgo | Probabilidad | Impacto | Tendencia |
|---|---|---|---|
| Commits perdidos por race condition lint+health | Media | Alto | ↑ Nuevo: hoy ocurrió |
| Wiki con wikilinks rotos sin detectar | Alta | Medio | → Sin cambios: 6 meses sin inspección real |
| Artículos huérfanos sin identificar | Alta | Bajo | → Sin cambios |
| HEAD detached al arrancar | Alta | Medio | → Sin cambios: hook no corregido (25 veces) |
| `master` local desactualizado | Baja | Bajo | ↓ Mejoró: sincronizado 11 sesiones consecutivas |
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
| 22 | 2026-11-29 | health-check | master + origin sincronizados ✅ · 5 pushes ✅ · Sin huérfanos · HEAD corregido (19ª vez) |
| 23 | 2026-12-01 | health-check | 6 pushes ✅ · HEAD corregido (20ª vez) |
| 24 | 2026-12-02 | health-check | `d2490f0` rescatado · Rebase + push ✅ · 7 sesiones consecutivas · HEAD corregido (21ª vez) |
| 25 | 2026-12-03 | health-check | `master` local 3 commits detrás de origin → fast-forward ✅ · 8 sesiones consecutivas · HEAD corregido (22ª vez) |
| 26 | 2026-12-04 | health-check | master + origin ya sincronizados al arrancar ✅ · 9 sesiones consecutivas · HEAD corregido (23ª vez) |
| 27 | 2026-12-05 | health-check | master + origin ya sincronizados al arrancar ✅ · 10 sesiones consecutivas · HEAD corregido (24ª vez) |
| — | 2026-12-07 | lint | Commit huérfano en HEAD detached — rescatado por health-check |
| **28** | **2026-12-07** | **health-check** | **Commit lint rescatado (cherry-pick) ✅ · 11 sesiones consecutivas · HEAD corregido (25ª vez) · Nuevo riesgo: race condition lint+health en HEAD detached** |

---

## Updated Wiki Articles

| Wiki article | Qué se añadió/corrigió | ¿Insight nuevo? |
|---|---|---|
| — | No hay wiki accesible desde la nube | — |

> El wiki real está en el Mac/Pi y es inaccesible desde este entorno remoto.

---

*Generado automáticamente por la rutina mensual de health check · 2026-12-07*  
*28ª ejecución — mismo bloqueador estructural desde julio 2026 (6 meses)*  
*Positivo: 11 sesiones consecutivas con push exitoso — sync estable*  
*Nuevo riesgo: race condition cuando lint y health-check corren el mismo día en HEAD detached*  
*Acción pendiente de Hector (en orden de urgencia): (1) fix SessionStart hook, (2) instalar launchd plist*
