---
name: feature-handoff
description: >-
  Use this skill when planning a feature, completing a task, or handing off work between AI agents
  to keep PLAN.md, PROGRESS.md, ARCHITECTURE.md, and docs/ synchronized with minimal token usage.
---

# Feature Planning & Multi-Agent Handoff SOP (`feature-handoff`)

Gunakan prosedur ini saat memulai fitur baru atau menutup task agar agent AI di sesi berikutnya langsung paham konteks tanpa memindai seluruh codebase.

## Fase 1 — Mulai Task (Start-of-Task)
1. Baca `PLAN.md` (cek task ID & acceptance criteria) dan **50 baris teratas** `PROGRESS.md`.
2. Baca bagian relevan dari `ARCHITECTURE.md` (hanya seksi yang menyentuh modul target).
3. Jika fitur baru belum ada di `PLAN.md`, minta `architect` menambahkan task ID (`T-xxx`), target file, dan acceptance criteria sebelum coding.
4. Ubah status task di `PLAN.md` menjadi `IN_PROGRESS`.

## Fase 2 — Implementasi & Verifikasi
1. `app-engineer` mengerjakan hanya file target di `app/` dan menjalankan test/lint terkait.
2. Untuk perubahan besar atau berisiko, delegasikan ke `reviewer` (read-only) untuk memeriksa bug, keamanan, dan kesesuaian dengan `ARCHITECTURE.md`.

## Fase 3 — Tutup Task & Handoff (End-of-Task)
1. Perbarui status task di `PLAN.md` menjadi `DONE` (atau `BLOCKED` bila tertahan).
2. Jika ada perubahan arsitektur, struktur modul, atau keputusan teknis baru, perbarui `ARCHITECTURE.md` (tambah ADR bila perlu).
3. Tambahkan entri baru di **paling atas** `PROGRESS.md` (di bawah garis `---`) berisi:
   - Tanggal, agent/sesi, dan Task ID.
   - Ringkasan perubahan (1–3 poin) & file terdampak.
   - Perintah verifikasi/test dan hasilnya (`PASS`/`FAIL`).
   - Catatan `Handoff / Next` untuk agent berikutnya.
