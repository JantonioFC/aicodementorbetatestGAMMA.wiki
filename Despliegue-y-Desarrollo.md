# Despliegue y Desarrollo

## Despliegue Docker

Build multi-stage que produce servidor standalone:

### Stage 1 (deps)
Instala dependencias con caching.

### Stage 2 (builder)
Ejecuta `next build` con `output: standalone`.

### Stage 3 (runner)
Copia artefactos, crea usuario non-root, arranca servidor.

### Pasos post-build criticos
- Copiar `.next/static/` al directorio standalone
- Copiar directorio `public/`
- Copiar `database/sqlite/curriculum.db`

## Configuracion Local

### Requisitos
- Node.js (version compatible con Next.js 15)
- npm

### Quick Start
```bash
# Instalar dependencias
npm install

# Arrancar en modo desarrollo (auto-setup incluido)
npm run dev

# Crear usuario demo para testing
npm run create:demo-user
```

### Base de Datos
El setup automatico (`auto-setup.js`) se encarga de:
1. Crear backup si la DB existe
2. Inicializar esquema
3. Aplicar migraciones pendientes

### Backup Manual
```bash
npm run db:backup
```

## Testing

### Tests Unitarios
```bash
npm test
```
130+ tests con Jest.

### Tests E2E
```bash
npm run test:e2e
```
Playwright con Chromium. En CI se ejecutan con 2 reintentos y un solo worker.
