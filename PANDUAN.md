# Panduan Presentasi Proyek **DIPETGUNG** Berdasarkan 3 Tupoksi

Dokumen ini dirancang sebagai **naskah kerja lengkap** untuk mempersiapkan presentasi, demo aplikasi, maupun sidang proyek sistem pakar diagnosis penyakit tanaman jagung (**DIPETGUNG** / `SISPAK-DISPETGUNG`) yang dibagi ke dalam **3 Tupoksi**:

1. **Tupoksi 1:** Menjelaskan Algoritma Sistem (*Forward Chaining* & *Certainty Factor*)
2. **Tupoksi 2:** Menjelaskan Codingan Sistem (Arsitektur, Alur Kode, & Implementasi Laravel)
3. **Tupoksi 3:** Pengujian & Kesesuaian Sistem dengan Data (Kesesuaian Basis Pengetahuan, Matriks Uji, Unit Test, & Feature Test)

> [!TIP]
> **Alur Estafet Presentasi (Rekomendasi Total 10–15 Menit):**
> - **Pembuka (1 menit):** Perkenalan singkat aplikasi DIPETGUNG sebagai sistem pakar diagnosis 13 penyakit/hama jagung dari 36 gejala.
> - **Tupoksi 1 — Algoritma (3–4 menit):** Menjelaskan *cara berpikir* sistem (dari gejala ke penyakit + hitungan keyakinan).
> - **Tupoksi 2 — Codingan (3–4 menit):** Menjelaskan *bagaimana algoritma itu dibangun* ke dalam arsitektur Laravel, database, controller, service, dan view.
> - **Tupoksi 3 — Pengujian & Kesesuaian Data (3–4 menit):** Membuktikan *sistem bekerja akurat sesuai data rujukan* lewat perbandingan hitung manual vs. sistem, validasi, serta test suite otomatis (`CertaintyFactorServiceTest` & `DiagnosisFlowTest`).

---

## TUPOKSI 1: Menjelaskan Algoritma Sistem

### 1.1. Tujuan Utama Pembicara Tupoksi 1
Audiens (baik dosen penguji maupun orang awam) harus memahami **tiga hal**:
1. **Mengapa sistem memakai 2 metode sekaligus** (*Forward Chaining* + *Certainty Factor*).
2. **Bagaimana langkah matematisnya** dari memilih gejala hingga keluar persentase penyakit.
3. **Contoh hitungan nyata** yang hasilnya cocok 100% dengan keluaran aplikasi.

### 1.2. Poin-Poin Teknis yang Wajib Disampaikan

#### A. Peran Masing-Masing Metode
- **Forward Chaining (Mesin Inferensi / Penalaran Maju):**
  - Bergerak dari **fakta (gejala yang diamati pengguna)** menuju **kesimpulan (penyakit/hama)**.
  - Dalam kode, sistem memeriksa seluruh daftar aturan penyakit (`P1`–`P13`) secara berurutan. Jika sebuah penyakit memiliki **minimal 1 gejala** yang dipilih pengguna (`CF User > 0`), aturan penyakit tersebut **terpicu (*fired*)** dan masuk ke tahap perhitungan. Jika 0 gejala yang cocok, aturan dilewati.
- **Certainty Factor / CF (Penanganan Ketidakpastian):**
  - Mengukur seberapa besar tingkat keyakinan diagnosis berdasarkan gabungan **keyakinan pengguna (`CF User`)** dan **bobot keyakinan pakar (`CF Pakar`)**.
  - Pengguna memilih tingkat keyakinan dalam bahasa alami (*Uncertain Terms*):
    - `Tidak Ada` = `0`
    - `Tidak Tau` = `0.2`
    - `Sedikit Yakin` = `0.4`
    - `Cukup Yakin` = `0.6`
    - `Yakin` = `0.8`
    - `Sangat Yakin` = `1`

#### B. Urutan Rumus Algoritma (Sesuai Implementasi Sistem)
1. **Normalisasi & Filtering Input:**
   Hanya gejala dengan `CF User > 0` yang diproses (gejala bernilai `0` diabaikan).
2. **Menghitung CF Tiap Gejala — Persamaan (4):**
   $$CF(H, E)_i = CF[\text{user}]_i \times CF[\text{pakar}]_i$$
3. **Menggabungkan Gejala dalam Satu Penyakit — Persamaan (5):**
   - Jika hanya **1 gejala** yang cocok pada penyakit tersebut:
     $$CF_{\text{combine}} = CF(H, E)_1$$
   - Jika ada **2 gejala atau lebih**, digabungkan secara sekuensial mulai dari $CF_{\text{old}} = CF(H, E)_1$:
     $$CF_{\text{combine}} = CF_{\text{old}} + CF_{\text{gejala}, i} \times (1 - CF_{\text{old}})$$
     *(Nilai hasil menjadi $CF_{\text{old}}$ untuk gejala berikutnya.)*
4. **Konversi Persentase — Persamaan (6):**
   $$CF_{\text{persentase}} = \text{round}(CF_{\text{combine}} \times 100,\ 2)$$
5. **Pengurutan Peringkat (*Ranking*) & Penanganan Seri (*Tie-Breaking*):**
   - Semua penyakit yang terpicu diurutkan dari `cf_combine` terbesar ke terkecil.
   - Jika nilai `cf_combine` sama persis (selisih $\le 0.0000001$), sistem memprioritaskan penyakit dengan **jumlah gejala cocok (`matched_count`) terbanyak**.
   - Jika persentase tertingginya tetap seri antar beberapa penyakit (selisih $< 0.001$), fungsi `extractTiedTopResults()` mencatat semuanya agar pengguna mendapat catatan penyakit-penyakit yang nilainya seri tersebut.

### 1.3. Contoh Hitung Langkah demi Langkah untuk Ditampilkan di Slide
Gunakan skenario uji resmi dari Tabel 4 artikel rujukan yang ada di sistem:
- **Input pengguna:**
  - `G1` (*Tanaman menjadi kerdil*, `CF Pakar = 0.5`) → `Sedikit Yakin` (`0.4`)
  - `G2` (*Tidak berbuah*, `CF Pakar = 0.7`) → `Yakin` (`0.8`)
  - `G4` (*Daun berklorosis sebagian atau seluruh daun*, `CF Pakar = 0.5`) → `Tidak Tau` (`0.2`)
  - `G5` (*Tanaman menjadi layu*, `CF Pakar = 0.7`) → `Cukup Yakin` (`0.6`)
  - *(Gejala lain bernilai `0` / Tidak Ada)*

- **Penyakit `P1` — Belalang** (Aturan: `G1, G2, G3, G4`; `G3 = 0` diabaikan):
  1. $CF(H,E)_{G1} = 0.4 \times 0.5 = 0.2$
  2. $CF(H,E)_{G2} = 0.8 \times 0.7 = 0.56$
  3. $CF(H,E)_{G4} = 0.2 \times 0.5 = 0.1$
  4. **Tahap 1:** $0.2 + 0.56 \times (1 - 0.2) = 0.2 + 0.448 = 0.648$
  5. **Tahap 2:** $0.648 + 0.1 \times (1 - 0.648) = 0.648 + 0.0352 = 0.6832$
  6. **Persentase:** $0.6832 \times 100 = \mathbf{68,32\%}$

- **Penyakit `P2` — Bercak Daun** (Aturan: `G5, G6`; `G6 = 0` diabaikan):
  1. $CF(H,E)_{G5} = 0.6 \times 0.7 = 0.42$
  2. Hanya 1 gejala cocok → $CF_{\text{combine}} = 0.42$
  3. **Persentase:** $0.42 \times 100 = \mathbf{42\%}$

- **Output akhir:** Peringkat 1 **Belalang (`68,32%`)**, Peringkat 2 **Bercak Daun (`42%`)**.

### 1.4. Naskah Presentasi Siap Baca (Tupoksi 1)
> *"Assalamu'alaikum / Selamat pagi. Saya [Nama], bertugas menjelaskan bagian algoritma sistem pakar DIPETGUNG.*
> *Sistem ini menggabungkan dua metode, yaitu **Forward Chaining** dan **Certainty Factor**.*
> *Mengapa Forward Chaining? Karena saat di lapangan, pengguna berangkat dari gejala yang terlihat pada tanaman jagung, lalu sistem mencocokkan fakta gejala itu ke 13 aturan penyakit dan hama untuk menemukan kesimpulan. Penyakit hanya akan dihitung bila minimal satu gejalanya dipilih oleh pengguna.*
> *Namun mencocokkan gejala saja belum cukup, karena pengamatan manusia sering mengandung keraguan. Di sinilah **Certainty Factor** berperan. Pengguna memilih skala keyakinan mulai dari 'Tidak Ada' bernilai 0 sampai 'Sangat Yakin' bernilai 1.*
> *Secara matematis ada tiga tahap: pertama, mengalikan CF User dengan CF Pakar untuk memperoleh nilai CF gejala atau $CF(H,E)$. Kedua, menggabungkan beberapa gejala dalam satu penyakit secara berantai dengan rumus $CF_{\text{old}} + CF_{\text{gejala}} \times (1 - CF_{\text{old}})$, yang menjamin nilai keyakinan selalu bertambah namun tidak pernah melewati angka 1 atau 100%. Ketiga, mengalikannya dengan 100 untuk mendapat persentase lalu mengurutkannya dari yang tertinggi.*
> *Pada contoh skenario 4 gejala di slide—`G1` 0.4, `G2` 0.8, `G4` 0.2, dan `G5` 0.6—perhitungan menghasilkan **Belalang sebesar 68,32%** di peringkat pertama dan **Bercak Daun sebesar 42%** di peringkat kedua. Selanjutnya bagaimana algoritma ini dituliskan ke dalam kode program akan dijelaskan oleh rekan saya pada Tupoksi 2."*

### 1.5. Antisipasi Pertanyaan Penguji untuk Tupoksi 1
- **Tanya:** *"Mengapa pakai Forward Chaining, bukan Backward Chaining?"*
  **Jawab:** Karena *Backward Chaining* memulai penelusuran dari hipotesis penyakit yang sudah diduga lalu menanyakan gejalanya satu per satu. Untuk pengguna awam/petani yang belum tahu tanamannya terserang apa, *Forward Chaining* lebih natural karena pengguna cukup mencentang semua gejala fisik yang tampak sekaligus, lalu sistem menyimpulkan semua penyakit yang relevan.
- **Tanya:** *"Apakah urutan penggabungan gejala dalam `CF Combine` memengaruhi hasil akhir?"*
  **Jawab:** Tidak. Operasi kombinasi CF positif bersifat komutatif dan asosiatif secara matematis (setara dengan $1 - \prod (1 - CF(H,E)_i)$). Mau gejala `G1`, `G2`, `G4` digabung dari depan atau dibalik urutannya, hasil akhirnya tetap `0.6832` (`68,32%`).

---

## TUPOKSI 2: Menjelaskan Codingan Sistem

### 2.1. Tujuan Utama Pembicara Tupoksi 2
Pembicara Tupoksi 2 harus meyakinkan penguji bahwa **kode program tersusun rapi, modular, aman, dan mengikuti standar Laravel**, bukan kode prosedural yang menumpuk rumus di dalam Controller atau View.

### 2.2. Peta Arsitektur yang Harus Ditunjukkan (Urutan *Live Code Walkthrough*)
Saat membuka editor/IDE, jelaskan kode mengikuti **alur perjalanan satu HTTP Request** (dari rute → validasi → service → controller → database → tampilan):

#### Langkah 1: Routing (`routes/web.php`)
Tunjukkan bahwa aplikasi memiliki **8 rute yang ringkas dan jelas**:
- `GET /` (`home`) → `DiagnosisController@home` (beranda + cara kerja)
- `GET /diagnosa` (`diagnosa.index`) → `DiagnosisController@index` (halaman form 36 gejala)
- `POST /diagnosa` (`diagnosa.process`) → `DiagnosisController@process` (memproses diagnosa)
- `GET /diagnosa/hasil` (`diagnosa.result`) → `DiagnosisController@result` (menampilkan hasil)
- `POST /diagnosa/simpan` (`diagnosa.save`) → `DiagnosisController@save` (menyimpan ke database)
- `GET /riwayat` (`riwayat.index`) → `DiagnosisHistoryController@index` (daftar riwayat berpaginasi)
- `GET /riwayat/{history}` (`riwayat.show`) → `DiagnosisHistoryController@show` (detail riwayat)
- `DELETE /riwayat/{history}` (`riwayat.destroy`) → `DiagnosisHistoryController@destroy` (hapus riwayat)

#### Langkah 2: Skema Database & Model (`database/migrations/*` & `app/Models/*`)
Jelaskan 4 tabel utama dan relasinya:
1. `diseases` (`Disease` model): menyimpan kode `P1`–`P13`, nama, `description`, `solution`, dan `sort_order`.
2. `symptoms` (`Symptom` model): menyimpan kode `G1`–`G36`, nama gejala, `cf_expert` (`decimal(4,2)`, di-cast ke `float`), dan `sort_order`.
3. `disease_symptom` (tabel pivot *many-to-many*): menghubungkan aturan penyakit dan gejala dengan `pivot('sort_order')` serta constraint `unique(['disease_id', 'symptom_id'])`.
4. `diagnosis_histories` (`DiagnosisHistory` model): menyimpan snapshot diagnosa yang disimpan pengguna:
   - `selected_codes` (string ringkasan, misal `"G1, G2, G4, G5"`)
   - `selected_symptoms` (JSON, di-cast ke `array`)
   - `top_disease_id` (foreign key `nullable` dengan `nullOnDelete()`)
   - `top_disease_name` & `top_cf_percentage`
   - `calculations` (JSON lengkap seluruh tahapan hitung agar riwayat lama tetap utuh meskipun master data diperbarui)
   - `diagnosed_at` (diindeks untuk pengurutan riwayat terbaru).

#### Langkah 3: Lapisan Validasi (`app/Http/Requests/StoreDiagnosisRequest.php`)
Tunjukkan bagaimana sistem menjaga integritas input sebelum dihitung:
- `rules()` (baris 25–31): memastikan `symptoms` adalah array dan setiap nilainya wajib masuk ke daftar skala `0,0.2,0.4,0.6,0.8,1`.
- `withValidator()` (baris 50–94): melakukan validasi lanjutan:
  1. Mengecek apakah setiap kode gejala yang dikirim benar-benar ada di tabel `symptoms` (menolak kode palsu seperti `G99`).
  2. Memvalidasi ulang nilai numerik terhadap `CertaintyFactorService::allowedValues()`.
  3. Memastikan **minimal ada 1 gejala** yang bernilai `> 0.0` (menolak submit jika semua masih `"Tidak Ada"`).

#### Langkah 4: Otak Perhitungan (`app/Services/CertaintyFactorService.php`)
Ini adalah file inti yang paling penting ditunjukkan di IDE:
- **Pemisahan *Business Logic*:** Rumus ditempatkan di Service Class terpisah, bukan di Controller, sehingga Controller tetap tipis (*thin controller*) dan algoritma bisa diuji langsung lewat Unit Test tanpa browser/database.
- Tunjukkan metode-metode kuncinya:
  - `uncertainTerms()` & `allowedValues()` (baris 15–35): sumber kebenaran tunggal (*single source of truth*) untuk skala CF User.
  - `diagnose(array $userInputs)` (baris 142–150): mengambil semua `Disease::with('symptoms')->orderBy('sort_order')->get()` lalu mendelegasikan ke `diagnoseFromDiseases()`.
  - `diagnoseFromDiseases()` (baris 197–278):
    - Memanggil `normalizeInputs()` (mengubah kode ke huruf besar, buang nilai `<= 0`, clamp `0.0–1.0`).
    - Loop tiap `Disease` & `symptoms`: menghitung `$cfHe = round($cfUser * $cfExpert, 10)` (Persamaan 4).
    - **Gerbang *Forward Chaining*** (baris 231–233): `if ($evidences === []) { continue; }` — penyakit tanpa gejala cocok langsung dilewati.
    - Memanggil `combineCertaintyFactors($evidences)` (baris 286–306) untuk menghitung Persamaan (5) secara iteratif dan merekam `combine_steps` per tahap agar bisa ditampilkan di tab *Perhitungan*.
    - Mengurutkan `$calculations` dengan `usort` (baris 255–261): prioritas `cf_combine` tertinggi, lalu `matched_count` terbanyak.
    - `extractTiedTopResults()` (baris 65–82) & `formatPercentage()` (baris 40–49): mendeteksi nilai seri dan memformat persentase bergaya Indonesia (`68,32%` atau `42%`).

#### Langkah 5: Controllers & Siklus Session (`DiagnosisController.php` & `DiagnosisHistoryController.php`)
Jelaskan alur kontrolernya:
- **`DiagnosisController::process()`** (baris 43–59): memanggil `certaintyFactorService->diagnose()`, lalu menyimpan hasil ke **session** (`latest_diagnosis`) beserta timestamp dan `saved_history_id = null`, lalu *redirect* ke `diagnosa.result` (pola *Post-Redirect-Get* agar refresh halaman tidak mengirim ulang form).
- **`DiagnosisController::result()`** (baris 64–86): jika session `latest_diagnosis` kosong, pengguna diarahkan kembali ke `/diagnosa` dengan pesan status.
- **`DiagnosisController::save()`** (baris 91–125):
  - **Anti-duplikasi (Idempotensi):** memeriksa `! empty($diagnosis['saved_history_id'])`. Jika sudah pernah disimpan pada sesi tersebut, sistem tidak membuat baris baru di database melainkan langsung redirect ke halaman detail riwayat yang sudah ada.
- **`DiagnosisHistoryController`** (baris 11–72):
  - `index()` menampilkan daftar riwayat terbaru (`latest('diagnosed_at')->latest('id')->paginate(15)`).
  - `show()` **menggunakan ulang view `hasil.blade.php`** dengan flag `$fromHistory = true`, sehingga tampilan detail riwayat konsisten dengan halaman hasil diagnosa tanpa duplikasi kode HTML/Blade.

#### Langkah 6: Tampilan Blade & JavaScript Ringan (`resources/views/*.blade.php`)
- `layouts/app.blade.php`: template induk dengan navbar `DIPETGUNG.`, footer, dan tombol scroll-to-top.
- `diagnosa.blade.php`: me-render 36 baris gejala menggunakan `old("symptoms.{$symptom->code}", '0')` agar pilihan pengguna tidak hilang saat validasi gagal, ditambah script ringan penambah class `is-selected`.
- `hasil.blade.php`: 2 tab interaktif (**Hasil Diagnosa** dan **Perhitungan**) yang mendukung pergantian tab instan di sisi klien (`history.replaceState`) maupun akses langsung via query string `?tab=perhitungan`.

### 2.3. Naskah Presentasi Siap Baca (Tupoksi 2)
> *"Terima kasih, selanjutnya saya [Nama] akan menjelaskan struktur kode dan arsitektur aplikasi DIPETGUNG.*
> *Aplikasi ini dibangun menggunakan framework Laravel dengan pola **MVC yang dipadukan dengan Service Layer dan Form Request Validation**, sehingga logika perhitungan tidak tercampur dengan tampilan maupun routing.*
> *Alurnya dimulai dari `routes/web.php` yang mengatur 8 rute utama: beranda, form diagnosa, pemrosesan, hasil, simpan, serta daftar, detail, dan hapus riwayat.*
> *Pada lapisan data, terdapat 4 tabel: `diseases` untuk 13 penyakit/hama, `symptoms` untuk 36 gejala beserta nilai `cf_expert`, tabel pivot `disease_symptom` sebagai penyimpan aturan Forward Chaining, dan `diagnosis_histories` untuk menyimpan arsip hasil diagnosa dalam format JSON.*
> *Ketika pengguna menekan tombol Mulai Diagnosa, request terlebih dahulu disaring oleh `StoreDiagnosisRequest`. Di sini kode gejala divalidasi terhadap database, nilai keyakinan dibatasi hanya pada skala 0 sampai 1 dengan kelipatan 0.2, dan sistem memastikan minimal ada satu gejala yang dipilih.*
> *Setelah lolos, `DiagnosisController` memanggil `CertaintyFactorService`. Semua rumus Persamaan 4, 5, dan 6 dihitung di service ini—termasuk mencatat langkah kombinasi tiap tahap ke array `combine_steps` agar transparan ditampilkan di tab Perhitungan.*
> *Hasil sementara disimpan ke Session menggunakan pola Post-Redirect-Get agar pengguna bebas meninjau hasil tanpa langsung memenuhi database. Baru ketika tombol 'Simpan Diagnosa' ditekan, `DiagnosisController::save` menyimpannya ke tabel `diagnosis_histories`, sekaligus mengecek `saved_history_id` agar tidak terjadi penyimpanan ganda bila tombol ditekan dua kali. Terakhir, `DiagnosisHistoryController::show` memanfaatkan ulang view `hasil.blade.php` sehingga tampilan riwayat dan hasil selalu konsisten. Selanjutnya untuk pembuktian pengujian dan kesesuaian data akan dipaparkan oleh Tupoksi 3."*

### 2.4. Antisipasi Pertanyaan Penguji untuk Tupoksi 2
- **Tanya:** *"Mengapa hasil diagnosa disimpan sementara di Session dulu, tidak langsung masuk ke tabel `diagnosis_histories` saat klik Mulai Diagnosa?"*
  **Jawab:** Supaya tabel riwayat hanya berisi diagnosa yang benar-benar ingin diarsipkan pengguna, bukan dipenuhi hasil uji coba acak. Selain itu, dengan mengecek `saved_history_id` di session, kita mencegah duplikasi data saat pengguna menekan simpan lebih dari sekali.
- **Tanya:** *"Mengapa `calculations` dan `selected_symptoms` disimpan sebagai JSON di `diagnosis_histories`, padahal sudah ada tabel relasi?"*
  **Jawab:** Sebagai *immutable snapshot* (potret historis). Jika suatu saat pakar mengubah bobot `cf_expert` pada tabel `symptoms` atau menghapus sebuah penyakit (`nullOnDelete` pada `top_disease_id`), riwayat diagnosa di masa lalu tidak ikut berubah angkanya secara retroaktif—sejarah diagnosa tetap akurat sesuai saat kejadian.
- **Tanya:** *"Apakah halaman hasil dan perhitungan me-render ulang dari database saat pindah tab?"*
  **Jawab:** Kedua panel (`tab-panel-hasil` dan `tab-panel-perhitungan`) sudah dirender oleh Blade dan diswitch secara instan via JavaScript di `hasil.blade.php`, namun tetap mendukung URL query `?tab=perhitungan` secara server-side sehingga link langsung atau refresh halaman tetap membuka tab yang benar.

---

## TUPOKSI 3: Pengujian & Kesesuaian Sistem dengan Data

### 3.1. Tujuan Utama Pembicara Tupoksi 3
Pembicara Tupoksi 3 adalah **penjamin mutu dan pembuktian ilmiah**. Tugasnya bukan sekadar berkata *"aplikasi sudah berjalan"*, melainkan membuktikan **dua hal**:
1. **Kesesuaian Basis Pengetahuan dengan Data Referensi** (jumlah data, kode, nilai `CF Pakar`, dan relasi gejala-penyakit benar-benar sesuai).
2. **Pengujian Fungsional & Matematis** bahwa setiap skenario normal, kasus batas (*edge case*), dan validasi error memberikan hasil yang tepat, baik melalui **Unit Test**, **Feature Test**, maupun **Pengujian Black-Box UI**.

### 3.2. Pembuktian 1: Kesesuaian Sistem dengan Data Basis Pengetahuan
Data pada `Database\Seeders\KnowledgeBaseSeeder` memetakan basis pengetahuan dari Tabel 2 & Tabel 3 artikel rujukan secara utuh:

| Komponen Data | Target Data Referensi | Implementasi di Sistem (`KnowledgeBaseSeeder.php`) | Status |
| :--- | :---: | :--- | :---: |
| **Skala *Uncertain Term*** | 6 tingkat (`0`, `0.2`, `0.4`, `0.6`, `0.8`, `1`) | `CertaintyFactorService::uncertainTerms()` | **Sesuai** |
| **Jumlah Gejala** | 36 indikator (`G1`–`G36`) | 36 baris di `symptoms` (`sort_order` 1–36) dengan `cf_expert` `0.40` s.d. `1.00` | **Sesuai** |
| **Jumlah Penyakit / Hama** | 13 kelas (`P1`–`P13`) | 13 baris di `diseases`: `P1` Belalang s.d. `P13` Ulat Tanah | **Sesuai** |
| **Relasi Aturan (`disease_symptom`)** | Pemetaan gejala tiap `P1`–`P13` | Disinkronkan via `$disease->symptoms()->sync(...)` dengan `sort_order` | **Sesuai** |

#### Ringkasan Pemetaan Data yang Bisa Ditampilkan di Slide Uji Kesesuaian
- `P1` Belalang → `G1 (0.50), G2 (0.70), G3 (0.70), G4 (0.50)`
- `P2` Bercak Daun → `G5 (0.70), G6 (0.70)`
- `P3` Bulai → `G7 (0.90), G8 (0.70)`
- `P4` Busuk Batang → `G9 (0.80), G10 (0.60), G11 (0.80)`
- `P5` Gosong → `G12 (0.60), G13 (0.80), G14 (0.80), G15 (0.80)`
- `P6` Hawar Daun → `G16 (0.60), G17 (0.70), G18 (0.80), G19 (0.40)`
- `P7` Karat → `G20 (0.90), G21 (0.70)`
- `P8` Lalat Bibit → `G22 (1.00), G23 (0.90), G24 (0.80), G25 (0.90)`
- `P9` Mosaik → `G26 (0.70), G27 (0.60), G28 (0.60)`
- `P10` Penggerek Batang → `G29 (1.00)`
- `P11` Penggerek Tongkol → `G30 (0.80), G31 (0.50)`
- `P12` Ulat Grayak → `G32 (0.70), G33 (0.60)`
- `P13` Ulat Tanah → `G34 (1.00), G35 (0.80), G36 (0.50)`

> [!NOTE]
> **Transparansi Ilmiah untuk Penguji Agronomi:** Jika penguji menyoroti bahwa beberapa pemetaan gejala pada artikel rujukan tampak tertukar dibanding literatur agronomi umum (misal `G7` bercak karat masuk ke `P3` Bulai atau `G9–G11` masuk ke `P4` Busuk Batang), jelaskan bahwa **pengujian kesesuaian sistem mengacu secara setia pada dataset Tabel 2 & 3 artikel sumber** agar validasi matematisnya cocok. Apabila ke depan ingin disesuaikan ke taksonomi agronomi terbaru, cukup memperbarui `KnowledgeBaseSeeder.php` tanpa menyentuh `CertaintyFactorService.php`.

### 3.3. Pembuktian 2: Cakupan Pengujian Otomatis (*Automated Testing*) di Kodebase
Sistem sudah dilengkapi **2 file test PHPUnit** yang dikonfigurasi terisolasi di `phpunit.xml` memakai SQLite `:memory:` (`DB_CONNECTION=sqlite`, `DB_DATABASE=:memory:`):

#### A. Unit Test — `tests/Unit/CertaintyFactorServiceTest.php` (4 Skenario Pengujian Algoritma)
1. **`test_article_table_4_scenario_matches_68_32_percent_belalang_and_42_percent_bercak_daun`**
   - *Input:* `G1=0.4`, `G2=0.8`, `G3=0`, `G4=0.2`, `G5=0.6`, `G6=0`.
   - *Verifikasi:* `selected_codes` = `['G1', 'G2', 'G4', 'G5']`, 2 penyakit terpicu, peringkat 1 `Belalang` (`cf_combine = 0.6832`, `68,32%`, langkah combine tahap 1 = `0.648` dan tahap 2 = `0.6832`), peringkat 2 `Bercak Daun` (`cf_combine = 0.42`, `42%`).
2. **`test_all_zero_inputs_produce_empty_diagnosis`**
   - *Input:* `G1=0`.
   - *Verifikasi:* `selected_codes` kosong, `calculations` kosong, `top_result` bernilai `null`.
3. **`test_four_symptoms_combine_and_single_symptom_100_percent`**
   - *Input:* seluruh gejala `P6` Hawar Daun (`G16..G19`) bernilai `1.0`, plus `G29` (`P10` Penggerek Batang, `cf_expert = 1.0`) bernilai `1.0`.
   - *Verifikasi:* Penggerek Batang menang `100%` (karena `1.0 * 1.0 = 1.0`), sedangkan Hawar Daun 4 gejala digabung menghasilkan $1 - (0.4 \times 0.3 \times 0.2 \times 0.6) = 0.9856$ (`98,56%`).
4. **`test_percentage_formatting`**
   - *Verifikasi:* `68.32` → `68,32%`, `42.0` → `42%`, `100` → `100%`, `50.5` → `50,50%`.

#### B. Feature Test — `tests/Feature/DiagnosisFlowTest.php` (5 Skenario End-to-End HTTP & Database)
Menggunakan `RefreshDatabase` dan `KnowledgeBaseSeeder`:
1. **`test_home_page_displays_hero_and_cara_kerja`**: Memastikan halaman `/` merender judul `DIPETGUNG.`, tombol `Get Started`, dan 3 langkah `Cara Kerja`.
2. **`test_diagnosa_page_renders_all_36_symptoms`**: Memastikan `/diagnosa` menampilkan `G1` hingga `G36` beserta opsi `Sangat Yakin`.
3. **`test_article_table_4_diagnosis_produces_exact_results_and_can_be_saved_and_managed`**: Menguji alur penuh dari `POST /diagnosa` → redirect `/diagnosa/hasil` → tampil `Belalang 68,32%` & `Bercak Daun 42%` → `POST /diagnosa/simpan` tersimpan ke `diagnosis_histories` → klik simpan kedua kali **tidak menggandakan** record (`assertDatabaseCount('diagnosis_histories', 1)`) → muncul di `/riwayat` → hapus via `DELETE /riwayat/{id}` sukses mengosongkan tabel.
4. **`test_validation_rejects_all_zero_or_invalid_inputs`**: Menguji penolakan jika semua gejala `0`, nilai di luar skala seperti `0.9`, atau kode gejala tidak dikenal seperti `G99`.
5. **`test_result_page_without_session_redirects_to_diagnosa`**: Memastikan akses langsung ke `/diagnosa/hasil` tanpa data diagnosa di session diarahkan kembali ke `/diagnosa`.

*(Catatan: di repository juga terdapat 2 file test bawaan Laravel yaitu `tests/Unit/ExampleTest.php` dan `tests/Feature/ExampleTest.php`.)*

### 3.4. Tabel Matriks Pengujian (Siap Salin ke Slide Presentasi)

| No | Skenario Uji | Input / Aksi | Hasil yang Diharapkan (*Expected*) | Jenis Pengujian |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Halaman Beranda | Akses `GET /` | Tampil Hero, tombol *Get Started*, dan 3 kartu *Cara Kerja* | Feature Test / UI |
| 2 | Muat Kuesioner Gejala | Akses `GET /diagnosa` | Seluruh 36 gejala (`G1`–`G36`) & 6 opsi keyakinan tampil urut | Feature Test / UI |
| 3 | Kesesuaian Hitungan Kasus Referensi (Tabel 4) | `G1=0.4`, `G2=0.8`, `G4=0.2`, `G5=0.6` | `Belalang = 68,32%` (tahap 1: `0.648`, tahap 2: `0.6832`), `Bercak Daun = 42%` | Unit & Feature Test |
| 4 | Gejala Tunggal `CF=1.0` vs 4 Gejala | `G16..G19 = 1.0`, `G29 = 1.0` | `Penggerek Batang = 100%` (rank 1), `Hawar Daun = 98,56%` (rank 2) | Unit Test |
| 5 | Validasi Semua Gejala Nol (`0`) | Semua `G1..G36 = 0` | Ditolak validasi dengan pesan error pada `symptoms` | Feature Test |
| 6 | Validasi Nilai / Kode Ilegal | `G1 = 0.9` atau `G99 = 0.8` | Ditolak validasi (di luar skala CF / kode tidak ditemukan) | Feature Test |
| 7 | Akses Hasil Tanpa Session | `GET /diagnosa/hasil` langsung | Redirect kembali ke `/diagnosa` | Feature Test |
| 8 | Simpan Riwayat & Anti-Duplikat | `POST /diagnosa/simpan` 2x berturut-turut | Hanya 1 baris tersimpan di `diagnosis_histories`, tampil di `/riwayat` | Feature Test |
| 9 | Hapus Riwayat | `DELETE /riwayat/{id}` | Data terhapus dari tabel `diagnosis_histories` dan redirect ke `/riwayat` | Feature Test |

### 3.5. Cara Mendemokan Pengujian Secara Langsung (*Live Proof*)
Jika menjalankan verifikasi di komputer lokal saat presentasi:
1. Pastikan dependensi terpasang (`composer install`, karena folder `vendor/` tidak ikut disimpan di Git).
2. Pastikan database sudah dimigrasi & di-seed (`php artisan migrate --seed`).
3. Jalankan test suite otomatis di terminal:
   ```powershell
   php artisan test
   ```
   Tunjukkan kepada penguji bahwa seluruh Unit Test dan Feature Test berjalan pada lingkungan terisolasi (`sqlite :memory:`) dan memvalidasi angka `68,32%` serta `42%` secara otomatis.
4. Lanjutkan dengan **demo browser** memakai skenario `G1=0.4`, `G2=0.8`, `G4=0.2`, `G5=0.6` lalu buka tab **Perhitungan** untuk memperlihatkan bahwa angka di UI identik dengan perhitungan manual Tupoksi 1 dan angka uji Tupoksi 3.

> [!IMPORTANT]
> **Peringatan Kejujuran Saat Presentasi:** Hanya sampaikan hasil `PASS` dari `php artisan test` apabila Anda benar-benar sudah menjalankan perintah `php artisan test` di mesin presentasi dan melihat output seluruh test lolos di layar. Pada kondisi repositori bersih sebelum `composer install`, `vendor/autoload.php` belum tersedia sehingga command `php artisan test` harus didahului `composer install`.

### 3.6. Naskah Presentasi Siap Baca (Tupoksi 3)
> *"Terima kasih, saya [Nama] melanjutkan ke Tupoksi 3, yaitu pengujian sistem dan kesesuaiannya dengan data.*
> *Pengujian kami lakukan dalam dua lapisan: pertama kesesuaian basis pengetahuan, dan kedua pengujian otomatis serta fungsional.*
> *Dari sisi kesesuaian data, seluruh isi tabel referensi artikel—yaitu 36 gejala `G1` hingga `G36` lengkap dengan bobot `CF Pakar`-nya, 13 jenis penyakit/hama `P1` hingga `P13`, serta relasi aturannya—telah dipetakan 100% ke `KnowledgeBaseSeeder`.*
> *Dari sisi pengujian perangkat lunak, sistem memiliki dua suite pengujian PHPUnit: `CertaintyFactorServiceTest` sebagai Unit Test untuk memverifikasi rumus matematika secara presisi, dan `DiagnosisFlowTest` sebagai Feature Test untuk menguji alur penuh dari HTTP request, validasi, session, hingga operasi simpan dan hapus database.*
> *Sebagai bukti kesesuaian paling konkret, ketika kami memasukkan kasus uji Tabel 4 dari artikel rujukan (`G1` Sedikit Yakin, `G2` Yakin, `G4` Tidak Tau, dan `G5` Cukup Yakin), hasil perhitungan manual, hasil Unit Test, dan tampilan di browser menghasilkan angka yang persis sama: **Belalang 68,32%** dan **Bercak Daun 42%**. Selain itu, pengujian negatif juga memastikan sistem menolak input nol semua, nilai di luar skala seperti `0.9`, kode gejala palsu `G99`, serta mencegah penyimpanan riwayat ganda saat tombol simpan diklik dua kali.*
> *Dengan demikian, algoritma, implementasi kode, dan kesesuaian data pada sistem DIPETGUNG telah terverifikasi secara menyeluruh."*

### 3.7. Antisipasi Pertanyaan Penguji untuk Tupoksi 3
- **Tanya:** *"Apa bedanya Unit Test dan Feature Test yang kalian buat?"*
  **Jawab:** Unit Test (`CertaintyFactorServiceTest`) menguji logika murni kelas `CertaintyFactorService` di memori tanpa menyentuh HTTP atau database, sehingga sangat cepat memvalidasi rumus matematika. Feature Test (`DiagnosisFlowTest`) menguji keseluruhan sistem secara end-to-end menggunakan simulasi HTTP request, validasi `StoreDiagnosisRequest`, session, View Blade, dan database SQLite `:memory:` yang di-seed dengan `KnowledgeBaseSeeder`.
- **Tanya:** *"Mengapa data uji yang paling ditekankan adalah kasus 68,32% dan 42%?"*
  **Jawab:** Karena kasus itu adalah skenario pembanding langsung dari Tabel 4 artikel ilmiah acuan yang melibatkan lebih dari satu penyakit terpicu, gejala bernilai `0` yang harus diabaikan (`G3` dan `G6`), 1 penyakit dengan 3 gejala (`Belalang` butuh 2 tahap `CF Combine`), dan 1 penyakit dengan 1 gejala (`Bercak Daun` tanpa `CF Combine`). Selain itu, kami juga menguji kasus batas 4 gejala penuh (`Hawar Daun 98,56%`) dan gejala tunggal `CF=1.0` (`Penggerek Batang 100%`).
- **Tanya:** *"Bagaimana jika data pengguna asli di lapangan menghasilkan dua penyakit dengan persentase sama?"*
  **Jawab:** Sudah kami tangani dengan dua lapis: pertama tie-breaker di `usort` memilih penyakit dengan `matched_count` lebih banyak, kedua `extractTiedTopResults()` mendeteksi semua penyakit yang seri di persentase tertinggi dan menampilkannya sebagai catatan pada halaman hasil agar tidak luput dari perhatian pengguna.

---

## Checklist Cepat Sebelum Presentasi (Hari-H)

- [ ] Jalankan `composer install` (jika `vendor/` belum ada di laptop presentasi).
- [ ] Pastikan file `.env` sudah ada (`copy .env.example .env` + `php artisan key:generate`) dan database sudah di-migrate serta di-seed (`php artisan migrate --seed`).
- [ ] Jalankan `php artisan test` dan pastikan seluruh test (`Unit` & `Feature`) berstatus **PASS** sebelum maju ke ruang sidang/presentasi.
- [ ] Siapkan tab browser: Beranda (`/`), Diagnosa (`/diagnosa`), dan buka 1 tab terminal/IDE untuk Tupoksi 2 & Tupoksi 3.
- [ ] Latihan transisi antar 3 pembicara agar total waktu pas dan tidak saling mengulang materi yang sudah dijelaskan anggota sebelumnya.
