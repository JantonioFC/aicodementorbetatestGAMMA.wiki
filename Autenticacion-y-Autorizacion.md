# Autenticacion y Autorizacion

## Tipos de Token

| Tipo | Duracion | Uso |
|------|----------|-----|
| JWT Access Token | 15 min | HTTP-only cookie para requests API |
| Refresh Token | 30 dias | Almacenado en tabla `refresh_tokens` |
| Personal Access Token | Sin expiracion | Automatizacion API |
| Device Code | 15 min | Flujo OAuth VS Code |

## Revocacion de Tokens

El campo `token_version` en `user_profiles` permite revocacion instantanea. Incrementar este campo invalida todos los tokens existentes sin necesidad de lookup en base de datos.

## Implementacion RBAC

Dos roles:
- **authenticated**: Usuarios regulares
- **admin**: Gestion de plataforma

El rol se almacena en el payload del JWT.

## Flujo de Autenticacion

1. Usuario envia credenciales a `/api/v1/auth/login`
2. Server valida con bcrypt
3. Genera JWT access token (15 min) + refresh token (30 dias)
4. Access token se establece como cookie HTTP-only
5. Refresh token se almacena en `refresh_tokens`
6. En cada request, `AuthLocal.verifyToken()` valida el JWT
7. Token expirado se renueva via `/api/v1/auth/refresh`
