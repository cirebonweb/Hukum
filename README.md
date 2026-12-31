# Hukum — AI Only

purpose: basis pengetahuan hukum Indonesia mandiri untuk AI.
state: maintenance; pengembangan awal dan irisan perdata–pidana selesai dalam batas cakupan.
active_task: audit dokumentasi AI Only bertahap atas mandat pengguna; Tahap 1 topics selesai (33/33), Tahap 2A–2J sources selesai (61/61), Tahap 3A–3D decisions selesai (14/14); total 108/108 dokumen. Tahap 3: 14 commit terverifikasi readback identik, ekstrak/anchor lama utuh (0 penghapusan), 34 tautan/locator tambahan valid; snapshot awal a8be96908d601c8f626366282fe84844f568bac2, akhir decisions 6f969cb5026bb8935d797706d511c3e87e054a7a. Tahap aktif: Tahap 4 integrasi dan regresi akhir; uji routing README/AGENTS/INDEX/REGISTER/USAGE, hubungan topics–sources–decisions, locator, hierarki, temporalitas, batas validasi, pertanyaan representatif dan konsistensi TESTS. Bukan audit ulang seluruh sumber primer. Prioritas utama: selesaikan integrasi pengetahuan yang ada, termasuk pemeriksaan seluruh tautan/anchor lintas dokumen, ketepatan semantik locator, regresi retrieval representatif, sinkronisasi TESTS dan perbaikan material; commit dan readback sebelum menutup audit. Setelah itu kembali ke maintenance tanpa antrean audit wajib. Mandat susulan pengguna (prioritas rendah): [pelengkapan hukum keluarga](kb/BACKLOG.md#family-law-extension-low-priority), mulai hanya setelah integrasi utama cukup dan terverifikasi; bukan cakupan aktual atau penghalang penutupan audit.
audience: AI; manusia berinteraksi melalui percakapan.

## Navigasi

| Intent | Entry point | Load |
|---|---|---|
| Jawab isu hukum | [INDEX](kb/INDEX.md) → topik → locator sumber/putusan | sesuai isu |
| Cari instrumen/putusan | [REGISTER](kb/REGISTER.md) → file → locator | sesuai identitas |
| Integrasi repo perkara | [USAGE](kb/USAGE.md) | jika integrasi |
| Bangun/ubah KB | [AGENTS](AGENTS.md) → [FORMAT](kb/FORMAT.md) | sesuai tugas |
| Uji/regresi | [TESTS](kb/TESTS.md) | jika validasi material |
| Riset historis/kandidat/susulan | [BACKLOG](kb/BACKLOG.md) | jika relevan |
| PDF asli | [Arsip Drive](AGENTS.md#pdf-archive) | jika material |
| Intervensi teknis manusia | `Pending.md` (jika ada) | jika terhambat |

AGENTS adalah kontrak operasional kanonis. INDEX adalah katalog isu dan batas pengetahuan aktual. REGISTER adalah inventaris identitas dokumen, bukan penilaian kecukupan hukum. Git adalah riwayat perubahan.

## Cakupan dan pemeliharaan

- Prioritas: HIR (Jawa/Madura), PA dan perdata; RBg hanya bila material.
- Fokus: perceraian, pembuktian, verstek–verzet, banding, kasasi, PK perdata/PA.
- Irisan pidana: kesaksian palsu, pemalsuan/manipulasi bukti, penyertaan, hubungan pemeriksaan perdata–pidana/prejudicial geschil, efek putusan pidana, PK karena tipu muslihat/bukti palsu, pelaporan, daluwarsa, perlindungan saksi, KDRT. Uji KUHP/KUHAP lama/baru, peralihan, tanggal perbuatan/tindakan acara dan norma khusus.
- Bukan perluasan mandiri ke pidana umum, penuntutan/PK pidana umum, kompetensi, biaya atau pengasuhan tanpa kebutuhan material baru. Materi terkait yang sudah tersimpan tetap dapat digunakan.
- Target: retrieval lokal tanpa riset eksternal rutin untuk cakupan memadai; sumber resmi diprioritaskan, sumber kredibel lain dan sintesis AI sah sesuai AGENTS.
- Batas penerimaan: [kasasi](kb/TESTS.md#cassation-acceptance-3-7), [lintas perdata–pidana](kb/TESTS.md#acceptance-4-lintas-perdata-pidana); uji sebelumnya bukan jaminan seluruh hukum.
- Repo Hukum publik menyimpan hukum umum; repo perkara menyimpan fakta, identitas, strategi dan drafting privat. Jangan mencampur atau mengubah repo perkara tanpa mandat.

Eksekusi, commit, verifikasi dan lanjutkan sesuai AGENTS. Jangan menjadikan riwayat pengembangan, jumlah dokumen, metadata atau PDF sebagai penghalang pemakaian pengetahuan yang cukup.
