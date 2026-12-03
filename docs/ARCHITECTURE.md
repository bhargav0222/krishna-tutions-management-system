# 🏛️ System Architecture & Offline-First Sync Design

This document details the engineering architecture powering **Krishna Tuitions**, designed for multi-device coordination across low-reliability mobile networks while maintaining zero infrastructure hosting cost beyond managed PostgreSQL free/low-tier usage.

---

## 1. Multi-Tier Architecture Overview

The application implements a **4-Tier Hybrid Offline-First Architecture**:

1. **Tier 1 — React 18 UI & Capacitor 8 Android Shell:** Mobile-first Tailwind CSS views wrapped in a Capacitor Android `BridgeActivity` (`com.krishnatuitions.app`), complete with hardware back-button stack routing (`src/utils/backButton.ts`) and touch Pull-to-Refresh gestures (`PullToRefresh.tsx`).
2. **Tier 2 — Security & Unified Sync Engine:** Salted PBKDF2 authentication, signed local sessions, role-level state partitioning, and `executeWithCloudSync()` mutation orchestration.
3. **Tier 3 — Local IndexedDB (`Dexie v3`):** Reactive local stores bound via `useLiveQuery()` plus a persistent FIFO `syncQueue` store backed by OS-level storage persistence (`navigator.storage.persist()`).
4. **Tier 4 — Supabase PostgreSQL 15+ & Google Apps Script:** Multi-device cloud source of truth with Realtime publications, PostgreSQL triggers, RLS policies, and a zero-cost Google Drive snapshot + OTA key-broadcast webhook.

---

## 2. Offline-First Mutation & Persistent FIFO Queue Engine

To prevent silent data loss on intermittent 3G/4G connections in classrooms, mutations never block on network availability before reflecting locally — yet still surface explicit cloud confirmation status to the Director.

![Offline Sync Queue Lifecycle](./diagrams/02_offline_sync_flow.svg)

### Execution Lifecycle (`executeWithCloudSync`)

```mermaid
sequenceDiagram
    actor User as Director UI
    participant Dexie as IndexedDB (Dexie v3)
    participant Queue as Persistent syncQueue
    participant Worker as processSyncQueue()
    participant Cloud as Supabase PostgreSQL

    User->>Dexie: 1. Immediate Local Write (<2ms UI update)
    User->>User: Show Loader2 Confirmation Spinner
    alt Network Online & Cloud Reachable
        User->>Cloud: 2. Push Upsert / Update / Delete
        Cloud-->>User: HTTP 200 / DB ACK
        User->>User: Stop Spinner + Show "Synced to Cloud" Toast
    else Offline or Network Timeout
        User->>Queue: 2B. Persist {entity, action, payload, status: 'pending'}
        Queue-->>User: Header shows animated "[N Queued]" Pill
    end

    Note over Queue,Cloud: Triggered by OS 'online' event, Pull-To-Refresh, App Start, or Manual Sync
    Worker->>Queue: Fetch pending items ordered by ++id (FIFO)
    loop Each Queued Mutation
        Worker->>Queue: Mark status = 'syncing'
        Worker->>Cloud: Execute Cloud Repository Call
        alt Success
            Worker->>Queue: Remove entry from queue
        else Failure
            Worker->>Queue: Mark status = 'failed' + capture error message
        end
    end
    Worker->>Cloud: pullCloudDataIntoLocalCache() (filters [DELETED] tombstones)
    Cloud-->>Dexie: Reconcile clean multi-device snapshot
```

### Key Reliability Guarantees
- **Survives Process Termination:** Queued edits are stored in IndexedDB (`syncQueue: '++id, entity, action, status, timestamp'`), persisting across app restarts, screen locks, and network transitions.
- **Persistent Storage Lock:** Calls `navigator.storage.persist()` on boot to ask Android/Chromium WebView not to evict local cache data under storage pressure.
- **Drain-Before-Pull Ordering:** `handleFullRefresh()` always runs `processSyncQueue()` **before** `pullCloudDataIntoLocalCache()` so local queued edits are never overwritten by older cloud state during refresh.
- **Primary Key Sequence Conflict Recovery:** When multiple devices insert inquiry records while one is offline, local auto-increment IDs can collide with PostgreSQL `BIGSERIAL` IDs (`23505` unique violation). The cloud repository catches `23505`, strips the explicit `id` so PostgreSQL allocates a clean sequence ID, and updates the local Dexie record to stay aligned.

---

## 3. Native Android Java Bridge (`MainActivity.java`)

### Solving Android WebView Download Failures
Standard browser `Blob` URLs (`<a download>` or `URL.createObjectURL`) frequently fail silently inside Android WebView containers when exporting `.xls`, `.csv`, or `.json` files. To guarantee 100% reliable exports on every Android OS version, Krishna Tuitions implements a **3-tier cascading export pipeline** (`csvBackupEngine.ts` + `MainActivity.java`):

1. **Tier A — Custom Java Bridge (`window.AndroidNative.exportFile`):**
   - Frontend encodes file text to Base64 and invokes `@JavascriptInterface public void exportFile(base64Data, filename, mimeType)`.
   - On **Android 10+ (API 29+)**, Java writes directly into scoped public storage via `MediaStore.Downloads` (`Downloads/KrishnaTuitions/`), requiring zero legacy storage permissions.
   - Simultaneously writes a shareable copy into `cache/exports/` and launches Android's `FileProvider` `Intent.ACTION_SEND` chooser so faculty can immediately open reports in Microsoft Excel / Google Sheets or forward them on WhatsApp.
2. **Tier B — Web Share API Level 2 (`navigator.canShare({ files })`):** Used on mobile browsers supporting native file share sheets.
3. **Tier C — Standard Anchor Download:** Clean browser fallback for desktop/web administration.

### Hardware Back-Button Navigation Stack (`src/utils/backButton.ts`)
- Tracks visited Admin tabs in a deduplicated `tabStack` (`['calls']`, `['calls', 'students']`, etc.).
- Pressing Android's physical/gesture back button pops the tab history via `@capacitor/app` `backButton` listener; at root, triggers a 2-second `"Press back again to exit"` confirmation toast before minimizing/exiting.

---

## 4. Zero-Cost Serverless Backup & Dynamic Key Beacon

Using **Google Apps Script (`server/google_apps_script_server.js`)** deployed as an HTTPS web app endpoint, the institute gains two zero-cost capabilities without running paid Node/Docker servers:

1. **Automated Organized Drive Snapshots (`doPost`):**
   - Organizes backups inside Google Drive under `Krishna Tuitions Backups / YYYY-MM /`.
   - Writes both complete timestamped JSON snapshots (`backup_YYYY_MM_DD_HHmm.json`) and formatted Calls Ledger CSVs (`calls_ledger_YYYY_MM_DD_HHmm.csv`).
2. **Over-the-Air Remote Key Beacon (`GET_KEYS` / `BROADCAST_KEYS`):**
   - If the Director rotates Supabase project URLs or API keys in **Cloud & System Settings**, clicking broadcast publishes the updated config to the Google Beacon.
   - Faculty devices execute `syncKeysFromRemoteBeacon()` silently on startup/reconnect and dynamically reset the singleton Supabase client via `setRuntimeSupabaseCredentials()` without requiring anyone to uninstall or reinstall the APK.
