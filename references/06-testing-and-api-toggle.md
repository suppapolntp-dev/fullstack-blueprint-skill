# 06. Testing Workflow & Navbar API Toggle (Database-First + Anti-Hardcode Kill-Switch)

> **Scope:** Applies to the end-to-end build order (Database -> Backend API -> Frontend) and runtime verification during development.  
> **Agent Directive:** Never build Frontend pages with mock data before the Database and Backend API are ready and tested. Every Angular page MUST support and pass the Top Navbar `API: ON / OFF` kill-switch test to prove zero hardcoded data exists.

---

## 1. ลำดับการพัฒนาและเทสต์ (Database -> Backend API -> Frontend)

เพื่อป้องกันไม่ให้ AI เขียนหน้าเว็บสวยแต่ข้างใน Hardcode ข้อมูลปลอมไว้ ให้ทำเรียงลำดับทีละชั้นอย่างเคร่งครัด:

### ขั้นที่ 1: Database First (PostgreSQL)
1. สร้าง Database Schema ครบทั้ง 28 ตารางตาม `03-database-postgres.md` ผ่าน EF Core Code-First Migrations
2. เปิดใช้ Row-Level Security (RLS) และสร้าง Indexes ให้เรียบร้อย
3. รัน **Database Seeder** เพื่อใส่ข้อมูลจริงตั้งต้น (Master Permissions, Default 6 Roles: `User`, `Operation`, `HR`, `Accounting`, `Admin`, `IT`, ข้อมูล Tenant/Company/Branch ตัวอย่าง, Shift Definitions, Leave Types/Policies, Tax Brackets, SSO Configurations และบัญชีผู้ใช้ทดสอบ)
4. **Verification:** ตรวจใน PostgreSQL โดยตรงว่ามีตารางและข้อมูล Seed ครบจริงก่อนเริ่มเขียน API

### ขั้นที่ 2: Backend API Second (FastAPI / Clean Architecture)
1. สร้าง Endpoints ใน `02-backend-fastapi.md` ให้เชื่อมต่อกับ PostgreSQL จริงทั้งหมด (ห้าม Return List จำลองใน Handler/UseCase)
2. **Verification:** ยิงทดสอบทุก Endpoint ผ่าน `pytest` / Swagger / `.http` ให้ครบทั้ง:
   - Happy Path (JWT / Auth, Create/Read/Update, คำนวณ Business Logic)
   - Authorization & Tenant Isolation (เช็ก 401/403 และยืนยันว่าสลับ Company/Branch แล้วข้อมูลไม่ปนกัน)
   - Validation & Error Path (คืน RFC 7807 `ProblemDetails` ถูกต้อง)

### ขั้นที่ 3: Frontend Angular Third (ต่อ API จริงตั้งแต่วันแรก)
1. เมื่อ Database และ Backend API พร้อมใช้งานและเทสต์ผ่านแล้ว จึงเริ่มสร้างหน้าเว็บใน `01-frontend-angular.md`
2. **ห้าม** สร้าง Array ข้อมูลจำลองชั่วคราวใน Component หรือ Service เพื่อรอดูหน้าตา UI เด็ดขาด ต้องเรียก `/api/v1/...` ผ่าน `HttpClient` ตั้งแต่วันแรก
3. **Verification:** ทดสอบทุกหน้าด้วยปุ่ม **`API: ON / OFF`** บน Top Navbar ตามขั้นตอนในหมวดที่ 2 และ 3 ด้านล่าง

---

## 2. ปุ่มเปิด-ปิด API บน Top Navbar (`API: ON / OFF` Kill-Switch)

บน Top Utility Header ของ `AppShellComponent` (ข้างๆ Company/Branch Switcher) ต้องมีปุ่มสลับสถานะ **`API: ON`** / **`API: OFF`** เพื่อให้ผู้พัฒนาหรือเจ้าของโปรเจกต์กดทดสอบจับผิดการ Hardcode ได้ทันทีทุกหน้า

### 2.1 กฎหน้าตาปุ่มบน Navbar (UI Rules — ยึดตาม `05-ux-ui-design-rules.md`)
- แสดงปุ่มเมื่อ `APP_CONFIG.enableApiToggle === true` (เปิดใน Development/Staging และปิดใน Production config)
- **ห้ามใช้ Badge Pill:** ใช้ `<button type="button">` ขอบเรียบ `1px solid var(--border-subtle)` พื้นหลัง `var(--action-secondary-bg)` ภายในวาง Status Dot `6px × 6px` + ข้อความตรงๆ:
  - เมื่อเปิด: จุดสี `var(--status-success-fg)` + ข้อความ **`API: ON`**
  - เมื่อปิด: จุดสี `var(--status-danger-fg)` + ข้อความ **`API: OFF`**

### 2.2 โครงสร้างโค้ดระดับ Junior (อ่านง่าย ตรงไปตรงมา)

#### 1) `src/app/core/http/api-toggle.service.ts`
เก็บสถานะเปิด/ปิด API ด้วย `signal<boolean>` แบบเรียบง่าย (บันทึก flag ชั่วคราวใน `sessionStorage` เฉพาะสถานะปุ่มทดสอบนี้ เพื่อให้กด Refresh หน้าแล้วปุ่มยังค้างสถานะ `OFF` สำหรับเทสต์ต่อได้):

```ts
import { Injectable, signal } from '@angular/core';

const API_TOGGLE_STORAGE_KEY = 'hrm_dev_api_enabled';

@Injectable({ providedIn: 'root' })
export class ApiToggleService {
  readonly isApiEnabled = signal<boolean>(this.readInitialState());

  toggleApi(): void {
    const nextValue = !this.isApiEnabled();
    this.isApiEnabled.set(nextValue);
    sessionStorage.setItem(API_TOGGLE_STORAGE_KEY, String(nextValue));
  }

  private readInitialState(): boolean {
    const saved = sessionStorage.getItem(API_TOGGLE_STORAGE_KEY);
    if (saved === 'false') {
      return false;
    }
    return true;
  }
}
```

#### 2) `src/app/core/http/api-toggle.interceptor.ts`
ดักคำขอที่ส่งไปยัง `/api/*` เป็นตัวแรกใน `withInterceptors(...)` หากปุ่มถูกกดปิด (`isApiEnabled() === false`) ให้บล็อกการยิง Request และคืนค่า Error `503 Service Unavailable` ในรูปแบบ RFC 7807 `ProblemDetails` ทันที:

```ts
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { throwError } from 'rxjs';
import { ApiToggleService } from './api-toggle.service';

export const apiToggleInterceptor: HttpInterceptorFn = (req, next) => {
  const apiToggleService = inject(ApiToggleService);

  if (!req.url.startsWith('/api')) {
    return next(req);
  }

  if (apiToggleService.isApiEnabled()) {
    return next(req);
  }

  const problemDetails = {
    type: 'https://httpstatuses.com/503',
    title: 'API ถูกปิดสำหรับการทดสอบ (API: OFF)',
    status: 503,
    detail: 'ระบบจำลองสถานะขาดการเชื่อมต่อ API เพื่อตรวจสอบว่าหน้าจอนี้ไม่ได้ Hardcode ข้อมูลไว้'
  };

  const blockedResponse = new HttpErrorResponse({
    status: 503,
    statusText: 'Service Unavailable',
    url: req.url,
    error: problemDetails
  });

  return throwError(() => blockedResponse);
};
```

#### 3) การทำงานเมื่อกดปุ่มบน `AppShellComponent`
- เมื่อกดปุ่ม `API: ON / OFF` ให้เรียก `this.apiToggleService.toggleApi()`
- หลังจากสลับสถานะแล้ว ให้ Trigger โหลดข้อมูลของหน้าปัจจุบันใหม่ (หรือกดปุ่ม **ลองใหม่อีกครั้ง (Retry)** ใน `<app-state-container>` / สลับไปเมนูอื่นแล้วกลับมา)
- **กฎเหล็กใน Service / Component:** เมื่อเกิด Error จาก HTTP ห้ามเขียน `catchError(() => of(FALLBACK_MOCK_DATA))` เด็ดขาด ต้องตั้งค่า `errorMessage.set(...)` แล้วให้ `<app-state-container>` แสดง **Error State** เสมอ

---

## 3. วิธีใช้ปุ่มตรวจจับว่า AI แอบ Hardcode หรือไม่ (Verification Checklist)

ใช้ขั้นตอนนี้ตรวจทุกหน้าจอ (ทั้ง 22 หน้าใน `01-frontend-angular.md`) ก่อนถือว่างานเสร็จสมบูรณ์:

| ขั้นตอนทดสอบ | สถานะปุ่ม | พฤติกรรมที่ต้องเห็น (Pass) | สัญญาณจับผิดว่า AI แอบ Hardcode (Fail — ต้องสั่งแก้ทันที) |
| :--- | :---: | :--- | :--- |
| **1. โหลดข้อมูลปกติ** | `API: ON` | หน้าจอแสดง Loading Skeleton ชั่วครู่ แล้วแสดงข้อมูลจริงจาก PostgreSQL ผ่าน Backend API | ข้อมูลโผล่ทันทีโดยใน Browser DevTools Network ไม่มี Request ยิงไป `/api/v1/...` |
| **2. สลับปิด API แล้วโหลดซ้ำ / สลับหน้า** | `API: OFF` | ทุกส่วนที่ต้องดึงข้อมูลจาก API เข้าสู่ **Error State** แสดง Inline Error Banner (กรอบ `1px solid var(--border-subtle)` + `<app-status-indicator>` สี `danger` ห้ามขอบซ้ายสีแดง) พร้อมข้อความ `API ถูกปิดสำหรับการทดสอบ (API: OFF)` และปุ่ม Retry | ยังมีรายชื่อพนักงาน, ยอดเงินเดือน, ตัวเลขโควตาวันลา, กะงาน, Dropdown แผนก หรือสถิติใดๆ โผล่ค้างบนหน้าจอ |
| **3. กดปุ่ม Retry ขณะปิด API** | `API: OFF` | หน้าจอยังคงอยู่ใน Error State และไม่มีข้อมูลปลอมหลุดออกมา | กด Retry แล้วข้อมูลกลับมาแสดง หรือแอปค้างหน้าขาว/พังเงียบๆ |
| **4. สลับกลับมาเปิด API แล้วกด Retry** | `API: ON` | หน้าจอกลับมาโหลด Skeleton และแสดงข้อมูลจริงจาก DB ได้ทันทีโดยไม่ต้อง Refresh ทั้งเบราว์เซอร์ | กด Retry แล้วไม่ดึงข้อมูลใหม่ หรือ Error Banner ไม่ยอมหายไป |

---

## 4. กติการายงานผล Test ของ AI และแนวทางจัดการเมื่อเจอ Error (AI Test Status & Error Triage Protocol)

ทุกครั้งที่ AI รัน Build, Lint, Unit/Integration Test หรือ API Check ต้องรายงานผลตามกติกานี้เสมอ (**ห้ามเดาหรือเคลม `PASS` โดยไม่ได้รันจริงหลังแก้ครั้งสุดท้าย**):

1. **รายงานสถานะชัดเจน 4 ระดับ:**
   - `PASS` — รันคำสั่งจริงหลังแก้โค้ดครั้งสุดท้ายแล้วผ่านครบ 100% (ระบุจำนวนเคส/ขอบเขตที่รัน)
   - `FAIL` — มีเคสพัง Build ไม่ผ่าน หรือ Runtime Error (ห้ามซ่อนหรือข้าม Assert)
   - `BLOCKED` — รันไม่ได้เพราะขาด Env/DB/Service ภายนอก (ระบุสิ่งที่ขาดตรงๆ)
   - `NOT RUN` — ยังไม่ได้รัน (ห้ามเขียนว่าผ่าน)
2. **เมื่อเจอ Error ต้องไล่ 4 ขั้นก่อนแก้หรือถาม:**
   - **ชี้จุดเกิดเหตุ + Error จริง:** ระบุไฟล์/Method/Endpoint ที่พัง และยก Error Message สำคัญแบบกระชับ
   - **วิเคราะห์สาเหตุ (Root Cause):** อธิบายว่าทำไมถึงพัง (เช่น Schema ไม่ตรง, ขาด Key ใน `.env.local`, Type mismatch, CORS/Proxy ผิด)
   - **เสนอทางแก้ (Propose Fix / Options):**
     - ถ้าเป็นบั๊กตรงไปตรงมา (เช่น Import ผิด, Type error, Missing await) ให้บอกสาเหตุแล้วแก้ + รันเทสต์ซ้ำทันที
     - ถ้ากระทบ Architecture, Database Schema, หรือมีทางเลือกหลายทาง ให้ **เสนอ 2 ทางเลือกพร้อมข้อดี-ข้อเสียและทางที่แนะนำ** ให้ผู้ใช้ตัดสินใจก่อนลงมือ
   - **รันยืนยันซ้ำ + ลง `ERROR_LOG.md`:** หลังแก้ต้องรันคำสั่งเดิมซ้ำให้เห็น `PASS` จริง และบันทึกสาเหตุ + แนวทางป้องกันลง `ERROR_LOG.md` ตามกฎใน [`07-implementation-benchmark-rules.md`](./07-implementation-benchmark-rules.md)

> **หลังตรวจผ่านครบแล้ว:** ต้องบันทึกผลลง Log (`BENCHMARK_LOG.md` / `PAGE_LOG.md` / `ERROR_LOG.md`) และแสดงตารางสรุปท้ายคำตอบตามกฎใน [`07-implementation-benchmark-rules.md`](./07-implementation-benchmark-rules.md) ทุกครั้ง
