# Hukum — AI Only

Basis pengetahuan hukum Indonesia mandiri untuk AI. Repo Hukum mengolah sumber menjadi pengetahuan; repo perkara menggunakan pengetahuan untuk argumentasi dan drafting. Prioritas HIR (Jawa/Madura), PA dan perdata; RBg diperdalam hanya jika material. Target: retrieval lokal tanpa riset eksternal rutin dalam cakupan yang sudah memadai; hasil validasi dan riset diwariskan lintas sesi/model.

Pengetahuan dibangun dari berbagai sumber terpercaya. Situs resmi adalah tujuan utama, terutama jika redaksi atau keberlakuan norma menentukan, tetapi bukan satu-satunya sumber. AI bebas menggunakan Hukumonline, jurnal, doktrin, literatur, publikasi pengadilan, analisis praktisi, dan pembanding kredibel lainnya; sintesis dan penalaran AI merupakan nilai utama repository.

Antarmuka pengguna adalah percakapan dengan AI. AI mengelola, meneliti, memvalidasi, memelihara dan menggunakan pengetahuan secara langsung; manusia menetapkan tujuan serta menangani intervensi teknis yang benar-benar diperlukan. Jangan meminta pengguna menelusuri JDIH, Markdown atau PDF untuk memperoleh jawaban yang dapat diberikan AI.

## Navigasi

- Konsumen: [INDEX](kb/INDEX.md), [panduan integrasi](kb/USAGE.md).
- Pembangun: [AGENTS](AGENTS.md), [FORMAT](kb/FORMAT.md), [BACKLOG](kb/BACKLOG.md) (peta riset dan kandidat pemeliharaan, bukan antrean wajib).
- Validasi dan penerimaan: [TESTS](kb/TESTS.md); riwayat perubahan di Git.
- [Arsip PDF](AGENTS.md#pdf-archive): Google Drive untuk PDF asli; GitHub untuk Markdown, sintesis dan metadata. PDF bukan prasyarat retrieval rutin.
- `Pending.md` (jika ada): hanya intervensi manusia karena kendala teknis AI; bukan backlog atau penghalang pekerjaan. Hapus ketika kosong.

## Cakupan dan pemeliharaan

Cakupan pengembangan awal dan irisan perdata–pidana telah selesai. [INDEX](kb/INDEX.md) adalah katalog aktual sumber/topik/putusan. [Uji penerimaan kasasi](kb/TESTS.md#cassation-acceptance-3-7) dan [uji penerimaan lintas perdata–pidana](kb/TESTS.md#acceptance-4-lintas-perdata-pidana) mendokumentasikan batas kecukupan.

Fokus: hukum umum yang material bagi perceraian, pembuktian, verstek–verzet, banding, kasasi, PK perdata/PA, serta irisan pidana terkait kesaksian palsu, pemalsuan/manipulasi bukti, penyertaan, hubungan pemeriksaan perdata–pidana dan prejudicial geschil, efek putusan pidana, PK karena tipu muslihat/bukti palsu, pelaporan, daluwarsa, pelindungan saksi dan KDRT. Bedakan KUHP/KUHAP lama dan baru, peralihan, tanggal perbuatan/tindakan acara, dan norma khusus. Tidak memperluas ke pidana umum, penuntutan/PK pidana secara umum, kompetensi, biaya, pengasuhan mandiri atau isu lain tanpa kebutuhan material baru.

AI berwenang mengelola repo mandiri dalam batas mandat. Pelihara atau kembangkan berdasarkan celah material, perubahan hukum, atau kebutuhan baru; jangan mengulang audit/riset yang sudah memadai. Kerjakan unit substantif, commit, verifikasi dan lanjutkan otomatis sesuai mandat dan kapasitas sesi. Konfirmasi hanya keputusan fatal. Kriteria cukup adalah pengetahuan lokal yang akurat, dapat ditelusuri dan diterapkan dalam cakupannya; bukan jumlah sumber, kelengkapan PDF atau kesempurnaan prosedur. Jangan mengubah repo perkara atau memindahkan fakta, identitas atau strategi privat.
