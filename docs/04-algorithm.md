# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · Status meja (kosong, makan, bayar sebagian, lunas)

**Input:** `mejaId` (teks, sama dengan `meja.id`) dan semua `pesanan` dengan `pesanan.mejaId` yang sama (atribut `dibayarOleh`).
**Output:** `meja.status` (teks): `kosong`, `makan`, `bayar_sebagian`, atau `lunas`. Status dihitung dari pesanan, tidak diketik manual.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca mejaId"]
    I --> A["daftar ← semua pesanan dengan pesanan.mejaId = mejaId; jumlahDibayar ← banyak pesanan di daftar yang dibayarOleh tidak kosong"]
    A --> D1{"daftar kosong?"}
    D1 -- "Ya" --> K["status ← kosong"]
    D1 -- "Tidak" --> D2{"jumlahDibayar sama dengan banyak daftar?"}
    D2 -- "Ya" --> L["status ← lunas"]
    D2 -- "Tidak" --> D3{"jumlahDibayar lebih dari 0?"}
    D3 -- "Ya" --> B["status ← bayar_sebagian"]
    D3 -- "Tidak" --> M["status ← makan"]
    K --> O["meja.status ← status"]
    L --> O
    B --> O
    M --> O
    O --> X(["Selesai"])
```

**Pseudocode**

```text
HITUNG_STATUS(mejaId)
  daftar ← semua pesanan dengan pesanan.mejaId = mejaId
  jumlahDibayar ← banyak pesanan di daftar yang dibayarOleh tidak kosong
  JIKA daftar kosong MAKA
    status ← "kosong"
  SELAIN ITU JIKA jumlahDibayar = banyak daftar MAKA
    status ← "lunas"
  SELAIN ITU JIKA jumlahDibayar > 0 MAKA
    status ← "bayar_sebagian"
  SELAIN ITU
    status ← "makan"
  meja[mejaId].status ← status
  KEMBALIKAN status
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | Meja berstatus `lunas` menerima pesanan tambahan yang `dibayarOleh`-nya masih kosong | Status turun otomatis menjadi `bayar_sebagian` | FW1; pola P4 (N1-P4, N2-P4: meja dikira sudah bayar padahal belum) |
| K2 | Meja tanpa satu pun pesanan | Status `kosong` | FW1 |

### FW2 · Pesanan per meja

**Input:** `mejaId` (teks), `menu` (teks), `harga` (angka), `jumlah` (angka).
**Output:** satu `pesanan` baru di meja itu dengan `dibayarOleh` kosong, `meja.status` terbarui, dan `meja.waktuMulai` terisi kalau ini pesanan pertama di meja kosong. Kalau input tidak valid: galat "Data pesanan tidak valid" dan data tidak berubah.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca mejaId, menu, harga, jumlah"]
    I --> D1{"mejaId tidak ada, menu kosong, harga kurang dari 1, atau jumlah kurang dari 1?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Data pesanan tidak valid"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> D2{"HITUNG_STATUS(mejaId) = kosong?"}
    D2 -- "Ya" --> W["meja.waktuMulai ← jam sekarang"]
    D2 -- "Tidak" --> P["Buat pesanan baru: id baru, mejaId, menu, harga, jumlah, dibayarOleh kosong"]
    W --> P
    P --> V["Simpan pesanan"]
    V --> T["HITUNG_STATUS(mejaId)"]
    T --> X
```

**Pseudocode**

```text
TAMBAH_PESANAN(mejaId, menu, harga, jumlah)
  JIKA mejaId tidak ada di daftar meja ATAU menu kosong ATAU harga < 1 ATAU jumlah < 1 MAKA
    KEMBALIKAN galat "Data pesanan tidak valid"
  JIKA HITUNG_STATUS(mejaId) = "kosong" MAKA
    meja[mejaId].waktuMulai ← jam sekarang
  baru ← pesanan baru dengan id = id baru, mejaId = mejaId, menu = menu,
         harga = harga, jumlah = jumlah, dibayarOleh = kosong
  simpan baru
  HITUNG_STATUS(mejaId)
  KEMBALIKAN baru
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K3 | `jumlah` = 0 (atau negatif), atau `menu` kosong | Ditolak dengan galat, tidak ada pesanan baru | FW2; pola P2 (N1-P3, N2-P3, N3-P3: item tercatat salah) |
| K4 | Pesanan kedua ditambahkan ke meja yang sudah berstatus `makan` | `waktuMulai` tidak berubah, hanya pesanan baru yang bertambah | FW2; Bonus (rata-rata lama makan butuh `waktuMulai` yang benar) |

### FW3 · Pisah tagihan per orang dengan pembayaran bertahap

**Input:** `mejaId` (teks), `pembayar` (teks, label seperti `Orang 1`), `daftarBayar` (daftar pasangan `pesananId` dan `porsi`, `porsi` = berapa porsi dari `pesanan.jumlah` yang dibayar).
**Output:** `pesanan.dibayarOleh` terisi, `total` yang dibayar `pembayar` itu, `sisa` tagihan meja, dan `meja.status` terbarui. Kalau ada pasangan yang tidak valid: galat "Item tidak valid atau sudah dibayar" dan tidak ada data yang berubah. Pembayaran bisa dilakukan beberapa kali oleh orang berbeda (bertahap).

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca mejaId, pembayar, daftarBayar"]
    I --> D1{"pembayar kosong atau daftarBayar kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Isi pembayar dan pilih item"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> D2{"Masih ada pasangan yang belum diperiksa?"}
    D2 -- "Ya" --> D3{"Pasangan tidak valid: pesanan tidak ada, bukan milik mejaId, sudah dibayar, porsi di luar 1 sampai pesanan.jumlah, atau pesananId ganda?"}
    D3 -- "Ya" --> E2["Tampilkan galat: Item tidak valid atau sudah dibayar"]
    E2 --> X
    D3 -- "Tidak" --> D2
    D2 -- "Tidak" --> T0["total ← 0"]
    T0 --> D4{"Masih ada pasangan yang belum dibayar?"}
    D4 -- "Ya" --> D5{"porsi kurang dari pesanan.jumlah?"}
    D5 -- "Ya" --> SP["Pecah: buat pesanan baru dengan jumlah = pesanan.jumlah - porsi dan dibayarOleh kosong, lalu pesanan.jumlah ← porsi"]
    D5 -- "Tidak" --> PB["pesanan.dibayarOleh ← pembayar; total ← total + pesanan.harga * pesanan.jumlah"]
    SP --> PB
    PB --> D4
    D4 -- "Tidak" --> SS["sisa ← jumlah harga * jumlah semua pesanan meja ini yang dibayarOleh kosong"]
    SS --> ST["HITUNG_STATUS(mejaId)"]
    ST --> O["Tampilkan total dan sisa"]
    O --> X
```

**Pseudocode**

```text
BAYAR(mejaId, pembayar, daftarBayar)
  JIKA pembayar kosong ATAU daftarBayar kosong MAKA
    KEMBALIKAN galat "Isi pembayar dan pilih item"
  sudahDicek ← daftar kosong
  UNTUK SETIAP (pesananId, porsi) DALAM daftarBayar
    p ← pesanan dengan pesanan.id = pesananId
    JIKA p tidak ada ATAU p.mejaId tidak sama dengan mejaId ATAU p.dibayarOleh tidak kosong
       ATAU porsi < 1 ATAU porsi > p.jumlah ATAU pesananId DALAM sudahDicek MAKA
      KEMBALIKAN galat "Item tidak valid atau sudah dibayar"
    tambahkan pesananId ke sudahDicek
  total ← 0
  UNTUK SETIAP (pesananId, porsi) DALAM daftarBayar
    p ← pesanan dengan pesanan.id = pesananId
    JIKA porsi < p.jumlah MAKA
      q ← pesanan baru dengan id = id baru, mejaId = p.mejaId, menu = p.menu,
          harga = p.harga, jumlah = p.jumlah - porsi, dibayarOleh = kosong
      simpan q
      p.jumlah ← porsi
    p.dibayarOleh ← pembayar
    total ← total + p.harga * p.jumlah
  sisa ← jumlah dari (pesanan.harga * pesanan.jumlah) semua pesanan dengan
         pesanan.mejaId = mejaId dan dibayarOleh kosong
  HITUNG_STATUS(mejaId)
  KEMBALIKAN total, sisa
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K5 | `Orang 2` mencoba membayar pesanan yang `dibayarOleh`-nya sudah terisi | Seluruh permintaan ditolak, tidak ada data berubah, tidak ada item terbayar dua kali | FW3; kasus 41 (item tidak boleh terbayar dua kali) |
| K6 | `porsi` lebih besar dari `pesanan.jumlah` (misalnya 3 dari 2) | Ditolak dengan galat | FW3 |
| K7 | `pesananId` yang sama muncul dua kali dalam satu `daftarBayar` | Ditolak, total tidak dihitung ganda | FW3; P1 (N1-P1, N2-P1: kasir menghitung ulang pesanan tiap orang) |

### FW4 · Pindah atau gabung meja tanpa item hilang atau terbayar dua kali

**Input:** `daftarPesananId` (daftar `pesanan.id` yang dipindah) dan `mejaTujuan` (teks, sama dengan `meja.id`). Memindahkan semua pesanan satu meja ke meja kosong = pindah meja. Memindahkan ke meja yang sudah berisi = gabung meja.
**Output:** `pesanan.mejaId` berubah menjadi `mejaTujuan`, `pesanan.dibayarOleh` tidak berubah, dan `meja.status` meja asal dan tujuan dihitung ulang. Kalau input tidak valid: galat dan tidak ada data yang berubah.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca daftarPesananId dan mejaTujuan"]
    I --> D1{"daftarPesananId kosong atau mejaTujuan tidak ada?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih item dan meja tujuan yang valid"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> D2{"Ada id yang tidak ditemukan di data pesanan?"}
    D2 -- "Ya" --> E2["Tampilkan galat: Item tidak ditemukan"]
    E2 --> X
    D2 -- "Tidak" --> M["Catat meja asal tiap item, lalu ubah pesanan.mejaId menjadi mejaTujuan; dibayarOleh tidak diubah"]
    M --> H["HITUNG_STATUS untuk setiap meja asal dan mejaTujuan"]
    H --> X
```

**Pseudocode**

```text
PINDAHKAN(daftarPesananId, mejaTujuan)
  JIKA daftarPesananId kosong ATAU mejaTujuan tidak ada di daftar meja MAKA
    KEMBALIKAN galat "Pilih item dan meja tujuan yang valid"
  UNTUK SETIAP id DALAM daftarPesananId
    JIKA tidak ada pesanan dengan pesanan.id = id MAKA
      KEMBALIKAN galat "Item tidak ditemukan"
  mejaTerdampak ← daftar berisi mejaTujuan
  UNTUK SETIAP id DALAM daftarPesananId
    p ← pesanan dengan pesanan.id = id
    JIKA p.mejaId belum ada di mejaTerdampak MAKA
      tambahkan p.mejaId ke mejaTerdampak
    p.mejaId ← mejaTujuan
  UNTUK SETIAP m DALAM mejaTerdampak
    HITUNG_STATUS(m)
  KEMBALIKAN "ok"
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K8 | Pesanan yang sudah dibayar (`dibayarOleh` terisi) dipindah ke meja tujuan berstatus `makan` | `dibayarOleh` ikut pindah, item tidak bisa ditagih lagi, meja tujuan menjadi `bayar_sebagian` | FW4; P3 (N1-P2, N2-P2, N3-P2) |
| K9 | `daftarPesananId` kosong | Ditolak dengan galat, tidak ada perubahan | FW4 |
| K10 | Gabung: semua pesanan meja 3 dipindah ke meja 4 | Meja 3 menjadi `kosong`; banyak pesanan dan total tagihan gabungan meja 3 dan 4 sama dengan sebelum dipindah | FW4; N1-P2 (2 pelanggan meja 3 bergabung ke meja 4) |

### Uji tangan: FW3

Input yang dicoba: meja M1 punya tiga pesanan yang semuanya belum dibayar. P1 Mie ayam, harga 15000, jumlah 2. P2 Bakso, harga 18000, jumlah 1. P3 Es teh, harga 5000, jumlah 2. Total tagihan = 30.000 + 18.000 + 10.000 = 58.000, status awal `makan`.

| Langkah | `total` | `sisa` | `meja.status` |
|---|---|---|---|
| Awal: P1, P2, P3 belum dibayar | 0 | 58.000 | makan |
| `Orang 1` bayar (P2, 1 porsi) dan (P1, 1 porsi). Pemeriksaan: kedua pasangan valid | 0 | 58.000 | makan |
| (P2, 1): porsi = `jumlah`, P2.`dibayarOleh` ← Orang 1 | 18.000 | - | - |
| (P1, 1): porsi 1 < `jumlah` 2, dibuat P4 (Mie ayam, jumlah 1, `dibayarOleh` kosong), P1.`jumlah` ← 1, P1.`dibayarOleh` ← Orang 1 | 33.000 | - | - |
| Hitung sisa: P4 (15.000) + P3 (10.000). Terbayar 2 dari 4 pesanan | 33.000 | 25.000 | bayar_sebagian |
| `Orang 2` bayar (P4, 1) dan (P3, 2): keduanya valid, porsi = `jumlah`, tidak ada pecah | 25.000 | - | - |
| Hitung sisa: tidak ada pesanan belum dibayar. Terbayar 4 dari 4 pesanan | 25.000 | 0 | lunas |
| `Orang 3` mencoba bayar (P2, 1): P2.`dibayarOleh` sudah terisi | - | - | lunas |

Output: `Orang 1` membayar 33.000, `Orang 2` membayar 25.000, jumlahnya 58.000 sama dengan total tagihan. Permintaan `Orang 3` ditolak dan tidak ada data yang berubah.