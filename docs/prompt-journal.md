# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | 5 | J02, J03, J04, J05 | Decomposition, Pattern Recognition, Abstraction, Algorithm Design |
| PAS | belum, diisi setelah `v-pts` | belum | belum |

### Fase PTS

Salin blok di bawah ini untuk setiap entri. Nomori berurutan (J01, J02, dan seterusnya) dan lanjutkan nomornya di fase PAS.

#### J01 · Memetakan Fitur Wajib kasus 41

**Tanggal:** 21 November 2026, minggu kickoff

**Tujuan:** Memecah butir Fitur Wajib kasus no. 41 menjadi FW1 sampai FW4 dan Bonus untuk README bagian 5.

**Prompt:**

> ini untuk Panduan untuk project PTS dan PAS , jadi kalian nanti memilih 1 Siswa = 1 Use Case di {...} , isi NIM dan Nama kalian di kolom J dan K.

>dosen said untuk project ini individu, karena saya ingin dari kalian semua bisa berkembang secara personal, mengingat perkembangan teknologi yang cepat, kalau ga di asah dari sekarang pasti kesulitan bersaing di dunia kerja / industry kedepannya. kalian bisa gunakan AI versi yang terbaik yang kalian punya

>nah sekarang lu bantu gw untuk megerjaka uts terlebih dahulu untuk matakuliah computer vision ini bantu gw harus apa gimana sesuai dengan panduan yang dia kasih dan niatnya gw ambil nomor 41 sesuai ss gw kerjakan dengan lengkap detail dan menyelurruh tanpa adanya bug/cacad/kesalahan mikro maupun makro serta interaksinya juga jelas dan bisa membuat gw mendapatkan nilai pts dan pas sesuai dengan langkah langkah dengan sempurna tetapi tetap jaga project ini seperti buatann mahasiswa sistem informasi Muhammad Rizky Ilham nim 23120110001 Semester 7 

**Ringkasan jawaban AI:** AI membaca panduan PDF dan README template, lalu memecah kolom Mandatory Feature kasus 41 menjadi 4 FW memakai aturan koma di luar kurung. Kolom Bonus Challange dijadikan satu baris Bonus. AI menduga kolom D adalah Fitur Wajib dan kolom E adalah bonus, lalu meminta saya mengecek header spreadsheet.

**Penilaian saya:** benar

**Koreksi & alasan:** Tidak ada yang perlu dikoreksi. Saya memeriksa dua hal. Pertama, header spreadsheet: kolom D berjudul Mandatory Feature (MVP) dan kolom E berjudul Bonus Challange, sesuai dugaan AI. Kedua, saya menghitung sendiri koma di luar kurung pada teks kolom D: ada 3 koma, jadi ada 4 butir, sama dengan FW1 sampai FW4. Hasilnya dipakai di README.md bagian 5 (commit b6cd0f2).

**Pilar CT:** Decomposition

#### J02 · Menyusun pertanyaan wawancara

**Tanggal:** 21 November 2026, minggu PTS−4

**Tujuan:** Menyusun pertanyaan wawancara untuk 3 narasumber (pemilik, kasir atau pelayan, pelanggan) di `docs/01-data-lapangan.md`.

**Prompt:**

> (tool AI: Claude) gass lanjut sesi 02

**Ringkasan jawaban AI:** AI memberi dua set pertanyaan, satu untuk pemilik dan kasir, satu untuk pelanggan, lengkap dengan pertanyaan susulan. Dua di antaranya (pertanyaan 4 untuk pemilik dan kasir, pertanyaan 5 untuk pelanggan) berbentuk "bagaimana biasanya", bukan kejadian yang sudah terjadi.

**Penilaian saya:** kurang

**Koreksi & alasan:** `docs/01-data-lapangan.md` bagian 2.1 meminta pertanyaan tentang kejadian spesifik yang sudah terjadi, bukan kebiasaan atau pendapat. Pertanyaan awal yang bermasalah: SALIN KEDUA PERTANYAAN AWAL DARI CHAT. Saya mengubah semua pertanyaan menjadi berawalan "Kapan terakhir ...". Bukti: bandingkan pertanyaan awal tadi dengan N1-P4, N2-P4, dan N3-P5 di tabel 5.3A `docs/01-data-lapangan.md`, commit d6c9d0d.

**Pilar CT:** Pattern Recognition

#### J03 · Draf pohon masalah

**Tanggal:** 10 Desember 2026, minggu PTS−3

**Tujuan:** Menyusun pohon masalah Mermaid untuk `docs/02-decomposition.md`.

**Prompt:**

> (tool AI: Claude)  kalo sudah aman gas lanjut sesi 3

**Ringkasan jawaban AI:** AI membuat pohon dengan 3 cabang tingkat 1, masing-masing 2 anak, dan FW1 sampai FW4 masing-masing di satu node. Tanda FW ditulis tanpa kurung (misalnya `A1a. FW2 Pesanan per meja: ...`), dan kalimat akar berbeda dari README bagian 2.

**Penilaian saya:** kurang

**Koreksi & alasan:** `docs/02-decomposition.md` bagian 1 meminta tanda `(FW...)` dan akar yang sama dengan README bagian 2, baris "kalimatku". Saya memperbaiki tanda FW menjadi `(FW2)` dan seterusnya, dan menyamakan kalimat akar dengan README. Bukti: bandingkan node di commit c13f002 (versi awal) dengan commit perbaikan HASH_COMMIT_PERBAIKAN.

**Pilar CT:** Decomposition

#### J04 · Draf pola dan model data

**Tanggal:** 10 Desember 2026, minggu PTS−2

**Tujuan:** Menyusun pola, model data, dan hal yang diabaikan untuk `docs/03-pattern-abstraction.md`.

**Prompt:**

> (tool AI: Claude) ini isi 01 02 lanjut 03 gas [lampiran: isi docs/01 dan docs/02]

**Ringkasan jawaban AI:** AI membuat tabel pola dengan hitungan "x dari y", dua entitas (meja dan pesanan), dan tiga hal yang diabaikan. Draf pertama memakai urutan bagian sendiri dan tabel entitas tanpa kolom "Contoh nilai" dan "Dipakai oleh".

**Penilaian saya:** kurang

**Koreksi & alasan:** `docs/03-pattern-abstraction.md` bagian 1 (5.2) mewajibkan setiap atribut punya tipe, contoh nilai, dan "dipakai oleh" FW, Bonus, atau pola, dengan bagian 5.1 Pola, 5.2 Model data, 5.3 Yang sengaja diabaikan. Saya memakai versi yang mengikuti template. Bukti: bandingkan kolom tabel entitas di draf awal dengan template bagian 5.2, dan lihat hasilnya di commit HASH_COMMIT_03.

**Pilar CT:** Abstraction

#### J05 · Draf flowchart dan pseudocode

**Tanggal:** 11 Desember 2026, minggu PTS−1

**Tujuan:** Menyusun flowchart dan pseudocode FW1 sampai FW4 untuk `docs/04-algorithm.md`.

**Prompt:**

> (tool AI: Claude)  oke udah lanjut ke docs 4 gas

**Ringkasan jawaban AI:** AI membuat flowchart, pseudocode, kasus tepi, dan uji tangan untuk FW1 sampai FW4. Pada FW4, flowchart punya keputusan "banyak pesanan dan total tagihan sama dengan sebelum?" dengan cabang "Tidak" yang membatalkan perubahan.

**Penilaian saya:** kurang

**Koreksi & alasan:** Versi kedua draf yang saya pakai (mengikuti template) tidak memuat keputusan itu. Saya memeriksa alasannya dengan contoh: pesanan P1 (Rp30.000) dan P2 (Rp18.000) ada di meja M1, lalu P1 dipindah ke meja M2. Sebelum: 2 pesanan, total 48.000. Sesudah: 2 pesanan, total 48.000. Yang berubah hanya `mejaId` P1, jadi keputusan itu selalu bernilai "Ya" dan cabang "Tidak" tidak pernah tercapai. Pemeriksaan total tagihan sebelum dan sesudah pindah dijadikan kasus uji di `05-testing.md`. Bukti: bandingkan teks draf FW4 pertama (saya simpan dari chat) dengan FW4 di commit HASH_COMMIT_04.

**Pilar CT:** Algorithm Design

### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.
