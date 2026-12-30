# Hukum

Basis pengetahuan hukum Indonesia untuk AI, mencakup sumber hukum resmi, hasil riset, sintesis lintas sumber, yurisprudensi, doktrin dan praktik litigasi guna mendukung analisis, strategi dan drafting hukum.

## Tujuan

Repository ini merupakan infrastruktur pengetahuan AI, bukan kumpulan laporan penelitian untuk manusia. Pengetahuan yang sudah diperoleh harus dapat digunakan kembali dalam perkara lain tanpa mengulang penelitian yang sama pada setiap penyusunan atau revisi naskah.

**Repo Hukum mengolah informasi menjadi pengetahuan. Repo perkara mengolah pengetahuan menjadi argumentasi.**

Cakupan jangka panjang: hukum perdata, pidana, hukum acara, peradilan agama dan lintas bidang dalam yurisdiksi Indonesia. Perkara 4135 menjadi kebutuhan awal dan tolok ukur pertama, bukan batas cakupan. Satu peristiwa dapat memiliki konsekuensi perdata maupun pidana sesuai unsur dan prosedur masing-masing; jangan menyamakan keduanya.

## Prinsip hasil

- Utamakan pengetahuan siap pakai: kaidah, unsur, syarat, pengecualian material, hubungan antarnorma, akibat hukum dan contoh penerapan yang relevan.
- Gunakan sumber primer resmi sebagai landasan; lengkapi dengan putusan, doktrin, artikel dan hasil riset lintas sumber yang bermutu. Bedakan teks resmi, kutipan, interpretasi, pendapat dan temuan praktik.
- PDF resmi dan transkripsi Markdown merupakan sumber; artikel tematik AI merupakan hasil sintesis. Simpan PDF jika tersedia, dapat disimpan secara sah dan dapat diakses; jangan bergantung pada PDF saja. Cantumkan identitas, tautan, pasal/angka/halaman dan masa berlaku yang relevan.
- Pengetahuan hukum relatif stabil, bukan tidak pernah berubah. Periksa ulang hanya jika terdapat perubahan hukum material, konflik sumber, indikasi kesalahan, kebutuhan kutipan yang belum tersedia atau penerapan di luar cakupan. Revisi redaksi bukan otomatis perintah riset ulang.
- Hindari log penelitian, riwayat revisi, register keraguan, laporan serah terima dan validasi berulang. Simpan hasil substantif serta batas sumber yang menentukan; Git menyimpan riwayat.
- Karena repository ini publik, jangan memindahkan identitas, fakta keluarga, bukti, komunikasi privat, strategi atau dokumen pribadi dari repo perkara. Generalisasikan persoalan hukum dan gunakan contoh hipotetis atau putusan publik yang layak dirujuk.

## Cara mengerjakan roadmap

**Tahap aktif: 1 — Poin 1.2.**

Setiap permintaan lanjutan seperti “lanjutkan” berarti kerjakan **satu poin terkecil yang belum selesai pada tahap aktif**, bukan seluruh tahap atau seluruh roadmap. Jika satu poin terlalu besar, pecah menjadi subpoin yang dapat diselesaikan secara mandiri (misalnya 2.1.a, 2.1.b); kerjakan satu subpoin per permintaan. Jangan mulai poin berikutnya tanpa instruksi lanjutan Pengguna.

Baca README dan [AGENTS.md](AGENTS.md), periksa hasil yang sudah ada, kerjakan sampai menghasilkan dokumen yang dapat digunakan, lalu periksa integritas hasil. Commit perubahan untuk poin tersebut beserta penanda penyelesaian dan tahap/poin aktif berikutnya. Jangan menandai selesai jika hasil belum tersimpan. Tidak perlu laporan proses terpisah. Tampilkan ringkas hasil, kendala material dan satu pekerjaan berikutnya. Perubahan arsitektur teknis boleh diusulkan berdasarkan kebutuhan nyata.

## Roadmap

### Tahap 1 — Fondasi dan pemetaan pengetahuan

- [x] **1.1** Susun [AGENTS.md](AGENTS.md): mandat GPT Hukum, prinsip riset, hierarki dan kualitas sumber, penyusunan sintesis, penggunaan kembali pengetahuan, pembaruan hukum, privasi dan integritas dokumentasi.
- [ ] **1.2** Rancang struktur repository dan navigasi yang mudah ditelusuri AI, dapat berkembang dari perdata ke pidana/lintas bidang, tanpa membuat banyak folder atau dokumen kosong.
- [ ] **1.3** Tetapkan format artikel tematik, transkripsi sumber resmi dan putusan pembanding. Gunakan contoh minimal untuk menguji format, bukan mulai meneliti seluruh bidang hukum.
- [ ] **1.4** Petakan pengetahuan umum yang dapat dimigrasikan dari repository [4135](https://github.com/cirebonweb/4135): Bank-Hukum.md, Hukum/Validasi.md, Hukum/Sumber/README.md dan hasil penelitian pembanding. Akses repo tersebut hanya dengan izin Pengguna; jangan menyalin data perkara. Hasilnya berupa daftar topik dan prioritas, bukan salinan dokumen penelitian lama. Jangan mengubah repo 4135.

### Tahap 2 — Pengisian pengetahuan prioritas

Setiap poin tematik dikerjakan parsial. Dalam satu tema, dahulukan hasil penelitian yang telah tersedia; tambahkan riset hanya untuk kekurangan material. Simpan sumber resmi dan sintesis secara terhubung. Jangan sekadar mengganti nama Bank Hukum atau membuat ringkasan dangkal.

- [ ] **2.1** Pemanggilan/pemberitahuan, relaas surat tercatat dan penerima pengganti; mulai dari SEMA 1/2023 beserta hubungan aturan terkait. Ini tema uji pertama untuk menggantikan pencarian berulang ke JDIH.
- [ ] **2.2** Verstek, Verzet, pemeriksaan kembali, eksepsi dan akibat hukum acara.
- [ ] **2.3** Persidangan elektronik, penyampaian dokumen, kesimpulan dan administrasi berkas.
- [ ] **2.4** Beban pembuktian, bukti surat, bukti elektronik, pengakuan dan kesaksian.
- [ ] **2.5** Hukum perkawinan dan perceraian, alasan perceraian, nafkah, mediasi, kesepakatan sebagian dan akibat terhadap anak.
- [ ] **2.6** Banding dan kasasi: ruang pemeriksaan, alasan hukum, kewenangan, tenggang, prosedur, amar dan perbedaan antara pemeriksaan fakta dan hukum.
- [ ] **2.7** Putusan pembanding dan praktik litigasi yang relevan, termasuk teknik menyerang pertimbangan hakim dan menyusun argumentasi; bedakan kekuatan otoritas dari nilai persuasif.
- [ ] **2.8** Konsolidasikan topik dan periksa cakupan pengetahuan material dari hasil pemetaan 1.4; lengkapi celah yang relevan dan hapus duplikasi dalam repo Hukum.

### Tahap 3 — Uji penggunaan dan integrasi

- [ ] **3.1** Uji penelusuran kaidah relaas menggunakan repo Hukum saja terlebih dahulu. Ukur apakah AI memperoleh kaidah, sumber dan batas yang diperlukan tanpa membuka ulang PDF eksternal yang sama jika tidak ada alasan material.
- [ ] **3.2** Uji penerapan pengetahuan pada skenario drafting dan revisi hukum, termasuk pembuktian dan alasan kasasi. Gunakan skenario hipotetis; nilai ketepatan, ketajaman, kebutuhan riset tambahan dan relevansi terhadap tujuan. Jangan menyusun atau mengubah naskah perkara aktual di repo Hukum.
- [ ] **3.3** Perbaiki hanya kekurangan yang teridentifikasi dalam pengujian.
- [ ] **3.4** Siapkan panduan penggunaan repo Hukum oleh GPT di repo perkara: navigasi selektif, rujukan tematik, penggunaan pengetahuan tersedia dan kondisi yang membenarkan riset tambahan.
- [ ] **3.5** Serahkan hasil dan daftar cakupan migrasi kepada Pengguna/GPT pengelola 4135. Keputusan menghubungkan dan menghapus dokumentasi hukum lama dari 4135 dilakukan terpisah setelah keberhasilan uji. Jangan menulis ke 4135 dari sesi pengembangan Hukum.

### Tahap 4 — Pengembangan lintas bidang

- [ ] **4.1** Petakan kebutuhan pengetahuan pidana dan hukum acara pidana ketika diperlukan.
- [ ] **4.2** Kembangkan pengetahuan lintas bidang, termasuk hubungan perdata-pidana, alat bukti, dokumen elektronik, unsur dan akibat hukum yang berbeda.
- [ ] **4.3** Perluas topik berdasarkan kebutuhan nyata; pelihara pengetahuan yang sudah ada melalui pembaruan terarah jika terdapat perubahan material.

## Tolok ukur

Keberhasilan bukan jumlah file, PDF atau artikel. Ukur dari kemudahan menemukan pengetahuan yang tepat, ketepatan rujukan dan penerapan, berkurangnya riset berulang, kemampuan penggunaan lintas perkara dan peningkatan fokus AI pada analisis, strategi serta drafting. Tidak ada klaim bahwa repository dapat meniadakan semua pemeriksaan eksternal atau menjamin hasil perkara.

## Mulai

GPT pengelola repository Hukum: baca [AGENTS.md](AGENTS.md). Setelah ada instruksi lanjutan Pengguna, kerjakan poin aktif **1.2** saja. Setelah hasil tersimpan, berhenti; tunggu instruksi Pengguna untuk poin berikutnya.
