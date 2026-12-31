# Audit-PDF.md — pemeliharaan sumber hukum sementara

Tujuan: audit kesetiaan sumber Markdown terhadap PDF, penyelesaian anomali, pelengkapan materi hukum lokal, dan integrasi dampaknya pada sintesis. Bukan sumber hukum, retrieval rutin, roadmap baru, atau izin akses repo perkara.

## Mandat dan urutan

AI pengelola Hukum mengerjakan langsung seluruh siklus audit, integrasi, commit dan verifikasi pada repository Hukum sesuai README.md, AGENTS.md dan kb/FORMAT.md. Instruksi pengguna untuk menuntaskan satu batch merupakan otorisasi pelaksanaan langsung; tidak diperlukan AI pembantu, delegasi, ZIP, staging, persetujuan ulang, atau pemindahan hasil antarpercakapan. Kerjakan B → C → D → E, satu batch per permintaan kecuali pengguna menentukan lain. Roadmap utama tetap. RBg di luar cakupan. Jangan mengakses repository 4135 untuk audit ini.

Baseline pembanding: [snapshot Hukum](https://github.com/cirebonweb/Hukum/tree/5629879b8540130d1c72cb1dae07a82fbe34ad13). Gunakan HEAD aktual sebagai target integrasi dan pertahankan seluruh pengembangan setelah baseline. Tautan baseline bukan pembatas akses atau kewajiban mengulang pekerjaan terverifikasi.

## Pelaksanaan dan penerimaan

1. Utamakan PDF asli pada sumber file proyek; cocokkan dengan PDF repository (identitas blob/hash bila dapat dihitung), periksa jenis, nomor, tahun, judul, edisi, kelengkapan dan jumlah halaman. Gunakan akses PDF repository atau sumber resmi yang identik jika akses proyek tidak berhasil. Jangan menyamakan ekstraksi teks dengan pembacaan visual. Bedakan halaman PDF 1-based dari halaman cetak. Jangan mengklaim autentikasi tanda tangan atau status berlaku hanya dari PDF.
2. Telaah seluruh halaman termasuk penjelasan, lampiran normatif, tabel dan halaman akhir; kolasi visual kutipan, nomor, angka, negasi, pengecualian, redaksi meragukan dan anomali. Bandingkan Markdown baseline dan HEAD. Bedakan kesalahan teks dari perbedaan interpretasi; jangan menebak bagian tak terbaca.
3. Perbaiki langsung sumber kanonis, pertahankan provenance, anchor dan materi yang benar. Transkripsikan setia materi normatif relevan untuk tahap 2 beserta konteks dan penjelasannya; upayakan transkripsi penuh norma resmi bila memungkinkan. Transkripsi penuh bukan syarat mutlak bila seluruh halaman telah ditelaah dan kebutuhan material terpenuhi. Nyatakan cakupan aktual, batas transkripsi, perbedaan edisi dan anomali; pisahkan transkripsi, parafrasa dan analisis. Jangan menyalin materi nonnormatif yang tidak boleh disalin.
4. Khusus KHI: periksa Pasal 132 dan 138–140 pada halaman asli, urutan halaman, edisi dan KMA 154/1991 jika tercantum. Jangan merekonstruksi pasal yang tidak ada; pisahkan versi yang berbeda. Temuan sebelumnya boleh digunakan setelah bukti dan identitas sumber dipastikan.
5. Telusuri rujukan sumber dalam topik dan indeks; periksa dampak terhadap proposisi hukum, hierarki, versi, pengecualian, tenggang dan penerapan. Perbaiki langsung sintesis, locator dan indeks yang terdampak; uji retrieval sesuai kb/FORMAT.md. Perbaiki pedoman bila ambigu atau redundan tanpa mengurangi integritas, privasi atau standar akurasi. Jangan mengubah PDF asli atau status roadmap.
6. Commit hasil terverifikasi ke branch utama dan baca kembali commit serta file aktual. Batch selesai hanya jika seluruh halaman ditelaah dan semua kekurangan material ditangani, termasuk dampak sintesis. Jika batas teknis tercapai, simpan hasil parsial yang sah ke sumber kanonis, commit dan verifikasi, catat pekerjaan tersisa secara spesifik di batch ini; lanjutkan pada permintaan berikutnya tanpa mengulang pekerjaan yang telah diverifikasi. Jangan berhenti hanya karena satu langkah teknis selesai. Jika akses sumber terhambat, coba jalur tersedia dan kerjakan bagian yang tidak terhambat; laporkan sekaligus semua berkas yang masih diperlukan dan nomor halaman yang benar-benar tidak terbaca. Kelola kebutuhan unduh melalui Pending.md. Jangan mengklaim selesai tanpa bukti.
7. Hapus bagian batch yang selesai setelah integrasi (dalam commit penutupan yang sama atau commit lanjutan terverifikasi). Hapus Audit-PDF.md ketika seluruh kebutuhan audit terpenuhi. Tidak perlu laporan audit permanen terpisah; simpan pengetahuan pada sumber/topik kanonis. Berhenti setelah batch yang diminta selesai atau hasil parsial maksimal telah tersimpan dan terverifikasi. Laporkan status faktual, SHA commit, cakupan dan sisa pekerjaan.

## Batch dan pasangan berkas

Tautan berikut dipatok pada baseline. Klik PDF untuk membaca/mengunduh, Markdown untuk pembanding. Path relatif dari root repository merupakan target kanonis pada HEAD aktual.

### Batch B — KHI dan perceraian

Progres terintegrasi: identitas ketiga blob PDF telah diverifikasi; Inpres dua halaman telah ditranskripsikan dan dikolasi visual; KHI Pasal 132, 138 tercetak, 140 pada PDF 76,78–80 dan diktum KMA 154/1991 pada PDF 257–259 telah dikolasi visual serta terintegrasi. Anomali 139 dan rujukan Pasal 141(3) dicatat. PP: kolasi visual PDF 9–18,28–33 selesai, parafrasa Pasal 14–38 dan penjelasan material terintegrasi, kutipan Pasal 19 b dan Penjelasan 27(4), batas pengukuhan historis PP 36 dicatat. PP telah ditelaah seluruh 35 halaman, termasuk PDF 1–8,19–27,34–35; parafrasa Pasal 1–49 dan Penjelasan material, tanggal, LN/TLN, ketentuan peralihan/penutup terintegrasi. Tidak perlu ulang audit PP kecuali ditemukan anomali baru; uji retrieval lintas sumber masih dalam penyelesaian Batch B. KHI: tambahan kolasi visual PDF 69–75,77,81–97 dan integrasi Pasal 113–131,134–135,143–170 (talak/khuluk/li'an, nafkah, hadhanah, iddah, rujuk). Anomali baru: 116 huruf c berulang dan k, 124 tidak tercetak, 147(5) kalimat tidak lengkap, 156 a urutan edisi lokal, 163(2)a tanpa konjungsi; jangan koreksi diam-diam. KHI tambahan: PDF 52–68 dan bagian tersisa 76,78,80 ditelaah; Pasal 76–170 tercetak kini terintegrasi. Anomali tambahan 84(3),93(4),95(1),96(2),133(1) dilabeli; pembuktian nusyuz, harta, anak, perwalian dan provisi terintegrasi. KHI tambahan: pengunduhan biner langsung via konektor Google Drive berhasil tanpa mengambil salinan proyek; SHA-256 Drive cocok dengan file hasil unduh, Git blob 4d6afcc55b37f9e55d0465ecc3088a40748dce25 cocok dengan identitas sumber kanonis, 262 halaman. PDF 1–51,98,257–262 telah ditelaah visual (257–259 konteks di luar diktum, tidak mengulang substansi diktum). Parafrasa Pasal 1–75 dan peta edisi terintegrasi; anomali baru daftar isi KMA 159 vs 154, 54(1) negasi wali ihram, serta redaksi 38(1),71–75 dicatat; indeks dan konsolidasi perceraian diperbarui. Seluruh Buku I yang tercetak telah diparafrasakan. Sisa KHI: PDF 99–256, termasuk Penjelasan dan lampiran; pembanding otoritatif anomali, dampak sintesis lainnya dan uji retrieval menyeluruh tetap terbuka. Untuk pengujian Drive, ambil PDF asli dengan konektor (raw file, tanpa Base64 inline), gunakan berkas yang dimuat ke lingkungan pemrosesan, hitung hash dan render halaman. Penyimpanan permanen belum dimigrasikan; jangan hapus PDF yang ada. Cari pembanding otoritatif untuk anomali dan integrasikan materi relevan Buku I, petakan Buku II–III/peraturan pendukung; uji retrieval. Telusuri dampak lanjutan pada topik dan uji retrieval; bandingkan baseline bila berbeda. Jangan ulang pekerjaan terverifikasi. Batch masih terbuka.

KHI: periksa visual Pasal 132, 138–140 (anomali nomor 138/139), termasuk urutan halaman, sumber edisi dan KMA 154/1991 jika tercantum. PP: fokus 19–29 dan penjelasannya; Inpres: bedakan diktum penyebarluasan dari isi KHI.

| PDF | Markdown pasangan |
|---|---|
| [kb/sources/khi/khi-buku-i.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/khi/khi-buku-i.pdf) | [kb/sources/khi/khi-buku-i.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/khi/khi-buku-i.md) |
| [kb/sources/inpres/inpres-1-1991.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/inpres/inpres-1-1991.pdf) | [kb/sources/inpres/inpres-1-1991.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/inpres/inpres-1-1991.md) |
| [kb/sources/pp/pp-9-1975.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/pp/pp-9-1975.pdf) | [kb/sources/pp/pp-9-1975.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/pp/pp-9-1975.md) |

### Batch C — Persidangan elektronik

SEMA 1/2023: bandingkan semua angka 1–13 dan penutup. PERMA: cek versi asli vs perubahan, khususnya definisi, Pasal 15–18,20–22,26,28A–G. SK 363: cek diktum dan locator lampiran, khususnya panggilan, pemberitahuan, verzet/banding dan persidangan elektronik.

| PDF | Markdown pasangan |
|---|---|
| [kb/sources/sema/sema-1-2023.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/sema/sema-1-2023.pdf) | [kb/sources/sema/sema-1-2023.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/sema/sema-1-2023.md) |
| [kb/sources/perma/perma-1-2019.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/perma/perma-1-2019.pdf) | [kb/sources/perma/perma-1-2019.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/perma/perma-1-2019.md) |
| [kb/sources/perma/perma-7-2022.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/perma/perma-7-2022.pdf) | [kb/sources/perma/perma-7-2022.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/perma/perma-7-2022.md) |
| [kb/sources/sk-kma/sk-kma-363-2022.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/sk-kma/sk-kma-363-2022.pdf) | [kb/sources/sk-kma/sk-kma-363-2022.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/sk-kma/sk-kma-363-2022.md) |

### Batch D — UU Peradilan Agama

Periksa naskah asli dan kedua UU perubahan secara terpisah; bedakan ketentuan yang diganti, ditambah dan tetap. Prioritas 54–55,60A–62,65–76,81–89.

| PDF | Markdown pasangan |
|---|---|
| [kb/sources/uu/uu-7-1989.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-7-1989.pdf) | [kb/sources/uu/uu-7-1989.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-7-1989.md) |
| [kb/sources/uu/uu-3-2006.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-3-2006.pdf) | [kb/sources/uu/uu-3-2006.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-3-2006.md) |
| [kb/sources/uu/uu-50-2009.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-50-2009.pdf) | [kb/sources/uu/uu-50-2009.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-50-2009.md) |

### Batch E — Kewenangan dan hierarki norma

Periksa khususnya Pasal 7–8 UU 12/2011 dan Pasal 79 beserta penjelasan UU MA. Jangan konsolidasikan perubahan yang tidak terdapat pada PDF tanpa label dan sumber.

| PDF | Markdown pasangan |
|---|---|
| [kb/sources/uu/uu-12-2011.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-12-2011.pdf) | [kb/sources/uu/uu-12-2011.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-12-2011.md) |
| [kb/sources/uu/uu-14-1985.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-14-1985.pdf) | [kb/sources/uu/uu-14-1985.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/uu/uu-14-1985.md) |

