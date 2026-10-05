# MYP Gestor de Maquetas

**Propuesta de proyecto final — Infraestructura para el Desarrollo Continuo**
Autor: Mathias · Octubre 2026

---

## 1. Descripción del proyecto

**MYP Gestor de Maquetas** es una API web (con una interfaz sencilla) para administrar el trabajo de un taller de maquetas arquitectónicas: los **clientes** que encargan maquetas, los **proyectos** (cada maqueta con su escala, fecha de entrega, presupuesto y estado) y las **órdenes de trabajo** en que se divide cada proyecto, asignadas a los **usuarios** del taller con sus horas estimadas y reales.

El problema que resuelve: hoy el seguimiento de proyectos y avance se lleva en hojas de cálculo separadas. La aplicación concentra esa información en una base de datos y permite consultar el avance de cada maqueta.

El enfoque del curso es la **infraestructura y la entrega continua**: la aplicación se empaqueta en un contenedor Docker, se publica en Docker Hub y se despliega automáticamente en Azure mediante GitHub Actions, con pruebas unitarias como compuerta de calidad y dos ambientes (dev y prod).

<img width="854" height="1565" alt="clases" src="https://github.com/user-attachments/assets/02b47b3b-67fc-468d-8afc-6ed0a1133b12" />


---

## 2. Componentes y métodos

| Componente | Responsabilidad | Métodos (CRUD + extra) |
|---|---|---|
| **Usuario** | Personal del taller (admin / taller) | `crear`, `obtener`, `listar`, `actualizar`, `eliminar`, `autenticar` |
| **Cliente** | Despachos o constructoras que encargan maquetas | `crear`, `obtener`, `listar`, `actualizar`, `eliminar`, `listar_proyectos` |
| **Proyecto (Maqueta)** | Cada maqueta encargada | `crear`, `obtener`, `listar(estado)`, `actualizar`, `eliminar`, `cambiar_estado`, `calcular_avance` |
| **OrdenTrabajo** | Tareas de un proyecto asignadas a un usuario | `crear`, `obtener`, `listar(proyecto)`, `actualizar`, `eliminar`, `registrar_horas`, `completar` |

### Diagrama de clases



Relaciones: un **Cliente** tiene 0..* **Proyectos**; un **Proyecto** se compone de 1..* **Órdenes de trabajo**; un **Usuario** es responsable de 0..* órdenes.

### Endpoints REST (mapeo CRUD)

| Método HTTP | Ruta | Operación |
|---|---|---|
| `POST` | `/api/{recurso}` | Crear |
| `GET` | `/api/{recurso}` | Listar |
| `GET` | `/api/{recurso}/{id}` | Obtener |
| `PUT` | `/api/{recurso}/{id}` | Actualizar |
| `DELETE` | `/api/{recurso}/{id}` | Eliminar |
| `PATCH` | `/api/proyectos/{id}/estado` | Cambiar estado |
| `GET` | `/api/proyectos/{id}/avance` | Calcular avance |
| `POST` | `/api/ordenes/{id}/horas` | Registrar horas |
| `GET` | `/health` | Health check para Azure |

`{recurso}` = `usuarios`, `clientes`, `proyectos`, `ordenes`.

---

## 3. Stack tecnológico

| Capa | Tecnología |
|---|---|
| Lenguaje | Python 3.12 |
| Framework web | Flask + Flask-SQLAlchemy |
| Servidor de aplicación | Gunicorn |
| Base de datos | PostgreSQL (Azure Database for PostgreSQL Flexible Server); SQLite en pruebas locales |
| Pruebas | pytest + pytest-cov |
| Contenedores | Docker (Dockerfile multi-stage), Docker Compose para desarrollo local |
| Registro de imágenes | Docker Hub |
| CI/CD | GitHub Actions |
| Nube | Microsoft Azure (App Service for Containers) |
| Secretos | Azure Key Vault + GitHub Secrets |
| Monitoreo | Azure Application Insights |
| Gestión del proyecto | GitHub Projects (board), Issues y Wiki |

---

## 4. Recursos a crear (diagrama de infraestructura)

| Recurso Azure | Nombre | Propósito |
|---|---|---|
| Resource Group | `rg-myp-maquetas` | Agrupa todos los recursos del proyecto |
| App Service Plan (Linux, B1) | `asp-myp` | Cómputo compartido por ambos ambientes |
| Web App for Containers | `app-myp-dev` | Ambiente de desarrollo (imagen `:dev`) |
| Web App for Containers | `app-myp-prod` | Ambiente de producción (imagen `:latest`) |
| Azure Database for PostgreSQL Flexible | `psql-myp` | Bases `db_dev` y `db_prod` |
| Key Vault | `kv-myp` | Cadena de conexión y `SECRET_KEY` |
| Application Insights | `appi-myp` | Logs, métricas y disponibilidad |


<img width="987" height="1099" alt="infraestructura" src="https://github.com/user-attachments/assets/c0f83399-ce81-4d5c-ba07-1cf9c4c2d3f0" />

---

## 5. Diagrama de deployment

<img width="1833" height="623" alt="deployment" src="https://github.com/user-attachments/assets/6dbc5b50-2d44-4fee-976e-764fbaed84d3" />


Flujo:

1. El desarrollador trabaja en una rama `feature/*` y abre un Pull Request.
2. **CI** (GitHub Actions): instala dependencias, corre lint y `pytest`. Si falla, el PR no se puede fusionar.
3. **CD**: al fusionar a `develop` se construye la imagen, se publica en Docker Hub con la etiqueta `:dev` y se despliega en `app-myp-dev`.
4. Al fusionar `develop` → `main` se publica `:latest` y `:vX.Y` y se despliega en `app-myp-prod`.

---

## 6. Pruebas unitarias

- Framework: **pytest**, con una base SQLite en memoria para aislar las pruebas de la base real.
- Cobertura objetivo: **≥ 80 %** en modelos y servicios (`pytest --cov`).
- Se ejecutan en cada PR (CI) y bloquean el despliegue si fallan.

| Componente | Casos de prueba |
|---|---|
| Usuario | crear usuario válido; email duplicado rechazado; autenticación correcta/incorrecta |
| Cliente | CRUD completo; `listar_proyectos` devuelve solo los del cliente |
| Proyecto | CRUD; `cambiar_estado` solo acepta estados válidos; `calcular_avance` = órdenes completadas / total |
| OrdenTrabajo | CRUD; `registrar_horas` rechaza valores negativos; `completar` actualiza el avance del proyecto |
| API | códigos HTTP correctos (201, 200, 404, 400) y `/health` responde 200 |

---

## 7. Docker Hub

- Repositorio: `mathias/myp-maquetas` *(ajustar al usuario real de Docker Hub)*.
- Imagen basada en `python:3.12-slim`, build multi-stage, ejecuta Gunicorn en el puerto 8000.
- Estrategia de etiquetas:

| Etiqueta | Cuándo se publica | Ambiente |
|---|---|---|
| `:dev` | merge a `develop` | app-myp-dev |
| `:latest` | merge a `main` | app-myp-prod |
| `:vX.Y.Z` | tag de release en `main` | histórico / rollback |
| `:sha-<commit>` | cada build | trazabilidad |

- Credenciales en GitHub Secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`.

---

## 8. Estrategia de ramas

<img width="1650" height="630" alt="ramas" src="https://github.com/user-attachments/assets/f189cc39-8ad3-4a63-a33c-d5095d61fd66" />

| Rama | Propósito | Reglas |
|---|---|---|
| `main` | Código en producción | Protegida; solo PR desde `develop` o `hotfix/*`; CI obligatorio |
| `develop` | Integración, se despliega a dev | Protegida; solo PR; CI obligatorio |
| `feature/<issue>-<nombre>` | Una funcionalidad por issue | Sale de `develop`, regresa por PR |
| `hotfix/<nombre>` | Corrección urgente en producción | Sale de `main`, se fusiona a `main` y `develop` |

Commits con prefijos convencionales (`feat:`, `fix:`, `test:`, `ci:`, `docs:`) y referencia al issue (`#12`).

---

## 9. Plan de trabajo

El backlog vive en **GitHub Projects** (columnas *Backlog → To Do → In Progress → In Review → Done*), con un issue por tarea, etiquetas por área y un milestone por sprint.

| Sprint | Semana | Entregable |
|---|---|---|
| Sprint 0 — Preparación | 1 | Repo, ramas protegidas, board, Wiki con esta propuesta |
| Sprint 1 — Base de la app | 2 | Estructura Flask, modelos, Dockerfile, docker-compose |
| Sprint 2 — CRUD | 3 | CRUD de Usuarios, Clientes, Proyectos y Órdenes + pruebas |
| Sprint 3 — CI/CD | 4 | Pipeline CI (pytest) y CD a Docker Hub |
| Sprint 4 — Azure | 5 | Recursos en Azure, despliegue dev y prod, Key Vault, App Insights |
| Sprint 5 — Cierre | 6 | Reglas de negocio, cobertura ≥ 80 %, documentación y presentación final |

### Backlog (issues)

| # | Issue | Sprint | Etiquetas |
|---|---|---|---|
| 1 | Crear repositorio, ramas `main`/`develop` y protección de ramas | 0 | `infra` |
| 2 | Configurar GitHub Project Board y milestones | 0 | `docs` |
| 3 | Publicar la propuesta en la Wiki | 0 | `docs` |
| 4 | Estructura base de Flask (app factory, config por ambiente) | 1 | `backend` |
| 5 | Modelos SQLAlchemy: Usuario, Cliente, Proyecto, OrdenTrabajo | 1 | `backend` |
| 6 | Dockerfile multi-stage con Gunicorn | 1 | `docker` |
| 7 | docker-compose para desarrollo local (app + PostgreSQL) | 1 | `docker` |
| 8 | CRUD de Usuarios + autenticación | 2 | `backend` |
| 9 | CRUD de Clientes | 2 | `backend` |
| 10 | CRUD de Proyectos + cambiar estado | 2 | `backend` |
| 11 | CRUD de Órdenes de trabajo + registrar horas | 2 | `backend` |
| 12 | Pruebas unitarias con pytest de los 4 componentes | 2 | `testing` |
| 13 | Workflow CI: lint + pytest en Pull Requests | 3 | `ci-cd` |
| 14 | Workflow CD: build y push a Docker Hub (`:dev`, `:latest`, `:vX.Y`) | 3 | `ci-cd`, `docker` |
| 15 | Crear Resource Group, App Service Plan y Web Apps dev/prod | 4 | `infra`, `azure` |
| 16 | Crear PostgreSQL Flexible Server (db_dev, db_prod) | 4 | `infra`, `azure` |
| 17 | Key Vault y variables de entorno en App Service | 4 | `infra`, `azure` |
| 18 | Despliegue automático desde GitHub Actions a dev y prod | 4 | `ci-cd`, `azure` |
| 19 | Application Insights y endpoint `/health` | 4 | `azure` |
| 20 | Calcular avance de proyecto (regla de negocio) | 5 | `backend` |
| 21 | Cobertura de pruebas ≥ 80 % | 5 | `testing` |
| 22 | Documentación final en Wiki y presentación | 5 | `docs` |
