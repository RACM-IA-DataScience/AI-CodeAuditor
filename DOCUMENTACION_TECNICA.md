# 📘 Documentación Técnica — AI-CodeAuditor

**Autor:** Roberto Alejandro Chagra Martínez  
**Tecnologías:** FastAPI, Celery, Redis, PostgreSQL, SQLModel, LangChain, Ollama (Llama 3) / Gemini, Next.js (TypeScript)  
**Tipo:** Plataforma DevSecOps de Auditoría Automática de Código asistida por IA  

---

## 1. Descripción General de la Arquitectura

**AI-CodeAuditor** implementa una arquitectura orientada a eventos y microservicios contenerizados para auditar código fuente de manera automática (vía Webhooks de GitHub) o bajo demanda (vía Playground interactivo).

### Flujo de Ejecución End-to-End

```mermaid
sequenceDiagram
    autonumber
    participant GH as GitHub (Webhook / API)
    participant API as FastAPI (backend/main.py)
    participant DB as PostgreSQL (AuditJob)
    participant Broker as Redis Broker
    participant Worker as Celery Worker (backend/worker.py)
    participant LLM as AIAuditService (LangChain)
    participant UI as Next.js Frontend

    GH->>API: POST /api/webhooks/github (pull_request: opened/synchronize)
    API->>DB: Crea registro AuditJob (status="pending")
    API->>Broker: Encola dummy_audit_task.delay(job.id)
    API-->>GH: HTTP 200 {"status": "accepted", "job_id": id}

    Broker->>Worker: Entrega tarea job_id
    Worker->>DB: Actualiza AuditJob (status="in_progress")
    Worker->>GH: GitHubService.get_pr_diff(repo, pr_number)
    GH-->>Worker: Texto crudo del git diff
    Worker->>LLM: AIAuditService.analyze_diff(diff_text)
    LLM-->>Worker: JSON validado (security, quality, recommendations, summary)
    Worker->>DB: Guarda findings y cambia status="completed"

    UI->>API: GET /api/audits
    API->>DB: SELECT * FROM auditjob ORDER BY created_at DESC
    DB-->>API: Lista de AuditJob
    API-->>UI: Renderiza métricas, score de seguridad y tabla desplegable
```

Los diagramas formales bajo el estándar **C4 Model** se encuentran en la carpeta [`diagrams/`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/diagrams):
- [`Diagrama C1.png`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/diagrams/Diagrama%20C1.png) — Contexto del Sistema.
- [`Diagrama C2.png`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/diagrams/Diagrama%20C2.png) — Contenedores (FastAPI, Celery, Redis, PostgreSQL, Next.js).
- [`Diagrama C3.png`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/diagrams/Diagrama%20C3.png) — Componentes del Backend.
- [`Diagrama C4.png`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/diagrams/Diagrama%20C4.png) — Clases y Entidades.
- [`Documentación del Proyecto AI-CodeAuditor.pdf`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/docs/Documentaci%C3%B3n%20del%20Proyecto%20AI-CodeAuditor.pdf) — Memoria descriptiva en PDF.

---

## 2. Arquitectura Detallada del Backend (`backend/`)

### 2.1 Punto de Entrada y Ciclo de Vida ([`backend/main.py`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/main.py))
Inicializa la aplicación `FastAPI` (`title="AI-CodeAuditor API"`, `version="1.0.0"`):
- Configura `CORSMiddleware` para permitir peticiones desde el cliente web en Next.js.
- Ejecuta `create_db_and_tables()` durante el evento `startup` para inicializar el esquema relacional en PostgreSQL.
- Registra los routers modulares bajo `/api/webhooks` y `/api/audits`.

### 2.2 Configuración y Persistencia ([`backend/core/`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/core))
- **[`backend/core/config.py`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/core/config.py)**: Gestiona la configuración mediante `pydantic_settings.BaseSettings` (`Settings`), definiendo `PROJECT_NAME`, `DATABASE_URL`, `REDIS_URL` y `GITHUB_WEBHOOK_SECRET`.
- **[`backend/core/database.py`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/core/database.py)**: Crea el motor SQLAlchemy/SQLModel a partir de `settings.DATABASE_URL` y provee el generador de inyección de dependencias `get_session()`.

### 2.3 Modelo de Datos ([`backend/models/audit.py`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/models/audit.py))
Define la entidad persistente [`AuditJob`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/models/audit.py#L6-L12) mediante `SQLModel`:
- `id` (`Optional[int]`): Llave primaria autoincremental.
- `repository_name` (`str`): Nombre completo del repositorio en GitHub (`owner/repo`).
- `pr_number` (`int`): Número del Pull Request auditado.
- `status` (`str`): Estado del flujo asíncrono (`pending`, `in_progress`, `completed`, `failed`).
- `findings` (`Optional[Dict[Any, Any]]`): Columna nativa `JSON` en PostgreSQL que almacena las listas de vulnerabilidades, calidad, recomendaciones y resumen generadas por el LLM.
- `created_at` (`datetime`): Marca temporal UTC de creación.

### 2.4 Controladores de la API ([`backend/api/`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/api))
- **[`backend/api/webhooks.py`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/api/webhooks.py)**:
  - Endpoint `POST /api/webhooks/github` ([`github_webhook`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/api/webhooks.py#L9-L33)): Inspecciona el encabezado `x-github-event`. Si corresponde a `pull_request` con acción `opened` o `synchronize`, registra un `AuditJob` en PostgreSQL y dispara la tarea asíncrona `dummy_audit_task.delay(job.id)` hacia Celery.
- **[`backend/api/audits.py`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/api/audits.py)**:
  - `POST /api/audits/manual` ([`manual_audit`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/api/audits.py#L13-L18)): Recibe un esquema `ManualAuditRequest` con código en bruto y devuelve de forma síncrona el dictamen del motor `AIAuditService`.
  - `GET /api/audits/` ([`get_audits`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/api/audits.py#L20-L23)): Retorna los trabajos de auditoría más recientes ordenados por `created_at` descendente.
  - `GET /api/audits/{audit_id}` ([`get_audit`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/api/audits.py#L25-L30)): Consulta el detalle de una auditoría específica por su ID.

### 2.5 Worker Asíncrono ([`backend/worker.py`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/worker.py))
Configura la instancia `celery_app` conectada a `REDIS_URL` como *broker* y *backend* de resultados:
- Tarea [`dummy_audit_task(job_id: int)`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/worker.py#L20-L45):
  1. Abre sesión en PostgreSQL y marca el trabajo como `in_progress`.
  2. Invoca `github_service.get_pr_diff(job.repository_name, job.pr_number)`.
  3. Envía el diff a `ai_service.analyze_diff(diff_text)`.
  4. Persiste el diccionario de hallazgos en `job.findings` y actualiza el estado a `completed`.

### 2.6 Servicios de Dominio ([`backend/services/`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/services))
- **[`backend/services/github.py`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/services/github.py)**:
  - Clase [`GitHubService`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/services/github.py#L3-L25): Realiza peticiones GET a `https://api.github.com/repos/{repository_name}/pulls/{pr_number}` con el encabezado `Accept: application/vnd.github.v3.diff` (y token Bearer opcional) para extraer exactamente los cambios introducidos en el PR.
- **[`backend/services/llm.py`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/services/llm.py)**:
  - Esquema Pydantic [`AuditResult`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/services/llm.py#L7-L11): Define las llaves obligatorias `security` (`List[str]`), `quality` (`List[str]`), `recommendations` (`List[str]`) y `summary` (`str`).
  - Clase [`AIAuditService`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/services/llm.py#L13-L51): Construye una cadena LCEL (`prompt | self.llm | output_parser`) con `ChatPromptTemplate` y `JsonOutputParser(pydantic_object=AuditResult)`. Incluye truncado preventivo a 3,000 caracteres para diffs extensos y un bloque *fallback* resiliente en caso de que el servidor de inferencia no esté disponible.

---

## 3. Arquitectura del Frontend (`frontend/src/`)

El cliente web está construido sobre **Next.js (App Router)** con **TypeScript** y **Tailwind CSS**:

- **[`frontend/src/app/page.tsx`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/frontend/src/app/page.tsx)**: *Server Component* principal del Dashboard DevSecOps. Consulta `http://localhost:8000/api/audits` con `cache: 'no-store'` y timeout de 2 segundos, calcula KPIs en vivo (PRs auditados, vulnerabilidades críticas, horas estimadas de deuda técnica y estado de workers) y ofrece modo *fallback* de demostración si el backend está apagado.
- **[`frontend/src/app/audits/page.tsx`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/frontend/src/app/audits/page.tsx)**: *Client Component* que implementa el **Playground de Auditoría**. Envía código arbitrario a `POST /api/audits/manual` y renderiza tarjetas categorizadas por Resumen, Seguridad, Calidad/Smells y Recomendaciones.
- **[`frontend/src/components/AuditTable.tsx`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/frontend/src/components/AuditTable.tsx)**: Tabla interactiva con filas expandibles que despliegan el desglose JSON almacenado en `AuditJob.findings`.
- **[`frontend/src/components/SyncButton.tsx`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/frontend/src/components/SyncButton.tsx)**: Botón de sincronización que ejecuta `router.refresh()` para revalidar los datos del servidor en tiempo real.
- **[`frontend/src/components/layout/Sidebar.tsx`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/frontend/src/components/layout/Sidebar.tsx)** y **[`Header.tsx`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/frontend/src/components/layout/Header.tsx)**: Navegación lateral y barra superior de la interfaz.

---

## 4. Casos de Prueba Incluidos (`examples/`)

El repositorio incluye scripts con vulnerabilidades intencionales en [`examples/`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/examples) para validar el motor de auditoría:
- **[`examples/test_login1.py`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/examples/test_login1.py)**: Script en Python con credenciales de base de datos MySQL quemadas en texto plano (*Hardcoded Credentials* — CWE-798) e interpolación directa en cadenas de conexión.
- **[`examples/base_datos.js`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/examples/base_datos.js)**: Función en JavaScript con contraseña expuesta (`"admin123"`), coerción implícita de tipos y uso obsoleto de `var`.

---

## 5. Orquestación e Infraestructura ([`docker-compose.yml`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/docker-compose.yml))

| Servicio | Imagen / Build | Puerto | Rol en la Arquitectura |
| :--- | :--- | :---: | :--- |
| `db` | `postgres:15` | `5432:5432` | Base de datos relacional (`aicodeauditor`) con volumen persistente `postgres_data` |
| `redis` | `redis:7` | `6379:6379` | Broker de mensajes en memoria y almacén de estado de tareas Celery |
| `backend` | `./backend` ([`Dockerfile`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/Dockerfile)) | `8000:8000` | Servidor FastAPI ejecutado con `uvicorn main:app --reload` |
| `celery_worker` | `./backend` ([`Dockerfile`](file:///g:/Mi%20unidad/Drive.alumno.udg.mx/Proyectos/AI-CodeAuditor/backend/Dockerfile)) | Interno | Consumidor asíncrono ejecutado con `celery -A worker.celery_app worker --loglevel=info` |
