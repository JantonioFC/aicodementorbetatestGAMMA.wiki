# Organizacion de la API

## API v1 - Servicios Core

| Endpoint | Proposito |
|----------|-----------|
| `/api/v1/auth/*` | Login, register, refresh, logout |
| `/api/v1/lessons/*` | Generacion, feedback |
| `/api/v1/curriculum/*` | Fases, modulos, semanas |
| `/api/v1/progress/*` | Resumen, lecciones, ejercicios |

## API v2 - Analisis de IA

| Endpoint | Proposito |
|----------|-----------|
| `/api/v2/analyze` | Analisis de codigo |
| `/api/v2/health` | Estado del sistema |
| `/api/v2/backup` | Backup de base de datos |

## IRP API

| Endpoint | Proposito |
|----------|-----------|
| `/api/v1/irp/review-requests/*` | Crear, listar, asignar |
| `/api/v1/irp/reviews/*` | Enviar, feedback |
| `/api/v1/irp/metrics/*` | Tracking de rendimiento |
| `/api/v1/irp/health` | Health check del servicio |
| `/api/v1/irp/admin/stats` | Estadisticas de administrador |

## Extension API

| Endpoint | Proposito |
|----------|-----------|
| `/api/ext/analyze` | Especifico de VS Code con soporte de contexto de chat |
