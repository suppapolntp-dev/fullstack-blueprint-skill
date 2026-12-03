---
name: fullstack-blueprint-skill
description: >-
  Language-agnostic Full-Stack engineering blueprint and architectural ruleset that agents MUST read before designing, building, or modifying any project (any stack: Python, TypeScript/JS, C#, Go, etc.). Enforces Database-First design, .env/.env.local secret separation, camelCase API & pagination contracts, Junior-Friendly OOP, Zero-Hardcode, Anti-AI-Slop UI, API ON/OFF testing with honest error triage, and Page/Method/Error logging. Also enforces production Full-Stack architecture: frontend/backend/infra boundaries, Controller→DTO→Service→Repository→Middleware pipeline, zero-mock frontend, backend-first authorization (IDOR/RBAC), concurrency safety, and end-to-end data-flow verification.
---

# Full-Stack Engineering Blueprint (`fullstack-blueprint-skill`)

สกิลแม่บทสำหรับให้ Agent อ่านทำความเข้าใจสถาปัตยกรรมและกติกาทั้งหมด **ก่อนเริ่มเขียนโค้ดหรือออกแบบระบบ** ใช้ได้กับ **ทุกภาษาและทุก Stack** (Python, TypeScript/JS, C#, Go ฯลฯ) โดยไฟล์อ้างอิง `01` (Angular) และ `02` (FastAPI) เป็นแม่แบบอ้างอิงหลัก — หากโปรเจกต์ใช้ภาษาหรือ Framework อื่น ให้ยึดหลักการสถาปัตยกรรมเดียวกันทั้งหมด

---

## Mandatory Build & Verification Workflow

ดำเนินการเรียงตามลำดับ 5 ขั้นตอนอย่างเคร่งครัด (ห้ามข้ามไปเขียนหน้า UI พร้อม Mock Data ก่อน Backend/DB พร้อม):

```text
1. Database First ➔ 2. Backend & .env Config ➔ 3. Frontend & UI/UX ➔ 4. Test & API Toggle ➔ 5. Log (Page / Method / Error)
```

1. **Database First (`references/03-database-postgres.md`):**
   - ออกแบบ Schema บน PostgreSQL ด้วย `snake_case`, UUIDv7, `timestamptz` (UTC), `numeric(18,4)` สำหรับเงิน, Semantic String Codes (ห้าม Magic Integers) พร้อม Multi-Tenant RLS, Migration/Seed Safety และ Seed Data แบบ Idempotent
2. **Backend Clean Architecture, API Contract & Global Config (`references/02-backend-fastapi.md`, `references/04-oop-clean-architecture-rules.md`, `references/08-production-architecture.md`):**
   - แยก 4 Layers (`domain` -> `usecases/application` -> `interface/adapters` -> `infrastructure`) + `config` (ใช้ได้ทุกภาษา)
   - ยึด Production Layered Pipeline (`Controller → DTO/Schema → Service → Repository → Cross-Cutting Middleware`) และแยกขอบเขต `frontend/` / `backend/` / `infra/` ตาม `references/08-production-architecture.md`
   - จัดการค่า Global ด้วย `.env` (ค่ากลางไม่ลับ) + `.env.local` (Secrets บนเครื่อง — ห้าม Commit) และ Validate ตอน Startup
   - API Boundary ส่ง JSON แบบ `camelCase` + Pagination (`items`, `totalCount`, `page`, `pageSize`), คืน Error แบบ RFC 7807 `ProblemDetails` พร้อม `correlationId`, และห้าม Log Secrets
3. **Frontend & Anti-AI-Slop UI (`references/01-frontend-angular.md`, `references/05-ux-ui-design-rules.md`):**
   - Smart/Dumb Separation, Signals/State แยกตัวแปรชัดเจน, Zero Mock Data
   - ยึด Design Tokens (`_tokens.css`, `_utilities.css`, `_shared-layout.css`), 5 UI States, ห้าม Badge Pill และห้าม Directional Accent Border
4. **Testing, `API: ON / OFF` & Error Triage (`references/06-testing-and-api-toggle.md`):**
   - รันเทสต์จริง รายงานสถานะ 4 ระดับตรงไปตรงมา (`PASS` / `FAIL` / `BLOCKED` / `NOT RUN`)
   - เมื่อเจอ Error ให้วิเคราะห์ Root Cause, เสนอทางแก้ที่ชัดเจน, แก้ไขแล้วรันซ้ำจนผ่าน พร้อมทดสอบ `API: OFF` Kill-Switch
5. **Traceability Logging (`references/07-implementation-benchmark-rules.md`):**
   - บันทึกรอยเท้าทั้งระดับ **Project** (`BENCHMARK_LOG.md`), **Page & Method** (`PAGE_LOG.md` ในโฟลเดอร์ที่แตะ), และ **Error & Prevention** (`ERROR_LOG.md`) โดย Redact ความลับเสมอ

---

## Reference Index (On-Demand Loading)

เลือกเปิดอ่านไฟล์อ้างอิงเฉพาะหมวดที่เกี่ยวข้องกับงานในรอบนั้น เพื่อประหยัด Context:

| ไฟล์อ้างอิง | เนื้อหาหลัก | โหลดอ่านเมื่อ |
| :--- | :--- | :--- |
| [01-frontend-angular.md](./references/01-frontend-angular.md) | โครงสร้างโฟลเดอร์ Frontend, State/Signals, Interceptors, Guards, Proxy, No `console.log` | สร้าง/แก้หน้าเว็บ, Service, Guard, Interceptor |
| [02-backend-fastapi.md](./references/02-backend-fastapi.md) | Clean Architecture, `.env`/`.env.local`, `camelCase` API & Pagination, Security & Structured Logging | สร้าง/แก้ API Endpoint, UseCase, Repository, Config/`.env` |
| [03-database-postgres.md](./references/03-database-postgres.md) | PostgreSQL Schema Rules, Multi-Tenant RLS, Data Types, Migration & Idempotent Seed Safety | ออกแบบตาราง, Migration, Query, Seed Data |
| [04-oop-clean-architecture-rules.md](./references/04-oop-clean-architecture-rules.md) | Junior-Friendly Code, Zero-Hardcode, Rich Domain, Smart/Dumb & Shared Components (ทุกภาษา) | เขียน Business Logic, Method, Helper หรือ Refactor |
| [05-ux-ui-design-rules.md](./references/05-ux-ui-design-rules.md) | AI Slop Blacklist, No Badge, No Directional Accent Border, CSS Tokens, 5 UI States | เขียน HTML/CSS, Design System, Component UI |
| [06-testing-and-api-toggle.md](./references/06-testing-and-api-toggle.md) | ลำดับ DB->BE->FE, `API: ON / OFF` Kill-Switch, AI Test Status & Error Triage Protocol | รันเทสต์, ตรวจจับ Hardcode, หรือดีบัก Error |
| [07-implementation-benchmark-rules.md](./references/07-implementation-benchmark-rules.md) | กติกาเก็บ Log ระดับ Project, Page, Method และ `ERROR_LOG.md` (พร้อม Redact Secrets) | หลังจบงานแก้ไขโค้ด/สถาปัตยกรรม หรือเมื่อเจอ Error |
| [08-production-architecture.md](./references/08-production-architecture.md) | Repo/Infra boundaries (`frontend`/`backend`/`infra`, `.env.example`, external state), Backend pipeline `Controller→DTO→Service→Repository→Middleware`, Anti-Mock Frontend, Security & Reliability invariants, E2E data-flow trace | ขึ้นโครงสร้างโปรเจกต์ใหม่, ออกแบบ Module/Layer, ตรวจ Security/Concurrency, หรือก่อนปิดงาน |

---

## Non-Negotiable Guardrails (สรุปกฎเหล็กก่อนลงมือ)

1. **Language-Agnostic & Domain Isolation:** กฎสถาปัตยกรรมทั้งหมดใช้ได้กับ **ทุกภาษา/Framework**; ตัวอย่างหน้าจอ 22 หน้าหรือตาราง 28 ตารางในไฟล์อ้างอิงเป็นเพียง Blueprint ตัวอย่าง (ห้ามสร้างตาราง/หน้าเหล่านั้นติดไปกับโปรเจกต์อื่นที่ไม่เกี่ยวข้อง)
2. **Override Precedence:** หากโปรเจกต์ปลายทางมี `AGENTS.md`, `GEMINI.md` หรือ Rule เฉพาะโปรเจกต์ที่กำหนด Stack/Contract ต่างออกไป ให้ยึดของโปรเจกต์นั้นเป็นหลักเหนือค่า Default ในสกิลนี้
3. **Scope & Anti-Refactor Guardrail:** แก้ไขเฉพาะไฟล์และโมดูลที่อยู่ในขอบเขตงานที่สั่งเท่านั้น ห้ามไป Refactor เปลี่ยนโครงสร้างหรือย้ายไฟล์ส่วนอื่นที่ไม่เกี่ยวข้องโดยไม่ได้รับอนุญาต
4. **Junior-Friendly & Zero-Hardcode:** เขียนเรียงจากบนลงล่าง `if/else`, `for`, Early Return ตรงๆ ห้าม Nested Ternary, ห้าม Over-Engineering และห้ามฝัง Secrets/Business Rules/Mock Array ลงโค้ด
5. **No AI-Slop UI:** ห้ามใช้ Badge Pill และห้ามใช้ `border-left`/`border-top` แถบสีเน้นการ์ดหรือแบนเนอร์
6. **Honest Verification & Secret-Safe Logging:** ห้ามรายงาน `PASS` ถ้ายังไม่ได้รันตรวจหลังแก้งานครั้งสุดท้าย และห้ามบันทึก Password, Token หรือ Connection String ดิบลงใน Log
7. **Production Architecture & Backend-First Security:** แยกขอบเขต `frontend/` / `backend/` / `infra/` ชัดเจน, ห้ามส่ง Raw Database Entity ออก API โดยตรง, บังคับ Authorization/Ownership Check (IDOR/BOLA & RBAC) ที่ Backend ก่อนเสมอ, คุม Concurrency/Race Condition ใน Critical Writes ด้วย Constraints/Transactions/Optimistic Concurrency Tokens, และไล่ตรวจ Data Flow แบบ End-to-End (`UI Event -> API Client -> Controller -> Validation -> Service -> DB -> DTO Response -> UI State`) ก่อนปิดงานทุกครั้ง
