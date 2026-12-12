# K-L02 | Bukti pembelajaran dan protokol uji

Muhammad Orkhan · Tim 02 · [Modul](../topics/01-ai-learning/01-knowledge/01-01-02-k-l02.qmd) · [Deck publik](https://vescentongit.github.io/kipp-students/portfolio/UAS/deck-k-l02.html) · [Sumber slide](https://github.com/vescentongit/kipp-students/blob/597e7878464dfec0cddf6fa46582419f2897453d/portfolio/UAS/deck-k-l02.qmd) · [Sumber paper](https://github.com/vescentongit/kipp-students/blob/597e7878464dfec0cddf6fa46582419f2897453d/portfolio/UAS/paper-k-l02.qmd)

## Manfaat dan batas bukti untuk paper TAIDA (Desire)

Pilih K-L02 saat kamu bisa mengikuti contoh Bayes tetapi bingung menentukan penyebut pada soal baru. Dalam latihan 15 menit, kamu menghasilkan satu catatan kesalahan yang bisa diperiksa teman. Jawaban 8/10 dan 8/100 sama-sama keliru, tetapi langkah perbaikannya berbeda. Untuk 8/10, balik pertanyaannya. Untuk 8/100, keluarkan 74 komponen yang tidak ditandai. Keduanya menyisakan 8 dari 26. Kamu bisa menguji alasanmu tanpa akun AI dengan mengganti syarat menjadi “tidak ditandai”.

Pada 6 Desember 2026, skor empat peserta luar tim dalam [uji alur ringkas C-L01, tabel U01–U04](https://github.com/azral1962/kipp-triune-academic-commons/blob/2c7ec02b197aed5cd8f33539a2b49ed754b1fbe5/topics/01-ai-learning/04-case-studies/01-04-01-c-l01.qmd#proses-pengujian-dan-data) naik dari rata-rata 3 menjadi 7,5/10. Dua peserta memenuhi semua kriteria. Skor akhir kritik chatbot hanya 1, 1, 0, 1 dari maksimum 2. Waktu yang sempit dapat memengaruhi hasil. Menyalin koreksi AI juga bisa menyamarkan kekeliruan. Karena itu, tulis alasan sendiri lalu periksa dengan tabel. Sampel kecil dan beberapa artefak digunakan bersama. Efek tersendiri K-L02 serta daya ingat jangka panjang masih belum diketahui.

## Uji khusus K-L02 | Belum dijalankan

Gunakan sesi terpisah dari asesmen C-L01. Rekrut minimal dua mahasiswa di luar Tim 01–02 yang memahami persentase. Minta persetujuan sukarela dan izinkan berhenti kapan saja. Catat kode acak, tanggal dan SHA modul. Jangan simpan identitas atau isi percakapan pribadi. Pengamat memegang kunci dan memberikan satu formulir pada satu waktu.

1. **Tes awal (5 menit).** Berikan A kepada peserta pertama, B kepada peserta kedua. Lanjutkan bergantian. Kumpulkan jawaban tanpa membahasnya.
2. **Latihan (15 + 5 menit).** Gunakan hanya K-L02, termasuk kritik simulasi. Catat waktu aktual, kapan kunci dibuka, langkah yang membingungkan dan bantuan. Jika peserta macet, tanyakan “Bagian mana yang perlu dibaca ulang?” Catat bantuan substantif sebagai pengerjaan terbimbing.
3. **Tes akhir (5 menit).** Tukar formulir. Kedua tes dikerjakan tanpa modul, teman, AI atau kunci. Kalkulator sederhana boleh pada keduanya. Jangan memberikan petunjuk saat tes.
4. **Dialog (3 menit).** Tanyakan “Bagaimana kamu memilih penyebut?” dan “Bagian mana yang akan kamu ubah?” Catat parafrasa anonim, konfirmasikan kepada peserta, baru bahas kesalahan. Minta peserta menyebut strategi berikutnya.

### Lembar peserta

**A · Surel.** Dari 100 surel, 20 adalah spam. Filter menandai 75% spam dan 25% surel biasa. Chatbot menyatakan bahwa 75% surel yang ditandai adalah spam. Pada kotak masuk lain, 40 dari 100 surel adalah spam dengan kinerja filter yang sama.

**B · Buku.** Dari 100 buku, 40 rusak. Pemindai menandai 50% buku rusak dan 25% buku utuh. Chatbot menyatakan bahwa 50% buku yang ditandai rusak. Di rak lain, 20 dari 100 buku rusak dengan kinerja pemindai yang sama.

Untuk formulir yang diberikan, target berarti spam atau rusak. Catat keyakinan rendah, sedang atau tinggi per butir.

1. Pada kelompok pertama, berapa peluang sebuah benda yang ditandai termasuk target? Tuliskan kelompok pembanding dan rincian anggotanya.
2. Periksa klaim chatbot. Pertanyaan apa yang dijawab persentase itu? Jelaskan siapa yang terlewat.
3. Hitung ulang peluang pada kelompok kedua dan jelaskan mengapa hasilnya berubah.

<details>
<summary>Kunci pengamat dan keputusan revisi</summary>

| Butir | A | B | Dua indikator, masing-masing 1 poin |
| --- | --- | --- | --- |
| 1 | 15/(15+20) = 42,86% | 20/(20+15) = 57,14% | Nilai benar dan penyebut dijelaskan sebagai semua yang ditandai beserta kedua jumlahnya |
| 2 | 75% dari spam ditandai, 20 surel biasa ikut ditandai | 50% dari buku rusak ditandai, 15 buku utuh ikut ditandai | Arah terbalik diidentifikasi dan kelompok non-target yang ditandai disebut |
| 3 | 30/(30+15) = 66,67%, naik | 10/(10+20) = 33,33%, turun | Nilai baru benar dan perubahan dijelaskan lewat proporsi awal target pada kinerja alat tetap |

Terima pecahan ekuivalen atau pembulatan tepat. Beri 0 untuk indikator salah atau kosong. Pisahkan keyakinan dari skor. Tandai arah terbalik, seluruh populasi, tanda keliru terabaikan atau proporsi awal diabaikan berdasarkan alasan tertulis. Jika alasan kosong, catat “belum dapat ditentukan”.

Target lokal per peserta ialah minimal 5/6 pada tes akhir dengan butir 1 dan 2 penuh tanpa bantuan. Laporkan skor awal, akhir, selisih dan jumlah yang mencapai target dari seluruh peserta. Skor tinggi sejak awal menunjukkan pemeliharaan bila tetap tinggi. Jangan menyimpulkan peningkatan dari skor akhir saja. Bila salah satu dari dua peserta pertama gagal, telusuri butir yang gagal, revisi petunjuk terkait dan uji ulang dengan peserta baru. Formulir belum dikalibrasi.

</details>

### Lembar pencatatan kosong

| Kode, tanggal, SHA, urutan | Skor tiap butir awal → akhir, selisih total | Keyakinan dan miskonsepsi | Menit, bantuan, kendala | Saran, keputusan dan alasan | Sebelum → sesudah, commit, uji ulang |
| --- | --- | --- | --- | --- | --- |

## Jejak review sampai 12 Desember 2026

- **K-L01, Tim 01.** Pada 6 Desember Orkhan memeriksa 9/108 dan 40/135 lalu [mengusulkan agar peserta menjawab sebelum melihat kunci](https://github.com/azral1962/kipp-triune-academic-commons/pull/23#discussion_r4817041339). [Farrel menanggapi](https://github.com/azral1962/kipp-triune-academic-commons/pull/23#discussion_r4817378533). [Revisi 16966b5](https://github.com/azral1962/kipp-triune-academic-commons/commit/16966b5b0d18bb12a7e04586c320e4f1763c7905) melipat kedua kunci dan meminta kelompok penyebut pada soal kedua.
- **Pemeriksaan ulang 7 Desember.** [Orkhan mengonfirmasi perubahan](https://github.com/azral1962/kipp-triune-academic-commons/pull/23#pullrequestreview-6214436378) dan meminta audiens eksplisit, tautan bukti yang dapat dibuka serta catatan review. [Respons Rosianna](https://github.com/azral1962/kipp-triune-academic-commons/pull/23#issuecomment-7473675881) dan [revisi a6d3593](https://github.com/azral1962/kipp-triune-academic-commons/commit/a6d3593faf610b5c28be421b1950dd2dcebbac81) menunjukkan tambahan target pembaca, akses langsung ke transkrip S-L01 dan data C-L01 serta pengisian riwayat review melalui [#71](https://github.com/azral1962/kipp-triune-academic-commons/pull/71). Orkhan mengulas, penulis K-L01 dan tim menindaklanjuti.
- **K-L02.** [#53](https://github.com/azral1962/kipp-triune-academic-commons/pull/53) diajukan ambreluee untuk modul tulisan Orkhan. Permintaan ke Tim 03 belum mendapat komentar di PR. Revisi mandiri ini menambah diagnosis per penyebut, kritik chatbot dan dua tes pada versi yang sebelumnya hanya memberi latihan dan petunjuk observasi umum. Setelah ada review, tautkan komentar, keputusan beserta alasan, perubahan, SHA dan pemeriksaan ulang.
- **Karya bersama.** [#61](https://github.com/azral1962/kipp-triune-academic-commons/pull/61) memuat data C-L01. [Usulan sumber di #63](https://github.com/azral1962/kipp-triune-academic-commons/pull/63#discussion_r4819825286) berasal dari MOorrRRrr dan [diterapkan melalui #71](https://github.com/azral1962/kipp-triune-academic-commons/commit/7db754dc1f8bc8aeb3e3104d97e9fea6dd9f5e18). Penyusun awal Learning Path adalah Rosianna dan Winda.

Codex membantu merancang instrumen dan merangkum bukti. Penulis perlu meninjau draf dan menjalankan uji manusia sesuai [panduan mutu UAS](https://azral1962.github.io/kipp-uas-2026/chapters/04-penjaminan-mutu-dan-etika-ai.html).
