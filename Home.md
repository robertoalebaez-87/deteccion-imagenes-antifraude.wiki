# Detección de Imágenes Antifraude

Plataforma en Python que clasifica imágenes como **reales** o **falsas** (generadas o manipuladas) y entrega un **score auditable** para **priorizar la revisión humana** en procesos antifraude. No emite un veredicto automático: el analista conserva la decisión final.

> La fuente única de verdad del proyecto es [CONSTITUTION.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/CONSTITUTION.md).

## Propósito

- Detectar si una imagen es real o falsa y devolver un score en `[0, 1]` con metadatos, evidencia e historial auditable.
- Apoyar al equipo antifraude con casos, roles, explicabilidad, reportes y tableros operativos.
- Mantener la decisión final en manos humanas: el score prioriza la revisión, nunca bloquea ni sanciona automáticamente.

## Enlaces principales

| Recurso | Enlace |
|---|---|
| Repositorio | [robertoalebaez-87/deteccion-imagenes-antifraude](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude) |
| Documentación publicada | [GitHub Pages](https://robertoalebaez-87.github.io/deteccion-imagenes-antifraude/) |
| Diagrama de arquitectura | [arquitectura.html](https://robertoalebaez-87.github.io/deteccion-imagenes-antifraude/arquitectura.html) |
| Arquitectura por capas | [docs/arquitectura-plataforma.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/arquitectura-plataforma.md) |
| Tablero Kanban | [Proyecto Detección Imágenes](https://github.com/users/robertoalebaez-87/projects/2) |
| API local (Swagger) | [http://127.0.0.1:8000/api/docs](http://127.0.0.1:8000/api/docs) tras `make serve` |
| Guía de contribución | [CONTRIBUTING.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/CONTRIBUTING.md) |
| Política de seguridad | [SECURITY.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/SECURITY.md) |
| Registro de cambios | [CHANGELOG.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/CHANGELOG.md) |

## Qué incluye la plataforma

- Evaluación Real/Fake con el modelo local `king1oo1/deepfake-model` (respaldado por transformers/PyTorch) y salida con score, confianza, umbral y registro auditable.
- Respaldos opcionales *opt-in* para inferencia externa (MaaS) y OCR documental.
- Gestión de casos con ingesta de archivo o URL protegida contra SSRF, hash SHA-256, pHash, detección de duplicados y evidencia almacenada localmente.
- Roles diferenciados (Administrador, Soporte TI, Analista, Supervisor, Auditor) con clasificación humana obligatoria y validación final del auditor.
- Explicabilidad honesta con Grad-CAM, metadatos, señales forenses y detectores conectables.
- Tablero ejecutivo, analítica de calidad del modelo y de los revisores, reportes PDF/Excel/CSV, webhooks firmados y exportación SIEM.
- SPA vanilla servida por FastAPI, API REST documentada con OpenAPI y CLI `deteccion-imagenes-antifraude`.

## Inicio rápido

```bash
git clone git@github.com:robertoalebaez-87/deteccion-imagenes-antifraude.git
cd deteccion-imagenes-antifraude
uv sync
make serve
```

Abre [http://127.0.0.1:8000](http://127.0.0.1:8000) y usa las credenciales iniciales:

| Campo | Valor inicial |
|---|---|
| Correo | `admin@antifraude.local` |
| Contraseña | `Antifraude2026!` |

Cambia la contraseña en el primer ingreso. La administración de dependencias pasa siempre por `uv`; `pip` y `requirements.txt` están prohibidos.

## Navegación de la wiki

- [[Instalacion-y-ejecucion|Instalación y ejecución]]
- [[Arquitectura|Arquitectura]]
- [[Historias-de-usuario|Historias de usuario y trazabilidad]]
- [[Guia-de-uso|Guía de uso]]
- [[Modelo-y-evaluacion|Modelo y evaluación]]
- [[Seguridad-y-auditoria|Seguridad y auditoría]]
- [[Contribucion|Contribución]]

## Estado

MVP implementado y en calibración. Las métricas publicadas del modelo no se presentan como desempeño propio hasta contar con un conjunto de referencia representativo; consulta [[Modelo-y-evaluacion|Modelo y evaluación]].
