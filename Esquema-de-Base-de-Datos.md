# Esquema de Base de Datos

## Jerarquia de Curriculum
Estructura de cuatro niveles: `fases` > `modulos` > `semanas` > `esquema_diario`

## Gestion de Usuarios

| Tabla | Proposito |
|-------|-----------|
| `user_profiles` | Datos core con rol y version de token |
| `refresh_tokens` | Tokens de larga duracion para renovacion de sesion |
| `personal_access_tokens` | Autenticacion machine-to-machine |
| `device_codes` | Flujo OAuth device para VS Code |

## Seguimiento de Progreso

| Tabla | Proposito |
|-------|-----------|
| `user_lesson_progress` | Completado de lecciones y tracking de tiempo |
| `user_exercise_progress` | Intentos de ejercicios y puntuaciones |
| `est_progress` | Hitos semanales con estado de checkbox |
| `quiz_attempts` | Resultados de evaluaciones |

## Sesiones de Aprendizaje

| Tabla | Proposito |
|-------|-----------|
| `learning_sessions` | Ciclo de vida de sesion (ACTIVE/PAUSED/COMPLETED) |
| `session_interactions` | Logging de eventos con conteo de tokens |
| `lesson_feedback` | Ratings de usuario y utilidad |
| `lesson_evaluations` | Puntuaciones de calidad de ClarityGate |

## Contenido Generado por IA

| Tabla | Proposito |
|-------|-----------|
| `generated_content` | Lecciones con estructura JSON |
| `sandbox_generations` | Outputs de prueba aislados |

## IRP Peer Review

| Tabla | Proposito |
|-------|-----------|
| `irp_review_requests` | Referencias a repos de GitHub |
| `irp_review_assignments` | Asignaciones de revisores |
| `irp_peer_reviews` | Feedback y ratings de revision |
| `irp_audit_logs` | Tracking de acciones |
