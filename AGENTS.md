# AGENTS.md — Multi-Agent & Subagent Protocol

Aturan kerja, batas folder, efisiensi kuota token, dan protokol dokumentasi lintas-sesi agar proyek konsisten dikerjakan oleh banyak agent AI dan terbawa antar-device via Git.

## 1. Peta Direktori & Dokumen Inti
* `ARCHITECTURE.md` (root) — *Single Source of Truth* arsitektur, tech stack, struktur `app/`, dan ADR.
* `PLAN.md` (root) — Charter inisiasi, roadmap milestone, daftar task ber-ID (`T-xxx`), dan *Definition of Done*.
* `PROGRESS.md` (root) — Log perubahan & catatan *handoff* antar-agent (**entri terbaru selalu di paling atas**).
* `app/` — Kode sumber, pengujian, dan operasional sistem/aplikasi.
* `docs/` — Dokumentasi teknis detail (API, runbook, spesifikasi) yang melengkapi `ARCHITECTURE.md`.
* `data/` — Dataset, skema/aset data, serta log atau hasil metrik pengujian.
* `publications/` — Naskah publikasi ilmiah, tabel eksperimen, dan grafik (hanya saat mode publikasi aktif).
* `.agent/agents/` & `.agent/skills/` — Definisi subagent permanen dan SOP *on-demand* yang ter-track di Git.

## 2. Protokol Efisiensi Token & Handoff Lintas-Agent
1. **Start-of-Task:** Sebelum menyentuh kode, baca `PLAN.md`, **50 baris teratas** `PROGRESS.md`, dan bagian relevan di `ARCHITECTURE.md`.
2. **End-of-Task (Wajib):** Setelah perubahan selesai & terverifikasi, perbarui status task di `PLAN.md`, tambah entri ringkas di **paling atas** `PROGRESS.md`, dan sinkronkan `ARCHITECTURE.md`/`docs/` bila ada perubahan struktur/kontrak.
3. **Hindari Pemindaian Luas:** Jangan membaca seluruh isi `app/`, `data/`, atau `docs/` secara rekursif; baca hanya file target.
4. **Delegasi Langsung (*Single-Hop*):** Koordinator menugaskan langsung subagent pelaksana dengan kontrak jelas (target file, *acceptance criteria*, perintah test).
5. **Output Ringkas:** Prioritaskan hasil kerja, keputusan teknis, dan laporan singkat tanpa basa-basi.

## 3. Daftar Peran Subagent

### Tim Inti (Pengembangan & Operasional)
* **`architect` (`.agent/agents/architect/agent.md`)** — Menjaga `ARCHITECTURE.md` & `PLAN.md`, memecah kebutuhan menjadi task terukur, mendelegasikan ke tim, dan membuat subagent baru di `.agent/agents/` bila diminta (cek duplikasi dulu).
* **`app-engineer` (`.agent/agents/app-engineer/agent.md`)** — Mengembangkan kode, menjalankan pengujian/lint, memperbaiki bug, dan menyiapkan operasional di `app/`; simpan log/metrik ke `data/` bila perlu.
* **`reviewer` (`.agent/agents/reviewer/agent.md`)** — Reviewer *read-only* untuk memeriksa kualitas kode, potensi bug, keamanan, dan kesesuaian terhadap `ARCHITECTURE.md` & `PLAN.md` sebelum task ditutup.
* **`docs-data-ops` (`.agent/agents/docs-data-ops/agent.md`)** — Mengelola struktur/validasi `data/`, menjaga dokumentasi di `docs/`, serta merapikan pembaruan `PLAN.md` & `PROGRESS.md`.

### Skills On-Demand (`.agent/skills/`)
* **`project-init`** — SOP inisiasi proyek baru (pengisian `ARCHITECTURE.md`, `PLAN.md`, scaffolding `app/`, baseline `PROGRESS.md`).
* **`feature-handoff`** — SOP perencanaan fitur dan serah terima antar-agent.

### Spesialis On-Demand (Hanya Saat Mode Publikasi Diaktifkan)
* **`academic-writer` (`.agent/agents/academic-writer/agent.md`)** — Status default **pasif**; jangan dipanggil saat pengembangan harian. Saat diaktifkan, kumpulkan spesifikasi arsitektur dan hasil pengujian nyata dari `ARCHITECTURE.md`, `app/`, dan `data/` tanpa mengarang angka atau sitasi; tandai data yang belum ada sebagai `[DATA PENGUJIAN DIPERLUKAN]`, lalu susun naskah di `publications/`.
