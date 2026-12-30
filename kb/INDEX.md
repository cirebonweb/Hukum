# KB Index — AI retrieval

Entry point untuk seluruh pengetahuan hukum. [README](../README.md) = tujuan dan roadmap; [AGENTS](../AGENTS.md) = mandat operasional. Gunakan katalog ini untuk pencarian selektif, bukan membaca seluruh repository.

## Layout

| Namespace (relatif terhadap `kb/`) | Isi kanonis | Kunci pencarian |
| --- | --- | --- |
| `topics/<cluster>/<slug>.md` | Sintesis hukum dan pengetahuan praktis lintas sumber | Isu, istilah, sinonim, rezim, prosedur |
| `sources/<type>/<id>.md` | Materi sumber, termasuk transkripsi resmi | Jenis instrumen, lembaga, nomor, tahun |
| `sources/<type>/<id>.pdf` | Dokumen sumber asli bila tersedia dan sah disimpan | ID yang sama dengan transkripsi |
| `decisions/<court>/<id>.md` | Putusan pembanding: materi putusan dan analisis yang dibedakan | Pengadilan, nomor lengkap, tahun, isu |
| `decisions/<court>/<id>.pdf` | Salinan putusan resmi bila tersedia dan sah disimpan | ID yang sama dengan dokumen Markdown |

Pola path di atas adalah namespace, bukan klaim bahwa file sudah ada. Buat direktori hanya ketika ada materi substantif untuk disimpan. Tidak perlu placeholder, template kosong, atau README per folder.

### Placement

- `topics/`: cluster mengikuti kelompok persoalan, bukan batas yurisdiksi yang kaku. Kandidat awal: `acara-perdata`, `perdata`, `keluarga`, `acara-pidana`, `pidana`, `lintas`. Tambah atau pecah cluster ketika volume atau retrieval membutuhkannya. Peradilan agama dapat dirujuk dari topik prosedural dan materiil tanpa menduplikasi seluruh bidang.
- `sources/`: kelompokkan menurut jenis, misalnya `uu`, `perma`, `sema`, `literatur`; perluas sesuai sumber nyata. Satu identitas sumber kanonis dipakai oleh semua topik. Simpan versi historis yang diperlukan tanpa menimpa versi lain.
- `decisions/`: kelompokkan menurut pengadilan/lembaga; satu putusan kanonis per nomor lengkap dan pengadilan. Putusan pengujian norma dapat dirujuk dari topik maupun sumber terkait tanpa salinan ganda.
- ID/path pendek, stabil, unik dan mudah dicari (ASCII kebab-case jika memungkinkan); normalisasi nomor dokumen tanpa menghilangkan identitas unik. Identitas resmi dalam isi tetap asli. Satu topik lintas bidang punya satu lokasi kanonis; tautkan dari topik/cluster lain. Jika pindah atau pecah file, perbarui seluruh rujukan terkait.

## Retrieval protocol

1. Rumuskan isu hukum, rezim, tahap dan periode; cocokkan istilah/sinonim dengan katalog. Untuk topik majemuk, telusuri beberapa entri yang relevan.
2. Buka sintesis topik yang ditemukan. Ikuti rujukan silang hanya jika menambah substansi yang dibutuhkan. Jangan memuat seluruh folder, daftar putusan atau PDF sekaligus.
3. Ambil norma, kutipan persis atau pertimbangan melalui sumber/putusan lokal yang dirujuk, dengan locator spesifik. Tautan asal eksternal adalah provenance, bukan jalur default retrieval.
4. Jika katalog tidak menjawab, cari dalam tree repository, nama file dan isi Markdown (termasuk nomor instrumen, istilah hukum dan sinonim); gunakan listing/tree dan pembacaan langsung bila fasilitas code search tidak tersedia. Ketiadaan entri bukan bukti bahwa suatu norma tidak ada.
5. Jika setelah penelusuran lokal masih terdapat celah yang material atau indikasi perubahan, ikuti ketentuan riset tambahan di AGENTS. Jangan menyimpulkan bahwa cakupan sudah lengkap hanya karena katalog tersedia.

Alur utama: **isu → topik → sumber/putusan lokal → penerapan**. Untuk pencarian berdasarkan nomor dokumen, akses langsung sumber/putusan lalu ikuti hubungan ke topik yang relevan.

## Catalog — actual coverage

Katalog ini hanya mencatat file pengetahuan yang benar-benar tersimpan, bukan daftar target roadmap.

| Topik kanonis | Alias / retrieval | Cakupan lokal |
| --- | --- | --- |
| [Surat tercatat](topics/acara-perdata/surat-tercatat.md) | relaas; panggilan sah dan patut; pemberitahuan; penerima pengganti; serumah; kartu identitas; retur; alamat; aparat desa; panggilan umum; geotag; tenggang | SEMA 1/2023 angka 1–13: cabang penyerahan, bukti, alamat, tenggang, batas akibat hukum. [Sumber lokal](sources/sema/sema-1-2023.md) lengkap secara tekstual; PDF asli belum tersimpan. Hubungan dengan PERMA/SK: [pemilihan sarana](topics/acara-perdata/pemilihan-sarana-panggilan.md); hukum acara konvensional/khusus masih dikembangkan. |
| [Pemilihan sarana panggilan/pemberitahuan](topics/acara-perdata/pemilihan-sarana-panggilan.md) | e-Court; domisili elektronik; SIP/SIPP; e-Summons; persetujuan; absen; verstek; PTSP; pemberitahuan putusan; rogatori; surat tercatat | PERMA 1/2019 jo. 7/2022 dan SK 363/2022: versi, pilihan jalur, bukti, tenggang, persetujuan, pemberitahuan. Sumber lokal tematik [PERMA 1/2019](sources/perma/perma-1-2019.md), [PERMA 7/2022](sources/perma/perma-7-2022.md), [SK 363](sources/sk-kma/sk-kma-363-2022.md); bukan transkripsi lengkap, PDF belum tersimpan. |

Target pengisian ada di [README — Roadmap](../README.md#roadmap); [BACKLOG.md](BACKLOG.md) memetakan topik, sumber awal dan prioritas dari riset terdahulu untuk tahap 2, bukan otoritas hukum atau cakupan aktual.

Saat menambah/mengubah materi, perbarui katalog dalam commit yang sama: tautan topik kanonis, istilah pencarian (termasuk sinonim relevan), batas cakupan yang membantu pemilihan, serta jalur ke sumber dan putusan melalui topik atau katalog. Dokumen sumber/putusan yang belum memiliki topik tetap harus dapat ditemukan melalui identitas dan path-nya. Bila katalog membesar, pecah menjadi indeks cluster yang ditautkan dari sini; hindari indeks paralel yang harus dipelihara manual tanpa manfaat retrieval.

Kontrak isi untuk sintesis, transkripsi sumber dan putusan pembanding: [FORMAT.md](FORMAT.md). Baca saat membangun atau memperbarui pengetahuan; contoh sintetis di sana bukan cakupan hukum aktual.
