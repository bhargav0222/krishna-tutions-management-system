# 🛡️ Database Design & Defense-in-Depth Security

## 1. Entity-Relationship Architecture

The platform persists institutional records across **7 PostgreSQL tables** in Supabase (mirrored locally in **Dexie.js IndexedDB v3** alongside a client-only `syncQueue` table).

![Database ER Schema Blueprint](./diagrams/03_database_er_diagram.svg)

### Relational Entity Map (Mermaid)

```mermaid
erDiagram
    CALLS {
        bigserial id PK
        int s_no
        date date
        text phone
        text school_college
        text class_name
        text area
        text joining_expectation
        text followup_1
        text followup_2
        date next_call_date
        text status "pending|visited|joined|closed"
    }

    STUDENTS {
        bigserial id PK
        int s_no
        text name
        text parent_phone
        text student_phone
        text class_name
        text school_college
        text area
        numeric monthly_fee
        date joined_date
        text status "active|inactive"
    }

    ATTENDANCE {
        bigserial id PK
        date date
        bigint student_id FK "ON DELETE CASCADE"
        text status "present|absent"
        text marked_by
        timestamptz timestamp
    }

    STUDY_LOGS {
        bigserial id PK
        date date
        text faculty_name
        text class_name
        bigint student_id FK "ON DELETE SET NULL"
        text student_name
        text subject
        text topics_covered
        text remarks
    }

    FEES {
        bigserial id PK
        bigint student_id FK "ON DELETE CASCADE"
        text month "YYYY-MM"
        numeric amount_due
        numeric amount_paid
        text status "paid|partial|pending"
        date paid_date
        text payment_mode "cash|upi|bank_transfer"
        text receipt_no
    }

    TUTORS {
        bigserial id PK
        text name
        text username "UNIQUE"
        text password_hash "PBKDF2 SHA-256"
        text password_salt "16-byte CSPRNG"
        text_array assigned_classes
        text phone
    }

    SETTINGS {
        bigserial id PK
        text tuition_name
        text owner_name
        text admin_pin_hash "PBKDF2 SHA-256"
        text admin_pin_salt "16-byte CSPRNG"
        text phone
        text address
    }

    CALLS ||--o| STUDENTS : "1-click enrolls"
    STUDENTS ||--o{ ATTENDANCE : "unique(date, student_id)"
    STUDENTS ||--o{ STUDY_LOGS : "curriculum log"
    STUDENTS ||--o{ FEES : "unique(student_id, month)"
    TUTORS ||--o{ STUDENTS : "class-scoped RBAC"
```

### Sanitized Performance Indices & Constraints
- `idx_calls_date_status` on `calls (next_call_date, status)` — sub-millisecond Today's Calls queue rendering.
- `idx_calls_phone` on `calls (phone)` — instant phone lookup across inquiry logs.
- `idx_students_class_status` on `students (class_name, status)` — accelerates tutor batch sandboxing.
- `idx_attendance_date_student` + `CONSTRAINT unique_daily_student_attendance UNIQUE (date, student_id)` — prevents duplicate daily roll-call records.
- `idx_fees_month_student` + `CONSTRAINT unique_student_monthly_fee UNIQUE (student_id, month)` — guarantees exactly one fee ledger entry per student per billing month.

---

## 2. Defense-in-Depth Security Architecture

![Security & RBAC Architecture](./diagrams/04_security_rbac_flow.svg)

### 2.1 Zero-Plaintext Cryptographic Authentication
Implemented using the browser/WebView native **Web Crypto API (`SubtleCrypto`)** with no weak client hashing:
- **Salted Key Derivation:** Every Director PIN and Tutor password uses **PBKDF2 with SHA-256**, `100,000` iterations, a unique **16-byte random hex salt** (`crypto.getRandomValues`), and a **256-bit** derived key.
- **Constant-Time Verification:** Hashes are compared via bitwise XOR accumulation across every character position (`mismatch |= computed.charCodeAt(i) ^ stored.charCodeAt(i)`) to eliminate timing side channels.
- **Tamper-Resistant Signed Sessions:** Authenticated user state stored in `localStorage` includes a cryptographic `SHA-256` signature binding `userId:role:salt`. On startup hydration, tampering with `"role": "admin"` fails signature verification (`verifySessionSignature()`) and terminates the session.
- **Brute-Force Lockout:** Entering 5 incorrect PIN/password attempts triggers a 30-second client cooldown lock (`MAX_FAILED_ATTEMPTS = 5`, `LOCKOUT_SECONDS = 30`).

### 2.2 Dual-Portal Role Sandboxing Matrix

| Operational Feature | Director (`admin`) | Tutor / Faculty (`tutor`) |
| :--- | :---: | :---: |
| **Admissions CRM & Lead Sources** | Full Read/Write/Delete | Completely Hidden (`calls = []`) |
| **Monthly Fee Ledger & Receipts** | Full Read/Write/Delete | Completely Hidden (`fees = []`) |
| **Student Directory Access** | All Institute Classes | Strictly Scoped to `assignedClasses[]` |
| **Daily Roll Call (`today`)** | Permitted | Assigned Classes Only |
| **Past Attendance Editing (`date < today`)** | Blocked (UI + PostgreSQL Trigger) | Blocked (UI + PostgreSQL Trigger) |
| **Daily Study / Syllabus Logs** | All Students & Catch-Up Edits | Assigned Classes Only |
| **Tutor Accounts & Class Scopes** | Create / Edit / Reset PIN / Delete | Inaccessible |
| **Offline Mode Behavior** | Full Offline Operation + Sync Queue | Blocked via `NoInternetScreen` |

### 2.3 Server-Side PostgreSQL Trigger: 1-Day Attendance Freeze
Even if an unauthorized actor bypasses the mobile UI and calls Supabase REST APIs directly, a PostgreSQL `BEFORE UPDATE OR DELETE` trigger locks historical attendance records at the database engine level:

```sql
CREATE OR REPLACE FUNCTION prevent_past_attendance_mutation()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.date < CURRENT_DATE THEN
        RAISE EXCEPTION 'ATTENDANCE_FROZEN: Attendance records for past dates are permanently locked and cannot be modified or deleted.';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_freeze_past_attendance
BEFORE UPDATE OR DELETE ON public.attendance
FOR EACH ROW
EXECUTE FUNCTION prevent_past_attendance_mutation();
```

### 2.4 Dual Delete Protection & Zero-Resurrection Tombstones
When a call inquiry or student record is deleted:
1. The system removes the record locally and attempts a hard `DELETE` against PostgreSQL.
2. If Row-Level Security or transient permission constraints block hard deletion (0 affected rows), it automatically falls back to marking a soft-delete tombstone (`[DELETED]` / `status = 'deleted'`).
3. `pullCloudDataIntoLocalCache()` filters out all records bearing `[DELETED]` or `status === 'deleted'` so purged entries **never resurrect** across synced devices after a pull-to-refresh.
4. Destructive student deletion further requires explicit user confirmation by typing the exact string `"delete"`, cascading cleanup across child `attendance`, `study_logs`, and `fees`.
