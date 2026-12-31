# Hukum — AI Only

purpose: basis pengetahuan hukum Indonesia mandiri untuk AI.
state: maintenance; pengembangan awal dan irisan perdata–pidana selesai dalam batas cakupan.
active_task: audit dokumentasi AI Only bertahap atas mandat pengguna; Tahap 1 topics selesai (33/33); Tahap 2A–2J sources selesai (61/61; total 94/108). Tahap 2J: tujuh sumber tersisa ditambah kontrol retrieval terpisah tanpa penghapusan teks/anchor; tujuh commit terverifikasi readback identik, 66 tautan/locator tambahan diperiksa tanpa kegagalan, REGISTER memuat 61 sources dan 14 decisions. Snapshot awal 042aee77da44735a65bef30c4e1bb9101d38e9eb, akhir sources f54059bbfc60352ca600a275fb51a3f0033a5fb3. Tahap aktif berikutnya: Tahap 3 audit 14 decisions (0/14), pisahkan dalil, fakta material, pertimbangan penentu, amar, analisis, provenance, temporalitas dan batas generalisasi; kemudian integrasi. Bukan audit ulang seluruh sumber primer. Setelah selesai kembali ke maintenance tanpa antrean wajib.
audience: AI; manusia berinteraksi melalui percakapan.

## Navigasi

| Intent | Entry point | Load |
|---|---|---|
| Jawab isu hukum | [INDEX](kb/INDEX.md) → topik → locator sumber/putusan | sesuai isu |
| Cari instrumen/putusan | [REGISTER](kb/REGISTER.md) → file → locator | sesuai identitas |
| Integrasi repo perkara | [USAGE](kb/USAGE.md) | jika integrasi |
| Bangun/ubah KB | [AGENTS](AGENTS.md) → [FORMAT](kb/FORMAT.md) | sesuai tugas |
| Uji/regresi | [TESTS](kb/TESTS.md) | jika validasi material |
| Riset historis/kandidat | [BACKLOG](kb/BACKLOG.md) | jika relevan |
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
