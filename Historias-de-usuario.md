# Historias de usuario y trazabilidad

Esta página centraliza la trazabilidad de las historias de usuario y entregables del proyecto. El tablero Kanban oficial es:

- [Proyecto Detección Imágenes (Kanban)](https://github.com/users/robertoalebaez-87/projects/2)

## US-17: Documentar el proyecto en la wiki del repositorio

**Como** equipo de proyecto, **quiero** documentar el proyecto en la wiki del repositorio de GitHub, **para** centralizar la guía de uso, la arquitectura y los entregables en un solo lugar accesible y navegable.

| Campo | Valor |
|---|---|
| Issue | [robertoalebaez-87/deteccion-imagenes-antifraude#37](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/issues/37) |
| SP (h) | 3 |
| Ticket | `TKT-17` |
| Prueba | `TST-17` |
| Gantt | `P03` |
| Tablero Kanban | [Proyecto Detección Imágenes](https://github.com/users/robertoalebaez-87/projects/2) |

### Criterios de aceptación y evidencia

| Criterio de aceptación | Evidencia en la wiki |
|---|---|
| Wiki del repositorio habilitada y accesible desde la URL pública del proyecto. | [Wiki](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/wiki) |
| Página de inicio con proyecto, propósito y enlaces principales. | [[Home|Inicio]] |
| Sección de instalación y ejecución (`uv sync`, `make serve`, credenciales iniciales). | [[Instalacion-y-ejecucion|Instalación y ejecución]] |
| Sección de arquitectura con referencia a `docs/arquitectura.html` y `docs/arquitectura-plataforma.md`. | [[Arquitectura|Arquitectura]] |
| Sección de historias de usuario / trazabilidad con enlace al tablero Kanban. | Esta página |
| Enlaces verificados y sin redirecciones rotas. | Verificación TST-17 registrada en el issue #37 |

**DoD:** código/documentación implementados, prueba ejecutada y aprobada (`TST-17`), revisión completada y documentación actualizada en el repositorio.

## Historias de la especificación de scoring

La especificación [specs/001-real-fake-scoring/spec.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/specs/001-real-fake-scoring/spec.md) define las historias base del MVP:

- **Obtener un score auditable de una imagen (P1):** evaluar una imagen y obtener score, etiqueta, versión del modelo y registro auditable.
- **Auditar el resultado de una evaluación (P2):** disponer de trazabilidad (hash, modelo, umbral, timestamp) para revisar cada evaluación.
- **Integrar la evaluación en un flujo de revisión (P3):** consumir el resultado desde CLI/API y priorizar la revisión humana.

## Trazabilidad y entregables

- Plan y tareas: [specs/001-real-fake-scoring/plan.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/specs/001-real-fake-scoring/plan.md) y [tasks.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/specs/001-real-fake-scoring/tasks.md).
- Documentación publicada: [GitHub Pages](https://robertoalebaez-87.github.io/deteccion-imagenes-antifraude/).
- Decisiones y alcance: [CONSTITUTION.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/CONSTITUTION.md).
- Seguridad: [Auditoría 2026-12-08](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/seguridad/2026-12-08-auditoria.md).
- QA forense: [Evaluación forense](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/qa/evaluacion-forense.md).

## Enlaces relacionados

- [[Home]]
- [[Arquitectura|Arquitectura]]
- [[Guia-de-uso|Guía de uso]]
