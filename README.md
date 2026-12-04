# SmartQueue - Interactive Patient Queue Management Board (Vue 3)

[![Vue.js](https://img.shields.io/badge/Vue.js-3.5%2B_(Composition_API)-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Web_Speech_API](https://img.shields.io/badge/Audio-Text--to--Speech_API-orange?style=for-the-badge)](#)

Aplikasi papan antrean klinik dan manajemen pasien interaktif berbasis **Vue 3 (Composition API `<script setup>`)** dan **Tailwind CSS**. Sistem ini mendemonstrasikan kapabilitas reaktivitas modern, filter data real-time, persistensi data lokal (`localStorage`), serta integrasi audio panggilan nomor antrean suara berbahasa Indonesia via **Web Speech Synthesis API**.

---

## 📌 Fitur Unggulan

1. **Vue 3 Composition API Standard:**
   - Dibangun menggunakan `<script setup>` modern dengan `ref()`, `reactive()`, `computed()`, dan `watch()`.
   - Menggunakan `computed properties` untuk statistik otomatis (Total Pasien, Menunggu, Sedang Konsultasi, Selesai) dan multi-filter (pencarian nama/tiket serta filter poliklinik).

2. **Integrasi Suara Panggilan Antrean (Web Speech Synthesis API):**
   - Saat petugas menekan tombol **"Panggil"**, sistem secara otomatis membacakan nomor antrean dan nama pasien dalam Bahasa Indonesia melalui audio browser:
     > *"Nomor antrean A-001. Atas nama Siti Rahmawati. Silakan menuju Ruang 1 (dr. Amanda)"*

3. **Kanban Multi-Stage Queue Board:**
   - **Menunggu:** Pasien tiba, antrean terurut berdasarkan waktu kedatangan dan label prioritas (Lansia/Reguler).
   - **Sedang Konsultasi:** Pasien aktif masuk ke ruangan dokter dengan indikator visual.
   - **Selesai:** Arsip riwayat pasien yang telah menyelesaikan pemeriksaan medis.

4. **Persistensi Data (`localStorage`):**
   - Seluruh perubahan data tersinkronisasi otomatis menggunakan watcher reaktif, sehingga data tidak hilang saat halaman di-refresh.

---

## ⚙️ Panduan Menjalankan Proyek

```bash
cd vue-smart-queue
npm install
npm run dev
```
Buka browser pada alamat: `http://localhost:5173`

---

## 👨‍💻 Pengembang
- **Nama:** Moch. Rafly Ramadhani A. ([@Rafly222](https://github.com/Rafly222))
- **Tech Focus:** Vue 3 Composition API, Frontend Architecture
