# Hukum — AI Only

Basis pengetahuan hukum Indonesia mandiri, dibangun, digunakan dan dipelihara AI. Repo Hukum mengolah informasi menjadi pengetahuan; repo perkara mengolah pengetahuan menjadi argumentasi dan drafting. Cakupan awal 4135, berkembang ke perdata, pidana, peradilan agama, hukum acara dan lintas bidang. Prioritas acara perdata tahap 2: HIR (Jawa/Madura); pendalaman RBg ditunda sampai yurisdiksi luar Jawa/Madura material.

Target: AI penyusun dokumen menggunakan pengetahuan dan sumber lokal tanpa riset eksternal rutin untuk materi tercakup. AI pembangun melakukan riset mendalam saat membangun, memperluas atau memperbarui pengetahuan; simpan hasilnya agar dapat digunakan kembali. Keterbacaan manusia bukan kriteria; pengguna cukup berdiskusi dengan GPT.

## Entry points

- Knowledge consumer: [kb/INDEX.md](kb/INDEX.md) → topik relevan → sumber/putusan lokal seperlunya. Jangan membaca roadmap, backlog atau kontrak format secara rutin saat drafting.
- Knowledge builder: README (roadmap), [AGENTS.md](AGENTS.md) (mandat), [kb/INDEX.md](kb/INDEX.md) (retrieval), [kb/FORMAT.md](kb/FORMAT.md) (content contract), [kb/BACKLOG.md](kb/BACKLOG.md) (prioritas tahap 2).

## Scope & autonomy

**Tahap aktif: 2 — Poin 2.4.b.**

Pengguna menentukan tujuan dan otorisasi lingkup pekerjaan; AI menentukan metode, arsitektur, bahasa, format, navigasi, kedalaman riset dan pemeliharaan. README, AGENTS, indeks, format dan struktur bersifat dinamis: AI langsung memperbaiki redundansi, ambiguitas dan hambatan retrieval tanpa persetujuan teknis tambahan, dengan menjaga integritas sumber, privasi, tujuan dan status roadmap.

Kerjakan satu poin terkecil yang diizinkan per permintaan (pecah menjadi subpoin mandiri bila perlu). Perbaikan teknis yang mendukung pekerjaan aktif tidak memerlukan instruksi terpisah; jangan menggunakannya untuk memulai poin berikutnya. Simpan hasil substantif, perbarui status saat benar-benar selesai, verifikasi commit, lalu berhenti. Tidak perlu laporan proses. Repo perkara hanya diakses sesuai izin, tidak diubah dari sesi pengembangan Hukum.

## Roadmap

### Tahap 1 — Fondasi dan pemetaan pengetahuan

- [x] **1.1** Susun [AGENTS.md](AGENTS.md): mandat GPT Hukum, prinsip riset, hierarki dan kualitas sumber, penyusunan sintesis, penggunaan kembali pengetahuan, pembaruan hukum, privasi dan integritas dokumentasi.
- [x] **1.2** Rancang struktur repository dan navigasi yang mudah ditelusuri AI, dapat berkembang dari perdata ke pidana/lintas bidang, tanpa membuat banyak folder atau dokumen kosong. Hasil: [kb/INDEX.md](kb/INDEX.md).
- [x] **1.3** Tetapkan format artikel tematik, transkripsi sumber resmi dan putusan pembanding. Gunakan contoh minimal untuk menguji format, bukan mulai meneliti seluruh bidang hukum. Hasil: [kb/FORMAT.md](kb/FORMAT.md).
- [x] **1.4** Petakan pengetahuan umum yang dapat dimigrasikan dari repository [4135](https://github.com/cirebonweb/4135): Bank-Hukum.md, Hukum/Validasi.md, Hukum/Sumber/README.md dan hasil penelitian pembanding. Akses repo tersebut hanya dengan izin Pengguna; jangan menyalin data perkara. Hasil: [kb/BACKLOG.md](kb/BACKLOG.md), peta topik dan prioritas, bukan salinan dokumen penelitian lama. Jangan mengubah repo 4135.

### Tahap 2 — Pengisian pengetahuan prioritas

Gunakan [kb/BACKLOG.md](kb/BACKLOG.md) sebagai peta awal tahap 2, bukan katalog pengetahuan aktual. Setiap poin tematik dikerjakan parsial. Dalam satu tema, dahulukan hasil penelitian yang telah tersedia; tambahkan riset hanya untuk kekurangan material. Simpan sumber resmi dan sintesis secara terhubung. Jangan sekadar mengganti nama Bank Hukum atau membuat ringkasan dangkal.

- [x] **2.1** Pemanggilan/pemberitahuan, relaas surat tercatat dan penerima pengganti; tema uji pertama kemandirian basis pengetahuan.
  - [x] **2.1.a** SEMA 1/2023: [transkripsi lokal](kb/sources/sema/sema-1-2023.md) dan [sintesis surat tercatat](kb/topics/acara-perdata/surat-tercatat.md). Teks lengkap dan PDF lokal tersedia.
  - [x] **2.1.b** PERMA 1/2019 jo. 7/2022 dan SK KMA 363/2022: [sintesis pemilihan sarana](kb/topics/acara-perdata/pemilihan-sarana-panggilan.md) dan sumber lokal tematik [2019](kb/sources/perma/perma-1-2019.md), [2022](kb/sources/perma/perma-7-2022.md), [SK 363](kb/sources/sk-kma/sk-kma-363-2022.md). Ekstrak terpilih, bukan transkripsi penuh; ketiga PDF lokal tersedia.
  - [x] **2.1.c** [Integrasi hukum acara pemanggilan](kb/topics/acara-perdata/pemanggilan.md): forum, kediaman, panggilan umum, hierarki dan akibat prosedural. Ekstrak tematik sumber lokal; PDF tersedia kecuali RBg (pendalaman ditunda). Kontrol visual KHI masih diperlukan. Poin 2.1 selesai untuk cakupan sintesis prioritas; bukan transkripsi lengkap seluruh instrumen.
- [x] **2.2** [Verstek–Verzet dan akibat hukum acara](kb/topics/acara-perdata/verstek-verzet.md): peta keputusan dan konsolidasi lima topik; batas sumber/konflik tercatat.
  - [x] **2.2.a** [Verstek](kb/topics/acara-perdata/verstek.md): syarat, konfigurasi pihak, panggilan ulang, pembuktian, amar dan pemberitahuan. HIR/PP dilengkapi, SEMA 3/2015 dan PDF lokal tersedia; pendalaman RBg ditunda.
  - [x] **2.2.b** [Verzet](kb/topics/acara-perdata/verzet.md): tenggang, pelaksanaan, pemeriksaan kembali, posisi pihak, amar, konflik pedoman dan banding. Ekstrak HIR/SK 363/UU PA dilengkapi; Buku II 2013/2026, SEMA 7/2012 dan UU 20/1947 ditambahkan. PDF baru melalui Pending.md; batas konflik dan sumber ditandai.
  - [x] **2.2.c** Eksepsi, pencabutan gugatan, biaya perkara dan konsolidasi akibat hukum acara.
    - [x] **2.2.c.1** [Eksepsi](kb/topics/acara-perdata/eksepsi.md): kompetensi, keberatan nonkompetensi, relaas, Verstek/Verzet, putusan sela/akhir, amar dan pedoman historis/2026.
    - [x] **2.2.c.2** [Pencabutan gugatan](kb/topics/acara-perdata/pencabutan-gugatan.md): Rv 271–272, Buku II PA 2013/2026, jawaban, persetujuan, Verzet, rekonvensi, akibat dan bentuk penetapan. Batas pencabutan dalam Verzet ditandai; satu pembanding langsung, PDF Rv pending.
    - [x] **2.2.c.3** [Biaya perkara](kb/topics/acara-perdata/biaya-perkara.md): HIR, UU PA, PP 5/2019, PERMA, SK 363, panjar/PNBP/amar, konflik dan prodeo. Konsolidasi 2.2; koreksi rujukan PERMA 14(3).
- [x] **2.3** [Persidangan elektronik](kb/topics/acara-perdata/persidangan-elektronik.md): SIP/SIPP, kalender, jalur campuran, jawab-menjawab, verifikasi/penerusan, gangguan teknis, BAS, pembuktian administratif, kesimpulan dan akibat; integrasi 2.1–2.2. UU 48/2009 ditambahkan, PDF pending; batas akses/putusan dan pembuktian substantif ditandai.
- [ ] **2.4** Beban pembuktian, bukti surat, bukti elektronik, pengakuan dan kesaksian.
  - [x] **2.4.a** [Beban pembuktian](kb/topics/acara-perdata/beban-pembuktian.md): HIR/BW, beban per unsur, kecukupan, persangkaan, Verstek/Verzet, penilaian dan amar; MA 2146 K/Pdt/1986; batas edisi BW 1922; PDF BW pending.
  - [ ] **2.4.b** Kesaksian: kompetensi dan sumpah, sumber pengetahuan, testimonium de auditu, saksi tunggal, persesuaian, keluarga/orang dekat, persangkaan dan pembanding.
  - [ ] **2.4.c** Bukti surat dan pengakuan: akta autentik/bawah tangan, kewenangan pejabat, asli/salinan, pembuktian lawan, pengakuan utuh dan batas dalam perkara status.
  - [ ] **2.4.d** Bukti elektronik: UU ITE dan perubahan, MK, asal/integritas/perolehan, pencocokan, akses, bobot; konsolidasi 2.4.
- [ ] **2.5** Hukum perkawinan dan perceraian, alasan perceraian, nafkah, mediasi, kesepakatan sebagian dan akibat terhadap anak.
- [ ] **2.6** Banding dan kasasi: ruang pemeriksaan, alasan hukum, kewenangan, tenggang, prosedur, amar dan perbedaan antara pemeriksaan fakta dan hukum.
- [ ] **2.7** Putusan pembanding dan praktik litigasi yang relevan, termasuk teknik menyerang pertimbangan hakim dan menyusun argumentasi; bedakan kekuatan otoritas dari nilai persuasif.
- [ ] **2.8** Konsolidasikan topik dan periksa cakupan pengetahuan material dari hasil pemetaan 1.4; lengkapi celah yang relevan dan hapus duplikasi dalam repo Hukum.

### Tahap 3 — Uji penggunaan dan integrasi

- [ ] **3.1** Uji penelusuran kaidah relaas menggunakan repo Hukum saja. Ukur apakah AI memperoleh kaidah, sumber, kutipan dan batas yang diperlukan tanpa pencarian eksternal untuk materi yang tercakup.
- [ ] **3.2** Uji penerapan pengetahuan pada skenario drafting dan revisi hukum, termasuk pembuktian dan alasan kasasi. Gunakan skenario hipotetis; nilai ketepatan, ketajaman, kebutuhan riset tambahan dan relevansi terhadap tujuan. Jangan menyusun atau mengubah naskah perkara aktual di repo Hukum.
- [ ] **3.3** Perbaiki hanya kekurangan yang teridentifikasi dalam pengujian.
- [ ] **3.4** Siapkan panduan penggunaan repo Hukum oleh GPT di repo perkara: navigasi selektif, rujukan tematik, penggunaan pengetahuan tersedia dan kondisi yang membenarkan riset tambahan.
- [ ] **3.5** Serahkan hasil dan daftar cakupan migrasi kepada Pengguna/GPT pengelola 4135. Keputusan menghubungkan dan menghapus dokumentasi hukum lama dari 4135 dilakukan terpisah setelah keberhasilan uji. Jangan menulis ke 4135 dari sesi pengembangan Hukum.

### Tahap 4 — Pengembangan lintas bidang

- [ ] **4.1** Petakan kebutuhan pengetahuan pidana dan hukum acara pidana ketika diperlukan.
- [ ] **4.2** Kembangkan pengetahuan lintas bidang, termasuk hubungan perdata-pidana, alat bukti, dokumen elektronik, unsur dan akibat hukum yang berbeda.
- [ ] **4.3** Perluas topik berdasarkan kebutuhan nyata; pelihara pengetahuan yang sudah ada melalui pembaruan terarah jika terdapat perubahan material.

## Acceptance

Tahap 3 harus membuktikan bahwa AI dapat menemukan dan menggunakan pengetahuan lokal yang tepat untuk skenario hukum dalam cakupan, tanpa riset eksternal rutin atau interpretasi manual manusia. Utamakan akurasi norma/kutipan, kualitas argumentasi, batas penerapan, retrieval dan efisiensi konteks; perbaiki kegagalan material sebelum integrasi. Waktu pembangunan bukan alasan mengorbankan kedalaman. Kemandirian terbatas pada cakupan aktual dan tidak menjamin hasil perkara; cek eksternal bila ada kekurangan atau perubahan material.
