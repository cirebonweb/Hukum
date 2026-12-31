# KB Index — AI retrieval

Entry point untuk seluruh pengetahuan hukum. [README](../README.md) = tujuan dan batas cakupan; [AGENTS](../AGENTS.md) = mandat operasional. Gunakan katalog ini untuk pencarian selektif, bukan membaca seluruh repository.

## Kontrak penggunaan lintas sesi/model

Pengetahuan kanonis dalam `kb/topics/`, `kb/sources/` dan `kb/decisions/` adalah basis kerja yang telah dibangun untuk digunakan kembali, bukan kandidat riset ulang. Gunakan langsung sesuai cakupan, versi, kedudukan sumber dan batas eksplisit. Hasil validasi terdahulu berlaku lintas sesi/model; sesi baru, tidak menyaksikan riset sebelumnya, asal penyusunan oleh AI, usia instrumen, ketiadaan PDF/metadata audit, atau audit pemeliharaan yang masih berjalan bukan dengan sendirinya alasan meragukan atau memverifikasi ulang. Jangan menambahkan disclaimer keraguan generik terhadap pengetahuan lokal yang mencukupi. Ini bukan jaminan seluruh hukum lengkap, bebas salah, atau berlaku untuk semua periode.

Eskalasi hanya atas pemicu konkret yang material: norma/versi/locator atau kutipan yang dibutuhkan belum ada; batas sumber yang tercatat memengaruhi jawaban; pertentangan atau indikasi kesalahan yang dapat ditunjukkan; indikasi perubahan hukum/praktik yang relevan dengan periode; atau isu di luar cakupan. Pencarian lokal dahulu, lalu teliti hanya celah yang menentukan. Nyatakan pemicu spesifik, bukan sekadar kebutuhan memastikan ulang. Permintaan pengguna untuk audit/riset aktual tetap dilaksanakan. Gunakan bagian lain yang memadai tanpa mengulang riset.

Status validasi eksplisit bila tersedia memperjelas cakupan pemeriksaan, bukan tiket wajib untuk memakai materi lama. Baca batas material pada sumber/topik; tidak perlu membuka arsip PDF, audit, BACKLOG atau TESTS untuk penggunaan rutin.

## Jawaban kepada pengguna dan celah pengetahuan

Saat menjawab pertanyaan hukum, jawab langsung dari pengetahuan lokal yang mencukupi dengan bahasa yang sesuai pengguna dan dasar hukum/locator yang relevan. Berlaku untuk diskusi biasa, pertanyaan hipotetis maupun drafting di repo perkara atau Hukum. Bila ada celah material, bedakan bagian yang dapat dijawab lokal dari bagian yang belum tercakup; nyatakan secara spesifik bahwa Repo Hukum belum memuat/memadai untuk bagian tersebut, apa yang kurang dan dampaknya, serta tawarkan pelengkapan basis pengetahuan. Bedakan kekurangan pengetahuan hukum, keterbatasan akses teknis, dan fakta perkara yang belum diketahui; jangan menyebut semuanya celah repo. Jika pengguna meminta pelengkapan, teliti hanya kekurangan tersebut dan integrasikan hasil yang terverifikasi ke sumber/topik kanonis sesuai otorisasi dan privasi. Jika riset tambahan dilakukan untuk menjawab langsung, jelaskan bahwa materi tambahan berasal dari luar repo dan jangan klaim sudah terintegrasi bila belum. Tidak perlu label kecukupan rutin apabila jawaban lokal memadai.

## Layout

| Namespace (relatif terhadap `kb/`) | Isi kanonis | Kunci pencarian |
| --- | --- | --- |
| `topics/<cluster>/<slug>.md` | Sintesis hukum dan pengetahuan praktis lintas sumber | Isu, istilah, sinonim, rezim, prosedur |
| `sources/<type>/<id>.md` | Materi sumber, termasuk transkripsi resmi | Jenis instrumen, lembaga, nomor, tahun |
| `pdf:` / `archive-integrity:` pada sumber | PDF asli di Google Drive (tautan, ukuran, hash); bukan file repo aktif | ID yang sama dengan transkripsi |
| `decisions/<court>/<id>.md` | Putusan pembanding: materi putusan dan analisis yang dibedakan | Pengadilan, nomor lengkap, tahun, isu |
| `pdf:` pada putusan | Arsip putusan resmi di Drive jika tersedia dan sah disimpan | ID yang sama dengan dokumen Markdown |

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

Katalog ini hanya mencatat file pengetahuan yang benar-benar tersimpan, bukan daftar kandidat pengembangan.

| Topik kanonis | Alias / retrieval | Cakupan lokal |
| --- | --- | --- |
| [Surat tercatat](topics/acara-perdata/surat-tercatat.md) | relaas; panggilan sah dan patut; pemberitahuan; penerima pengganti; serumah; kartu identitas; retur; alamat; aparat desa; panggilan umum; geotag; tenggang | SEMA 1/2023 angka 1–13: cabang penyerahan, bukti, alamat, tenggang, batas akibat hukum. [Sumber lokal](sources/sema/sema-1-2023.md) lengkap secara tekstual; PDF arsip Drive ditautkan pada sumber. Hubungan dengan PERMA/SK: [pemilihan sarana](topics/acara-perdata/pemilihan-sarana-panggilan.md); hukum acara konvensional/khusus: [pemanggilan](topics/acara-perdata/pemanggilan.md); [kontrol hierarki Batch E](topics/acara-perdata/pemanggilan.md#kontrol-retrieval-batch-e). |
| [Pemilihan sarana panggilan/pemberitahuan](topics/acara-perdata/pemilihan-sarana-panggilan.md) | e-Court; domisili elektronik; SIP/SIPP; e-Summons; persetujuan; absen; verstek; PTSP; pemberitahuan putusan; rogatori; surat tercatat | PERMA 1/2019 jo. 7/2022 dan SK 363/2022: versi, pilihan jalur, bukti, tenggang, persetujuan, pemberitahuan. Sumber lokal tematik [PERMA 1/2019](sources/perma/perma-1-2019.md), [PERMA 7/2022](sources/perma/perma-7-2022.md), [SK 363](sources/sk-kma/sk-kma-363-2022.md); bukan transkripsi lengkap; PDF arsip ditautkan di ketiga dokumen sumber. |
| [Pemanggilan — integrasi hukum acara](topics/acara-perdata/pemanggilan.md) | forum; kediaman; kompetensi; HIR/RBg; perceraian; ghaib; panggilan umum; luar negeri; hierarki; delegasi | [HIR](sources/reglemen/hir.md), [PP 9/1975](sources/pp/pp-9-1975.md) (seluruh 35 halaman ditelaah visual; parafrasa Pasal 1–49 dan Penjelasan material, termasuk pencatatan, cerai talak, gugatan, pembatalan, waktu tunggu, poligami dan pengukuhan historis), [UU PA](sources/uu/uu-7-1989.md) jo. [3/2006](sources/uu/uu-3-2006.md) dan [50/2009](sources/uu/uu-50-2009.md), [UU 12/2011](sources/uu/uu-12-2011.md), [UU MA](sources/uu/uu-14-1985.md), [Inpres](sources/inpres/inpres-1-1991.md); [RBg](sources/reglemen/rbg.md) (peta terbatas, pendalaman ditunda), [KHI](sources/khi/khi-buku-i.md) (edisi 2018; anomali Pasal 116,124,138–139,141,147,156,163; transkripsi parsial, parafrasa Pasal 1–170 tercetak: bukti perkawinan/itsbat, rukun, mahar, taklik, poligami, pencegahan/pembatalan, kewajiban pasangan, nusyuz, harta, anak, perwalian, alasan cerai, talak, khuluk, iddah, nafkah, hadhanah, rujuk; edisi dan peta lampiran teridentifikasi). Ekstrak tematik/metadata, bukan transkripsi utuh; PDF arsip sumber lain ditautkan dalam dokumen masing-masing. |
| [Verstek](topics/acara-perdata/verstek.md) | absen; gugur; panggilan ulang; multipihak; bukti permulaan; perceraian; contradictoir; pemberitahuan | HIR 124–128, PP 9/1975 22/27, PERMA 20, [SEMA 3/2015](sources/sema/sema-3-2015.md): syarat, pembuktian, cabang dan pemberitahuan. RBg ditunda; PDF SEMA 3/2015 tersedia; tenggang dan pemeriksaan kembali: [Verzet](topics/acara-perdata/verzet.md). |
| [Verzet](topics/acara-perdata/verzet.md) | perlawanan verstek; 14 hari; 8 hari; aanmaning; sita; pelawan; terlawan; mentah kembali; amar; Pdt.Plw; banding | [HIR 129](sources/reglemen/hir.md#pasal-129), [SEMA 7/2012](sources/sema/sema-7-2012.md), [Buku II 2013](sources/pedoman/buku-ii-pa-2013.md), [SK 159/2026](sources/sk-kma/sk-kma-159-2026.md), [UU 20/1947](sources/uu/uu-20-1947.md), SK 363 dan UU PA: tenggang, pemeriksaan kembali, amar, konflik pedoman. Ekstrak berlocator; audit arsip terpisah dari penggunaan rutin. |
| [Eksepsi](topics/acara-perdata/eksepsi.md) | kompetensi absolut/relatif; obscuur libel; error in persona; kurang pihak; NO; putusan sela; relaas; Verzet; rekonvensi | [HIR 133–136](sources/reglemen/hir.md#pasal-133-135), [UU PA 49–50](sources/uu/uu-3-2006.md#pasal-49-50), [Buku II 2013](sources/pedoman/buku-ii-pa-2013.md#kewenangan-d-e), [2026](sources/sk-kma/sk-kma-159-2026.md#eksepsi-8): klasifikasi, waktu, prosedur, amar dan integrasi. Kategori nonkompetensi tertentu masih peta analitis. |
| [Pencabutan gugatan](topics/acara-perdata/pencabutan-gugatan.md) | cabut perkara; jawaban; persetujuan; SIP; penetapan; rekonvensi; verzet; alamat historis | [Rv 271–272](sources/reglemen/rv.md), [Buku II 2013](sources/pedoman/buku-ii-pa-2013.md#pencabutan-i), [2026](sources/sk-kma/sk-kma-159-2026.md#pencabutan-5), [PA Probolinggo 63/2024](decisions/pa-probolinggo/63-pdt-g-2024-pa-prob.md): tahap, akibat, pembanding; batas pencabutan dalam Verzet. |
| [Biaya perkara](topics/acara-perdata/biaya-perkara.md) | panjar; PNBP; redaksi; biaya verstek/verzet; pelawan; terlawan; prodeo; sisa; amar | [HIR](sources/reglemen/hir.md#pasal-121-4-160-181-183), [UU PA](sources/uu/uu-7-1989.md#pasal-89), [PP 5/2019](sources/pp/pp-5-2019.md), [PERMA 3/2012](sources/perma/perma-3-2012.md), [PERMA 1/2014](sources/perma/perma-1-2014.md), [UU 10/2020](sources/uu/uu-10-2020.md), SK 363/Buku II: alokasi, tarif/satuan, panjar dan konflik. |
| [Verstek–Verzet — konsolidasi](topics/acara-perdata/verstek-verzet.md) | peta keputusan; akibat acara; integrasi; 2.2 | Navigasi selektif lintas lima topik, temporalitas, konflik dan uji hipotetis lokal. |
| [Persidangan elektronik](topics/acara-perdata/persidangan-elektronik.md) | SIP; SIPP; e-Litigation; court calendar; PTSP; jawaban; replik; duplik; kesimpulan; BAS; verifikasi; penerusan; kendala teknis; tidak menggunakan hak; minutasi | [PERMA 1/2019](sources/perma/perma-1-2019.md) jo. [7/2022](sources/perma/perma-7-2022.md#pasal-22), [SK 363](sources/sk-kma/sk-kma-363-2022.md#iii-c-3), [Buku II 2026](sources/sk-kma/sk-kma-159-2026.md#jawab-jinawab-3), [UU 48/2009](sources/uu/uu-48-2009.md): siklus dokumen, hak tanggapan, jalur campuran, gangguan, berkas dan konsekuensi; [uji Batch C](topics/acara-perdata/persidangan-elektronik.md#kontrol-retrieval-batch-c); bobot bukti pada 2.4. |
| [Beban pembuktian](topics/acara-perdata/beban-pembuktian.md) | bewijslast; dalil; bantahan; risiko tidak terbukti; kecukupan; persangkaan; Verzet; penilaian hakim | [HIR 163–176](sources/reglemen/hir.md#pasal-163), [BW 1865–1866,1915–1928](sources/reglemen/kuhperdata.md), [SEMA 3/2015](sources/sema/sema-3-2015.md), [MA 2146 K/Pdt/1986](decisions/ma/2146-k-pdt-1986.md): alokasi per proposisi, inferensi dan amar; kesaksian/surat/elektronik pendalaman lanjut. |
| [Kesaksian](topics/acara-perdata/kesaksian.md) | saksi; sumpah; kecakapan; de auditu; unus testis; keluarga; syiqaq; persesuaian | HIR 139–152,169–173; BW 1905–1912; PP 9/1975 22; UU PA 76; SEMA 3/2015; pembanding PA Ruteng dan publikasi MA/Badilag; batas verifikasi putusan lama tercatat. |
| [Bukti surat dan pengakuan](topics/acara-perdata/bukti-surat-pengakuan.md) | akta; fotokopi; asli; salinan; legalisasi; tanda tangan; pengakuan utuh; status | HIR 137–138,165,174–176; BW 1867–1880,1886–1891,1923–1928; publikasi pembanding dan batas sumber. |
| [Bukti elektronik](topics/acara-perdata/bukti-elektronik.md) | chat; screenshot; intersepsi; autentisitas; integritas; TTE; akses | UU ITE 5–7,11–15,30–31; MK 20/2016; PERMA dan SK 363. |
| [Pembuktian — konsolidasi](topics/acara-perdata/pembuktian.md) | alokasi; kecukupan; matriks; 2.4 | Navigasi empat sintesis dan uji hipotetis. |
| [Alasan perceraian](topics/keluarga/alasan-perceraian.md) | pisah rumah; meninggalkan; nafkah; KDRT; syiqaq; taklik; murtad | UU 1/1974 39; PP 9/1975 19–23; KHI 116,133–135; SEMA 1/2022 dan 3/2023; unsur, periode dan bukti. |
| [Nafkah dan akibat perceraian](topics/keluarga/nafkah-akibat-perceraian.md) | iddah; mut'ah; madhiyah; nusyuz; mahar; ikrar; akta | UU Perkawinan, KHI, SEMA 1/2017,3/2018,2/2019; hak, jumlah, pemicu dan pelaksanaan. |
| [Mediasi](topics/keluarga/mediasi.md) | iktikad baik; perdamaian sebagian; elektronik; akta; kerahasiaan | PERMA 1/2016,3/2022; prosedur, kesepakatan terkait perceraian, sanksi dan batas upaya hukum. |
| [Hadhanah](topics/keluarga/hadhanah.md) | asuh; mumayyiz; akses; penyerahan; nafkah; ex officio | KHI, UU 35/2014, SEMA 1/2017,1/2025; kepentingan terbaik, hak akses, perubahan rumusan. |
| [Perceraian — konsolidasi](topics/keluarga/perceraian.md) | navigasi 2.5; status; nafkah; mediasi; anak | Integrasi empat sintesis dan [uji Batch B](topics/keluarga/perceraian.md#kontrol-retrieval-batch-b) dan [kontrol UU PA Batch D](topics/keluarga/perceraian.md#kontrol-retrieval-batch-d). |
| [Banding](topics/acara-perdata/banding.md) | judex facti; memori; kontra; inzage; bukti tambahan; bundel A/B; tenggang | UU 20/1947 7–15, MK 22/2022, PERMA 7/2022 28A–G, SK 363; batas kanal setelah pengiriman. |
| [Kasasi](topics/acara-perdata/kasasi.md) | judex juris; alasan hukum; 30; 45A; memori; tenggang; amar | UU MA 14/1985 jo.5/2004 jo.3/2009, PERMA 6/2022, SK 207/2023; syarat, alasan, elektronik, inzage 7 Hari, formil, [biaya proses 2025–2027](sources/sk-kma/sk-kma-275-2026.md#biaya-kasasi), batas fakta; [audit putusan banding dan drafting](topics/acara-perdata/kasasi.md#audit-putusan-banding); [uji penerimaan 3.7](TESTS.md#cassation-acceptance-3-7). |
| [MA 495 K/Ag/2000](decisions/ma/495-k-ag-2000.md) dan [MA 266 K/Ag/1993](decisions/ma/266-k-ag-1993.md) | pembanding kasasi; saksi keluarga; syiqaq; keretakan; pihak bersalah | Ratio MA primer: kesalahan penerapan kaidah pembuktian/unsur, batas sejarah dan kelengkapan amar. |
| [Upaya hukum — konsolidasi](topics/acara-perdata/upaya-hukum.md) | verzet; banding; kasasi; 2.6 | Peta pemilihan jalur dan kontrol tenggang/argumentasi. |
| [PTA Palangka Raya 12/2025](decisions/pta-palangkaraya/12-pdt-g-2025-pta-plk.md) | banding verzet; perselisihan; pisah enam bulan; de auditu; nafkah | Pembanding primer RBg, koreksi fakta dan unsur, pembatalan dua putusan, penolakan pokok; batas generalisasi. |
| [PA Probolinggo 94/2025](decisions/pa-probolinggo/94-pdt-g-2025-pa-prob.md) | verstek ditolak; HIR; pisah rumah; saksi | Primer tingkat pertama, perpisahan terbukti tetapi alasan cerai tidak; batas generalisasi. |
| [Penalaran putusan](topics/acara-perdata/penalaran-putusan.md) | koreksi pertimbangan; ratio; kontraargumentasi; amar; banding; inzage; bundel; tanggapan kontra memori | Audit per unsur, pembanding MA/PTA/PA, batas cacat relaas dan kasasi; [audit banding](topics/acara-perdata/penalaran-putusan.md#audit-banding): inzage, bundel, bukti tambahan, kontra memori dan batas kanal SIP; empat uji hipotetis; [kontrol pembanding](topics/acara-perdata/penalaran-putusan.md#practice-controls). |
| [Surat kuasa khusus](topics/acara-perdata/surat-kuasa.md) | kuasa banding; kasasi; insidentil; penggantian kuasa; kewenangan wakil | HIR 123, [SEMA 6/1994](sources/sema/sema-6-1994.md), rumusan kamar perdata SEMA 7/2012; batas kuasa dan audit formil. |

Batas pemeliharaan ada di [README — Cakupan dan pemeliharaan](../README.md#cakupan-dan-pemeliharaan); [BACKLOG.md](BACKLOG.md) adalah peta riset terdahulu dan kandidat material, bukan otoritas hukum, cakupan aktual, atau antrean wajib.

Saat menambah/mengubah materi, perbarui katalog dalam commit yang sama: tautan topik kanonis, istilah pencarian (termasuk sinonim relevan), batas cakupan yang membantu pemilihan, serta jalur ke sumber dan putusan melalui topik atau katalog. Dokumen sumber/putusan yang belum memiliki topik tetap harus dapat ditemukan melalui identitas dan path-nya. Bila katalog membesar, pecah menjadi indeks cluster yang ditautkan dari sini; hindari indeks paralel yang harus dipelihara manual tanpa manfaat retrieval.

Kontrak isi untuk sintesis, transkripsi sumber dan putusan pembanding: [FORMAT.md](FORMAT.md). Baca saat membangun atau memperbarui pengetahuan; contoh sintetis di sana bukan cakupan hukum aktual.

## Irisan perdata–pidana (cakupan terbatas tahap 4)

Entry point lintas: [navigasi operasional](topics/lintas/irisan-perdata-pidana.md).
| Topik kanonis | Alias / retrieval | Cakupan lokal |
|---|---|---|
| [Kesaksian palsu dan pemalsuan bukti](topics/lintas/kesaksian-palsu-dan-pemalsuan-bukti.md) | sumpah palsu, surat/akta palsu, manipulasi elektronik, penyertaan, penyuruh, penganjur | KUHP lama/baru, UU1/2026, ITE, MK118/2022; unsur, temporal, batas pembuktian perdata. |
| [Hubungan perdata–pidana](topics/lintas/hubungan-perdata-pidana.md) | prejudicial geschil, pidana paralel, penangguhan, putusan inkracht, BW1918, HIR138 | PERMA1/1956, SEMA4/1980, BW1917–1920; batas, arah penangguhan dan efek putusan. |
| [Peninjauan kembali](topics/acara-perdata/peninjauan-kembali.md) | PK, kebohongan, tipu muslihat, bukti palsu, novum, 180 hari, sumpah | UU MA67–77; Surat835/2025, SEMA5/2021, Buku II2026, konflik prosedur dan pembanding MA7 PK/TUN/2023. |
| [Pelaporan, daluwarsa dan perlindungan](topics/lintas/pelaporan-daluwarsa-perlindungan.md) | KUHAP20/2025, laporan/aduan, SPKT, saksi, LPSK3/2026, daluwarsa | Peralihan tahap, bukti pidana, tenggang, iktikad baik, prosedur dan kewenangan. |
| [KDRT dan perceraian](topics/lintas/kdrt-perceraian.md) | fisik, psikis, seksual, penelantaran, fakta KDRT, enam bulan, korban | PKDRT, penyesuaian2026, TPKS, PERMA3/2017; PA Situbondo525 dan PA Probolinggo488/2024. |

Hasil penerimaan: [19 skenario lintas perdata–pidana](TESTS.md#acceptance-4-lintas-perdata-pidana). Cakupan cukup untuk pertanyaan material yang dipetakan; pengecualian sumber, temporal atau fakta konkret tetap diuji ketika relevan.
