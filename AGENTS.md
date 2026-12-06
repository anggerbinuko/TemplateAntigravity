# AGENTS.md — Multi-Agent & Subagent Protocol

Aturan kerja, batas folder, efisiensi kuota, dan peran subagent di proyek ini agar konsisten lintas sesi dan terbawa antar-device via Git.

## 1. Batas Direktori Proyek
* `app/` — Kode sumber, pengujian, dan operasional sistem/aplikasi.
* `docs/` — Dokumentasi teknis, spesifikasi sistem, dan catatan referensi.
* `data/` — Dataset, skema/aset data, serta log atau hasil metrik pengujian.
* `publications/` — Naskah publikasi ilmiah, tabel eksperimen, dan grafik (hanya saat mode publikasi aktif).
* `.agent/agents/` — Definisi permanen custom subagents (`<nama-agent>/agent.md`) yang ter-track di Git.

## 2. Aturan Efisiensi Kuota & Koordinasi
1. **Hindari Pemindaian Luas:** Jangan membaca seluruh isi folder `data/` atau `docs/` secara rekursif; ambil hanya file spesifik yang relevan.
2. **Delegasi Langsung (Single-Hop):** Koordinator menugaskan langsung subagent pelaksana tanpa rantai delegasi berlapis.
3. **Output Ringkas:** Prioritaskan hasil kerja, keputusan teknis, dan laporan singkat tanpa basa-basi.
4. **Isolasi Peran:** Setiap subagent bekerja sesuai batas folder dan tanggung jawabnya.

## 3. Daftar Peran Subagent

### Tim Inti (Pengembangan & Operasional)
* **`architect` (`.agent/agents/architect/agent.md`)** — Memecah kebutuhan menjadi tugas terukur, menjaga arsitektur di `app/`, dan membuat/memperbarui file subagent baru di `.agent/agents/<nama-agent>/agent.md` jika diminta pengguna (cek dulu isi `.agent/agents/` agar tidak duplikat).
* **`app-engineer` (`.agent/agents/app-engineer/agent.md`)** — Mengembangkan kode, menjalankan pengujian, memperbaiki bug, dan menyiapkan operasional di `app/`; simpan log/metrik pengujian ke `data/` bila perlu.
* **`docs-data-ops` (`.agent/agents/docs-data-ops/agent.md`)** — Mengelola struktur `data/`, validasi/pembersihan data, serta menjaga dokumentasi dan referensi di `docs/` agar selaras dengan kondisi `app/`.

### Spesialis On-Demand (Hanya Saat Mode Publikasi Diaktifkan)
* **`academic-writer` (`.agent/agents/academic-writer/agent.md`)** — Status default **pasif**; jangan dipanggil saat pengembangan harian. Saat diaktifkan, ambil spesifikasi arsitektur, detail teknis, dan hasil pengujian/benchmark nyata dari `architect`, `app-engineer`, dan `docs-data-ops`/`data/`. Dilarang mengarang angka eksperimen atau sitasi palsu; tandai data yang belum ada sebagai `[DATA PENGUJIAN DIPERLUKAN]`. Susun naskah di `publications/` mengikuti format standar jurnal bereputasi (IMRaD / IEEE / Elsevier / Springer) dalam bahasa Inggris akademik.