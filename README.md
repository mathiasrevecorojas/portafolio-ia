# AI Professional Portfolio

Portafolio profesional interactivo con un asistente de inteligencia artificial, diseñado para facilitar la exploración de mi experiencia laboral, formación académica, conocimientos técnicos y proyectos personales.

**Estado del proyecto:** En desarrollo.

## Objetivo

Desarrollar una plataforma web que permita a reclutadores y profesionales interactuar con un asistente de IA especializado en mi perfil profesional, accesible mediante un código QR incorporado en mi currículum.

El proyecto integra conocimientos de desarrollo de software, inteligencia artificial, ingeniería de datos, infraestructura cloud y ciberseguridad.

## Funcionalidades planificadas

- Portafolio profesional responsive.
- Asistente conversacional basado en inteligencia artificial.
- Base de conocimiento profesional.
- Respuestas fundamentadas en información verificable.
- Acceso mediante código QR.
- Registro y monitoreo de eventos.
- Protección contra prompt injection.
- Control de consumo de recursos y solicitudes.

## Stack tecnológico propuesto

| Componente | Tecnología |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Backend | Python, FastAPI |
| Inteligencia artificial | OpenAI API |
| Recuperación de información | RAG (sujeto a evaluación) |
| Base vectorial | ChromaDB (sujeto a evaluación) |
| Cloud | AWS |
| Control de versiones | Git, GitHub |
| CI/CD | GitHub Actions |
| Asistente de desarrollo | Codex CLI |
| Sistema operativo | Ubuntu |

## Arquitectura conceptual

```text
Reclutador
    |
Código QR
    |
Frontend - Next.js
    |
Backend - FastAPI
    |
    +-- Base de conocimiento
    |
    +-- OpenAI API
```

## Estructura del repositorio

```text
ai-portafolio/
├── AGENTS.md
├── README.md
├── .gitignore
├── docs/
│   ├── requirements.md
│   ├── design.md
│   ├── tasks.md
│   └── security.md
├── frontend/
├── backend/
├── knowledge/
├── infrastructure/
└── tests/
```

## Metodología de desarrollo

El proyecto utiliza Spec-Driven Development (SDD), priorizando la definición de requisitos, el diseño de arquitectura y la planificación de tareas antes de la implementación.

Se utilizarán Conventional Commits para mantener un historial de cambios estructurado y trazable.

## Roadmap

- [ ] Fase 00: Git y entorno de desarrollo.
- [ ] Fase 01: Especificaciones y arquitectura.
- [ ] Fase 02: Base de conocimiento profesional.
- [ ] Fase 03: Backend e inteligencia artificial.
- [ ] Fase 04: Frontend y experiencia de usuario.
- [ ] Fase 05: Ciberseguridad y pruebas.
- [ ] Fase 06: Despliegue en AWS.
- [ ] Fase 07: Publicación y mantenimiento.

## Seguridad

El proyecto incorpora principios de Security by Design:

- Gestión segura de secretos y credenciales.
- Validación de entradas.
- Principio de mínimo privilegio.
- Protección contra prompt injection.
- Rate limiting.
- Monitoreo y registro de eventos.
- Protección de datos personales.
- Control de costos y consumo de API.

## Instalación y ejecución

Las instrucciones de instalación y ejecución serán incorporadas durante las respectivas fases de desarrollo.

## Autor

**Mathias Reveco**

Ingeniero Civil Industrial y Magíster en Ciencias de la Ingeniería Industrial.

Profesional con experiencia en análisis de datos, Business Intelligence, calidad y gobierno de datos, automatización y tecnologías cloud.

Actualmente ampliando conocimientos en ingeniería de datos, inteligencia artificial y ciberseguridad defensiva (Blue Team/SOC).

GitHub: https://github.com/mathiasrevecorojas
