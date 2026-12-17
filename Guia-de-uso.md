# Guía de uso

## Plataforma web

Con `make serve`, la SPA queda disponible en [http://127.0.0.1:8000](http://127.0.0.1:8000). La primera ejecución siembra la cuenta inicial `admin@antifraude.local` / `Antifraude2026!`; cámbiala al ingresar.

Vistas principales:

- **Tablero:** KPIs, actividad, semáforo de riesgo, distribución del score y casos recientes.
- **Analizar:** carga por archivo o URL (con vista previa y protección anti-SSRF), resultado con score, explicación, mapa de calor y acciones sobre el caso creado.
- **Casos:** bandeja filtrable, detalle por pestañas (resumen, explicación, detectores, metadatos, observaciones, historial), asignación y transiciones por rol.
- **Auditoría:** historial global filtrable con enlaces a los casos.
- **Equipo:** alta y edición de usuarios (solo administración).
- **Sistema:** salud, SMTP, roles, detectores y enlaces a Swagger/ReDoc.
- **Inteligencia (BI):** tableros multipágina (Resumen, Operación, Riesgo, Auditoría, Analítica IA, Casos y Tendencias) con filtros globales, tema claro/oscuro, drill-through, exportación PNG y reportes PDF/Excel/CSV.
- **Explorador:** búsqueda semántica local cuando el proveedor de embeddings está configurado.

## API REST

Documentación interactiva con la plataforma levantada:

- Swagger UI: [http://127.0.0.1:8000/api/docs](http://127.0.0.1:8000/api/docs)
- ReDoc: [http://127.0.0.1:8000/api/redoc](http://127.0.0.1:8000/api/redoc)
- OpenAPI: [http://127.0.0.1:8000/api/openapi.json](http://127.0.0.1:8000/api/openapi.json)

Endpoints relevantes:

| Método | Ruta | Propósito |
|---|---|---|
| POST | `/api/auth/login` | Iniciar sesión (cookie HttpOnly o Bearer). |
| POST | `/api/analyze` | Analizar una imagen (archivo o URL) y crear el caso con responsable obligatorio. |
| GET | `/api/cases` | Listar, filtrar y paginar casos. |
| GET | `/api/cases/{id}` | Detalle del caso con evidencia e historial. |
| POST | `/api/cases/{id}/status` | Transición de estado: escalar, clasificar/cerrar o reabrir. |
| POST | `/api/cases/{id}/validate` | Validación final del auditor: confirmar o devolver con motivo. |
| GET | `/api/cases/{id}/report` | Reporte PDF del caso. |
| GET | `/api/analytics/overview` | KPIs, distribuciones y colas de atención. |
| GET | `/api/v1/health` | Salud del contrato delgado v1. |
| POST | `/api/v1/predict` | Predicción esencial (`etiqueta`, `probabilidad`, `modelo`) reutilizando el flujo auditable. |

El contrato completo, permisos y variables de configuración están en [docs/arquitectura-plataforma.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/arquitectura-plataforma.md).

## CLI

```bash
uv run deteccion-imagenes-antifraude evaluate ./muestra.jpg
uv run deteccion-imagenes-antifraude evaluate ./muestra.png --format json
uv run deteccion-imagenes-antifraude evaluate ./muestra.webp --tau 0.7
```

Mantenimiento y trazabilidad:

```bash
uv run deteccion-imagenes-antifraude purge          # simula la purga por retención
uv run deteccion-imagenes-antifraude purge --apply  # elimina evidencias vencidas
uv run deteccion-imagenes-antifraude verify-audit   # verifica la cadena de hashes
uv run deteccion-imagenes-antifraude deliver-webhooks --limit 100
```

Guía completa de opciones, códigos de salida y configuración: [docs/uso-cli.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/uso-cli.md).

## Enlaces relacionados

- [[Instalacion-y-ejecucion|Instalación y ejecución]]
- [[Arquitectura|Arquitectura]]
- [[Modelo-y-evaluacion|Modelo y evaluación]]
- [[Seguridad-y-auditoria|Seguridad y auditoría]]
