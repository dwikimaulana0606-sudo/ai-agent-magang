# Arsitektur dan Penerapan

## Alur umum

1. **Input:** petugas memberikan instruksi, formulir, atau data yang telah diizinkan.
2. **Pemeriksaan:** agent memeriksa format, kelengkapan, konsistensi, dan kebutuhan klarifikasi.
3. **Pemrosesan:** agent menjalankan skill spesifik bidang untuk membuat draf, ringkasan, klasifikasi, atau rekap.
4. **Validasi:** agent menandai bagian yang tidak pasti dan menyertakan sumber data yang digunakan.
5. **Human approval:** petugas memeriksa dan menyetujui sebelum hasil dipakai.
6. **Pencatatan:** hasil final disimpan pada sistem resmi sesuai SOP, bukan hanya di percakapan AI.

## Komponen yang disarankan

- Antarmuka: chat internal atau formulir sederhana.
- Model AI: model bahasa yang disetujui organisasi.
- Knowledge base: SOP, template, daftar persyaratan, dan pedoman yang telah disahkan.
- Integrasi: hanya sistem yang diizinkan, memakai hak akses minimum.
- Audit: log permintaan, versi output, pemberi persetujuan, dan waktu persetujuan.

## Tahapan implementasi

**Tahap 1 — Pemetaan proses:** wawancarai pembimbing lapangan, pilih 2–3 tugas repetitif dengan volume tinggi dan risiko rendah.

**Tahap 2 — Siapkan data:** gunakan template dan contoh anonim; hapus identitas serta informasi rahasia.

**Tahap 3 — Konfigurasi skill:** masukkan SOP, format output, batas kewenangan, dan jalur eskalasi.

**Tahap 4 — Uji coba:** uji data normal, tidak lengkap, salah format, bertentangan, dan permintaan di luar kewenangan.

**Tahap 5 — Evaluasi:** ukur akurasi, waktu pengerjaan, tingkat koreksi, dan kepuasan petugas.

**Tahap 6 — Operasional terbatas:** jalankan sebagai pendamping petugas dengan persetujuan manusia dan evaluasi berkala.

## Risiko dan mitigasi

| Risiko | Mitigasi |
|---|---|
| AI mengarang atau salah mengekstrak data | Wajib menandai ketidakpastian dan memeriksa sumber asli |
| Kebocoran data pribadi | Minimalkan data, anonimisasi, kontrol akses, dan gunakan layanan yang disetujui |
| Output bias/tidak adil | Audit hasil; jangan jadikan AI penentu keputusan berdampak tinggi |
| Salah kirim dokumen | Persetujuan manusia sebelum pengiriman |
| SOP berubah | Pemilik proses memperbarui knowledge base dan versi skill |
