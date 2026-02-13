# Infraestructura de IA

## Pipeline de 5 Etapas

### Etapa 1: Gestion de Prompts
`PromptVersionManager` maneja prompts versionados con soporte A/B testing. Permite experimentacion entre cohortes de usuarios.

### Etapa 2: Gemini Router
`GeminiRouter` implementa patron circuit breaker con prioridad de seleccion de modelo: **Flash > Pro > 2.0**. Logica de reintentos automatica maneja fallos transitorios.

### Etapa 3: Mejora de Contexto
`RAGPipeline` provee busqueda semantica con:
- **SemanticChunker**: Divide contenido en segmentos significativos
- **Reranker**: Puntua relevancia de chunks recuperados
- **MemorySystem**: Rastrea entidades y conceptos entre sesiones
- **Consolidation**: Gestiona limites de tokens

### Etapa 4: Control de Calidad
`ClarityGate` valida output a traves de:
- **LLM-as-Judge**: Puntuacion de calidad
- **ROUGE/BLEU**: Metricas linguisticas formales
- **Deteccion de alucinaciones**: Previene informacion falsa

### Etapa 5: Generacion Multimodal
Soporta texto, diagramas Mermaid e imagenes via integracion FAL API. Generacion de diagramas integrada en RAGPipeline para creacion de imagenes semanticas basadas en contexto de leccion.

## Optimizacion de Rendimiento

### Estrategia de Cache
- Node.js setup action cachea `node_modules`
- Resultados de queries cacheados en MemorySystem
- Assets estaticos cacheados en navegador
- Embeddings RAG cacheados despues del chunking inicial

### Optimizacion de Base de Datos
- Modo WAL (Write-Ahead Logging) habilitado
- Foreign key constraints aplicados
- Indices en columnas frecuentemente consultadas
- Transaction batching para operaciones bulk
