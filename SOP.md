# Repo Hygiene SOP

SOP estándar para la higiene y consistencia de los repositorios GitHub de DavidGCalles. La regla rectora: **clasificar por atributos del repo, nunca por nombre**. Cuando se añada un repo nuevo a la biblioteca, se le asignan atributos y este SOP le aplica automáticamente; no hace falta modificar este documento.

## 1. Atributos de clasificación

Cada repo se clasifica en el momento de crearlo (o de adherirlo al SOP) asignándole un valor por cada atributo:

| Atributo | Valores posibles | Uso |
|---|---|---|
| `lenguaje` | `python`, `rust`, `javascript`, `typescript`, `astro`, `multi` | Decide qué workflow de CI se usa y qué `.gitignore` base se copia |
| `tipo` | `docker-stack`, `daemon`, `web-estatica`, `libreria`, `cli`, `privado` | Decide la capa adicional del proceso (validación de compose, build de imagen, deploy Pages, etc.) |
| `visibilidad` | `publico`, `privado` | Un repo privado nunca publica artefactos ni despliegues automáticos públicos; la higiene interna es igual |
| `actividad` | `flagship` (commits diarios), `activo` (semanal), `pausado` (meses), `abandonado` (sin commits >6 meses) | Decide el tier de exigencia y la frecuencia de las rutinas de mantenimiento |

Un repo puede tener varios valores de `lenguaje` (ej: `multi` para un stack Docker con front JS + back Python). El `tipo` es excluyente: un repo es de un solo tipo.

## 2. Tiers de exigencia según actividad

| Exigencia | flagship | activo | pausado | abandonado |
|---|---|---|---|---|
| CI/CD (lint + test + build) | obligatorio | obligatorio | básico (solo build) | no |
| Branch protection en `main` | sí (PR + review + checks) | sí | sí | no (archivar) |
| LICENSE | sí | sí | sí | sí (al archivar) |
| Templates de issue/PR | sí | sí | opcional | no |
| Limpieza automática de branches | semanal | mensual | trimestral | no |
| Stale bot (issues/PRs inactivos) | 30 días | 60 días | 90 días | no |
| README mínimo + docs | completo | básico | aviso de estado | aviso de archivado |
| Releases / tags en hitos | sí | opcional | no | no |

**Regla de degradación**: si un repo baja de actividad (ej: flagship → pausado), su tier baja. Si sube (pausado → activo), sube. El cambio de tier es una decisión humana, no automática.

## 3. Base común cross-repo (aplica a todos los tiers salvo abandonado)

Estas 6 prácticas son innegociables y da igual el lenguaje o el tipo:

1. **LICENSE**: mismo archivo en todos los repos públicos. Un repo público sin licencia es ambiguo legalmente. Al archivar un repo abandonado, se le añade licencia si no la tiene.
2. **`.gitignore`**: template por lenguaje principal + entradas comunes siempre presentes: `.env`, `.env.local`, `.venv/`, `__pycache__/`, `target/`, `node_modules/`, `dist/`, `.DS_Store`, `.idea/`, `.vscode/`. Nunca commitear secretos: si un `.env` se commiteó por error, se saca del histórico (`git filter-repo` o BFG) y se rota el secreto.
3. **README mínimo**: qué es el proyecto, cómo se arranca (quickstart), enlace a docs si existen, licencia. En repos abandonados basta con una línea de aviso de estado.
4. **Branch protection en `main`**: requiere pull request + al menos 1 review + status checks verdes antes de mergear. El merge siempre es manual (nunca lo hace un automatismo).
5. **Templates de issue y PR** en `.github/ISSUE_TEMPLATE/` y `.github/PULL_REQUEST_TEMPLATE.md`: mismos templates en todos los repos de tier flagship/activo.
6. **Labels estándar**: vocabulario fijo que se crea vía API o a mano en cada repo nuevo:
   - Tipo (uno por issue): `bug` (rojo `d73a4a`), `feature` (verde `0e8a16`), `infra` (azul `1d76db`), `tech-debt` (amarillo `fbca04`), `docs` (azul claro `c5def5`), `exploration` (morado `5319e7`)
   - Estado (combinables): `blocked` (negro `000000`), `parked` (gris `a2996e`), `stale` (gris `ededed`)
   - Los labels antiguos se preservan; los nuevos se añaden encima.

## 4. Capa por lenguaje

El CI se elige por el atributo `lenguaje`. Son workflows estándar que viven en este repo y se consumen vía reusable workflows:

- **`python`**: `ruff check`, `ruff format --check`, `mypy` (si el repo lo usa), `pytest` si existe carpeta `tests/`. En repos con Docker, validar también `docker compose config`.
- **`rust`**: `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, `cargo build --release`.
- **`javascript` / `typescript` / `astro`**: `npm ci`, `npm run lint` si existe, `npm run build`. En web estática con GitHub Pages, el workflow despliega automáticamente a Pages solo desde `main`.
- **`multi`**: se combinan los workflows de cada lenguaje presente. Si hay Docker, se valida el compose y se construyen las imágenes en la PR.

## 5. Capa por tipo de proyecto

Se suma a la capa de lenguaje según el atributo `tipo`:

| Tipo | Añadido al proceso |
|---|---|
| `docker-stack` | CI valida `docker compose config` (sintaxis) y hace build de las imágenes en cada PR. `.env.example` obligatorio en el repo; `.env` real siempre en `.gitignore`. Acceso a servicios internos vía `docker compose exec`, no puertos publicados en el host salvo los necesarios parametrizados por `.env`. |
| `daemon` | CI compila en release y corre los tests. Sin Docker. El binario resultante no se commitea. |
| `web-estatica` | CI = build del framework + despliegue automático a GitHub Pages solo desde `main`. Las PRs solo hacen build de validación, no despliegan. |
| `libreria` / `cli` | CI = lint + test + build del paquete. Publicación a registro (PyPI, crates.io, npm) manual, nunca automática desde main. |
| `privado` | Misma higiene interna que un repo público equivalente, pero sin despliegues públicos ni publicación de artefactos. |

## 6. Rutinas de mantenimiento automatizadas

El workflow `hygiene.yml` se consume en cada repo según su tier de actividad:

- **Limpieza de branches**: borra automáticamente las branches ya mergeadas que no sean `main` (semanal en flagship, mensual en activo, trimestral en pausado). Nunca borra branches con PR abierta sin mergear.
- **Stale bot**: marca como `stale` los issues y PRs sin actividad durante el umbral del tier (30/60/90 días). Si pasan 7 días más sin respuesta, cierra con comentario explicativo. Se puede reabrir.
- **Archivado propuesto**: si un repo no tiene commits durante 180 días, se propone archivarlo. El archivado es decisión humana: `Settings → Archive this repository`.

## 7. Alta de un repo nuevo en el SOP

1. Asignarle atributos (`lenguaje`, `tipo`, `visibilidad`, `actividad`).
2. Copiar LICENSE + `.gitignore` según lenguaje + README base.
3. Consumir los workflows vía `uses: DavidGCalles/repo-templates/.github/workflows/...@main`.
4. Crear los labels estándar (API o manual).
5. Activar branch protection en `main`.
6. Definir el tier según actividad y ajustar la frecuencia del workflow `hygiene.yml`.

## 8. Excepciones y override manual

- El SOP es la norma por defecto, pero se puede declarar una excepción explícita por repo (ej: "este repo no necesita CI porque es un spike de un día"). La excepción se anota en el README del repo.
- Ningún automatismo puede mergear PRs, pushear a `main`, o borrar ramas protegidas. El merge siempre es manual.
- Si un atributo cambia (ej: un repo pausado se reactiva), se actualiza el atributo y el tier se recalcula; no hace falta tocar este documento.
