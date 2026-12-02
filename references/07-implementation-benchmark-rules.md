# 07. Implementation Benchmark & Traceability Rules (บันทึกเหตุผลและรอยเท้าการพัฒนา)

> **Scope:** Applies to every Frontend page/component, Backend endpoint/usecase/method, and Database schema/migration change.  
> **Agent Directive:** After completing ANY code or architecture change, you MUST (1) prepend a 5-column Benchmark entry to `docs/BENCHMARK_LOG.md` (newest first), (2) create/update `PAGE_LOG.md` inside each touched Angular page/UI folder or Backend module folder **including exact Method / Function names**, (3) log any build/test/runtime error with Root Cause & Prevention Rule in `docs/ERROR_LOG.md`, AND (4) output the 5-column Benchmark table at the end of your chat response.

---

## 1. วัตถุประสงค์ของกฎ Benchmark (Why This Rule Exists)

1. **ป้องกันโค้ดบวมทั้ง FE / BE / DB (Anti-Bloat Guardrail):** บังคับให้ผู้พัฒนาและ AI Agent ต้องตอบได้ชัดเจนทุกครั้งว่า Component, Endpoint หรือตารางที่สร้างเพิ่ม "ทำทำไม" และ "เหตุผลที่ต้องใส่/ไม่ใส่" ช่วยสกัด Endpoint ซ้ำซ้อนและ Component เกินจำเป็นตั้งแต่ก่อนจบงาน
2. **เก็บความต่อเนื่องทางสถาปัตยกรรม (Architectural Traceability):** เมื่อย้อนกลับมาดูโค้ดภายหลัง จะไล่ได้ทันทีว่าแต่ละหน้าจอผูกกับ API เส้นไหน มีการแก้ Backend/Database ควบคู่กันหรือไม่ และเหตุผลเบื้องหลังการเลือก Trade-off นั้นคืออะไร
3. **ยืนยันหลักฐานการตรวจจริง (Verifiable Quality Proof):** บังคับแนบผลตรวจจริงหลังแก้งานทุกครั้ง ทั้งผลการ Build/Test, การผ่าน `API: OFF` Kill-Switch (`06-testing-and-api-toggle.md`) และมาตรฐาน Zero-Hardcode / No Badge (`04`, `05`)

---

## 2. โครงสร้างตาราง Benchmark มาตรฐาน (Mandatory 5-Column Schema)

ทุกครั้งที่บันทึก Benchmark ต้องใช้หัวตาราง **5 คอลัมน์ตามลำดับและข้อความนี้เป๊ะๆ** (ห้ามตัดคอลัมน์หรือเปลี่ยนชื่อหัวคอลัมน์):

```markdown
| หน้า / Component ที่ทำ | ทำทำไม | เพิ่ม/แก้ Backend / DB ไหม | เหตุผลที่ต้องใส่ / ไม่ใส่ | ผลตรวจ (Build / API: OFF / Zero-Hardcode) |
| :--- | :--- | :--- | :--- | :--- |
```

### กติกาการกรอกแต่ละคอลัมน์

| คอลัมน์ | สิ่งที่ต้องระบุให้ครบและชัดเจน |
| :--- | :--- |
| **1. `หน้า / Component ที่ทำ`** | ระบุ Route (ถ้ามี), ชื่อ Page / Component / Service, Path ไฟล์หลัก และ **ชื่อ Method / Function ที่สร้างหรือแก้** (เช่น `loadEmployees()`, `create_user_handler()`) |
| **2. `ทำทำไม`** | ระบุปัญหาทางธุรกิจ, UX Flow หรือปัญหาทางเทคนิคที่งานนี้เข้าไปแก้ให้ชัดเจน (**ห้าม** เขียนกว้างๆ เช่น "เพิ่มฟีเจอร์", "ปรับปรุงโค้ด", "แก้บั๊ก") |
| **3. `เพิ่ม/แก้ Backend / DB ไหม`** | - **กรณีมี:** ระบุชัดว่าเพิ่มหรือแก้อะไร เช่น Endpoint (`METHOD /api/v1/...`), Command/Query Handler, Domain Entity, EF Configuration หรือ Migration<br>- **กรณีไม่มี:** **ต้องระบุชัดเจนเสมอว่า** `ไม่มี — ใช้ API เดิม <METHOD /api/v1/...>` (**ห้าม** เว้นว่างหรือใส่ขีด `-` เด็ดขาด) |
| **4. `เหตุผลที่ต้องใส่ / ไม่ใส่`** | อธิบาย Trade-off เชิงสถาปัตยกรรมตาม `04-oop-clean-architecture-rules.md`:<br>- ทำไมถึงต้องเพิ่ม Endpoint / ตาราง / Shared Component ใหม่ (เช่น รวมข้อมูลข้าม Domain ลด Round-trip หรือแยก Dumb UI เพื่อ Reuse หลายหน้า)<br>- หรือทำไมถึงไม่เพิ่ม Backend/DB (เช่น Payload จาก API เดิมครบแล้ว แค่จัด Layout/Map ฝั่ง FE ก็พอ เพื่อกัน API บวม) |
| **5. `ผลตรวจ (Build / API: OFF / Zero-Hardcode)`** | รายงานเฉพาะผลที่รันตรวจสอบจริงหลังแก้งานครั้งสุดท้าย (**ห้าม** มโนหรือใส่ PASS โดยไม่ได้รันจริง):<br>- สถานะ Build / Test (เช่น `FE build: PASS`, `BE build: PASS`, หรือผล Unit/Integration Tests)<br>- ผล `API: OFF` Kill-Switch (`API: OFF: PASS` หรือ `API: OFF: N/A (BE/Docs only)`)<br>- การตรวจมาตรฐาน (`Zero-Hardcode`, `No Badge`, `CSS Tokens`) |

---

## 3. จุดที่ต้องบันทึก (Triple Output Mandate)

เมื่อทำงานเสร็จในแต่ละรอบ ต้องอัปเดตและส่งออกให้ครบตามหน้าที่ของแต่ละจุด:

1. **ไฟล์ Benchmark กลางของโปรเจกต์ ([`docs/BENCHMARK_LOG.md`](../docs/BENCHMARK_LOG.md)) — ภาพรวมทั้งระบบ (FE / BE / DB):**
   - จัดกลุ่มหัวข้อเป็นรายรอบงานในรูปแบบ `## [YYYY-MM-DD] <ชื่อฟีเจอร์ / รอบงาน>`
   - **เรียงจากใหม่ไปเก่า (Newest First):** แทรกหัวข้อรอบงานใหม่ไว้ **ใต้บรรทัด `<!-- BENCHMARK_ENTRIES_START -->` ทันที** เพื่อให้เปิดไฟล์แล้วเห็นความเปลี่ยนแปลงล่าสุดก่อนเสมอ
   - **Append-Only:** ห้ามลบ แก้ไข หรือเขียนทับประวัติของรอบงานเก่าที่บันทึกเสร็จสมบูรณ์แล้ว
2. **ไฟล์ Log ประจำแต่ละหน้าและ Method (`PAGE_LOG.md`) — ประวัติรายโฟลเดอร์ ("สั่งอะไร → แก้ไฟล์/Method ไหน → ผลลัพธ์/Error → แตะ Backend/DB ไหม"):**
   - เมื่อสร้างหรือแก้ไขไฟล์ในโฟลเดอร์ใด (ทั้ง Angular `pages/`, `ui/`, `core/layout/`, และ Backend `usecases/`, `interface/handlers/`, `infrastructure/`) ให้สร้าง/อัปเดตไฟล์ `PAGE_LOG.md` ในโฟลเดอร์นั้นๆ แบบ On-Demand ตามรูปแบบในหมวดที่ 4
3. **ไฟล์วิเคราะห์และป้องกัน Error (`docs/ERROR_LOG.md`) — ประวัติ Error ระดับหน้าและ Method:**
   - ทุกครั้งที่เจอ Error ระหว่าง Build, Test, Migration หรือ Runtime ห้ามแปะ Error ดิบๆ ทิ้งไว้ ต้องวิเคราะห์ Root Cause ก่อน แล้วบันทึกลง `docs/ERROR_LOG.md` ตามแม่แบบในหมวดที่ 4.1 (และอ่านไฟล์นี้ก่อนเริ่มแก้งานใหญ่เพื่อกันพลาดซ้ำ)
4. **ตารางสรุปท้ายคำตอบในแชท:**
   - ปิดท้ายคำตอบในแชทด้วยตาราง Benchmark 5 คอลัมน์ชุดเดียวกันของรอบงานนั้น เพื่อให้ผู้ใช้ตรวจสอบได้ทันทีโดยไม่ต้องเปิดไฟล์เพิ่ม
5. **ไฟล์ Log ประวัติแชททุกคำสั่ง ([`docs/CHAT_LOG.md`](../docs/CHAT_LOG.md)) — เก็บทุก Prompt (รวมถาม-ตอบ / Read-only):**
   - บันทึกทุกคำสั่ง/คำถามของผู้ใช้ (Newest First ใต้ `<!-- CHAT_LOG_ENTRIES_START -->`, Append-Only) ไม่ว่าจะเป็นงานแก้โค้ดหรือถาม-ตอบ/ตรวจเช็กแบบ Read-only เพื่อให้ตามรอยบทสนทนาได้ครบโดยไม่ทำให้ `BENCHMARK_LOG.md` และ `PAGE_LOG.md` บวม

---

## 4. Per-Folder Work Log (ไฟล์ `PAGE_LOG.md` ประจำแต่ละโฟลเดอร์ที่แตะงาน)

ใช้แยกติดตามงานระดับรายโฟลเดอร์ว่า **"ผู้ใช้สั่งอะไร → AI เขียนไฟล์/โค้ดอะไรไปบ้าง → ผลลัพธ์และ Error ที่เจอ (ถ้ามี) → แตะ Backend/DB อะไร → เหลืออะไรค้างต่อ"**

- **ตำแหน่งไฟล์:** วางติดในโฟลเดอร์ที่สร้างหรือแก้ไขงานนั้นเลย เช่น:
  - Frontend: `frontend/src/app/features/<domain>/pages/<page>/PAGE_LOG.md`, `frontend/src/app/features/<domain>/ui/<component>/PAGE_LOG.md`, `frontend/src/app/core/layout/PAGE_LOG.md`
  - Backend: `backend/src/HrmSaas.Application/Features/<Module>/PAGE_LOG.md`, `backend/src/HrmSaas.WebApi/Controllers/v1/PAGE_LOG.md`
- **ความปลอดภัยต่อ Build & Bundle:** Angular CLI (`tsconfig.app.json` รับเฉพาะ `src/**/*.ts`) และ .NET SDK (`*.csproj` compile เฉพาะ `*.cs`) จะไม่รวมไฟล์ `.md` เข้า Bundle หรือ Assembly จึงไม่กระทบ Build และขนาดไฟล์แม้แต่ไบต์เดียว
- **การสร้างแบบ On-Demand (Anti-Bloat):** ให้สร้าง `PAGE_LOG.md` เฉพาะโฟลเดอร์ที่มีการสร้างหรือแก้ไขไฟล์จริง **ห้าม** สร้างไฟล์ `PAGE_LOG.md` เปล่าๆ ทิ้งไว้ล่วงหน้าสำหรับโฟลเดอร์ที่ยังไม่ได้แตะ
- **กติกาการอัปเดต:**
  - **Newest First:** แทรกรอบงานใหม่ใต้ `<!-- PAGE_LOG_ENTRIES_START -->` ทันที
  - **Append-Only:** เก็บประวัติคำสั่งเดิมไว้ทั้งหมด ห้ามลบทิ้ง
  - **Log Errors Honestly:** หากระหว่างทำเจอ Error (เช่น Build fail, CSS budget exceeded, Test fail, Compile error) ให้บันทึกทั้ง Error ที่เจอและวิธีที่แก้จนผ่านลงในช่อง `ผลลัพธ์ / Error ที่เจอ` ด้วยเสมอ

### แม่แบบมาตรฐานของ `PAGE_LOG.md` (Mandatory Template — ครอบคลุม Page & Method)

```markdown
# Work Log — <Folder / Module Name>

- **Component / Module:** `<Name>`
- **Path:** `<relative/path/>`
- **Status:** `In Progress` | `Done`

<!-- PAGE_LOG_ENTRIES_START -->

## [YYYY-MM-DD HH:mm] <สรุปหัวข้อคำสั่ง / รอบงาน>

| สิ่งที่สั่ง (Request) | ไฟล์ & Method ที่เขียน/แก้ (Files & Methods) | ผลลัพธ์ / Error ที่เจอ (Result & Errors) | Backend / DB ที่แตะ | ค้างทำต่อ / หมายเหตุ (Pending) |
| :--- | :--- | :--- | :--- | :--- |
| <คำสั่งของผู้ใช้> | `<file>: methodA(), methodB()` | <ผล Build/Test/Runtime + Error ที่เจอและวิธีแก้ (ถ้ามี)> | <Endpoint/Entity/Migration หรือ `ไม่มี`> | <สิ่งที่ค้าง หรือ `ไม่มี`> |
```

---

### 4.1 Error Analysis & Prevention Log (`docs/ERROR_LOG.md`)

ทุกครั้งที่เกิด Error ระหว่าง Build, Test, Migration หรือ Runtime ให้วิเคราะห์สาเหตุให้จบก่อนแล้วบันทึกลง `docs/ERROR_LOG.md` (Newest First ใต้ `<!-- ERROR_LOG_ENTRIES_START -->`) **และห้ามบันทึก Password, Token, Connection String หรือ PII ดิบลงใน Log เด็ดขาด (ต้อง Mask เป็น `***`)**:

```markdown
# Error Analysis & Prevention Log

<!-- ERROR_LOG_ENTRIES_START -->

## [YYYY-MM-DD HH:mm] <ชื่อ Error สั้นๆ>

- **จุดที่เกิด (Page / Method / File):** `<path/to/file> -> <methodName()>`
- **อาการ / ข้อความ Error:**
  > <ข้อความ Error จริงแบบกระชับ>
- **วิเคราะห์สาเหตุ (Root Cause):** <อธิบายสาเหตุที่แท้จริงว่าทำไมถึงเกิด>
- **วิธีแก้ (Resolution):** <แก้ยังไงจนผ่าน พร้อมผลรันยืนยันหลังแก้>
- **แนวทางเลี่ยงในครั้งหน้า (Prevention Rule):** <ครั้งหน้าต้องเช็กอะไร หรือเลี่ยงรูปแบบไหนเพื่อไม่ให้เกิดซ้ำ>
```

---

## 5. ขอบเขตที่บังคับ vs ข้อยกเว้น (When Required vs Exceptions)

| สถานะ | ขอบเขตงาน |
| :--- | :--- |
| **บังคับต้องทำ (Mandatory)** | - สร้างหรือแก้ไข Angular Pages, Shared/Feature Components, Services, Guards, Interceptors, Styles/Tokens (รวมถึงอัปเดต `PAGE_LOG.md` ของหน้าที่เกี่ยวข้อง)<br>- สร้างหรือแก้ไข .NET Controllers, Endpoints, Commands/Queries, Domain Entities, Middleware, Options<br>- สร้างหรือแก้ไข EF Core Configurations, Migrations, RLS Policies, Database Seeder<br>- เพิ่มหรือแก้ไขไฟล์กติกา / สถาปัตยกรรมของโปรเจกต์ (`AGENTS.md`, `plan/*.md`, `docs/DATA_DICTIONARY.md`, `docs/DESIGN_SYSTEM.md`) |
| **ยกเว้นไม่ต้องบันทึกใน `BENCHMARK_LOG` / `PAGE_LOG` (Exempt)** | - การถาม-ตอบ อธิบายแนวคิด หรือวิเคราะห์โค้ดโดยไม่มีการแก้ไขไฟล์ *(ให้บันทึกเฉพาะใน [`docs/CHAT_LOG.md`](../docs/CHAT_LOG.md) แทน)*<br>- การแก้คำสะกดหรือจัดหน้าเล็กน้อยในเอกสารที่ไม่กระทบโค้ดและกติกาของระบบ |

---

## 6. ตัวอย่างการลงบันทึก (Standard Examples)

| หน้า / Component ที่ทำ | ทำทำไม | เพิ่ม/แก้ Backend / DB ไหม | เหตุผลที่ต้องใส่ / ไม่ใส่ | ผลตรวจ (Build / API: OFF / Zero-Hardcode) |
| :--- | :--- | :--- | :--- | :--- |
| `/portal/dashboard` (`PortalDashboardPageComponent`, `PortalDashboardService`) | รวมภาพรวมกะวันนี้, ปุ่ม Check-in/out, โควตาวันลา และรายการรออนุมัติไว้ในหน้าแรกโดยไม่ให้ Frontend ยิง Request หลายเส้นพร้อมกัน | **เพิ่ม Backend:** `GET /api/v1/dashboard/portal-summary` (`DashboardController`, `GetPortalSummaryQueryHandler`) — **ไม่เพิ่มตาราง DB ใหม่** | Aggregate ข้อมูลจากตาราง Attendance, Leave, Payslip ที่มีอยู่แล้วใน 1 Query เพื่อลด Network Round-trip และคุม Permission-aware Projection จากฝั่ง Server | `BE build: PASS \| FE build: PASS \| API: OFF: PASS \| Zero-Hardcode & No Badge: PASS` |
| `/shared/ui/status-indicator` (`StatusIndicatorComponent`) | ใช้แสดงสถานะด้วยจุดสี `6px` + ข้อความตามกฎ No Badge ให้หน้าตารางทั้งหมดใช้รูปแบบเดียวกัน | `ไม่มี — ใช้ API เดิม` (รับค่า `statusCode` / `label` จาก DTO ของแต่ละหน้า) | แยกเป็น Dumb Presentational Component กลางเพื่อให้ทุก Feature Reuse ได้โดยไม่ต้องสร้างตารางหรือ Endpoint เพิ่ม | `FE build: PASS \| API: OFF: N/A (Presentational) \| CSS Tokens & No Badge: PASS` |

> **ห้ามเขียนแบบนี้ (Forbidden Anti-Patterns):**
> - **ห้าม** ใส่ `-` หรือเว้นว่างในช่อง `เพิ่ม/แก้ Backend / DB ไหม` หรือ `เหตุผลที่ต้องใส่ / ไม่ใส่`
> - **ห้าม** เขียนเหตุผลกำกวม เช่น `"ตาม requirement"` หรือ `"ปรับ UI ให้สวยขึ้น"` โดยไม่ระบุปัญหาที่แก้
> - **ห้าม** ใส่ `PASS` ในช่องผลตรวจถ้ายังไม่ได้รันคำสั่ง Build หรือทดสอบจริงในรอบนั้น (ถ้าจุดไหนยังไม่ได้รัน ให้ระบุตรงๆ เช่น `Not run` พร้อมเหตุผล)
