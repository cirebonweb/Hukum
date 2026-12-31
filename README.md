# Hukum — AI Only

Basis pengetahuan hukum Indonesia mandiri untuk AI. Repo Hukum mengolah sumber menjadi pengetahuan; repo perkara menggunakan pengetahuan untuk argumentasi dan drafting. Prioritas awal HIR (Jawa/Madura), PA dan perdata; RBg diperdalam ketika material. Target: retrieval lokal tanpa riset eksternal rutin untuk materi tercakup; hasil validasi dan riset diwariskan lintas sesi/model. Kecukupan pengetahuan lokal yang dapat dipercaya dalam cakupannya adalah kriteria utama, bukan volume PDF atau pengulangan verifikasi.

Antarmuka pengguna adalah percakapan dengan AI, bukan pembacaan file repository. AI adalah pengelola, peneliti, validator, kontributor, pemelihara dan konsumen langsung pengetahuan; manusia menetapkan tujuan, mengajukan pertanyaan, memberi arahan dan menangani intervensi teknis yang diperlukan. AI menangani navigasi, retrieval dan sintesis; jangan meminta pengguna menelusuri JDIH, Markdown atau PDF untuk memperoleh jawaban yang dapat diberikan AI.

- Konsumen: [kb/INDEX.md](kb/INDEX.md); [panduan integrasi](kb/USAGE.md) untuk pengaturan awal.
- Pembangun: [AGENTS.md](AGENTS.md), [kb/FORMAT.md](kb/FORMAT.md), [kb/BACKLOG.md](kb/BACKLOG.md), roadmap di bawah.
- [AGENTS — arsip PDF](AGENTS.md#pdf-archive): Google Drive sebagai penyimpanan asli; GitHub untuk Markdown, sintesis dan metadata. PDF bukan prasyarat retrieval rutin.
- `Pending.md` (jika ada): antrean intervensi manusia akibat kendala teknis AI; bukan backlog riset atau penghalang progres. Saat kosong, file dihapus sesuai AGENTS.

AI berwenang mengelola seluruh repo secara mandiri. Kerjakan unit secara berurutan, simpan dan verifikasi, lalu lanjutkan tanpa izin ulang selama kapasitas sesi memungkinkan. Konfirmasi hanya persoalan fatal; pisahkan keterbatasan sumber dari kecukupan substansi. Jangan mengubah repo perkara atau memindahkan data privat.

**Tahap 1–3.7 selesai dalam cakupan semula.** Antrean audit material telah ditutup; [hasil penerimaan kasasi](kb/TESTS.md#cassation-acceptance-3-7). **Tahap 4 juga selesai dalam cakupan irisan perdata–pidana yang diminta pada 31 Desember 2026.** [Uji penerimaan tahap 4](kb/TESTS.md#acceptance-4-lintas-perdata-pidana). Tidak ada perluasan pidana umum atau tahap aktif lain tanpa kebutuhan material baru. Jangan membuka kembali audit atau tahapan selesai tanpa pemicu konkret.

**Batas aktif:** hukum umum yang material bagi perceraian, pembuktian, verstek–verzet, banding, kasasi dan PK perdata/PA. Tahap 4 hanya mencakup kesaksian palsu di bawah sumpah; pemalsuan/manipulasi bukti dan penyertaan; batas sengketa perdata/pidana dan prejudicial geschil; pengaruh putusan pidana terhadap pembuktian perdata; PK karena kebohongan/tipu muslihat/bukti palsu; pelaporan, kebutuhan bukti, daluwarsa, perlindungan saksi; serta KDRT dalam perceraian. Bedakan rezim KUHP/KUHAP lama dan baru, aturan peralihan/tanggal perbuatan dan tindakan acara, UU penyesuaian serta aturan khusus. Tidak memperluas ke pidana umum, penuntutan/PK pidana secara umum, kompetensi, biaya, pengasuhan mandiri, atau perkara lain. Jangan memindahkan fakta, identitas atau strategi perkara privat.

## Roadmap

### Tahap 1 — Fondasi
Selesai: mandat, struktur, format, pemetaan kebutuhan. Hasil: AGENTS, INDEX, FORMAT, BACKLOG.

### Tahap 2 — Pengisian pengetahuan prioritas
- [x] 2.1 Pemanggilan/pemberitahuan, relaas, penerima pengganti.
- [x] 2.2 Verstek–Verzet, eksepsi, pencabutan, biaya.
- [x] 2.3 Persidangan elektronik.
- [x] 2.4 [Pembuktian](kb/topics/acara-perdata/pembuktian.md).
  - [x] 2.4.a Beban pembuktian.
  - [x] 2.4.b [Kesaksian](kb/topics/acara-perdata/kesaksian.md): kompetensi, sumpah, de auditu, persangkaan, keluarga dan pembanding; keterbatasan naskah primer lama tercatat.
  - [x] 2.4.c [Bukti surat dan pengakuan](kb/topics/acara-perdata/bukti-surat-pengakuan.md): akta, kewenangan, asli/salinan, pembuktian lawan, pengakuan utuh dan status.
  - [x] 2.4.d [Bukti elektronik](kb/topics/acara-perdata/bukti-elektronik.md): UU ITE, MK, integritas/perolehan, pencocokan, akses, bobot; konsolidasi 2.4.
- [x] 2.5 [Perkawinan/perceraian](kb/topics/keluarga/perceraian.md).
  - [x] 2.5.a [Alasan perceraian](kb/topics/keluarga/alasan-perceraian.md), unsur, pembuktian, syiqaq dan nafkah sebagai alasan.
  - [x] 2.5.b [Nafkah dan akibat perceraian](kb/topics/keluarga/nafkah-akibat-perceraian.md).
  - [x] 2.5.c [Mediasi](kb/topics/keluarga/mediasi.md), kesepakatan sebagian.
  - [x] 2.5.d [Anak dan hadhanah](kb/topics/keluarga/hadhanah.md), akses dan konsolidasi.
- [x] 2.6 [Upaya hukum](kb/topics/acara-perdata/upaya-hukum.md): [Banding](kb/topics/acara-perdata/banding.md), [Kasasi](kb/topics/acara-perdata/kasasi.md), ruang, alasan, tenggang, prosedur elektronik dan amar.
- [x] 2.7 [Putusan pembanding dan koreksi pertimbangan](kb/topics/acara-perdata/penalaran-putusan.md): pembanding lintas tingkat, audit banding, kontraargumentasi dan batas otoritas; kandidat primer tambahan bukan prasyarat cakupan saat ini.
- [x] 2.8 Konsolidasi cakupan aktif: BACKLOG, surat kuasa, katalog dan jalur prioritas; tidak ada file identik. Audit setiap fragmen sumber bukan syarat penutupan.

### Tahap 3 — Uji dan integrasi
- [x] 3.1 [Uji retrieval relaas lokal](kb/TESTS.md): tujuh skenario lulus dalam cakupan.
- [x] 3.2 [Uji drafting hipotetis, pembuktian, kasasi](kb/TESTS.md#drafting-tests-3-2): enam skenario, satu celah sumber ke 3.3.
- [x] 3.3 [Perbaikan dan uji ulang](kb/TESTS.md#correction-and-retest-3-3): Pasal 15 UU 20/1947 tersedia lokal; temuan material pengujian ditutup.
- [x] 3.4 [Panduan penggunaan repo Hukum](kb/USAGE.md): retrieval, drafting, eskalasi, privasi dan batas migrasi.
- [x] 3.5 [Serah terima cakupan migrasi](kb/USAGE.md#handoff-3-5); penghubungan/penghapusan materi lama repo 4135 tidak dilakukan dan memerlukan otorisasi tersendiri.

- [x] 3.6.a Administrasi banding elektronik: tenggang, pembayaran, inzage (sumber dan sintesis lokal).
- [x] 3.6.b Lengkapi kekurangan material: syiqaq, BW 1320/1337–1338 dan mediasi; perluasan profesi advokat dan aturan lokal spesifik ditunda.
- [x] 3.6.c Pembanding material dan batas MA 935/938 serta doktrin Al-Muhadzab; tidak mensyaratkan seluruh kandidat primer.
- [x] 3.6.d [Uji kecukupan pengembangan pertama](kb/TESTS.md#first-development-acceptance): cukup untuk hukum umum dalam cakupan aktif; bukan kesetaraan semua penelitian lama. Integrasi dan pembersihan konsumen dilakukan terpisah dengan otorisasi pengguna.

- [x] 3.7.a Lengkapi sumber prosedur kasasi elektronik, formil, inzage dan biaya.
- [x] 3.7.b Sintesis kesalahan hukum, audit putusan banding, drafting memori/kontra dan amar.
- [x] 3.7.c Putusan pembanding kasasi yang material dan batas penerapan.
- [x] 3.7.d [Uji retrieval/drafting, INDEX dan penutupan](kb/TESTS.md#cassation-acceptance-3-7).

### Tahap 4 — Irisan perdata–pidana (terbatas)
- [x] 4.1 Norma temporal, kesaksian palsu di bawah sumpah, pemalsuan/manipulasi bukti, penyertaan/menyuruh dan kesalahan.
- [x] 4.2 Batas sengketa, pemeriksaan paralel dan prejudicial geschil; akibat putusan pidana terhadap pembuktian/perkara perdata.
- [x] 4.3 PK perdata/PA karena kebohongan, tipu muslihat atau bukti palsu; pembeda novum, syarat, tenggang dan prosedur.
- [x] 4.4 Pelaporan, kebutuhan pembuktian, daluwarsa dan perlindungan saksi/korban; KUHAP lama/baru menurut peralihan.
- [x] 4.5 KDRT dan pembuktian perceraian; norma khusus, akibat dan batas penerapan.
- [x] 4.6 [Integrasi lintas topik, putusan pembanding material, uji retrieval/drafting lokal dan penutupan](kb/TESTS.md#acceptance-4-lintas-perdata-pidana). Pengayaan di luar cakupan ditunda.

Kriteria: norma, sumber lokal, batas penerapan dan penalaran cukup untuk tujuan cakupan; bukan kelengkapan PDF atau transkripsi seluruh hukum. Uji mandiri sebelum integrasi. Katalog hasil aktual hanya di INDEX; riwayat perubahan di Git.
