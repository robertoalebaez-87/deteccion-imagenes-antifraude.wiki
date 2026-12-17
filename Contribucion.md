# Contribución

Guía completa: [CONTRIBUTING.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/CONTRIBUTING.md). Contexto para asistentes LLM: [AGENTS.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/AGENTS.md).

## Flujo de trabajo

1. Crea una rama descriptiva: `git checkout -b feat/nombre-corto`.
2. Desarrolla y verifica con `make check` (Ruff + formato + pruebas).
3. Commitea con [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `refactor:`, `style:`, `test:`, `chore:`.
4. Abre un Pull Request con la plantilla oficial y espera la CI en verde.
5. Actualiza `CONSTITUTION.md` y esta wiki cuando cambien arquitectura, stack o proceso.

## Reglas del proyecto

- Toda gestión de dependencias y entornos pasa por `uv`; están prohibidos `pip` y `requirements.txt`.
- Estilo impuesto por Ruff (`line-length = 100`, comillas dobles).
- Pruebas con `pytest` siguiendo el patrón AAA; pruebas E2E con Playwright + Chromium.
- No se suben datos reales ni secretos; las pruebas usan fixtures sintéticos.
- La salida del sistema es un score auditable: nunca acciones irreversibles automáticas.
- La explicación debe ser honesta y no inventar hallazgos.
- Los hooks de pre-commit no se saltan con `--no-verify`.

## Comandos útiles

```bash
make help       # objetivos disponibles
make dev        # entorno + hooks de pre-commit
make check      # lint + formato + pruebas
make test-e2e   # pruebas E2E de la SPA
make serve      # plataforma web local
```

## Enlaces relacionados

- [Código de conducta](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/CODE_OF_CONDUCT.md)
- [Plantilla de Pull Request](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/.github/pull_request_template.md)
- [[Home]]
- [[Historias-de-usuario|Historias de usuario y trazabilidad]]
