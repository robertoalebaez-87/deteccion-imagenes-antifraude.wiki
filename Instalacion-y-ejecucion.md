# Instalación y ejecución

## Requisitos previos

- [Python 3.13+](https://www.python.org/downloads/)
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/)
- [Git](https://git-scm.com/)

## Clonar e instalar

```bash
git clone git@github.com:robertoalebaez-87/deteccion-imagenes-antifraude.git
cd deteccion-imagenes-antifraude

uv sync
uv run pre-commit install
```

`make dev` agrupa la sincronización del entorno y la instalación de los hooks de pre-commit.

Extras opcionales:

```bash
uv sync --extra external   # respaldo MaaS (gradio-client)
uv sync --extra document   # OCR documental con RapidOCR/ONNX
```

> Regla del proyecto: toda gestión de dependencias y entornos pasa por `uv`. Está prohibido `pip` y `requirements.txt`.

## Verificar la instalación

```bash
make check   # Ruff (lint + formato) + pruebas
```

## Levantar la plataforma web

```bash
make serve              # http://127.0.0.1:8000
make serve PORT=8080    # otro puerto
make serve-dev          # con recarga automática
```

La primera ejecución crea la base SQLite en `.deteccion/`, aplica las migraciones y siembra la cuenta inicial:

| Campo | Valor inicial |
|---|---|
| Correo | `admin@antifraude.local` |
| Contraseña | `Antifraude2026!` |

La cuenta se crea solo si no existe y queda marcada con `must_change_password=true`; cambia la contraseña en el primer ingreso.

## Configuración

Copia `.env.example` como `.env` y ajusta las variables `DETECCION_*`; la aplicación carga el archivo automáticamente sin sobrescribir el entorno. Los datos locales (base de datos, evidencia y secreto JWT) viven en `.deteccion/`, ignorado por Git.

Referencia completa de variables y capas: [docs/arquitectura-plataforma.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/arquitectura-plataforma.md).

## Uso rápido de la CLI

```bash
uv run deteccion-imagenes-antifraude evaluate ./muestra.jpg
uv run deteccion-imagenes-antifraude evaluate ./muestra.png --format json
uv run deteccion-imagenes-antifraude evaluate ./muestra.webp --tau 0.7
```

La CLI devuelve un score auditable y registra la evaluación en `./.deteccion/audit.jsonl`. Guía completa: [docs/uso-cli.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/uso-cli.md).

## Pruebas

```bash
make test       # suite pytest sin E2E
make test-e2e   # Playwright + Chromium sobre la SPA
make test-e2e   # requiere: uv run playwright install chromium
```

## Enlaces relacionados

- [[Home]]
- [[Guia-de-uso|Guía de uso]]
- [[Arquitectura|Arquitectura]]
- [README del repositorio](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/README.md)
