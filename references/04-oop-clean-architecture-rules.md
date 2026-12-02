# 04. OOP, Junior-Friendly Code, Zero-Hardcode & Shared Component Rules

> **Scope:** Applies universally across **any language and stack** (TypeScript/JS, Python, C#, Go, etc.) — Frontend, Backend, API Contracts, and Database (PostgreSQL).  
> **Agent Directive:** Treat every violation of these rules as a compilation/review blocker. Write clean, straightforward, **Junior-level readable code** — never use clever one-liners or over-engineered Senior abstractions that are hard to trace. Reject duplicated logic and hardcoded business constants.

---

## 1. Junior-Friendly & Straightforward Code Mandate (กฎเหล็กเขียนโค้ดระดับ Junior ที่อ่านเข้าใจง่ายตั้งแต่บรรทัดแรก)

โค้ดที่ดีในโปรเจกต์นี้คือโค้ดที่ **Junior Developer เปิดมาอ่านจากบนลงล่างแล้วเข้าใจได้ทันทีโดยไม่ต้องเดาหรือกด F12 ข้ามหลายไฟล์**:

1. **Explicit Step-by-Step Flow (เขียนเรียงเป็นขั้นๆ อ่านจากบนลงล่าง):**
   - แยกขั้นตอนการทำงานใน Method/Function ให้ชัดเจนทีละบรรทัด:
     1. ดึงข้อมูลจาก DB / API
     2. เช็กเงื่อนไข `if` ด้วย Early Return ตรงๆ
     3. คำนวณใส่ตัวแปรชื่อสื่อความหมายทีละขั้นตอน
     4. บันทึกและคืนผลลัพธ์
   - **ห้าม** ยุบทุกอย่างรวมเป็นบรรทัดเดียว (No clever one-liners)
2. **ห้ามใช้ท่ายากสไตล์ Senior (No Over-Engineering / No Complex Abstractions):**
   - **ห้าม** ใช้ Ternary ซ้อนกันหลายชั้น (`a ? b : c ? d : e`) ให้เขียน `if / else if / else` หรือ `switch` แทนเสมอ
   - **ห้าม** เขียน LINQ ซ้อนหลายชั้น, `.Aggregate()` / `.reduce()` ซับซ้อน, หรือ RxJS Pipe ยาวเหยียดหลาย Operator ซ้อนกันที่ไล่บั๊กยาก
   - **ห้าม** สร้าง Generic ซ้อนหลายตัวแปร (`<TFilter, TItem, TState>`), Reflection, Dynamic Expression Trees, หรือ Pattern ซับซ้อนเกินจำเป็น (เช่น Specification Class, Abstract Factory, Keyed DI หลายชั้น) ที่ทำให้กด F12 แล้วต้องกระโดดข้าม 5-6 ไฟล์กว่าจะเจอโค้ดที่ทำงานจริง
   - **ห้าม** ใช้ Meta-programming หรือ Dynamic Magic Strings/Property Mapping ที่ IDE หา Reference ไม่เจอ
3. **ใช้ Loop และ Condition พื้นฐานที่ชัดเจน:**
   - ใช้ `foreach`, `for`, `if / else`, `switch` และ `.Where()` / `.Select()` ชั้นเดียวที่อ่านปุ๊บรู้ทันทีว่าทำอะไร
   - ตั้งชื่อตัวแปรให้ตรงความหมายแบบเต็มคำ (เช่น `remainingLeaveDays`, `overtimeHours` ไม่ใช้ `x`, `tmp`, `res2`)
4. **Frontend Signals แบบตรงไปตรงมา (No Generic State Wrappers):**
   - ใน Angular Component หรือ Feature Service ให้ประกาศ `signal()` แยกแต่ละตัวชัดเจนให้อ่านง่ายและ Debug ตรงๆ:
     ```ts
     readonly isLoading = signal(false);
     readonly employees = signal<EmployeeDto[]>([]);
     readonly errorMessage = signal<string | null>(null);
     ```
   - **ห้าม** ห่อ State ด้วย Composable Generic State Wrapper ท่ายากที่มี Type Parameters หลายตัว

| Anti-Pattern (ท่ายาก Senior — ห้ามทำ) | Junior-Friendly Standard (เขียนแบบนี้ — ต้องทำ) |
| :--- | :--- |
| `return x ? (y ? a : b) : (z ? c : d);` | ใช้ `if (...) return a;` แยกทีละบรรทัดให้อ่านง่าย |
| `items.reduce((acc, cur) => ({ ...acc, [cur.dept]: [...(acc[cur.dept] ?? []), cur] }), {})` | ใช้ `for (const item of items)` หรือ `foreach` เติมใส่ `Map` / `Dictionary` ตรงๆ |
| สร้าง `ISpecification<T>` + `SpecificationEvaluator` + `KeyedStrategyFactory` | เขียน Helper Method หรือ Service Method ตรงๆ ที่มี `if` / `switch` ชัดเจนในไฟล์เดียว |
| `createPaginatedTableState<TFilter, TItem, TSort>()` ซ่อน Signal ไว้ข้างใน | ประกาศ `isLoading`, `items`, `totalCount`, `page`, `errorMessage` เป็น `signal()` ให้เห็นชัดๆ |

---

## 2. Zero-Hardcode Mandate (กฎเหล็กห้าม Hardcode ทุกระดับ)

| Layer | Prohibited Anti-Pattern (ห้ามทำ) | Mandatory Implementation (ต้องทำ) |
| :--- | :--- | :--- |
| **Backend Business Rules** | ใส่ตัวเลขขั้นบันไดภาษี, เพดานประกันสังคม (เช่น `750m`), จำนวนวันลาพักร้อน (`6`), หรือชั่วโมง OT (`1.5m`) ลงใน C# Code หรือ `if/switch` | ดึงค่าจากตาราง Configuration ใน PostgreSQL (`tax_brackets`, `sso_configurations`, `leave_entitlement_policies`, `salary_components`) ตามวันที่ที่มีผลบังคับใช้ |
| **Backend Infra & Auth** | ฮาร์ดโค้ด Connection String, Cookie Lifetime (`TimeSpan.FromMinutes(30)`), Rate Limit Numbers, หรือ Allowed Proxy IPs ในโค้ด | ผูกผ่าน Strongly-Typed Options Pattern (`IOptions<SessionOptions>`, `IOptions<SecurityOptions>`) อ่านจาก `appsettings.json` / Environment Variables และ Validate ตอน Startup (`ValidateOnStart()`) |
| **RBAC & Roles** | เขียน `if (user.Role == "Admin" || user.Role == "HRManager")` กระจายใน Service/Controller | ตรวจสอบสิทธิ์ผ่าน **Permission Keys** (`[RequirePermission("employee.update")]`) ที่ผูกแบบ Dynamic ในตาราง `role_permissions` |
| **Frontend Config & Labels** | ฮาร์ดโค้ด `https://localhost:7001`, Page Sizes (`[10, 20, 50]`), หรือข้อความสถานะลอยๆ ใน Component | Inject `APP_CONFIG` (`InjectionToken`) สำหรับ URL/Pagination defaults และอ่าน Dropdown/Enum Metadata จาก Shared Constants/API Dictionaries |
| **Database Schemas** | ใช้ Magic Integers (`status = 1`, `type = 2`) โดยไม่มีความหมายในตัว | ใช้ Semantic String Codes ที่ตรงกับ Domain Enum พร้อม `CHECK` Constraint หรือ Foreign Key ไปยัง Lookup/Policy Table |

---

## 3. Backend OOP & Rich Domain Modeling Rules (C# .NET)

### 3.1 No Anemic Domain Models
- **ห้าม** สร้าง Entity ที่มีแต่ `public string Status { get; set; }` แล้วเอา Business Logic ไปกองใน Application Service
- **ต้อง** ใช้ **Rich Domain Entities**:
  - Properties ต้องเป็น `private set;` (หรือ `init;`)
  - บังคับสร้างผ่าน Static Factory Method หรือ Constructor ที่ Validate Invariants เสมอ
  - การเปลี่ยนสถานะต้องทำผ่าน Method ที่สื่อความหมายทางธุรกิจและคุม State Machine ภายใน Entity เท่านั้น:
    ```csharp
    public sealed class LeaveRequest : TenantCompanyEntity
    {
        public LeaveRequestStatus Status { get; private set; }
        public int CurrentStepOrder { get; private set; }

        public Result AdvanceApproval(Guid actorEmployeeId, int totalSteps, string? comment)
        {
            if (Status != LeaveRequestStatus.Pending)
                return Result.Failure(DomainErrors.Workflow.InvalidTransition);

            // Domain state mutation protected inside entity
            if (CurrentStepOrder >= totalSteps)
                Status = LeaveRequestStatus.Approved;
            else
                CurrentStepOrder++;

            AddDomainEvent(new LeaveStepActedDomainEvent(Id, actorEmployeeId, Status, comment));
            return Result.Success();
        }
    }
    ```

### 3.2 Simple OOP Patterns (เรียบง่าย อ่านตรงๆ ไม่ซ่อน Logic หลายชั้น)
1. **Simple Service & Direct Helper Methods (แยก Method ชัดเจนแทนท่ายาก):**
   - เมื่อมีสูตรคำนวณหลายแบบ (เช่น การคำนวณวันลา, OT, ภาษี) ให้แยกเป็น **Private/Helper Methods หรือ Simple Service Class** ที่ชื่อสื่อความหมายตรงๆ แล้วเลือกเรียกด้วย `switch` หรือ `if / else` ชัดๆ ในที่เดียว
   - **ห้าม** ใช้ Keyed DI (`AddKeyedScoped`), Reflection, หรือ Factory ซับซ้อนหลายชั้นเพื่อซ่อน `switch` สั้นๆ จนต้องกระโดดไล่หลายไฟล์
2. **Direct Query Helper Methods (เขียน Query ตรงๆ แทน Specification Class):**
   - เมื่อมีเงื่อนไข Query ที่ใช้ซ้ำ ให้สร้างเป็น **Extension Method หรือ Private Helper Method ธรรมดา** ที่เห็น `.Where(...)` ตรงๆ ชัดเจน (เช่น `query.WhereActiveInBranch(branchId)`)
   - **ห้าม** สร้าง `ISpecification<T>` หรือ `Expression<Func<T, bool>>` ซ้อนหลายชั้นมาห่อ Query ธรรมดา
3. **Simple Value Objects:**
   - ห่อหุ้ม Domain Concepts ที่มีกฎเฉพาะและ Equality ตามค่าด้วย `record` หรือ `class` เรียบง่าย (เช่น `DateRange` ตรวจไม่ให้ `StartDate > EndDate`, `Money` เก็บ `Amount` + `Currency`) โดยเขียน Validation แบบ `if` ตรงๆ ใน Constructor หรือ `Create()`

---

## 4. Clean Architecture Dependency & Layering Rules

1. **Strict Inward Dependency Direction:**
   - `Domain` → ไม่มี Dependency ต่อ Layer อื่น และห้าม Import `EntityFrameworkCore`, `AspNetCore`, หรือ `Npgsql`
   - `Application` → อ้างอิง `Domain` เท่านั้น (สื่อสารกับ DB/Infra ผ่าน Interfaces เช่น `IAppDbContext`, `ISessionStore`, `IDateTimeProvider`)
   - `Infrastructure` → Implement Interfaces จาก `Application` และ `Domain`
   - `WebApi` → Thin Entrypoint (รับ HTTP Request → ส่งต่อ Command/Query → Map Result/ProblemDetails กลับ) ห้ามเขียน Business Logic ใน Controller
2. **Pragmatic CQRS Separation:**
   - **Commands (Write):** โหลด Rich Domain Entity ผ่าน Tracking Query, เรียก Domain Methods, บันทึกผ่าน Unit of Work (`SaveChangesAsync`), และปล่อย Domain Events
   - **Queries (Read):** ห้ามโหลด Domain Entity เต็มก้อนมา Map ทิ้ง ใช้ `.AsNoTracking()` และ `.Select(...)` Projection ลง Response DTO โดยตรงเพื่อประสิทธิภาพสูงสุด
3. **Thin Methods & Shallow Nesting:**
   - ใช้ Early Returns (Guard Clauses) เพื่อลด `if` ซ้อนหลายชั้น 1 Method ควรรับผิดชอบ 1 งานชัดเจน (Single Responsibility Principle)

---

## 5. Frontend OOP & Shared Component Architecture (Angular)

### 5.1 Smart (Container) vs Dumb (Presentational) Separation
| Dimension | Smart Component (`features/*/pages/`) | Shared / Dumb Component (`shared/ui/*` & `features/*/ui/`) |
| :--- | :--- | :--- |
| **Responsibility** | ดึงข้อมูลจาก `data-access` Services, คุม Route Params, จัดการ Side Effects และส่ง Actions | แสดงผล UI ล้วนๆ จัด Layout และส่ง User Intent กลับขึ้นไป |
| **Allowed Injections** | Feature API Services, `ActivatedRoute`, `Router`, Notification Service | **ห้าม Inject `HttpClient` หรือ Feature Services เด็ดขาด!** (Inject ได้เฉพาะ UI Helpers เช่น `ElementRef`, `Overlay`) |
| **Data Flow** | อ่าน Signals ใน Component แล้วส่งลงลูก | รับข้อมูลผ่าน `input.required<T>()` / `input<T>()` และส่งเหตุการณ์ผ่าน `output<T>()` เท่านั้น |

### 5.2 Rules for Maximum Component Reusability (การใช้ Component ร่วมกันแบบเข้าใจง่าย)
1. **Composition Over Boolean-Prop Explosion:**
   - **ห้าม** สร้าง Shared Component ที่มี `@Input() showExport = false; @Input() showFilter = false; @Input() isCompact = false;` จนปนกันมั่ว
   - **ต้อง** ใช้ **Content Projection (`<ng-content select="[slot-actions]">`)** และ **`ngTemplateOutlet`** เพื่อเปิดให้แต่ละหน้าเสียบ Custom Toolbar หรือ Custom Cell Template เข้ามาใน `<app-data-table>` ตัวเดียวกันได้
2. **State Wrapper Standardization (`<app-state-container>`):**
   - ทุกหน้าที่มี Async Data MUST ห่อด้วย Shared `<app-state-container [isLoading]="isLoading()" [isEmpty]="items().length === 0" [errorMessage]="errorMessage()" (retry)="loadData()">` เพื่อให้พฤติกรรม Skeleton Loading, Empty State, และ ProblemDetails Error ทำงานเหมือนกัน 100% ทั้งแอปและอ่านโค้ดใน Component ได้ตรงๆ
3. **Direct Helper Functions & Simple Signals (ห้าม Generic State Wrapper ท่ายาก):**
   - ในหน้า Page Component ให้ประกาศ `signal()` แยกตัวแปรชัดเจน (`isLoading`, `items`, `totalCount`, `currentPage`, `errorMessage`) ไม่ต้องสร้าง Composable Generic Wrapper อย่าง `createPaginatedTableState<TFilter, TItem>()` ที่ซ่อน Flow การทำงาน
   - สร้างเฉพาะ **Direct Helper Functions** ที่ชื่อและพารามิเตอร์อ่านเข้าใจทันที เช่น `buildPaginationParams(page, pageSize, sortBy)` หรือ `applyProblemDetailsErrors(problemDetails, form)` สำหรับ Map Server Validation Errors (`400 Bad Request`) เข้ากับ Angular Reactive Forms
4. **Strict Interface Segregation in `data-access`:**
   - Backend DTOs (`models/api/*.dto.ts`) ต้องแยกจาก UI ViewModels เมื่อต้องจัดรูปแบบพิเศษ โดยแปลงผ่านฟังก์ชัน Mapping ตรงไปตรงมา (เช่น `mapEmployeeDtoToRow(dto)`) ไม่เอา Logic จัด Format ไปยัดใน HTML Template
