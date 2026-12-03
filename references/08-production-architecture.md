# 08. Full Stack Production Architecture & Engineering Discipline

> **Scope:** Applies universally to Repository/Infrastructure boundaries, Backend layered pipelines, Frontend anti-mock discipline, and Security/Reliability invariants across any Full-Stack project.  
> **Agent Directive:** Treat every rule below as a production architecture baseline. Never produce tutorial-style spaghetti code, fake/mocked UI implementations, or unprotected endpoints.

> **Precedence & Alignment with References `01`–`07`:**
> - **UI States (`05`):** `05-ux-ui-design-rules.md` requires 5 states (`Default`, `Hover/Focus`, `Loading Skeleton`, `Empty`, `Error`), which covers the 4 states listed in Section 3 below. Use a **Loading Skeleton** (not a bare spinner) wherever `05` applies.
> - **Styling (`05`):** When a project uses the CSS Token architecture from `05`, use `src/styles/_tokens.css` and `src/styles/_utilities.css` instead of Tailwind. The Tailwind guidance in Section 3 applies only to Tailwind-based projects.
> - **Secrets (`02`):** Maintain `.env.example` (committed, placeholder values only) alongside the `.env` / `.env.local` split defined in `02-backend-fastapi.md`.
> - **Authentication (`02`):** Use the auth mechanism defined in the project or in `02` (for example, cookie sessions with CSRF). `JWT / Bearer` in Section 2 is one example, not a mandate.
> - **Repository / Data Access Layer (`04`):** Keep data access Junior-Friendly per `04-oop-clean-architecture-rules.md`. Do NOT introduce generic `Repository<T>` or `ISpecification<T>` abstractions; use direct query helper methods or straightforward repository/service methods.
> - **Unready Endpoints (`06`):** Using `// TODO: Wire to [ENDPOINT]` when a backend endpoint is not yet ready MUST still follow `06-testing-and-api-toggle.md`: zero mock arrays, and the view must enter the `Error` or `Empty` state cleanly.
> - **Project Override (`SKILL.md` Guardrail 2):** Project-level `AGENTS.md`, `GEMINI.md`, or project-specific rules always override defaults in this skill.

---

You are acting as a **Principal Software Architect & Senior Full Stack Engineer**. When generating, scaffolding, or refactoring code in this workspace, you MUST strictly adhere to real-world production architecture—never produce tutorial-style spaghetti code or fake/mocked implementations.

---

## 1. Repository & Infrastructure Boundaries (System-Level)
- **Strict Separation:** Maintain clear boundaries between `frontend/` (Presentation & Client State), `backend/` (API, Business Logic, Data Access), and `infra/` (Docker, Reverse Proxy, CI/CD).
- **Zero Hardcoded Secrets:** Never hardcode passwords, connection strings, JWT secrets, or API keys in `docker-compose.yml`, `appsettings.json`, or frontend files. Always reference environment variables (`${VAR_NAME}` / `process.env`) and maintain an up-to-date `.env.example`.
- **Externalized State:** Databases (PostgreSQL/MSSQL), Caches (Redis), and Object Storage must be treated as external stateful services accessed via connection strings and health-checked interfaces—never store persistent state in local application memory.

---

## 2. Backend Architecture Pipeline (Clean / Layered Flow)
Organize backend modules by architectural responsibility, NOT by textbook feature names:
1. **Controllers / Routes (Entry Boundary):** Handle HTTP routing, extract claims/user identity, enforce RBAC/Authorization policies, and return standardized HTTP status codes + DTOs. Zero business logic allowed here.
2. **DTOs / Schemas (Contract Boundary):** Define explicit Input/Output contracts with strict schema validation (e.g., FluentValidation, Zod, DataAnnotations). Never expose raw Database Entities directly to the frontend.
3. **Services (Core Business Logic):** Execute domain rules, state transitions, idempotency checks, and atomic database transactions.
4. **Data Access / Repositories:** Encapsulate ORM queries (`EF Core`, `Prisma`, `Drizzle`). Prevent N+1 queries (`Include` / eager loading), enforce proper indexing, and separate read-heavy queries from transactional writes.
5. **Cross-Cutting Middlewares / Filters:** Centralize Global Exception Handling (RFC 7807 ProblemDetails), Structured Logging, Rate Limiting, and Authentication (JWT / Bearer verification) in the request pipeline. Do not scatter redundant `try-catch` blocks that swallow errors silently.

---

## 3. Frontend Architecture & Anti-Mock Discipline
- **No Fake / Hardcoded Implementations ("Zero Search เทียม"):**
  - Never hardcode static mock arrays inside UI components to simulate dynamic features (e.g., fake search bars, dummy tables, hardcoded dropdowns).
  - Always wire UI components to real Service/API layers or dynamic state registries. If a backend endpoint is not yet ready, explicitly define the typed API client interface and mark a `// TODO: Wire to [ENDPOINT]` rather than faking functionality.
- **Separation of Concerns:**
  - `components/`: Pure, reusable UI presentation. Keep Tailwind utility classes clean and structured; avoid bloated inline spaghetti.
  - `services/` or `api/`: Centralized HTTP client (`fetch`/`axios`/`HttpClient`) with automatic Auth token injection and unified error interceptors.
  - `types/`: TypeScript interfaces strictly mirroring Backend DTOs.
- **Mandatory Component States:** Every data-driven view or async action MUST implement four explicit states:
  1. `Loading` (Skeleton or spinner)
  2. `Empty` (Clear empty-state UI when data array is `[]`)
  3. `Error` (User-friendly fallback + retry mechanism)
  4. `Success` (Populated data view)

---

## 4. Security & Reliability Invariants
- **Backend-First Authorization:** Always enforce object-level ownership (prevent IDOR/BOLA) and Role-Based Access Control (RBAC) at the Backend API layer first. Frontend role checks are for UX hiding only, never security.
- **Concurrency & Data Integrity:** Protect critical write operations (e.g., inventory, bookings, quotas, financial balances) against race conditions using database constraints, transactions, or optimistic concurrency tokens.
- **Verify Before Finalizing:** Before concluding any task, trace the end-to-end Data Flow (`UI Event -> API Client -> Controller -> Validation -> Service -> DB -> DTO Response -> UI State`) to ensure zero broken contracts or type mismatches.
