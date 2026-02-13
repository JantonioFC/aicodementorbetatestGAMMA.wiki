# Seguridad

## Autenticacion
- Hashing de passwords con bcrypt y salt
- Validacion de JWT en cada request
- Enforcement de expiracion de tokens
- Rotacion automatica de refresh tokens
- Flujo device code para apps de terceros

## Headers de Seguridad

| Header | Proposito |
|--------|-----------|
| HSTS | Fuerza HTTPS |
| CSP | Restringe carga de recursos |
| X-Frame-Options: DENY | Previene clickjacking |
| X-XSS-Protection | Habilita protecciones del navegador |

## Variables de Entorno

### Requeridas

| Variable | Descripcion |
|----------|-------------|
| `JWT_SECRET` | Generar via `openssl rand -hex 32` |
| `GEMINI_API_KEY` | Desde Google AI Studio |

### Opcionales

| Variable | Descripcion |
|----------|-------------|
| `GEMINI_MODEL_NAME` | Override del modelo por defecto |
| `FAL_API_KEY` | Habilitar generacion de imagenes |
| `NEXT_PUBLIC_SENTRY_DSN` | Monitoreo de errores |
