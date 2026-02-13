# Flujo de Procesamiento de Requests

## Flujo de la Aplicacion Web

1. Usuario accede a ruta protegida
2. Componente AuthGate verifica cookie de sesion
3. Sesion valida renderiza pagina; invalida redirige a login
4. Request API incluye JWT en header Authorization
5. `AuthLocal.verifyToken()` valida el token
6. Capa de servicios procesa el request
7. Infraestructura de IA genera contenido si es necesario
8. Resultados persistidos en `curriculum.db`
9. Respuesta devuelta al cliente

## Flujo de la Extension VS Code

1. Usuario selecciona codigo y ejecuta comando
2. `SidebarProvider` recopila codigo y lenguaje
3. `AuthManager` recupera token JWT almacenado
4. Request enviado a `/api/ext/analyze` con Bearer token
5. `GeminiRouter` selecciona modelo apropiado
6. `ClarityGate` valida el output
7. Analisis mostrado en webview
8. Historial de chat mantenido para preguntas de seguimiento

## Gestion de Sesiones

Cada generacion de leccion crea un registro en `learning_sessions` que rastrea:
- User ID y referencia de semana
- Estado de sesion (ACTIVE/PAUSED/COMPLETED)
- Uso de tokens por interaccion
- Timestamps para analiticas

## Calculo de Progreso

`ProfileService` agrega:
- XP total a traves de todas las lecciones
- Dias de racha actual
- Conteo de lecciones completadas
- Historial de intentos de ejercicios
- Checkpoints de hitos semanales

## Manejo de Errores

- ClarityGate captura alucinaciones antes de responder
- GeminiRouter reintenta con modelos de fallback
- Rutas API validan JWT antes de procesar
- Transacciones de base de datos aseguran actualizaciones atomicas
