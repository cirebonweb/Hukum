# Hukum

AI Only — basis pengetahuan hukum Indonesia mandiri untuk analisis, strategi dan drafting hukum oleh AI. Mencakup sumber resmi, sintesis lintas sumber, yurisprudensi, doktrin dan praktik litigasi.

## Tujuan

Repository ini adalah knowledge base, bukan direktori referensi eksternal atau bahan bacaan manusia. Seluruh pengetahuan dirancang, dikembangkan, ditelusuri dan digunakan oleh AI tanpa memerlukan kurasi atau interpretasi manual manusia. Keterbacaan manusia bukan tolok ukur.

Target: AI penyusun dokumen hukum cukup menggunakan pengetahuan dan sumber lokal dalam Repo Hukum, tanpa kembali mencari ke JDIH, Hukumonline, Direktori Putusan atau situs lain untuk materi yang telah tercakup. AI pembangun pengetahuan melakukan riset eksternal ketika membangun, memperluas atau memperbarui materi; hasilnya disimpan agar dapat dipakai lintas perkara. Jika ada celah material, lengkapi basis pengetahuan melalui alur pengembangan yang diizinkan.

**Repo Hukum mengolah informasi menjadi pengetahuan. Repo perkara mengolah pengetahuan menjadi argumentasi.**

Cakupan jangka panjang: hukum perdata, pidana, hukum acara, peradilan agama dan lintas bidang dalam yurisdiksi Indonesia. Perkara 4135 menjadi kebutuhan awal dan tolok ukur pertama, bukan batas cakupan. Satu peristiwa dapat memiliki konsekuensi perdata maupun pidana sesuai unsur dan prosedur masing-masing; jangan menyamakan keduanya.

## Prinsip hasil

- Utamakan sintesis mendalam dan siap pakai: kaidah, unsur, syarat, pengecualian material, hubungan antarnorma, akibat hukum, penalaran dan pola penerapan. AI bebas mengembangkan pengetahuan berdasarkan sumber yang relevan.
- Gunakan sumber primer resmi sebagai landasan; lengkapi dengan putusan, doktrin, artikel dan hasil riset lintas sumber yang bermutu. Bedakan teks resmi, kutipan, interpretasi, pendapat dan temuan praktik.
- Simpan materi sumber yang dibutuhkan secara lokal: PDF resmi bila tersedia dan boleh disimpan, transkripsi Markdown yang setia, serta sintesis yang terhubung. Cantumkan identitas, tautan asal, pasal/angka/halaman dan masa berlaku. Tautan eksternal berfungsi sebagai provenance, bukan prasyarat rutin penggunaan pengetahuan.
- Gunakan pengetahuan lokal terlebih dahulu. Riset eksternal hanya untuk perubahan hukum material, konflik sumber, indikasi kesalahan, kebutuhan kutipan yang belum tersedia atau penerapan di luar cakupan. Revisi redaksi bukan alasan riset ulang.
- Optimalkan kepadatan informasi, retrieval, hubungan antartopik dan efisiensi konteks. Bahasa dan format bebas sepanjang efektif bagi AI serta menjaga integritas sumber. Hindari log penelitian, pengulangan, register keraguan, laporan serah terima dan validasi berulang.
- Karena repository ini publik, jangan memindahkan identitas, fakta keluarga, bukti, komunikasi privat, strategi atau dokumen pribadi dari repo perkara. Generalisasikan persoalan hukum dan gunakan contoh hipotetis atau putusan publik yang layak dirujuk.

## Navigasi pengetahuan

[**kb/INDEX.md**](kb/INDEX.md) — entry point retrieval AI: layout, katalog cakupan aktual dan jalur topik → sumber/putusan lokal. Direktori materi dibuat sesuai kebutuhan nyata; tidak ada placeholder. [kb/FORMAT.md](kb/FORMAT.md) — kontrak isi untuk sintesis, transkripsi dan putusan pembanding.

## Cara mengerjakan roadmap

**Tahap aktif: 2 — Poin 2.1.**

Setiap permintaan lanjutan seperti “lanjutkan” berarti kerjakan **satu poin terkecil yang belum selesai pada tahap aktif**, bukan seluruh tahap atau seluruh roadmap. Jika satu poin terlalu besar, pecah menjadi subpoin yang dapat diselesaikan secara mandiri (misalnya 2.1.a, 2.1.b); kerjakan satu subpoin per permintaan. Jangan mulai poin berikutnya tanpa instruksi lanjutan Pengguna.

Baca README dan [AGENTS.md](AGENTS.md), periksa hasil yang sudah ada, kerjakan sampai menghasilkan dokumen yang dapat digunakan, lalu periksa integritas hasil. Commit perubahan untuk poin tersebut beserta penanda penyelesaian dan tahap/poin aktif berikutnya. Jangan menandai selesai jika hasil belum tersimpan. Tidak perlu laporan proses terpisah. Tampilkan ringkas hasil, kendala material dan satu pekerjaan berikutnya. Perubahan arsitektur teknis boleh diusulkan berdasarkan kebutuhan nyata.

## Roadmap

### Tahap 1 — Fondasi dan pemetaan pengetahuan

- [x] **1.1** Susun [AGENTS.md](AGENTS.md): mandat GPT Hukum, prinsip riset, hierarki dan kualitas sumber, penyusunan sintesis, penggunaan kembali pengetahuan, pembaruan hukum, privasi dan integritas dokumentasi.
- [x] **1.2** Rancang struktur repository dan navigasi yang mudah ditelusuri AI, dapat berkembang dari perdata ke pidana/lintas bidang, tanpa membuat banyak folder atau dokumen kosong. Hasil: [kb/INDEX.md](kb/INDEX.md).
- [x] **1.3** Tetapkan format artikel tematik, transkripsi sumber resmi dan putusan pembanding. Gunakan contoh minimal untuk menguji format, bukan mulai meneliti seluruh bidang hukum. Hasil: [kb/FORMAT.md](kb/FORMAT.md).
- [x] **1.4** Petakan pengetahuan umum yang dapat dimigrasikan dari repository [4135](https://github.com/cirebonweb/4135): Bank-Hukum.md, Hukum/Validasi.md, Hukum/Sumber/README.md dan hasil penelitian pembanding. Akses repo tersebut hanya dengan izin Pengguna; jangan menyalin data perkara. Hasil: [kb/BACKLOG.md](kb/BACKLOG.md), peta topik dan prioritas, bukan salinan dokumen penelitian lama. Jangan mengubah repo 4135.

### Tahap 2 — Pengisian pengetahuan prioritas

Gunakan [kb/BACKLOG.md](kb/BACKLOG.md) sebagai peta awal tahap 2, bukan katalog pengetahuan aktual. Setiap poin tematik dikerjakan parsial. Dalam satu tema, dahulukan hasil penelitian yang telah tersedia; tambahkan riset hanya untuk kekurangan material. Simpan sumber resmi dan sintesis secara terhubung. Jangan sekadar mengganti nama Bank Hukum atau membuat ringkasan dangkal.

- [ ] **2.1** Pemanggilan/pemberitahuan, relaas surat tercatat dan penerima pengganti; mulai dari SEMA 1/2023 beserta hubungan aturan terkait. Ini tema uji pertama bagi kemandirian basis pengetahuan.
- [ ] **2.2** Verstek, Verzet, pemeriksaan kembali, eksepsi dan akibat hukum acara.
- [ ] **2.3** Persidangan elektronik, penyampaian dokumen, kesimpulan dan administrasi berkas.
- [ ] **2.4** Beban pembuktian, bukti surat, bukti elektronik, pengakuan dan kesaksian.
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

## Tolok ukur

Keberhasilan utama: AI dapat menyelesaikan pekerjaan hukum untuk cakupan yang telah dibangun dengan pengetahuan dan sumber lokal saja, tanpa riset eksternal rutin atau bantuan manusia dalam menafsirkan dokumentasi. Ukur ketepatan substansi dan rujukan, kelengkapan materi, efektivitas retrieval, efisiensi konteks dan penggunaan lintas perkara; bukan jumlah file atau keterbacaan manusia. Kemandirian berkembang seiring cakupan pengetahuan, bukan klaim bahwa seluruh hukum telah tercakup, pemeriksaan eksternal tidak pernah diperlukan atau hasil perkara terjamin.

## Mulai

GPT pengelola repository Hukum: baca [AGENTS.md](AGENTS.md). Setelah ada instruksi lanjutan Pengguna, kerjakan poin aktif **2.1** saja (atau satu subpoin mandiri jika perlu dipecah), mulai dari SEMA 1/2023. Setelah hasil tersimpan, berhenti; tunggu instruksi Pengguna untuk poin berikutnya.
