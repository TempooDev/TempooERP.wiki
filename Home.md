# 🧱 TempooERP — Fullstack ERP Template (.NET + Angular + Aspire)

**TempooERP** es un proyecto de ejemplo creado en directo en Twitch/YouTube, con el objetivo de construir un ERP moderno paso a paso, aplicando buenas prácticas de arquitectura, observabilidad y clean code.

---

## 🎯 Objetivos

- Desarrollar un **monolito modular** fácilmente migrable a microservicios.
- Integrar un **frontend Angular 20** moderno y limpio.
- Usar **.NET Aspire** para orquestación local y DX sencilla.
- Mostrar patrones reales: CQRS, Outbox, Read models, UoW, etc.
- Servir como **plantilla base** para nuevos proyectos TempooDev.

---

## 🧩 Stack principal

| Área | Tecnología | Descripción |
|------|-------------|--------------|
| Backend | .NET 10 + Aspire | API modular y orquestación |
| Frontend | Angular 20 | SPA moderna con ESLint Flat config |
| Base de datos | PostgreSQL | Principal persistencia EF Core |
| Infraestructura | Aspire AppHost | Orquestación de API + Angular + DB + Mailpit |
| Testing | xUnit / Jasmine | Pruebas de integración y UI |
| CI/CD | GitHub Actions | Lint, tests, build |

---

## 📅 Roadmap del proyecto

| Semana | Tema | Estado |
|--------|------|--------|
| ✅ Semana 1 | Base + Catálogo | Finalizada |
| ✅ Semana 2 | Pedidos + Facturas MVP | Finalizada |
| 🟣 Semana 3 | Eventos + Outbox | En curso |
| ⏳ Semana 4 | Observabilidad + Auth | Planificada |
| 🔮 Futuro | Feature Flags, CSV, Multi-tenant | Ideas |

---

## 🎥 Directos y contenido

Sigue la serie en Twitch → **[TempooDev](https://twitch.tv/tempoodev)**  
Todos los episodios quedan listados en la sección [🎥 Serie Twitch / YouTube](./10.-Serie-Twitch-YouTube).

---

## 🧠 ¿Por qué este proyecto?

- Porque las plantillas reales se entienden mejor **viendo el proceso, no solo el código**.  
- Porque .NET + Angular siguen siendo un combo sólido para SaaS y backoffice.  
- Porque Aspire cambia totalmente la **experiencia de desarrollo local**.

---

> 💡 Si clonas este proyecto, puedes usarlo como plantilla base (`Use this template`) o seguir las guías en [📘 8. DX y Scripts útiles](./8.-DX-y-Scripts-útiles).

---
