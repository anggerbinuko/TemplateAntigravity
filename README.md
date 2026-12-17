# Antigravity Multi-Agent Project Template

Template workspace terstruktur untuk membangun aplikasi terpadu di Google Antigravity dengan **pembagian tugas subagent yang hemat kuota token** serta **dokumentasi inisiasi, perencanaan, arsitektur, dan progress yang persisten** lintas sesi dan lintas AI agent.

---

## 1. Struktur Folder & Dokumen Inti

| Path | Fungsi |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | Aturan kerja tim agent, batas direktori, & protokol hemat token (otomatis aktif). |
| [ARCHITECTURE.md](ARCHITECTURE.md) | *Single Source of Truth* tech stack, struktur modul `app/`, alur data, & ADR. |
| [PLAN.md](PLAN.md) | Charter inisiasi proyek, roadmap milestone, daftar task (`T-xxx`), & *Definition of Done*. |
| [PROGRESS.md](PROGRESS.md) | Log perubahan & catatan *handoff* antar-agent (**entri terbaru selalu di paling atas**). |
| [app/](app/) | Kode sumber, pengujian, dan konfigurasi operasional aplikasi. |
| [docs/](docs/) | Dokumentasi teknis detail (API spec, runbook, panduan deployment). |
| [data/](data/) | Dataset, skema/sample data, dan log/metrik hasil pengujian. |
| [.agent/agents/](.agent/agents/) | Definisi permanen subagent (`architect`, `app-engineer`, `reviewer`, `docs-data-ops`). |
| [.agent/skills/](.agent/skills/) | SOP *on-demand* (`project-init`, `feature-handoff`) agar hemat context window. |

---

## 2. Daftar Subagent & Pembagian Peran

| Subagent | Peran | Akses & Fokus |
| :--- | :--- | :--- |
| `architect` | Perancang arsitektur & koordinator task | Mengisi `ARCHITECTURE.md` & `PLAN.md`, memecah task ber-ID, delegasi *single-hop*. |
| `app-engineer` | Developer, QA, & Ops | Menulis kode & test di `app/`, menjalankan verifikasi, simpan metrik ke `data/`. |
| `reviewer` | Code & Quality Reviewer (*read-only*) | Mengaudit file terdampak terhadap bug, keamanan, dan kesesuaian `ARCHITECTURE.md` & `PLAN.md`. |
| `docs-data-ops` | Data, Dokumentasi, & Handoff | Mengelola `data/` & `docs/`, serta menyinkronkan status `PLAN.md` & `PROGRESS.md`. |

> **Catatan:** Untuk proyek besar yang nantinya punya banyak modul di `app/` (misalnya `app/frontend/` dan `app/backend/`), kamu bisa menambahkan `AGENTS.md` lokal di masing-masing subfolder agar aturan spesifik framework hanya dimuat saat agent bekerja di subfolder tersebut.

---

## 3. Cara Menggunakan Template untuk Proyek Baru

### Langkah 1 — Siapkan Repository Baru
Salin template ini (atau gunakan fitur *Use this template* di GitHub) ke folder proyek barumu, lalu buka di Antigravity.

### Langkah 2 — Verifikasi Subagent
Ketik `/agents` di Antigravity untuk memastikan `architect`, `app-engineer`, `reviewer`, dan `docs-data-ops` sudah terdeteksi.

### Langkah 3 — Jalankan Inisiasi Proyek (`project-init`)
Saat mulai proyek baru, jalankan prompt pembuka seperti ini agar skill `project-init` aktif:
> **"Inisiasi proyek baru menggunakan skill `project-init`. Proyek ini adalah [JELASKAN_NAMA_DAN_TUJUAN_APLIKASI] menggunakan stack [TECH_STACK_JIKA_SUDAH_ADA]. Susun `ARCHITECTURE.md`, pecah roadmap awal di `PLAN.md`, siapkan kerangka `app/`, dan catat baseline di `PROGRESS.md`."**

---

## 4. Alur Kerja Harian & Handoff Antar-Agent (Hemat Token)

Karena proyek ini dirancang untuk dikerjakan bergantian oleh banyak AI agent/sesi:
1. **Mulai Fitur / Task Baru:**
   > **"Ikuti `feature-handoff`. Kerjakan task `[T-xxx]` dari `PLAN.md` (atau minta `architect` memecah fitur `[NAMA_FITUR]` dulu ke `PLAN.md`), lalu tugaskan `app-engineer` implementasi dan verifikasi di `app/`."**
2. **Review Sebelum Selesai (Fitur Besar / Kritis):**
   > **"Tugaskan `reviewer` mengaudit perubahan pada `[FILE_TARGET]` terhadap `ARCHITECTURE.md` dan `PLAN.md` sebelum task ditutup."**
3. **Perbaikan Bug Terarah:**
   > **"Tugaskan `app-engineer` memperbaiki bug pada `app/[FILE_TARGET]`, jalankan test terkait, lalu perbarui `PLAN.md` dan `PROGRESS.md`."**
4. **Sinkronisasi Dokumentasi & Data:**
   > **"Tugaskan `docs-data-ops` memvalidasi `data/[FILE_DATA]` dan menyelaraskan `docs/[FILE_DOCS]` dengan kondisi terbaru `app/`."**

### Prinsip Hemat Kuota Token di Template Ini
- **`PROGRESS.md` memakai urutan terbaru di atas (*reverse chronological*):** Agent sesi baru cukup membaca 50 baris teratas, bukan seluruh file.
- **SOP berat ditaruh di `.agent/skills/`:** Isi skill baru dimuat saat dibutuhkan (*progressive disclosure*), tidak membebani prompt awal di setiap turn.
- **Target file eksplisit:** Selalu sebutkan Task ID (`T-xxx`) atau path file spesifik agar agent tidak memindai seluruh folder secara rekursif.
- **Gunakan model sesuai kompleksitas:** Gunakan model *reasoning* tinggi untuk `architect` / debugging sulit, dan model lebih ringan/cepat untuk `docs-data-ops` atau task rutin.

---

## 5. Aktivasi Mode Publikasi Ilmiah (Opsional)

Jalankan **hanya** ketika aplikasi di `app/` sudah berjalan dan metrik empiris di `data/` sudah siap ditulis menjadi karya ilmiah:
> **"Baca `AGENTS.md` bagian `academic-writer`. Buat subagent permanen di `.agent/agents/academic-writer/agent.md`, kumpulkan spesifikasi dari `ARCHITECTURE.md` serta hasil pengujian nyata di `data/`, lalu susun draf naskah ilmiah di `publications/`."**

---

## 6. Sinkronisasi Lintas Device via Git

Pastikan `.agent/`, `AGENTS.md`, `ARCHITECTURE.md`, `PLAN.md`, `PROGRESS.md`, dan `README.md` selalu ikut di-commit:
```bash
git add .agent/ AGENTS.md ARCHITECTURE.md PLAN.md PROGRESS.md README.md .gitignore app/ docs/ data/
git commit -m "Update workspace, docs, and multi-agent configuration"
git push
```
