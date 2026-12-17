# PLAN.md — Project Initiation & Task Roadmap

> **Aturan Multi-Agent:**
> - Baca file ini sebelum memulai pekerjaan untuk mengetahui prioritas dan status task.
> - Gunakan ID task (`T-001`, dst.) saat berkoordinasi antar-agent dan saat mencatat di `PROGRESS.md`.
> - Status valid: `TODO` | `IN_PROGRESS` | `REVIEW` | `DONE` | `BLOCKED`.

## 1. Inisiasi Proyek (Project Charter)
- **Visi / Goal Utama:** `[Jelaskan hasil akhir yang ingin dicapai]`
- **Target Pengguna:** `[Siapa pengguna aplikasi ini]`
- **Scope (Termasuk):**
  - `[Fitur / modul inti 1]`
  - `[Fitur / modul inti 2]`
- **Non-Scope (Di Luar Cakupan Awal):**
  - `[Hal yang sengaja ditunda]`

## 2. Daftar Milestone & Task

### Milestone 1 — Foundation & Setup
| ID | Task | Owner | Status | Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- |
| T-001 | Inisiasi arsitektur & struktur awal `app/` | `architect` | `TODO` | `ARCHITECTURE.md` terisi & kerangka `app/` siap |
| T-002 | Setup environment, linter, & test runner | `app-engineer` | `TODO` | Test runner berjalan tanpa error |
| T-003 | Setup skema/sample awal `data/` & `docs/` | `docs-data-ops` | `TODO` | Struktur `data/` & indeks `docs/` sinkron |

### Milestone 2 — Core Features
| ID | Task | Owner | Status | Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- |
| T-004 | `[Nama fitur utama]` | `app-engineer` | `TODO` | `[Kriteria lulus + test]` |

## 3. Definition of Done (DoD)
Sebuah task dinyatakan `DONE` hanya jika:
1. Implementasi sesuai `ARCHITECTURE.md` dan acceptance criteria.
2. Pengujian/verifikasi terkait lulus (`PASS`) dan hasilnya dicatat.
3. `PLAN.md` dan `PROGRESS.md` sudah diperbarui.
4. Jika ada perubahan kontrak/arsitektur/data, `ARCHITECTURE.md` atau `docs/` ikut disinkronkan.
