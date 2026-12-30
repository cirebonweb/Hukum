# Audit-PDF.md — delegasi sementara pemeriksaan dan pelengkapan sumber

Tujuan: AI lain membantu membaca seluruh halaman 14 PDF yang sudah tersimpan, memeriksa kesetiaan Markdown terhadap PDF, menyelesaikan anomali tekstual dan menyediakan teks hukum lokal yang dapat digunakan kembali. AI pengelola Hukum tetap bertanggung jawab atas sintesis, integrasi, validasi hasil dan commit. Ini bukan sumber hukum, bukan bagian dari retrieval rutin, bukan roadmap baru dan bukan izin akses repo perkara.

Baseline: [snapshot publik Hukum](https://github.com/cirebonweb/Hukum/tree/5629879b8540130d1c72cb1dae07a82fbe34ad13); commit `5629879b8540130d1c72cb1dae07a82fbe34ad13`. Gunakan pasangan PDF/Markdown pada snapshot ini agar hasil dapat direkonsiliasi dengan perubahan berikutnya. RBg dikecualikan sesuai prioritas HIR (Jawa/Madura).

## Cara pengguna mendelegasikan

Berikan tautan file ini kepada AI lain dan salin prompt singkat di bawah. AI boleh membaca repo Hukum yang publik, tetapi tidak boleh menulis/commit; tidak membutuhkan akun GitHub atau token. Jika AI tidak bisa membuka PDF dari GitHub, unduh PDF dan Markdown pasangan dari tabel lalu unggah ke percakapan AI tersebut; sertakan [FORMAT.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/FORMAT.md) bila akses repo tidak tersedia.

```text
Baca https://github.com/cirebonweb/Hukum/blob/main/Audit-PDF.md dan kerjakan Batch A sesuai prompt kerja dan kontrak hasil di dalamnya. Gunakan PDF dan Markdown pada snapshot yang ditentukan. Jangan melakukan commit. Hasilkan file ZIP yang dapat saya unduh dan serahkan kepada GPT pengelola repository Hukum. Jika akses berkas kurang, sebutkan nama berkas yang perlu saya unggah; jangan mengarang atau mengklaim telah membaca berkas yang belum diakses.
```

Ganti Batch A dengan B, C, D atau E sesuai kebutuhan. Boleh menggunakan beberapa AI/sesi secara paralel karena setiap batch memiliki sumber yang berbeda. Batch A dan B diprioritaskan untuk kebutuhan aktif; batch C–E dapat berjalan independen. Jangan menunggu seluruh batch untuk menyerahkan hasil yang sudah selesai. Untuk dokumen besar, AI boleh memecah berdasarkan rentang halaman dan menyatukan hasil sebelum menyerahkan, atau menyerahkan bagian yang jelas cakupannya.

## Prompt kerja untuk AI pembantu

```text
Anda adalah AI pembantu pengolahan sumber hukum untuk repository Hukum (AI Only). Tugas Anda adalah audit kesetiaan teks dan pelengkapan sumber, bukan menulis argumentasi perkara, menggantikan AI pengelola, atau melanjutkan roadmap. Ikuti kb/FORMAT.md dari snapshot publik yang ditentukan. Gunakan PDF unggahan sebagai objek utama, bukan hasil pencarian web, ingatan, ringkasan AI, atau versi PDF lain yang kebetulan berjudul sama.

1. Cocokkan identitas PDF, jenis, nomor, tahun, judul, penerbit/edisi, jumlah halaman dan kelengkapan; periksa setiap halaman, termasuk penjelasan/lampiran normatif, tabel dan halaman akhir. Bila dokumen merupakan terjemahan/edisi reproduksi, nyatakan dengan tepat. Jangan mengklaim autentikasi tanda tangan atau status berlaku hanya dari PDF. Bedakan nomor halaman PDF (1-based) dari nomor halaman tercetak.
2. Baca Markdown pasangan dari baseline. Periksa semua kutipan persis, parafrasa, locator, nomor pasal/ayat/huruf, halaman, metadata, konteks pengecualian dan penjelasan terhadap PDF. Bedakan ketidaksesuaian teks dari perbedaan interpretasi; parafrasa yang benar tidak wajib identik kata demi kata. Catat hanya temuan material, dengan halaman, bagian dan bukti teks/visual. Periksa visual terutama hasil OCR yang meragukan, angka, negasi, pengecualian, atau perubahan nomor. Jangan menebak bagian yang tidak terbaca.
3. Hasilkan usulan Markdown sumber yang mandiri: pertahankan identitas, provenance dan anchor yang sudah dirujuk; perluas dengan transkripsi setia teks peraturan/penjelasan/lampiran normatif yang sah disalin. Untuk sumber hukum yang panjang, utamakan bagian material bagi tahap 2, tetapi usahakan transkripsi penuh teks norma resmi bila memungkinkan. Jangan menggandakan pengantar editorial, materi komersial atau isi nonnormatif yang tidak boleh disalin. Tandai dengan jelas bagian yang belum ditranskripsikan meski sudah diperiksa. Jangan mencampurkan ringkasan dan transkripsi seolah-olah satu teks asli. Pertahankan ejaan, penomoran dan redaksi, termasuk kejanggalan yang benar-benar ada pada PDF. Bila ada teks berbeda antarversi, simpan versi terpisah dan jangan diam-diam mengoreksi dokumen.
4. Khusus KHI: selesaikan atau jelaskan anomali Pasal 138/139/140 dengan melihat halaman asli; laporkan apakah masalah berasal dari ekstraksi, edisi cetak, halaman hilang, atau belum dapat dipastikan. Jangan merekonstruksi pasal yang tidak ada. Jika ada konflik dengan sumber lain, laporkan dua versi secara terpisah dengan identitas masing-masing.
5. Periksa dampak temuan terhadap proposisi dalam artikel tematik yang merujuk sumber (bila dapat diakses). Catat usulan koreksi spesifik beserta path dan locator, tanpa mengubah artikel atau menyusun ulang strategi hukum. Jangan mengakses repository 4135 atau memakai data perkara privat. Jangan mengubah README, AGENTS, INDEX, roadmap atau PDF.
6. Keluarkan hasil sebagai file Markdown UTF-8 dan ZIP sesuai kontrak hasil di bawah. Jangan commit, meminta token, membuat PR, atau mengklaim perubahan repository. Jika dokumen/halaman tidak dapat dibaca atau batas pengerjaan tercapai, tandai cakupan sebenarnya dan keluarkan hasil parsial yang berguna; jangan mengisi celah dengan tebakan atau menyebut seluruh dokumen selesai.
```

## Batch dan pasangan berkas

Tautan berikut dipatok pada baseline. Klik PDF untuk membaca/mengunduh, Markdown untuk pembanding. Path relatif dari root repository sama dengan target usulan.

### Batch A — Prioritas Verstek/Verzet

**Status: pemeriksaan 40 halaman dan integrasi prioritas selesai; transkripsi parsial, tetap terbuka untuk kolasi teks.** Unggahan asli cocok hash blob Git dengan kedua PDF lokal. HIR 27 halaman ditelaah lapisan teks; kontrol visual hlm. 4,25–27 mengonfirmasi kejanggalan edisi 125(3),374(1),390(1), bukan sekadar kesalahan ekstraksi. SEMA 13 halaman ditelaah visual; B.1.a–b, C.3, C.7 ditranskripsikan dan diktum/cakupan lain dipetakan. HIR ditambah ekstrak prioritas 124,129,136,163, parafrasa 164–176 dan biaya; koreksi 124,127,129(4) tanpa menghapus pengembangan setelah baseline. ZIP pembantu ditolak sebagai pengganti sumber. Tersisa kolasi visual ekstrak HIR lainnya dan perluasan transkripsi material 118,121–123,125–128,133–135,164–176,388–391; transkripsi lengkap norma lain belum tersedia. Tidak perlu unggahan ulang atau JPG saat ini. Roadmap tidak berubah.

HIR: periksa identitas edisi, terutama Pasal 118,121–129,133–136,163–176,388–391; jangan menukar redaksi terjemahan dengan naskah Belanda. SEMA 3/2015: periksa B.1.a–b, C.3, C.7 beserta konteks penomoran.

| PDF | Markdown pasangan |
|---|---|
| [kb/sources/reglemen/hir.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/reglemen/hir.pdf) | [kb/sources/reglemen/hir.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/reglemen/hir.md) |
| [kb/sources/sema/sema-3-2015.pdf](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/sema/sema-3-2015.pdf) | [kb/sources/sema/sema-3-2015.md](https://github.com/cirebonweb/Hukum/blob/5629879b8540130d1c72cb1dae07a82fbe34ad13/kb/sources/sema/sema-3-2015.md) |

### Batch B — KHI dan perceraian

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

## Kontrak hasil (tidak ada akses tulis)

Nama ZIP: `audit-pdf-batch-a.zip` (sesuaikan huruf batch; tambahkan nomor bagian jika parsial). Isi:
- `AUDIT.md`: baseline commit, batch, daftar pasangan path, identitas/edisi, jumlah halaman PDF dan rentang halaman yang benar-benar diperiksa, status per sumber (lengkap/parsial/tidak terbaca), cakupan transkripsi, temuan material dengan locator dan petikan bukti seperlunya; cantumkan perubahan yang disarankan untuk topik terkait dan celah yang tersisa. Jika tidak ada temuan material, nyatakan itu secara ringkas. Jangan isi laporan proses panjang.
- `proposed/kb/sources/<jenis>/<id>.md`: usulan dokumen sumber sesuai path kanonis, satu file per sumber yang berhasil dikerjakan. Pertahankan anchor dan materi yang masih benar; pisahkan transkripsi, parafrasa dan catatan. Jangan menyertakan PDF asli lagi atau file yang tidak dikerjakan.

Jika tidak dapat membuat ZIP, berikan `AUDIT.md` dan usulan Markdown sebagai berkas terpisah dengan nama yang unik serta target path yang jelas. Jangan hanya memberi jawaban berupa ringkasan chat bila pembuatan berkas dimungkinkan.

Pengguna cukup mengirim ZIP/file hasil ke GPT pengelola Hukum melalui chat. Alternatif: unggah ke `_incoming/pdf-audit/` di repo Hukum, bukan menimpa `kb/sources/` langsung. Tidak perlu memeriksa atau menggabungkan hasil sendiri.

## Integrasi oleh AI pengelola Hukum

Saat hasil diterima: baca AUDIT.md dan usulan sumber, bandingkan baseline dengan HEAD aktual, pertahankan perubahan setelah baseline, periksa redaksi/locator/anchor dan kecocokan sumber secara terarah; jangan menganggap laporan AI lain sebagai otoritas primer atau menyebut verifikasi sendiri jika hanya menerima laporan. Gabungkan hasil yang layak ke sumber kanonis, sesuaikan sintesis/indeks bila ada dampak material, dan commit. Hapus keluaran staging setelah integrasi, hapus batch yang selesai dari dokumen sementara ini, hapus `Audit-PDF.md` ketika semua kebutuhan audit terpenuhi. Jangan menggandakan dokumen audit sebagai lapisan pengetahuan permanen. Jika menemukan PDF yang berbeda atau kurang, kelola kebutuhan unduh melalui Pending.md.

Audit ini dapat berjalan paralel melalui sesi AI lain; tidak mengubah poin aktif pada README dan bukan penghalang kelanjutan penelitian jika materi yang diperlukan telah memadai.
