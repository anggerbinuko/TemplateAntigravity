# Project Workspace & Antigravity Setup Guide

Panduan praktis inisiasi proyek baru, langkah operasional harian tim subagent di Google Antigravity, aktivasi jalur publikasi ilmiah, dan sinkronisasi lintas device via Git.

## 1. Struktur Folder
* `.agent/agents/` — Definisi permanen subagent (`architect`, `app-engineer`, `docs-data-ops`, serta `academic-writer` saat aktif)
* `app/` — Kode aplikasi, test, dan operasional
* `docs/` — Dokumentasi dan referensi teknis
* `data/` — Dataset dan log/metrik pengujian
* `publications/` — Draf naskah jurnal & aset publikasi (dibuat saat mode publikasi aktif)
* `AGENTS.md` — Aturan multi-agent & efisiensi kuota
* `README.md` — Panduan workspace & daftar prompt operasional

---

## 2. Langkah Inisiasi Proyek Baru

1. **Siapkan Folder & File Template:** Salin struktur folder (`app/`, `docs/`, `data/`, `.agent/agents/`), `AGENTS.md`, dan `README.md` ke proyek baru.
2. **Verifikasi Subagent:** Buka proyek di Antigravity lalu ketik `/agents` untuk memastikan `architect`, `app-engineer`, dan `docs-data-ops` terbaca. *(Jika file `agent.md` belum ada, jalankan prompt inisiasi di bawah ini satu kali saja)*:
   > "Baca AGENTS.md. Buat file subagent permanen di .agent/agents/<nama-agent>/agent.md khusus untuk architect, app-engineer, dan docs-data-ops. Tulis tiap file ringkas (maksimal 25 baris) sesuai batas folder masing-masing."
3. **Mulai Kerja Tim Awal:** Jalankan prompt pembuka berikut untuk menyusun arsitektur awal dan pembagian tugas:
   > "Baca AGENTS.md. Tugaskan architect untuk menyusun rencana arsitektur singkat di docs/architecture.md dan membagi tugas awal ke app-engineer untuk menyiapkan kerangka dasar di app/ serta docs-data-ops untuk menyiapkan struktur awal di data/. Jaga output tetap ringkas."

---

## 3. Langkah Operasional Harian (Hemat Kuota)

Gunakan alur dan prompt berikut sesuai kebutuhan pekerjaan harian:

1. **Perencanaan & Pengembangan Fitur (`architect` → `app-engineer`):**
   * *Teknis:* Gunakan model reasoning tinggi hanya saat merancang arsitektur atau debugging sulit; minta `architect` memecah fitur lalu `app-engineer` langsung mengimplementasikan dan mengetesnya di `app/`.
   * *Prompt:*
     > "Baca AGENTS.md dan docs/architecture.md. Tugaskan architect merancang langkah teknis singkat untuk fitur [NAMA_FITUR], lalu arahkan app-engineer mengimplementasikan dan menjalankan pengujiannya di app/. Jaga output tetap ringkas."

2. **Perbaikan Bug & Pengujian (`app-engineer`):**
   * *Teknis:* Sebutkan file spesifik agar agen tidak memindai seluruh folder `app/`. Simpan log/metrik pengujian ke `data/` bila diperlukan untuk evaluasi.
   * *Prompt:*
     > "Baca AGENTS.md. Tugaskan app-engineer memperbaiki bug pada [NAMA_FILE_DI_APP], jalankan pengujian terkait, dan simpan ringkasan metrik/hasil pengujiannya ke data/[NAMA_FILE_LOG]. Jangan memindai folder di luar konteks."

3. **Pengelolaan Data & Sinkronisasi Dokumentasi (`docs-data-ops`):**
   * *Teknis:* Gunakan model ringan/hemat kuota untuk validasi dataset di `data/` dan pembaruan dokumentasi di `docs/`.
   * *Prompt:*
     > "Baca AGENTS.md. Tugaskan docs-data-ops memvalidasi file data/[NAMA_FILE_DATA] dan memperbarui dokumentasi teknis di docs/[NAMA_FILE_DOCS] agar selaras dengan implementasi terbaru di app/."

---

## 4. Aktivasi Mode Publikasi Ilmiah (`academic-writer`)

Jalankan langkah ini **hanya** ketika sistem di `app/` sudah berjalan dan data/metrik pengujian empiris di `data/` sudah siap dikaji menjadi karya ilmiah standar jurnal bereputasi (Scopus):

* *Teknis:* Mengaktifkan `academic-writer` secara permanen, mengumpulkan bukti teknis nyata dari tim inti, dan menyusun naskah di folder `publications/`.
* *Prompt:*
  > "Baca AGENTS.md bagian academic-writer. Buat subagent permanen di .agent/agents/academic-writer/agent.md, kumpulkan spesifikasi teknis dan hasil pengujian nyata dari architect, app-engineer, dan data/, lalu susun draf naskah ilmiah standar jurnal Scopus di publications/."

---

## 5. Pindah Device Lewat Git

1. Pastikan folder `.agent/`, `AGENTS.md`, dan `README.md` **tidak** dimasukkan ke `.gitignore`.
2. Commit dan push dari device asal:
   ```bash
   git add .agent/ app/ docs/ data/ AGENTS.md README.md
   git commit -m "Update project workspace and multi-agent configuration"
   git push