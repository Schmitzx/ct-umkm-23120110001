# 01 · Data Lapangan

**Minggu:** PTS−4 · **Dinilai di:** PTS, kriteria *Pattern & data lapangan* (15 poin, bersama bagian pola di `03`)

> [!TIP]
> **Pilar CT yang dilatih: Pattern Recognition.** Pola hanya bisa ditemukan dari data yang nyata. Minggu ini kamu mengumpulkan bahan mentahnya: kejadian, angka, dan kutipan. Kamu belum menyimpulkan apa-apa; menghitung pola dilakukan di `03`.

## 1. Yang harus ada

Pilih **satu jalur**. Minimum terpenuhi kalau satu jalur lengkap. Dua jalur yang sama-sama setengah jadi (misalnya 2 narasumber dan 10 transaksi) **tidak** memenuhi minimum.

**Jalur A: minimal 3 narasumber**

- [ ] 3 orang berbeda (kode `N1`, `N2`, `N3`) yang benar-benar terlibat dengan jenis UMKM kasusmu: pemilik, karyawan, atau pelanggan tetap.
- [ ] Setiap narasumber menjawab **minimal 5 pertanyaan** tentang kejadian yang sudah terjadi (bukan pendapat atau rencana).
- [ ] Setiap narasumber punya **minimal 1 kutipan langsung**.

**Jalur B: minimal 20 data transaksi**

- [ ] **20 baris** transaksi nyata (kode `T01` sampai `T20`), dari catatan pemilik (dengan izin) atau dari pengamatanmu langsung.
- [ ] Setiap baris punya **minimal 5 kolom** terisi.

**Kedua jalur**

- [ ] Bagian "Sumber dan izin" terisi: dari mana data didapat, bagaimana caranya, dan izin yang diberikan.
- [ ] **Minimal 3 temuan awal**, masing-masing menyebut kode buktinya (misalnya `N2`, `T05`).
- [ ] Tidak ada data pribadi (lihat 2.3).

Data yang dikarang, oleh kamu sendiri atau oleh AI, tidak dihitung. Nilai plus: minimal satu narasumber (Jalur A) adalah **pemilik** UMKM nyata yang sejenis dengan kasusmu, dan izinnya tercatat. Plus ini menaikkan nilai satu tingkat, hanya kalau hitungan polamu di `03` cocok dengan data di file ini.

## 2. Cara mengerjakan

### 2.1 Wawancara singkat: tanya kejadian, bukan pendapat

Pakai tiga aturan dari Rob Fitzpatrick, *The Mom Test* (2013):

1. Bicarakan hidup dan pekerjaan mereka, bukan ide aplikasimu.
2. Tanyakan kejadian spesifik yang sudah terjadi, bukan pendapat atau rencana ke depan.
3. Lebih banyak mendengar daripada bicara.

Orang cenderung menjawab "iya, bagus" kalau ditanya pendapat, supaya sopan. Kejadian nyata lebih sulit dikarang. Bandingkan:

| Pertanyaan buruk (pendapat atau masa depan) | Pertanyaan baik (kejadian nyata) |
|---|---|
| "Bapak butuh aplikasi tiket servis?" | "Kapan terakhir ada jam pelanggan yang tertukar? Ceritakan dari awal." |
| "Janji ambil sering meleset, ya?" | "Minggu lalu, berapa pelanggan yang datang tapi jamnya belum jadi?" |
| "Berapa lama biasanya servis mesin?" | "Jam terakhir yang diservis mesinnya, masuk hari apa dan selesai hari apa?" |
| "Kalau ada aplikasinya, Bapak mau pakai?" | "Sekarang titipan jam dicatat di mana? Boleh saya lihat?" |

Tips praktis:

- 10 sampai 15 menit per narasumber cukup. Siapkan 6 sampai 8 pertanyaan, pakai minimal 5.
- Setiap jawaban yang menarik, susul dengan "Lalu apa yang Bapak/Ibu lakukan?" atau "Itu terjadi berapa kali bulan ini?"
- Catat angka, nama hari, dan kejadian. Jangan mencatat kesimpulanmu sendiri sebagai jawaban.
- Jangan menceritakan ide aplikasimu sampai wawancara selesai.

### 2.2 Mengumpulkan 20 transaksi

1. Tentukan kolom dulu (minimal 5), misalnya waktu, barang atau jasa, jumlah, harga, dan catatan masalah.
2. Ambil 20 transaksi **berturut-turut**, bukan memilih yang menarik saja. Pilihan yang disaring membuat pola palsu.
3. Tulis sumbernya: buku nota pemilik, rekap kasir, atau pengamatan langsung di jam tertentu.

### 2.3 Izin dan privasi

Repo kamu **public**. Siapa pun bisa membacanya.

- Minta izin lisan, jelaskan bahwa data dipakai untuk tugas kuliah dan akan tampil di internet tanpa nama. Tulis hasilnya: `Izin: ya (lisan)`.
- Pakai kode: narasumber `N1`, pelanggan `P-01`, transaksi `T01`.
- **Jangan** menulis nama lengkap, nomor HP, alamat rumah, plat nomor, atau foto wajah. Jangan mengunggah foto nota yang memuat nama atau nomor pelanggan.
- Nama usaha hanya ditulis kalau pemiliknya mengizinkan. Kalau tidak, tulis jenis dan wilayahnya, misalnya "laundry kiloan dekat kampus".

Dasar hukumnya: UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.

> [!CAUTION]
> **Data pribadi nyata di repo menurunkan nilai.** Kalau nama lengkap, nomor HP, alamat rumah, plat nomor, atau foto wajah narasumber atau pelanggan ada di file mana pun di repo, kriteria *Pattern & data lapangan* di PTS langsung bernilai Kurang. Di PAS, data pribadi nyata di repo atau di video membuat kriteria *Prototipe* langsung Kurang.

### 2.4 Peran AI minggu ini

AI boleh membantu menyusun daftar pertanyaan atau memeriksa apakah pertanyaanmu menanyakan pendapat. AI **tidak boleh** mengarang jawaban atau transaksi. Catat pemakaiannya di `prompt-journal.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto** (kios servis jam kecil; masalahnya: jam pelanggan tertukar dan janji ambil sering meleset). Kasus ini tidak ada di bank kasus. **Data fiktif untuk keperluan pembelajaran.** Contoh ini memakai Jalur B.

**Jalur:** B (transaksi)

**Sumber dan izin:** buku nota Pak Darto, 20 tiket berturut-turut sejak Senin pekan pertama pengamatan. Disalin di kios dengan izin lisan Pak Darto (`Izin: ya (lisan)`). Nama dan nomor HP pelanggan tidak disalin. Hari ditulis sebagai "hari ke-": hari ke-1 = Senin, hari ke-7 = Minggu (kios tutup).

<details>
<summary><b>Lihat 20 baris transaksi contoh</b></summary>

| Kode | Masuk (hari ke-) | Pekerjaan | Ciri jam | Janji ambil (hari ke-) | Selesai (hari ke-) | Biaya (Rp) | Catatan |
|---|---|---|---|---|---|---|---|
| T01 | 1 | Baterai | analog perak, rantai | 1 | 1 | 25.000 | |
| T02 | 1 | Mesin | analog hitam, kulit | 3 | 4 | 150.000 | pelanggan datang hari ke-3, belum jadi |
| T03 | 2 | Tali | digital hitam, karet | 2 | 2 | 35.000 | |
| T04 | 2 | Kaca | analog emas, rantai | 4 | 3 | 60.000 | |
| T05 | 2 | Baterai | digital biru, karet | 2 | 2 | 25.000 | |
| T06 | 3 | Mesin | analog hitam, kulit | 5 | 8 | 150.000 | tertukar dengan T02 |
| T07 | 3 | Baterai | analog putih, kulit | 3 | 3 | 25.000 | |
| T08 | 4 | Kaca | digital hitam, karet | 6 | 5 | 60.000 | |
| T09 | 4 | Baterai | analog perak, rantai | 4 | 4 | 25.000 | |
| T10 | 4 | Tali | analog cokelat, kulit | 4 | 4 | 40.000 | |
| T11 | 5 | Mesin + Kaca | analog perak, rantai | 8 | 10 | 200.000 | pelanggan tanya lewat WA 2 kali |
| T12 | 5 | Baterai | digital hitam, karet | 5 | 5 | 25.000 | |
| T13 | 6 | Kaca | analog emas, kulit | 8 | 8 | 60.000 | |
| T14 | 6 | Baterai | analog hitam, kulit | 6 | 6 | 25.000 | |
| T15 | 8 | Mesin | analog hitam, kulit | 10 | 11 | 150.000 | hampir tertukar dengan T16 |
| T16 | 8 | Kaca | analog hitam, kulit | 10 | 9 | 60.000 | hampir tertukar dengan T15 |
| T17 | 9 | Tali | digital putih, karet | 9 | 9 | 35.000 | |
| T18 | 9 | Baterai | analog emas, rantai | 9 | 9 | 25.000 | |
| T19 | 10 | Mesin | digital hitam, karet | 12 | 13 | 150.000 | |
| T20 | 11 | Baterai | analog perak, kulit | 11 | 11 | 25.000 | |

</details>

**Temuan awal**

| Kode | Temuan | Bukti |
|---|---|---|
| TA1 | Ganti baterai dan ganti tali selalu selesai di hari yang sama dengan hari masuk. | T01, T03, T05, T07, T09, T10, T12, T14, T17, T18, T20 |
| TA2 | Janji ambil yang meleset selalu pekerjaan mesin. | T02, T06, T11, T15, T19 |
| TA3 | Jam yang tertukar atau hampir tertukar sama-sama analog hitam bertali kulit, dan semuanya menginap. | T02, T06, T15, T16 |

Perhatikan: temuan awal hanya menyebut apa yang terlihat. Menghitung dan menyimpulkan baru dilakukan di `03`.

## 4. Cek sebelum commit

- [ ] Satu jalur sudah lengkap: 3 narasumber dengan masing-masing 5 pertanyaan dan 1 kutipan, **atau** 20 baris transaksi dengan 5 kolom.
- [ ] Setiap pertanyaan menanyakan kejadian yang sudah terjadi, bukan pendapat atau rencana.
- [ ] Ada 3 temuan awal dan setiap temuan menyebut kode buktinya.
- [ ] Tidak ada nama lengkap, nomor HP, alamat, plat nomor, atau foto wajah di file ini.
- [ ] Bagian jalur yang tidak dipakai (5.3A atau 5.3B) sudah dihapus.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### 5.1 Jalur

Jalur A: wawancara 3 narasumber (N1 pemilik, N2 kasir/pelayan, N3 pelanggan rombongan). Setiap narasumber ditanya 5 kejadian nyata yang terakhir dialami, ditambah 1 kutipan langsung.

### 5.2 Sumber dan izin

Data berasal dari wawancara langsung yang saya lakukan sendiri dengan tiga orang. Wawancara direkam suara dengan izin lisan yang diucapkan di awal rekaman. Rekaman disimpan di luar repo, tidak diunggah, dan akan dihapus setelah nilai keluar. Jawaban ditulis ulang dengan kode N1 sampai N3, tanpa nama, nomor HP, alamat, atau foto. Nama kedai tidak ditulis sesuai kesepakatan dengan narasumber.

### 5.3A Narasumber

**N1**

| Peran | Hubungan | Cara dan lama | Izin |
|---|---|---|---|
| Pemilik kedai mie ayam dan bakso (usaha 4 tahun, 3 karyawan, pencatatan nota kertas dan buku tulis) | [ngobrol dengan saya] | [telepon], menit | Izin lisan di awal rekaman: direkam, dipakai untuk tugas kuliah, nama tidak ditulis |

| Kode | Pertanyaan | Jawaban ringkas |
|---|---|---|
| N1-P1 | Kapan terakhir ada rombongan yang bayarnya sendiri-sendiri? | Sabtu, 5 Des 2026, sekitar 19.00. Rombongan 6 orang. Pesanan dicatat per meja, jadi kasir menghitung ulang pesanan tiap orang. Pembayaran sekitar 10–12 menit. |
| N1-P2 | Kapan terakhir ada pelanggan yang pindah atau gabung meja padahal sudah memesan? | Minggu, 6 Des 2026, sekitar 13.00. 2 pelanggan meja 3 bergabung ke 3 pelanggan meja 4. Catatan tidak langsung dipindah, sebagian pesanan tercatat di meja 3 dan sebagian di meja 4. Diselesaikan dengan memeriksa nota satu per satu. |
| N1-P3 | Kapan terakhir ada item yang terlewat ditagih atau tertagih dua kali? | Jumat, 4 Des 2026, sekitar 12.30. Tambahan 2 es teh (Rp10.000) disampaikan langsung ke pelayan, tidak dicatat di nota awal, jadi tidak masuk tagihan. Selisih diketahui sore hari saat mencocokkan nota dan uang kas. Tidak ditagihkan kembali. |
| N1-P4 | Kapan terakhir ada meja yang dikira sudah kosong atau lunas padahal belum? | Sabtu, 5 Des 2026, sekitar 20.00. Pelanggan meninggalkan meja 2, pelayan mengira sudah bayar, kasir menemukan nota belum dibayar (masih di kasir). Pemilik meminta pelayan memastikan status bayar sebelum meja dibersihkan. |
| N1-P5 | Kapan terakhir ada rombongan yang harus menunggu meja kosong? | Minggu, 6 Des 2026, sekitar 12.15. Rombongan 5 orang, sebagian besar meja terpakai. Perkiraan tunggu 15 menit, kenyataannya sekitar 18 menit di depan kedai. Perkiraan didasarkan pada kondisi pelanggan yang sedang makan. |

Kutipan langsung (N1-K):

> “Kalau lagi ramai, yang paling bikin repot itu pesanan tambahan sama pembayaran yang harus dipisah. Kadang nota harus dicek satu-satu lagi.”

**N2**

| Peran | Hubungan | Cara dan lama | Izin |
|---|---|---|---|
| Kasir/pelayan kedai mie ayam dan bakso (bekerja 1 tahun 6 bulan: mencatat pesanan, melayani, menerima pembayaran) | [ngobrol dengan saya] | [telepon], [menit] | Izin lisan di awal rekaman: direkam, dipakai untuk tugas kuliah, nama tidak ditulis |

| Kode | Pertanyaan | Jawaban ringkas |
|---|---|---|
| N2-P1 | Kapan terakhir ada rombongan yang bayarnya sendiri-sendiri? | Sabtu, 5 Des 2026, sekitar 19.30. Rombongan 7 orang. Pesanan ada di satu nota per meja, kasir menanyakan ulang pesanan masing-masing. Pembayaran sekitar 12 menit sambil melayani pelanggan lain yang mengantre. |
| N2-P2 | Kapan terakhir ada pelanggan yang pindah atau gabung meja padahal sudah memesan? | Senin, 7 Des 2026, sekitar 13.15. 2 pelanggan pindah dari meja 1 ke meja 3 menyusul teman. Pesanan sudah di nota meja 1, perpindahan hanya disampaikan lisan. Saat bayar, kasir memeriksa dua nota. |
| N2-P3 | Kapan terakhir ada item yang terlewat ditagih atau tertagih dua kali? | Selasa, 8 Des 2026, sekitar 12.45. Tambahan 1 bakso dan 1 es jeruk (Rp22.000) dicatat di kertas terpisah saat ramai, tidak masuk nota utama. Ketahuan saat pelanggan bertanya kenapa tagihan lebih rendah dari pesanan. Kasir menghitung ulang. |
| N2-P4 | Kapan terakhir ada meja yang dikira sudah kosong atau lunas padahal belum? | Rabu, 9 Des 2026, sekitar 13.00. Pelanggan meja 5 pergi, kasir mengira sudah bayar karena tidak ada nota di meja. Nota ternyata masih di dekat tempat pemesanan. Pelayan menghubungi pelanggan yang masih di sekitar kedai untuk menyelesaikan pembayaran. |
| N2-P5 | Kapan terakhir ada rombongan yang harus menunggu meja kosong? | Minggu, 6 Des 2026, sekitar 12.30. Rombongan 4 orang. Kasir memperkirakan 10 menit, kenyataannya sekitar 20 menit. Selama menunggu kasir beberapa kali memeriksa meja yang mulai kosong. |

Kutipan langsung (N2-K):

> “Kalau meja pindah atau pesanan tambah, kita harus ingat lagi catatan sebelumnya. Apalagi kalau lagi ramai, takut ada yang kelewat.”

**N3**

| Peran | Hubungan | Cara dan lama | Izin |
|---|---|---|---|
| Pelanggan yang sering makan berombongan (2–3 kali seminggu, biasanya bersama teman atau rekan) | [ngobrol dengan saya] | [telepon], [menit] | Izin lisan di awal rekaman: direkam, dipakai untuk tugas kuliah, nama tidak ditulis |

| Kode | Pertanyaan | Jawaban ringkas |
|---|---|---|
| N3-P1 | Kapan terakhir makan berombongan di kedai mie ayam atau bakso? Berapa orang dan bagaimana cara bayarnya? | Jumat, 4 Des 2026, sekitar 19.00. Bersama 5 teman (6 orang), bayar sendiri-sendiri. Kasir memeriksa nota dan menanyakan pesanan tiap orang. Pembayaran sekitar 8–10 menit. |
| N3-P2 | Kapan terakhir rombonganmu pindah atau gabung meja setelah memesan? | Sabtu, 5 Des 2026, sekitar 18.30. Datang bersama 3 teman di meja 2. Setelah memesan, 2 teman lain datang dan mereka bergabung ke meja 3. Sudah diberi tahu ke pelayan, tetapi saat bayar kasir perlu memastikan pesanan awal dan tambahan tidak tercampur dengan meja lain. |
| N3-P3 | Kapan terakhir tagihanmu salah? | Minggu, 6 Des 2026, sekitar 13.00. Makan bersama 3 teman. 1 es teh tercatat dua kali (selisih Rp5.000). Disadari saat memeriksa nota sebelum bayar, kasir memperbaiki jumlah. |
| N3-P4 | Kapan terakhir menunggu meja kosong? Berapa lama? | Minggu, 6 Des 2026, sekitar 12.30. Bersama 4 teman (5 orang). Pelayan memperkirakan 10 menit, kenyataannya sekitar 18 menit. Selama menunggu tidak ada informasi pasti meja mana yang kosong lebih dulu. |
| N3-P5 | Kapan terakhir meminta bayar terpisah dari teman? Berapa lama prosesnya di kasir? | Senin, 7 Des 2026, sekitar 19.00. Bersama 4 teman (5 orang). Kasir menghitung ulang pesanan dari nota yang ada. Proses sekitar 9 menit, tidak ada kesalahan nominal setelah dicek ulang. |

Kutipan langsung (N3-K):

> “Sebenarnya kalau makan bareng itu gampang, cuma pas bayar sendiri-sendiri kadang harus nunggu karena kasir hitung pesanan satu-satu.”

### 5.4 Temuan awal

**TA1.** Pada rombongan yang minta bayar sendiri-sendiri, kasir menghitung ulang pesanan tiap orang dan prosesnya tercatat 8 sampai 12 menit. Bukti: N1-P1, N2-P1, N3-P1, N3-P5, N3-K.

**TA2.** Pesanan tambahan yang tidak masuk nota utama atau tercatat dobel membuat tagihan meleset sebesar Rp5.000 sampai Rp22.000. Bukti: N1-P3, N2-P3, N3-P3, N1-K, N2-K.

**TA3.** Saat pelanggan pindah atau gabung meja, catatan tidak ikut pindah dan nota harus dicek satu per satu. Meja juga pernah dikira sudah bayar padahal belum, dan perkiraan waktu tunggu meja (10–15 menit) lebih pendek dari waktu tunggu sebenarnya (18–20 menit). Bukti: N1-P2, N2-P2, N3-P2, N1-P4, N2-P4, N1-P5, N2-P5, N3-P4.
