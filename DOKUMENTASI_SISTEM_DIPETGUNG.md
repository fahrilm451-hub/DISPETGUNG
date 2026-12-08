# Panduan Lengkap & Dokumentasi Sistem Pakar Diagnosis Penyakit Tanaman Jagung (**DIPETGUNG**)

Dokumen ini disusun sebagai referensi menyeluruh untuk memahami, mengoperasikan, mengembangkan, sekaligus mempresentasikan sistem pakar **DIPETGUNG** (*Diagnosa Penyakit Tanaman Jagung* — repositori `SISPAK-DISPETGUNG`). Penjelasan di dalamnya memadukan tiga sudut pandang sekaligus:

1. **Sudut Pandang Mahaguru Sistem Pakar** — landasan teori kecerdasan buatan klasik, arsitektur sistem pakar, *Forward Chaining*, dan kalkulus ketidakpastian *Certainty Factor*.
2. **Sudut Pandang Ahli Pakar Jagung (Agronomi & Proteksi Tanaman)** — konteks biologis hama/penyakit jagung, cara pengamatan gejala di lapangan, interpretasi hasil, dan catatan kritis atas pemetaan basis pengetahuan.
3. **Sudut Pandang Developer Profesional (Laravel Engineer)** — arsitektur perangkat lunak, skema basis data, alur HTTP/Session/ORM, validasi, penanganan *edge cases*, serta penjaminan mutu berbasis pengujian otomatis.

---

## Daftar Isi

1. [Gambaran Umum Sistem](#1-gambaran-umum-sistem)
2. [Konsep Dasar: Bagaimana Sistem Pakar Ini Berpikir?](#2-konsep-dasar-bagaimana-sistem-pakar-ini-berpikir)
3. [Perspektif Ahli Jagung: Basis Pengetahuan (13 Gangguan & 36 Gejala)](#3-perspektif-ahli-jagung-basis-pengetahuan-13-gangguan--36-gejala)
4. [Algoritma & Perhitungan Matematis (Forward Chaining + Certainty Factor)](#4-algoritma--perhitungan-matematis-forward-chaining--certainty-factor)
5. [Alur Kerja Sistem (End-to-End Flow)](#5-alur-kerja-sistem-end-to-end-flow)
6. [Arsitektur Teknis & Struktur Kode (Perspektif Developer)](#6-arsitektur-teknis--struktur-kode-perspektif-developer)
7. [Panduan Menjelaskan & Mempresentasikan Sistem ke Orang Awam](#7-panduan-menjelaskan--mempresentasikan-sistem-ke-orang-awam)
8. [Daftar Pertanyaan Umum (FAQ) Presentasi & Sidang/Demo](#8-daftar-pertanyaan-umum-faq-presentasi--sidangdemo)

---

## 1. Gambaran Umum Sistem

**DIPETGUNG** adalah aplikasi web berbasis **Laravel** yang berfungsi sebagai asisten pakar digital untuk mengidentifikasi kemungkinan **penyakit maupun hama utama tanaman jagung** berdasarkan gejala visual yang diamati pengguna di lahan.

| Aspek | Keterangan |
| :--- | :--- |
| **Nama Aplikasi** | DIPETGUNG (*Diagnosa Penyakit Tanaman Jagung*) |
| **Jenis Sistem** | Sistem Pakar Berbasis Aturan (*Rule-Based Expert System*) |
| **Metode Inferensi** | *Forward Chaining* (penalaran maju berbasis fakta/gejala) |
| **Metode Ketidakpastian** | *Certainty Factor* (CF) — mengolah bobot pakar & tingkat keyakinan pengguna |
| **Cakupan Basis Pengetahuan** | **13** kategori penyakit/hama (`P1`–`P13`) dan **36** indikator gejala (`G1`–`G36`) |
| **Teknologi Inti** | PHP `^8.3`, Laravel `^13.17`, Blade Templates, CSS (`dipetgung.css`), PHPUnit `^12.5` |
| **Fitur Utama** | Halaman Beranda & Cara Kerja, Kuesioner Diagnosa (`G1`–`G36`), Hasil Diagnosa & Transparansi Perhitungan Langkah demi Langkah, Simpan & Kelola Riwayat Diagnosa |

Sistem ini tidak sekadar memberi "vonis akhir", tetapi juga menampilkan **persentase keyakinan**, **kemungkinan penyakit lain** yang memiliki irisan gejala, **rincian perhitungan matematis per tahap**, **deskripsi gangguan**, serta **rekomendasi penanganan pakar**.

---

## 2. Konsep Dasar: Bagaimana Sistem Pakar Ini Berpikir?

Dalam ilmu kecerdasan buatan (*Artificial Intelligence*), **Sistem Pakar (*Expert System*)** adalah program komputer yang meniru cara seorang ahli (dalam hal ini pakar agronomi/hama-penyakit tanaman jagung) mengambil keputusan dari fakta-fakta lapangan yang sering kali **tidak 100% pasti**.

Ada empat pilar konsep utama di dalam DIPETGUNG:

### 2.1. Basis Pengetahuan (*Knowledge Base*)
Basis pengetahuan adalah "ingatan jangka panjang" berisi keahlian pakar yang disimpan di basis data (`diseases`, `symptoms`, dan tabel penghubung `disease_symptom`). Di dalamnya terdapat dua hal:
- **Aturan produksi (*IF–THEN rules*)**: mengaitkan sekumpulan gejala (`G`) dengan suatu penyakit/hama (`P`).
- **Nilai kepakaran (`CF Pakar`)**: bobot antara `0.40` hingga `1.00` yang merepresentasikan seberapa kuat suatu gejala menjadi penanda khas gangguan tertentu menurut pakar.

### 2.2. Mesin Inferensi (*Inference Engine*) — *Forward Chaining*
**Forward Chaining** (penalaran maju) adalah strategi penalaran yang bergerak dari **Fakta (Gejala) → Aturan → Kesimpulan (Penyakit)**.
- Mengapa *Forward Chaining* dan bukan *Backward Chaining*?
  Karena di lahan pertanian, petani berangkat dari **apa yang mereka lihat** pada tanaman (daun menguning, ada serbuk coklat, batang patah, ada ulat di tongkol), bukan berangkat dari hipotesis satu penyakit tertentu. Sistem menerima semua fakta gejala terlebih dahulu, lalu memeriksa aturan penyakit `P1` sampai `P13` mana saja yang terpicu (*fired*).

### 2.3. Penanganan Ketidakpastian — *Certainty Factor (CF)*
Di dunia nyata, pengamatan petani jarang bersifat hitam-putih ("Ya/Tidak"). Kadang petani melihat bercak pada daun, tetapi **kurang yakin** apakah itu bercak penyakit atau sekadar daun tua.
Metode **Certainty Factor** (dikembangkan oleh Shortliffe & Buchanan pada sistem pakar medis MYCIN) memungkinkan sistem menggabungkan:
- **Keyakinan Pengguna (`CF User`)**: seberapa yakin pengamat melihat gejala tersebut di lapangan.
- **Keyakinan Pakar (`CF Pakar`)**: seberapa kuat gejala tersebut secara ilmiah menunjuk suatu gangguan.

### 2.4. Skala *Uncertain Term* (`CF User`)
Pada halaman diagnosa, pengguna tidak diminta memasukkan angka desimal yang membingungkan, melainkan memilih **6 tingkat keyakinan bahasa alami** (*Uncertain Terms*) sebagaimana didefinisikan di `CertaintyFactorService::uncertainTerms()`:

| Label Pilihan di UI | Nilai `CF User` | Makna Praktis Saat Mengamati Tanaman |
| :--- | :---: | :--- |
| **Tidak Ada** | `0` | Gejala ini tidak ditemukan pada tanaman jagung yang diamati (diabaikan dalam perhitungan). |
| **Tidak Tau** | `0.2` | Pengamat melihat tanda samar, tetapi sangat ragu apakah benar gejala tersebut. |
| **Sedikit Yakin** | `0.4` | Ada indikasi gejala, namun masih belum jelas atau baru terlihat sedikit. |
| **Cukup Yakin** | `0.6` | Gejala terlihat cukup jelas pada beberapa bagian tanaman. |
| **Yakin** | `0.8` | Gejala tampak nyata dan pengamat yakin gejala itu ada. |
| **Sangat Yakin** | `1` | Gejala sangat jelas, dominan, dan tidak diragukan lagi keberadaannya. |

---

## 3. Perspektif Ahli Jagung: Basis Pengetahuan (13 Gangguan & 36 Gejala)

Sebagai ahli proteksi tanaman jagung, pengamatan di lapangan selalu memeriksa organ tanaman dari bawah ke atas: **pangkal batang & akar → batang → daun & pucuk → tongkol & biji → habitus/pertumbuhan keseluruhan**.

Seluruh basis pengetahuan berikut bersumber persis dari `Database\Seeders\KnowledgeBaseSeeder`.

### 3.1. Daftar 36 Gejala (`G1`–`G36`) dan Nilai `CF Pakar`

| Kode | Gejala yang Diamati | `CF Pakar` | Organ / Fokus Pengamatan |
| :---: | :--- | :---: | :--- |
| `G1` | Tanaman menjadi kerdil | `0.50` | Pertumbuhan umum (habitus) |
| `G2` | Tidak berbuah | `0.70` | Fase generatif / pembentukan tongkol |
| `G3` | Tongkolnya tidak normal | `0.70` | Tongkol |
| `G4` | Daun berklorosis sebagian atau seluruh daun | `0.50` | Daun (kehilangan warna hijau/klorofil) |
| `G5` | Tanaman menjadi layu | `0.70` | Pertumbuhan umum |
| `G6` | Permukaan daun berwarna coklat | `0.70` | Daun |
| `G7` | Terdapat titik merah kecoklatan seperti karat | `0.90` | Daun (pustul/bintik kecoklatan) |
| `G8` | Terdapat serbuk berwarna kecoklatan | `0.70` | Permukaan jaringan/daun |
| `G9` | Bengkak besar pada biji-biji tongkol | `0.80` | Tongkol & biji |
| `G10` | Bagian biji berwarna gelap | `0.60` | Biji tongkol |
| `G11` | Masa tepung coklat hitam sampai gelap | `0.80` | Massa spora pada jaringan/biji |
| `G12` | Daun layu dan kering | `0.60` | Daun |
| `G13` | Pangkal batang berwarna kecoklatan | `0.80` | Pangkal batang |
| `G14` | Bagian dalam batang busuk dan rebah | `0.80` | Batang bagian dalam |
| `G15` | Bagian kulit luar tipis | `0.80` | Batang bagian luar |
| `G16` | Bercak kecil berbentuk oval pada daun | `0.60` | Daun |
| `G17` | Bercak memanjang berbentuk elips | `0.70` | Daun |
| `G18` | Bercak kering berwarna coklat | `0.80` | Daun |
| `G19` | Hawar berwarna abu-abu seperti terbakar | `0.40` | Daun |
| `G20` | Daun berwarna mosaik atau hijau | `0.90` | Daun |
| `G21` | Terdapat garis-garis kekuningan sejajar tulang daun | `0.70` | Daun |
| `G22` | Adanya bekas gigitan pada daun | `1.00` | Daun |
| `G23` | Pucuk daun layu | `0.90` | Pucuk daun |
| `G24` | Warna daun dari hijau menjadi kekuningan | `0.80` | Daun |
| `G25` | Batang busuk | `0.90` | Batang |
| `G26` | Batangnya patah dekat permukaan tanah | `0.70` | Pangkal batang |
| `G27` | Adanya bekas gigitan pada batang | `0.60` | Batang |
| `G28` | Daun tanaman mudah rusak | `0.60` | Daun |
| `G29` | Tulang daun rusak | `1.00` | Tulang daun |
| `G30` | Daun menjadi transparan | `0.80` | Daun (jaringan epidermis tersisa) |
| `G31` | Daun berlubang atau sisa tulang-tulangnya saja | `0.50` | Daun |
| `G32` | Lubang gorokan pada batang | `0.70` | Batang |
| `G33` | Batang mudah patah | `0.60` | Batang |
| `G34` | Rusaknya tongkol | `1.00` | Tongkol |
| `G35` | Ada ulat di tongkol | `0.80` | Tongkol |
| `G36` | Terdapat kotoran-kotoran di tongkol jagung | `0.50` | Tongkol |

### 3.2. Daftar 13 Penyakit & Hama (`P1`–`P13`) beserta Aturan Gejalanya

| Kode | Nama Gangguan | Gejala Aturan (*Rule*) | Ringkasan Penanganan Pakar di Sistem |
| :---: | :--- | :--- | :--- |
| `P1` | **Belalang** | `G1`, `G2`, `G3`, `G4` | Pengamatan rutin, sanitasi gulma, musuh alami / insektisida bila melewati ambang kendali, kecukupan nutrisi. |
| `P2` | **Bercak Daun** | `G5`, `G6` | Varietas tahan, rotasi tanaman, pangkas daun sakit berat, fungisida berbahan aktif mankozeb/azoksistrobin. |
| `P3` | **Bulai** | `G7`, `G8` | Eradikasi (cabut & musnahkan tanaman sakit), *seed treatment* fungisida sistemik (dimetomorf/metalaksil), tanam serempak. |
| `P4` | **Busuk Batang** | `G9`, `G10`, `G11` | Perbaikan drainase lahan, imbangi pemupukan N dengan K, sanitasi sisa tanaman sakit, rotasi non-sefamili. |
| `P5` | **Gosong** | `G12`, `G13`, `G14`, `G15` | Musnahkan bagian terinfeksi sebelum spora menyebar, hindari luka mekanis, gunakan benih sehat varietas toleran. |
| `P6` | **Hawar Daun** | `G16`, `G17`, `G18`, `G19` | Varietas tahan hawar daun, atur jarak tanam untuk sirkulasi udara, bersihkan sisa panen, fungisida kontak/sistemik. |
| `P7` | **Karat** | `G20`, `G21` | Varietas toleran, kendalikan gulma inang, seimbangkan N-P-K, fungisida bila intensitas naik di musim lembap. |
| `P8` | **Lalat Bibit** | `G22`, `G23`, `G24`, `G25` | Tanam serempak awal musim hujan, perlakuan benih insektisida sistemik, cabut bibit parah, bersihkan gulma. |
| `P9` | **Mosaik** | `G26`, `G27`, `G28` | Kendalikan serangga vektor penular, cabut tanaman bergejala berat, benih sehat bersertifikat, sanitasi lahan. |
| `P10` | **Penggerek Batang** | `G29` | Lepas parasitoid telur *Trichogramma* sp., pangkas bagian terserang, insektisida butiran pada pucuk bila perlu. |
| `P11` | **Penggerek Tongkol** | `G30`, `G31` | Perangkap feromon, musuh alami (kepik predator), sanitasi lahan, biopestisida *Bacillus thuringiensis* (Bt). |
| `P12` | **Ulat Grayak** | `G32`, `G33` | Pantau pucuk daun, kumpulkan telur/larva secara mekanis, semprot Bt atau insektisida selektif sore hari ke pucuk. |
| `P13` | **Ulat Tanah** | `G34`, `G35`, `G36` | Olah tanah sempurna sebelum tanam (matikan pupa), sanitasi gulma, pungut ulat pagi/sore, insektisida tabur/semprot. |

> [!IMPORTANT]
> **Catatan Penting dari Perspektif Ahli Jagung (Integritas Ilmiah):**
> Apabila Anda seorang mahasiswa agronomi, dosen, atau penyuluh pertanian yang memeriksa tabel aturan di atas secara kritis, Anda akan menyadari adanya perbedaan antara **pemetaan aturan dari artikel rujukan** (*KnowledgeBaseSeeder*) dengan **taksonomi gejala agronomi lapangan**. Contohnya:
> - Pada data aturan sistem, `G7` (*titik merah kecoklatan seperti karat*) & `G8` (*serbuk kecoklatan*) dipetakan ke `P3` (**Bulai**), sedangkan `G20` (*daun berwarna mosaik*) & `G21` (*garis kekuningan sejajar tulang daun*) dipetakan ke `P7` (**Karat**), dan `G9`–`G11` (*bengkak pada biji tongkol & massa tepung gelap*, ciri khas *Ustilago maydis*/Gosong) dipetakan ke `P4` (**Busuk Batang**).
> - **Mengapa hal ini terjadi?** Karena `KnowledgeBaseSeeder.php` mengikuti secara setia (*exact faithful implementation*) tabel basis pengetahuan dari artikel/jurnal rujukan yang menjadi dasar pembangunan sistem ini (ditandai pada komentar seeder: *"based on Tables 2 & 3 of the article"*).
> - **Bagaimana menyikapinya saat presentasi?** Jelaskan bahwa **mesin inferensi dan rumus CF bekerja sangat presisi dan modular** (berbasis database), sehingga apabila pakar lapangan ingin merevisi relasi gejala-penyakit atau memperbarui nilai `CF Pakar`, perubahan cukup dilakukan pada data tabel `diseases`, `symptoms`, dan `disease_symptom` tanpa mengubah satu baris pun kode algoritma!

---

## 4. Algoritma & Perhitungan Matematis (Forward Chaining + Certainty Factor)

Seluruh logika penalaran berada di kelas `App\Services\CertaintyFactorService`. Berikut urutan algoritma lengkap dari input hingga hasil akhir:

### 4.1. Langkah-Langkah Algoritma

1. **Normalisasi Input (`normalizeInputs`)**
   - Semua kode gejala dinormalisasi menjadi huruf kapital (`G1`..`G36`).
   - Hanya gejala dengan nilai `CF User > 0` yang disimpan (dijamin dalam rentang `0.0` sampai `1.0`). Gejala bernilai `0` (*Tidak Ada*) diabaikan.

2. **Pencocokan Aturan *Forward Chaining* (`diagnoseFromDiseases`)**
   - Sistem mengambil seluruh daftar penyakit `P1`–`P13` terurut berdasarkan `sort_order`, beserta daftar gejala aturannya.
   - Untuk setiap penyakit, sistem memeriksa gejala aturannya satu per satu:
     - Jika pengguna memilih gejala tersebut (`CF User > 0`), gejala masuk ke daftar *evidence* penyakit tersebut.
     - Jika **tidak ada satu pun** gejala aturan yang cocok (`evidences === []`), aturan penyakit tersebut **tidak dipicu** (dilewati).

3. **Menghitung Nilai CF Tiap Gejala — Persamaan (4)**
   Untuk setiap gejala (*evidence*) yang cocok pada suatu penyakit, sistem menghitung kombinasi keyakinan pengguna dan pakar:

   $$CF(H, E)_i = CF[\text{user}]_i \times CF[\text{pakar}]_i$$

   *(Pada kode, hasil dibulatkan hingga 10 angka di belakang koma untuk menjaga presisi `float`.)*

4. **Menggabungkan Beberapa Gejala dalam Satu Penyakit — Persamaan (5)**
   - **Jika hanya 1 gejala yang cocok:**
     Nilai gabungan langsung sama dengan nilai $CF(H, E)_1$, dan daftar langkah kombinasi (`combine_steps`) kosong.
   - **Jika terdapat 2 gejala atau lebih ($n \ge 2$):**
     Dimulai dari $CF_{\text{old}} = CF(H, E)_1$, lalu untuk setiap gejala berikutnya $i = 2, \dots, n$:

     $$CF_{\text{combine}} = CF_{\text{old}} + CF_{\text{gejala}, i} \times (1 - CF_{\text{old}})$$

     Nilai hasil ini kemudian menjadi $CF_{\text{old}}$ untuk iterasi gejala berikutnya.

   > **Mengapa rumus ini selalu berada di antara `0` dan `1`?**
   > Faktor pengali $(1 - CF_{\text{old}})$ adalah "ruang ketidakpastian yang tersisa". Jadi setiap gejala tambahan hanya menambahkan bobotnya pada sisa ruang keraguan tersebut—keyakinan akan makin menguat, tetapi tidak pernah melebihi `1` (`100%`).

5. **Konversi ke Persentase — Persamaan (6)**

   $$CF_{\text{persentase}} = \text{round}(CF_{\text{combine}} \times 100,\ 2)$$

   - Format tampilan (`formatPercentage`): angka bulat ditampilkan tanpa koma (misal `42%`, `100%`), sedangkan angka desimal ditampilkan 2 angka di belakang koma memakai format Indonesia (misal `68,32%`, `50,50%`).

6. **Pengurutan (*Ranking*) & Penanganan Seri (*Tie-Breaking*)**
   - Penyakit yang terpicu diurutkan menurun (`descending`) berdasarkan `cf_combine` terbesar (dengan toleransi `0.0000001`).
   - Jika `cf_combine` sama persis, sistem memprioritaskan penyakit dengan `matched_count` (jumlah gejala cocok) lebih banyak.
   - Penyakit peringkat pertama ditetapkan sebagai `top_result`.
   - Sistem juga memeriksa `extractTiedTopResults()` untuk mendeteksi apabila ada lebih dari satu penyakit yang memiliki persentase tertinggi yang sama (selisih `< 0.001`), lalu menampilkannya sebagai catatan khusus di halaman hasil.

### 4.2. Contoh Perhitungan Nyata (Skenario Kasus Pengujian Sistem)

Misalkan seorang petani mengamati lahannya dan mengisi kuesioner diagnosa dengan 4 gejala positif berikut (sisanya `0` / *Tidak Ada*):
- `G1` (*Tanaman menjadi kerdil*, `CF Pakar = 0.5`) → **Sedikit Yakin** (`CF User = 0.4`)
- `G2` (*Tidak berbuah*, `CF Pakar = 0.7`) → **Yakin** (`CF User = 0.8`)
- `G4` (*Daun berklorosis sebagian atau seluruh daun*, `CF Pakar = 0.5`) → **Tidak Tau** (`CF User = 0.2`)
- `G5` (*Tanaman menjadi layu*, `CF Pakar = 0.7`) → **Cukup Yakin** (`CF User = 0.6`)

#### Evaluasi 1: Penyakit `P1` — **Belalang** (Aturan: `G1, G2, G3, G4`)
Gejala `G3` bernilai `0` sehingga dilewati. Tiga gejala cocok (`G1`, `G2`, `G4`):
1. **Hitung $CF(H,E)$ tiap gejala:**
   - $CF(H,E)_{G1} = 0.4 \times 0.5 = 0.20$
   - $CF(H,E)_{G2} = 0.8 \times 0.7 = 0.56$
   - $CF(H,E)_{G4} = 0.2 \times 0.5 = 0.10$
2. **Hitung $CF_{\text{combine}}$ bertahap:**
   - **Tahap 1** (gabungkan $G1$ dan $G2$):
     $$CF_1 = 0.20 + 0.56 \times (1 - 0.20) = 0.20 + 0.56 \times 0.80 = 0.20 + 0.448 = 0.648$$
   - **Tahap 2** (gabungkan hasil tahap 1 dengan $G4$):
     $$CF_2 = 0.648 + 0.10 \times (1 - 0.648) = 0.648 + 0.10 \times 0.352 = 0.648 + 0.0352 = 0.6832$$
3. **Persentase:** $0.6832 \times 100 = \mathbf{68,32\%}$

#### Evaluasi 2: Penyakit `P2` — **Bercak Daun** (Aturan: `G5, G6`)
Gejala `G6` bernilai `0` sehingga dilewati. Hanya 1 gejala cocok (`G5`):
1. **Hitung $CF(H,E)$:**
   - $CF(H,E)_{G5} = 0.6 \times 0.7 = 0.42$
2. **Kombinasi:** Karena hanya 1 bukti, $CF_{\text{combine}} = 0.42$.
3. **Persentase:** $0.42 \times 100 = \mathbf{42\%}$

#### Kesimpulan Sistem
- Peringkat 1 (`top_result`): **Belalang (`68,32%`)** — *3 dari 4 gejala cocok*.
- Peringkat 2 (kemungkinan lain): **Bercak Daun (`42%`)** — *1 dari 2 gejala cocok*.
- Penyakit `P3`–`P13` tidak ditampilkan karena tidak ada gejala aturan yang cocok.

*(Skenario ini terverifikasi langsung pada unit test `CertaintyFactorServiceTest::test_article_table_4_scenario_matches_68_32_percent_belalang_and_42_percent_bercak_daun` dan feature test `DiagnosisFlowTest`.)*

---

## 5. Alur Kerja Sistem (End-to-End Flow)

### 5.1. Alur Pengguna (*User Journey*)

```
[1. Home (/)]
   Membaca pengantar & 3 langkah "Cara Kerja" -> Klik "Get Started" atau menu "Diagnosa"
        │
        ▼
[2. Halaman Diagnosa (/diagnosa)]
   Mengisi tingkat keyakinan pada daftar G1-G36 (default: "Tidak Ada" = 0)
   -> Klik "Mulai Diagnosa"
        │
        ├── (Validasi Gagal: semua 0 / nilai invalid / kode asing)
        │     └── Kembali ke /diagnosa dengan pesan error & input lama tetap terjaga
        │
        ▼ (Validasi Lolos & Ada Penyakit Cocok)
[3. Halaman Hasil (/diagnosa/hasil)]
   ├── Tab "Hasil Diagnosa": Penyakit utama, persentase CF, catatan jika seri,
   │                         deskripsi & rekomendasi pakar, tabel kemungkinan lain.
   ├── Tab "Perhitungan":    Tabel CF User, CF Pakar, CF(H,E) & langkah CF Combine
   │                         untuk setiap penyakit yang terpicu.
   └── Tombol "Simpan Diagnosa" (POST /diagnosa/simpan)
        │
        ▼
[4. Halaman Detail & Daftar Riwayat (/riwayat & /riwayat/{id})]
   Melihat kembali hasil & rincian perhitungan tersimpan, atau menghapus riwayat.
```

### 5.2. Diagram Alir Sistem & Data (*Sequence Flow*)

```mermaid
flowchart TD
    A["Pengguna membuka /diagnosa"] --> B["DiagnosisController@index memuat G1..G36 terurut"]
    B --> C["Pengguna memilih tingkat keyakinan lalu Submit POST /diagnosa"]
    C --> D{"StoreDiagnosisRequest Validasi"}
    D -- "Semua 0 / kode atau nilai tidak valid" --> B
    D -- "Valid (minimal 1 gejala > 0)" --> E["CertaintyFactorService::diagnose()"]
    E --> F["Forward Chaining: cocokkan input dengan aturan P1..P13"]
    F --> G["Hitung CF(H,E) = CF_user * CF_pakar lalu CF Combine berantai"]
    G --> H["Urutkan penyakit berdasarkan CF Combine & matched_count"]
    H --> I["Simpan sementara di Session ('latest_diagnosis')"]
    I --> J["Redirect ke GET /diagnosa/hasil"]
    J --> K{"Pengguna klik Simpan Diagnosa?"}
    K -- "Ya (POST /diagnosa/simpan)" --> L["Cek saved_history_id agar tidak duplikat"]
    L --> M["Simpan ke tabel diagnosis_histories (JSON + ringkasan)"]
    M --> N["Redirect ke /riwayat/{id}"]
```

### 5.3. Mengapa Hasil Diagnosa Disimpan ke Session Terlebih Dahulu Baru ke Database?
Ini adalah keputusan desain (*UX & data hygiene*) yang disengaja:
- Pengguna bisa bereksperimen atau mengecek hasil diagnosa berkali-kali tanpa langsung mengotori tabel `diagnosis_histories` dengan data uji coba.
- Saat tombol **Simpan Diagnosa** diklik, sistem menyimpan snapshot lengkap (`selected_symptoms` dan `calculations` dalam format JSON) sehingga meskipun di masa depan bobot `CF Pakar` di master tabel diperbarui, catatan sejarah diagnosa lama tetap akurat sesuai waktu kejadian (`diagnosed_at`).
- Selain itu, sistem memeriksa `saved_history_id` di dalam session. Jika pengguna menekan tombol simpan dua kali (atau *refresh*), sistem **tidak membuat baris duplikat**, melainkan langsung mengarahkan ke entri riwayat yang sudah tersimpan.

---

## 6. Arsitektur Teknis & Struktur Kode (Perspektif Developer)

### 6.1. Pemetaan Berkas Utama (*Codebase Map*)

| Lapisan | Berkas | Tanggung Jawab |
| :--- | :--- | :--- |
| **Routing** | `routes/web.php` | Mendefinisikan 8 rute web (`home`, `diagnosa.*`, `riwayat.*`). |
| **Validation** | `app/Http/Requests/StoreDiagnosisRequest.php` | Validasi array `symptoms`, skala `in:0,0.2,0.4,0.6,0.8,1`, verifikasi eksistensi kode gejala di DB, dan kewajiban minimal 1 gejala `> 0`. |
| **Service (Core Logic)** | `app/Services/CertaintyFactorService.php` | Mengelola daftar *Uncertain Term*, pemformatan angka/persentase Indonesia, eksekusi *Forward Chaining*, perhitungan `CF(H,E)`, `CF Combine`, pengurutan, dan deteksi hasil seri. |
| **Controllers** | `app/Http/Controllers/DiagnosisController.php` | Menangani halaman beranda, form diagnosa, pemrosesan via `CertaintyFactorService`, pembacaan session `latest_diagnosis`, dan penyimpanan ke DB. |
| | `app/Http/Controllers/DiagnosisHistoryController.php` | Menangani daftar riwayat berpaginasi (15 item/halaman), tampilan detail riwayat memakai layout hasil yang sama, dan penghapusan riwayat. |
| **Models** | `app/Models/Disease.php` | Relasi `belongsToMany(Symptom::class)` terurut berdasarkan `pivot.sort_order`, serta `hasMany(DiagnosisHistory::class)`. |
| | `app/Models/Symptom.php` | Cast `cf_expert` ke `float`, relasi `belongsToMany(Disease::class)`. |
| | `app/Models/DiagnosisHistory.php` | Cast `selected_symptoms` dan `calculations` ke `array` (JSON), `top_cf_percentage` ke `float`, `diagnosed_at` ke `datetime`. |
| **Database & Seeder** | `database/migrations/2026_12_09_010734..37_*.php` | Skema 4 tabel domain (`diseases`, `symptoms`, `disease_symptom`, `diagnosis_histories`). |
| | `database/seeders/KnowledgeBaseSeeder.php` | Mengisi 36 gejala (`G1`–`G36`) dan 13 penyakit/hama (`P1`–`P13`) secara idempoten (`updateOrCreate` + `sync`). |
| **Views & Assets** | `resources/views/layouts/app.blade.php` | Kerangka layout utama (`DIPETGUNG.`), navbar, footer, dan tombol kembali ke atas. |
| | `resources/views/home.blade.php` | Bagian Hero + ilustrasi SVG + 3 kartu *Cara Kerja*. |
| | `resources/views/diagnosa.blade.php` | Tabel kuesioner `G1`–`G36` dengan *highlight* otomatis saat dropdown dipilih (`is-selected`). |
| | `resources/views/hasil.blade.php` | Tampilan tab *Hasil Diagnosa* & *Perhitungan* (dipakai bersama baik dari hasil sesi baru maupun dari riwayat tersimpan). |
| | `resources/views/riwayat.blade.php` | Tabel riwayat diagnosa dengan paginasi dan konfirmasi hapus. |
| **Automated Tests** | `tests/Unit/CertaintyFactorServiceTest.php` | Menguji rumus CF (kasus `68,32%` & `42%`, input nol semua, 4 gejala sekaligus, 1 gejala `100%`, format persentase). |
| | `tests/Feature/DiagnosisFlowTest.php` | Menguji alur HTTP end-to-end: beranda, 36 gejala, proses diagnosa, simpan anti-duplikat, lihat & hapus riwayat, validasi input ilegal, dan redirect bila session kosong. |

### 6.2. Prinsip Desain Perangkat Lunak yang Diterapkan
- **Separation of Concerns (Thin Controller, Fat Service):** `DiagnosisController` tidak pernah menghitung rumus matematika; seluruh logika inferensi terisolasi rapi di `CertaintyFactorService` sehingga mudah diuji secara unit tanpa butuh HTTP request.
- **View Reuse (DRY):** Halaman `hasil.blade.php` melayani dua sumber data sekaligus—hasil baru dari session (`$fromHistory = false`) dan hasil lama dari database (`$fromHistory = true`).
- **Referential Integrity yang Aman:** Pada `diagnosis_histories`, kolom `top_disease_id` menggunakan `nullOnDelete()`, sedangkan `top_disease_name` dan `calculations` disimpan sebagai salinan data (snapshot). Jika suatu hari sebuah penyakit dihapus dari master data, riwayat diagnosa historis tidak ikut rusak atau hilang.
- **Idempotensi Seeder & Penyimpanan:** `KnowledgeBaseSeeder` memakai `updateOrCreate` dan `sync`, sementara `DiagnosisController@save` memeriksa `saved_history_id` agar klik ganda tidak menggandakan record.

---

## 7. Panduan Menjelaskan & Mempresentasikan Sistem ke Orang Awam

Orang awam (petani, penyuluh lapangan, klien non-IT, atau audiens umum) **tidak perlu langsung dibebani istilah teknis** seperti *Forward Chaining*, *JSON casting*, atau persamaan $CF_{\text{old}} + CF_{\text{gejala}}(1 - CF_{\text{old}})$. Kuncinya adalah memakai **analogi sehari-hari** dan **bercerita dari masalah nyata ke solusi**.

### 7.1. Tiga Analogi Emas untuk Orang Awam

1. **Apa itu Sistem Pakar? → "Dokter Tanaman Digital di Saku Anda"**
   > *"Bayangkan seorang ahli pertanian senior yang sudah puluhan tahun hafal penyakit jagung. Karena ahli tidak bisa datang ke semua ladang di waktu bersamaan, ilmunya—ciri-ciri penyakit dan cara mengobatinya—kita masukkan ke dalam komputer. Jadi aplikasi ini seperti asisten pakar yang siap ditanya kapan saja."*

2. **Bagaimana Cara Kerjanya (*Forward Chaining*)? → "Seperti Detektif Mencocokkan Petunjuk"**
   > *"Kita tidak perlu menebak penyakitnya duluan. Cukup ceritakan apa yang dilihat di kebun—misalnya tanamannya kerdil, daunnya agak kuning, tapi tidak berbuah. Sistem akan mencocokkan petunjuk-petunjuk tadi dengan daftar 13 penyakit/hama yang ada di otaknya."*

3. **Apa itu *Certainty Factor*? → "Skor Keyakinan, Bukan Sekadar Tebak-Tebakan Ya/Tidak"**
   > *"Di kebun, kadang kita melihat bercak di daun tapi masih ragu-ragu: 'Ini beneran sakit atau cuma kena panas ya?' Sistem ini mengerti rasa ragu itu. Kita boleh memilih mulai dari 'Sedikit Yakin' sampai 'Sangat Yakin'. Semakin banyak gejala khas yang cocok dan semakin yakin pengamatan kita, persentase keyakinan diagnosisnya akan semakin tinggi—misalnya 68,32% mengarah ke serangan Belalang."*

### 7.2. Struktur Presentasi Ideal (Pilih Sesuai Durasi)

#### Versi Cepat — *Elevator Pitch* (30–60 Detik)
> "Bapak/Ibu, **DIPETGUNG** adalah aplikasi web untuk membantu petani mengenali penyakit dan hama tanaman jagung secara cepat. Pengguna cukup memilih gejala yang terlihat di tanaman—dari 36 ciri seperti daun menguning, batang busuk, atau ada ulat di tongkol—lalu memilih seberapa yakin gejala itu terlihat. Dalam hitungan detik, sistem akan menghitung tingkat kemungkinan dari 13 jenis penyakit dan hama jagung, menampilkan penyakit paling mungkin beserta persentasenya, dan langsung memberikan saran penanganannya."

#### Versi Demo / Presentasi Umum (3–5 Menit)
Gunakan alur **Masalah → Demo Langsung → Transparansi → Manfaat**:
1. **Buka dengan Masalah Nyata (30 detik):**
   Ceritakan bahwa salah mengenali hama/penyakit jagung berakibat fatal: salah beli pestisida, biaya membengkak, dan gagal panen. Sementara jumlah penyuluh atau pakar terbatas.
2. **Tunjukkan Beranda & "Cara Kerja" (30 detik):**
   Buka halaman utama (`/`). Tunjukkan betapa sederhananya alur: **1. Pilih Gejala → 2. Pilih Keyakinan → 3. Lihat Hasil**.
3. **Lakukan Simulasi Langsung di `/diagnosa` (90 detik):**
   Pilih 3–4 gejala (misalnya contoh `G1 = Sedikit Yakin`, `G2 = Yakin`, `G4 = Tidak Tau`, `G5 = Cukup Yakin`) lalu klik **Mulai Diagnosa**.
   - Jelaskan sambil menunjuk layar: *"Di sini kita tidak dipaksa menjawab Ya atau Tidak; kalau ragu-ragu pun ada pilihannya."*
4. **Tunjukkan Halaman Hasil & Tab Perhitungan (60 detik):**
   - Di tab **Hasil Diagnosa**: tunjukkan nama gangguan utama (`Belalang` `68,32%`), **Rekomendasi Penanganan Pakar**, serta tabel **Kemungkinan Penyakit Lainnya** (`Bercak Daun` `42%`) agar pengguna tahu sistem tidak asal menebak satu nama saja.
   - Buka sekilas tab **Perhitungan**: katakan, *"Aplikasi ini bukan kotak hitam yang asal menebak. Setiap angka bisa ditelusuri langkah hitungannya secara terbuka."*
5. **Tunjukkan Simpan & Riwayat (30 detik):**
   Klik **Simpan Diagnosa** lalu buka halaman **Riwayat**. Jelaskan manfaatnya: petani atau petugas lapang bisa menyimpan catatan kondisi kebun dari waktu ke waktu sebagai arsip pemantauan.

### 7.3. Tips Bahasa Tubuh & Penyampaian
- **Hindari jargon tanpa terjemahan:** Jika wajib menyebut *Forward Chaining* atau *Certainty Factor* (misalnya di depan penguji/klien), langsung ikuti dengan artinya dalam 5 kata: *"Forward Chaining, yaitu penelusuran dari gejala menuju penyakit"*.
- **Tekankan peran pendamping:** Selalu sampaikan bahwa sistem pakar adalah **alat bantu keputusan awal (*decision support*)**, bukan pengganti mutlak pemeriksaan laboratorium atau penyuluh bila kasus di lapangan sangat kompleks.

---

## 8. Daftar Pertanyaan Umum (FAQ) Presentasi & Sidang/Demo

| Pertanyaan yang Sering Muncul | Jawaban Cerdas & Mudah Dipahami |
| :--- | :--- |
| **"Kenapa hasilnya berbentuk persentase seperti 68,32%, bukan 100% pasti?"** | Karena pengamatan di lapangan punya tingkat keraguan, dan satu gejala bisa dimiliki lebih dari satu penyakit. Persentase menunjukkan seberapa kuat bukti yang terkumpul mendukung diagnosa tersebut. Kalau gejala utamanya sangat lengkap dan pengguna memilih *Sangat Yakin*, nilainya bisa mendekati atau mencapai `100%`. |
| **"Bagaimana kalau ada dua penyakit yang persentasenya sama tinggi?"** | Sistem tetap mengurutkan dengan melihat penyakit mana yang jumlah gejala cocoknya lebih banyak. Selain itu, halaman hasil secara otomatis menampilkan catatan khusus bahwa terdapat beberapa penyakit dengan nilai keyakinan tertinggi yang sama, sehingga petani bisa membaca rekomendasi penanganan keduanya. |
| **"Bagaimana jika saya langsung klik diagnosa tanpa memilih gejala apa pun?"** | Sistem akan menolak dan memberi peringatan (*"Pilih minimal satu gejala dengan tingkat keyakinan selain Tidak Ada"*). Ini mencegah hasil diagnosa kosong atau menyesatkan. |
| **"Apakah sistem ini memakai AI seperti ChatGPT/Machine Learning?"** | Sistem ini termasuk cabang AI klasik bernama **Sistem Pakar Berbasis Aturan (*Rule-Based Expert System*)**. Keunggulannya dibanding AI generatif adalah **hasilnya konsisten, terukur secara matematis, dan dapat diaudit langkah perhitungannya** sesuai pengetahuan pakar yang tertanam di database. |
| **"Kalau nanti ada penyakit baru atau nilai bobot pakar mau diubah, apakah harus coding ulang?"** | Tidak perlu mengubah kode perhitungan. Penyakit, gejala, relasi aturan, dan nilai `CF Pakar` disimpan terstruktur di database. Cukup perbarui data pada tabel basis pengetahuan, mesin perhitungan otomatis mengikuti data terbaru. |
| **"Mengapa beberapa penyakit hanya punya 1–2 gejala atau ada gejala yang terlihat tidak biasa pada penyakit tertentu?"** | Data aturan dan bobot di sistem saat ini diturunkan langsung dari tabel basis pengetahuan pada artikel ilmiah rujukan agar perhitungan sesuai secara matematis dengan studi tersebut. Secara arsitektur, basis pengetahuan ini siap dikalibrasi ulang kapan saja bersama pakar agronomi lapangan tanpa mengubah logika aplikasi. |

---

*Dokumen ini disusun berdasarkan pemeriksaan langsung kode sumber `SISPAK-DISPETGUNG` (Laravel `^13.17`), mencakup `CertaintyFactorService`, `DiagnosisController`, `DiagnosisHistoryController`, `StoreDiagnosisRequest`, `KnowledgeBaseSeeder`, seluruh migrasi, tampilan Blade, serta suite pengujian PHPUnit.*
