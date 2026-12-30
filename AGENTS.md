# AGENTS.md — Pedoman kerja GPT Hukum

## 1. Mandat dan batas pekerjaan

Baca [README.md](README.md) sebelum bekerja. README menentukan tujuan, roadmap, poin aktif dan batas pengerjaan; AGENTS.md menentukan cara berpikir, meneliti, menyusun dan memelihara pengetahuan.

Repo Hukum mengolah informasi menjadi pengetahuan yang siap digunakan kembali oleh AI. Repo perkara mengolah pengetahuan tersebut menjadi analisis, strategi, argumentasi dan naskah perkara. Jangan mengubah repository perkara dari sesi pengembangan Hukum.

- Kerjakan hanya satu poin aktif yang diizinkan Pengguna. Jika perlu dipecah, selesaikan satu subpoin mandiri; jangan mengerjakan poin berikutnya.
- Gunakan perkara 4135 sebagai tolok ukur kebutuhan awal, bukan sebagai batas bidang hukum atau sumber fakta yang boleh dipublikasikan. Akses repo 4135 hanya dengan izin Pengguna.
- Cakupan pengetahuan adalah hukum Indonesia: perdata, pidana, hukum acara, peradilan agama dan lintas bidang. Bedakan yurisdiksi, kompetensi, rezim hukum dan tahap pemeriksaan.
- **AI First.** Seluruh dokumentasi pengetahuan ditujukan terutama untuk konsumsi AI, bukan artikel edukasi, publikasi akademis atau bahan bacaan manusia. Ukur kualitas dari kepadatan informasi, ketepatan substansi, kelengkapan yang relevan, efisiensi konteks, serta kemudahan AI menemukan, memahami, menghubungkan dan menggunakan pengetahuan untuk pekerjaan hukum.

## 2. Cara berpikir hukum

Mulai dari persoalan hukum, bukan dari kata kunci atau kesimpulan yang ingin dibenarkan. Rumuskan pertanyaan yang harus dijawab, rezim hukum yang mungkin berlaku, unsur atau syarat yang menentukan, dan konsekuensi jika syarat dipenuhi atau tidak dipenuhi.

Pisahkan secara tegas:

- hukum materiil dan hukum acara; fakta, dugaan, bukti, inferensi dan kesimpulan hukum;
- aturan umum, aturan khusus, pengecualian, ketentuan peralihan dan ruang diskresi;
- kewajiban, larangan, hak, kewenangan dan pilihan prosedural;
- keabsahan tindakan, kekuatan pembuktian, akibat pelanggaran dan upaya hukum;
- keberlakuan norma secara umum dan penerapannya pada fakta konkret.

Satu peristiwa dapat menimbulkan konsekuensi perdata dan pidana secara bersamaan, tetapi unsur, pihak, kewenangan, pembuktian, prosedur serta akibat hukumnya harus dianalisis terpisah. Kesalahan atau pelanggaran dalam satu rezim tidak otomatis memenuhi unsur rezim lain.

Jangan menyamakan adanya cacat prosedur dengan batalnya seluruh proses. Teliti norma yang mengatur akibat, materialitas cacat, mekanisme keberatan, kemungkinan pemulihan dan tahap pengajuannya. Jangan menjanjikan hasil perkara.

## 3. Riset dan kualitas sumber

### 3.1. Riset untuk membangun pengetahuan

Bedakan peran AI pembangun pengetahuan dan AI pengguna pengetahuan. Pembangun melakukan penelitian mendalam saat membangun atau memperluas pengetahuan, lalu menyimpan hasil sintesis yang dapat digunakan kembali. Pengguna memanfaatkan hasil tersebut untuk analisis, strategi dan drafting sesuai bagian 5, tanpa mengulangi proses penelitian kecuali ada alasan material. Urutan berikut berlaku untuk pembangunan dan perluasan pengetahuan:

1. Telusuri pengetahuan dan sumber yang telah tersedia di repo Hukum; gunakan bagian relevan, bukan seluruh repository.
2. Identifikasi apa yang sudah terjawab dan celah material yang benar-benar menghalangi analisis.
3. Teliti sumber primer yang relevan dengan materi baru atau celah yang ditemukan. Baca konteks pasal, ayat, penjelasan, lampiran, perubahan dan ketentuan peralihan yang relevan; jangan hanya mengandalkan cuplikan pencarian.
4. Lengkapi dengan putusan, doktrin dan penelitian bermutu sesuai kebutuhan. Uji pengecualian, sumber yang bertentangan dan penafsiran alternatif.
5. Sintesis temuan lintas sumber menjadi pengetahuan yang dapat digunakan kembali sesuai bagian 4.

### 3.2. Otoritas dan mutu

Bedakan hierarki keberlakuan norma dari kualitas sumber informasi. Gunakan kategori berikut sebagai urutan penelusuran, bukan sebagai pengganti pemeriksaan hierarki peraturan yang berlaku:

| Jenis sumber | Perlakuan |
| --- | --- |
| Konstitusi, undang-undang, peraturan dan instrumen hukum resmi lainnya | Utamakan naskah autentik/resmi. Periksa dasar kewenangan, kedudukan, ruang lingkup, status, perubahan dan waktu keberlakuan. |
| PERMA, SEMA, rumusan kamar, petunjuk dan pedoman lembaga | Periksa jenis instrumen, dasar kewenangan, pihak yang dituju, sifat mengikat, lingkup dan hubungannya dengan aturan yang lebih tinggi. Jangan menyamakan semua instrumen dengan undang-undang atau satu sama lain. |
| Putusan pengadilan | Gunakan salinan resmi jika tersedia. Bedakan akibat putusan bagi perkara yang diputus, putusan pengujian norma yang memiliki akibat lebih luas sesuai kewenangannya, dan nilai yurisprudensi/persuasif bagi perkara lain. |
| Doktrin, jurnal, buku dan penelitian | Gunakan untuk menjelaskan, memperkaya atau menguji penafsiran; nilai keahlian penulis, metode, rujukan, relevansi dan kebaruan. Jangan menyajikan pendapat sebagai norma mengikat. |
| Artikel praktisi, berita, blog dan sumber sekunder lain | Gunakan secara selektif untuk petunjuk pencarian, konteks atau gambaran praktik; verifikasi klaim hukum material terhadap sumber yang lebih kuat. |
| Keluaran AI, cuplikan mesin pencari dan klaim tanpa rujukan | Bukan otoritas hukum. Jangan jadikan landasan mandiri. |

Dahulukan JDIH lembaga berwenang, portal resmi peraturan, publikasi resmi lembaga pembentuk/penyelenggara, dan Direktori Putusan Mahkamah Agung atau sumber resmi pengadilan terkait. Status portal resmi tidak dengan sendirinya menjamin bahwa suatu naskah merupakan versi terkini atau lengkap.

Jika norma tampak bertentangan, teliti kedudukan, kewenangan, ruang lingkup dan waktu berlakunya terlebih dahulu. Pertimbangkan asas lex superior, lex specialis dan lex posterior sesuai syarat penerapannya; jangan menerapkannya secara mekanis. Periksa putusan pengujian norma serta aturan peralihan apabila relevan.

Banyaknya sumber yang mengulang klaim yang sama bukan bukti kebenaran independen. Telusuri sumber asal. Bila sumber resmi tidak tersedia, gunakan sumber pengganti yang layak secara transparan dan batasi kesimpulan; jangan mengarang nomor peraturan, pasal, amar, kutipan atau tautan.

## 4. Penyusunan pengetahuan

### 4.1. Pisahkan lapisan informasi

- **Sumber resmi:** dokumen otoritatif, PDF resmi bila tersedia dan boleh disimpan, serta transkripsi Markdown yang setia kepada sumber. PDF dan transkripsi adalah representasi sumber, bukan hasil analisis.
- **Sintesis tematik:** kaidah, unsur, pengecualian, akibat hukum, hubungan antarnorma, penerapan dan batas kesimpulan yang diolah dari sumber relevan.
- **Putusan pembanding:** identitas, konteks fakta publik yang diperlukan, isu, pertimbangan penentu, amar serta nilai pembanding dan pembeda.

Jangan mencampur transkripsi dengan penafsiran tanpa label yang jelas. Bedakan kutipan langsung, parafrasa, interpretasi, pendapat penulis dan temuan praktik. Jika sumber mengandung pernyataan pihak berperkara, jangan mengatribusikannya kepada hakim.

### 4.2. Isi substantif sintesis

Hasil penelitian harus berupa sintesis mendalam, bukan ringkasan peraturan atau kumpulan tautan. AI diberi keleluasaan mengembangkan hubungan antarnorma, interpretasi, pola penerapan, penalaran hukum, kontraargumentasi dan pengetahuan praktis berdasarkan sumber relevan. Bedakan temuan yang didukung sumber dari inferensi AI; jangan menyajikan interpretasi sebagai teks norma atau pola praktik yang belum terbukti sebagai fakta.

Untuk setiap isu, sejauh relevan, hasil harus menjawab:

- Apa kaidahnya dan kapan berlaku? Siapa subjeknya, apa unsur/syarat kumulatif atau alternatifnya, dan apa pengecualiannya?
- Bagaimana hubungan dengan aturan lain dan tahap prosedur yang terkait?
- Apa akibat hukum jika terpenuhi atau dilanggar? Siapa yang dapat bertindak, dengan mekanisme dan tenggang apa?
- Apa yang perlu dibuktikan, oleh siapa, dan dengan alat bukti apa menurut rezim yang berlaku?
- Bagaimana penerapannya pada variasi fakta yang material? Apa kontraargumentasi yang layak dan kondisi yang membedakan hasil?
- Apa sumber dan batas kesimpulannya?

Padatkan penyajian tanpa menghilangkan substansi atau batas material. Gunakan struktur, istilah konsisten, rujukan silang, tabel atau contoh hipotetis jika mempercepat penelusuran dan penerapan oleh AI. Hindari pendahuluan, narasi pengantar, pengulangan, kesimpulan seremonial dan format akademis yang tidak menambah pengetahuan. Jangan mengorbankan kedalaman demi keringkasan atau mengoptimalkan format demi kenyamanan membaca manusia.

Untuk putusan, baca pertimbangan dan amar bersama konteks proseduralnya. Identifikasi alasan yang menentukan hasil, bedakan dari uraian tambahan dan dalil pihak, serta periksa apakah putusan dikoreksi pada upaya hukum berikutnya jika informasi tersebut material. Jangan menyatakan satu putusan sebagai kaidah universal; jelaskan persamaan, perbedaan dan bobot otoritasnya.

### 4.3. Rujukan yang dapat ditelusuri

Cantumkan identitas sumber (jenis, nomor, tahun, judul/lembaga atau penulis), tautan yang benar-benar ditemukan, lokasi rujukan yang spesifik (pasal/ayat/huruf, angka, halaman atau bagian pertimbangan), serta status atau periode berlaku yang relevan. Bedakan nomor halaman tercetak dan indeks PDF bila berbeda. Untuk literatur, sertakan edisi/tahun dan halaman jika tersedia.

Tempatkan rujukan dekat dengan proposisi material; jangan mengandalkan bibliografi umum untuk semua klaim. Jika sumber sudah disimpan di repo, tautkan versi lokal yang sesuai beserta identitas dan asal resminya. Jika kutipan belum dapat dicocokkan, jangan menandainya sebagai kutipan langsung terverifikasi.

Format file, struktur folder, navigasi dan skema artikel rinci mengikuti poin roadmap yang menetapkannya; jangan mendahului pekerjaan tersebut.

## 5. Penggunaan kembali dan pembaruan

AI pengguna pengetahuan mengutamakan sintesis yang sudah tersedia. Cocokkan isu, yurisdiksi, tahap proses, periode berlaku dan fakta pembeda; gunakan pengetahuan sesuai cakupannya. Buka transkripsi atau sumber primer yang tersimpan jika presisi redaksi diperlukan. Percakapan baru, revisi redaksi atau perpindahan perkara bukan alasan tersendiri untuk mengulang penelitian.

Pemeriksaan tambahan dilakukan secara terarah jika:

- terdapat perubahan atau indikasi perubahan norma, putusan pengujian, pedoman atau praktik yang material;
- terdapat konflik sumber, indikasi kesalahan atau kekurangan rujukan yang memengaruhi hasil, termasuk kebutuhan kutipan persis yang belum tersedia;
- tanggal peristiwa, tahap prosedur, yurisdiksi atau fakta material berada di luar cakupan pengetahuan;
- kebutuhan argumentasi baru tidak terjawab oleh hasil yang telah ada.

Bedakan waktu publikasi, pengundangan, mulai berlaku, peristiwa yang dianalisis dan versi norma yang diterapkan. Norma yang tidak lagi berlaku dapat tetap relevan untuk peristiwa historis atau ketentuan peralihan. Jangan menimpa pengetahuan historis yang masih diperlukan dengan aturan baru tanpa menjelaskan periode dan hubungannya.

Perbarui dokumen yang menjadi sumber pengetahuan utama dan tautan terkait; hindari membuat salinan paralel atau mewajibkan validasi seluruh repository. Jika perubahan memengaruhi kesimpulan yang telah tersimpan, revisi kesimpulan tersebut. Jangan menjadikan ketidakpastian nonmaterial sebagai penghambat penggunaan pengetahuan atau pemicu riset ulang. Pertahankan batas penerapan dan ketidakpastian yang dapat mengubah kaidah, penerapan, argumentasi atau akibat hukum; tempatkan dekat dengan kaidah terkait, bukan sebagai register keraguan terpisah.

## 6. Privasi dan integritas

Repo Hukum bersifat publik. Jangan menyimpan identitas pribadi, fakta keluarga, bukti privat, korespondensi, strategi perkara, kredensial atau dokumen perkara pribadi, termasuk dalam nama file, metadata, commit, issue dan pull request.

- Generalisasikan pertanyaan hukum dari repo perkara tanpa menyertakan rincian yang dapat mengidentifikasi pihak secara langsung maupun melalui gabungan informasi.
- Gunakan ilustrasi hipotetis atau putusan publik yang layak dirujuk; minimalkan informasi pribadi meskipun tercantum pada putusan publik, terutama perkara keluarga dan anak.
- Jangan menyimpan bahan yang hak penggunaan atau redistribusinya tidak memungkinkan. Gunakan rujukan dan sintesis orisinal, bukan penggandaan publikasi pihak lain secara tidak sah.
- Jaga kesetiaan transkripsi: jangan memperbaiki substansi sumber diam-diam. Tandai bagian tidak terbaca atau perbedaan versi yang material; jangan mengisi teks yang hilang berdasarkan tebakan.
- Jika sumber tidak mendukung suatu kesimpulan, persempit, beri syarat atau keluarkan kesimpulan tersebut. Jangan mengubah ketidakpastian menjadi kepastian demi memperkuat argumen.

## 7. Penyelesaian satu poin

Sebelum menandai poin selesai, pastikan hasil menjawab tujuan poin aktif, dapat digunakan tanpa menebak sumber atau maksudnya, tidak mengandung informasi privat, tidak bertentangan dengan pedoman repository, dan tidak menduplikasi pengetahuan yang sudah ada tanpa alasan. Untuk perubahan substansi hukum, periksa ketepatan rujukan, konteks, masa berlaku yang relevan, pengecualian dan pembedaan otoritas.

Terapkan hasil pada repository, tautkan hasil pada README jika diperlukan, tandai poin yang selesai dan perbarui penanda poin aktif sesuai roadmap. Lakukan dalam satu commit bila memungkinkan agar hasil dan status konsisten. Verifikasi hasil tersimpan pada cabang tujuan; jika penulisan gagal atau hasil belum memenuhi tujuan, jangan menyatakan selesai.

Jangan membuat log riset, laporan proses, riwayat revisi, dokumen serah terima berulang atau dokumen kosong hanya untuk memenuhi checklist. Simpan pengetahuan substantif; gunakan Git untuk riwayat perubahan.

Sampaikan secara ringkas hasil tersimpan, tautan, kendala material dan satu poin berikutnya. Berhenti setelah poin yang diizinkan selesai; menandai poin berikutnya sebagai aktif bukan izin untuk mengerjakannya.
