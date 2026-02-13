# Stack Tecnologico

| Componente | Tecnologia | Version |
|-----------|-----------|---------|
| Framework | Next.js | 15.4.11 |
| Runtime | React | 18.3.1 |
| Styling | Tailwind CSS | 3.3.0 |
| Database | SQLite | via better-sqlite3 12.2.0 |
| AI Provider | Google Gemini | @google/generative-ai 0.24.1 |
| Authentication | JWT | jsonwebtoken 9.0.2 |
| Testing | Jest + Playwright | 29.7.0 + 1.58.1 |
| Monitoring | Sentry | @sentry/nextjs 10.38.0 |

## Filosofia de Desarrollo

La plataforma prioriza:
- **Privacidad**: Almacenamiento de datos local-first
- **Operacion Offline**: Funciona sin internet
- **Zero Configuration**: Auto-setup con `npm run dev`
- **Developer Experience**: Cobertura de tests completa y tooling
- **Production Readiness**: Docker, CI/CD, monitoring, seguridad
