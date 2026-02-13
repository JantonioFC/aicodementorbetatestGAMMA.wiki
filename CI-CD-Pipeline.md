# CI/CD Pipeline

## Job de Build

Ejecucion paralela de:
- Linting via ESLint
- Build de produccion
- Tests unitarios Jest
- Auditoria de seguridad npm
- Upload de artefacto `.next/`

## Job E2E

1. Descarga artefacto de build
2. Prepara servidor standalone
3. Inicializa base de datos
4. Verifica endpoints de auth API
5. Ejecuta tests Playwright con 2 reintentos
6. Sube reportes de tests

## Configuracion de Tests

Comportamiento especifico por entorno:

| Setting | CI | Local |
|---------|----|----|
| Reintentos | 2 | 0 |
| Workers | 1 | Auto |
| Modo | Headless | Visual (opcional) |

## Scripts de Desarrollo

| Script | Proposito |
|--------|-----------|
| `npm run dev` | Arrancar con auto-setup |
| `npm run build` | Build de produccion |
| `npm test` | Tests unitarios Jest (130+) |
| `npm run test:e2e` | Tests end-to-end Playwright |
| `npm run lint` | Validacion ESLint |
| `npm run create:demo-user` | Creacion de cuenta de prueba |
| `npm run db:backup` | Backup manual de base de datos |
