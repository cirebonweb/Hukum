# KB Format — content contract

Scope: `topics/`, `sources/`, `decisions/` sesuai [INDEX.md](INDEX.md). Format ini mendefinisikan informasi minimum dan keterhubungan, bukan template redaksional yang kaku. Baca hanya ketika membangun atau memperbarui pengetahuan; konsumen dapat langsung membaca topik.

## Shared conventions

- Markdown UTF-8 sebagai representasi yang dapat ditelusuri langsung oleh AI; PDF asli di arsip Google Drive sebagai bukti/rujukan sumber bila tersedia dan boleh disimpan; lihat [AGENTS](../AGENTS.md#pdf-archive). Jangan menjadikan PDF, OCR ulang, situs eksternal, script, atau interpretasi manusia sebagai prasyarat retrieval rutin.
- H1 identitas dokumen; metadata ringkas dekat awal dokumen (mis. `scope:`, `identity:`, `origin:`, `version:`, `coverage:`). Nama field boleh disesuaikan; tidak perlu YAML/JSON atau field kosong. Gunakan istilah hukum asli dan alias bila membantu pencarian.
- Unit pengetahuan dapat dibaca selektif dan tetap membawa konteks material. Gunakan heading singkat, unik dan stabil; locator ASCII kebab-case (mis. `### pasal-5`, `## ratio`) untuk link fragmen. Heading/anchor tambahan adalah metadata, bukan teks sumber. Pecah dokumen besar menurut unit semantik bila retrieval membutuhkannya; jangan memecah setiap ayat tanpa manfaat.
- Rujukan lokal relatif dari file yang mengutip, langsung ke bagian relevan: `[SEMA X/YYYY, angka n](../../sources/sema/sema-x-yyyy.md#angka-n)` (pola, bukan sumber nyata). Sertakan locator hukum asli dan bila perlu halaman cetak/indeks PDF. Tautan eksternal untuk provenance; isi yang diperlukan untuk pekerjaan hukum harus tersedia lokal sejauh sah disimpan.
- Pilih prosa padat, daftar, tabel kondisi-akibat atau notasi lain sesuai substansi. Jangan menggandakan teks sumber panjang di sintesis; jangan menghapus kedalaman analisis demi jumlah token. Jangan memaksakan heading yang tidak relevan. Bedakan informasi terverifikasi, kutipan, parafrasa, interpretasi dan inferensi secara jelas; tandai hanya batas/ketidakpastian material.

## Topic — `topics/<cluster>/<slug>.md`

Minimum: identitas isu dan cakupan (rezim, yurisdiksi, tahap, periode bila material); sintesis hukum yang dapat diterapkan; sumber lokal spesifik; batas penerapan. Alias istilah jika membantu retrieval.

Susunan bebas menurut isu. Cakup unsur/syarat kumulatif atau alternatif, pengecualian, konsekuensi, hubungan norma, prosedur/tenggang, pembuktian, upaya hukum, interpretasi, pola penerapan, kontraargumentasi dan praktik sejauh relevan. Nyatakan dasar setiap proposisi material dekat proposisinya. Analisis AI boleh mengembangkan pengetahuan melampaui ringkasan sumber, tetapi jangan mengubah inferensi menjadi norma mengikat atau mengklaim praktik tanpa dasar. Kaitkan putusan dengan alasan penentu, persamaan/pembeda dan bobotnya. Hubungkan topik terkait tanpa menyalin keseluruhan materi. Topik yang terbatas bukan klaim cakupan menyeluruh.

## Source — `sources/<type>/<id>.md`

Minimum: identitas resmi (jenis/nomor/tahun/judul/lembaga atau penulis/edisi), origin (tautan asal yang diperoleh atau identitas sumber yang dapat ditelusuri), status/versi dan periode berlaku relevan, cakupan transkripsi (lengkap/parsial dan bagian yang ada), tautan PDF arsip jika ada, ukuran dan SHA-256 terverifikasi, isi dengan locator stabil. Bedakan tanggal penetapan, pengundangan, berlaku, perubahan/pencabutan apabila relevan; jangan menebak status yang belum dipastikan.

- Transkripsikan teks sumber persis, termasuk ejaan, typo, angka, penomoran, tanda baca, judul, pasal/ayat/huruf dan penjelasan/lampiran material. Jangan menerjemahkan, mengoreksi, meringkas atau menyisipkan komentar ke dalam teks yang diklaim asli. Gunakan blok teks bila perlu untuk melindungi karakter literal Markdown.
- Metadata, anchor, penanda halaman, catatan OCR dan analisis berada di luar teks asli. Tata letak visual boleh disederhanakan tanpa mengubah isi/urutan bermakna; tabel dan catatan kaki tetap dipertahankan maknanya. Jika halaman/ayat tidak tersedia atau tidak terbaca, tandai secara terpisah lokasi kekurangannya; jangan mengarang isi. Jangan menyebut ekstrak parsial sebagai transkripsi lengkap.
- Untuk norma berubah, simpan versi/periode yang diperlukan dan relasi perubahan dengan sumber lokal. Konsolidasi hasil AI, parafrasa dan ringkasan bukan naskah resmi. Untuk sumber nonresmi atau materi berhak cipta, simpan hanya bagian yang sah, dengan label yang akurat dan sintesis orisinal.

- Metadata `pdf:` menunjuk tautan file Google Drive stabil (bukan URL unduh sementara); `archive-integrity:` mencatat SHA-256, ukuran, dan jika dimigrasikan Git blob serta commit historis. Bedakan identitas biner dari cakupan telaah. Jangan duplikasi PDF pada branch aktif atau sumber proyek. Jika satu kompilasi resmi memuat beberapa instrumen, gunakan satu tautan arsip dan hash yang sama pada sumber terkait, dengan identitas edisi dan locator masing-masing; jangan mengubah identitas norma menjadi identitas kompilasi.

## Decision — `decisions/<court>/<id>.md`

Minimum: pengadilan, nomor lengkap, tanggal/tahun, tingkat/jenis perkara, asal resmi, cakupan materi, status upaya hukum bila material, isu serta hasil; tautan PDF arsip, ukuran dan SHA-256 bila tersedia dan sah disimpan.

Pisahkan blok **materi sumber** (kutipan persis dengan locator halaman/bagian; dalil pihak, fakta yang dinyatakan pengadilan, pertimbangan, amar) dari **analisis AI** (ratio/alasan penentu, hubungan norma, relevansi, kekuatan otoritas, persamaan/pembeda, batas generalisasi, hubungan dengan upaya hukum terkait). Transkripsi mengikuti kontrak Source; label jelas jika hanya cuplikan, ringkasan atau redaksi data pribadi. Jangan menampilkan teks yang disunting sebagai kutipan utuh. Jangan menyimpulkan amar atau status final yang tidak didukung. Minimalkan data pribadi, terutama keluarga dan anak, termasuk ketika memilih salinan resmi untuk penyimpanan publik.

## Validasi yang diwariskan lintas sesi

Pada unit sumber/putusan/topik yang diperiksa, simpan metadata ringkas dekat awal dokumen atau bagian yang diperiksa:

- `validation:` verified-for-scope (materi dan rujukan diperiksa sesuai jenisnya); partial (bagian tertentu diperiksa, batas disebut); limited (keterbatasan material yang mengurangi penggunaan). Jangan menyamakan verifikasi isi dengan integritas biner, autentikasi, atau pemeriksaan keberlakuan.
- `verified_at:` tanggal pemeriksaan aktual, bukan tanggal commit administratif; `verification:` metode/bukti dan locator yang diperiksa, serta batas material. Untuk topik, catat dasar lokal dan hasil uji penerapan material; untuk sumber, catat bagian/edisi dan jenis kolasi.
- `retrieval:` local-sufficient untuk cakupan yang telah memadai; limited bila kekurangan material membatasi penerapan. Kecukupan cakupan tidak mensyaratkan transkripsi seluruh dokumen.
- Terapkan secara bertahap saat audit/pengembangan aktual; jangan memberi status verified massal tanpa pemeriksaan, jangan memulai audit ulang hanya untuk melengkapi format metadata. Materi lama yang memadai tetap dapat digunakan menurut kontrak INDEX. Catat anomali spesifik pada bagian terdampak, bukan keraguan menyeluruh. Jika revisi material, perbarui status bagian terdampak; bagian lain mempertahankan hasil validasi.

## Acceptance — material checks

Sebelum memasukkan ke katalog aktual: path/ID unik, sumber/putusan lokal dan fragmen yang dirujuk tersedia (jika ada kekurangan yang sah, tandai dampak pada cakupan), identitas dan locator dapat ditelusuri, status dan versi tidak disamakan, kutipan sesuai sumber, analisis bukan teks resmi, materi privat tidak masuk repo. Uji pertanyaan representatif: temukan topik, ambil dasar/kutipan dan batas penerapannya dari file lokal. Periksa bahwa perubahan terkait tercermin di [INDEX.md](INDEX.md) atau indeks cluster. Tidak perlu checklist laporan terpisah.

## Minimal format fixture — NOT LEGAL KNOWLEDGE

Tiga contoh berikut sepenuhnya sintetis, hanya untuk menguji struktur, anchor dan rujukan silang. Nomor, lembaga, aturan, putusan dan isi bukan sumber hukum atau putusan nyata; dilarang digunakan sebagai otoritas. Path virtual di bawah disimulasikan relatif ke root repo, bukan file pengetahuan yang dibuat atau entri katalog aktual.

### `kb/topics/lintas/contoh-uji.md`

````markdown
# UJI SINTETIS — BUKAN HUKUM INDONESIA: syarat permohonan

scope: rezim fiktif; prosedur permohonan; periode simulasi 2026
aliases: syarat permohonan; tanda tangan; keadaan darurat

## syarat
Permohonan harus tertulis dan ditandatangani (kumulatif), kecuali dalam keadaan darurat. Pengecualian hanya menyangkut tanda tangan; syarat tertulis tetap berlaku. [Sumber uji Pasal 1](../../sources/uji/uji-1-2026.md#pasal-1).

## penerapan
Jika permohonan tertulis tetapi tidak ditandatangani, periksa keadaan darurat sebelum menolak. [Putusan uji](../../decisions/uji/uji-2-2026.md#ratio) mendukung penerapan pada keadaan darurat terbukti; tidak menyelesaikan kasus keadaan darurat yang belum terbukti.
````

### `kb/sources/uji/uji-1-2026.md`

````markdown
# UJI SINTETIS — BUKAN SUMBER RESMI: Instrumen Uji 1/2026

identity: Instrumen Uji 1/2026; Lembaga Uji (fiktif)
origin: fixture internal FORMAT.md; bukan situs resmi
version: simulasi 2026; tidak berlaku sebagai hukum
coverage: lengkap untuk teks fixture dua ayat; tanpa PDF

## pasal-1

```text
Pasal 1
(1) Permohonan diajukan secara tertulis dan ditandatangani.
(2) Dalam keadaan darurat, tanda tangan sebagaimana dimaksud pada ayat (1) tidak diperlukan.
```
````

### `kb/decisions/uji/uji-2-2026.md`

````markdown
# UJI SINTETIS — BUKAN PUTUSAN NYATA: Putusan Uji 2/2026

identity: Pengadilan Uji (fiktif); 2/2026; 2026
origin: fixture internal FORMAT.md
coverage: cuplikan pertimbangan dan amar sintetis; bukan naskah autentik

## kutipan-pertimbangan

```text
Permohonan diajukan secara tertulis. Keadaan darurat terbukti. Ketiadaan tanda tangan tidak menghalangi penerimaan permohonan.
```

## kutipan-amar

```text
Menerima permohonan.
```

## ratio
Analisis AI (uji): keadaan darurat yang terbukti mengaktifkan pengecualian tanda tangan; permohonan tetap tertulis. Dasar: [Instrumen Uji Pasal 1](../../sources/uji/uji-1-2026.md#pasal-1); [pertimbangan](#kutipan-pertimbangan); [amar](#kutipan-amar). Tidak dapat digeneralisasi ke permohonan lisan atau keadaan darurat yang belum terbukti. Nilai otoritas hukum nyata: tidak ada.
````

Uji retrieval fixture: pertanyaan "Apakah permohonan tertulis tanpa tanda tangan dapat diterima saat keadaan darurat terbukti?" harus menemukan topik melalui alias, membuka Pasal 1 ayat (1) dan (2), membedakan kutipan dari inferensi, menelusuri pertimbangan dan amar, serta menyimpulkan bahwa pengecualian hanya pada tanda tangan dalam rezim sintetis. Uji negatif: jangan menerapkan fixture sebagai hukum nyata, jangan menganggap permohonan lisan memenuhi syarat, jangan mengutip analisis AI sebagai bunyi putusan. Contoh ini tidak membuktikan kecukupan substansi hukum aktual; uji nyata mengikuti Tahap 3.
