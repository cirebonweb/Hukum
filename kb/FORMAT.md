# KB Format — content contract

Format ini membantu AI menyimpan pengetahuan yang dapat ditelusuri dan langsung digunakan. Bukan template wajib atau daftar syarat administrasi setiap file. Pilih struktur sesuai materi; baca hanya saat membangun/memperbarui. Rujuk [AGENTS](../AGENTS.md) untuk prinsip riset, penggunaan dan arsip.

## Shared conventions

- Gunakan Markdown UTF-8; path/ID unik, stabil dan mudah dicari; heading/anchor jelas. Kelompokkan berdasarkan isu dan identitas sumber jika membantu retrieval; jangan menambah direktori, field kosong, file placeholder atau duplikasi hanya demi format. Pecah/gabung sesuai ukuran dan kebutuhan AI.
- `topics/` untuk sintesis, `sources/` untuk materi sumber yang berguna disimpan tersendiri, `decisions/` untuk putusan pembanding. Tidak harus ada tiga file untuk setiap isu atau satu file untuk setiap rujukan; bila sumber cukup disimpan/dirujuk substantif di topik, itu sah. Gunakan tautan lokal langsung ke bagian relevan bila tersedia; simpan isi material, bukan katalog tautan eksternal saja.
- Provenance: identitas sumber, tautan asal/identitas yang dapat ditelusuri, locator pasal/angka/pertimbangan/halaman jika relevan, versi/waktu berlaku dan sifat sumber. Sumber resmi diprioritaskan, sumber kredibel lainnya boleh digunakan dan diintegrasikan. Tidak wajib metadata tertentu jika informasi material sudah jelas; nama field, struktur dan notasi bebas.

## Topic — `topics/<cluster>/<slug>.md`

Simpan jawaban hukum yang dapat diterapkan, bukan hanya rangkuman. Identifikasi isu, cakupan (rezim, yurisdiksi, tahap, periode bila material), syarat/unsur, pengecualian, prosedur/tenggang, pembuktian, akibat, hubungan norma/putusan, penafsiran/kontraargumentasi yang berpengaruh. Kaitkan proposisi material dengan dasar yang dapat ditelusuri dan pertahankan batas kepastian. AI bebas melakukan sintesis dan mengembangkan penalaran sendiri dengan dukungan sumber. Jangan menyamakan inferensi dengan norma atau laporan praktik dengan temuan yang belum didukung.

## Source — `sources/<type>/<id>.md`

Simpan aspek sumber yang berguna: identitas, asal, versi/status/periode bila material, substansi dengan locator dan cakupan pemeriksaan. Parafrasa/ringkasan yang tepat atau ekstrak selektif cukup jika memungkinkan retrieval. Jika mengklaim kutipan/transkripsi persis, pertahankan teks sebenarnya (ejaan/penomoran/ketentuan) dan pisahkan catatan koreksi/OCR; jangan mengarang bagian yang tidak tersedia. Jangan mengklaim konsolidasi AI sebagai naskah resmi atau kutipan parsial sebagai lengkap. Sumber nonresmi dan berhak cipta: gunakan kutipan yang sah, atribusi dan sintesis orisinal.

PDF opsional sesuai [AGENTS](../AGENTS.md#pdf-archive). Jika diarsipkan, catat tautan Drive stabil dan identitas/edisi; ukuran/SHA-256 yang benar-benar diverifikasi, metadata historis bila relevan. Satu arsip kompilasi dapat dirujuk beberapa sumber dengan locator masing-masing. Jangan membuat kelengkapan biner/metadata sebagai syarat menggunakan pengetahuan yang memadai.

## Decision — `decisions/<court>/<id>.md`

Identifikasi pengadilan, nomor, tanggal/tahun, jenis/tingkat, asal; simpan konteks, fakta material, dalil, pertimbangan, amar dan status jika berpengaruh sejauh tersedia. Bedakan isi putusan dan analisis AI serta kualitas sumber (naskah putusan, kompilasi, ikhtisar institusional, artikel). Jelaskan relevansi dan batas pembanding. Tidak harus memperoleh naskah penuh jika pembanding kredibel cukup untuk klaim, tetapi jangan mengklaim amar/ratio/finalitas yang tidak didukung. Minimalkan data pribadi.

## Validasi yang diwariskan lintas sesi

Catat cakupan pemeriksaan, tanggal/metode dan hasil yang material agar AI tidak mengulang riset. Jika membantu, gunakan `validation:` verified-for-scope / partial / limited; `verified_at:`, `verification:`, `retrieval:` local-sufficient / limited. Label opsional: ketepatan substansi, provenance, batas penerapan dan validasi yang dapat ditelusuri lebih penting dari kelengkapan field. Jangan menyamakan pembacaan teks, kolasi visual, identitas biner atau autentikasi. Jangan menaikkan status tanpa bukti; tidak perlu audit massal atau menambah field pada materi lama yang memadai.

## Acceptance — material checks

Uji yang berpengaruh pada hasil: substansi, dasar yang dapat ditelusuri, versi/periode, hubungan dengan materi lama, link/path yang diperlukan, keamanan data dan kemampuan retrieval menggunakan pertanyaan representatif. Pilih metode uji sendiri; tidak perlu checklist terpisah, kolasi PDF penuh atau uji ulang materi yang tidak berubah. Perbarui [INDEX](INDEX.md) bila ada perubahan pengetahuan/locator. Simpan hasil uji yang akan berguna lintas sesi, lalu commit dan verifikasi.

## Retrieval granularity

- Awali topik baru atau perubahan besar dengan identitas isu, scope, alias dan batas; utamakan jawaban inti, lalu kondisi, pengecualian, akibat dan dasar. Letakkan locator dekat proposisi.
- Heading stabil dan spesifik; jangan mengganti anchor lama tanpa memeriksa referensi masuk. Tabel kondisi → konsekuensi → dasar jika cabang jelas; narasi sah untuk penafsiran kompleks.
- Topik menyintesis; sumber menyimpan materi/provenance; putusan menyimpan ratio/amar/batas. Hindari duplikasi normatif yang menciptakan versi bersaing.
- Tambah/hapus/pindah sumber atau putusan: sinkronkan [REGISTER](REGISTER.md) dari daftar path aktual pada commit yang sama, tanpa menyalin metadata substantif. Perbarui INDEX untuk perubahan retrieval topik. Riwayat tetap di Git/TESTS/BACKLOG sesuai fungsi.
- Jangan migrasi mekanis ke JSON/YAML atau memecah berdasarkan ukuran saja. Ukur manfaat melalui retrieval tepat, konteks selektif, substansi utuh.
