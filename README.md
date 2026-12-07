# Showcase App — OB-GYN Clinic Management System

This is the **one running application** that grows incrementally across the OB-GYN Clinic semester plan (`student showcase apps/obgyn-clinic-detailed-plan.md`). Instead of disconnected homework snippets, this folder holds a single, coherent, incrementally-built, GitHub-portfolio-worthy project — same philosophy as `showcase-app/` (the Campus Study-Group Manager), applied to a clinic domain.

## The idea

A clinic operations tool: register patients and doctors, book and manage appointments, track staff and roles, catch double-booking before it happens, and give the front desk a dashboard of what's going on. Real enough to demo to a recruiter, scoped enough to build module by module.

## How it grows, module by module

| Milestone folder | Maps to plan phase | What it adds |
|---|---|---|
| `module-01-console-oop` | Phase 0, Weeks 1-2 | Plain Java console app: `Patient`/`Doctor` classes, encapsulation, constructors, static counters, `Scanner` menu |
| `module-02-interfaces-collections-exceptions` | Phase 0, Week 3 | `Person` interface implemented by `Patient`/`Doctor`; `ArrayList`-backed clinic registry; custom checked exceptions replace silent failures ("Clinic Lite" milestone) |
| `module-03-spring-boot-hardcoded` | Phase 2 | Becomes a real web API: Spring Boot, layered `Controller → Service`, GET/POST endpoints, still in-memory data |
| `module-04-jpa-mysql-crud` | Phase 3 | Data survives restarts: Spring Data JPA entities + repositories backed by MySQL, full CRUD, proper DTOs, `ResponseEntity` status codes |
| `module-05-relationships-business-rules` | Phase 4 | `Appointment` links `Patient`↔`Doctor` via `@ManyToOne`; `Staff`/`Role` enum; double-booking & past-date booking rejected in the service layer; global `@ControllerAdvice` error handling |
| `module-06-react-frontend` | Phase 5-6 | Frontend rebuilt as a React SPA (Vite + `react-router-dom`) consuming the backend as an API — full CRUD from the browser, proper CORS config |
| `module-07-reports-dashboard` | Phase 7 | Aggregate JPQL queries (doctor workload, new patients this month) + a React dashboard with `recharts` |
| `module-08-auth-security` | Phase 8 | Spring Security login for staff, BCrypt password hashing, protected API routes, a real login screen gating the app |
| `module-09-billing-invoicing` | Stretch, Phase 9 | `Invoice` entity linked to a visit, payment status tracking (`PAID`/`PENDING`/`OVERDUE`), a billing dashboard reusing the Phase 7 reporting pattern |

Each milestone is a **complete, runnable project in its own folder** — check out any one folder to see exactly what that stage looks like, or follow the whole sequence to watch the app grow from a `Scanner` menu into a secured, database-backed, React-fronted clinic system.

## Why this matters for a recruiter

A `Patient.java` file from a homework folder proves you can write a class. This repo proves you can grow a real system: model a domain, persist it, secure it, expose it as an API, and build a UI on top — the exact arc of a junior engineer's first year on the job.
