# ⚙️ Features, Exports & Automated Verification Report

## 1. Core Operational Modules

### A. Admissions CRM (`CallHandlingView`)
Designed directly around Krishna Tuitions' existing 9-column admissions notebook workflow:
- **4-Channel Lead Segregation:** Every new inquiry requires selecting its acquisition channel (`Direct Call`, `On-Site`, `Justdial`, or `Through Ad`). The **Active** tab renders live badge counts per channel via a horizontally scrollable filter strip, while **Today's Calls** merges all follow-up channels due today into a single dialer queue.
- **High-Density 4+ Card Mobile UI:** Engineered compact 4-row card density (~110px per card) showing `#S.No`, Class badge, Lead Source pill, Status pill, bold phone number, locality/school subtitle, merged Next Call Date + Joining Expectation bar, and compact actions (`Reschedule`, `Enroll`, `Archive`, `Delete`) so 4+ leads stay visible simultaneously without excessive scrolling.
- **1-Tap Outreach & Conversion:** Direct Android `tel:` dialer invocation, pre-populated `wa.me` WhatsApp inquiry messages, and 1-click **Enroll -> Student** promotion carrying phone, class, school, and locality seamlessly into the Student Directory.

### B. Enrolled Students & Monthly Fee Ledger (`StudentsFeesView`)
- **Billing-Month Dashboard:** Switch between any `YYYY-MM` period to track total expected tuition fees, collected revenue, and count of pending/partial students.
- **Flexible Collections:** Supports full or partial installments across `cash`, `upi`, and `bank_transfer`, generating structured receipt references (`KT-REC-...`) and formatted WhatsApp fee confirmations/reminders.

### C. Attendance, Curriculum Study Logs & Student Analytics (`AttendanceView`)
- **Daily Roll Call:** Instant Present/Absent toggles and single-tap batch marking (`Mark All Present`), guarded by the 1-Day Freeze rule.
- **Study Logs:** Captures Subject, Topics Covered, Faculty Name, Class, optional individual Student binding, and Remarks — deliberately exempt from the attendance freeze lock so teachers can enter catch-up syllabus records accurately.
- **Time-Range Student Reports:** Aggregates attendance days, calculates attendance percentage, and joins syllabus topics across configurable date filters (`This Month`, `Last 30 Days`, `Last 90 Days`, `All Time`, or custom start/end dates).

---

## 2. Multi-Format Institutional Export Engine (`excelMasterEngine` + `csvBackupEngine`)

| Export Artifact | Format | Worksheets / Columns | Delivery Channel |
| :--- | :--- | :--- | :--- |
| **Master Institutional Workbook** | Styled `.xls` (XML SpreadsheetML) | 5 sheets: `Admission_Calls`, `Enrolled_Students`, `Daily_Attendance`, `Daily_Study_Logs`, `Fee_Collection` | `AndroidNative.exportFile` -> `Downloads/KrishnaTuitions/` + Share Sheet |
| **Individual Student Report** | Styled `.xls` & `.csv` | Attendance %, Date-by-date status, Marked By, Subject, Topics Covered, Remarks | Android Share Sheet / Browser Download |
| **Calls Register Export** | `.csv` (PapaParse) | Exact 9-column Admissions Register + Next Call Date & Status | Local Download + Apps Script Auto-Drive CSV |
| **Full Recovery Snapshot** | `.json` | Versioned JSON dump of all tables for disaster recovery | Google Drive Webhook (`Krishna Tuitions Backups/YYYY-MM/`) |

---

## 3. Production Deployment & Release Specifications

The platform is compiled into a native Android application actively running on staff and Director smartphones:

- **Application ID:** `com.krishnatuitions.app`
- **Packaging Stack:** React + TypeScript + Vite (`dist/`) -> Capacitor 8 (`npx cap sync android`) -> Gradle Release APK (`assembleRelease`)
- **Signed Release Binary:** ~`3.37 MB` (`3,373,561` bytes)
- **Why APK is Excluded Publicly:** Because the live Android binary embeds build-time runtime endpoints for the production Supabase instance and Google Apps Script backup webhook, publishing the APK on GitHub would allow unauthorized extraction of institutional endpoints. It is distributed privately to Krishna Tuitions Director and faculty only.

---

## 4. Verification & Benchmark Summary

All critical security, financial, synchronization, and role-isolation workflows were verified across TypeScript compilation, Gradle release packaging, and automated test suites prior to production rollout:

### Build Verification
- **`tsc && vite build`:** Passed cleanly with **0 TypeScript errors** (`dist/assets` production bundle verified).
- **Gradle `assembleRelease`:** **`BUILD SUCCESSFUL`** (generating signed `app-release.apk`).

### Automated Waterflow Verification (`62 / 62` Assertions Passed, `0` Failed)

| Stream | Domain Verified | Assertions | Outcome |
| :--- | :--- | :---: | :---: |
| **Stream 1** | PBKDF2-SHA256 salting, auth accept/reject, session tamper rejection | 8 | ✅ 8 Passed |
| **Stream 2** | Calls CRM S.No increment, custom fields, today filter, reschedule, enroll, close | 14 | ✅ 14 Passed |
| **Stream 3** | Multi-tutor creation, duplicate username block, strict class isolation | 8 | ✅ 8 Passed |
| **Stream 4** | Attendance toggling, 1-Day Freeze enforcement, study logs, 5-sheet Excel spec | 12 | ✅ 12 Passed |
| **Stream 5** | Fee math transitions (`pending` -> `partial` -> `paid`) | 4 | ✅ 4 Passed |
| **Stream 6** | Typed `"delete"` guard & child record cascade deletion | 7 | ✅ 7 Passed |
| **Stream 7** | Persistent offline `syncQueue` FIFO draining & tombstone pull filtering | 9 | ✅ 9 Passed |
| **Total** | **Full-System Waterflow Verification** | **62** | **✅ 62 / 62 Passed** |

### Full Role Simulation Timings
- **Local UI State Updates:** `< 2ms` instantaneous responsiveness
- **PBKDF2-SHA256 Password Verification (`100,000` iterations):** `~15.7ms`
- **Class Authorization Sandbox Filter:** `< 1ms` (zero Tutor privilege leakage across unassigned classes or Fee/Call ledgers)
- **Roll Call Toggle & Study Log Persistence:** `< 0.1ms` local Dexie write prior to asynchronous cloud ACK
