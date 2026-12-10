# 03 · Pattern & Abstraction: Pola, Model Data, dan yang Diabaikan

**Minggu:** PTS−2 · **Dinilai di:** PTS, kriteria *Pattern & data lapangan* (bagian 5.1, bersama `01`) dan *Abstraction* (bagian 5.2 dan 5.3), masing-masing 15 poin

> [!TIP]
> **Pilar CT yang dilatih: Pattern Recognition dan Abstraction.** Pattern Recognition: menemukan apa yang berulang di data dan membuktikannya dengan hitungan. Abstraction: memutuskan data apa yang disimpan aplikasi, dan berani membuang sisanya dengan alasan.

## 1. Yang harus ada

**5.1 Pola**

- [ ] **Minimal 3 pola.**
- [ ] Setiap pola punya **hitungan berbentuk "x dari y"** (misalnya "5 dari 20 tiket"), bukan kata "sering" atau "kebanyakan".
- [ ] Setiap pola menyebut **kode bukti** dari `01` (N atau T).
- [ ] Setiap pola punya **akibat untuk desain**: FW, atribut, atau aturan yang lahir dari pola itu.

**5.2 Model data**

- [ ] **Minimal 2 entitas**, masing-masing dengan **minimal 3 atribut**.
- [ ] Setiap atribut punya **tipe** (teks, angka, tanggal, ya/tidak, daftar) dan **contoh nilai**.
- [ ] Setiap entitas punya **1 atribut kunci** (nilai unik, ditandai `PK`).
- [ ] Setiap atribut **dipakai** oleh minimal satu FW, Tantangan Bonus, atau pola. Atribut yang tidak dipakai siapa pun pindahkan ke 5.3.
- [ ] Hubungan antarentitas ditulis, dengan `erDiagram` Mermaid atau satu kalimat.

**5.3 Yang sengaja diabaikan**

- [ ] **Minimal 3 hal**, masing-masing dengan **alasan** yang menunjuk ke data, pola, atau FW.

## 2. Cara mengerjakan

### 2.1 Mencari pola

1. **Hitung per kategori.** Berapa transaksi per jenis barang, per hari, per kanal? Berapa narasumber yang menyebut kejadian yang sama?
2. **Bandingkan kelompok.** Kalau ada baris bermasalah, apa yang sama di antara baris-baris itu dan berbeda dari baris lain?
3. **Cari kata "selalu" dan "tidak pernah"** di datamu, lalu buktikan dengan hitungan.
4. **Tulis penyebutnya.** "5 janji meleset" tidak berarti apa-apa tanpa "dari berapa". Hitung sendiri, misalnya dengan `COUNTIF` di spreadsheet atau mencentang baris satu per satu.

AI sering salah menghitung dari tabel yang ditempel. Kalau kamu memakai AI untuk menghitung, cocokkan hasilnya dengan hitunganmu sendiri, lalu catat di `prompt-journal.md`.

### 2.2 Membuat model data

1. Tulis kata benda yang muncul di Fitur Wajib dan pola. Itu calon **entitas** (tiket, menu, kamar) dan **atribut** (nomor, harga, status).
2. Untuk setiap atribut, tanya: **FW mana yang membaca atau mengubahnya?** Tidak ada jawaban berarti atribut itu dibuang.
3. Pilih satu **kunci** per entitas: nilai yang tidak mungkin sama untuk dua data (nomor tiket, kode menu). Nama orang bukan kunci.
4. Pakai nama atribut yang sama persis di `04-algorithm.md` dan di kode. Format yang dianjurkan: `camelCase`, misalnya `janjiAmbil`.

### 2.3 Memilih yang diabaikan

Abstraksi yang baik terlihat dari apa yang dibuang. Calon yang biasa dibuang: data yang tidak dibaca FW, detail yang tidak mengubah keputusan, dan data pribadi yang tidak perlu.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**, memakai 20 transaksi contoh di `01-data-lapangan.md`. **Data fiktif untuk keperluan pembelajaran.** Hari ke-7 adalah Minggu, kios tutup; "hari kerja" berarti Senin sampai Sabtu.

### Pola

| Kode | Pola | Hitungan | Bukti | Akibat untuk desain |
|---|---|---|---|---|
| P1 | Ganti baterai dan ganti tali selesai di hari masuk dan tidak pernah tertukar. | 11 dari 20 tiket selesai di hari masuk (8 baterai, 3 tali); 0 dari 11 tertukar | T01, T03, T05, T07, T09, T10, T12, T14, T17, T18, T20 | Tiket bernomor (FW1) hanya untuk 9 jam yang menginap. |
| P2 | Janji ambil selalu "dua hari lagi" (Minggu digeser ke Senin), apa pun pekerjaannya. Pekerjaan mesin selalu meleset, kaca tidak pernah. | Janji "dua hari" pada 9 dari 9 jam menginap. Mesin meleset 5 dari 5, lama nyata 3 sampai 4 hari kerja. Kaca meleset 0 dari 4, lama nyata 1 hari kerja | Mesin: T02, T06, T11, T15, T19. Kaca: T04, T08, T13, T16 | Atribut `estimasiHari` per jenis pekerjaan, diambil dari lama terlama yang teramati: mesin 4, kaca 1. Dipakai FW2. |
| P3 | Semua jam yang tertukar atau hampir tertukar adalah jam menginap berciri analog hitam bertali kulit. | 4 dari 9 jam yang menginap berciri analog hitam bertali kulit, dan keempatnya terlibat dalam 2 kejadian tertukar atau hampir tertukar. 0 dari 11 jam yang selesai di tempat terlibat | Tertukar: T02 dan T06; T15 dan T16. Menginap lain: T04, T08, T11, T13, T19 | Ciri jam tidak bisa menjadi pengenal. Setiap jam menginap diberi `noTiket` unik (FW1). |

### Model data

```mermaid
erDiagram
    TIKET }o--|{ JENIS_PEKERJAAN : "memuat"
    TIKET {
        string noTiket PK "D-005, tidak pernah dipakai ulang"
        string panggilan
        string noWa
        string ciriJam
        string kodePekerjaan "daftar kode, satu atau lebih"
        date tglMasuk
        date janjiAmbil "hasil FW2"
        string status "menginap, siap, diambil"
    }
    JENIS_PEKERJAAN {
        string kode PK
        string nama
        int estimasiHari "hari kerja"
    }
```

Satu tiket memuat satu atau lebih jenis pekerjaan; satu jenis pekerjaan bisa muncul di banyak tiket.

| Entitas | Atribut | Tipe | Contoh nilai | Dipakai oleh |
|---|---|---|---|---|
| TIKET | `noTiket` (PK) | teks | `D-005` | FW1, FW3, P3 |
| TIKET | `panggilan` | teks | `Bu Sum` | FW1, FW3 |
| TIKET | `noWa` | teks | `628xxxxxxxxxx` (disamarkan di dokumen ini) | Bonus (pesan wa.me) |
| TIKET | `ciriJam` | teks | `analog perak, rantai` | FW1 (keterangan, bukan pengenal; P3) |
| TIKET | `kodePekerjaan` | daftar teks | `["MSN", "KCA"]` | FW2 |
| TIKET | `tglMasuk` | tanggal | Jumat, hari ke-5 | FW2 |
| TIKET | `janjiAmbil` | tanggal | Rabu, hari ke-10 (hasil FW2) | FW2, FW3 |
| TIKET | `status` | teks | `menginap` (pilihan: `menginap`, `siap`, `diambil`) | FW3 |
| JENIS_PEKERJAAN | `kode` (PK) | teks | `MSN` | FW2 |
| JENIS_PEKERJAAN | `nama` | teks | `Servis mesin` | FW1 |
| JENIS_PEKERJAAN | `estimasiHari` | angka | `4` | FW2, P2 |

Contoh nilai TIKET diambil dari satu tiket, T11 (tiket menginap kelima, jadi `D-005`). Di aplikasi, tanggal disimpan sebagai tanggal kalender; di dokumen ini ditulis sebagai "hari ke-" supaya cocok dengan data `01`.

Isi tabel `JENIS_PEKERJAAN`: `BAT` ganti baterai 0, `TLI` ganti tali 0, `KCA` ganti kaca 1, `MSN` servis mesin 4 (hari kerja). Pekerjaan baterai dan tali tetap ada di tabel karena jam yang menginap bisa juga minta ganti baterai.

### Yang sengaja diabaikan

| Hal | Alasan |
|---|---|
| Jam yang selesai di tempat (baterai, tali) tidak diberi tiket | P1: 11 dari 20 selesai di hari masuk dan 0 tertukar. Tiket untuk mereka hanya menambah antrean ketik. |
| Merek dan model jam | Tidak ada di nota dan tidak dibaca FW1 sampai FW3. `ciriJam` cukup sebagai keterangan. |
| Pelanggan sebagai entitas sendiri (riwayat servis per orang) | Tidak ada FW yang membutuhkan riwayat. `panggilan` dan `noWa` cukup disimpan di tiket. |
| Biaya servis | Tetap ditulis di nota kertas Pak Darto. Tidak dibaca FW1 sampai FW3. |

## 4. Cek sebelum commit

- [ ] Ada 3 pola, masing-masing dengan hitungan "x dari y", kode bukti, dan akibat untuk desain.
- [ ] Hitungan sudah kucocokkan sendiri dengan data di `01`, bukan hanya dari jawaban AI.
- [ ] Ada 2 entitas dengan masing-masing 3 atribut bertipe, contoh nilai, dan 1 kunci.
- [ ] Setiap atribut punya isian "Dipakai oleh".
- [ ] Ada 3 hal yang sengaja diabaikan, masing-masing dengan alasan.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### 5.1 Pola

| Kode | Pola | Hitungan ("x dari y") | Bukti | Akibat untuk desain |
|---|---|---|---|---|
| P1 | Rombongan yang bayar sendiri-sendiri selalu dihitung ulang manual oleh kasir, dan prosesnya memakan waktu. | 4 dari 4 kejadian bayar terpisah dihitung ulang manual. Lama prosesnya 8 sampai 12 menit. Diceritakan oleh 3 dari 3 narasumber. | N1-P1, N2-P1, N3-P1, N3-P5 | Setiap item pesanan menyimpan siapa pembayarnya (`dibayarOleh`). Tagihan per orang dan sisa tagihan dihitung otomatis dari daftar item (FW3). |
| P2 | Tagihan meleset karena tambahan tidak masuk nota utama atau item tercatat dua kali. | 3 dari 3 narasumber menceritakan tagihan yang meleset (selisih Rp5.000 sampai Rp22.000). Penyebabnya: 2 dari 3 tambahan tidak masuk nota utama, 1 dari 3 tercatat dua kali. | N1-P3, N2-P3, N3-P3 | Semua item, termasuk tambahan, masuk satu daftar pesanan milik mejanya. Total dihitung dari daftar, tidak dicatat di kertas terpisah (FW2). |
| P3 | Saat pelanggan pindah atau gabung meja setelah memesan, catatan tidak ikut pindah. | 3 dari 3 narasumber menceritakan kejadian ini. Di 3 dari 3 kejadian, kasir harus memeriksa lebih dari satu nota atau memastikan pesanan tidak tercampur. | N1-P2, N2-P2, N3-P2 | Item menempel ke meja lewat `mejaId`. Pindah atau gabung meja berarti mengganti `mejaId` item beserta status bayarnya, sehingga item tidak hilang dan tidak terbayar dua kali (FW4). |
| P4 | Meja dikira sudah bayar atau lunas padahal belum. | 2 dari 2 narasumber staf (N1, N2) menceritakan kejadian ini, masing-masing 1 kejadian. | N1-P4, N2-P4 | Status meja diturunkan dari kondisi item, bukan dari ingatan atau ada tidaknya nota di meja (FW1). |
| P5 | Perkiraan waktu tunggu meja lebih pendek dari kenyataan. | 3 dari 3 narasumber: perkiraan 10 sampai 15 menit, kenyataan 18 sampai 20 menit. | N1-P5, N2-P5, N3-P4 | `waktuMulai` dan `jumlahOrang` per meja disimpan untuk menghitung rata-rata lama makan (Tantangan Bonus). |

### 5.2 Model data

```mermaid
erDiagram
    MEJA ||--o{ PESANAN : "memuat"
    MEJA {
        string id PK
        string nama
        string status
        int jumlahOrang
        string waktuMulai
    }
    PESANAN {
        string id PK
        string mejaId
        string menu
        int harga
        int jumlah
        string dibayarOleh
    }
```

Hubungan antarentitas (satu kalimat): satu meja memuat nol sampai banyak pesanan, dan setiap pesanan terhubung ke tepat satu meja lewat `pesanan.mejaId = meja.id`.

| Entitas | Atribut | Tipe | Contoh nilai | Dipakai oleh |
|---|---|---|---|---|
| MEJA | `id` (PK) | teks | `M1` | FW1, FW2, FW4, P3 |
| MEJA | `nama` | teks | `Meja 1` | FW1 |
| MEJA | `status` | teks | `bayar_sebagian` (pilihan: `kosong`, `makan`, `bayar_sebagian`, `lunas`; dihitung dari pesanan) | FW1, P4 |
| MEJA | `jumlahOrang` | angka | `5` | Bonus, P5 |
| MEJA | `waktuMulai` | teks (jam) | `19:05` | Bonus, P5 |
| PESANAN | `id` (PK) | teks | `P007` | FW2, FW4 |
| PESANAN | `mejaId` | teks | `M1` | FW2, FW4, P3 |
| PESANAN | `menu` | teks | `Mie ayam` | FW2, FW3, P2 |
| PESANAN | `harga` | angka | `15000` | FW3, P2 |
| PESANAN | `jumlah` | angka | `2` | FW2, FW3, P2 |
| PESANAN | `dibayarOleh` | teks | `Orang 1` (kosong = belum dibayar) | FW1, FW3, FW4, P1 |

### 5.3 Yang sengaja diabaikan

| Hal | Alasan (tunjuk data, pola, atau FW) |
|---|---|
| Metode pembayaran (tunai, QRIS, transfer) dan kembalian | Tidak ada satu pun dari 15 jawaban di `01` yang menyebut masalah di metode bayar. Masalahnya di item mana yang sudah dan belum dibayar (P1, FW3). |
| Stok bahan dan ketersediaan menu | Tidak muncul di 15 jawaban `01` dan tidak dibaca FW1 sampai FW4. |
| Nama dan identitas pelanggan | FW3 cukup memakai label `Orang 1`, `Orang 2`. Menghindari data pribadi di repo publik. |