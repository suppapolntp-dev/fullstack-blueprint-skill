# 01. Frontend Specification & Architecture (Angular Standalone)

> **Target Product:** Clean Architecture Frontend (Angular Standalone Reference)  
> **Framework Baseline:** Angular v19+ (100% Standalone Components, Signals, `ChangeDetectionStrategy.OnPush`, Strict TypeScript) — หากโปรเจกต์ใช้ Framework อื่น (เช่น React/Next.js, Vue) ให้ยึดหลักการ Smart/Dumb, State แยกชัด, `API: ON/OFF`, Zero-Mock และ CSS Tokens แบบเดียวกัน  
> **Agent Directive:** Read this specification together with `02-backend-fastapi.md`, `04-oop-clean-architecture-rules.md`, `05-ux-ui-design-rules.md`, and `06-testing-and-api-toggle.md` before generating any Frontend code. ห้าม Mock Data ลอยๆ บน UI และห้ามทิ้ง `console.log()` ในโค้ด Production เด็ดขาด

---

## 1. Architectural Overview & Core Directives

1. **100% Standalone Architecture:** ห้ามสร้าง `NgModule` ใหม่เด็ดขาด ใช้ Standalone Components, Functional Guards (`CanMatchFn`, `CanActivateFn`), และ Functional Interceptors (`HttpInterceptorFn`) ทั้งระบบ
2. **Junior-Friendly Signals-First State (เรียบง่าย อ่านตรงๆ ไม่ซ่อนท่ายาก):**
   - ประกาศ `signal()` แยกตัวแปรชัดเจนใน Component/Service เช่น `isLoading = signal(false)`, `items = signal<EmployeeDto[]>([])`, `errorMessage = signal<string | null>(null)` **ห้าม** ห่อด้วย Generic State Wrapper ท่ายาก
   - ใช้ RxJS แบบพื้นฐานเท่าที่จำเป็น (เช่น `.pipe(takeUntilDestroyed(this.destroyRef))` สำหรับ HTTP Subscribe และ `debounceTime` สำหรับช่องค้นหา) **ห้าม** เขียน RxJS Operator ซ้อนยาวหลายชั้นที่ไล่อ่านยาก
   - เขียน Logic แบบเรียงเป็นขั้นๆ จากบนลงล่าง ใช้ `if / else` และ `for` พื้นฐาน ห้ามใช้ Ternary ซ้อนกันหรือ `.reduce()` ซับซ้อน (ยึดกฎใน `04-oop-clean-architecture-rules.md`)
3. **Zero Mock Data Rule:** ห้ามสร้าง array ข้อมูลจำลองฝังไว้ใน `.ts` หรือ template ของหน้าเว็บ ทุกหน้าจอต้องเชื่อมต่อกับ Backend API จริงผ่าน `data-access` services เท่านั้น
4. **OnPush Everywhere:** ทุก Component ต้องกำหนด `changeDetection: ChangeDetectionStrategy.OnPush`

---

## 2. Folder & Feature Structure

```text
src/
├── proxy.conf.json                     # Dev reverse proxy -> Backend API (Same-Origin Cookie)
├── styles/
│   ├── _tokens.css                     # Master CSS Custom Properties (60-30-10, 8pt Grid, Typography)
│   ├── _utilities.css                  # Global utilities (tabular-nums, status-dot, buttons, skeleton)
│   ├── _shared-layout.css              # Shared page/card/section layout classes (@import in component CSS)
│   └── styles.css                      # Global entrypoint importing tokens & base reset
└── app/
    ├── app.config.ts                   # ApplicationConfig, provideRouter, provideHttpClient, APP_CONFIG
    ├── app.routes.ts                   # Root lazy-loaded route tree with canMatch guards
    ├── core/                           # Singleton services, auth/session, tenant context, interceptors
    │   ├── config/
    │   │   └── app-config.token.ts     # InjectionToken<AppConfig> loaded from environment/assets
    │   ├── auth/
    │   │   ├── auth-session.store.ts   # Current user, active tenant/company/branch, permissions signals
    │   │   ├── auth.guard.ts           # sessionGuard, guestOnlyGuard
    │   │   └── permission.guard.ts     # permissionGuard('attendance.approve')
    │   ├── http/
    │   │   ├── api-toggle.service.ts        # Signal-based API ON/OFF switch for anti-hardcode testing
    │   │   ├── api-toggle.interceptor.ts    # Blocks /api/* with 503 ProblemDetails when API toggle is OFF
    │   │   ├── credentials.interceptor.ts   # withCredentials: true + XSRF token header
    │   │   ├── tenant-context.interceptor.ts # Injects X-Company-Id / X-Branch-Id headers
    │   │   └── problem-details.interceptor.ts # Maps RFC 7807 ProblemDetails + 401 session expiry
    │   ├── directives/
    │   │   └── has-permission.directive.ts # *appHasPermission="'payroll.run'"
    │   └── layout/
    │       ├── app-shell.component.ts  # Enterprise sidebar + top bar (company/branch switcher + API ON/OFF toggle)
    │       └── auth-shell.component.ts # Clean centered shell for login/company selection
    ├── shared/                         # Reusable Dumb/Presentational components (NO HttpClient!)
    │   ├── ui/
    │   │   ├── data-table/             # Generic server-side paginated/sorted high-density table
    │   │   ├── state-container/        # Enforces Loading/Empty/Error/Data wrapper
    │   │   ├── status-indicator/       # Status Dot + Semantic Text (Strict NO BADGE policy)
    │   │   ├── slide-drawer/           # Detail inspection / quick action drawer
    │   │   ├── confirm-dialog/         # Confirmation modal for destructive/approval actions
    │   │   └── form-field/             # Standardized label, input wrapper, API validation error
    │   ├── models/
    │   │   └── api-response.model.ts   # PagedResult<T>, ProblemDetails, LookupItem
    │   └── utils/
    │       ├── pagination.helper.ts    # Simple buildPaginationParams() helper (No generic state wrappers)
    │       └── form-error.helper.ts    # Simple applyProblemDetailsErrors() helper for reactive forms
    └── features/                       # Domain verticals (lazy-loaded per route group)
        ├── auth/
        ├── portal/
        ├── organization/
        ├── employees/
        ├── attendance/
        ├── workflows/
        ├── payroll/
        └── settings/
```

### Internal Structure Inside Each Feature (`features/<domain>/`)
Every feature folder MUST separate responsibilities cleanly:
```text
features/attendance/
├── attendance.routes.ts                # Feature-level lazy routes
├── models/                             # API DTOs & UI ViewModels
├── data-access/                        # Injectable HTTP API services & feature stores
├── ui/                                 # Feature-specific dumb components
└── pages/                              # Smart container components bound to routes + PAGE_LOG.md per page (see 07-implementation-benchmark-rules.md)
```

---

## 3. Complete Screen & Route Inventory (เขียนหน้าอะไรบ้าง และแบ่งสิทธิ์ 6 บทบาทอย่างไร)

> **Role vs Permission Rule:** ระบบไม่แยกโฟลเดอร์หรือ Hardcode ชื่อ Role (`User`, `Operation`, `HR`, `Accounting`, `Admin`, `IT`) ในโค้ด Angular แต่ใช้ **22 หน้ากลาง** นี้ร่วมกัน แล้วคุมการเข้าถึงและการแสดงเมนูด้านซ้ายด้วย **Dynamic Permission Keys** จากฐานข้อมูล (`roles` + `role_permissions`) ผ่าน `permissionGuard` และ `*appHasPermission`

### 3.1 Default Role-to-Domain Mapping (สรุปการแบ่งหน้าให้ 6 บทบาท: User, Operation, HR, Accounting, Admin, IT)
| Role Profile | กลุ่มหน้าจอหลักที่ใช้งาน | ขอบเขตหน้าที่ในระบบ |
| :--- | :--- | :--- |
| **User** (พนักงานทั่วไป) | `/auth/*`, `/portal/*` | ลงเวลาเข้า-ออกงาน, ดูกะงาน, ยื่นใบลา/ขอ OT/แก้เวลา, ดูและดาวน์โหลดสลิปเงินเดือน |
| **Operation** (ผจก.สาขา/หัวหน้าทีม) | `/portal/*`, `/employees/*` (ดูทีม), `/attendance/*`, `/workflows/inbox` | จัดตารางกะ `Roster Matrix`, ตรวจบันทึกเวลาสาย/ขาดรายวัน, อนุมัติคำขอลา/OT/แก้เวลาของลูกทีม |
| **HR** (ฝ่ายบุคคล) | `/org/departments-positions`, `/employees/*`, `/attendance/*`, `/workflows/*`, `/payroll/*` | จัดผังแผนก/ตำแหน่ง, รับพนักงานใหม่ (`Onboarding`), ตั้งกะ/นโยบายวันลา/สายอนุมัติ, อนุมัติขั้น HR, เตรียมตัดรอบเงินเดือน |
| **Accounting** (บัญชี/การเงิน) | `/employees/:id` (ดูสัญญา/ฐานเงินเดือน), `/payroll/*`, `/settings/audit-logs` | เปิด/ปิดงวดเงินเดือน, คำนวณเงินเดือน-OT-ประกันสังคม-ภาษี ภ.ง.ด.1, Lock งวด, ตรวจ Audit Log |
| **Admin** (ผู้ดูแลระดับบริษัท/Tenant) | `/org/*`, `/employees/*`, `/workflows/*`, `/payroll/periods`, `/settings/*` | ตั้งค่าบริษัทย่อย/สาขา, กำหนดสายอนุมัติ, จัดการสิทธิ์และภาพรวมทั้งองค์กร |
| **IT** (ดูแลระบบและความปลอดภัย) | `/org/companies-branches`, `/workflows/approval-routes`, `/settings/*` | ตั้งค่าพิกัด GPS Geofence & IP Whitelist, จัดการ Role & Permission Matrix (`RBAC`), ตรวจ `Audit Logs` |

### Group 1: Auth & Tenant Context (`/auth/*`)
| Route | Page Component | Primary Purpose & Key UI Capabilities | Required Permission | Default Roles |
| :--- | :--- | :--- | :--- | :--- |
| `/auth/login` | `LoginPageComponent` | Cookie/Session Login (Email/Username + Password), รองรับหน้าจอยืนยัน MFA/OTP เมื่อองค์กรเปิดใช้, แสดง Inline RFC 7807 errors | Public (Guest only) | All (`User`, `Operation`, `HR`, `Accounting`, `Admin`, `IT`) |
| `/auth/select-company` | `SelectCompanyPageComponent` | หน้าเลือก Context หลัง Login กรณี 1 บัญชีอยู่หลายบริษัทย่อย (Holding/Subsidiary) หรือหลายสาขา ส่งค่าเข้า `POST /api/v1/auth/switch-context` | Authenticated | All (Multi-company users) |

### Group 2: Executive & Employee Portal (`/portal/*` — Employee Self-Service / ESS)
| Route | Page Component | Primary Purpose & Key UI Capabilities | Required Permission | Default Roles |
| :--- | :--- | :--- | :--- | :--- |
| `/portal/dashboard` | `PortalDashboardPageComponent` | หน้าแรกของพนักงาน: ปุ่ม Web Check-in / Check-out พร้อมสถานะกะวันนี้, สรุปโควตาวันลาคงเหลือแบบตัวเลข `tabular-nums`, ตารางกะงาน 7 วันข้างหน้า, สรุปรายการรออนุมัติ (สำหรับ Manager) | Authenticated | `User`, `Operation`, `HR`, `Accounting`, `Admin`, `IT` |
| `/portal/my-attendance` | `MyAttendancePageComponent` | ประวัติการลงเวลาเข้า-ออกงานรายวันของตนเอง, แสดงสถานะสาย/ขาด/ลืมสแกนด้วย `<app-status-indicator>` และ Typography Hierarchy (ห้ามใช้ Directional Accent Border), ปุ่มยื่นขอแก้ไขเวลา (Time Adjustment Request) ผ่าน Drawer | `portal.attendance.read` | `User`, `Operation`, `HR`, `Accounting`, `Admin`, `IT` |
| `/portal/my-leaves` | `MyLeavesPageComponent` | ดูโควตาวันลาแยกประเภท, ฟอร์มยื่นใบลา (เลือกวัน/ครึ่งวัน/ชั่วโมง พร้อมแนบไฟล์), ติดตามสถานะสายอนุมัติ Step-by-Step, ยกเลิกใบลาที่ยังรออนุมัติ | `portal.leave.read` | `User`, `Operation`, `HR`, `Accounting`, `Admin`, `IT` |
| `/portal/my-overtime` | `MyOvertimePageComponent` | ยื่นคำขอทำ OT ล่วงหน้า/ย้อนหลัง (อ้างอิงกะงาน), ดูประวัติชั่วโมง OT ที่อนุมัติแล้วและสถานะการนำไปคิดเงินเดือน | `portal.overtime.read` | `User`, `Operation`, `HR`, `Accounting`, `Admin`, `IT` |
| `/portal/my-payslips` | `MyPayslipsPageComponent` | รายการสลิปเงินเดือนย้อนหลังรายงวด, พรีวิวรายละเอียดรายได้/รายการหัก/ประกันสังคม/ภาษีสะสม และดาวน์โหลด PDF | `portal.payslip.read` | `User`, `Operation`, `HR`, `Accounting`, `Admin`, `IT` |

### Group 3: Organization & Multi-Branch Structure (`/org/*`)
| Route | Page Component | Primary Purpose & Key UI Capabilities | Required Permission | Default Roles |
| :--- | :--- | :--- | :--- | :--- |
| `/org/companies-branches` | `CompaniesBranchesPageComponent` | จัดการข้อมูลบริษัทในเครือ (เลขผู้เสียภาษี, กฎบัญชีพื้นฐาน) และสาขา (Branch) รวมถึงตั้งค่าพิกัด GPS Geofencing (Lat/Lng/Radius) และ IP Whitelist สำหรับการเช็กอิน | `org.branch.manage` | `Admin`, `IT` |
| `/org/departments-positions` | `DepartmentsPositionsPageComponent` | แสดงผังโครงสร้างแผนกแบบ Tree Hierarchy (Adjacency List), จัดการตำแหน่งงาน (Positions) และระดับพนักงาน (Job Grades) แบบ Side-by-Side Split View | `org.structure.manage` | `HR`, `Admin` |

### Group 4: Employee Directory & Lifecycle (`/employees/*`)
| Route | Page Component | Primary Purpose & Key UI Capabilities | Required Permission | Default Roles |
| :--- | :--- | :--- | :--- | :--- |
| `/employees/list` | `EmployeeListPageComponent` | High-density Data Table รายชื่อพนักงานทั้งหมด, Server-side Filter (สาขา, แผนก, สถานะการทำงาน, ประเภทการจ้าง), ค้นหาแบบ Debounce และ Export | `employee.read` | `Operation` (ทีมตัวเอง), `HR`, `Accounting`, `Admin` |
| `/employees/:id` | `EmployeeDetailPageComponent` | Employee 360 Profile แบบ Tabbed View: ข้อมูลพื้นฐาน, สัญญาจ้างและโครงสร้างค่าตอบแทน, สายบังคับบัญชา (Direct/Secondary Manager), ประวัติปรับตำแหน่ง/เงินเดือน, และเอกสารประจำตัว | `employee.read` | `Operation` (ทีมตัวเอง), `HR`, `Accounting`, `Admin` |
| `/employees/onboarding` | `EmployeeOnboardingPageComponent` | Multi-step Onboarding Wizard: สร้างบัญชีผู้ใช้ + ข้อมูลพนักงาน + ผูกสัญญาจ้าง + กำหนดกะงานเริ่มต้น + คำนวณโควตาวันลาเริ่มต้นอัตโนมัติ | `employee.create` | `HR`, `Admin` |

### Group 5: Time Attendance & Shift Roster (`/attendance/*`)
| Route | Page Component | Primary Purpose & Key UI Capabilities | Required Permission | Default Roles |
| :--- | :--- | :--- | :--- | :--- |
| `/attendance/shift-patterns` | `ShiftPatternsPageComponent` | ตั้งค่ารูปแบบกะงาน: กะปกติ, กะข้ามคืน (Overnight), กะยืดหยุ่น (Flexible), กฎเวลาพัก (Break Rules), ช่วงเวลาผ่อนผันการสาย (Grace Period) และเกณฑ์ตัดขาดงาน | `attendance.shift.manage` | `Operation`, `HR`, `Admin` |
| `/attendance/roster-matrix` | `RosterMatrixPageComponent` | ตารางจัดกะ Interactive Matrix (แกนตั้ง = พนักงาน, แกนนอน = วันที่ในสัปดาห์/เดือน), รองรับการเลือกหลายช่องเพื่อ Assign Shift แบบ Bulk พร้อมดัก Conflict กะชนกัน | `attendance.roster.manage` | `Operation`, `HR` |
| `/attendance/daily-logs` | `DailyAttendanceLogsPageComponent` | ตรวจสอบบันทึกเวลาเข้า-ออกงานของพนักงานทั้งสาขา/องค์กรรายวัน, กรองเฉพาะเคสผิดปกติ (Late, Early Out, Missing Punch, Absent) เพื่อส่งแจ้งเตือนหรือปรับแก้ | `attendance.log.read` | `Operation`, `HR` |

### Group 6: Leave, OT & Approval Inbox (`/workflows/*`)
| Route | Page Component | Primary Purpose & Key UI Capabilities | Required Permission | Default Roles |
| :--- | :--- | :--- | :--- | :--- |
| `/workflows/inbox` | `ApprovalInboxPageComponent` | กล่องอนุมัติรวม (Unified Inbox) สำหรับ Manager/HR: แสดงคำขอลา, OT, และขอแก้เวลา, แยกแท็บ "รออนุมัติโดยฉัน" กับ "ประวัติการพิจารณา", กด Approve/Reject พร้อมกรอกเหตุผล | `workflow.approve` | `Operation` (Step 1), `HR` (HR Step), `Admin` |
| `/workflows/leave-policies` | `LeavePoliciesPageComponent` | ตั้งค่าประเภทวันลา (ลาป่วย, ลากิจ, ลาพักร้อน, ลาคลอด), เงื่อนไขขั้นบันไดตามอายุงาน (Tenure Tiers), กฎ Prorate พนักงานใหม่ และกติกายกยอดวันลาข้ามปี (Carry-over) | `workflow.policy.manage` | `HR`, `Admin` |
| `/workflows/approval-routes` | `ApprovalRoutesPageComponent` | ตั้งค่าสายอนุมัติ (Multi-Step Approval Workflow Builder): กำหนดเงื่อนไขตามแผนก/ประเภทคำขอ/จำนวนวัน, ผูกลำดับ Step 1 → Step 2 → HR Finalize | `workflow.route.manage` | `HR`, `Admin`, `IT` |

### Group 7: Payroll & Tax Calculation (`/payroll/*`)
| Route | Page Component | Primary Purpose & Key UI Capabilities | Required Permission | Default Roles |
| :--- | :--- | :--- | :--- | :--- |
| `/payroll/periods` | `PayrollPeriodsPageComponent` | จัดการรอบการจ่ายเงินเดือน (รายเดือน/รายปักษ์), กำหนดวันตัดรอบ Attendance/Leave/OT, ดูสถานะงวด (`Draft` → `Calculated` → `Approved` → `Locked`), สั่งสร้างงวดใหม่ | `payroll.period.manage` | `HR`, `Accounting`, `Admin` |
| `/payroll/run/:periodId` | `PayrollRunPageComponent` | Workspace คำนวณเงินเดือนประจำงวด: ดึงสรุปวันทำงาน/สาย/ขาด/OT เข้าระบบ, แสดงตารางสรุปรายได้-รายการหัก, ยอดประกันสังคม (SSO), ภาษีหัก ณ ที่จ่าย (ภ.ง.ด.1), ปรับรายการเพิ่ม/ลดรายคน และกด Lock งวด | `payroll.calculate` | `HR`, `Accounting` |

### Group 8: Tenant Settings & RBAC (`/settings/*`)
| Route | Page Component | Primary Purpose & Key UI Capabilities | Required Permission | Default Roles |
| :--- | :--- | :--- | :--- | :--- |
| `/settings/roles-permissions` | `RolesPermissionsPageComponent` | จัดการ Role ของบริษัท และตาราง Permission Matrix (Module × Action เช่น `View`, `Create`, `Edit`, `Approve`, `Lock`) แบบ Dynamic ที่ดึงรายการ Permission จาก Backend | `settings.rbac.manage` | `Admin`, `IT` |
| `/settings/audit-logs` | `AuditLogsPageComponent` | ตารางตรวจสอบประวัติการเปลี่ยนแปลงข้อมูลสำคัญ (ใคร แก้ไขอะไร เมื่อไหร่ IP ไหน) พร้อม Drawer เปรียบเทียบค่า `Old` vs `New` จาก JSON Snapshot | `settings.audit.read` | `Accounting` (ตรวจบัญชี), `Admin`, `IT` |

---

## 4. Core Frontend Infrastructure Rules

### 4.1 HTTP Auth, API Toggle, Tenant Context & Error Interceptors
0. **`apiToggleInterceptor` (ตัวแรกใน Chain — ดูรายละเอียดใน `06-testing-and-api-toggle.md`):**
   - อ่านค่า `ApiToggleService.isApiEnabled()` ก่อนส่ง Request ไปที่ `/api/*`
   - หากผู้ใช้กดปิดเป็น `API: OFF` ให้คืนค่า `503 Service Unavailable` (รูปแบบ `ProblemDetails`) ทันที เพื่อตรวจจับว่าไม่มีหน้าไหนแอบ Hardcode ข้อมูลหรือใส่ Fallback Mock Array ไว้
1. **`authInterceptor` (JWT Bearer / Session Credentials):**
   - แนบ `Authorization: Bearer <token>` สำหรับ Request ไปยัง `/api/*` (หรือตั้ง `withCredentials: true` + `X-XSRF-TOKEN` กรณีโปรเจกต์ใช้ `HttpOnly` Cookie Session)
2. **`tenantContextInterceptor`**:
   - Read active `companyId` and `branchId` signals from `AuthSessionStore`.
   - Attach `X-Company-Id` and `X-Branch-Id` headers when selected (Backend still cross-checks authorization against the user's server-side permissions).
3. **`problemDetailsInterceptor`**:
   - Intercept `401 Unauthorized` → clear client session state in `AuthSessionStore` and navigate to `/auth/login`.
   - Intercept `403 Forbidden` → map error and show unauthorized feedback without crashing component streams.
   - Normalize all `4xx/5xx` payloads into typed `ProblemDetails` objects.

### 4.2 Routing, Guards & Permission Directives
- **Route Lazy Loading:** All feature groups in `app.routes.ts` MUST use `loadChildren` to keep initial bundle minimal.
- **Route Protection (`canMatch`):**
  - Use `sessionGuard` to verify active authenticated state via `GET /api/v1/auth/me` on app initialization (`APP_INITIALIZER` / `provideAppInitializer`).
  - Use `permissionGuard('payroll.calculate')` on `canMatch` so unauthorized modules are not even loaded or matched.
- **Template Permission Control (`*appHasPermission`):**
  - Build a standalone structural directive `HasPermissionDirective` reading `AuthSessionStore.permissions()` signal.
  - Hide unauthorized buttons/tabs dynamically without hardcoding role names (`'Admin'`, `'HR'`) anywhere in TypeScript or HTML.

### 4.3 Development Proxy (`proxy.conf.json`)
To ensure local Angular Dev Server (`http://localhost:4200`) talks to FastAPI (`http://localhost:8000`) via relative `/api` paths without hardcoding URLs in services:
```json
{
  "/api": {
    "target": "http://localhost:8000",
    "secure": false,
    "changeOrigin": true,
    "logLevel": "debug"
  }
}
```
- Angular Dev Server runs on `http://localhost:4200`, and calls `/api/v1/...` relative paths only.
- NEVER hardcode `http://localhost:8000` inside services or `environment.ts`; always inject `APP_CONFIG.apiBaseUrl` (defaulting to `'/api/v1'`).
