# Arquitectura

La plataforma evoluciona el scoring Real/Fake hacia un producto operativo con casos auditables, revisión humana, explicabilidad, reportes y analítica. La fuente única de verdad es [CONSTITUTION.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/CONSTITUTION.md).

## Diagrama interactivo

- [Abrir el mapa de arquitectura publicado](https://robertoalebaez-87.github.io/deteccion-imagenes-antifraude/arquitectura.html) (HTML autocontenido generado con Archify).
- [Ver la arquitectura detallada por capas](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/arquitectura-plataforma.md) (`docs/arquitectura-plataforma.md`).

El diagrama también está disponible en el repositorio como `docs/arquitectura.html`, con su fuente versionada en `docs/arquitectura.json`.

## Capas

```text
api/            FastAPI: routers, DTOs, dependencias y errores HTTP
services/       Casos de uso y reglas de negocio
repositories/   Acceso a SQLite (SQL explícito)
domain/         Entidades, enums, permisos, errores y detectores (sin I/O)
infrastructure/ Almacenamiento de evidencia y correo SMTP
db/             Conexión, migraciones y esquema versionado
web/            SPA vanilla (HTML/CSS/JS)
container.py    Raíz de composición (inyección manual)
settings.py     Configuración de la plataforma
```

Reglas de dependencia:

- `api -> services -> repositories/domain`
- `services -> infrastructure`
- `domain` no importa FastAPI, SQLite ni servicios.
- Solo `container.py` construye implementaciones concretas.

## Flujo de un análisis

1. El cliente autenticado envía una imagen a `POST /api/analyze` (JPEG/PNG/WebP) con responsable obligatorio en `assigned_to`. La evidencia llega como archivo o como URL HTTP(s), nunca ambas.
2. Se validan tipo, tamaño y formato real; para URLs se aplica defensa anti-SSRF y límites de descarga.
3. Se evalúa con el modelo local (o evaluador inyectado) y se construye la explicación con las señales disponibles.
4. Se guarda la evidencia en `.deteccion/cases/{case_id}/` y se crea el caso con ID determinista `C-YYYYMMDD-HASH-AUDIT` en estado `in_review`.
5. Se auditan `case.created` y `case.assigned`; la respuesta incluye caso, registro, prioridad, explicación, metadatos y detecciones.

Estados del caso y validación final:

```text
pending -> in_review                       (asignación obligatoria del responsable)
in_review -> escalated | closed            (analista: escala con nota o clasifica y cierra)
escalated -> closed                        (supervisor: clasifica y cierra)
returned -> escalated | closed             (nueva revisión tras rechazo del auditor)
closed -> definitive | returned            (auditor: confirma o devuelve con motivo)
definitive -> in_review                    (reapertura, solo administración)
```

La clasificación humana (Real/Fake) es obligatoria al cerrar y se guarda separada del resultado del modelo. La decisión final siempre es humana.

## Persistencia y evidencia

- SQLite mediante `sqlite3`, sin ORM, con migraciones SQL versionadas en `db/migrations/`.
- Tablas principales: `users`, `cases`, `case_notes`, `audit_events`, `schema_migrations`, además de tablas de analítica y webhooks.
- El historial es append-only desde la aplicación; no se exponen endpoints de edición ni borrado del historial.
- La evidencia binaria no vive en la base: se almacena por caso y se sirve autenticada con `Cache-Control: private, no-store`.
- Cada caso registra `image_hash` (SHA-256), `perceptual_hash` (pHash), fuente, URL de origen y fechas de descarga/cierre.

## Roles

| Rol | Alcance |
|---|---|
| Administrador | Gestión completa: usuarios, configuración, casos, reportes, auditoría y reapertura. |
| Soporte TI | Carga imágenes, crea casos y asigna solo a analistas; no cierra ni valida. |
| Analista | Revisa su caso, clasifica Real/Fake, cierra o escala a supervisor con nota obligatoria. |
| Supervisor | Atiende escalaciones, clasifica, cierra, comenta, ajusta prioridad y reasigna. |
| Auditor | Autoridad final: confirma el cierre (definitivo) o lo devuelve con motivo. |

La matriz de permisos vive en `domain/permissions.py`; la API la aplica con `require(...)` y la SPA oculta acciones con la misma lista.

## Enlaces de referencia

- [Arquitectura de la plataforma (documento completo)](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/arquitectura-plataforma.md)
- [Diagrama interactivo](https://robertoalebaez-87.github.io/deteccion-imagenes-antifraude/arquitectura.html)
- [CONSTITUTION.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/CONSTITUTION.md)
- [Model card](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/model-card.md)
- [[Seguridad-y-auditoria|Seguridad y auditoría]]
- [[Home]]
