# Audit-PDF — antrean pemeliharaan sementara

Tujuan: kecukupan pengetahuan operasional dalam cakupan README, bukan kesempurnaan reproduksi PDF. AGENTS dan kb/FORMAT mengatur metode dan integritas. Antrean ini bukan roadmap kedua atau gerbang penggunaan materi yang sudah memadai.

## Kontrak eksekusi
- Mulai dari unit terbuka pertama dan sumber kanonis HEAD; gunakan hasil terdahulu tanpa mengulang audit. Kerjakan B → C → D → E, lanjut otomatis ke unit berikutnya dan pekerjaan roadmap aktif setelah antrean material selesai. Tidak perlu permintaan baru per batch. Jangan mengakses repo perkara/4135 atau memperluas lingkup ke RBg.
- Uji hanya kekurangan yang dapat mengubah penerapan hukum, kesimpulan, kutipan yang diperlukan atau keterlacakan material. Gunakan sumber mandiri yang kredibel untuk lampiran reproduksi; klasifikasi semua selisih OCR, kolasi faksimile penuh dan pencarian naskah autentik tambahan bukan syarat penutupan bila norma operasional mencukupi. Catat perbedaan relevan dan batas kepastian di sumber kanonis; jangan mengklaim pemeriksaan yang tidak dilakukan.
- Perbaiki sumber dan sintesis yang benar-benar terdampak. Uji retrieval lokal dengan skenario representatif untuk unsur, pengecualian dan hubungan norma material; gunakan tes yang sudah ada, tambahkan hanya jika ada celah. Tidak perlu laporan audit terpisah atau pembaruan metadata massal.
- Tutup unit apabila norma material memadai, batas kepastian jelas, sintesis konsisten dan uji lokal mendukung penggunaan. Commit ke main, verifikasi readback dan hapus unit selesai dari antrean. Gabungkan perubahan terkait bila alat mendukung. Lanjutkan pekerjaan substantif dalam sesi yang sama; jangan berhenti untuk membuat laporan antara. Jika kapasitas habis, simpan hasil sah dan satu catatan singkat tentang pekerjaan berikutnya. Pending.md hanya untuk tindakan manusia yang memang diperlukan. Hapus file audit saat antrean material kosong.
- Baseline historis opsional: 5629879b8540130d1c72cb1dae07a82fbe34ad13; bukan kewajiban diff ulang. Pertahankan perubahan setelah baseline.

## Antrean

### Batch B — KHI dan perceraian

Audit sumber pokok telah terintegrasi: [KHI](kb/sources/khi/khi-buku-i.md), [Inpres](kb/sources/inpres/inpres-1-1991.md), [PP](kb/sources/pp/pp-9-1975.md), [UU Perkawinan](kb/sources/uu/uu-1-1974.md). Riwayat visual, identitas arsip, varian edisi, pembanding USU dan kontrol lampiran tersedia di sumber KHI. Commit integrasi tambahan 696a838 dan a8c7801. Jangan mengulang audit PDF tersebut atau mengejar redaksi autentik nonmaterial.

Sisa penutupan: periksa konsistensi sintesis alasan cerai (varian huruf 116), pemanggilan (138/139, 141(3), forum dan tenggang), nafkah (nusyuz dan hak anak, saat ikrar), hadhanah (batas usia dan kepentingan anak), dan konsolidasi perceraian (pembatalan, status putus). Koreksi hanya temuan material atau rujukan salah; gunakan PP/UU PA/UU Perkawinan sebagai kontrol sesuai kedudukan. Uji retrieval representatif dari INDEX melalui topik ke norma lokal; catat hasil ringkas di topik konsolidasi, perbarui INDEX bila diperlukan. Jika lulus, hapus bagian B dan lanjut C. Selisih reproduksi lampiran yang belum diklasifikasi satu per satu bukan pekerjaan tersisa kecuali ditemukan dampak material konkret.

### Batch C — Persidangan elektronik

SEMA 1/2023: bandingkan semua angka 1–13 dan penutup. PERMA: cek versi asli vs perubahan, khususnya definisi, Pasal 15–18,20–22,26,28A–G. SK 363: cek diktum dan locator lampiran, khususnya panggilan, pemberitahuan, verzet/banding dan persidangan elektronik.

| PDF | Markdown pasangan |
|---|---|
| [sema-1-2023.pdf — Drive](https://drive.google.com/file/d/17nFRKp_Y6QQb-_vpc-a0_2uC6L_A0f9h/view) | [kb/sources/sema/sema-1-2023.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/sema/sema-1-2023.md) |
| [perma-1-2019.pdf — Drive](https://drive.google.com/file/d/1wjZEENza7VsWPCroUOvC8m4nUwgnNSLf/view) | [kb/sources/perma/perma-1-2019.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/perma/perma-1-2019.md) |
| [perma-7-2022.pdf — Drive](https://drive.google.com/file/d/1kb7uM31F4Ueewh-ysXoNzpdazwFwaP_U/view) | [kb/sources/perma/perma-7-2022.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/perma/perma-7-2022.md) |
| [sk-kma-363-2022.pdf — Drive](https://drive.google.com/file/d/1HoHXdoZvDnssgvB3FzDHSoDk1Q8kvgUa/view) | [kb/sources/sk-kma/sk-kma-363-2022.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/sk-kma/sk-kma-363-2022.md) |

### Batch D — UU Peradilan Agama

Periksa naskah asli dan kedua UU perubahan secara terpisah; bedakan ketentuan yang diganti, ditambah dan tetap. Prioritas 54–55,60A–62,65–76,81–89.

| PDF | Markdown pasangan |
|---|---|
| [uu-7-1989.pdf — Drive](https://drive.google.com/file/d/1fuP2J9urgccHxBSDa2XGn17Y7-Dq4Xqa/view) | [kb/sources/uu/uu-7-1989.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-7-1989.md) |
| [uu-3-2006.pdf — Drive](https://drive.google.com/file/d/1r7KOIiOB1SJQxsJyeZFoowZgxgZFHyQx/view) | [kb/sources/uu/uu-3-2006.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-3-2006.md) |
| [uu-50-2009.pdf — Drive](https://drive.google.com/file/d/1KLq24kzYSSrSc9wE8NcqAGLcDrhE030c/view) | [kb/sources/uu/uu-50-2009.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-50-2009.md) |

### Batch E — Kewenangan dan hierarki norma

Periksa khususnya Pasal 7–8 UU 12/2011 dan Pasal 79 beserta penjelasan UU MA. Jangan konsolidasikan perubahan yang tidak terdapat pada PDF tanpa label dan sumber.

| PDF | Markdown pasangan |
|---|---|
| [uu-12-2011.pdf — Drive](https://drive.google.com/file/d/1r77s6TCxzkSS3MSYcHLMihxak7lxK2uv/view) | [kb/sources/uu/uu-12-2011.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-12-2011.md) |
| [uu-14-1985.pdf — Drive](https://drive.google.com/file/d/1JDBVmsIMYtnqkCigDJmFZDAzkxyq6CsI/view) | [kb/sources/uu/uu-14-1985.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-14-1985.md) |


## Inventaris arsip tambahan — bukan gerbang penutupan B–E

Inventaris Drive 31 Desember 2026 menemukan 18 nama file dari Pending lama (pencocokan nama tanpa membedakan kapitalisasi). Keluarkan dari antrean manusia, bukan klaim identitas/hash atau audit selesai. AI harus memeriksa biner, nama sesuai identitas fisik (khusus sema-1-2022.pdf: mungkin kompilasi), provenance, ukuran, hash dan locator, lalu tautkan ke Markdown kanonis. Jangan meminta unduhan ulang tanpa kendala aktual. Kerjakan hanya ketika diperlukan untuk cakupan roadmap aktif atau pemeliharaan material; inventaris ini bukan kewajiban audit menyeluruh sebelum menutup batch B–E.

- `sema-7-2012.pdf` — SEMA Nomor 7 Tahun 2012 — Rumusan hukum hasil rapat pleno kamar
- `buku-ii-pa-2013.pdf` — Buku II PA edisi revisi 2013 — Pedoman Pelaksanaan Tugas dan Administrasi Peradilan Agama
- `sk-kma-159-2026.pdf` — SK KMA 159/KMA/SK.HK2/VIII/2026 — Pemberlakuan Buku II (gabungan keputusan dan lampiran)
- `uu-20-1947.pdf` — UU Nomor 20 Tahun 1947 — Peraturan Peradilan Ulangan di Jawa dan Madura
- `rv.pdf` — Rv — Reglement op de Rechtsvordering, S. 1847-52 jo. 1849-63 (terjemahan Indonesia; edisi Kepaniteraan MA)
- `pp-5-2019.pdf` — PP Nomor 5 Tahun 2019 — PNBP MA
- `perma-3-2012.pdf` — PERMA Nomor 3 Tahun 2012 — Biaya proses penyelesaian perkara
- `perma-1-2014.pdf` — PERMA Nomor 1 Tahun 2014 — Layanan hukum masyarakat tidak mampu
- `uu-10-2020.pdf` — UU Nomor 10 Tahun 2020 — Bea Meterai
- `uu-48-2009.pdf` — UU Nomor 48 Tahun 2009 — Kekuasaan Kehakiman
- `kuhperdata.pdf` — KUHPerdata (Burgerlijk Wetboek voor Indonesie), khusus Buku IV Pembuktian dan Kedaluwarsa
- `uu-1-2024.pdf` — UU 1/2024 — Perubahan kedua UU ITE
- `20-puu-xiv-2016.pdf` — MK 20/PUU-XIV/2016
- `sema-1-2022.pdf` — SEMA 1/2022 — Rumusan kamar
- `uu-5-2004.pdf` — UU 5/2004 — Perubahan UU MA
- `uu-3-2009.pdf` — UU 3/2009 — Perubahan kedua UU MA
- `perma-6-2022.pdf` — PERMA 6/2022

Kompilasi resmi edisi 12 (2026) dipilih sebagai satu kandidat arsip bersama SEMA yang belum tersedia; periksa cakupan dan locator masing-masing sebelum menghubungkan sumber Markdown. Pertahankan identitas SEMA dan relasi perubahan, jangan mengganti origin historis atau mengklaim transkripsi lengkap. Periksa kembali kebutuhan PDF terpisah hanya jika kekurangan material terbukti.

### Arsip tambahan diterima — penutupan Pending

Delapan PDF terakhir ditemukan di Drive pada 31 Desember 2026 berdasarkan nama, MIME dan ukuran metadata. Tidak memerlukan intervensi manusia. Verifikasi biner, identitas, SHA-256, locator dan integrasi masih menjadi pekerjaan AI. Tautan berikut adalah inventaris sementara, bukan metadata sumber terverifikasi.

| PDF | Ukuran metadata (byte) |
|---|---:|
| [uu-11-2008.pdf](https://drive.google.com/file/d/1f1v0CmON-K0lVE7ZTlCa4rIGThsaR8Bs/view?usp=drivesdk) | 273973 |
| [uu-19-2016.pdf](https://drive.google.com/file/d/1C0d6_W4Iq8rLvwyWgzMvxzcRsAvVPGEg/view?usp=drivesdk) | 1625026 |
| [kompilasi-rumusan-kamar-2026.pdf](https://drive.google.com/file/d/13zSbNpaaGMWD2tgEQj0fxHtxWyudYWux/view?usp=drivesdk) | 3042130 |
| [perma-1-2016.pdf](https://drive.google.com/file/d/17NHVcu5sCBinIJu0ulwYBf59IHTlelDM/view?usp=drivesdk) | 294853 |
| [perma-3-2022.pdf](https://drive.google.com/file/d/1MKxjdtW7q8bNyyMTSD6TPFntwmxpk1fh/view?usp=drivesdk) | 413121 |
| [uu-35-2014.pdf](https://drive.google.com/file/d/1FYujTDkjS4cGhOrvl7-k4SLpDU3MWPOQ/view?usp=drivesdk) | 536857 |
| [sk-kma-207-2023.pdf](https://drive.google.com/file/d/14n1Xz775AKx4xjs8Lczlul36oG4LYAiR/view?usp=drivesdk) | 25202771 |
| [sema-6-1994.pdf](https://drive.google.com/file/d/10c4qA8C2DabkzrPgL2Emvl43mS4NQbGZ/view?usp=drivesdk) | 53670 |
