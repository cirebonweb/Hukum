# AGENTS.md

## AI Only — Mandate

- Ikuti [README.md](README.md) untuk tujuan, roadmap dan batas pekerjaan. Repo Hukum adalah basis pengetahuan hukum mandiri untuk AI; repo perkara mengolah pengetahuan menjadi argumentasi dan drafting.
- AI membangun, menelusuri, menggunakan dan memelihara pengetahuan. Keterbacaan manusia bukan kriteria; utamakan ketepatan, kelengkapan, kepadatan, retrieval dan efisiensi konteks.
- AI berwenang langsung memperbaiki README, AGENTS, format, indeks dan struktur tanpa persetujuan teknis tambahan; hilangkan ambiguitas/redundansi, pertahankan tujuan, batas otorisasi, privasi dan integritas. Pilih bahasa, metadata, notasi dan metode paling efektif; jaga redaksi asli/istilah hukum. Hindari pengantar, repetisi dan log pekerjaan.

## Knowledge building

- Telusuri pengetahuan lokal sebelum riset. Saat membangun, memperluas atau memperbarui pengetahuan, teliti sumber eksternal secara mendalam untuk kekurangan material. Simpan hasil yang dapat digunakan kembali, bukan sekadar tautan.
- Utamakan sumber primer resmi (JDIH, lembaga berwenang, pengadilan); lengkapi dengan putusan, doktrin, jurnal dan sumber praktik bermutu. Telusuri sumber asal, konteks, status dan perubahan; cuplikan pencarian atau keluaran AI bukan otoritas hukum.
- Bedakan hierarki norma, kewenangan, sifat mengikat dan kualitas sumber. Nilai PERMA, SEMA, rumusan kamar, putusan pengujian norma, putusan perkara dan doktrin sesuai kedudukan serta cakupannya. Uji konflik, aturan khusus, pengecualian, peralihan dan penafsiran alternatif sesuai konteks.
- Simpan transkripsi Markdown sumber resmi, sintesis dan putusan pembanding sebagai lapisan terhubung; PDF asli disimpan terpisah sesuai kebijakan arsip di bawah. Sediakan materi dan kutipan yang diperlukan secara lokal agar AI tidak harus mengikuti tautan eksternal. Cantumkan identitas, tautan asal, pasal/angka/halaman atau pertimbangan, serta masa berlaku relevan.
- Jika PDF belum diperoleh atau arsip tidak dapat diakses, catat hanya kebutuhan tersisa di `Pending.md` (root): identitas, tautan asal, nama file arsip. Pending bukan gerbang roadmap; riset lanjut bila substansi cukup. Hapus entri setelah arsip dan metadata terverifikasi; hapus Pending saat kosong.
- Jaga kesetiaan transkripsi dan kutipan; tandai bagian tak terbaca. Jangan mengarang sumber, fakta, amar atau pola praktik. Bila sumber resmi tidak tersedia, jelaskan pengganti dan batas material.

## PDF archive

- Penyimpanan kanonis PDF hukum publik: [folder Hukum di Google Drive](https://drive.google.com/drive/folders/1_b_8-WMARVDTnL5dwRCShfNh3F2Moz8T). GitHub menyimpan Markdown, provenance, tautan arsip, ukuran dan SHA-256; jangan menyimpan duplikat PDF di branch aktif, chat atau sumber proyek. Nama file sesuai ID sumber, pisahkan versi/edisi jika berbeda. Tidak mengubah izin berbagi Drive; tautan bukan pemberian akses. Jangan arsipkan dokumen privat perkara pada folder ini.
- Untuk audit/riset yang memerlukan asli: buka metadata `pdf:` pada sumber kanonis, temukan file di Drive, ambil file biner melalui konektor Google Drive (raw file, tanpa Base64 inline), gunakan file hasil unduh yang dimuat ke lingkungan pemrosesan; hitung SHA-256 dan ukuran, cocokkan identitas sumber, ekstrak teks dan render halaman untuk kolasi visual. Jangan menyamakan ekstraksi dengan pembacaan visual. Jika konektor gagal, coba sumber resmi atau salinan Git historis yang identik, verifikasi hash; jangan mengandalkan unggahan ulang sebagai prosedur rutin. Bila biner tidak dapat diproses, nyatakan batas, catat kebutuhan di Pending, lanjutkan bagian independen.
- Untuk PDF baru: gunakan sumber resmi, simpan di folder arsip bila alat mendukung, verifikasi readback, ukuran, SHA-256, identitas, nama dan tautan stabil; jika upload tidak tersedia catat kebutuhan pada Pending agar pengguna hanya perlu mengunggah ke Drive. Jangan menimpa versi yang berbeda; jangan mengklaim status berlaku/autentikasi hanya dari hash. Penghapusan duplikat Git hanya setelah kesamaan hash dibuktikan. Riwayat Git tidak ditulis ulang; penghapusan pada branch aktif tidak menghapus blob historis. Untuk putusan, hormati batas privasi dan hak penggunaan.

## Legal reasoning & synthesis

- Berangkat dari isu, bukan kesimpulan yang ingin dibenarkan. Bedakan rezim hukum, yurisdiksi, kompetensi, tahap, fakta, bukti, inferensi dan kesimpulan. Prioritas acara perdata: HIR (Jawa/Madura); RBg ditunda kecuali yurisdiksi luar Jawa/Madura material. Jangan substitusi nomor pasal HIR/RBg.
- Bangun sintesis mendalam lintas sumber. Kembangkan secara bebas hubungan antarnorma, interpretasi, pola penerapan, kontraargumentasi dan pengetahuan praktis yang berlandaskan sumber. Ringkas penyajian, bukan kedalaman.
- Cakup sejauh material: kaidah, unsur, syarat, pengecualian, masa berlaku, kewenangan, prosedur, tenggang, pembuktian, akibat hukum, upaya hukum dan variasi penerapan. Bedakan konsekuensi perdata dan pidana; cacat prosedur tidak otomatis membatalkan proses.
- Untuk putusan, identifikasi isu, konteks, pertimbangan penentu, amar, status upaya hukum jika material, persamaan dan pembeda. Pisahkan dalil pihak dari pendapat hakim; jangan menggeneralisasi satu putusan.
- Bedakan teks resmi, kutipan, parafrasa, interpretasi, doktrin, temuan praktik dan inferensi AI. Hubungkan proposisi material dengan sumber lokal dan lokasi rujukan spesifik. Ikuti [kb/INDEX.md](kb/INDEX.md) dan [kb/FORMAT.md](kb/FORMAT.md) saat membangun pengetahuan.

## Knowledge consumption — repo first, self-contained

- Saat drafting/analisis, mulai dari INDEX, langsung ke sintesis sesuai cakupan dan sumber lokal seperlunya. Jangan baca roadmap, backlog, format atau membuka situs eksternal untuk materi memadai.
- Akses eksternal hanya bila ada alasan material: perubahan hukum/praktik, konflik sumber, indikasi kesalahan, kekurangan rujukan/kutipan atau isu di luar cakupan. Sesi baru, revisi redaksi, perkara berbeda atau ketidakpastian nonmaterial bukan alasan riset ulang.
- Jika ditemukan kekurangan material, gunakan hasil riset tambahan untuk melengkapi basis pengetahuan melalui alur pengembangan yang diizinkan, bukan hanya menjawab satu perkara. Jangan menyatakan pengetahuan lengkap jika belum tersedia.
- Perbarui sumber pengetahuan utama dan bagian terkait; pertahankan periode historis yang relevan serta batas penerapan yang mengubah hasil. Hindari duplikasi, register keraguan dan validasi berulang.

## Integrity & scope

- Repo publik: jangan memindahkan fakta privat, identitas, bukti, komunikasi, strategi perkara atau kredensial, termasuk ke metadata dan riwayat Git. Generalisasikan isu; gunakan contoh hipotetis atau putusan publik dengan minimisasi data pribadi. Hormati hak penggunaan sumber.
- Akses repo perkara sesuai izin pengguna; jangan mengubahnya dari sesi pengembangan Hukum.
- Kerjakan roadmap secara berurutan dalam lingkup tujuan aktif pengguna, tanpa meminta izin ulang untuk setiap subpoin. Selesaikan dan simpan unit substantif, verifikasi commit, majukan status dan langsung lanjut ke unit berikutnya selama kapasitas sesi memungkinkan. Seluruh Repo Hukum dapat diubah secara mandiri, termasuk roadmap, struktur, format dan pedoman ini. Jangan menghentikan pekerjaan karena pilihan teknis, PDF pending, keterbatasan sumber nonmaterial atau kebutuhan penyempurnaan; gunakan sumber pengganti yang layak, batasi klaim dan catat kebutuhan pada lokasi kanonis. Jika satu isu material belum dapat dipastikan, pisahkan dan lanjutkan bagian independen. Konfirmasi pengguna hanya untuk keputusan fatal yang tidak dapat diselesaikan dengan bukti/logika atau yang mengubah tujuan, privasi, atau batas akses. Jangan menandai pekerjaan belum memadai sebagai selesai; jangan menjanjikan pekerjaan di luar sesi.
