# repo-templates

Biblioteca central de plantillas y procedimientos estándar para los repositorios de DavidGCalles. Un repo nuevo no empieza de cero: hereda los workflows de CI desde aquí (vía reusable workflows) y copia el resto de archivos base con el script de bootstrap.

## Documentación

- **[SOP.md](SOP.md)** — la norma completa: clasificación por atributos, tiers de exigencia, base común cross-repo, capas por lenguaje y tipo, rutinas automatizadas y alta de repos nuevos.

## Qué contiene (pendiente de poblar)

- **Reusable workflows** en `.github/workflows/`: CI por lenguaje (Python, Rust, Node), validación de Docker compose y rutinas de higiene (limpieza de branches, stale bot). Se consumen con `uses:` y se actualizan solos en todos los repos.
- **Plantillas de archivos**: LICENSE, .gitignore por lenguaje, templates de issue y PR, README base.
- **Labels estándar**: `labels.json` con el vocabulario común (bug, feature, infra, tech-debt, docs, exploration + blocked, parked, stale).
- **Scripts**: `bootstrap.sh` (alta de repo nuevo) y `sync.sh` (actualización de repos existentes). Pendientes de implementar.

## Cómo se usa

### Workflows (herencia automática)

En el repo nuevo, `.github/workflows/ci.yml`:

```yaml
name: CI
on: [push, pull_request]
jobs:
  ci:
    uses: DavidGCalles/repo-templates/.github/workflows/ci-python.yml@main
```

Al actualizar el workflow central, todos los repos que lo usan lo heredan en su siguiente push.

### Archivos base (copia con script)

```bash
./scripts/bootstrap.sh <owner>/<repo> <lenguaje> <tipo> <actividad>
```

Copia LICENSE, .gitignore, templates de issue/PR, crea los labels y activa la branch protection en `main`.

## Licencia

MIT — ver [LICENSE](LICENSE).
