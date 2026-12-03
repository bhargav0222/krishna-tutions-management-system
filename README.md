<div align="center">

# 🎓 Krishna Tuitions — Tuition Center & Faculty Management System

**An offline-first, cloud-synchronized Android & Web operations platform actively used in daily institutional management at Krishna Tuitions (Guntur, AP).**

![Status](https://img.shields.io/badge/Status-In%20Production%20Use-10B981?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Android%20APK%20%2B%20Web-0F172A?style=for-the-badge&logo=android)
![Stack](https://img.shields.io/badge/Stack-React%2018%20%7C%20TypeScript%20%7C%20Capacitor%208-2563EB?style=for-the-badge)
![Database](https://img.shields.io/badge/Cloud%20DB-Supabase%20PostgreSQL%2015%2B-059669?style=for-the-badge)
![Offline](https://img.shields.io/badge/Offline%20Engine-Dexie%20IndexedDB%20%2B%20FIFO%20Queue-D97706?style=for-the-badge)
![Security](https://img.shields.io/badge/Auth-PBKDF2--SHA256%20(100k)%20%2B%20RBAC-DC2626?style=for-the-badge)

</div>

> [!NOTE]
> **Portfolio Showcase Notice:** This repository hosts the complete technical architecture, database blueprint, security model, UI previews, and verification results for **Krishna Tuitions Management System**. Because the platform is actively deployed in daily production at the coaching center, **application source code, environment credentials, signing keystores, and the production APK are intentionally kept private** to protect institutional records and student/parent privacy (see [NOTICE.md](./NOTICE.md)).

---

## 📌 Real-World Problem & Solution

Coaching and tuition institutes traditionally manage high-volume daily workflows across fragmented paper notebooks: a 9-column admissions calling register, class-wise attendance registers, monthly fee books, and daily syllabus diaries. This leads to lost follow-up leads, manual fee reconciliation errors, inability to verify attendance history across multiple tutors, and zero remote visibility when the Director is away from the center.

**Krishna Tuitions** digitizes the entire operation into a unified, dual-portal Android & Web system engineered specifically for real-world Indian coaching institute conditions (intermittent mobile data, multiple faculty smartphones, WhatsApp parent outreach, and Excel reporting):

- **Director (Admin) Portal:** Offline-resilient master workspace managing admissions CRM leads, enrolled students, monthly fees, faculty access scopes, multi-sheet Excel exports, and zero-cost cloud backups.
- **Tutor / Faculty Portal:** Strictly online-enforced, class-sandboxed workspace where tutors mark roll call and log daily topics taught **exclusively for their assigned classes** — with zero visibility into admissions call leads, financial fee ledgers, or center settings.

---

## 🏗️ System Architecture Blueprint

![Krishna Tuitions 4-Tier System Architecture](./docs/diagrams/01_system_architecture.svg)

### Core Engineering Highlights

| Layer | Technology & Implementation | Engineering Impact |
| :--- | :--- | :--- |
| **Mobile & Frontend** | **React 18**, **TypeScript 5.6**, **Vite 5**, **Tailwind CSS**, **Capacitor 8** | Compiles to a lightweight ~3.37 MB signed Android APK (`com.krishnatuitions.app`) with native hardware back-button stack navigation. |
| **Offline-First Sync** | **Dexie.js (IndexedDB v3)** + Persistent **FIFO `syncQueue`** + `navigator.storage.persist()` | Delivers **&lt;2ms local UI updates**; mutations automatically persist into an offline FIFO queue on network drops and auto-drain upon reconnect or pull-to-refresh. |
| **Cloud Source of Truth** | **Supabase PostgreSQL 15+** + **Realtime Publications** + **RLS** | Synchronizes 7 normalized relational tables across Director and faculty devices with performance indices and composite unique constraints. |
| **Cryptographic Auth** | Web Crypto API **PBKDF2-SHA256** (`100,000` iterations, 16-byte CSPRNG salt) | Zero plaintext PINs stored locally or in PostgreSQL; constant-time verification, SHA-256 signed local sessions, and 5-attempt/30s brute-force lockout. |
| **DB-Enforced Integrity** | PostgreSQL Trigger (`trg_freeze_past_attendance`) + Dual Delete Tombstones | Past attendance records are locked at **both** the UI layer and PostgreSQL engine level; `[DELETED]` tombstones prevent deleted records from resurrecting on sync. |
| **Native Android Exports** | Custom Java `BridgeActivity` (`AndroidNative.exportFile`) | Saves `.xls`, `.csv`, and `.json` files via Android `MediaStore.Downloads` and triggers the native `FileProvider` Share Sheet (WhatsApp, Excel, Google Sheets, Drive), bypassing Android WebView blob download failures. |
| **0-Cost Serverless Cloud** | **Google Apps Script** Webhook + **Remote Key Beacon** | Archives monthly JSON + CSV database snapshots straight into Google Drive (`YYYY-MM/`) at \$0 server cost and supports over-the-air DB key rotation without rebuilding the APK. |

---

## 📱 Mobile UI & Workflow Showcase

### Production Mobile UI Preview (Anonymized Sample Data)

![Krishna Tuitions Mobile UI Modules](./docs/diagrams/05_ui_modules_preview.svg)

<details>
<summary><strong>📸 Real Hardware Build Capture — Role-Based Cryptographic Login Screen</strong></summary>

<p align="center">
  <img src="./docs/screenshots/01_login_portal.png" alt="Krishna Tuitions Android Login Portal" width="280" />
</p>

</details>

---

## 🚀 Key Functional Modules

### 1. Admissions CRM & 4-Channel Lead Segregation
- Models the center's exact **9-column Admissions Register** (`S.No`, Date, Phone, School/College, Class, Area, Expected Joining, Follow-up 1, Follow-up 2, Next Calling Date, Status).
- **4-Channel Lead Source Tracking:** Classifies every inquiry across **Direct Call**, **On-Site Walk-in**, **Justdial**, and **Through Ad**, with live counts and horizontally scrollable filter pills on the Active tab plus a unified **Today's Calls** priority queue.
- **Compact High-Density Layout:** Engineered cards display **4+ entries per mobile screen** simultaneously with one-tap `tel:` dialing, pre-filled `wa.me` WhatsApp follow-ups, quick rescheduling, **1-click Lead-to-Student Enrollment**, and live cloud-confirmation spinners (`Loader2`).

### 2. Enrolled Student Directory & Monthly Fee Ledger
- Real-time monthly financial summary (`Expected Fee` vs. `Collected` vs. `Pending Count`) across selectable billing months (`YYYY-MM`).
- Records **Paid**, **Partial**, and **Pending** states with `cash`, `upi`, and `bank_transfer` payment modes and generated receipt numbers (`KT-REC-...`).
- Direct parent communication via one-tap calling and pre-formatted WhatsApp fee reminders/receipts.
- **Cascade Deletion Safety Guard:** Permanently removing a student requires typing `"delete"` and atomically cleans child `attendance`, `study_logs`, and `fees` records locally and in PostgreSQL.

### 3. Daily Attendance, Freeze Rule & Syllabus Study Logs
- **Fast Roll Call:** One-tap `Present` / `Absent` toggles and batch `Mark All Present` with per-row cloud sync confirmation indicators.
- **1-Day Attendance Freeze Rule:** Once a calendar date passes, attendance for that day becomes immutable in both UI and PostgreSQL (`prevent_past_attendance_mutation()` trigger), preserving institutional audit integrity while still permitting catch-up **Daily Study Logs**.
- **Time-Filtered Student Analytics:** Computes attendance percentages (`present / totalRecorded`) and merges faculty syllabus logs across `This Month`, `Last 30 Days`, `Last 90 Days`, `All Time`, or custom date ranges.

### 4. Multi-Format Institutional Export Engine
- Generates a styled **5-Sheet Master Excel Workbook (`.xls` SpreadsheetML)**:
  1. `Admission_Calls`
  2. `Enrolled_Students`
  3. `Daily_Attendance`
  4. `Daily_Study_Logs`
  5. `Fee_Collection`
- Also exports filtered individual Student Attendance + Syllabus Reports (`.xls` and `.csv`), 9-column Calls Ledger CSVs (`papaparse`), and complete JSON restoration payloads routed through the native Android Java bridge.

### 5. Offline Resilience & Sync Queue Control
- **Optimistic Local Writes:** Every Director action immediately updates IndexedDB (`Dexie`) for instant UX, then attempts live Supabase synchronization.
- **Zero-Loss Offline Mode:** If offline or encountering a transient network error, actions persist in Dexie `syncQueue`, displaying an animated **`[N Queued]`** badge in the top bar and syncing automatically when connectivity returns (or manually via the Sync Queue inspector modal).

---

## 🛠️ Technology Stack Summary

| Category | Technologies Used |
| :--- | :--- |
| **UI & Styling** | React `18.3.1`, TypeScript `5.6.3`, Tailwind CSS `3.4.16`, Lucide React `0.468.0` |
| **Build & Mobile Runtime** | Vite `5.4.11`, Capacitor `8.5.3` (`@capacitor/android`, `@capacitor/app`), Gradle / Java (`MainActivity.java`) |
| **Cloud & Local Databases** | Supabase (`@supabase/supabase-js` `2.118.0`, PostgreSQL 15+), Dexie `4.0.10`, `dexie-react-hooks` |
| **Security** | Web Crypto API (`SubtleCrypto`: PBKDF2-SHA256, CSPRNG, SHA-256 Session Signatures) |
| **Exports & Backup** | Custom XML SpreadsheetML Engine, PapaParse `5.4.1`, jsPDF `2.5.2`, Google Apps Script (`DriveApp`) |

---

## 📊 Verification & Build Metrics

Verified prior to production release assembly (`tsc && vite build` + automated logic & role simulation suites):

- **TypeScript & Production Bundle (`tsc && vite build`):** 0 TypeScript errors; Vite production bundle cleanly compiled and synced via Capacitor (`npx cap sync android`).
- **Automated Waterflow Verification Suite (`62 / 62` assertions passed, `0` failed across 7 streams):**
  - *Stream 1:* Salted PBKDF2-SHA256 hashing, salt uniqueness, constant-time verification, session tamper rejection.
  - *Stream 2:* Calls CRM auto-increment `S.No`, today queue filtering, reschedule updates, lead-to-student enrollment, archival.
  - *Stream 3:* Tutor account isolation, duplicate username guard, strict class-boundary sandboxing.
  - *Stream 4:* Daily attendance toggles, **1-Day Freezing Rule enforcement**, catch-up syllabus logging, date-range aggregation, 5-sheet Excel spec.
  - *Stream 5:* Partial and full monthly fee ledger math (`partial` -> `paid`).
  - *Stream 6:* Student cascade deletion blocked without exact `"delete"` confirmation; verified child purge.
  - *Stream 7:* Persistent offline `syncQueue` FIFO draining & `[DELETED]` tombstone filtering during cloud refresh.
- **Full Role Simulation Benchmark:** Validated Director + Tutor end-to-end flows with **&lt; 2ms** local state updates and **~15.7ms** PBKDF2 key derivation (`100,000` iterations).
- **Android Release Build:** `BUILD SUCCESSFUL` via Gradle `assembleRelease` producing signed release binary (`com.krishnatuitions.app` v1.0, `3.37 MB`).

---

## 📚 Detailed Technical Documentation

- 🏛️ **[System Architecture & Sync Pipeline](./docs/ARCHITECTURE.md)** — 4-tier architecture, Offline FIFO Queue lifecycle, Native Android Java Bridge (`MainActivity.java`), and 0-cost Apps Script Key Beacon.
- 🛡️ **[Database Design & Defense-in-Depth Security](./docs/DATABASE_AND_SECURITY.md)** — 7-table ER blueprint, PostgreSQL triggers, PBKDF2 cryptography, RBAC sandboxing matrix, and sanitized schema reference.
- ⚙️ **[Features, Exports & Verification Report](./docs/FEATURES_AND_VERIFICATION.md)** — Deep-dive into every operational workflow, SpreadsheetML export engine, production edge-case fixes, and test results.
