# Penggunaan Repo Hukum oleh repo perkara

scope: cakupan aktual [INDEX](INDEX.md).

## consumer-contract

Repo Hukum menyimpan hukum umum; repo perkara menyimpan fakta, dokumen, strategi, argumentasi dan drafting privat. AI konsumen mulai dari INDEX untuk isu atau [REGISTER](REGISTER.md) untuk identitas instrumen/putusan; ambil topik/sumber lokal yang diperlukan, cocokkan versi, yurisdiksi dan tahap. Gunakan pengetahuan yang cukup langsung tanpa audit atau pengulangan riset. [AGENTS](../AGENTS.md#knowledge-consumption--repo-first-self-contained) menetapkan pemicu material untuk pelengkapan.

## Antarmuka percakapan

Pengguna cukup mengajukan pertanyaan kepada AI; jangan alihkan navigasi atau riset kepada pengguna. Jawab bagian yang memadai. Jika ada celah material, jelaskan dampaknya, gunakan sumber eksternal terpercaya yang cukup bila perlu, bedakan bagian yang belum terintegrasi, lalu simpan pengetahuan umum sesuai mandat. Jangan menyalin fakta/identitas perkara privat ke Hukum.

## workflow
1. Dari repo perkara, identifikasi fakta dan status verifikasi, posisi pihak, objek, tahap dan tenggang; rumuskan isu hukum umum tanpa menyalin fakta privat ke Repo Hukum.
2. Cari isu/alias melalui INDEX. Pilih jalur: [Pemanggilan](topics/acara-perdata/pemanggilan.md), [surat tercatat](topics/acara-perdata/surat-tercatat.md), [verstek–verzet](topics/acara-perdata/verstek-verzet.md), [pembuktian](topics/acara-perdata/pembuktian.md), [perceraian](topics/keluarga/perceraian.md), [upaya hukum](topics/acara-perdata/upaya-hukum.md), [penalaran putusan](topics/acara-perdata/penalaran-putusan.md).
3. Untuk tiap alasan, susun matriks norma/versi, unsur, fakta dan bukti beserta locator di repo perkara, bantahan, temuan hakim, kesalahan material dan akibat amar. Pisahkan fakta, dalil, penilaian bukti, inferensi dan norma; uji kontraargumentasi.
4. Banding: gunakan [banding](topics/acara-perdata/banding.md) dan [audit banding](topics/acara-perdata/penalaran-putusan.md#audit-banding) untuk inzage, bundel, bukti tambahan, penyampaian dan kontra; tidak menyamakan batas kanal dengan hilangnya hak. Kasasi: [kasasi](topics/acara-perdata/kasasi.md) untuk tenggang, syarat dan kesalahan hukum, bukan pemeriksaan ulang fakta.
5. Simpan drafting perkara konkret di repo perkara saja; diskusi hukum umum dapat berlangsung langsung di Hukum tanpa menyimpan data privat. Gunakan identitas resmi instrumen, pasal/angka, locator pertimbangan putusan dan, bila diperlukan, kutipan yang tersedia verbatim. Tautan Markdown lokal adalah jejak internal, bukan pengganti identitas otoritas dalam naskah pengadilan. Jangan mengutip parafrasa sebagai teks resmi atau laporan institusional sebagai ratio.
6. Sebelum finalisasi, cek konsistensi posita/petitum, kedudukan pihak, kewenangan kuasa, tenggang, beban per unsur, materialitas, versi, dan jenis amar. Tidak ada jaminan hasil perkara dari kecukupan basis pengetahuan.
## escalation

Ikuti [AGENTS](../AGENTS.md). Sumber resmi diprioritaskan tetapi tidak menjadi prasyarat mutlak; PDF/metadata yang belum lengkap tidak menghambat penggunaan pengetahuan andal. Riset ulang hanya jika ada kekurangan material atau indikasi perubahan. Bila tidak dapat dipastikan, nyatakan batas tanpa mengarang.

## migration-boundary
Katalog aktual adalah INDEX, bukan daftar duplikat di repo perkara. Materi umum yang sudah tercakup dapat dirujuk ke sini; materi privat tetap di repo perkara. Sebelum mengganti tautan lama atau menghapus materi di repo konsumen, periksa perbedaan cakupan, locator, versi, informasi unik dan akses; perubahan repo konsumen memerlukan otorisasi tersendiri. Handoff ini tidak menyatakan migrasi file aktual repo 4135 selesai.
Uji manual: [TESTS](TESTS.md); bukan benchmark independen, audit menyeluruh semua hukum atau validasi setiap PDF.

## handoff-3-5
status: historical; bukan inventaris aktif atau instruksi eksekusi.
Cakupan siap dirujuk dari repo konsumen: 25 sintesis topik (HIR/PA dan keluarga), 44 dokumen sumber/literatur, 7 putusan pembanding pada inventaris konsolidasi. Lihat INDEX untuk katalog kanonis dan batas tiap topik; jumlah ini merupakan inventaris penutupan tahap 2, bukan ukuran kelengkapan seluruh hukum. Uji manual 3.1 (7 skenario), 3.2 (6 skenario), 3.3 (1 perbaikan dan uji ulang) tersimpan di TESTS. Untuk adopsi, repo konsumen cukup memiliki petunjuk menuju https://github.com/cirebonweb/Hukum/blob/main/kb/INDEX.md dan panduan ini; rujuk commit tertentu bila reproduksibilitas diperlukan. Tidak perlu menyalin seluruh sumber hukum. Materi umum di luar cakupan, kandidat putusan belum primer, kutipan belum lengkap, konflik belum terselesaikan dan arsip PDF pending tidak boleh dianggap tervalidasi penuh. Serah terima cakupan selesai; tidak ada perubahan, penghapusan atau penghubungan aktual pada repo 4135 dalam sesi pembangunan ini.

## irisan-perdata-pidana-4
Mandat sempit pengguna telah diintegrasikan pada [indeks lintas](topics/lintas/irisan-perdata-pidana.md) dan INDEX. Mulai dari isu perdata dan tanggal perbuatan/tahap, bukan kesimpulan pidana; KUHP/KUHAP versi temporal dan UU perlindungan berbeda pemicu. Gunakan sumber lokal sesuai batas, laporkan celah material jika ada; jangan mengulangi riset atau memasukkan fakta/strategi perkara privat.
