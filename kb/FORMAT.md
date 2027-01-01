# KB Format — content contract

Konvensi fleksibel, bukan template atau prosedur wajib. [AGENTS](../AGENTS.md) mengatur operasi. Bahasa, format, notasi, struktur dan granularitas bebas menurut manfaat retrieval; Markdown UTF-8 adalah default yang kompatibel dengan infrastruktur saat ini.

## Shared conventions

Identitas/path/locator stabil; simpan isi material pada lokasi kanonis. `topics/` = sintesis; `sources/` = substansi dan provenance sumber; `decisions/` = putusan pembanding. Tidak wajib tiga file per isu, satu file per sumber, field kosong, placeholder atau direktori tambahan. Sumber boleh terintegrasi pada topik bila cukup. Provenance material: identitas, asal yang dapat ditelusuri, locator, versi/temporalitas, sifat/otoritas dan batas pemeriksaan.

## Topic — `topics/<cluster>/<slug>.md`

Pengetahuan siap diterapkan: isu/scope, unsur, syarat, pengecualian, prosedur/tenggang, pembuktian, akibat/amar, relasi norma/putusan, interpretasi/kontraargumentasi material; dasar dekat proposisi. Bedakan norma, praktik dan inferensi AI. Utamakan jawaban inti; perluas sesuai kompleksitas.

## Source — `sources/<type>/<id>.md`

Substansi material + locator + provenance + versi/status/periode + cakupan pemeriksaan. Parafrasa atau ekstrak selektif sah; kutipan persis wajib mempertahankan teks, ejaan/penomoran dan membedakan koreksi/OCR. Jangan menyatakan sintesis sebagai konsolidasi resmi atau ekstrak parsial sebagai lengkap. Sumber nonresmi/berhak cipta: atribusi, kutipan sah dan sintesis orisinal. PDF opsional ([arsip](../AGENTS.md#pdf-archive)); identitas/edisi/locator, tautan dan ukuran/hash yang benar-benar terverifikasi bila relevan.

## Decision — `decisions/<court>/<id>.md`

Identitas pengadilan, nomor, tanggal/tingkat, asal/kualitas sumber; konteks, fakta/dalil material, ratio, amar, status (jika diketahui dan berpengaruh); relevansi, pembeda dan batas. Pisahkan putusan vs analisis AI. Pembanding kredibel cukup untuk klaim terbatas; jangan mengarang ratio, amar atau finalitas. Minimalkan data pribadi.

## Validasi yang diwariskan lintas sesi

Simpan cakupan, tanggal/metode dan hasil pemeriksaan material; label opsional (verified-for-scope / partial / limited; local-sufficient / limited). Bedakan pembacaan teks, kolasi visual, identitas biner dan autentikasi. Jangan menaikkan status tanpa bukti; jangan ulang validasi yang cukup karena format/model berubah.

## Acceptance — material checks

Uji substansi, provenance, versi, relasi, path/locator, privasi dan retrieval representatif yang terdampak. Simpan hasil material untuk reuse; commit dan readback. Tidak wajib checklist terpisah, kolasi penuh atau audit massal.

## Retrieval granularity

Heading/anchor stabil dan spesifik; anchor = identitas semantik, rentang baris = locator operasional khusus snapshot (bukan rujukan permanen); pertahankan rujukan masuk saat mengubah struktur. Alias jika membantu; tabel, notasi, narasi atau peta hanya bila menambah nilai. Hindari duplikasi norma dan kontrol editorial yang mengulang isi tanpa fungsi retrieval. Pecah/gabung bila manfaat nyata, bukan ukuran atau migrasi mekanis. Sinkronkan [INDEX](INDEX.md) bila isu/locator berubah, [REGISTER](REGISTER.md) bila path sumber/putusan berubah. Git = histori; TESTS/BACKLOG = hasil validasi dan kandidat material, load on demand.
