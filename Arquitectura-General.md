# Arquitectura General

## Diseno de Tres Capas

### Capa de Presentacion
- Aplicacion Next.js con React 18
- Extension VS Code via SidebarProvider

### Capa de API
Endpoints versionados:
- **v1**: Servicios core (auth, lessons, curriculum, progress)
- **v2**: Analisis de IA
- **IRP**: Peer review
- **ext**: Extension VS Code

### Capa de Logica de Negocio
Clases de servicio principales:
- `LessonService`
- `ProfileService`
- `SessionRepository`
- `IRPService`

### Infraestructura de IA
- `GeminiRouter`: Seleccion de modelo con circuit breaker
- `PromptVersionManager`: Prompts versionados con soporte A/B testing
- `RAGPipeline`: Busqueda semantica con chunking y reranking
- `MemorySystem`: Seguimiento de entidades y conceptos entre sesiones
- `ClarityGate`: Validacion anti-alucinaciones

### Capa de Datos
Base de datos SQLite con 15+ tablas organizadas en dominios funcionales.

## Arquitectura Local-First

### Setup Automatico
Ejecutar `npm run dev` dispara `auto-setup.js` que:
1. Crea backup preventivo si la base de datos existe
2. Inicializa el esquema via `init-sqlite.js`
3. Aplica migraciones pendientes
4. Arranca el servidor de desarrollo Next.js

### Capacidades Offline
- SQLite almacena todos los datos de usuario localmente
- Lecciones exportables como Markdown/PDF
- Funcionalidad core sin internet
- Integracion cloud IA opcional para funciones avanzadas
