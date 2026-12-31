# Audit-PDF.md — pemeliharaan sumber hukum sementara

Tujuan: audit kesetiaan sumber Markdown terhadap PDF, penyelesaian anomali, pelengkapan materi hukum lokal, dan integrasi dampaknya pada sintesis. Bukan sumber hukum, retrieval rutin, roadmap baru, atau izin akses repo perkara.

## Mandat dan urutan

AI pengelola Hukum mengerjakan langsung seluruh siklus audit, integrasi, commit dan verifikasi pada repository Hukum sesuai README.md, AGENTS.md dan kb/FORMAT.md. Instruksi pengguna untuk menuntaskan satu batch merupakan otorisasi pelaksanaan langsung; tidak diperlukan AI pembantu, delegasi, ZIP, staging, persetujuan ulang, atau pemindahan hasil antarpercakapan. Kerjakan B → C → D → E, satu batch per permintaan kecuali pengguna menentukan lain. Roadmap utama tetap. RBg di luar cakupan. Jangan mengakses repository 4135 untuk audit ini.

Baseline pembanding: [snapshot Hukum](https://github.com/cirebonweb/Hukum/tree/5629879b8540130d1c72cb1dae07a82fbe34ad13). Gunakan HEAD aktual sebagai target integrasi dan pertahankan seluruh pengembangan setelah baseline. Tautan baseline bukan pembatas akses atau kewajiban mengulang pekerjaan terverifikasi.

## Pelaksanaan dan penerimaan

1. Utamakan PDF asli dari arsip Google Drive sesuai [AGENTS](AGENTS.md#pdf-archive); gunakan tautan dan SHA-256/ukuran pada sumber Markdown. Ambil biner melalui konektor (raw file tanpa Base64 inline) dan proses berkas hasil unduh. Cocokkan hash/identitas, jenis, nomor, tahun, judul, edisi, kelengkapan dan jumlah halaman. Jika akses Drive gagal, coba sumber resmi atau PDF historis Git yang identik; jangan meminta unggahan ulang rutin ke chat/proyek. Jangan menyamakan ekstraksi teks dengan pembacaan visual. Bedakan halaman PDF 1-based dari halaman cetak. Jangan mengklaim autentikasi tanda tangan atau status berlaku hanya dari PDF.
2. Proses seluruh cakupan secara massal: ekstraksi per halaman, pemeriksaan urutan dan struktur, diff terhadap instrumen pembanding dan sumber kanonis, lalu kolasi visual terarah pada kutipan, nomor, angka, negasi, pengecualian, tabel, halaman tanpa teks, anomali dan perbedaan material. Reproduksi instrumen yang telah diaudit mandiri tidak memerlukan pengulangan visual seluruh halaman bila identitas/versi, kelengkapan struktur dan perbedaan material telah diuji. Catat metode dan cakupan aktual; jangan mengklaim kolasi visual penuh dari ekstraksi. Bandingkan baseline bila ada perubahan material yang belum terverifikasi; jangan menebak bagian tak terbaca.
3. Perbaiki langsung sumber kanonis, pertahankan provenance, anchor dan materi yang benar. Transkripsikan setia materi normatif relevan untuk tahap 2 beserta konteks dan penjelasannya; upayakan transkripsi penuh norma resmi bila memungkinkan. Transkripsi penuh bukan syarat mutlak bila seluruh cakupan material telah diuji dan kebutuhan lokal terpenuhi. Nyatakan cakupan aktual, batas transkripsi, perbedaan edisi dan anomali; pisahkan transkripsi, parafrasa dan analisis. Jangan menyalin materi nonnormatif yang tidak boleh disalin.
4. Khusus KHI: periksa Pasal 132 dan 138–140 pada halaman asli, urutan halaman, edisi dan KMA 154/1991 jika tercantum. Jangan merekonstruksi pasal yang tidak ada; pisahkan versi yang berbeda. Temuan sebelumnya boleh digunakan setelah bukti dan identitas sumber dipastikan.
5. Telusuri rujukan sumber dalam topik dan indeks; periksa dampak terhadap proposisi hukum, hierarki, versi, pengecualian, tenggang dan penerapan. Perbaiki langsung sintesis, locator dan indeks yang terdampak; uji retrieval sesuai kb/FORMAT.md. Simpan metadata validasi aktual dan kecukupan lokal pada sumber/topik yang diperiksa agar hasil audit dapat diwariskan lintas sesi/model. Jangan menaikkan status di luar bagian yang diperiksa; jangan ulang audit yang sudah terdokumentasi hanya untuk perubahan format. Perbaiki pedoman bila ambigu atau redundan tanpa mengurangi integritas, privasi atau standar akurasi. Jangan mengubah PDF asli atau status roadmap.
6. Commit hasil terverifikasi ke branch utama dan baca kembali commit serta file aktual. Batch selesai bila identitas dan cakupan sumber telah diuji, seluruh kekurangan material dalam lingkup ditangani atau dibatasi secara eksplisit dengan dasar yang memadai, termasuk dampak sintesis dan uji retrieval. Pemeriksaan visual redundan atas reproduksi dan pengayaan di luar cakupan bukan syarat penutupan; jangan menutup kekurangan material dengan sekadar mengganti metode. Jika batas teknis tercapai, simpan hasil parsial yang sah ke sumber kanonis, commit dan verifikasi, catat pekerjaan tersisa secara spesifik di batch ini; lanjutkan pada permintaan berikutnya tanpa mengulang pekerjaan yang telah diverifikasi. Jangan berhenti hanya karena satu langkah teknis selesai. Jika akses sumber terhambat, coba jalur tersedia dan kerjakan bagian yang tidak terhambat; laporkan sekaligus semua berkas yang masih diperlukan dan nomor halaman yang benar-benar tidak terbaca. Kelola hanya kebutuhan intervensi manusia melalui Pending.md sesuai AGENTS; pemeriksaan arsip yang sudah tersedia dan penentuan sumber tetap pekerjaan AI. Jangan mengklaim selesai tanpa bukti.
7. Hapus bagian batch yang selesai setelah integrasi (dalam commit penutupan yang sama atau commit lanjutan terverifikasi). Hapus Audit-PDF.md ketika seluruh kebutuhan audit terpenuhi. Tidak perlu laporan audit permanen terpisah; simpan pengetahuan pada sumber/topik kanonis. Berhenti setelah batch yang diminta selesai atau hasil parsial maksimal telah tersimpan dan terverifikasi. Laporkan status faktual, SHA commit, cakupan dan sisa pekerjaan.

## Batch dan pasangan berkas

Tautan PDF menunjuk arsip Google Drive; Markdown pembanding tetap dipatok pada baseline. Path Markdown relatif dari root repository merupakan target kanonis pada HEAD aktual. Identitas biner 14 PDF telah diverifikasi silang 31 Desember 2026 dan dicatat di sumber kanonis; migrasi penyimpanan tidak menutup atau memajukan batch.

### Batch B — KHI dan perceraian

Progres terintegrasi: identitas ketiga blob PDF telah diverifikasi; Inpres dua halaman telah ditranskripsikan dan dikolasi visual; KHI Pasal 132, 138 tercetak, 140 pada PDF 76,78–80 dan diktum KMA 154/1991 pada PDF 257–259 telah dikolasi visual serta terintegrasi. Anomali 139 dan rujukan Pasal 141(3) dicatat. PP: kolasi visual PDF 9–18,28–33 selesai, parafrasa Pasal 14–38 dan penjelasan material terintegrasi, kutipan Pasal 19 b dan Penjelasan 27(4), batas pengukuhan historis PP 36 dicatat. PP telah ditelaah seluruh 35 halaman, termasuk PDF 1–8,19–27,34–35; parafrasa Pasal 1–49 dan Penjelasan material, tanggal, LN/TLN, ketentuan peralihan/penutup terintegrasi. Tidak perlu ulang audit PP kecuali ditemukan anomali baru; uji retrieval lintas sumber masih dalam penyelesaian Batch B. KHI: tambahan kolasi visual PDF 69–75,77,81–97 dan integrasi Pasal 113–131,134–135,143–170 (talak/khuluk/li'an, nafkah, hadhanah, iddah, rujuk). Anomali baru: 116 huruf c berulang dan k, 124 tidak tercetak, 147(5) kalimat tidak lengkap, 156 a urutan edisi lokal, 163(2)a tanpa konjungsi; jangan koreksi diam-diam. KHI tambahan: PDF 52–68 dan bagian tersisa 76,78,80 ditelaah; Pasal 76–170 tercetak kini terintegrasi. Anomali tambahan 84(3),93(4),95(1),96(2),133(1) dilabeli; pembuktian nusyuz, harta, anak, perwalian dan provisi terintegrasi. KHI tambahan: pengunduhan biner langsung via konektor Google Drive berhasil tanpa mengambil salinan proyek; SHA-256 Drive cocok dengan file hasil unduh, Git blob 4d6afcc55b37f9e55d0465ecc3088a40748dce25 cocok dengan identitas sumber kanonis, 262 halaman. PDF 1–51,98,257–262 telah ditelaah visual (257–259 konteks di luar diktum, tidak mengulang substansi diktum). Parafrasa Pasal 1–75 dan peta edisi terintegrasi; anomali baru daftar isi KMA 159 vs 154, 54(1) negasi wali ihram, serta redaksi 38(1),71–75 dicatat; indeks dan konsolidasi perceraian diperbarui. Seluruh Buku I yang tercetak telah diparafrasakan. KHI tambahan: PDF 99–142 dan 255–256 ditelaah visual; peta Buku II–III, Pasal 229, seluruh Penjelasan KHI (termasuk anomali judul 149 s/d 185 dan Pasal 186 tidak diberi heading), konteks awal KMA serta peta lampiran diintegrasikan pada sumber kanonis. Anomali Buku II–III pada 174(1)a, catatan kaki SEMA 2/1994, 195(4), 209(1), 211 dan 219(1) dicatat; bukan perluasan cakupan roadmap. Ekstraksi teks PDF 143–254 terpetakan, kolasi visual masih tersisa. KHI tambahan: PDF 251–254 (reproduksi Inpres) telah dikolasi visual; perbedaan ejaan diktum KEDUA terhadap transkripsi PDF mandiri dicatat di sumber kanonis, tidak mengubah mandat. Tambahan terintegrasi: ekstraksi massal 143–250, SHA-256 KHI/PP cocok; diff PP 199–230 vs 1–23 rasio 98,89%, Penjelasan 231–249 vs 24–35 rasio 98,44%; visual 198,230,249,250, anomali TLN 3060 vs 3050 dan blok pengundangan dicatat pada KHI #lampiran-peta. Sisa: klasifikasi blok diff PP yang belum diperiksa (107 batang tubuh dan 81 penjelasan sebelum klasifikasi), pembanding UU 143–197, pembanding otoritatif anomali Buku I/Penjelasan, dampak sintesis lainnya dan uji retrieval menyeluruh tetap terbuka. Akses Drive telah menjadi prosedur permanen sesuai AGENTS; verifikasi identitas arsip tidak menambah cakupan audit. Cari pembanding otoritatif untuk anomali dan integrasikan materi relevan Buku I, petakan Buku II–III/peraturan pendukung; uji retrieval. Telusuri dampak lanjutan pada topik dan uji retrieval; bandingkan baseline bila berbeda. Jangan ulang pekerjaan terverifikasi. Pembanding tekstual USU (salinan edisi 2001, PDF 35 halaman) telah diintegrasikan di KHI #pembanding-usu-2001: 116 e/k, absennya heading 124/139, rujukan 141(3), anomali Buku I dan Buku II–III/Penjelasan yang berulang; bukan faksimile autentik. Permata Press hanya 3 halaman tanpa pasal, tidak layak. PDF UU 1/1974 mandiri 39 halaman telah diterima, diff belum terintegrasi. Jangan ulang pembanding USU; bila membutuhkan redaksi autentik, cari naskah lain, pertahankan batas ketidakpastian. Batch masih terbuka.

KHI: periksa visual Pasal 132, 138–140 (anomali nomor 138/139), termasuk urutan halaman, sumber edisi dan KMA 154/1991 jika tercantum. PP: fokus 19–29 dan penjelasannya; Inpres: bedakan diktum penyebarluasan dari isi KHI.

| PDF | Markdown pasangan |
|---|---|
| [khi-buku-i.pdf — Drive](https://drive.google.com/file/d/1g0s4xLVJXzz--beBClP09MuDCLowH_om/view) | [kb/sources/khi/khi-buku-i.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/khi/khi-buku-i.md) |
| [inpres-1-1991.pdf — Drive](https://drive.google.com/file/d/1rAUwOyRsDDCWXCjhZyzs5Jf5OhgsPN0V/view) | [kb/sources/inpres/inpres-1-1991.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/inpres/inpres-1-1991.md) |
| [pp-9-1975.pdf — Drive](https://drive.google.com/file/d/1Z073ddkjnMfa7p5oymHhlQBHZbLpxKBS/view) | [kb/sources/pp/pp-9-1975.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/pp/pp-9-1975.md) |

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


## Pemeriksaan arsip di luar batch B–E (pekerjaan AI)

Inventaris Drive 31 Desember 2026 menemukan 18 nama file dari Pending lama (pencocokan nama tanpa membedakan kapitalisasi). Keluarkan dari antrean manusia, bukan klaim identitas/hash atau audit selesai. AI harus memeriksa biner, nama sesuai identitas fisik (khusus sema-1-2022.pdf: mungkin kompilasi), provenance, ukuran, hash dan locator, lalu tautkan ke Markdown kanonis. Jangan meminta unduhan ulang tanpa kendala aktual. Prioritaskan sesuai roadmap, tidak mengubah urutan batch B–E.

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
- `uu-1-1974.pdf` — UU 1/1974 — Perkawinan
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
