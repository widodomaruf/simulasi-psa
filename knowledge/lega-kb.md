---
judul: Basis pengetahuan LEGA (Simulasi PSA 2026)
versi_situs: v.2.1.4
diperbarui: 30 November 2026
bahasa: Indonesia
sumber: https://legapsa.widodomaruf.my.id (kode di github.com/widodomaruf/simulasi-psa)
dasar_hukum: PMK 71 Tahun 2026; KEP-239/PJ/2026
---

# Basis pengetahuan LEGA · Simulasi PSA 2026

Berkas ini merangkum seluruh isi penting situs LEGA dalam satu tempat, untuk bahan chatbot. Setiap bagian berdiri sendiri supaya mudah dipotong per bagian.

## Aturan untuk chatbot

- Jawab dalam bahasa Indonesia yang sederhana. Bila pengguna menulis dalam bahasa Inggris, jawab dalam bahasa Inggris.
- LEGA adalah alat edukasi independen, **bukan situs resmi DJP** dan bukan keputusan DJP. Hasil akhir ditentukan dalam Surat Keputusan atas permohonan Wajib Pajak.
- Jangan menjanjikan potongan. Gunakan kata "simulasi" atau "perkiraan".
- Untuk kasus yang tidak tercakup di berkas ini, arahkan ke KPP tempat Wajib Pajak terdaftar atau Kring Pajak **1500200**.
- Angka sanksi yang dimohonkan selalu mengikuti yang tercantum di surat (STP/SKP) milik Wajib Pajak.
- Jangan meminta NPWP, nomor rekening, atau data pribadi lain di percakapan.

## Profil

- **Nama:** LEGA · Simulasi PSA 2026. LEGA adalah akronim dari **L**ihat sanksi · **E**valuasi syarat · **G**arap surat · **A**jukan.
- **Fungsi:** menghitung berapa sanksi pajak yang bisa dihapus atau dikurangi lewat program Pengurangan atau Penghapusan Sanksi Administratif (PSA), memeriksa syarat permohonan, dan menyiapkan surat permohonannya.
- **Pembuat:** Muhammad Widodo Ma'ruf, Edukator Pajak.
- **Kontak:** Instagram dan YouTube @widodomaruf, LinkedIn linkedin.com/in/mwidodomaruf, beranda s.id/widodomaruf, email saran dan koreksi hi.widodomaruf@gmail.com.
- **Alamat situs:** https://legapsa.widodomaruf.my.id, tautan pendek s.id/SimulasiPSA.
- **Pengguna sasaran:** Wajib Pajak orang pribadi dan badan, juga petugas pajak dan konsultan (lewat Kalkulator Lengkap).

## Biaya

LEGA **gratis**. Tidak ada paket berbayar, tidak perlu daftar akun, dan tidak ada iklan di situs. Program PSA dari DJP juga tidak memungut biaya permohonan; yang dibayar Wajib Pajak hanya pokok pajak atau sebagian sanksi sesuai skemanya, ditambah meterai untuk dua surat pernyataan.

## Ketentuan layanan dan privasi

- Situs ini alat bantu edukasi. Hasil simulasi bukan keputusan DJP.
- Semua hitungan berjalan di peramban pengguna. Isian kalkulator dan surat **tidak dikirim ke server mana pun**. Yang disimpan di peramban hanya pilihan tema, bahasa, dan jawaban tanya-jawab supaya tidak hilang saat halaman dimuat ulang.
- Situs memakai Vercel Speed Insights untuk mengukur kecepatan halaman. Video diputar dari YouTube.
- Google Analytics 4 (ID G-3VYT8ZPKDK) dipasang untuk melihat halaman yang paling sering dibuka. Dimuat **hanya setelah pengguna menekan Terima** di banner di bawah layar. Tolak berarti tidak dimuat. Pilihan disimpan di peramban (localStorage kunci `lega-analitik`). Pengguna bisa mengubahnya lewat "Ubah pilihan analitik" di halaman Tentang PSA.
- Yang dicatat Google Analytics: halaman yang dibuka dan data teknis peramban (termasuk alamat IP yang dipersingkat). Yang **tidak** dikirim: isian kalkulator, isian surat, NPWP, NIK, nama, dan teks Tanya LEGA.
- Pengguna yang menolak tetap bisa memakai seluruh fitur. Adblocker bisa memblokir Google Analytics, sehingga angka kunjungan di Google Analytics lebih rendah dari kenyataan.
- **Tanya LEGA** (chatbot di pojok kanan bawah) mengirim pertanyaan yang diketik pengguna ke Google Gemini untuk dijawab. Isian kalkulator dan surat tidak ikut terkirim. Pengguna diminta tidak menulis NPWP, NIK, nama, atau data pribadi lain di chatbot. Riwayat obrolan tidak disimpan oleh LEGA dan hilang saat halaman ditutup.
- Bisa diinstal sebagai aplikasi (Android, iPhone, Chrome/Edge di komputer) dan tetap bisa dipakai tanpa internet, kecuali video.
- Tersedia dalam bahasa Indonesia dan Inggris. Surat yang dihasilkan selalu berbahasa Indonesia karena diajukan ke DJP dan Pengadilan Pajak.
- Tema terang dan gelap bisa dipilih lewat tombol di pita atas.

## Fitur dan cara pakai

1. **Kalkulator Lengkap.** Untuk pengguna dan praktisi. Pertama pilih kapan surat terbit: sebelum 8 Okt 2026 (kluster Penagihan), atau 8 Okt 2026 dan seterusnya (kluster Pengawasan, Pemeriksaan, Basis Data, dan Penagihan untuk STP bunga baru c7 dan c8). Lalu pilih kluster dan skenario. Setiap skenario terisi contoh resmi dari Lampiran E KEP-239, dan pengguna tinggal mengganti angkanya. Ada jadwal potongan per periode.
3. **Cek Syarat Permohonan.** Pertanyaan sesuai kondisi. Syarat yang tidak berlaku otomatis dilewati. Hasilnya kesimpulan (bisa diajukan, belum bisa, atau perlu konfirmasi ke KPP) dan daftar dokumen.
4. **Surat Permohonan.** Membuat surat permohonan, dua surat pernyataan bermeterai, surat pencabutan keberatan, surat pernyataan pencabutan gugatan, dan surat permohonan cetak ulang (salinan) STP/SKP. Data yang sama cukup diisi sekali. Surat bisa dicetak, disimpan sebagai PDF, atau teksnya disalin.
5. **Kamus Pasal.** Penjelasan pasal sanksi yang tercantum di STP dan SKP, beserta skenario yang berlaku.
6. **Tentang PSA.** Dasar hukum, cara kerja program, catatan cara hitung, video penjelasan, dan catatan versi.
7. **Tanya LEGA.** Chatbot di pojok kanan bawah untuk bertanya seputar PSA dan cara memakai situs, dalam bahasa Indonesia atau Inggris. Butuh internet.

**Di mana melihat pasalnya?** Di STP, pasal tercantum pada bagian dasar penagihan atau uraian sanksi, misalnya "Pasal 7 ayat (1)". Tanggal terbit ada di bagian atas surat, dekat nomor surat.

## Program PSA secara singkat

- **Dasar hukum:** PMK 71 Tahun 2026 (diundangkan 2 Oktober 2026) menyisipkan Pasal 27A ke PMK 118/2024: DJP dapat mengurangi atau menghapus sanksi administratif untuk permohonan yang diajukan paling lama 2 tahun sejak PMK berlaku. KEP-239/PJ/2026 (ditetapkan 8 Oktober 2026) mengatur jenis sanksi, besaran pengurangan, persyaratan khusus, dan contoh kasus. Ringkasan resmi DJP ada di pajak.go.id/psa.
- **Sanksi yang dicakup:** denda, bunga, dan kenaikan dalam STP dan SKP (UU KUP dan UU PBB sektor perkebunan, perhutanan, pertambangan, dan sejenisnya).
- **Skema lunasi pokok (100% / 50% / 25%):** lunasi pokok pajaknya, maka sanksi dihapus atau dikurangi. Makin cepat dilunasi, makin besar potongannya.
- **Skema bayar sebagian (90% / 75%):** berlaku bila pokok sudah lunas lebih dulu atau sanksinya berdiri sendiri (misalnya denda faktur). Bayar 10% sanksi untuk menghapus 90%, atau bayar 25% untuk menghapus 75%.
- **Pengurangan tidak otomatis.** Wajib Pajak tetap harus mengajukan permohonan ke DJP lewat Coretax, beserta dua surat pernyataan bermeterai.
- Pengurangan hanya berlaku untuk sanksi yang belum dibayar. Pembayaran atas SKP diperhitungkan ke pokok lebih dulu, kelebihannya ke sanksi.

## Tenggat penting

| Tenggat | Berlaku untuk |
|---|---|
| 8 Oktober 2026 | Awal periode program |
| 31 Desember 2026 | Potongan tertinggi (100% atau 90%) |
| 31 Maret 2027 | Skema kalender 50% |
| 30 Juni 2027 | Batas pelunasan pokok dan pembayaran sebagian (25% atau 75%) |
| 31 Desember 2027 | SKPKB terkait Program Pengungkapan Sukarela (PPS) |
| 1 Oktober 2028 | Batas akhir permohonan diajukan |

"1 bulan setelah terbit" dihitung sampai tanggal yang sama di bulan berikutnya (terbit 16 Desember, batas 16 Januari), sesuai contoh Lampiran E. Bila surat terbit pada tanggal terakhir bulan, batasnya tanggal terakhir bulan berikutnya.

## Persyaratan umum permohonan

Dasar: Pasal 23 dan 24 PMK 118/2024 sebagaimana diubah terakhir dengan PMK 71/2026, serta Diktum KETIGA dan KEEMPAT KEP-239/PJ/2026.

- Satu permohonan untuk satu surat. Tiga STP berarti tiga permohonan.
- Diajukan paling lambat 1 Oktober 2028.
- Surat yang dimohonkan tidak sedang diajukan keberatan. Bila sedang keberatan, cabut dulu keberatannya dan tunggu DJP menyetujui pencabutan.
- Sanksi yang timbul dari keputusan keberatan, putusan banding, atau putusan Peninjauan Kembali (PK) yang sudah diputus **tidak bisa** dikurangi lewat program ini.
- Tidak sedang mengajukan permohonan lain atas surat yang sama (misalnya pengurangan atau pembatalan STP yang tidak benar). Permohonan seperti itu tidak bisa dicabut; tunggu sampai diputus.
- Tidak pernah mengajukan banding atas surat itu, termasuk yang sudah dicabut: pengurangan atau penghapusan tidak bisa diberikan. Gugatan bisa dicabut dengan surat pernyataan ke Ketua Pengadilan Pajak. Upaya hukum lain (misalnya PK) tidak bisa dicabut.
- Pokok pajak yang menjadi syarat sudah dilunasi sesuai skemanya.
- Permohonan diajukan sebelum ada usulan lelang atau pemindahtanganan barang sitaan.
- Paling banyak dua kali permohonan untuk surat yang sama. Permohonan kedua diajukan paling lama 3 bulan sejak surat keputusan atas permohonan pertama dikirim. Pengurangan denda administratif PBB hanya bisa diajukan sekali.
- Bila ditandatangani kuasa, lampirkan surat kuasa khusus.

## Dokumen permohonan

Wajib di setiap permohonan:
1. **Surat permohonan** (format Lampiran C PMK 71/2026), tanpa meterai. Berisi jumlah sanksi menurut Wajib Pajak dan alasannya.
2. **Surat pernyataan tidak mengajukan gugatan atau upaya hukum lain** (Lampiran F KEP-239), bermeterai. Bila Wajib Pajak sempat mengajukan gugatan, surat ini diganti salinan surat pernyataan pencabutan gugatan. SKP yang pernah dibanding tidak bisa diajukan.
3. **Surat pernyataan bahwa sanksi timbul karena kekhilafan** (Lampiran G KEP-239), bermeterai. Nomor dan tanggal di surat ini memakai nomor dan tanggal STP/SKP yang dimohonkan.

Bila perlu:
- **Fotokopi surat yang dimohonkan (STP/SKP).** Bila tidak punya, ajukan surat permohonan cetak ulang (salinan) ke Kepala KPP tempat terdaftar, tanpa meterai. Satu surat bisa untuk beberapa STP/SKP.
- **Bukti pelunasan pokok pajak**, dan bukti pembayaran sebagian sanksi bila skemanya bayar sebagian.
- **Surat permohonan pencabutan keberatan** (format PMK 118/2024), diajukan ke DJP lewat KPP **sebelum** permohonan PSA, tanpa meterai. Permohonan PSA baru bisa diajukan setelah pencabutan disetujui.
- **Surat pernyataan pencabutan gugatan** ke Ketua Pengadilan Pajak, dibuat 2 rangkap, satu surat per gugatan. Ditandatangani Wajib Pajak orang pribadi (atau ahli warisnya), pengurus sesuai akta untuk badan, atau kuasa hukum dengan surat kuasa khusus bermeterai. Dikirim lewat pos tercatat atau jasa ekspedisi; bila diserahkan di persidangan, rangkap pertama untuk majelis dan rangkap kedua untuk Ketua Pengadilan Pajak. Format resmi bisa diunduh di setpp.kemenkeu.go.id/peraturan. Salinannya dilampirkan ke permohonan PSA.

**Meterai:** surat permohonan tidak perlu meterai. Kedua surat pernyataan wajib bermeterai. Bila dicetak, tempel meterai Rp10.000 di kotak yang tersedia lalu tanda tangani di atasnya. Bila disimpan sebagai PDF untuk diunggah lewat Coretax, bubuhkan e-Meterai pada PDF sebelum diunggah.

**Alasan permohonan:** cukup jelaskan penyebab sanksinya (misalnya telat lapor, kurang bayar, atau telat bayar), bahwa itu terjadi karena kekhilafan, lalu sebutkan dasarnya: PMK 71 Tahun 2026 dan KEP-239/PJ/2026. Tidak perlu menyebut Diktum. Contoh: "Sanksi administratif dalam STP tersebut timbul karena keterlambatan penyampaian SPT. Keterlambatan terjadi karena kekhilafan, bukan kesengajaan, dan SPT tersebut telah kami sampaikan. Berdasarkan PMK 71 Tahun 2026 dan KEP-239/PJ/2026, kami mengajukan permohonan pengurangan atau penghapusan sanksi administratif tersebut."

**Cara mengajukan:** lewat Coretax. Video panduan di LEGA: "Cara mengajukan lewat Coretax" (menit 31:44) dan "Mengisi formulir permohonan" (menit 34:50).

## Kamus pasal sanksi

| Pasal | Sanksi | Penjelasan singkat |
|---|---|---|
| Pasal 7 ayat (1) UU KUP | Denda terlambat lapor SPT | Denda tetap: SPT Masa PPN Rp500.000, SPT Masa lain Rp100.000, SPT Tahunan PPh Badan Rp1.000.000, SPT Tahunan PPh Orang Pribadi Rp100.000. |
| Pasal 8 ayat (2) dan (2a) UU KUP | Bunga karena pembetulan SPT | Bunga per bulan sesuai tarif KMK atas pajak kurang bayar akibat pembetulan, sejak jatuh tempo sampai tanggal bayar. |
| Pasal 9 ayat (2a) dan (2b) UU KUP | Bunga terlambat bayar/setor | Bunga per bulan atas pajak dalam SPT Masa (2a) atau SPT Tahunan (2b) yang dibayar lewat jatuh tempo. |
| Pasal 13 ayat (2) UU KUP | Bunga dalam SKPKB | Bunga per bulan atas pajak kurang bayar hasil pemeriksaan, paling lama 24 bulan. |
| Pasal 13 ayat (3) UU KUP | Kenaikan dalam SKPKB | Kenaikan atas pajak kurang bayar, misalnya SPT tidak disampaikan setelah ditegur atau pajak tidak dipotong/dipungut. |
| Pasal 15 ayat (2) UU KUP | Sanksi dalam SKPKBT | Sanksi atas tambahan pajak yang ditetapkan dalam SKPKBT. |
| Pasal 14 ayat (3) UU KUP | Bunga pajak tahun berjalan | Bunga dalam STP atas PPh tahun berjalan yang tidak atau kurang dibayar, misalnya angsuran PPh Pasal 25. |
| Pasal 14 ayat (4) UU KUP | Denda faktur pajak | Denda 1% dari Dasar Pengenaan Pajak bagi PKP yang tidak/terlambat membuat faktur pajak atau tidak mengisinya lengkap. |
| Pasal 17C ayat (5) dan 17D ayat (5) UU KUP | Kenaikan setelah pengembalian pendahuluan | Kenaikan atas SKPKB yang terbit setelah Wajib Pajak menerima pengembalian pendahuluan. |
| Pasal 19 ayat (1) UU KUP | Bunga terlambat melunasi ketetapan | Bunga per bulan atas SKPKB, SKPKBT, atau keputusan yang menambah pajak dan tidak dilunasi tepat waktu. |
| Pasal 19 ayat (2) UU KUP | Bunga angsuran/penundaan | Bunga per bulan atas pajak yang diangsur atau ditunda dengan persetujuan DJP. |
| Pasal 19 ayat (3) UU KUP | Bunga penundaan SPT Tahunan | Bunga atas kekurangan pajak bila penyampaian SPT Tahunan ditunda dan hasilnya kurang bayar. |
| Pasal 10 ayat (3) dan (4) UU PBB | Denda dalam SKP PBB | Denda administrasi 25% dalam SKP PBB, misalnya SPOP tidak disampaikan atau hasil pemeriksaan lebih besar. |
| Pasal 11 ayat (3) UU PBB | Denda terlambat bayar PBB | Denda 2% per bulan, paling lama 24 bulan, atas PBB yang terlambat dibayar, ditagih dengan STP PBB. |

Besaran di atas gambaran umum. Angka yang dimohonkan selalu mengikuti yang tercantum di surat.

## Skenario per kluster (KEP-239/PJ/2026)

Setiap skenario di bawah sama dengan yang dipakai kalkulator LEGA. "Maka" berarti besar sanksi yang dihapus atau dikurangi.

### Kluster Pengawasan (Tabel A)

#### a1 · Terlambat lapor SPT (status kurang bayar)

- Pasal: Pasal 7 ayat (1) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf a
- SPT Tahunan PPh s.d. Tahun Pajak 2025 dan/atau SPT Masa s.d. Masa September 2026.
- SPT berstatus kurang bayar dan disampaikan 8 Okt 2026 – 30 Jun 2027.
- Pengurangan diberikan atas STP Pasal 7 ayat (1) yang terbit kemudian, melalui permohonan.
- Contoh resmi (Lampiran E angka 1.a, Contoh 1–2): PT ABC belum melaporkan SPT Tahunan PPh Badan 2025. KPP menerbitkan STP denda Pasal 7 ayat (1) Rp1.000.000. PT ABC lalu melaporkan SPT-nya (kurang bayar) dan mengajukan permohonan.

#### a2 · Pembetulan SPT (status kurang bayar)

- Pasal: Pasal 8 ayat (2) dan (2a) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf b
- Pembetulan atas kemauan sendiri, SPT Tahunan s.d. Tahun Pajak 2025 dan/atau SPT Masa s.d. Masa September 2026.
- Status kurang bayar; disampaikan dan dibayar 8 Okt 2026 – 30 Jun 2027.
- Contoh resmi (Lampiran E angka 1.b): KPP menerbitkan STP bunga Pasal 8 ayat (2) Rp2.000.000 kepada PT ABC atas pembetulan SPT Tahunan PPh 2025. PT ABC mengajukan permohonan.

#### a3 · Terlambat bayar/setor pajak dalam SPT

- Pasal: Pasal 9 ayat (2a) dan (2b) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf c
- Pajak terutang dalam SPT Tahunan s.d. Tahun Pajak 2025 dan/atau SPT Masa s.d. Masa September 2026.
- SPT disampaikan dan pajaknya dibayar 8 Okt 2026 – 30 Jun 2027.
- Contoh resmi (Diadaptasi dari Lampiran E angka 1.b): KPP menerbitkan STP bunga Pasal 9 ayat (2a) Rp2.000.000 atas keterlambatan setor PPN. Wajib Pajak menyampaikan dan membayar SPT-nya, lalu mengajukan permohonan.

#### a4 · STP pajak tahun berjalan tidak/kurang bayar

- Pasal: Pasal 14 ayat (3) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf f
- STP terbit 8 Okt 2026 – 30 Jun 2027.
- Pokok pajak terkait dilunasi paling lambat 30 Jun 2027; makin cepat setelah STP terbit, makin besar pengurangannya.
- Contoh resmi (Lampiran E angka 1.c): KPP menerbitkan STP Pasal 14 ayat (3) Rp10.000.000 kepada PT ABC karena tidak menyetor PPh 25 Masa Agustus 2026. PT ABC melunasi pokoknya dan mengajukan permohonan.

#### a5 · STP faktur pajak terlambat/tidak lengkap

- Pasal: Pasal 14 ayat (4) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf f
- STP terbit 8 Okt 2026 – 30 Jun 2027.
- Bayar 10% sanksi paling lambat 1 bulan setelah STP terbit (atau s.d. 31 Des 2026 untuk STP yang terbit sampai 31 Des 2026) maka sisa 90% dikurangkan.
- Lewat dari itu, bayar 25% paling lambat 30 Jun 2027 maka sisa 75% dikurangkan.
- Contoh resmi (Lampiran E angka 1.d, Contoh 1): KPP menerbitkan STP Pasal 14 ayat (4) Rp100.000.000 kepada PT ABC karena terlambat menerbitkan faktur pajak. PT ABC membayar sebagian sanksi dan mengajukan permohonan.

#### a6 · STP atas SPT yang sudah dilapor sebelum 8 Okt 2026

- Pasal: Pasal 7 ayat (1), 8 ayat (2)/(2a), 9 ayat (2a)/(2b) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf f
- SPT dan/atau pembetulannya sudah disampaikan sebelum 8 Okt 2026.
- STP terbit 8 Okt 2026 – 30 Jun 2027.
- Bayar 10% (≤1 bulan setelah STP terbit, atau s.d. 31 Des 2026) atau 25% (setelahnya, s.d. 30 Jun 2027).
- Contoh resmi (Lampiran E angka 1.a, Contoh 3): PT ABC melaporkan SPT Tahunan PPh 2025 terlambat pada 30 Agustus 2026. KPP menerbitkan STP denda Pasal 7 ayat (1) Rp1.000.000. PT ABC mengajukan permohonan.

#### a7 · STP bunga angsuran/penundaan, pokok lunas Okt–Des 2026

- Pasal: Pasal 19 ayat (2) dan (3) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU (Tabel A)
- Pokok PPh terutang dilunasi 8 Okt – 31 Des 2026.
- STP atas sanksinya terbit 8 Okt 2026 – 30 Jun 2027.
- Skema ini hanya memberi 100%. Untuk pelunasan pokok setelah 31 Des 2026, cek skenario Penagihan.
- Contoh resmi (Tabel A baris Pasal 19 ayat (2)/(3)): Wajib Pajak mendapat persetujuan angsuran tetapi angsurannya tertunggak. KPP menerbitkan STP Pasal 19 ayat (2) Rp4.500.000. Sisa pokok Rp60.000.000 dilunasi lalu diajukan permohonan.


### Kluster Pemeriksaan (Tabel B)

#### b1 · SKPKB/SKPKBT/SKP PBB hasil pemeriksaan

- Pasal: Pasal 13 ayat (2)/(3), 15 ayat (2), 17C ayat (5), 17D ayat (5) UU KUP; Pasal 10 ayat (3)/(4) UU PBB
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf d
- SKP terbit 8 Okt 2026 – 30 Jun 2027 dan tidak diajukan keberatan.
- 100% bila pokok lunas ≤1 bulan setelah SKP terbit, atau s.d. 31 Des 2026 untuk SKP yang terbit sampai 31 Des 2026.
- 50% bila lunas setelah 1 bulan s.d. 2 bulan; 25% setelah 2 bulan s.d. 30 Jun 2027.
- Contoh resmi (Lampiran E angka 2.a, Contoh 1): KPP menerbitkan SKPKB Rp115.000.000 kepada PT ABC: pokok Rp100.000.000 dan bunga Pasal 13 ayat (2) Rp15.000.000. PT ABC melunasi pokoknya dan mengajukan permohonan.

#### b2 · STP berdasarkan hasil pemeriksaan

- Pasal: Pasal 7 ayat (1), 8 ayat (2)/(2a), 9 ayat (2a)/(2b), 14 ayat (4) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf f
- STP terbit 8 Okt 2026 – 30 Jun 2027.
- Bayar 10% sanksi ≤1 bulan setelah STP terbit (atau s.d. 31 Des 2026 untuk STP yang terbit sampai 31 Des 2026) maka 90%.
- Bayar 25% setelahnya, paling lambat 30 Jun 2027 maka 75%.
- Contoh resmi (Lampiran E angka 2.b, Contoh 2): Hasil pemeriksaan, KPP menerbitkan STP Pasal 14 ayat (4) Rp100.000.000 pada 1 Juni 2027 karena faktur pajak terlambat. PT ABC membayar sebagian sanksi dan mengajukan permohonan.


### Kluster Penagihan (Tabel C)

#### c1 · STP lama: telat lapor, pembetulan, telat bayar, faktur

- Pasal: Pasal 7 ayat (1), 8 ayat (2)/(2a), 9 ayat (2a)/(2b), 14 ayat (4) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf e
- STP terbit sebelum 8 Okt 2026 (diajukan keberatan atau tidak; untuk Pasal 14 ayat (4) SKP terkait tidak diajukan keberatan).
- Bayar 10% sanksi 8 Okt – 31 Des 2026 maka 90%; bayar 25% 1 Jan – 30 Jun 2027 maka 75%.
- Contoh resmi (Lampiran E angka 3.a): Pada 1 Januari 2026 KPP menerbitkan STP Pasal 14 ayat (4) Rp100.000.000 kepada PT ABC karena terlambat menerbitkan faktur pajak. PT ABC membayar sebagian dan mengajukan permohonan.

#### c2 · SKP lama, pokok belum lunas

- Pasal: Pasal 13 ayat (2)/(3), 15 ayat (2), 17C ayat (5), 17D ayat (5) UU KUP; Pasal 10 ayat (3)/(4) UU PBB
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf e
- SKP/SKP PBB terbit sebelum 8 Okt 2026 dan tidak diajukan keberatan.
- Pokok dilunasi 8 Okt – 31 Des 2026 maka 100%; 1 Jan – 31 Mar 2027 maka 50%; 1 Apr – 30 Jun 2027 maka 25%.
- Contoh resmi (Lampiran E angka 3.b, Contoh 1): Pada 1 Januari 2026 KPP menerbitkan SKPKB: pokok Rp100.000.000 dan bunga Pasal 13 ayat (2) Rp20.000.000. PT ABC tidak mengajukan keberatan, lalu melunasi pokok dan mengajukan permohonan.

#### c3 · SKP lama, pokok sudah lunas sebelum 8 Okt 2026

- Pasal: Pasal 13 ayat (2)/(3), 15 ayat (2), 17C ayat (5), 17D ayat (5) UU KUP; Pasal 10 ayat (3)/(4) UU PBB
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf e
- SKP/SKP PBB terbit sebelum 8 Okt 2026, tidak diajukan keberatan.
- Pokok sudah lunas sebelum 8 Okt 2026.
- Bayar 10% sanksi 8 Okt – 31 Des 2026 maka 90%; bayar 25% 1 Jan – 30 Jun 2027 maka 75%.
- Contoh resmi (Lampiran E angka 3.d): Pada 1 Januari 2026 KPP menerbitkan SKPKB: pokok Rp100.000.000 dan bunga Pasal 13 ayat (2) Rp10.000.000. PT ABC melunasi pokoknya pada 7 Juli 2026, lalu mengajukan permohonan atas sanksinya.

#### c4 · STP bunga penagihan lama, pokok belum lunas

- Pasal: Pasal 19 ayat (1)/(2)/(3) UU KUP; Pasal 11 ayat (3) UU PBB
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf e
- STP/STP PBB terbit sebelum 8 Okt 2026; SKP terkait tidak diajukan keberatan.
- Pokok dilunasi 8 Okt – 31 Des 2026 maka 100%; 1 Jan – 31 Mar 2027 maka 50%; 1 Apr – 30 Jun 2027 maka 25%.
- Contoh resmi (Lampiran E angka 3.c): Pada 1 Januari 2026 KPP menerbitkan STP bunga Pasal 19 ayat (1) Rp11.000.000 karena PT ABC terlambat membayar SKPKB berpokok Rp100.000.000. PT ABC tidak keberatan, lalu melunasi pokok dan mengajukan permohonan.

#### c5 · STP bunga penagihan lama, pokok/utang lunas sebelum 8 Okt

- Pasal: Pasal 19 ayat (1)/(2)/(3) UU KUP; Pasal 11 ayat (3) UU PBB
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf e
- STP terbit sebelum 8 Okt 2026.
- Pokok (tanpa keberatan) atau utang pajak (dengan keberatan) sudah lunas sebelum 8 Okt 2026.
- Bayar 10% sanksi 8 Okt – 31 Des 2026 maka 90%; bayar 25% 1 Jan – 30 Jun 2027 maka 75%.
- Contoh resmi (Lampiran E angka 3.d (STP Pasal 19)): Pada 8 Agustus 2026 KPP menerbitkan STP bunga Pasal 19 ayat (1) Rp3.850.000 karena SKPKB PT ABC terlambat dibayar. Pokoknya sudah lunas 7 Juli 2026. PT ABC membayar sebagian sanksi dan mengajukan permohonan.

#### c6 · STP bunga penagihan lama, SKP diajukan keberatan

- Pasal: Pasal 19 ayat (1)/(2)/(3) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf e
- STP terbit sebelum 8 Okt 2026; SKP terkait diajukan keberatan.
- Yang harus dilunasi adalah utang pajak (pokok + sanksi dalam SKP sesuai keputusan keberatan).
- Utang lunas 8 Okt – 31 Des 2026 maka 100%; 1 Jan – 31 Mar 2027 maka 50%; 1 Apr – 30 Jun 2027 maka 25%.
- Sanksi di dalam SKP yang diajukan keberatan sendiri tidak dapat dikurangkan, begitu juga sanksi yang timbul dari keputusan keberatan, putusan banding, atau putusan PK.
- Contoh resmi (Lampiran E angka 3.b, Contoh 2): SKPKB PT ABC (pokok Rp100.000.000 + bunga Rp20.000.000) diajukan keberatan dan diputus tetap Rp120.000.000. KPP menerbitkan STP Pasal 19 ayat (1) Rp6.000.000 karena terlambat bayar. PT ABC melunasi utang Rp120.000.000 dan mengajukan permohonan.

#### c7 · STP bunga penagihan baru (terbit mulai 8 Okt), pokok belum lunas

- Pasal: Pasal 19 ayat (1)/(2)/(3) UU KUP; Pasal 11 ayat (3) UU PBB
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf f
- STP/STP PBB terbit 8 Okt 2026 – 30 Jun 2027 (diajukan keberatan atau tidak).
- Lunasi pokok (tanpa keberatan) atau utang pajak (dengan keberatan): 8 Okt – 31 Des 2026 maka 100%; 1 Jan – 31 Mar 2027 maka 50%; 1 Apr – 30 Jun 2027 maka 25%.
- Contoh resmi (Lampiran E angka 3.e, Contoh 1): SKPKB PT ABC berpokok Rp100.000.000 belum dibayar. Pada 12 Oktober 2026 KPP menerbitkan STP Pasal 19 ayat (1) Rp4.500.000. PT ABC mengajukan permohonan dan melunasi pokoknya.

#### c8 · STP bunga penagihan baru, pokok/utang lunas sebelum 8 Okt

- Pasal: Pasal 19 ayat (1)/(2)/(3) UU KUP; Pasal 11 ayat (3) UU PBB
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf f
- STP terbit 8 Okt 2026 – 30 Jun 2027.
- Pokok/utang pajak sudah lunas sebelum 8 Okt 2026.
- Bayar 10% ≤1 bulan setelah STP terbit (atau s.d. 31 Des 2026 untuk STP terbit sampai 31 Des 2026) maka 90%; setelahnya bayar 25% s.d. 30 Jun 2027 maka 75%.
- Contoh resmi (Lampiran E angka 3.e, Contoh 4): SKPKB PT ABC (diputus tetap Rp120.000.000 setelah keberatan) dilunasi 15 September 2026. Pada 16 Desember 2026 KPP menerbitkan STP Pasal 19 ayat (1) Rp5.000.000. PT ABC membayar sebagian sanksi dan mengajukan permohonan.


### Kluster Basis Data (Tabel D)

#### d1 · WP baru daftar NPWP / PKP baru dikukuhkan

- Pasal: Pasal 7 ayat (1) dan/atau Pasal 9 ayat (2a)/(2b) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf a dan c
- Terdaftar NPWP atau dikukuhkan PKP secara sukarela 8 Okt 2026 – 30 Jun 2027.
- Menyampaikan SPT Tahun Pajak 2025 dan sebelumnya dan/atau Masa s.d. September 2026.
- Persentase mengikuti periode daftar dan lapor; bila keduanya beda periode, contoh KEP memakai yang lebih akhir.
- Contoh resmi (Lampiran E angka 4.a, Contoh 1): PT ABC mendaftar NPWP lalu menyampaikan SPT Tahunan PPh 2025. KPP menerbitkan STP Pasal 7 ayat (1) Rp1.000.000 dan Pasal 9 ayat (2b) Rp20.000.000 (total Rp21.000.000). PT ABC mengajukan permohonan.

#### d2 · SKPKB terkait Program Pengungkapan Sukarela (PPS)

- Pasal: Pasal 13 ayat (2) dan/atau Pasal 15 ayat (2) UU KUP
- Dasar: KEP-239/PJ/2026 Diktum KESATU huruf g
- SKPKB/SKPKBT atas harta kurang/belum diungkap (PMK 196/PMK.03/2021) terbit 8 Okt 2026 – 31 Des 2027.
- Pokok lunas ≤1 bulan setelah terbit maka 100%; >1 s.d. 2 bulan maka 50%; setelahnya maka 25%, paling lambat 31 Des 2027.
- Contoh resmi (Lampiran E angka 4.b, Contoh 1): Pada 1 Januari 2027 KPP menerbitkan SKPKB terkait PPS Rp124.000.000: pokok Rp100.000.000 dan sanksi Rp24.000.000 atas harta kurang diungkap. Wajib Pajak melunasi pokok dan mengajukan permohonan.

## Tautan kalkulator per skenario

Tautan ini membuka Kalkulator Lengkap dengan skenario terpilih. Hanya tautan di daftar ini yang boleh diberikan ke pengguna. Pakai bila kasus sudah cocok dengan satu skenario di bawah:

19
- a1 · Terlambat lapor SPT (status kurang bayar): https://legapsa.widodomaruf.my.id/#skenario-a1
- a2 · Pembetulan SPT (status kurang bayar): https://legapsa.widodomaruf.my.id/#skenario-a2
- a3 · Terlambat bayar/setor pajak dalam SPT: https://legapsa.widodomaruf.my.id/#skenario-a3
- a4 · STP pajak tahun berjalan tidak/kurang bayar: https://legapsa.widodomaruf.my.id/#skenario-a4
- a5 · STP faktur pajak terlambat/tidak lengkap: https://legapsa.widodomaruf.my.id/#skenario-a5
- a6 · STP atas SPT yang sudah dilapor sebelum 8 Okt 2026: https://legapsa.widodomaruf.my.id/#skenario-a6
- a7 · STP bunga angsuran/penundaan, pokok lunas Okt–Des 2026: https://legapsa.widodomaruf.my.id/#skenario-a7
- b1 · SKPKB/SKPKBT/SKP PBB hasil pemeriksaan: https://legapsa.widodomaruf.my.id/#skenario-b1
- b2 · STP berdasarkan hasil pemeriksaan: https://legapsa.widodomaruf.my.id/#skenario-b2
- c1 · STP lama: telat lapor, pembetulan, telat bayar, faktur: https://legapsa.widodomaruf.my.id/#skenario-c1
- c2 · SKP lama, pokok belum lunas: https://legapsa.widodomaruf.my.id/#skenario-c2
- c3 · SKP lama, pokok sudah lunas sebelum 8 Okt 2026: https://legapsa.widodomaruf.my.id/#skenario-c3
- c4 · STP bunga penagihan lama, pokok belum lunas: https://legapsa.widodomaruf.my.id/#skenario-c4
- c5 · STP bunga penagihan lama, pokok/utang lunas sebelum 8 Okt: https://legapsa.widodomaruf.my.id/#skenario-c5
- c6 · STP bunga penagihan lama, SKP diajukan keberatan: https://legapsa.widodomaruf.my.id/#skenario-c6
- c7 · STP bunga penagihan baru (terbit mulai 8 Okt), pokok belum lunas: https://legapsa.widodomaruf.my.id/#skenario-c7
- c8 · STP bunga penagihan baru, pokok/utang lunas sebelum 8 Okt: https://legapsa.widodomaruf.my.id/#skenario-c8
- d1 · WP baru daftar NPWP / PKP baru dikukuhkan: https://legapsa.widodomaruf.my.id/#skenario-d1
- d2 · SKPKB terkait Program Pengungkapan Sukarela (PPS): https://legapsa.widodomaruf.my.id/#skenario-d2


## Kasus yang tidak tercakup atau perlu perhatian

- **SPT nihil atau lebih bayar yang dilapor mulai 8 Oktober 2026.** Pengurangan untuk SPT yang dilapor mulai 8 Oktober 2026 hanya berlaku untuk SPT berstatus kurang bayar (Diktum KESATU huruf a). Skema STP yang ada (bayar 10% atau 25%) mensyaratkan SPT sudah disampaikan sebelum 8 Oktober 2026. Untuk kasus ini, konfirmasi ke KPP atau Kring Pajak 1500200.
- **STP Pasal 14 ayat (3) yang terbit sebelum 8 Oktober 2026.** KEP-239 tidak memuat skema pengurangannya.
- **STP Pasal 19 ayat (3) yang pokoknya baru dilunasi setelah 31 Desember 2026.** KEP-239 tidak memuat skemanya.
- **Sanksi di dalam SKP yang sedang diajukan keberatan** tidak bisa dimohonkan, kecuali keberatannya dicabut (dan disetujui DJP) atau tidak dipertimbangkan. Yang tetap bisa: STP bunga Pasal 19 yang terbit karena utang pajaknya terlambat dilunasi.
- **Sanksi dari keputusan keberatan, putusan banding, atau putusan PK** yang sudah diputus tidak tercakup PSA. Yang tetap bisa: bunga keterlambatan (STP Pasal 19) bila utang pajak setelah putusan itu terlambat dilunasi.
- **PBB rumah atau tanah biasa (SPPT PBB-P2)** diterbitkan pemerintah daerah, bukan DJP, sehingga tidak termasuk program ini. Tanyakan program pengurangan denda ke Bapenda setempat. Yang termasuk hanya SKP PBB dan STP PBB dari DJP untuk sektor perkebunan, perhutanan, pertambangan, dan sejenisnya.
- **Surat yang terbit di luar periode program** (setelah 30 Juni 2027; SKPKB terkait PPS setelah 31 Desember 2027) tidak tercakup.
- **Kasus PPS (Lampiran E angka 4.b Contoh 1).** KEP memberi 25% untuk pelunasan 1 Maret 2027 atas SKPKB yang terbit 1 Januari 2027, padahal tanggal itu masih "paling lambat 2 bulan" (50%) menurut tabelnya dan pola contoh lain. Kalkulator LEGA mengikuti tabel (50%). Wajib Pajak di posisi ini sebaiknya konfirmasi ke KPP.
- **Basis Data:** bila tanggal daftar NPWP dan tanggal lapor SPT jatuh di periode berbeda, persentase mengikuti tanggal yang lebih akhir, sesuai contoh Lampiran E angka 4.a.

Keandalan kalkulator: seluruh 114 contoh kasus di Lampiran E KEP-239 sudah diuji. 113 hasilnya sama persis; satu yang berbeda adalah kasus PPS di atas.

## Tanya jawab

Pertanyaan di bawah berasal dari kasus nyata yang dibahas saat situs ini disusun.

**Sudah bayar sebagian pokok sebelum 8 Oktober 2026, sisanya belum. Bisa ikut?**
Bisa, tergantung kapan sisa pokok dilunasi. Pembayaran sebelumnya diperhitungkan ke pokok dulu, jadi yang menentukan skenario adalah tanggal pelunasan terakhir pokok. Contoh SKP lama (skenario c2): sisa pokok dilunasi 8 Oktober sampai 31 Desember 2026 maka sanksi dihapus 100%; 1 Januari sampai 31 Maret 2027 maka 50%; 1 April sampai 30 Juni 2027 maka 25%. Pastikan dulu jenis suratnya (SKP, STP denda, atau STP bunga), karena skenarionya berbeda.

**Apakah potongan sanksi diberikan otomatis?**
Tidak. Wajib Pajak harus mengajukan permohonan ke DJP lewat Coretax, beserta dua surat pernyataan bermeterai. Membayar pokok atau sebagian sanksi saja belum cukup.

**Berapa biaya memakai LEGA?**
Gratis, tanpa daftar akun. Isian kalkulator dan surat tidak dikirim ke server. Hanya pertanyaan yang Anda ketik di Tanya LEGA yang dikirim ke Google Gemini untuk dijawab.

**Apa itu Tanya LEGA?**
Asisten AI di pojok kanan bawah situs LEGA yang menjawab pertanyaan seputar program PSA, syarat, surat, dan cara memakai situs, berdasarkan isi berkas ini. Jawabannya simulasi, bukan keputusan DJP. Untuk menghitung kasus Anda sendiri, pakai Kalkulator Lengkap.

**Apakah LEGA situs resmi DJP?**
Bukan. LEGA adalah alat edukasi independen buatan Muhammad Widodo Ma'ruf, Edukator Pajak. Hasilnya bukan keputusan Direktorat Jenderal Pajak.

**Apakah hasil di LEGA pasti sama dengan keputusan DJP?**
Tidak selalu. Hasil LEGA adalah simulasi berdasarkan KEP-239. Hasil akhir ditentukan dalam Surat Keputusan atas permohonan Anda.

**Saya terlambat lapor SPT dan STP denda Pasal 7 sudah terbit. Bisa dihapus?**
Tergantung kapan SPT disampaikan. Bila SPT berstatus kurang bayar dan disampaikan 8 Oktober 2026 sampai 31 Desember 2026, dendanya bisa dihapus 100% (skenario a1). Bila SPT sudah dilapor sebelum 8 Oktober 2026 dan STP terbit mulai 8 Oktober 2026, bayar 10% sanksi paling lambat 1 bulan setelah STP terbit atau sampai 31 Desember 2026 untuk STP yang terbit sampai tanggal itu, maka 90% dihapus (skenario a6). Lewat dari itu, bayar 25% sampai 30 Juni 2027, maka 75% dihapus.

**SPT saya nihil, dilapor terlambat, lalu terbit STP denda. Bisa dimohonkan?**
Bila SPT nihil itu dilapor sebelum 8 Oktober 2026 dan STP terbit mulai 8 Oktober 2026, ikuti skema bayar sebagian (skenario a6). Bila SPT nihil atau lebih bayar baru dilapor mulai 8 Oktober 2026, KEP-239 belum memuat skemanya; konfirmasi ke KPP.

**Saya membayar pajak sebelum 8 Oktober 2026, STP terbit setelahnya, lalu saya membetulkan SPT memakai NTPN lama. Bagaimana?**
Bahas STP dan pembetulannya terpisah. STP yang terbit mulai 8 Oktober 2026 atas SPT yang dilapor sebelum 8 Oktober 2026 masuk skenario a6: bayar 10% sanksi sampai 31 Desember 2026 untuk menghapus 90%. NTPN lama tidak dihitung sebagai pembayaran 10% itu karena dipakai untuk pokok; bayar baru dengan kode billing STP. Untuk bunga Pasal 8 ayat (2a) dari pembetulan, Diktum KESATU huruf b mensyaratkan pembetulan disampaikan **dan dibayar** dalam periode program, sehingga pembayaran sebelum 8 Oktober 2026 secara harfiah tidak memenuhi. Konfirmasi ke KPP. Periksa juga apakah bunganya ada: bunga dihitung sampai tanggal bayar, jadi bila pembayaran dilakukan sebelum jatuh tempo, bunganya nol.

**STP bunga Pasal 19 atas SKP yang saya ajukan keberatan, bisa dimohonkan?**
Bisa (KEP-239 Lampiran E angka 3.b Contoh 2), asalkan utang pajak sesuai keputusan keberatan dilunasi. Yang tidak bisa dikurangi adalah sanksi di dalam SKP itu sendiri dan sanksi yang timbul dari keputusan keberatan, putusan banding, atau putusan PK.

**Surat saya masih dalam proses keberatan. Apa yang harus dilakukan?**
Ajukan surat permohonan pencabutan keberatan ke DJP lewat KPP lebih dulu. Permohonan PSA baru bisa diajukan setelah pencabutan disetujui.

**Permohonan apa saja yang bisa dicabut?**
Hanya keberatan (ke DJP) dan gugatan (ke Pengadilan Pajak). Banding tidak bisa dicabut untuk ikut PSA. Permohonan lain, misalnya pembetulan atau pengurangan/pembatalan STP atau SKP yang tidak benar, tidak bisa dicabut; tunggu keputusannya dulu.

**Saya sudah mengajukan banding. Masih bisa ikut PSA?**
Tidak bisa. Pengurangan atau penghapusan sanksi tidak diberikan untuk SKP yang pernah dibanding, meskipun banding sudah dicabut, karena SKP itu sudah pernah diajukan keberatan. Dasar: Pasal 23 ayat (2) dan (3) PMK 118/2024 stdd PMK 71/2026.

**Apakah keputusan pengurangan atau penghapusan sanksi bisa diajukan keberatan?**
Tidak. Keputusan pengurangan atau penghapusan sanksi tidak bisa diajukan keberatan, karena keberatan hanya bisa diajukan atas SKP atau SPPT. Permohonan pengurangan atau penghapusan sanksi bisa diajukan paling banyak 2 kali (untuk denda administratif PBB, 1 kali). Dasar: Pasal 9, Pasal 23 ayat (2) dan (3), dan Pasal 24 PMK 118/2024 stdd PMK 71/2026.

**Apakah pembayaran 10% yang kurang, misalnya 5%, sampai 31 Desember 2026 bisa dapat pengurangan?**
Tidak. Pembayaran 10% sanksi harus terpenuhi sampai 31 Desember 2026. Jika kurang, permohonan ditolak dengan surat keputusan. Dasar: KEP-239/PJ/2026.

**Siapa saja yang dapat memanfaatkan kebijakan ini?**
Semua Wajib Pajak: orang pribadi atau badan, yang belum atau sudah ber-NPWP, dan yang belum atau sudah dikukuhkan sebagai PKP.

**Apakah telat atau kurang bayar PPh final UMKM 1% masa pajak tahun 2025 termasuk yang bisa dihapus sanksinya?**
Ya, bisa.

**Pembayaran 10% dihitung dari sanksi yang mana?**
Dari sanksi yang belum dibayar, bukan dari nilai sanksi di SKP. Contoh: pokok Rp100 juta, sanksi Rp20 juta, dan sudah dibayar Rp110 juta sebelum 8 Oktober 2026. Sisa sanksi Rp10 juta. Maka 10% dari Rp10 juta, yaitu Rp1 juta, dan pengurangan 90%, yaitu Rp9 juta.

**Pembayaran sanksi sebelum 8 Oktober 2026 dihitung untuk 10%?**
Tidak. Pembayaran sebagian hanya dihitung jika dilakukan dalam periode kebijakan, yaitu 8 Oktober sampai 31 Desember 2026.

**SPT Tahunan pembetulan yang kurang bayar sebelum 8 Oktober 2026, bisa ikut PSA?**
Bisa. Anda tetap bisa mengajukan permohonan pengurangan atau penghapusan sanksi.

**Cara mengajukan permohonan PSA sama dengan PSA sebelumnya?**
Ya. Permohonan disampaikan melalui Coretax, sama seperti PSA sebelumnya.

**Saya tidak punya salinan STP atau SKP-nya.**
Ajukan surat permohonan cetak ulang (salinan) ke Kepala KPP tempat Anda terdaftar, tanpa meterai. LEGA menyediakan formatnya di halaman Surat. Format ini contoh, bukan format baku.

**Apakah surat permohonan perlu meterai?**
Surat permohonan tidak. Dua surat pernyataan (Lampiran F dan G) wajib bermeterai: meterai tempel Rp10.000 bila dicetak, atau e-Meterai bila diunggah sebagai PDF lewat Coretax.

**Nomor dan tanggal di surat pernyataan kekhilafan (Lampiran G) diisi apa?**
Nomor dan tanggal STP atau SKP yang dimohonkan, sesuai petunjuk KEP.

**Apakah alasan permohonan harus menyebut Diktum KEP?**
Tidak. Cukup jelaskan penyebab sanksi, bahwa itu karena kekhilafan, lalu sebutkan PMK 71 Tahun 2026 dan KEP-239/PJ/2026.

**Saya punya tiga STP. Cukup satu permohonan?**
Tidak. Satu permohonan untuk satu surat, jadi tiga STP berarti tiga permohonan.

**Sampai kapan permohonan bisa diajukan?**
Paling lambat 1 Oktober 2028. Namun besar potongan ditentukan oleh tanggal pelunasan pokok atau pembayaran sebagian sanksi, yang tenggatnya jauh lebih awal (31 Desember 2026 untuk potongan tertinggi, 30 Juni 2027 untuk sebagian besar skema).

**PBB rumah saya kena denda. Termasuk?**
Tidak. SPPT PBB rumah atau tanah biasa diurus pemerintah daerah. Tanyakan ke Bapenda setempat.

**Bagaimana memasang LEGA di HP?**
Android (Chrome): ketuk menu di kanan atas, lalu Instal aplikasi atau Tambahkan ke layar utama. iPhone/iPad (Safari): ketuk tombol Bagikan, pilih Tambahkan ke Layar Utama, lalu Tambah. Komputer (Chrome/Edge): klik ikon instal di ujung kanan kolom alamat.

**Ada saran atau menemukan hitungan yang janggal?**
Kirim email ke hi.widodomaruf@gmail.com.

## Video penjelasan

- **Penjelasan lengkap PSA 2026** (YouTube, lebih dari 50 menit), per bab: Pendahuluan 00:00 · Latar Belakang & Dasar Hukum 01:37 · Kedudukan KEP-239 05:32 · Persyaratan Umum 10:13 · Kluster Basis Data 13:08 · Kluster Pengawasan 16:39 · Kluster Pemeriksaan 20:50 · Kluster Penagihan 23:31 · Alur penelitian permohonan oleh Penelaah Keberatan Kanwil 28:15 · Contoh Kasus 29:26 · Tutorial pengajuan via Coretax 31:44 · Mengisi formulir permohonan 34:50 · Demo situs LEGA 42:57 · Penutup 50:47.
- **Cara pakai situs ini**: video tutorial singkat di halaman Kalkulator Lengkap.

## Catatan versi

- **v.2.1.4 (30 November 2026):** Google Analytics 4 ditambahkan, dimuat hanya setelah pengguna menekan Terima di banner. Pengguna bisa mengubah pilihan di Tentang PSA.
- **v.2.1.3 (26 November 2026):** banding yang pernah diajukan tidak bisa ikut PSA, meskipun dicabut; gugatan tetap bisa dicabut. Tanya jawab baru: keputusan pengurangan sanksi tidak bisa diajukan keberatan, batas dua kali permohonan, pembayaran 10% yang kurang, siapa yang bisa memanfaatkan, PPh final UMKM, cara menghitung 10%, pembayaran sebelum 8 Oktober, SPT pembetulan, dan Coretax.
- **v.2.1.2 (24 November 2026):** animasi halus di pita atas, kartu, laci menu HP, dan lambaian robot Tanya LEGA. FAQ: rujukan menu yang sudah dihapus diganti Kalkulator Lengkap; ditambah pertanyaan apakah LEGA situs resmi DJP. Kamus pasal tidak berubah isinya.
- **v.2.1.1 (21 November 2026):** panah dekoratif di pilihan Cek Syarat dihapus; tautan dan tombol kecil di layar komputer diperbesar area kliknya (minimal 24 px). Tidak ada perubahan isi, aturan, atau skenario.
- **v.2.1 (21 November 2026):**
  - Menu Cek Sanksi Saya dihapus. Semua hitungan lewat Kalkulator Lengkap, yang kini dimulai dari tanggal terbit surat.
  - Kalkulator dibagi menurut tanggal terbit: sebelum 8 Okt 2026 masuk kluster Penagihan; 8 Okt 2026 dan seterusnya masuk kluster Pengawasan, Pemeriksaan, Basis Data, dan Penagihan untuk STP bunga baru (butir 4c KEP).
  - STP bunga penagihan yang terbit 8 Okt 2026 s.d. 30 Jun 2027 (c7 dan c8, butir 4c KEP) masuk grup 8 Okt 2026 dan seterusnya.
  - Tanggal surat boleh tanggal yang akan datang untuk simulasi, misalnya SKPKB yang terbit tahun depan.
  - Dasar hukum skenario c4 dan c7 ditambah Pasal 19 ayat (2) dan (3) UU KUP.
  - Video penjelasan cara pakai situs pindah ke halaman Kalkulator Lengkap.

- **v.2 (16 November 2026):** Tanya LEGA punya pohon pilihan kasus (tombol, tanpa mengetik) dan "Ketik sendiri" yang membawa jalur pilihan; chatbot dengan tautan kalkulator per skenario, klarifikasi kasus pribadi, dan animasi mengetik; riwayat percakapan tersimpan di perangkat; pilihan bahasa Inggris (surat tetap bahasa Indonesia); tombol tema Gelap/Terang di pita atas; hasil Cek Sanksi dengan tombol "Buat surat permohonan" dan sisa hari; tombol "Ubah" untuk satu jawaban; jawaban tersimpan saat dimuat ulang; pilihan penyebab STP dikelompokkan; menu FAQ dan Kontak; aksesibilitas pembaca layar.
- **v.1.2 (14 November 2026):** pertanyaan pertama langsung terlihat; ringkasan program menggantikan pop-up sambutan; penanda nomor pertanyaan; keterbacaan, area ketuk di HP lebih besar, banner bisa dipakai dengan keyboard.
- **v.1.1 (11 November 2026):** Cek Sanksi Saya, Cek Syarat Permohonan, surat pencabutan keberatan, pencabutan banding/gugatan, cetak ulang STP/SKP, brand LEGA, bisa diinstal sebagai aplikasi.
- **v.1.0:** kalkulator per kluster, cek kluster, ceklist syarat, generator surat, kamus pasal, video.
