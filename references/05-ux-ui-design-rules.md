# 05. UI/UX Pro Max & CSS Token Architecture Rules

> **Visual Direction:** Enterprise High-Density SaaS (Clean, Sharp, Calm, Zero-Clutter)  
> **Agent Directive:** Read EVERY constraint in this file before writing HTML templates or CSS/SCSS. Any use of badge pills, directional accent borders (`border-left`, `border-right`, `border-top`, `border-bottom` thick/colored accent stripes), raw hex colors, or unstandardized local CSS variables is strictly forbidden.

---

## 0. AI Slop Blacklist (สิ่งที่ AI เจนมั่วๆ ใช้บ่อย — ห้ามใช้เด็ดขาด)

| สิ่งที่ห้ามใช้ (Banned Pattern) | เหตุผลที่ห้าม | สิ่งที่ต้องใช้แทน |
| :--- | :--- | :--- |
| `<span class="badge">`, `<div class="pill">` พื้นหลังสีพาสเทล/ทึบ | ทำให้ตาราง B2B ดูรก ลายตา และลดความคมชัด | `<app-status-indicator>` (จุดกลม `6px` + ข้อความสี Semantic) หรือ Typography Weight |
| `border-left` / `border-top` / `border-right` / `border-bottom` แบบแถบสีหนา/สีสถานะ | แพตเทิร์นซ้ำซากสไตล์เทมเพลต AI (`AI-generated look`) | เส้นขอบบางเสมอกันทั้ง 4 ด้าน `1px solid var(--border-subtle)` |
| Gradient ม่วง/น้ำเงิน/นีออน หรือ Glassmorphism (`backdrop-filter`) บนการ์ดข้อมูล | อ่านยาก คอนทราสต์ต่ำ ไม่เหมาะกับงาน Enterprise | พื้นหลังนิ่ง 60-30-10 (`--surface-card`, `--surface-page`) + Sunset Orange เฉพาะ Primary CTA |
| Raw Hex (`#1e293b`), `rgb()`, หรือ CSS Variable ตั้งมั่วเฉพาะหน้า (`--blue-1`) | ธีม Light/Dark พัง คุมความสม่ำเสมอทั้งแอปไม่ได้ | ใช้ Token จาก `src/styles/_tokens.css` และคลาสกลางเท่านั้น |
| Spinner หมุนกลางจอโล่งๆ หรือ `catchError(() => of(MOCK_DATA))` | เกิด Layout Shift (CLS) และซ่อน Error จากผู้ใช้ | Skeleton Block ขนาดเท่าแถวจริง + Inline Error Banner + ปุ่ม Retry |

---

## 1. Strict "No Badge" & "No Directional Accent Border" Policy (กฎเหล็กห้ามใช้ Badge และห้ามใช้แถบสีขอบด้านเดียวเด็ดขาด)

**Prohibition (No Badge):** ห้ามสร้าง `<span class="badge">`, `<div class="pill">`, หรือ Element ที่มีพื้นหลังสีทึบ/พาสเทลขอบมนล้อมรอบข้อความสถานะ (เช่น `[Approved]` สีเขียวเรืองแสง หรือ `[Late]` พื้นหลังแดงอ่อนขอบมน) ในตารางข้อมูลและหน้า Card เด็ดขาด เพราะทำให้หน้าจอ B2B HRMS ที่มีข้อมูลหลายสิบคอลัมน์ดูรก ลายตา และลดความคมชัดระดับองค์กร

**Prohibition (No Directional Accent Border — ห้ามให้หน้าตาดู AI):** ห้ามใช้ `border-left`, `border-right`, `border-top`, หรือ `border-bottom` แบบแถบสีหนาหรือสีสถานะเพื่อเน้น Card, Banner, Row หรือ Panel (เช่น `border-left: 3px solid var(--status-...)`, `border-top: 3px solid ...`) เด็ดขาด เพราะเป็นแพตเทิร์นซ้ำซากที่ทำให้ UI ดูเหมือนเทมเพลตที่ AI สร้าง (`AI-generated look`) การ์ดและกล่องข้อมูลต้องใช้เส้นขอบบางเสมอกันทั้ง 4 ด้าน (`1px solid var(--border-subtle)`) เท่านั้น (ยกเว้นเส้นแบ่งตาราง/หัวข้อมาตรฐานของโครงสร้าง Layout เช่น `1px solid var(--border-subtle)` ใต้ Header หรือระหว่างแถวตาราง)

### Approved Visual Alternatives for Status Representation
ใช้ 2 วิธีนี้เท่านั้นในการสื่อสารสถานะ (สร้างเป็น Shared Component `<app-status-indicator>` เพียงตัวเดียว):

1. **Status Dot + Semantic Text (สำหรับคอลัมน์สถานะในตาราง, Card และหัวข้อรายละเอียด):**
   - จุดกลมขนาด `6px × 6px` (`border-radius: var(--radius-full)`) วางหน้าข้อความระยะห่าง `var(--space-2)` (`8px`)
   - พื้นหลังโปร่งใส (`background: transparent`) ไม่มีเส้นขอบ ไม่มีกล่องล้อม
   - จุดกลมและข้อความดึงสีจาก Semantic Status Text Token โดยตรง (เช่น `var(--status-success-fg)`, `var(--status-warning-fg)`, `var(--status-danger-fg)`)
2. **Typography Weight & Contrast Hierarchy (สำหรับแบ่งสถานะ Active/Inactive หรือ Draft/Final):**
   - รายการ Active/สำคัญ ใช้ `font-weight: var(--font-weight-medium)` กับ `var(--text-primary)`
   - รายการ Inactive/Locked/Archived ใช้ `font-weight: var(--font-weight-regular)` กับ `var(--text-muted)`

---

## 2. Zero Random Variables & Central CSS Token Architecture

**Prohibition:**
- **ห้าม** เขียนสีดิบ (`#1e293b`, `rgb(...)`, `hsl(...)`) ในไฟล์ `.component.css` / `.component.scss` หรือ Inline `style="..."` เด็ดขาด
- **ห้าม** ตั้งชื่อตัวแปรเฉพาะกิจมั่วๆ ในระดับ Component (เช่น `--blue-1`, `--my-card-bg`, `--temp-padding`, `--status-box-color`)
- **ต้อง** ดึงตัวแปรจากไฟล์กลาง **`src/styles/_tokens.css`** และคลาสจาก **`src/styles/_utilities.css`** เท่านั้น

### 2.1 Master Token Contract (`src/styles/_tokens.css`)
Agent MUST define and strictly consume this **3-Tier Token Naming Convention (`--<category>-<property>-<variant>`)** following the **60-30-10 Color Rule** and **8pt Spatial Grid**:

```css
:root {
  /* =========================================================================
     1. 60% SURFACE & ELEVATION TOKENS (Calm Enterprise Light Canvas)
     ========================================================================= */
  --surface-page: #f8fafc;
  --surface-card: #ffffff;
  --surface-elevated: #ffffff;
  --surface-subtle: #f1f5f9;
  --surface-hover: #f1f5f9;
  --surface-selected: #fff7ed;
  --surface-overlay: rgba(15, 23, 42, 0.45);

  /* =========================================================================
     2. 30% TEXT & STRUCTURAL BORDER TOKENS
     ========================================================================= */
  --text-primary: #0f172a;
  --text-secondary: #334155;
  --text-muted: #64748b;
  --text-inverse: #ffffff;
  --text-brand: #c2410c;

  --border-subtle: #e2e8f0;
  --border-strong: #cbd5e1;
  --border-focus: #f97316;

  /* =========================================================================
     3. 10% BRAND & INTERACTIVE ACTION TOKENS (Sunset Orange)
     ========================================================================= */
  --action-primary-bg: #f97316;
  --action-primary-hover: #fb923c;
  --action-primary-text: #ffffff;

  --action-secondary-bg: #ffffff;
  --action-secondary-hover: #f8fafc;
  --action-secondary-text: #0f172a;

  /* =========================================================================
     4. SEMANTIC STATUS TOKENS (Text & Indicator Dot Only — NO BADGE BG, NO ACCENT BORDER)
     ========================================================================= */
  --status-success-fg: #15803d;
  --status-warning-fg: #b45309;
  --status-danger-fg: #b91c1c;
  --status-info-fg: #0369a1;
  --status-neutral-fg: #64748b;

  /* =========================================================================
     5. 8PT SPATIAL GRID & RADIUS TOKENS
     ========================================================================= */
  --space-1: 0.25rem;  /* 4px */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 0.75rem;  /* 12px */
  --space-4: 1rem;     /* 16px */
  --space-6: 1.5rem;   /* 24px */
  --space-8: 2rem;     /* 32px */
  --space-12: 3rem;    /* 48px */

  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 8px;
  --radius-full: 9999px;

  /* =========================================================================
     6. TYPOGRAPHY, SHADOW & MOTION TOKENS
     ========================================================================= */
  --font-sans: 'Inter', 'Anuphan', system-ui, -apple-system, sans-serif;
  --font-mono: 'JetBrains Mono', ui-monospace, monospace;

  --text-xs: 0.75rem;    /* 12px */
  --text-sm: 0.875rem;   /* 14px */
  --text-base: 1rem;     /* 16px */
  --text-lg: 1.125rem;   /* 18px */
  --text-xl: 1.25rem;    /* 20px */

  --font-weight-regular: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;

  --shadow-sm: 0 1px 2px 0 rgba(15, 23, 42, 0.05);
  --shadow-drawer: -4px 0 24px rgba(15, 23, 42, 0.08);
  --transition-fast: 150ms cubic-bezier(0.16, 1, 0.3, 1);
}

:root[data-theme='dark'] {
  /* =========================================================================
     DARK THEME OVERRIDES (Figma Material Surface Elevation + Sunset Orange)
     Reference Scale: #121212, #1E1E1E, #232323, #252525, #272727,
                      #2C2C2C, #2E2E2E, #333333, #363636, #383838
     ========================================================================= */
  --surface-page: #121212;
  --surface-card: #1e1e1e;
  --surface-elevated: #333333;
  --surface-subtle: #232323;
  --surface-hover: #252525;
  --surface-selected: rgba(249, 115, 22, 0.14);
  --surface-overlay: rgba(0, 0, 0, 0.65);

  --text-primary: #f5f5f5;
  --text-secondary: #d4d4d4;
  --text-muted: #a3a3a3;
  --text-inverse: #ffffff;
  --text-brand: #fb923c;

  --border-subtle: #2e2e2e;
  --border-strong: #383838;
  --border-focus: #fb923c;

  --action-primary-bg: #f97316;
  --action-primary-hover: #fb923c;
  --action-primary-text: #ffffff;

  --action-secondary-bg: #272727;
  --action-secondary-hover: #2c2c2c;
  --action-secondary-text: #f5f5f5;

  --status-success-fg: #4ade80;
  --status-warning-fg: #fbbf24;
  --status-danger-fg: #f87171;
  --status-info-fg: #38bdf8;
  --status-neutral-fg: #a3a3a3;

  --shadow-sm: 0 4px 4px 0 rgba(0, 0, 0, 0.25);
  --shadow-drawer: -4px 0 24px rgba(0, 0, 0, 0.45);
}
```

### 2.2 Mandatory Global Utility Classes (`src/styles/_utilities.css`)
Components MUST reuse global utilities instead of rewriting common patterns:
- `.tabular-nums`: `font-variant-numeric: tabular-nums;` — **บังคับใช้** กับทุกคอลัมน์ตัวเลขเวลาเข้า-ออกงาน, จำนวนวันลา, ชั่วโมง OT, รหัสพนักงาน และยอดเงินเดือนทั้งหมด
- `.status-indicator`: จัด Flex row `align-items: center; gap: var(--space-2);` คู่กับ `.status-dot` (`6px × 6px` circle)
- `.surface-card`: พื้นหลัง `var(--surface-card)`, ขอบ `1px solid var(--border-subtle)`, `border-radius: var(--radius-lg)`, `padding: var(--space-4)`
- `.skeleton-block`: Animation shimmer โดยใช้ `var(--surface-subtle)` และความสูงตรงกับแถวจริง

### 2.3 Shared Layout Partial vs. Component-Scoped CSS (`src/styles/_shared-layout.css`)
- **Shared / Global-Like CSS:** หาก Component หรือ Page ใดต้องใช้โครงสร้าง CSS ซ้ำกับส่วนกลาง (เช่น `.page-header`, `.page-heading`, `.page-title`, `.page-subtitle`, `.card-header`, `.header-text`, `.section-title`, `.section-subtitle`, `.link-btn`, `.table-scroll`, `.text-muted`) **ห้ามเขียนซ้ำในไฟล์ `.component.css`** ให้แยกไว้ใน `src/styles/_shared-layout.css` แล้ว `@import` เข้ามาในไฟล์ CSS ของแต่ละ Component/Page ที่ใช้งาน (เลือกใช้ Partial ขนาดเล็กแยกจาก `_utilities.css` เพื่อรักษา Component Style Budget `<= 4kB` ตาม `angular.json`)
- **Component / Page-Specific CSS:** กฎ CSS ที่เป็นของหน้าหรือ Component นั้นเฉพาะทาง (เช่น Grid ประจำหน้า, Metric Cards, Punch Actions) ให้เขียนอยู่ใน `*.component.css` ของตัวเองตามปกติ โดยต้องไม่ใช้ Directional Accent Border (`border-left`, `border-right`, `border-top`, `border-bottom` แบบแถบสี)

---

## 3. High-Density Enterprise Layout & 5 Mandatory UI States

### 3.1 Layout Ergonomics
- **Navigation Shell:** Fixed left sidebar (`240px`) + Top Utility Header (`56px`) ที่มี **Active Company / Branch Switcher** และปุ่ม **`API: ON / OFF` Toggle** (ใช้ Status Dot `6px × 6px` + ข้อความ ห้ามใช้ Badge Pill) สำหรับสลับปิด-เปิด API ตรวจจับข้อมูล Hardcode ระหว่างพัฒนาตาม `06-testing-and-api-toggle.md`
- **High-Density Table Rules:**
  - ความสูงแถวมาตรฐาน `44px–48px` (สบายตา กวาดข้อมูลไว ไม่หลวมจนต้องไถยาว และไม่อึดอัด)
  - ช่องข้อความชิดซ้าย (`text-align: left`), ช่องตัวเลขเงิน/วันลา/ชั่วโมงชิดขวา (`text-align: right`) พร้อม `.tabular-nums`
  - หน้าแก้ไขหรือดูรายละเอียดใช้ **Slide-over Drawer** กว้าง `480px–640px` เพื่อรักษาบริบทของตารางด้านหลังไว้ ไม่ต้องเด้งเปลี่ยนหน้าบ่อย

### 3.2 Mandatory 5 UI States (ทุกหน้าและ Data Component ต้องมีครบ)
1. **Default State:** แสดงข้อมูลจริงจาก API Contract อย่างมีลำดับชั้น
2. **Hover & Focus State:**
   - แถวตารางเปลี่ยนพื้นหลังเป็น `var(--surface-hover)` พร้อม Transition `var(--transition-fast)`
   - Input/Button ทุกตัวมี Focus Ring ชัดเจน `outline: 2px solid var(--border-focus); outline-offset: 2px;` (WCAG AA Accessibility)
3. **Loading State (Zero CLS):**
   - ใช้ Skeleton Rows/Cards ที่มีความสูงและช่องไฟเท่ากับข้อมูลจริงทุกประการ ห้ามแสดง Spinner หมุนกลางหน้าจอโล่งๆ ที่ทำให้หน้ากระตุก (Cumulative Layout Shift)
4. **Empty State:**
   - เมื่อ API คืนรายการว่าง `[]` ให้แสดงไอคอนเส้นบางเรียบๆ + คำอธิบายชัดเจนว่าไม่มีข้อมูลเพราะอะไร (เช่น "ยังไม่มีคำขอรออนุมัติในสาขานี้") + ปุ่ม Action ทางไปต่อ (ถ้าสิทธิ์อนุญาต)
5. **Error State:**
   - อ่านข้อความ `title` และ `detail` จาก RFC 7807 `ProblemDetails` ของ Backend มาแสดงใน Inline Error Banner (ใช้กรอบ `1px solid var(--border-subtle)` เสมอกันทั้ง 4 ด้าน + `<app-status-indicator>` สถานะ `danger` ห้ามใช้ `border-left` สีแดง) พร้อมปุ่ม "ลองใหม่อีกครั้ง (Retry)"

---

## 4. Agent Pre-Commit UI Verification Checklist

Before finishing any Frontend UI task, the agent MUST verify:
- [ ] Zero `<span class="badge">` or pill-shaped colored background wrappers exist anywhere in HTML/CSS.
- [ ] Zero directional accent borders (`border-left`, `border-right`, `border-top`, `border-bottom` thick/colored accent stripes) exist on cards, rows, or banners (no AI-generated template look).
- [ ] Zero raw hex/rgb color values or custom non-token CSS variables exist in `.component.css` / `.scss`.
- [ ] All numeric, date/time, quota, and currency columns apply `.tabular-nums` and right-align financial figures.
- [ ] All 5 UI states (`Default`, `Hover/Focus`, `Loading Skeleton`, `Empty`, `Error`) are wired to real API state signals.
- [ ] Verified with Top Navbar `API: OFF` toggle (`06-testing-and-api-toggle.md`): every data section enters Error State cleanly with zero hardcoded numbers, rows, or mock fallback data remaining on screen.
- [ ] Touch/click targets for primary actions and buttons meet minimum ergonomic sizing (`>= 36px` desktop table action / `>= 44px` mobile/check-in primary CTA).
