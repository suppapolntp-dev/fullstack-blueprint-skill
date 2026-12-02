# 02. Backend Specification, Clean Architecture & Global Config

> **Language-Agnostic Principle:** กฎ Clean Architecture, `.env`/`.env.local`, `camelCase` API Contract, Security และ Structured Logging ในไฟล์นี้ใช้ได้กับ **ทุกภาษา/Framework** (Python FastAPI, TypeScript/Node, C# .NET, Go ฯลฯ) โดยตัวอย่างโครงสร้างด้านล่างใช้ **Python 3.11+ / FastAPI** เป็นแม่แบบอ้างอิง  
> **Agent Directive:** Write all Use Cases, Repositories, Handlers, and Domain entities in a **Junior-Friendly, straightforward step-by-step style** (read `04-oop-clean-architecture-rules.md`) — use clear `if / else`, `for`, and direct helper methods; do NOT hide simple logic behind unnecessary metaprogramming, dynamic factories, or over-abstracted generics.

---

## 1. Clean Architecture Solution Structure (`backend/`)

```text
backend/
├── .env                                # Shared non-secret defaults (committed to Git)
├── .env.example                        # Template of all required env keys (committed to Git)
├── .env.local                          # Local secrets & overrides (GITIGNORED — NEVER commit!)
├── src/
│   ├── config/                         # Global settings, .env/.env.local loader, DB & JWT config
│   │   └── settings.py                 # Pydantic BaseSettings with startup validation
│   ├── domain/                         # Enterprise Core: Entities, Value Objects, Repository Interfaces (ABCs)
│   │   ├── entities/                   # Pure Python domain models (e.g. User)
│   │   └── repositories/               # Abstract repository interfaces (no SQLAlchemy imports here)
│   ├── usecases/                       # Application Business Rules (register, login, get_profile, CRUD)
│   ├── interface/                      # Interface Adapters: FastAPI Routers, Pydantic Schemas, Concrete Repositories
│   │   ├── handlers/                   # FastAPI route handlers
│   │   └── repositories/               # Concrete repository implementations
│   └── infrastructure/                 # Frameworks & Drivers: DB connection, ORM models, JWT provider, Password hashing, ProblemDetails handler
├── tests/                              # Unit & integration tests (pytest)
├── Dockerfile
├── pyproject.toml
└── requirements.txt
```

### Dependency Rule
- `domain/` depends on **nothing** (pure Python — no FastAPI, no SQLAlchemy).
- `usecases/` depends **only** on `domain/`.
- `interface/` depends on `usecases/` and `domain/`.
- `infrastructure/` implements interfaces from `domain/` and wires everything together for FastAPI.

---

## 2. Global Environment & Secret Management (`.env` & `.env.local`)

ห้าม Hardcode Connection String, JWT Secret, API Key, CORS Origins หรือ Port ในโค้ดเด็ดขาด ให้แยกเก็บเป็นลำดับชั้นชัดเจน:

| ไฟล์ | สถานะ Git | หน้าที่และสิ่งที่เก็บ |
| :--- | :---: | :--- |
| **`.env.example`** | Commit | แม่แบบรวมชื่อตัวแปรทั้งหมดที่ระบบต้องใช้ (ใส่ค่าตัวอย่างปลอมหรือเว้นว่างไว้ เช่น `JWT_SECRET=change-me`) |
| **`.env`** | Commit | ค่า Default กลางที่ไม่ใช่ความลับ ใช้เหมือนกันทั้งทีม (เช่น `APP_NAME=App`, `API_PREFIX=/api/v1`, `LOG_LEVEL=INFO`, `DEFAULT_PAGE_SIZE=20`) |
| **`.env.local`** | **Gitignored** | ความลับและค่าเฉพาะเครื่อง Dev (`DATABASE_URL`, `JWT_SECRET`, `CORS_ORIGINS`, Third-party API Keys) — **ต้อง Override `.env` เสมอ** |
| **OS / Container Env** | Runtime | ใน Staging / Production ให้ Inject ผ่าน Environment Variables ของ Server/Docker โดยตรง (ไม่ต้องวาง `.env.local`) |

### 2.1 Strongly-Typed Global Settings (`src/config/settings.py`)
ใช้ `pydantic-settings` โหลด `.env` แล้วทับด้วย `.env.local` (ตัวหลังชนะตัวแรก) และ **Validate ตอน Startup** ทันที หากขาดค่าสำคัญให้ App ล้มทันทีพร้อมข้อความชัดเจน (Fail-Fast):

```python
from functools import lru_cache
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    app_name: str = "CleanArchAPI"
    app_env: str = "development"
    api_prefix: str = "/api/v1"
    log_level: str = "INFO"

    # Required secrets (must come from .env.local or OS env)
    database_url: str = Field(..., min_length=10)
    jwt_secret: str = Field(..., min_length=32)
    jwt_algorithm: str = "HS256"
    jwt_expire_minutes: int = 60

    # Comma-separated origins, e.g. "http://localhost:4200"
    cors_origins: str = "http://localhost:4200"

    model_config = SettingsConfigDict(
        env_file=(".env", ".env.local"),
        env_file_encoding="utf-8",
        extra="ignore",
    )


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

### 2.2 กฎฝั่ง Frontend (`APP_CONFIG` — ห้ามเอา `.env` Backend ไปปน)
- Angular ห้ามอ่านไฟล์ `.env` ของ Backend หรือเก็บ Secret ใดๆ ในฝั่ง Browser
- ค่าคอนฟิกฝั่งหน้าบ้าน (เช่น `apiBaseUrl: '/api/v1'`, `defaultPageSize: 20`, `enableApiToggle: true`) ให้ดึงผ่าน `APP_CONFIG` (`InjectionToken<AppConfig>`) และใช้ `proxy.conf.json` ชี้ `/api` ไปที่ Backend URL เฉพาะตอน Dev

---

## 3. API Naming, Pagination & RFC 7807 Error Contract

Every endpoint MUST return consistent JSON payloads and standard HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `422`, `500`).

### 3.1 JSON Field Naming & Pagination Standard
- **API Boundary MUST use `camelCase`:** แม้ภายใน DB (`snake_case`) หรือ Backend (เช่น Python `snake_case` / Go `PascalCase`) จะตั้งชื่อตามมาตรฐานของภาษานั้น แต่ JSON Request/Response ที่คุยกับ Frontend ต้องแปลงเป็น `camelCase` เสมอ (เช่นใน Pydantic ตั้ง `alias_generator=to_camel, populate_by_name=True`) เพื่อไม่ให้ FE กับ BE ชื่อฟิลด์ไม่ตรงกัน
- **Standard Paginated Response (`PagedResult<T>`):** ทุก List API ที่มี Pagination ต้องคืนโครงสร้างเดียวกัน:
  ```json
  {
    "items": [],
    "totalCount": 0,
    "page": 1,
    "pageSize": 20
  }
  ```

### 3.2 Auth & Health Endpoints (`/api/v1/auth`, `/api/v1/health`)
| Method | Endpoint | Purpose | Auth |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | สมัครสมาชิกใหม่ (hash password, ตรวจ email/username ซ้ำ, คืนข้อมูล user) | Public |
| `POST` | `/api/v1/auth/login` | ตรวจสอบ credentials และออก JWT Access Token | Public |
| `GET` | `/api/v1/auth/me` | คืนข้อมูล User ปัจจุบันจาก JWT Token | Bearer JWT |
| `GET` | `/api/v1/health` | ตรวจสถานะ API และทดสอบ Query Database จริง (`SELECT 1`) | Public |

### 3.3 Standard Error Format (RFC 7807 `ProblemDetails`)
- **Global Exception Handler:** ทุก Error (`4xx` / `5xx`) ต้องคืน JSON รูปแบบ RFC 7807 พร้อม `correlationId` เพื่อให้ Frontend และ Backend ไล่ Log ตรงกันได้ทันที:
  ```json
  {
    "type": "https://httpstatuses.com/400",
    "title": "Validation Failed",
    "status": 400,
    "detail": "ข้อมูลไม่ถูกต้อง กรุณาตรวจสอบอีกครั้ง",
    "correlationId": "req_01J...",
    "errors": {
      "email": ["รูปแบบอีเมลไม่ถูกต้อง"]
    }
  }
  ```

---

## 4. Security, Secret Hygiene & Runtime Logging Rules
1. **Password Hashing:** ใช้ `bcrypt` / `argon2` เสมอ ห้ามเก็บ plain-text password
2. **JWT & Auth:** ใช้ Secret จาก `get_settings()` (ห้าม Hardcode) พร้อม `exp` claim และ Algorithm ที่ชัดเจน
3. **No Mass Assignment:** ห้ามโยน Request Dict/JSON เข้า ORM Model หรือ DB Query ตรงๆ ต้อง Map ผ่าน Explicit Schema/DTO เสมอ
4. **File Upload Guard (ถ้ามี):** ต้องตรวจทั้งขนาดไฟล์สูงสุด (Max Size) และ Allowlist ของ Content-Type / นามสกุลไฟล์ ก่อนบันทึก
5. **CORS & `.gitignore`:** อ่าน `cors_origins` จาก Settings (ห้าม `["*"]` คู่กับ Credentials) และต้องมี `.env.local` ใน `.gitignore` ตั้งแต่วันแรก
6. **Structured Runtime Logging (ห้ามทิ้ง `print()`):**
   - ห้ามใช้ `print()` หรือ `console.log()` ทิ้งไว้ในโค้ด Production ให้ใช้ Structured Logger ของภาษา (เช่น `logging` / `structlog` / `Serilog`)
   - **Never Log Secrets:** ห้าม Log `password`, `JWT`, `Authorization` header, `DATABASE_URL` หรือ API Key ลง Log เด็ดขาด (ต้อง Mask เป็น `***`)
   - แนบ `X-Correlation-ID` (รับจาก Request Header หรือสร้างใหม่ถ้าไม่มี) ใน Log และ Error Response ทุกครั้ง
