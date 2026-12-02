# AI Agent Skills untuk 5 Bidang Magang

Repository ini berisi rancangan lima AI Agent berbasis *skills* (instruksi kerja terstruktur) untuk membantu pekerjaan repetitif selama magang. Setiap skill menjelaskan peran, input, alur kerja, output, batas kewenangan, dan kondisi eskalasi kepada manusia.

## Daftar agent

1. **Administrasi Pemerintahan** — membantu surat-menyurat, disposisi, arsip, notulen, dan rekap layanan.
2. **Registrasi & Anamnesis Klinik** — membantu pendaftaran, pemeriksaan kelengkapan data, dan pencatatan keluhan awal.
3. **Digital Marketing Agency** — membantu kalender konten, brief, caption, laporan performa, dan rekap kampanye.
4. **HRD Perusahaan Sawit** — membantu administrasi kepegawaian, absensi, cuti, onboarding, dan rekap data.
5. **Kredit Perbankan** — membantu pemeriksaan kelengkapan berkas, ringkasan dokumen, dan pemantauan proses kredit.

## Cara menggunakan

- Pilih folder skill sesuai tempat magang.
- Baca `SKILL.md` dan sesuaikan nama jabatan, SOP, format dokumen, serta aplikasi yang digunakan.
- Berikan data contoh yang sudah dianonimkan untuk pengujian.
- Jalankan agent pada platform AI yang mendukung instruksi sistem/skills atau adaptasikan isi `SKILL.md` menjadi system prompt.
- Uji dengan kasus normal, data tidak lengkap, data bertentangan, dan kasus yang harus dieskalasikan.

## Prinsip penting

Agent dalam repository ini adalah **asisten kerja**, bukan pengambil keputusan final. AI tidak boleh menandatangani surat, menetapkan kebijakan, mendiagnosis pasien, menentukan kelayakan kredit, memutuskan perekrutan/pemecatan, atau mengubah data resmi tanpa otorisasi manusia.

- Gunakan data minimum yang diperlukan.
- Jangan masukkan NIK, nomor rekening, data kesehatan, atau dokumen rahasia ke layanan AI publik tanpa izin dan pengamanan organisasi.
- Terapkan kontrol akses, pencatatan aktivitas, retensi data, dan persetujuan sesuai kebijakan instansi/perusahaan.
- Semua hasil AI harus diperiksa petugas yang berwenang sebelum digunakan atau dikirim.
- Contoh dan template di sini bersifat umum; sesuaikan dengan SOP, hukum, dan regulasi yang berlaku.

## Struktur

```text
.
├── README.md
├── docs/
│   ├── pemetaan-jobdesk.md
│   ├── arsitektur-dan-penerapan.md
│   └── evaluasi-agent.md
└── skills/
    ├── administrasi-pemerintahan/SKILL.md
    ├── klinik-registrasi-anamnesis/SKILL.md
    ├── digital-marketing/SKILL.md
    ├── hrd-perusahaan-sawit/SKILL.md
    └── analis-administrasi-kredit/SKILL.md
```
