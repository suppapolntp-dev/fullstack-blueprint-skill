# 03. Database Specification & Multi-Tenant PostgreSQL Architecture

> **Target Engine:** PostgreSQL 16+  
> **ORM / Access:** SQLAlchemy (Async) + Alembic Migrations (FastAPI) หรือ EF Core / Dapper (กรณี .NET)  
> **Agent Directive:** Enforce strict Multi-Tenancy isolation, precise data types (`uuid`, `timestamptz`, `numeric`), and zero magic-integer columns.

---

## 1. Multi-Tenancy & Isolation Strategy

ระบบใช้รูปแบบ **Shared Database, Shared Schema** พร้อมการป้องกัน **Defense-in-Depth 2 ชั้น**:

1. **Application Layer (EF Core Global Query Filters):**
   - ทุก Entity ที่ implements `ITenantScoped` ต้องมี `tenant_id` และทุก Entity ระดับบริษัท (`ICompanyScoped`) ต้องมี `company_id`
   - `AppDbContext` บังคับ Global Query Filter กรอง `e.TenantId == _tenantContext.TenantId` (และ `CompanyId` เมื่อ Active Context ถูกเลือก) อัตโนมัติในทุก Query
2. **Database Layer (PostgreSQL Row-Level Security — RLS):**
   - เปิด `ALTER TABLE <table_name> ENABLE ROW LEVEL SECURITY;` บนตารางธุรกิจทั้งหมด
   - ทุก Transaction ที่เปิด Connection จาก .NET Infrastructure จะต้องตั้ง Session Variable:
     ```sql
     SELECT set_config('app.current_tenant_id', @tenantId, true);
     ```
   - Policy มาตรฐานบนตารางธุรกิจ:
     ```sql
     CREATE POLICY tenant_isolation_policy ON employees
     USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid);
     ```
   - ใช้ร่วมกับ Non-Superuser DB Role (`hrm_app_user`) เพื่อรับประกันว่าถึงแม้โค้ดแอปพลิเคชันจะลืมเขียน `.Where(x => x.TenantId == ...)` ฐานข้อมูลก็จะไม่ปล่อยข้อมูลข้าม Tenant เด็ดขาด

---

## 2. Global PostgreSQL Data & Naming Rules

1. **Naming Convention:** ใช้ `snake_case` ทั้งหมดสำหรับชื่อตาราง, คอลัมน์, Indexes (`ix_<table>_<cols>`), Foreign Keys (`fk_<table>_<ref>`), และ Unique Constraints (`uq_<table>_<cols>`)
2. **Primary Keys:** ใช้ `uuid` (สร้างเป็น **UUIDv7** จากฝั่ง Application เพื่อเรียงลำดับ B-Tree Index ได้ต่อเนื่อง ลด Index Fragmentation)
3. **Timestamps:** ใช้ `timestamptz` (Timestamp with Time Zone) เก็บเป็น **UTC เสมอ** แปลงเป็น Local Timezone ของ Branch/Tenant เฉพาะตอนแสดงผลหรือคำนวณกฎเวลาท้องถิ่น
4. **Numeric Precision (ห้ามใช้ `float` / `double` / `real` เด็ดขาด):**
   - จำนวนเงิน, เงินเดือน, ภาษี: `numeric(18, 4)`
   - ชั่วโมงทำงาน, ชั่วโมง OT, วันลา (เช่น `0.50`, `1.25` วัน): `numeric(10, 2)`
   - อัตราเปอร์เซ็นต์: `numeric(7, 4)`
5. **Status & Lookup Columns (No Magic Numbers):**
   - ใช้ `varchar(50)` เก็บ Semantic String Code ที่ Match กับ Domain Enum และมี `CHECK (status IN (...))` หรือเชื่อม Foreign Key กับ Lookup/Configuration Table เสมอ ห้ามใช้ `int` (`1, 2, 3`) ลอยๆ
6. **Audit Columns (Standard on Core Tables):**
   - `created_at timestamptz NOT NULL`, `created_by uuid`, `updated_at timestamptz`, `updated_by uuid`, `is_deleted boolean NOT NULL DEFAULT false`, `deleted_at timestamptz` (Soft Delete เฉพาะ Master Data ที่ต้องคงประวัติอ้างอิงใน Payslip/Logs)

---

## 3. Core Database Schema Groups (28 Core Tables)

### Group 1: Tenant & Organization Structure
| Table Name | Key Columns & Types | Purpose & Constraints |
| :--- | :--- | :--- |
| **`tenants`** | `id uuid PK`, `code varchar(50) UQ`, `name varchar(200)`, `subscription_plan varchar(50)`, `status varchar(30)`, `created_at timestamptz` | ข้อมูลผู้เช่าหลักระดับ Holding / Account เจ้าของ SaaS |
| **`companies`** | `id uuid PK`, `tenant_id uuid FK`, `code varchar(50)`, `legal_name varchar(250)`, `tax_id varchar(20)`, `sso_employer_code varchar(30)`, `base_currency varchar(3)` | นิติบุคคล/บริษัทย่อยภายใต้ Tenant (UQ: `tenant_id, code`) |
| **`branches`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK`, `code varchar(50)`, `name varchar(200)`, `timezone varchar(64)`, `latitude numeric(10,7)`, `longitude numeric(10,7)`, `geofence_radius_meters int`, `allowed_ips text[]` | สาขา, พิกัดเช็กอิน GPS, IP Whitelist และ Timezone ประจำสาขา |
| **`departments`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK`, `parent_department_id uuid FK NULL`, `code varchar(50)`, `name varchar(200)`, `head_employee_id uuid NULL` | โครงสร้างแผนกแบบ Tree Hierarchy (Adjacency List) |
| **`positions`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK`, `code varchar(50)`, `title varchar(150)` | ตำแหน่งงานภายในบริษัท |
| **`job_grades`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK`, `code varchar(30)`, `level_order int`, `name varchar(100)` | ระดับพนักงาน (ใช้กำหนดสิทธิ์สวัสดิการ/เงื่อนไขสายอนุมัติ) |

### Group 2: Identity, Server Sessions & RBAC
| Table Name | Key Columns & Types | Purpose & Constraints |
| :--- | :--- | :--- |
| **`users`** | `id uuid PK`, `tenant_id uuid FK`, `email varchar(255)`, `password_hash text`, `mfa_enabled boolean`, `status varchar(30)`, `last_login_at timestamptz` | บัญชีผู้ใช้สำหรับเข้าสู่ระบบ (UQ: `tenant_id, email`) |
| **`user_sessions`** | `id uuid PK`, `user_id uuid FK`, `tenant_id uuid FK`, `session_token_hash varchar(128) UQ`, `active_company_id uuid NULL`, `active_branch_id uuid NULL`, `ip_address inet`, `user_agent text`, `last_accessed_at timestamptz`, `expires_at timestamptz`, `is_revoked boolean` | **Server-Backed Session Store** รองรับ HttpOnly Cookie Validation และสั่ง Force Logout/Revoke ทันที |
| **`roles`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK NULL`, `code varchar(50)`, `name varchar(120)`, `is_system_role boolean` | บทบาทผู้ใช้ที่สร้าง/ปรับแต่งตามบริษัทได้ |
| **`permissions`** | `id uuid PK`, `code varchar(100) UQ`, `module varchar(50)`, `description varchar(250)` | Master Permission Dictionary (เช่น `payroll.calculate`, `workflow.approve`) |
| **`role_permissions`** | `role_id uuid FK`, `permission_id uuid FK` (Composite PK) | ตารางเชื่อมสิทธิ์ของแต่ละ Role |
| **`user_company_roles`** | `id uuid PK`, `tenant_id uuid`, `user_id uuid FK`, `company_id uuid FK`, `role_id uuid FK`, `branch_scope_ids uuid[] NULL` | ผูกสิทธิ์ผู้ใช้รายบริษัทและขอบเขตสาขาที่มองเห็นได้ |

### Group 3: Employee Core & Lifecycle
| Table Name | Key Columns & Types | Purpose & Constraints |
| :--- | :--- | :--- |
| **`employees`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK`, `branch_id uuid FK`, `department_id uuid FK`, `position_id uuid FK`, `job_grade_id uuid FK`, `user_id uuid FK NULL`, `employee_code varchar(50)`, `first_name varchar(100)`, `last_name varchar(100)`, `hire_date date`, `probation_end_date date`, `employment_status varchar(30)` | ข้อมูลหลักพนักงาน (UQ: `company_id, employee_code`) |
| **`employment_contracts`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid`, `employee_id uuid FK`, `contract_type varchar(40)`, `effective_from date`, `effective_to date NULL`, `base_salary numeric(18,4)`, `payment_cycle varchar(20)`, `is_active boolean` | ประวัติสัญญาจ้างและฐานเงินเดือน (รองรับการปรับเงินเดือนย้อนหลัง/ล่วงหน้า) |
| **`employee_reporting_lines`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid`, `employee_id uuid FK`, `manager_employee_id uuid FK`, `line_type varchar(30)`, `priority_order int`, `effective_from date`, `effective_to date NULL` | ผูกหัวหน้าสายตรง/สายรอง เพื่อส่งต่อเข้า Approval Routing อัตโนมัติ |

### Group 4: Time Attendance & Shift Engine
| Table Name | Key Columns & Types | Purpose & Constraints |
| :--- | :--- | :--- |
| **`shift_definitions`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK`, `code varchar(50)`, `name varchar(150)`, `shift_type varchar(30)`, `start_time time`, `end_time time`, `is_overnight boolean`, `grace_period_minutes int`, `late_after_minutes int`, `standard_work_minutes int` | นิยามกะงาน (ปกติ, ข้ามคืน, ยืดหยุ่น) และเกณฑ์คำนวณสาย |
| **`shift_break_rules`** | `id uuid PK`, `tenant_id uuid`, `shift_definition_id uuid FK`, `break_start time`, `break_end time`, `duration_minutes int`, `is_paid boolean` | กฎเวลาพักของแต่ละกะงาน |
| **`employee_shift_rosters`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid`, `employee_id uuid FK`, `shift_definition_id uuid FK NULL`, `work_date date`, `day_type varchar(30)` | ตารางกะรายวันของพนักงานแต่ละคน (`WORKDAY`, `DAY_OFF`, `PUBLIC_HOLIDAY`) (UQ: `employee_id, work_date`) |
| **`attendance_logs`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid`, `employee_id uuid FK`, `branch_id uuid FK`, `punch_time_utc timestamptz`, `punch_type varchar(20)`, `source varchar(30)`, `latitude numeric(10,7) NULL`, `longitude numeric(10,7) NULL`, `ip_address inet`, `is_within_geofence boolean` | Raw Log ทุกครั้งที่กด Check-in / Check-out (Append-only) |
| **`attendance_daily_summaries`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid`, `employee_id uuid FK`, `work_date date`, `shift_definition_id uuid FK NULL`, `actual_in_utc timestamptz NULL`, `actual_out_utc timestamptz NULL`, `worked_minutes int`, `late_minutes int`, `early_out_minutes int`, `ot_minutes int`, `attendance_status varchar(30)`, `is_locked_by_payroll boolean` | ตารางสรุปผลเข้า-ออกงานรายวันหลังประมวลผล (UQ: `employee_id, work_date`) |

### Group 5: Leave, OT & Multi-Step Workflow Engine
| Table Name | Key Columns & Types | Purpose & Constraints |
| :--- | :--- | :--- |
| **`leave_types`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK`, `code varchar(50)`, `name varchar(150)`, `is_paid boolean`, `allow_half_day boolean`, `allow_hourly boolean`, `requires_attachment boolean` | ประเภทวันลาของบริษัท (ไม่มี Hardcode ในโค้ด) |
| **`leave_entitlement_policies`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid`, `leave_type_id uuid FK`, `job_grade_id uuid FK NULL`, `min_tenure_months int`, `max_tenure_months int NULL`, `annual_quota_days numeric(10,2)`, `prorate_rule varchar(30)`, `max_carry_over_days numeric(10,2)` | สูตรสิทธิ์วันลาตามอายุงานและระดับตำแหน่ง (Data-driven Policy) |
| **`employee_leave_balances`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid`, `employee_id uuid FK`, `leave_type_id uuid FK`, `quota_year int`, `carried_over_days numeric(10,2)`, `entitled_days numeric(10,2)`, `used_days numeric(10,2)`, `pending_days numeric(10,2)`, `xmin` / `row_version` | ยอดวันลาคงเหลือรายปี (ใช้ Optimistic Concurrency กันตัดยอดซ้อน) (UQ: `employee_id, leave_type_id, quota_year`) |
| **`workflow_definitions`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK`, `request_type varchar(40)`, `department_id uuid FK NULL`, `name varchar(150)`, `is_active boolean` | แม่แบบสายอนุมัติแยกตามประเภทคำขอและแผนก |
| **`workflow_steps`** | `id uuid PK`, `tenant_id uuid`, `workflow_definition_id uuid FK`, `step_order int`, `approver_strategy varchar(40)`, `specific_role_id uuid FK NULL`, `specific_employee_id uuid FK NULL` | ขั้นตอนย่อยของสายอนุมัติ (เช่น Step 1: `DIRECT_MANAGER`, Step 2: `HR_ROLE`) |
| **`approval_requests`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid`, `requester_employee_id uuid FK`, `request_type varchar(40)`, `reference_id uuid`, `workflow_definition_id uuid FK`, `current_step_order int`, `status varchar(30)`, `payload_summary jsonb`, `submitted_at timestamptz`, `completed_at timestamptz NULL` | State Machine กลางสำหรับคำขอลา, OT, และขอแก้เวลา (`PENDING`, `APPROVED`, `REJECTED`, `CANCELLED`) |
| **`approval_action_logs`** | `id uuid PK`, `tenant_id uuid`, `approval_request_id uuid FK`, `step_order int`, `actor_employee_id uuid FK`, `action varchar(30)`, `comment text NULL`, `acted_at timestamptz` | ประวัติการกดอนุมัติ/ปฏิเสธในแต่ละลำดับขั้น (Immutable) |

### Group 6: Payroll, Tax & SSO Engine (Zero-Hardcode Tables)
| Table Name | Key Columns & Types | Purpose & Constraints |
| :--- | :--- | :--- |
| **`payroll_periods`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK`, `period_code varchar(30)`, `period_start date`, `period_end date`, `attendance_cutoff_date date`, `pay_date date`, `status varchar(30)` | งวดการจ่ายเงินเดือน (`DRAFT`, `CALCULATED`, `APPROVED`, `LOCKED`) |
| **`salary_components`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid FK`, `code varchar(50)`, `name varchar(150)`, `component_type varchar(20)`, `is_taxable boolean`, `is_sso_base boolean`, `calculation_formula_type varchar(40)` | ประเภทรายรับ/รายหักแบบ Dynamic (`EARNING`, `DEDUCTION`) |
| **`tax_brackets`** | `id uuid PK`, `tax_year int`, `country_code varchar(5)`, `min_net_income numeric(18,4)`, `max_net_income numeric(18,4) NULL`, `tax_rate_percent numeric(7,4)` | ตารางขั้นบันไดภาษี (ดึงจาก DB ตามปีภาษี ห้าม Hardcode 5%–35% ใน C#) |
| **`sso_configurations`** | `id uuid PK`, `country_code varchar(5)`, `effective_from date`, `effective_to date NULL`, `employee_rate_percent numeric(7,4)`, `employer_rate_percent numeric(7,4)`, `min_wage_base numeric(18,4)`, `max_wage_base numeric(18,4)` | ตารางตั้งค่าเพดานและอัตราประกันสังคมตามช่วงเวลาที่กฎหมายกำหนด |
| **`payslips`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid`, `payroll_period_id uuid FK`, `employee_id uuid FK`, `gross_income numeric(18,4)`, `total_deductions numeric(18,4)`, `sso_employee_amount numeric(18,4)`, `withholding_tax_amount numeric(18,4)`, `net_pay numeric(18,4)`, `is_locked boolean` | ผลลัพธ์สลิปเงินเดือนต่อพนักงานต่อรอบงวด (UQ: `payroll_period_id, employee_id`) |
| **`payslip_items`** | `id uuid PK`, `tenant_id uuid`, `payslip_id uuid FK`, `salary_component_id uuid FK`, `component_name_snapshot varchar(150)`, `amount numeric(18,4)`, `units numeric(10,2) NULL` | รายละเอียดแต่ละบรรทัดในสลิป (เก็บ Snapshot ชื่อรายการเพื่อความถูกต้องย้อนหลัง) |

### Group 7: Audit & Compliance
| Table Name | Key Columns & Types | Purpose & Constraints |
| :--- | :--- | :--- |
| **`audit_logs`** | `id uuid PK`, `tenant_id uuid`, `company_id uuid NULL`, `actor_user_id uuid NULL`, `entity_name varchar(100)`, `entity_id uuid`, `action varchar(30)`, `old_values jsonb NULL`, `new_values jsonb NULL`, `ip_address inet NULL`, `correlation_id varchar(64)`, `occurred_at timestamptz` | บันทึกการเปลี่ยนแปลงข้อมูลสำคัญทั้งหมดอัตโนมัติจาก EF Core `SaveChanges` Interceptor |

---

## 4. Mandatory Indexing & Concurrency Rules

1. **Composite Tenant Indexes:** ทุก Index สำหรับ Query ข้อมูลธุรกิจ MUST ขึ้นต้นด้วย `(tenant_id, company_id, ...)` เช่น:
   - `ix_employees_tenant_company_dept` ON `employees (tenant_id, company_id, department_id)`
   - `ix_attendance_daily_tenant_company_date` ON `attendance_daily_summaries (tenant_id, company_id, work_date)`
   - `ix_approval_requests_tenant_company_status` ON `approval_requests (tenant_id, company_id, status, submitted_at DESC)`
2. **Session Lookup Index:** `uq_user_sessions_token_hash` (Unique Hash Index หรือ B-Tree บน `session_token_hash`) ร่วมกับ Partial Index `WHERE is_revoked = false`
3. **Optimistic Concurrency Control:** ตารางที่มีโอกาสแข่งกันแก้ไขพร้อมกัน (`employee_leave_balances`, `approval_requests`, `payroll_periods`) ต้องตั้งค่า Optimistic Concurrency (เช่น `version_id` / `xmin` system column) เพื่อดัก Race Condition และโยน `409 Conflict`

---

## 5. Migration & Seed Safety Rules (กฎความปลอดภัยของ Migration & Seeder)

1. **Never Edit Applied Migrations:** ห้ามแก้ไขไฟล์ Migration เก่าที่รันไปแล้วเด็ดขาด หากต้องการเปลี่ยนคอลัมน์หรือ Index ให้สร้าง Migration ใหม่เดินหน้าเสมอ
2. **Idempotent Seeders:** สคริปต์ Seed ข้อมูลตั้งต้นทุกตัวต้องรันซ้ำได้โดยไม่พังและไม่สร้างข้อมูลเบิ้ล (ใช้ `ON CONFLICT DO NOTHING` / `UPSERT` หรือเช็กก่อน Insert)
3. **No Destructive DB Commands Without Confirmation:** ห้ามสั่ง `DROP TABLE`, `TRUNCATE`, หรือ `RESET` บน Database ที่มีข้อมูลอยู่แล้วโดยไม่ขออนุญาตผู้ใช้ก่อน
