# 🏗️ Arquitectura General de TempooERP

> “Construido desde cero como monolito modular, con la vista puesta en una evolución hacia microservicios.”

---

## 🧱 Visión general

**TempooERP** sigue un enfoque **modular y vertical**, combinando las mejores prácticas de *Clean Architecture*, *DDD pragmático* y *CQRS ligero*, usando **.NET 10**, **Angular 20** y **Aspire** como orquestador local.

Cada módulo representa un **contexto de negocio independiente**, con su propia capa de dominio, aplicación e infraestructura.  
Esto permite desarrollar inicialmente un **monolito modular**, pero preparado para una futura separación en microservicios.

---

## 🧩 Capas principales

### 1️⃣ Domain
Contiene el **corazón del negocio**:
- Entidades, Value Objects, y reglas invariantes.
- Interfaces abstractas (`IRepository`, `IUnitOfWork`, etc.).
- Eventos de dominio (`OrderCreatedDomainEvent`, `InvoiceCreatedDomainEvent`).

> No hay dependencias hacia otras capas: es 100% pura.

---

### 2️⃣ Application
Coordina los casos de uso del negocio:
- Commands y Queries (CQRS ligero).
- Validaciones y lógica de orquestación.
- Manejo de eventos internos o transaccionales.
- Uso de patrones `IUnitOfWork` y `IRepository`.

> Depende solo de `Domain` y de las interfaces definidas allí.

---

### 3️⃣ Infrastructure
Implementa las dependencias reales:
- `DbContext` y configuración EF Core.
- Repositorios concretos.
- Outbox table, background services.
- Integraciones (futuras: mail, external APIs, etc.).

> Es reemplazable: puedes cambiar la persistencia o las dependencias sin tocar el dominio.

---

### 4️⃣ API (Presentation Layer)
La interfaz de entrada:
- Endpoints REST con **Minimal APIs** (o controllers).
- Mapeo entre DTOs y entidades.
- Manejo de errores y respuestas consistentes.
- Integración con Aspire para health checks y métricas.

> Esta capa nunca accede directamente a EF o a entidades de dominio.

---

### 5️⃣ Frontend (Angular 20)
Interfaz de usuario moderna:
- Modularizada en `core`, `shared`, `features`.
- Comunicación vía `HttpClient` con la API orquestada por Aspire.
- Estructura escalable con *signals* y *standalone components*.
- ESLint flat config + estilo consistente.

---

## 🧭 Flujo general de datos

```mermaid
flowchart LR
A[Frontend (Angular)] -->|HTTP /api/...| B[API (.NET Aspire)]
B -->|Command/Query| C[Application Layer]
C -->|Usa repositorios| D[Infrastructure (EF Core)]
D -->|Persistencia| E[(PostgreSQL)]
C -->|Eventos de dominio| F[Outbox Processor]
F -->|Proyección| G[Read Model / Cache]
