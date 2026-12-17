# ARCHITECTURE.md — System Architecture & Technical Decisions

> **Aturan Baca:** File ini adalah *Single Source of Truth* arsitektur sistem di `app/`. Baca sebelum merancang atau mengubah struktur inti aplikasi. Jaga tetap ringkas agar hemat token.

## 1. Ringkasan Proyek
- **Nama Proyek:** `[NAMA_PROYEK]`
- **Tujuan Singkat:** `[1-2 kalimat tujuan aplikasi terpadu]`
- **Status:** `TEMPLATE` | `INIT` | `ACTIVE` | `PRODUCTION`

## 2. Tech Stack & Lingkungan
- **Frontend:** `[mis. Next.js / React / Flutter / -]`
- **Backend / API:** `[mis. FastAPI / Express / Go / -]`
- **Database / Storage:** `[mis. PostgreSQL / SQLite / Firestore / -]`
- **Testing & Linting:** `[mis. pytest / vitest / eslint / -]`
- **Runtime & Package Manager:** `[mis. Python 3.12 (uv) / Node 22 (pnpm)]`

## 3. Struktur Modul (`app/`)
```text
app/
├── ... (isi struktur direktori utama saat inisiasi proyek)
```

## 4. Alur Data & Integrasi Utama
- `[Komponen A]` → `[Komponen B]` → `[Storage / Output]`
- **Batasan / Kontrak API:** `[Catat kontrak penting atau link ke docs/api.md]`

## 5. Architecture Decision Records (ADR)
Catat keputusan teknis penting agar agent di sesi berikutnya tidak mengubah keputusan tanpa alasan kuat.

| ID | Tanggal | Keputusan | Alasan Singkat | Status |
| :--- | :--- | :--- | :--- | :--- |
| ADR-001 | YYYY-MM-DD | `[Contoh: Pakai SQLite untuk dev lokal]` | `[Ringan, zero-setup]` | `Accepted` |
