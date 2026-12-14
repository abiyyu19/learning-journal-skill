---
name: learning-journal
description: Maintain a structured, modular Markdown learning journal per session for any technical topic (coding, architecture, debugging, tooling, workflows, or system setup). Use when completing significant setup/implementation, solving non-trivial bugs, learning new concepts, or when the user asks to document a session.
---

# Learning Journal Maintenance (Per-Session Protocol)

Catat sesi pembelajaran, keputusan teknis, dan perubahan penting secara terstruktur dan modular—berlaku untuk topik apa pun (pemrograman, arsitektur aplikasi, database, AI/otomasi, jaringan, maupun sistem/server).

## 1. Lokasi Jurnal (Universal)

- Gunakan direktori `~/learning-journal/` secara default (atau folder `learning-journal/` di workspace aktif jika sudah ada).
- Jika direktori belum ada, tanyakan konfirmasi lokasi penyimpanan kepada user sebelum membuatnya.

## 2. Kriteria Sesi (Selective Journaling)

- **Wajib Dijurnalkan:**
  - Mempelajari konsep, pola desain, atau teknologi baru yang penting.
  - Membangun fitur, layanan, atau arsitektur baru.
  - Menyelesaikan masalah/bug yang kompleks dan menemukan akar penyebabnya (*root cause* & *lesson learned*).
  - Mengubah konfigurasi sistem, alur kerja (*workflow*), atau infrastruktur secara permanen.
  - Instruksi eksplisit dari user untuk mencatat sesi.
- **Abaikan / Tidak Dijurnalkan:**
  - Tanya jawab cepat/santai, perbaikan typo sepele, atau eksperimen sementara yang tidak meninggalkan pengetahuan/perubahan penting.
- **Area Abu-Abu:**
  - Tanyakan konfirmasi singkat kepada user sebelum membuat direktori sesi baru.

## 3. Struktur Direktori Sesi

1. Cek nomor sesi terakhir di `<journal_dir>/README.md`.
2. Buat direktori baru dengan format:
   `<journal_dir>/session-<XX>-<nama_topik>/`
   (contoh: `session-02-auth-jwt-flow` atau `session-03-docker-networking`)
3. Isi direktori sesi dengan:
   - `README.md`: Rangkuman tujuan sesi, hal-hal penting yang dipelajari/diputuskan, timeline singkat, dan daftar isi modul.
   - File `.md` modular: Pecah materi berdasarkan topik konsep agar mudah dibaca ulang (misal: `konsep-utama.md`, `root-cause-debugging.md`, `arsitektur-keputusan.md`).

## 4. Update Master Index

Selalu perbarui tabel indeks utama di `<journal_dir>/README.md` setiap kali sesi baru dibuat atau selesai dengan format baris:

```markdown
| **Sesi XX** | DD MMM YYYY | Topik Utama | [session-XX-nama-topik/](session-XX-nama-topik/README.md) |
```
