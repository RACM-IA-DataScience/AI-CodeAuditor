<p align="center">
  <img src="assets/banner.png" alt="RACM — AI-CodeAuditor: DevSecOps & Auditoría con IA" width="100%" />
</p>

# 🛡️ AI-CodeAuditor

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Celery](https://img.shields.io/badge/Celery-37814A?style=flat&logo=celery&logoColor=white)](https://docs.celeryq.dev/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)](https://redis.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat&logo=next.js&logoColor=white)](https://nextjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**AI-CodeAuditor** es una plataforma automatizada de **DevSecOps y Auditoría Inteligente de Código** diseñada para inspeccionar *Pull Requests* de GitHub y fragmentos de código fuente en tiempo real. Combina una arquitectura asíncrona basada en eventos (**FastAPI + Celery + Redis + PostgreSQL**) con Modelos de Lenguaje Grande (**Llama 3 vía Ollama / Google Gemini / OpenAI** orquestados con **LangChain**) y un panel ejecutivo interactivo en **Next.js**.

> 📘 **¿Buscas el detalle interno de módulos, modelos de datos y flujos asíncronos?** Consulta la [Documentación Técnica Completa (`DOCUMENTACION_TECNICA.md`)](DOCUMENTACION_TECNICA.md).

---

## ✨ Características Principales

- **Auditoría Automática vía Webhooks de GitHub**: Escucha eventos `pull_request` (`opened`, `synchronize`), descarga el `git diff` desde la API de GitHub y encola el análisis en segundo plano sin bloquear el hilo HTTP.
- **Motor de IA Estructurado con LangChain**: Analiza vulnerabilidades de seguridad (alineadas con **OWASP Top 10**), *code smells*, problemas de calidad y deuda técnica, devolviendo salidas estrictamente tipadas mediante `JsonOutputParser` y esquemas `Pydantic`.
- **Procesamiento Distribuido Asíncrono**: Emplea **Celery** y **Redis** como *message broker* para procesar múltiples auditorías concurrentes y actualizar su estado (`pending` $\rightarrow$ `in_progress` $\rightarrow$ `completed`).
- **Playground de Auditoría Interactiva**: Permite pegar bloques de código (Python, JavaScript/TypeScript, Go, SQL, etc.) desde el navegador para obtener retroalimentación inmediata.
- **Dashboard DevSecOps en Tiempo Real**: Interfaz moderna en **Next.js (App Router + Tailwind CSS)** con métricas de PRs auditados, vulnerabilidades críticas, estimación de deuda técnica y puntuación global de seguridad.

---

## 🏗️ Arquitectura del Sistema (Modelo C4)

El diseño arquitectónico del sistema sigue el estándar **C4 Model** (disponible en alta resolución dentro del directorio [`diagrams/`](diagrams/)):

1. **Nivel C1 — Diagrama de Contexto ([`diagrams/Diagrama C1.png`](diagrams/Diagrama%20C1.png))**: Interacción entre el Desarrollador, GitHub (Webhooks y REST API), AI-CodeAuditor y el motor de inferencia LLM.
2. **Nivel C2 — Diagrama de Contenedores ([`diagrams/Diagrama C2.png`](diagrams/Diagrama%20C2.png))**: Desacoplamiento entre el Frontend Web (`Next.js`), la API Core (`FastAPI`), el Worker Asíncrono (`Celery`), el Broker en Memoria (`Redis`) y la Base de Datos Relacional (`PostgreSQL`).
3. **Nivel C3 — Diagrama de Componentes ([`diagrams/Diagrama C3.png`](diagrams/Diagrama%20C3.png))**: Estructura interna de controladores REST (`webhooks`, `audits`), servicios de dominio (`GitHubService`, `AIAuditService`) y persistencia ORM (`SQLModel`).
4. **Nivel C4 — Diagrama de Código ([`diagrams/Diagrama C4.png`](diagrams/Diagrama%20C4.png))**: Detalle de clases, contratos JSON y modelos de datos.
   - Archivo fuente editable disponible en [`diagrams/Diagramas C4.drawio`](diagrams/Diagramas%20C4.drawio).

```mermaid
flowchart LR
    GH["GitHub Webhook / PR Diff"] -->|POST /api/webhooks/github| API["FastAPI Backend (:8000)"]
    UI["Next.js Dashboard (:3000)"] <-->|REST /api/audits| API
    API -->|Persiste AuditJob| DB[("PostgreSQL 15 (:5432)")]
    API -->|Encola dummy_audit_task| REDIS[("Redis 7 (:6379)")]
    REDIS -->|Consume Tarea| WORKER["Celery Worker"]
    WORKER -->|1. Descarga Diff| GH
    WORKER -->|2. Analiza con LangChain| LLM["Motor LLM (Ollama Llama 3 / Gemini)"]
    WORKER -->|3. Actualiza Hallazgos JSON| DB
```

---

## 📂 Estructura del Repositorio

```text
AI-CodeAuditor/
├── backend/                        # API REST (FastAPI) y Worker asíncrono (Celery)
│   ├── api/
│   │   ├── audits.py               # Endpoints de consulta de auditorías y análisis manual
│   │   └── webhooks.py             # Receptor de eventos pull_request de GitHub
│   ├── core/
│   │   ├── config.py               # Variables de entorno y configuración con Pydantic Settings
│   │   └── database.py             # Motor SQLModel y gestión de sesiones PostgreSQL
│   ├── models/
│   │   └── audit.py                # Modelo relacional AuditJob (almacenamiento JSON de hallazgos)
│   ├── services/
│   │   ├── github.py               # Cliente HTTP para extracción de diffs de Pull Requests
│   │   └── llm.py                  # Cadena LangChain + Pydantic JsonOutputParser para auditoría IA
│   ├── Dockerfile                  # Imagen de contenedor para API y Worker
│   ├── main.py                     # Punto de entrada de la aplicación FastAPI
│   ├── worker.py                   # Configuración de Celery y definición de tareas asíncronas
│   └── requirements.txt            # Dependencias del backend Python
├── frontend/                       # Aplicación web en Next.js (TypeScript + Tailwind CSS)
│   ├── src/
│   │   ├── app/                    # Rutas de App Router (Dashboard, Playground /audits, /repositories, /settings)
│   │   └── components/             # Componentes interactivos (AuditTable, SyncButton, Header, Sidebar)
│   └── package.json                # Dependencias de Node.js y scripts de construcción
├── diagrams/                       # Diagramas de arquitectura C4 (C1-C4 .png y fuente .drawio)
├── docs/                           # Documentación formal en PDF del proyecto
├── examples/                       # Scripts de prueba con vulnerabilidades intencionales (base_datos.js, test_login1.py)
├── docker-compose.yml              # Orquestación de PostgreSQL, Redis, FastAPI y Celery Worker
├── requirements.txt                # Dependencias principales de Python en la raíz
├── DOCUMENTACION_TECNICA.md        # Especificación técnica detallada del proyecto
├── LICENSE                         # Licencia MIT
└── README.md                       # Documentación general
```

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología | Propósito |
| :--- | :--- | :--- |
| **Backend API** | Python 3.10+, FastAPI, Uvicorn | Servidor ASGI de alto rendimiento y exposición de endpoints REST/Webhooks |
| **Cola Asíncrona** | Celery, Redis 7 | Encolamiento de trabajos pesados de inferencia y mensajería distribuida |
| **Base de Datos** | PostgreSQL 15, SQLModel (SQLAlchemy) | Persistencia transaccional de trabajos de auditoría y hallazgos en formato `JSON` |
| **Inteligencia Artificial** | LangChain, Ollama (`llama3`) / Google Gemini | Análisis estático/semántico de código mediante prompts estructurados |
| **Frontend Web** | Next.js (App Router), React, TypeScript, Tailwind CSS | Dashboard analítico DevSecOps y Playground de auditoría en vivo |
| **Infraestructura** | Docker, Docker Compose | Despliegue reproducible multicontenedor |

---

## 🚀 Guía de Instalación y Ejecución

### Opción 1: Despliegue Rápido con Docker Compose (Recomendado para Backend + BD + Cola)

1. **Asegúrate de tener Docker Desktop activo** y (opcionalmente) **Ollama** ejecutándose en tu máquina anfitriona:
   ```bash
   ollama run llama3
   ```

2. **Levanta los servicios de infraestructura y backend** (`PostgreSQL`, `Redis`, `FastAPI` y `Celery Worker`):
   ```bash
   docker compose up --build -d
   ```
   - **API Backend**: `http://localhost:8000`
   - **Documentación Swagger UI**: `http://localhost:8000/docs`

3. **Inicia el Frontend en Next.js**:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   - **Dashboard Web**: `http://localhost:3000`

---

### Opción 2: Ejecución en Entorno Local (Sin Docker)

1. **Crear y activar entorno virtual de Python**:
   ```bash
   python -m venv .venv
   # En Windows:
   .venv\Scripts\activate
   # En Linux/macOS:
   source .venv/bin/activate
   ```

2. **Instalar dependencias**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configurar variables de entorno** (teniendo PostgreSQL en `:5432` y Redis en `:6379`):
   ```bash
   set DATABASE_URL=postgresql://auditor:auditor_password@localhost:5432/aicodeauditor
   set REDIS_URL=redis://localhost:6379/0
   ```

4. **Iniciar la API FastAPI y el Worker de Celery** (en dos terminales dentro de `backend/`):
   ```bash
   # Terminal 1 - API REST
   cd backend
   uvicorn main:app --host 0.0.0.0 --port 8000 --reload

   # Terminal 2 - Worker Asíncrono
   cd backend
   celery -A worker.celery_app worker --loglevel=info
   ```

5. **Probar el Playground con los archivos de ejemplo**:
   Copia el contenido de [`examples/test_login1.py`](examples/test_login1.py) o [`examples/base_datos.js`](examples/base_datos.js) y pégalo en `http://localhost:3000/audits` para observar la detección automática de credenciales expuestas y malas prácticas.

---

## 📄 Licencia y Autor

Este proyecto se distribuye bajo la **Licencia MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.

**Autor:** Roberto Alejandro Chagra Martínez — *Universidad de Guadalajara (UdeG)*
