---
name: project-init
description: >-
  Use this skill when initializing a new project from this template: gathering initial requirements,
  populating ARCHITECTURE.md and PLAN.md, scaffolding app/, and logging the baseline in PROGRESS.md.
---

# Project Initiation SOP (`project-init`)

Gunakan prosedur ini **satu kali** saat proyek baru dimulai dari template agar arsitektur, rencana, dan baseline terdokumentasi matang untuk semua agent berikutnya.

## Langkah Eksekusi
1. **Kumpulkan Konteks Inti (Maks 1 putaran klarifikasi jika belum jelas):**
   - Nama proyek & tujuan utama.
   - Tech stack target (frontend, backend, database, runtime, test runner).
   - Scope fitur MVP vs non-scope.
2. **Isi Dokumen Fondasi (Paralel / Terarah):**
   - `architect` mengisi `ARCHITECTURE.md` (stack, struktur modul `app/`, alur data, ADR awal) dan memecah milestone/task ber-ID (`T-001`, dst.) di `PLAN.md`.
   - `app-engineer` menyiapkan kerangka awal `app/` (termasuk konfigurasi test/lint & `.env.example` bila perlu) dan memverifikasi test runner berjalan.
   - `docs-data-ops` menyiapkan struktur awal `data/` & `docs/` bila diperlukan, lalu mencatat entri inisiasi di paling atas `PROGRESS.md`.
3. **Verifikasi Akhir:**
   - Pastikan `ARCHITECTURE.md`, `PLAN.md`, dan `PROGRESS.md` konsisten (tidak ada placeholder kosong pada bagian yang sudah diputuskan).
   - Laporkan ringkasan struktur siap pakai dan daftar task `TODO` berikutnya ke pengguna.
