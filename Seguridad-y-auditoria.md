# Seguridad y auditoría

La plataforma aplica controles verificables y mantiene la decisión final en manos humanas. El informe completo de riesgos, hallazgos y remediación está en [docs/seguridad/2026-12-08-auditoria.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/seguridad/2026-12-08-auditoria.md).

## Controles principales

- Contraseñas con `scrypt` y salt por usuario; política mínima de 10 caracteres con letra y número.
- Sesión JWT HS256 en cookie `HttpOnly`, `SameSite=Lax`, con `Secure` configurable; bloqueo temporal por intentos fallidos y rate limiting.
- Permisos centralizados en `domain/permissions.py`; toda acción sensible registra actor, IP y user-agent.
- Cuenta inicial `admin@antifraude.local` con cambio de contraseña obligatorio.
- Ingesta con límite de bytes, validación de formato real con Pillow y tope de 40 MP antes de inferir.
- Ingesta por URL y webhooks salientes con guardia de red compartida (`infrastructure/net_guard.py`): solo HTTP(S), sin credenciales en URL, sin hosts locales ni direcciones no públicas, y conexión fijada a la IP validada.
- Evidencia servida con `Cache-Control: private, no-store`; secretos y registro `audit.jsonl` con permisos `0600` en POSIX.
- Cabeceras de seguridad: CSP, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Permissions-Policy`, HSTS condicional y `no-store` en la API.
- CORS que rechaza `*` y exige esquemas `http(s)://` cuando se configura.

En producción: `DETECCION_COOKIE_SECURE=true`, secreto JWT explícito y HTTPS.

## Auditoría y trazabilidad

- Registro JSONL append-only con `flush` + `fsync` antes de reportar; las líneas truncadas se ignoran al leer y los registros previos se conservan.
- Cada caso registra hash SHA-256, pHash, versión del modelo, umbral, fuente y fechas.
- Historial de eventos inmutable desde la aplicación, con cadena de hashes verificable con `verify-audit`.
- Purga por retención configurable (`retention_days`, por defecto 365) y exportación SIEM incremental (`/api/audit/siem`).
- Webhooks firmados con HMAC-SHA256, reintentos y backoff.
- Validación final del auditor y motivo obligatorio en escalaciones, rechazos y reaperturas.

## Privacidad y datos personales

- La evidencia se guarda localmente en `.deteccion/`, ignorado por Git.
- Las pruebas usan fixtures sintéticos; no se versionan datos reales.
- El respaldo externo está desactivado por defecto.
- Los reportes y exportaciones contienen datos del caso y deben tratarse como confidenciales.
- Inventario de licencias y cumplimiento (Ley 1581 de 2012): [docs/inventario_licencias.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/inventario_licencias.md).

## Enlaces relacionados

- [Política de seguridad](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/SECURITY.md)
- [Auditoría de seguridad](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/seguridad/2026-12-08-auditoria.md)
- [Evaluación forense de QA](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/docs/qa/evaluacion-forense.md)
- [CONSTITUTION.md](https://github.com/robertoalebaez-87/deteccion-imagenes-antifraude/blob/main/CONSTITUTION.md)
- [[Arquitectura|Arquitectura]]
- [[Home]]
