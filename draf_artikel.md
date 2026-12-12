# Rancang Bangun Aplikasi Pencatatan Masa Suci Berbasis Flutter dengan Temu Kembali Fiqh TF-IDF

**Design and Performance Evaluation of Flutter-Based Purity Tracker Using TF-IDF Fiqh Information Retrieval**

**Penulis1\*, Penulis2, Penulis3**
¹Program Studi Teknik Informatika, Fakultas ..., Nama Institusi, Kota, Indonesia
Email: ¹penulis1@email.com, ²penulis2@email.com, ³\*penulis3@email.com
Email Penulis Korespondensi: penuliskorespondensi@email.com

Submitted: 99/99/9999; Accepted: 99/99/9999; Published: 99/99/9999

---

**Abstrak–**Penentuan masa suci dan hukum darah wanita dalam fikih Mazhab Syafi'i sering menimbulkan kebingungan bagi muslimah, sementara aplikasi pelacak haid konvensional umumnya hanya mencatat tanggal kalender tanpa dukungan rujukan fikih yang responsif. Penelitian ini bertujuan merancang, membangun, dan mengevaluasi performa aplikasi *mobile* Android **mySiklus** yang mengintegrasikan pencatatan siklus haid serta masa suci secara *offline-first* dengan mesin temu kembali informasi fikih lokal. Aplikasi dikembangkan menggunakan *framework* Flutter dengan arsitektur *Clean Feature-First*, manajemen *state* Riverpod, penyimpanan lokal `SharedPreferences`, serta *backend* Supabase PostgreSQL berfitur *Row Level Security* (RLS). Mesin pencari *Natural Language Processing* (NLP) di sisi klien menerapkan pra-pemrosesan teks bahasa Indonesia, pembobotan *Term Frequency-Inverse Document Frequency* (TF-IDF), dan *Cosine Similarity* pada 12 artikel fikih terkurasi. Pengujian otomatis terhadap 20 kueri menghasilkan rata-rata *latency* 0,183 ms, *Top-1 Accuracy* (*Hit@1*) 88,24%, *Macro Recall* 97,06%, serta ketepatan *zero-match* 100% pada kueri luar domain. Evaluasi *profile build* pada perangkat fisik Vivo V2110 menggunakan Flutter DevTools menunjukkan performa *rendering* stabil pada 59 FPS dengan 0 *jank* pada sesi navigasi aktif serta konsumsi memori RSS stabil di kisaran ~220 MB tanpa *memory leak*. Hasil ini membuktikan bahwa aplikasi mySiklus responsif, akurat, dan layak digunakan secara luring maupun daring.

**Kata Kunci:** *Cosine Similarity*; Fiqh Darah Wanita; Flutter; *Information Retrieval*; TF-IDF

**Abstract–**Determining purity periods (*masa suci*) and Islamic jurisprudence (*fiqh*) rulings regarding women's blood under the Shafi'i school often causes confusion among Muslim women, whereas conventional period-tracking applications generally only record calendar dates without responsive *fiqh* references. This study aims to design, develop, and evaluate the performance of **mySiklus**, an Android mobile application integrating *offline-first* menstrual and purity period tracking with a local *fiqh* information retrieval engine. The application was built using the Flutter framework with a *Clean Feature-First* architecture, Riverpod state management, local `SharedPreferences` persistence, and a Supabase PostgreSQL backend secured with *Row Level Security* (RLS). The client-side *Natural Language Processing* (NLP) search engine implements Indonesian text preprocessing, *Term Frequency-Inverse Document Frequency* (TF-IDF) weighting, and *Cosine Similarity* across 12 curated *fiqh* articles. Automated testing on 20 queries achieved an average latency of 0.183 ms, 88.24% *Top-1 Accuracy* (*Hit@1*), 97.06% *Macro Recall*, and 100% *zero-match* accuracy on out-of-domain queries. Profiling in *profile mode* on a physical Vivo V2110 device using Flutter DevTools demonstrated stable rendering at 59 FPS with zero jank during active navigation and stable RSS memory consumption around ~220 MB without memory leaks. These results confirm that mySiklus is responsive, accurate, and reliable for both offline and online use.

**Keywords:** *Cosine Similarity*; Flutter; *Information Retrieval*; TF-IDF; Women's Blood Fiqh

---

## 1. PENDAHULUAN

Penentuan status kesucian dan hukum darah yang keluar dari rahim wanita merupakan persoalan fundamental bagi setiap muslimah karena berkaitan langsung dengan keabsahan ibadah harian, khususnya salat fardhu dan puasa Ramadan [1]. Dalam literatur fikih Mazhab Syafi'i, darah wanita diklasifikasikan ke dalam tiga kategori utama, yakni haid, nifas, dan istihadhah, yang masing-masing memiliki batasan waktu minimal, kebiasaan (*adat*), batas maksimal, serta konsekuensi hukum yang berbeda. Kompleksitas muncul ketika pendarahan terjadi secara terputus-putus, disertai flek keruh atau kuning (*kudrah* dan *shufrah*), ataupun berlanjut melebihi batas maksimal 15 hari 15 malam, serta adanya ketentuan jeda masa suci minimal 15 hari di antara dua siklus haid. Kurangnya pemahaman masyarakat awam terhadap batasan parameter fikih tersebut sering menyebabkan keraguan dalam menentukan kapan wajib mandi wajib (*ghusl*), kapan harus meng-*qadha* puasa, dan kapan tetap berkewajiban menunaikan salat dalam kondisi istihadhah [1].

Di sisi lain, perkembangan teknologi *smartphone* berbasis Android telah mendorong digitalisasi berbagai layanan pencatatan kesehatan pribadi dan reproduksi wanita [2], [3]. Meskipun telah banyak tersedia aplikasi pelacak haid (*period tracker*) komersial maupun akademik, aplikasi konvensional tersebut umumnya hanya berfokus pada pencatatan tanggal mulai dan selesai haid serta prediksi siklus berbasis kalender medis tanpa memberikan panduan hukum fikih yang kontekstual [2]. Padahal, dalam konteks kesehatan dan layanan publik berbasis seluler, kejelasan informasi, kemudahan navigasi, serta kecepatan respons antarmuka (*loading time* di bawah 1 detik) sangat menentukan tingkat penerimaan pengguna agar aplikasi benar-benar membantu aktivitas harian [4]. Selain itu, kebutuhan akan pencatatan yang tetap dapat diakses secara lancar ketika koneksi internet tidak stabil menuntut perancangan arsitektur penyimpanan lokal yang andal (*offline-first*) sebelum disinkronkan ke server *cloud* [7].

Sejumlah penelitian dalam lima tahun terakhir telah berupaya menjembatani kebutuhan pencatatan siklus maupun konsultasi hukum darah wanita melalui pendekatan komputasi. Pertama, Syarof dkk. [1] mengembangkan sistem pakar penentu hukum darah kewanitaan berbasis web menggunakan metode *Forward Chaining* dengan pendekatan *decision tree* yang mencakup 53 gejala dan 19 keputusan hukum. Meskipun mampu memberikan klasifikasi hukum darah, pendekatan tanya-jawab biner berbasis pohon keputusan bersifat kaku terhadap keluhan pengguna yang disampaikan dalam bahasa alami serta belum terintegrasi dengan fitur pelacakan kalender siklus harian. Kedua, Rizki dkk. [2] merancang aplikasi *Haid Tracker* berbasis web (PHP dan MySQL) dengan mengintegrasikan metode *Forward Chaining* dan *Certainty Factor* untuk skrining dini gangguan medis menstruasi berdasarkan empat variabel fisiologis. Walaupun berhasil menangani tumpang tindih gejala klinis secara probabilistik, sistem tersebut berfokus pada diagnosis gangguan medis dan bergantung pada koneksi server web, bukan pada temu kembali panduan fikih ibadah Mazhab Syafi'i secara *offline-first*.

Ketiga, pada ranah digitalisasi literatur keagamaan berbasis Android, Mahendra dan Asmarajaya [5] membangun aplikasi pelestarian Kidung Sekar Madya menggunakan Kotlin dan Firebase. Aplikasi tersebut terbukti layak secara fungsional dan *usability*, namun penyajian materinya masih bersifat statis tanpa mekanisme pencarian cerdas berbasis kemiripan teks (*text similarity*). Keempat, Kartika dan Priyawati [6] mengembangkan aplikasi *mobile* berbasis Flutter dengan *backend* Supabase (PostgreSQL) dan melakukan evaluasi performa *rendering* menggunakan Flutter DevTools (mencapai 59–60 FPS) serta pemantauan memori melalui Android Profiler. Akan tetapi, penelitian tersebut diterapkan pada sistem presensi yang bergantung penuh pada konektivitas daring (*online-dependent*) serta belum mengimplementasikan mesin pemrosesan bahasa alami (*Natural Language Processing* / NLP) di sisi klien. Kelima, dari sisi kualitas dan pengalaman pengguna aplikasi *mobile*, penelitian Novita dan Magdalena [7] menegaskan pentingnya dukungan penyimpanan lokal luring pada perangkat Android, sementara studi Putra dkk. [8], Alawi dkk. [9], serta Iffatunadia dkk. [10] menyoroti bahwa ketidaksinkronan data antar-modul, lemahnya validasi input, dan antarmuka yang membingungkan dapat menurunkan keandalan sistem secara keseluruhan.

Berdasarkan pemetaan penelitian terdahulu tersebut, teridentifikasi adanya kesenjangan penelitian (*research gap*): belum adanya aplikasi *mobile* berbasis Flutter dengan arsitektur *offline-first* yang memadukan pelacakan masa suci dan riwayat haid secara tersinkronisasi (lokal `SharedPreferences` dan *cloud* Supabase berfitur *Row Level Security*) bersama mesin temu kembali informasi (*Information Retrieval*) berbasis pembobotan *Term Frequency-Inverse Document Frequency* (TF-IDF) dan *Cosine Similarity* [TODO: Sitasi TF-IDF] untuk panduan fikih darah wanita. Berbeda dengan sistem pakar berbasis aturan statis yang menghasilkan fatwa biner kaku, pendekatan *Information Retrieval* memungkinkan pengguna mengetikkan keluhan atau pertanyaan fikih dalam bahasa Indonesia sehari-hari dan memperoleh artikel rujukan kitab klasik Mazhab Syafi'i yang paling relevan dalam hitungan sub-milidetik, sekaligus tetap menjaga prinsip kehati-hatian beribadah.

Oleh karena itu, penelitian ini bertujuan untuk merancang dan membangun aplikasi Android **mySiklus** menggunakan arsitektur *Clean Feature-First* pada Flutter dengan manajemen *state* Riverpod, mengimplementasikan mesin pencari NLP lokal (TF-IDF dan *Cosine Similarity*) di sisi klien pada 12 artikel fikih terkurasi, serta mengevaluasi kinerja sistem secara menyeluruh. Evaluasi mencakup pengujian kecepatan (*latency*) dan akurasi temu kembali (menggunakan *Precision*, *Recall*, *F1-Score*, *Top-1 Accuracy*, dan *Zero-Match Handling*) terhadap 20 kueri uji, verifikasi perbaikan *bug* sinkronisasi kalender dan *cache*, serta *profiling* performa *rendering* (FPS) dan efisiensi memori (RSS serta *Dart Heap*) langsung pada perangkat fisik Android melalui Flutter DevTools. Penelitian ini diharapkan dapat menghasilkan asisten digital pencatatan masa suci yang akurat, ringan, responsif secara luring maupun daring, serta memberikan kontribusi empiris bagi pengembangan aplikasi kesehatan islami berbasis *mobile*.

## 2. METODOLOGI PENELITIAN

### 2.1 Tahapan Penelitian

Penelitian ini dilaksanakan melalui lima tahapan sistematis agar perancangan perangkat lunak, implementasi mesin temu kembali informasi, serta pengujian performa berjalan terstruktur dan terukur. Alur tahapan penelitian disajikan pada Gambar 1.

```mermaid
flowchart LR
    A["1. Studi Literatur & Kurasi Korpus Fiqh"] --> B["2. Perancangan Arsitektur & Basis Data"]
    B --> C["3. Implementasi Aplikasi Flutter & Mesin NLP"]
    C --> D["4. Pengujian NLP, Fungsional, & Profiling Perangkat"]
    D --> E["5. Analisis Hasil & Rekomendasi"]
```
**Gambar 1.** Diagram Alir Tahapan Penelitian

Tahapan penelitian pada Gambar 1 dijabarkan sebagai berikut:
a. **Studi Literatur dan Kurasi Korpus Fiqh:** Mengkaji penelitian terdahulu terkait sistem pakar darah wanita, arsitektur aplikasi *mobile*, serta metode evaluasi performa perangkat lunak. Pada tahap ini juga dilakukan kurasi 12 artikel fikih inti Mazhab Syafi'i (`default_fiqh_corpus.dart`) dari kitab rujukan klasik seperti *Safinatun Najah*, *Fathul Qorib*, *Al-Majmu'*, *Fathul Mu'in*, dan *Al-Umm* yang dikelompokkan ke dalam lima kategori: *Haid*, *Nifas*, *Istihadah*, *Masa Suci*, dan *Ibadah*.
b. **Perancangan Arsitektur dan Basis Data:** Merancang arsitektur aplikasi *Clean Feature-First*, manajemen *state* reaktif menggunakan Riverpod, strategi penyimpanan *offline-first* dengan `SharedPreferences`, serta skema basis data relasional PostgreSQL pada Supabase yang dilengkapi kebijakan *Row Level Security* (RLS).
c. **Implementasi Aplikasi dan Mesin NLP:** Mengimplementasikan antarmuka aplikasi Android menggunakan Flutter SDK 3.29.3 dan Dart 3.7.2, termasuk modul pelacakan siklus (`CycleNotifier`), kalender *read-only* (`TableCalendar`), serta mesin pencari lokal (`TextPreprocessor` dan `TfidfEngine`).
d. **Pengujian Fungsional, NLP, dan *Profiling* Perangkat:** Menjalankan pengujian otomatis unit dan *widget* (`flutter_test`) untuk memverifikasi ketepatan penyimpanan riwayat haid dan performa mesin NLP pada 20 skenario kueri, serta melakukan *profiling* *frame rate* (FPS) dan penggunaan memori secara langsung pada perangkat fisik Android menggunakan Flutter DevTools dalam mode *profile build* [6].
e. **Analisis Hasil:** Mengevaluasi metrik *latency*, *Precision*, *Recall*, *F1-Score*, *Top-1 Accuracy*, *Zero-Match Handling*, kestabilan *rendering* (*jank frame*), dan konsumsi memori (RSS serta *Dart Heap*) untuk merumuskan kesimpulan dan rekomendasi pengembangan lanjutan.

### 2.2 Arsitektur Sistem dan Skema Basis Data

Aplikasi **mySiklus** dibangun menggunakan arsitektur *Clean Feature-First* pada Flutter dengan pemisahan direktori `core/` (konstanta tema, warna, dan layanan `SupabaseService`) serta `features/` yang dibagi menjadi tiga domain utama, yaitu `auth`, `cycle`, dan `fiqh`. Setiap fitur dipisahkan ke dalam lapisan `data` (model dan sumber data lokal/korpus), `domain` (logika bisnis dan mesin NLP), serta `presentation` (*provider* Riverpod dan layar antarmuka). Pengelolaan *state* menggunakan pustaka `flutter_riverpod` melalui `CycleNotifier` dan `FiqhNotifier` agar pembaruan status masa suci dan hasil pencarian fikih berlangsung reaktif tanpa membangun ulang (*rebuild*) komponen antarmuka secara berlebihan.

Untuk menjamin ketersediaan aplikasi tanpa ketergantungan penuh pada jaringan internet (*offline-first*) [7], seluruh riwayat siklus pengguna disimpan terlebih dahulu secara lokal pada `SharedPreferences` menggunakan dua kunci sinkronisasi, yaitu `riwayat_siklus_haid` (serialisasi daftar objek `CycleModel` berformat JSON) dan `riwayat_haid` (daftar tanggal ISO-8601). Apabila pengguna masuk (*authenticated*), `CycleNotifier` menyinkronkan data dengan layanan *Backend-as-a-Service* (BaaS) Supabase berbasis PostgreSQL [6]. Skema basis data relasional (`001_initial_schema.sql`) terdiri atas empat tabel utama:
a. **`public.users`:** Menyimpan profil pengguna (`id`, `name`, `email`) yang terhubung otomatis dengan `auth.users` melalui *trigger* `handle_new_user()` dan dilindungi kebijakan RLS `auth.uid() = id`.
b. **`public.cycles`:** Menyimpan catatan tanggal mulai (`start_date`), tanggal selesai (`end_date`), durasi (`duration_haid`), dan catatan siklus dengan indeks `idx_cycles_user_start_date` serta kebijakan RLS `auth.uid() = user_id`.
c. **`public.fiqh_articles`:** Menyimpan basis pengetahuan artikel fikih (`title`, `content`, `category`, `search_keywords`, `reference`, `author_reviewer`) dengan akses baca (*read-only* `SELECT`) bagi pengguna terautentikasi.
d. **`public.search_logs`:** Mencatat kueri pencarian pengguna, artikel yang cocok (`matched_article_id`), dan skor kemiripan (`similarity_score`) untuk kebutuhan audit evaluasi temu kembali.

Alur interaksi antara komponen antarmuka, penyimpanan lokal-cloud, dan mesin pencari TF-IDF diilustrasikan pada Gambar 2.

```mermaid
flowchart TD
    UI["Antarmuka Pengguna (HomeScreen, CalendarScreen, FiqhSearchScreen)"] --> RP["State Management (Riverpod: CycleNotifier & FiqhNotifier)"]
    RP -->|"Offline-First"| SP["SharedPreferences Lokal (riwayat_siklus_haid & riwayat_haid)"]
    RP -->|"Sinkronisasi Cloud (RLS)"| SB["Supabase PostgreSQL (users, cycles, fiqh_articles, search_logs)"]
    RP -->|"Kueri Bahasa Alami"| PRE["TextPreprocessor (Case Folding, Tokenisasi, Stopword, Stemming)"]
    PRE -->|"Token Kueri"| TFIDF["TfidfEngine (Vektor TF-IDF & Cosine Similarity)"]
    CORPUS["DefaultFiqhCorpus (12 Artikel Terkurasi)"] -->|"Indeks Pra-komputasi"| TFIDF
    TFIDF -->|"Top-K Artikel (Skor >= Threshold)"| UI
```
**Gambar 2.** Arsitektur Sistem *Clean Feature-First* dan Alur *Information Retrieval* TF-IDF pada mySiklus

### 2.3 Formulasi Mesin Pencari NLP (TF-IDF dan Cosine Similarity)

Mesin temu kembali informasi pada **mySiklus** berjalan sepenuhnya di sisi klien (*client-side*) melalui dua kelas utama, yaitu `TextPreprocessor` dan `TfidfEngine` [TODO: Sitasi TF-IDF]. Sebelum pembobotan dilakukan, seluruh teks gabungan dokumen (judul, kata kunci pencarian, dan isi artikel) maupun kueri pengguna melewati lima tahap pra-pemrosesan pada `TextPreprocessor`:
a. ***Case Folding*:** Mengubah seluruh karakter menjadi huruf kecil (*lowercase*).
b. **Normalisasi Karakter:** Menghapus tanda baca dan angka menggunakan ekspresi reguler `[^a-z\s]` sehingga hanya menyisakan huruf alfabet dan spasi.
c. **Tokenisasi:** Memecah string teks menjadi daftar kata (*token*) berdasarkan pemisah spasi (`\s+`).
d. **Penghapusan *Stopword* dan Penyaringan Panjang:** Membuang kata umum tidak bermakna (*stopword*) bahasa Indonesia (seperti *yang*, *dan*, *di*, *ke*, *dari*, *adalah*) serta token dengan panjang $\le 2$ karakter.
e. ***Stemming* Ringan:** Memotong partikel dan imbuhan dasar bahasa Indonesia melalui fungsi `simpleStem`, meliputi partikel akhir (`-nya`, `-lah`, `-kah`, `-pun`, `-ku`, `-mu`), akhiran (`-kan`, `-an`, `-i`), serta awalan (`meng-`, `meny-`, `men-`, `mem-`, `me-`, `ber-`, `ter-`, `di-`, `ke-`, `se-`).

Selanjutnya, `TfidfEngine` membangun indeks korpus untuk $N = 12$ dokumen. Bobot *Term Frequency* (TF) untuk *term* $t$ pada dokumen $d$ dihitung secara ternormalisasi menggunakan persamaan (1), sedangkan bobot *Inverse Document Frequency* (IDF) dengan *smoothing* dihitung menggunakan persamaan (2) [TODO: Sitasi TF-IDF]:

$$\mathrm{TF}(t, d) = \frac{f_{t,d}}{|d|}$$
(1)

$$\mathrm{IDF}(t) = \ln\left(\frac{1 + N}{1 + \mathrm{df}(t)}\right) + 1$$
(2)

di mana $f_{t,d}$ merupakan jumlah kemunculan *term* $t$ dalam dokumen $d$, $|d|$ adalah total token hasil pra-pemrosesan pada dokumen $d$, $N$ adalah jumlah total dokumen dalam korpus, dan $\mathrm{df}(t)$ adalah banyaknya dokumen yang mengandung *term* $t$. Nilai bobot TF-IDF untuk setiap *term* pada vektor dokumen maupun vektor kueri kemudian diperoleh melalui persamaan (3), dengan nilai $\mathrm{IDF}(t) = 1{,}0$ apabila *term* kueri tidak ditemukan di dalam kosakata korpus:

$$w_{t,d} = \mathrm{TF}(t, d) \times \mathrm{IDF}(t)$$
(3)

Tingkat kemiripan antara vektor kueri pengguna $\mathbf{q}$ dan vektor dokumen fikih $\mathbf{d}$ diukur menggunakan metode *Cosine Similarity* sebagaimana dirumuskan pada persamaan (4) [TODO: Sitasi TF-IDF]:

$$\mathrm{CosineSimilarity}(\mathbf{q}, \mathbf{d}) = \frac{\sum_{i=1}^{V} q_i \cdot d_i}{\|\mathbf{q}\| \cdot \|\mathbf{d}\|}, \quad \|\mathbf{v}\| = \sqrt{\sum_{i=1}^{V} v_i^2}$$
(4)

Dokumen yang memiliki nilai kemiripan memenuhi ambang batas ($\mathrm{similarity} \ge \text{threshold}$) diurutkan secara menurun (*descending*) dan dikembalikan sebanyak $\text{topK}$ artikel teratas.

### 2.4 Skenario Pengujian dan Metrik Evaluasi

Untuk menjamin keandalan fungsional dan efisiensi sumber daya [11], [12], pengujian dilakukan menggunakan lingkungan perangkat keras dan perangkat lunak yang dirangkum pada Tabel 1.

**Tabel 1.** Spesifikasi Lingkungan Pengujian Perangkat Keras dan Lunak

| Komponen | Spesifikasi Lingkungan Pengujian |
| :--- | :--- |
| Perangkat Uji (*Mobile*) | Vivo V2110 — Android 13 (API Level 33), Arsitektur `arm64` (64-bit) |
| Perangkat Host (*Workstation*) | Windows 11 (x64) — Microsoft Windows Version 10.0.22621.525 |
| *Framework* & SDK | Flutter 3.29.3 (*Stable Channel*) / Dart SDK 3.7.2 |
| *Rendering Engine* | Impeller (*Android Native Profile Build*) |
| Alat *Profiling* & Pengujian | Flutter DevTools 2.42.3 (*Performance & Memory Profiler*) & `flutter_test` |
| Basis Data & *Backend* | Supabase (PostgreSQL + *Row Level Security*) & `SharedPreferences` Lokal |
| Korpus Pengujian NLP | 12 Artikel Fiqh Inti Terkurasi (`default_fiqh_corpus.dart`) — Mazhab Syafi'i |

Pengujian dibagi menjadi tiga fokus utama sebagai berikut:
a. **Pengujian Mesin NLP (`test/nlp_performance_test.dart`):** Mesin `TfidfEngine` diuji secara otomatis menggunakan `flutter test` terhadap 20 kueri berbahasa Indonesia alami dengan parameter `topK = 3` dan `threshold = 0,01`. Kueri terdiri atas 17 kueri relevan (#1–#17) seputar batas haid, tanda suci, masa suci minimal 15 hari, darah terputus, istihadhah, mandi wajib, flek *kudrah*/*shufrah*, *qadha* puasa dan salat, nifas, darah *fasad*, serta amalan saat haid; ditambah 3 kueri di luar domain fikih (#18–#20) untuk menguji *Zero-Match Handling* (memastikan tidak ada *false positive*). Waktu eksekusi diukur menggunakan `Stopwatch` dalam resolusi mikrodetik lalu dikonversi ke milidetik (ms) dengan target $< 100\text{ ms}$. Akurasi temu kembali dievaluasi menggunakan *Precision* ($P$), *Recall* ($R$), dan *F1-Score* (*Macro* dan *Micro*) pada persamaan (5)–(7), serta *Top-1 Accuracy* (*Hit@1*) pada persamaan (8) [TODO: Sitasi TF-IDF]:

$$P = \frac{TP}{TP + FP}, \quad R = \frac{TP}{TP + FN}$$
(5)

$$F1 = \frac{2 \cdot P \cdot R}{P + R}$$
(6)

$$\mathrm{Macro\text{-}Avg} = \frac{1}{M}\sum_{k=1}^{M} \mathrm{Metrik}_k$$
(7)

$$\mathrm{Hit@1} = \frac{\text{Jumlah kueri dengan artikel peringkat ke-1 relevan}}{M} \times 100\%$$
(8)

di mana $TP$ (*True Positive*) adalah artikel relevan yang berhasil ditemukan, $FP$ (*False Positive*) adalah artikel tidak relevan yang ikut terambil, $FN$ (*False Negative*) adalah artikel relevan yang gagal ditemukan, dan $M = 17$ adalah jumlah kueri relevan.
b. **Verifikasi Fungsional dan Penyimpanan Lokal (`test/riwayat_haid_storage_test.dart`):** Pengujian *widget* otomatis dijalankan untuk memverifikasi penyimpanan `SharedPreferences`, perhitungan hari suci, perilaku kalender *read-only*, serta perbaikan dua *bug* kritis pra-*profiling* terkait *race condition* pada fitur *Reset Cache* (`calendar_screen.dart`) dan logika *fallback* tanggal mulai haid (`home_screen.dart`).
c. **Pengujian Performa UI dan Memori pada Perangkat Fisik:** Aplikasi dijalankan langsung pada perangkat Vivo V2110 menggunakan mode *profile* (`flutter run --profile`) yang terhubung ke Flutter DevTools 2.42.3 [6]. Skenario interaksi meliputi inisialisasi Supabase, pencatatan siklus di Beranda, navigasi pergeseran bulan di Kalender, serta pencarian artikel dan pembukaan detail di Panduan Fiqh. Pengamatan difokuskan pada kestabilan *frame rate* mendekati 60 FPS (waktu render UI dan Raster $\le 16{,}6\text{ ms}$ per *frame*) [6] serta kestabilan konsumsi memori *Resident Set Size* (RSS), *Dart Heap*, dan aktivitas *Garbage Collection* (GC) tanpa indikasi *memory leak*.

## 3. HASIL DAN PEMBAHASAN

### 3.1 Implementasi Antarmuka dan Verifikasi Perbaikan Bug Kritis

Aplikasi **mySiklus** berhasil diimplementasikan pada platform Android dengan tiga navigasi utama yang dikelola oleh `MainNavigationScreen`, yakni layar **Beranda** (`home_screen.dart`), **Kalender** (`calendar_screen.dart`), dan **Panduan Fiqh** (`fiqh_search_screen.dart`). Pada layar Beranda, pengguna dapat mencatat hari pertama haid maupun menandai berakhirnya darah untuk masuk ke masa suci, yang secara otomatis menghitung penghitung (*counter*) hari suci berjalan dan menampilkan status kewajiban ibadah salat serta puasa. Layar Kalender mengintegrasikan pustaka `TableCalendar` untuk memvisualisasikan rentang hari haid, masa suci minimal 15 hari, dan penanda hari ini secara *read-only* (*Sinkronisasi Murni*), sehingga seluruh perubahan data terpusat melalui alur pencatatan di Beranda guna mencegah inkonsistensi riwayat. Sementara itu, layar Panduan Fiqh menyediakan bilah pencarian kueri bahasa alami berbasis `TfidfEngine`, tab penyaringan kategori (*Semua*, *Haid*, *Nifas*, *Istihadah*, *Masa Suci*, *Ibadah*), lembar detail artikel lengkap dengan rujukan kitab (`article_detail_sheet.dart`), serta modul pendukung seperti panduan *Qadha* Puasa (`qadha_puasa_screen.dart`) dan tata cara mandi wajib (`mandi_wajib_screen.dart`).

Sebelum dilakukan *profiling* performa pada perangkat fisik, pengujian otomatis `test/riwayat_haid_storage_test.dart` dan inspeksi alur penyimpanan lokal mengidentifikasi dua *bug* fungsional kritis pada manajemen *cache* dan sinkronisasi tanggal siklus. Temuan pertama berupa *race condition* pada tombol *Reset Cache* di `calendar_screen.dart`, di mana pemanggilan `prefs.clear()` berjalan secara asinkron tanpa kata kunci `await` sebelum `loadCycles()` dieksekusi, sehingga data uji lama berpotensi dimuat kembali ke memori. Temuan kedua berupa kekeliruan logika *fallback* pada fungsi `catatSelesaiSuci()` di `home_screen.dart`, yang sempat menarik `riwayatHaid.first` dari *cache* lama ketika `ongoingHaidStart` bernilai `null`. Perbandingan kondisi sebelum dan sesudah perbaikan dirangkum pada Tabel 2, sedangkan visualisasi konsistensi tampilan kalender pasca-perbaikan ditunjukkan pada Gambar 3.

**Tabel 2.** Perbandingan Perbaikan *Bug* Kritis Sinkronisasi Kalender dan *Cache* (*Before/After*)

| Aspek / Modul | Kondisi Sebelum Perbaikan (*Before*) | Tindakan Perbaikan (*After*) | Hasil Verifikasi (`flutter_test`) |
| :--- | :--- | :--- | :--- |
| **Reset Cache Kalender** (`calendar_screen.dart`) | Pemanggilan `prefs.clear()` tanpa `await` memicu *race condition* dengan `loadCycles()`, sehingga data lama muncul kembali. | Penambahan `await prefs.clear()` sebelum memuat ulang siklus serta pengosongan langsung variabel *state* di memori. | **LULUS** — *Cache* `SharedPreferences` dan *state* kalender bersih total setelah reset. |
| **Logika *Fallback* Mulai Haid** (`home_screen.dart`) | Fungsi `catatSelesaiSuci()` menarik `riwayatHaid.first` dari *cache* lama saat `ongoingHaidStart == null`. | Penghapusan *fallback* *cache* lama sehingga rentang tanggal haid hanya dihitung dari siklus aktif yang valid. | **LULUS** — Rentang hari haid & 15 hari suci tersimpan akurat tanpa duplikasi data lama. |
| **Sinkronisasi Kalender *Read-Only*** (`calendar_screen.dart`) | Potensi manipulasi tanggal langsung di kalender serta munculnya *event marker* bawaan `TableCalendar`. | Penonaktifan *marker* bawaan dengan `const SizedBox()` dan penerapan banner *Sinkronisasi Murni (Read-Only)*. | **LULUS** — Pemilihan tanggal di kalender tidak mengubah data `riwayat_haid`. |

> **[Penanda Gambar 3]** *Perbandingan Tampilan Kalender Siklus & Masa Suci (Before vs After Perbaikan Sinkronisasi & Reset Cache)* — merujuk pada berkas bukti `WhatsApp Image 2026-12-12 at 10.58.45 (1).jpeg` (tampilan rentang haid tercatat) dan `WhatsApp Image 2026-12-12 at 10.58.45.jpeg` (tampilan kalender *read-only* tersinkronisasi).

Keberhasilan perbaikan *bug* tersebut mengonfirmasi pentingnya pengujian otomatis untuk mendeteksi anomali sinkronisasi antar-modul sebelum aplikasi masuk ke tahap evaluasi performa, sejalan dengan temuan Iffatunadia dkk. [10] mengenai urgensi validasi *state* dan sinkronisasi data pada sistem informasi multi-modul.

### 3.2 Hasil Pengujian dan Analisis Performa Mesin NLP (TF-IDF & Cosine Similarity)

Pengujian otomatis melalui perintah `flutter test test/nlp_performance_test.dart` terhadap 20 skenario kueri bahasa alami Indonesia (`topK = 3`, `threshold = 0,01`) berhasil diselesaikan dengan status lulus 100% (*All tests passed*). Ringkasan capaian metrik kecepatan dan akurasi temu kembali informasi disajikan pada Tabel 3, sedangkan rincian hasil untuk setiap kueri #1 hingga #20 ditampilkan pada Tabel 4 dan divisualisasikan pada Gambar 4.

**Tabel 3.** Ringkasan Metrik Evaluasi Kecepatan dan Akurasi Mesin NLP (20 Kueri)

| Metrik Evaluasi NLP | Hasil Aktual | Target Standar | Status |
| :--- | :--- | :--- | :--- |
| Rata-rata Waktu Eksekusi (*Avg Latency*) | **0,183 ms** | $< 100\text{ ms}$ | **SANGAT CEPAT** |
| *Latency* Minimum / Maksimum | **0,042 ms / 2,420 ms** | $< 100\text{ ms}$ | **SANGAT CEPAT** |
| *Top-1 Accuracy* (*Hit@1*) | **88,24% (15 / 17 kueri)** | $\ge 80\%$ | **OPTIMAL** |
| *Macro Recall* (17 Kueri Relevan) | **97,06% (0,9706)** | $\ge 80\%$ | **OPTIMAL** |
| *Micro Recall* (20 Kueri Total) | **94,44% (0,9444)** | $\ge 80\%$ | **OPTIMAL** |
| *Zero-Match Handling* (Kueri Luar Domain) | **100% (3 / 3 kueri)** | $100\%$ | **OPTIMAL** |
| *Macro Precision* / *Macro F1-Score* (*Top-3*) | **0,3333 / 0,4941** | *Ceiling Top-3* ($0{,}50$) | **LULUS** |

**Tabel 4.** Rincian Hasil Pengujian 20 Kueri Uji NLP (`topK = 3`, `threshold = 0,01`)

| No | Kueri Uji (Bahasa Alami) | *Latency* (ms) | *Top-3 Retrieved* | *Relevant* | *P* | *R* | *F1* | Status |
| :---: | :--- | :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | `batas minimal dan maksimal haid berapa hari` | 2,420 | `art-001`, `003`, `010` | `art-001` | 0,33 | 1,00 | 0,50 | MATCH |
| 2 | `darah keluar lebih dari 15 hari` | 0,073 | `art-011`, `004`, `001` | `art-001`, `005` | 0,33 | 0,50 | 0,40 | MATCH |
| 3 | `tanda suci haid sudah bersih pakai kapas` | 0,077 | `art-002`, `003`, `008` | `art-002` | 0,33 | 1,00 | 0,50 | MATCH |
| 4 | `keluar cairan putih setelah haid` | 0,049 | `art-008`, `002`, `003` | `art-002` | 0,33 | 1,00 | 0,50 | MATCH |
| 5 | `minimal masa suci antara dua haid` | 0,064 | `art-003`, `001`, `002` | `art-003` | 0,33 | 1,00 | 0,50 | MATCH |
| 6 | `keluar darah lagi sebelum 15 hari suci` | 0,054 | `art-003`, `011`, `004` | `art-003` | 0,33 | 1,00 | 0,50 | MATCH |
| 7 | `darah haid terputus berhenti lalu keluar lagi` | 0,056 | `art-004`, `011`, `001` | `art-004` | 0,33 | 1,00 | 0,50 | MATCH |
| 8 | `apa itu darah istihadah dan mustahadhah` | 0,050 | `art-005`, `011`, `004` | `art-005` | 0,33 | 1,00 | 0,50 | MATCH |
| 9 | `cara wudhu dan salat saat istihadah` | 0,057 | `art-006`, `010`, `007` | `art-006` | 0,33 | 1,00 | 0,50 | MATCH |
| 10 | `tata cara dan niat mandi wajib setelah haid` | 0,098 | `art-007`, `006`, `010` | `art-007` | 0,33 | 1,00 | 0,50 | MATCH |
| 11 | `hukum flek cokelat dan kuning sebelum suci` | 0,065 | `art-008`, `002`, `003` | `art-008` | 0,33 | 1,00 | 0,50 | MATCH |
| 12 | `wajib qadha puasa ramadan yang ditinggal haid` | 0,140 | `art-009`, `011`, `005` | `art-009` | 0,33 | 1,00 | 0,50 | MATCH |
| 13 | `apakah salat yang ditinggal saat haid harus qadha` | 0,091 | `art-009`, `011`, `006` | `art-009` | 0,33 | 1,00 | 0,50 | MATCH |
| 14 | `batas waktu darah nifas setelah melahirkan` | 0,059 | `art-010`, `001`, `011` | `art-010` | 0,33 | 1,00 | 0,50 | MATCH |
| 15 | `darah keluar kurang dari 24 jam darah fasad` | 0,060 | `art-011`, `001`, `004` | `art-011` | 0,33 | 1,00 | 0,50 | MATCH |
| 16 | `amalan yang boleh dan dilarang saat haid` | 0,049 | `art-012`, `003`, `001` | `art-012` | 0,33 | 1,00 | 0,50 | MATCH |
| 17 | `bolehkah zikir dan baca doa saat haid` | 0,052 | `art-012`, `003`, `001` | `art-012` | 0,33 | 1,00 | 0,50 | MATCH |
| 18 | `resep kue bolu pandan kukus lembut` | 0,054 | `-` | `-` | - | - | - | ZERO-MATCH OK |
| 19 | `harga tiket pesawat jakarta surabaya promo` | 0,045 | `-` | `-` | - | - | - | ZERO-MATCH OK |
| 20 | `jadwal pertandingan sepak bola liga inggris` | 0,042 | `-` | `-` | - | - | - | ZERO-MATCH OK |

> **[Penanda Gambar 4]** *Grafik Perbandingan Waktu Eksekusi (Latency) 20 Kueri Uji NLP* — memvisualisasikan lonjakan *cold start* `2,420 ms` pada kueri #1 dan kestabilan *warm query* pada rentang `0,042–0,140 ms` untuk kueri #2 hingga #20.

Berdasarkan data pada Tabel 3 dan Tabel 4, terdapat empat temuan ilmiah utama yang menjelaskan karakteristik kinerja mesin pencari `TfidfEngine`:
a. **Fenomena *Cold Start* vs *Warm Query* pada Kecepatan Komputasi:** Kueri #1 mencatat *latency* tertinggi sebesar `2,420 ms`, sedangkan kueri #2 hingga #20 turun drastis dan stabil pada rentang `0,042 ms` hingga `0,140 ms`, menghasilkan rata-rata keseluruhan `0,183 ms`. Lonjakan kecil pada kueri pertama disebabkan oleh *cold start* alokasi struktur data awal dan pemanasan *Just-In-Time* (JIT) / *cache* memori Dart VM saat pemanggilan pertama `TextPreprocessor.preprocess()` dan iterasi vektor. Karena `TfidfEngine` telah melakukan pra-komputasi vektor dokumen (`_docVectors`) dan norma (`_docNorms`) saat konstruksi objek, kompleksitas pencarian per kueri menjadi sangat ringan sehingga waktu respons berada jauh di bawah batas persepsi manusia maupun standar *loading time* aplikasi *mobile* ($< 1\text{ detik}$) [4].
b. **Interpretasi Matematis Batas Atas (*Ceiling*) *Precision@3* dan *Macro F1*:** Nilai *Macro Precision* sebesar `0,3333` dan *Macro F1-Score* sebesar `0,4941` bukan merupakan indikasi rendahnya akurasi, melainkan batas atas teoritis (*theoretical ceiling*) untuk skenario evaluasi `topK = 3` ketika korpus hanya memiliki 1 artikel *ground truth* pada sebagian besar kueri (16 dari 17 kueri relevan). Karena mesin mengembalikan 3 artikel rekomendasi teratas, maka pada kueri dengan 1 dokumen relevan nilai maksimum $P@3 = 1/3 = 0{,}3333$, dan dengan $R = 1{,}00$ nilai maksimum $F1 = (2 \times 0{,}3333 \times 1{,}00) / (0{,}3333 + 1{,}00) = 0{,}5000$. Capaian *Macro F1* sebesar `0,4941` (98,8% dari nilai ideal `0,5000`), yang ditopang oleh *Macro Recall* `97,06%` dan *Top-1 Accuracy* `88,24%`, membuktikan ketepatan pemeringkatan mesin pencari.
c. **Analisis Kueri Non-*Top-1* (#2 dan #4):** Dari 17 kueri relevan, 15 kueri berhasil menempatkan artikel target pada peringkat pertama (*Top-1*), sementara 2 kueri belum menduduki peringkat pertama. Pada kueri #2 (*"darah keluar lebih dari 15 hari"*), target `art-001` berada di peringkat ke-3 di bawah `art-011` dan `art-004`, sedangkan `art-005` tidak masuk dalam *Top-3*. Pada kueri #4 (*"keluar cairan putih setelah haid"*), target `art-002` berada di peringkat ke-2 di bawah `art-008`. Hal ini terjadi karena kata-kata berfrekuensi tinggi seperti `"darah"`, `"keluar"`, `"hari"`, dan `"haid"` muncul di banyak artikel sehingga menurunkan nilai IDF diskriminatifnya, sementara kata `"putih"` dan `"cairan"` pada kueri #4 beririsan dengan pembahasan keputihan/flek pada `art-008`. Meski demikian, artikel target utama tetap berhasil terambil dalam daftar *Top-3* rekomendasi.
d. **Ketahanan *Zero-Match Handling* (100%):** Seluruh 3 kueri di luar domain fikih (#18–#20) menghasilkan keluaran kosong (`-`) dengan skor kemiripan di bawah ambang batas `0,01`. Hal ini memastikan mesin pencari tidak memaksakan hasil yang menyesatkan (*false positive*) ketika pengguna mengetikkan kata kunci yang tidak relevan dengan fikih darah wanita.

### 3.3 Hasil Profiling Performa UI/Rendering (FPS) dan Efisiensi Memori (RAM)

Pengujian performa aplikasi pada perangkat fisik Vivo V2110 (Android 13, `arm64`) menggunakan *rendering engine* Impeller dalam mode *profile build* terhubung ke Flutter DevTools 2.42.3. Pengamatan *frame rate* dilakukan dalam dua sesi navigasi aktif (Beranda, Kalender, dan Panduan Fiqh) yang dirangkum pada Tabel 5 dan ditunjukkan pada Gambar 5.

**Tabel 5.** Hasil *Profiling* Performa *Rendering* UI (Flutter DevTools — *Performance*)

| Sesi Pengamatan | Rentang *Frame* | Rata-rata FPS | Waktu *Frame* UI & Raster | Jumlah *Jank* ($> 16{,}6\text{ ms}$) | Status |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Sesi 1 (Transisi Awal) | *Frame* 1791 – 1827 | **59 FPS** | UI: 1–6 ms \| Raster: 8–15 ms | 1 *frame* ringan (~19 ms) | **STABIL** |
| Sesi 2 (Navigasi Aktif) | *Frame* 1983 – 2018 | **59 FPS** | UI: 1–6 ms \| Raster: 4–11 ms | **0 *frame* (Nol *Jank*)** | **OPTIMAL** |

> **[Penanda Gambar 5]** *Hasil Profiling Flutter DevTools Performance (Sesi 2 — Rata-rata 59 FPS dengan 0 Jank Frame)* — merujuk pada berkas bukti `Screenshot 2026-12-12 104608.png`.

Berdasarkan Tabel 5 dan Gambar 5, **mySiklus** mampu mempertahankan rata-rata *frame rate* konstan sebesar **59 FPS** pada kedua sesi. Pada Sesi 1 hanya terdeteksi 1 *slow frame* ringan pada *frame* 1801 (~19 ms) saat transisi inisialisasi komponen awal, sedangkan pada Sesi 2 seluruh *frame* UI (1–6 ms) dan Raster (4–11 ms) berada jauh di bawah ambang batas 60 FPS ($16{,}6\text{ ms}$ per *frame*) dengan **0 *jank frame***. Hal ini membuktikan bahwa pemisahan *state* menggunakan Riverpod dan kustomisasi kalender `TableCalendar` tidak menimbulkan beban *rebuild* berlebih pada *UI thread* maupun GPU.

Selanjutnya, pemantauan efisiensi memori dilakukan pada rentang waktu 10:47:31 hingga 10:48:11 WIB selama perpindahan layar aktif dan proses inisialisasi Supabase. Ringkasan hasil *Memory Profiler* disajikan pada Tabel 6 dan Gambar 6.

**Tabel 6.** Hasil *Profiling* Efisiensi Memori (Flutter DevTools — *Memory*)

| Parameter Memori | Hasil Pengamatan (Vivo V2110) | Interpretasi Teknis |
| :--- | :--- | :--- |
| Total Memori Proses (*RSS*) | **Stabil pada kisaran ~215 – 225 MB** | Grafik datar tanpa lonjakan ekstrem; efisien untuk proses Android 64-bit. |
| Alokasi Objek Dart (*Dart Heap*) | **Sangat ringan pada kisaran ~20 – 35 MB** | Korpus 12 artikel NLP & *state* kalender menggunakan memori sangat minim. |
| Aktivitas *Garbage Collection* (GC) | **Berjalan periodik & terkendali** | Objek sementara dibersihkan secara normal tanpa penumpukan di memori. |
| Indikasi *Memory Leak* | **Tidak ditemukan (0 kebocoran)** | Tidak terdapat tren kenaikan kurva memori secara terus-menerus. |
| Log Inisialisasi *Backend* | **Supabase berhasil diinisialisasi** | Koneksi klien ke Supabase berjalan sukses tanpa *exception* di konsol. |

> **[Penanda Gambar 6]** *Hasil Profiling Flutter DevTools Memory (Stabilitas RSS ~215–225 MB dan Dart Heap ~20–35 MB Tanpa Memory Leak)* — merujuk pada berkas bukti `Screenshot 2026-12-12 104816.png`.

### 3.4 Pembahasan dan Perbandingan dengan Penelitian Terdahulu

Hasil pengujian **mySiklus** menunjukkan peningkatan kapabilitas yang signifikan dibandingkan penelitian terdahulu dalam ranah sistem pendukung ibadah dan pelacakan siklus wanita. Jika dibandingkan dengan sistem pakar web karya Syarof dkk. [1] yang menggunakan *Forward Chaining* berbasis *decision tree* serta aplikasi *Haid Tracker* karya Rizki dkk. [2] yang mengombinasikan *Forward Chaining* dan *Certainty Factor* untuk diagnosis gangguan medis klinis, **mySiklus** menawarkan paradigma yang berbeda melalui pendekatan *Information Retrieval* berbasis TF-IDF dan *Cosine Similarity*. Pendekatan ini membebaskan pengguna dari alur pertanyaan biner yang kaku dan memungkinkan pencarian rujukan kitab Mazhab Syafi'i menggunakan kueri bahasa Indonesia sehari-hari secara instan (`0,183 ms`) serta tetap dapat beroperasi secara luring (*offline-first*) tanpa ketergantungan pada server web [7].

Dari aspek arsitektur dan performa perangkat lunak *mobile*, capaian *rendering* **mySiklus** sebesar **59 FPS** (UI 1–6 ms; Raster 4–11 ms) dengan *Dart Heap* ~20–35 MB dan *RSS* ~220 MB sejalan dengan hasil *profiling* Kartika dan Priyawati [6] pada aplikasi absensi berbasis Flutter dan Supabase yang juga mencapai 59–60 FPS ($\le 16\text{ ms}$), namun dengan konsumsi *RSS* yang lebih rendah dibandingkan rentang 302–337,8 MB pada aplikasi berbasis kamera dan GPS tersebut. Keunggulan ini diperoleh karena komputasi vektor TF-IDF pada 12 artikel korpus fikih telah diprakomputasi di memori dengan jejak alokasi yang sangat kecil, sehingga tidak membebani *UI thread* saat navigasi berlangsung.

Lebih lanjut, temuan perbaikan *bug* pra-*profiling* pada sinkronisasi `SharedPreferences` dan validasi *state* di `mySiklus` memperkuat bukti empiris dari studi pengujian perangkat lunak terkini [10]–[16]. Penelitian Nasir dkk. [13] menunjukkan bahwa lemahnya validasi input dan ketidaksinkronan data dapat menurunkan tingkat keberhasilan fungsi sistem hingga 53,85%, sementara Putri dan Susanto [14], Langit dkk. [15], serta Megawati dkk. [16] menegaskan pentingnya pengujian batas nilai (*Boundary Value Analysis*) dan partisi ekuivalen (*Equivalence Partitioning*) untuk menjaga integritas data—prinsip yang relevan pada batasan fikih 24 jam dan 15 hari di **mySiklus**. Dengan terpenuhinya kelayakan fungsional dan efisiensi performa perangkat keras pada tahap ini, pengembangan selanjutnya dapat diarahkan pada perluasan kamus sinonim istilah fikih (seperti pemetaan *"cairan putih"* ke *"qashshah baidha'"*) untuk mendorong *Top-1 Accuracy* melampaui 88,24%, serta pelaksanaan evaluasi *usability* menggunakan *System Usability Scale* (SUS) terhadap 20–30 responden muslimah sebagaimana standar pengujian penerimaan pengguna pada penelitian [17], [18].

---

## 4. KESIMPULAN

Penelitian ini telah berhasil merancang, membangun, dan mengevaluasi kinerja aplikasi seluler Android **mySiklus** sebagai asisten pencatatan masa suci serta sistem temu kembali informasi panduan fikih darah wanita berdasarkan Mazhab Syafi'i. Melalui penerapan arsitektur *Clean Feature-First* pada *framework* Flutter dengan manajemen *state* Riverpod, mekanisme penyimpanan *offline-first* `SharedPreferences` yang tersinkronisasi ke *backend* Supabase PostgreSQL berfitur *Row Level Security* (RLS), serta perbaikan *bug* kritis *race condition* pada fitur *Reset Cache* dan logika *fallback* tanggal mulai haid, seluruh alur pencatatan siklus dan tampilan kalender *read-only* terbukti berjalan konsisten tanpa kehilangan integritas data. Implementasi mesin pencari NLP lokal di sisi klien yang menggabungkan pra-pemrosesan bahasa Indonesia, pembobotan TF-IDF, dan *Cosine Similarity* terhadap 12 artikel fikih terkurasi juga menunjukkan performa yang sangat responsif dan akurat, dengan rata-rata *latency* 0,183 ms, *Top-1 Accuracy* (*Hit@1*) sebesar 88,24%, *Macro Recall* sebesar 97,06%, *Macro F1-Score* 0,4941 dari batas atas teoritis 0,5000, serta ketepatan *Zero-Match Handling* sebesar 100% pada kueri di luar domain. Selain itu, hasil *profiling* langsung pada perangkat fisik Vivo V2110 dalam mode *profile build* menggunakan Flutter DevTools membuktikan kelancaran *rendering* antarmuka yang stabil pada 59 FPS dengan nol *jank frame* pada sesi navigasi aktif serta efisiensi memori yang sangat baik (*RSS* stabil di kisaran ~215–225 MB dan *Dart Heap* ~20–35 MB) tanpa ditemukan adanya kebocoran memori (*memory leak*).

Meskipun demikian, penelitian ini masih memiliki beberapa keterbatasan yang perlu diperhatikan. Korpus fikih yang diuji baru mencakup 12 artikel inti, mesin pencari belum dilengkapi kamus sinonim istilah fikih sehingga dua kueri bernuansa umum belum menempati peringkat teratas (*Top-1*), serta evaluasi penerimaan pengguna menggunakan *System Usability Scale* (SUS) belum dilaksanakan secara langsung kepada responden. Oleh karena itu, penelitian lanjutan disarankan untuk menambahkan kamus sinonim dan pemetaan istilah fikih wanita beserta ambang batas *threshold* dinamis, memperluas jumlah artikel fikih terkurasi disertai pengukuran ulang *benchmark* performa, serta melaksanakan pengujian *usability* (SUS) dengan melibatkan 20–30 responden muslimah guna memvalidasi kemudahan penggunaan dan kejelasan informasi masa suci di lapangan.

---

## REFERENCES

[1] A. Z. Syarof, E. D. Astuti, and M. F. Asnawi, "Aplikasi Sistem Pakar Penentu Hukum Darah Kewanitaan dengan Menggunakan Metode Forward Chaining," *Journal of Economic, Business and Engineering (JEBE)*, vol. 3, no. 2, pp. 311–320, Apr. 2022.

[2] D. A. Rizki, Supriyono, F. Wibowo, and M. Hamka, "Sistem Pemantau Siklus Haid Sebagai Media Manajemen Kesehatan Reproduksi Menggunakan Metode Forward Chaining dan Certainty Factor," *Bulletin of Computer Science Research*, vol. 6, no. 3, pp. 920–930, Apr. 2026, doi: 10.47065/bulletincsr.v6i3.1064.

[3] F. A. Bachtiar, R. I. Rokhmawati, F. Pradana, and I. Y. Habibie, "Evaluasi Usability Aplikasi Elektronik-Kesehatan Ibu dan Anak (e-KIA)," *Jurnal Teknologi Informasi dan Ilmu Komputer (JTIIK)*, vol. 8, no. 6, pp. 1277–1286, Dec. 2021, doi: 10.25126/jtiik.202184426.

[4] A. Kusumaningtyas and Prihandoko, "Evaluasi Layanan Kesehatan Aplikasi Depok Single Window dengan Metode System Usability Scale dan Heuristic Evaluation," *Jurnal Teknologi Informasi dan Ilmu Komputer (JTIIK)*, vol. 11, no. 1, pp. 167–174, Feb. 2024, doi: 10.25126/jtiik.20241117714.

[5] G. S. Mahendra and I. K. A. Asmarajaya, "Evaluation Using Black Box Testing and System Usability Scale in the Kidung Sekar Madya Application," *Sinkron: Jurnal dan Penelitian Teknik Informatika*, vol. 6, no. 4, pp. 2292–2302, Oct. 2022, doi: 10.33395/sinkron.v7i4.11755.

[6] N. F. Kartika and D. Priyawati, "Pengembangan Sistem Absensi Mobile Berbasis Flutter dengan QR Code dan GPS," *Jurnal Sistem Komputer dan Informatika (JSON)*, vol. 7, no. 4, pp. 1255–1266, Jun. 2026, doi: 10.30865/json.v7i4.9687.

[7] Novita and H. Magdalena, "DTUF-PS: A Design Thinking-Based Usability Framework for Android Harvest Monitoring in Oil Palm Plantations," *Sinkron: Jurnal dan Penelitian Teknik Informatika*, vol. 10, no. 3, pp. 1580–1590, Jul. 2026, doi: 10.33395/sinkron.v10i3.16092.

[8] I. N. G. A. Y. Putra, I. M. Candiasa, and L. J. E. Dewi, "Usability Evaluation of SIDUMAS Badung Using Think Aloud, Heuristic Evaluation and SUS," *Sinkron: Jurnal dan Penelitian Teknik Informatika*, vol. 7, no. 1, pp. 368–379, Jan. 2023, doi: 10.33395/sinkron.v8i1.12034.

[9] Z. Alawi, M. A. Ghofur, N. C. Santi, and H. Audytra, "Usability Evaluation of the PSP Mobile Application Based on User Experience," *Sinkron: Jurnal dan Penelitian Teknik Informatika*, vol. 10, no. 4, pp. 2361–2367, Jul. 2026, doi: 10.33395/sinkron.v10i4.16784.

[10] T. Iffatunadia, R. A. Sukamto, and A. Wahyudin, "Penerapan Automated Black Box Testing pada Sistem Monitoring Pembangunan Sekolah Menggunakan Katalon Studio," *Jurnal Sistem Komputer dan Informatika (JSON)*, vol. 8, no. 1, pp. 251–263, Sep. 2026, doi: 10.30865/json.v8i1.10044.

[11] M. R. Maulana, E. B. Susanto, and P. A. Christianto, "Pengujian Black Box dengan Teknik Equivalence Partitioning pada Aplikasi Monitoring Pemberian Obat Filariasis Berbasis Android," *KLIK: Kajian Ilmiah Informatika dan Komputer*, vol. 4, no. 4, pp. 2179–2187, Feb. 2024, doi: 10.30865/klik.v4i4.1603.

[12] P. Ratwiyanti, A. Ismono, and A. D. Rahmani, "Implementation of Equivalence Partitioning Techniques and ISO/IEC 25010 Functional Suitability Standards for Testing SCM Applications in Small-Scale Automotive Industries," *Edu Komputika Journal*, vol. 11, no. 2, pp. 147–156, Dec. 2024.

[13] M. Nasir, K. M. Halimi, T. A. Putri, M. R. Maryadi, R. A. H. Pradipta, H. N. Matouq, and A. Wicaksono, "Implementasi Equivalence Partitioning Testing pada Fitur Booking dan Jadwal Website Praktik Gigi Mandiri drg. Susilawati," *STRING (Satuan Tulisan Riset dan Inovasi Teknologi)*, vol. 9, no. 3, pp. 371–381, Apr. 2025.

[14] C. E. E. S. Putri and A. Susanto, "Feasibility Analysis of Bengkel Koding Website Using Black Box Testing and Boundary Value Analysis," *Sinkron: Jurnal dan Penelitian Teknik Informatika*, vol. 8, no. 2, pp. 764–776, Apr. 2024, doi: 10.33395/sinkron.v8i2.13589.

[15] M. S. R. Langit, A. Voutama, and A. A. Ridha, "Black Box Testing pada Website Sistem Perpustakaan Menggunakan Metode Equivalence Partitioning dan Analisis Boundary Value," *STRING (Satuan Tulisan Riset dan Inovasi Teknologi)*, vol. 8, no. 3, pp. 355–364, Apr. 2024.

[16] C. D. Megawati, N. D. Miwa, and B. R. P. D. Palevi, "Black Box Testing of the 'Hybrid Engine' Application Using Boundary Value Analysis Technique," *Sinkron: Jurnal dan Penelitian Teknik Informatika*, vol. 7, no. 2, pp. 923–938, Apr. 2023, doi: 10.33395/sinkron.v8i2.12278.

[17] N. P. Saputra and N. R. D. P. Astuti, "Penerapan Metode Extreme Programming dalam Aplikasi E-Rapor Kurikulum 2013 Berbasis Web," *KLIK: Kajian Ilmiah Informatika dan Komputer*, vol. 4, no. 1, pp. 574–582, Aug. 2023, doi: 10.30865/klik.v4i1.1161.

[18] R. A. Malik and M. R. Frimadani, "UI/UX Analysis and Design Development of Less-ON Digital Startup Prototype by Using Lean UX," *Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)*, vol. 6, no. 6, pp. 958–965, Dec. 2022, doi: 10.29207/resti.v6i6.4454.

---

### Daftar Periksa (*Checklist* TODO Sebelum Finalisasi Naskah ke Word)
1. `[TODO: Sitasi TF-IDF]` — Tambahkan referensi primer (jurnal/prosiding ≤5 tahun) dan/atau buku rujukan mengenai pembobotan **TF-IDF**, ***Cosine Similarity***, dan metrik evaluasi *Information Retrieval* (*Precision, Recall, F1-Score, Hit@1*) untuk menggantikan penanda `[TODO: Sitasi TF-IDF]` pada Bab 1 dan Bab 2.
2. `[TODO: 2 Buku Sekunder <=10 Tahun]` — Tambahkan minimal **2 buku literatur sekunder** (terbit dalam 10 tahun terakhir, misal buku *Information Retrieval*, Rekayasa Perangkat Lunak, atau Kitab/Buku Fikih Darah Wanita) agar memenuhi syarat komposisi *Template JSON 2023* (`80% literatur primer ≤5 tahun` dan `20% literatur sekunder minimal 2 buku ≤10 tahun`), serta pastikan seluruhnya dikutip di dalam teks artikel.
3. `[TODO: Gambar & Metadata Penulis]` — Lengkapi nama penulis, afiliasi, email korespondensi, serta masukkan 6 gambar resolusi tinggi (Gambar 1–2 dari diagram alir/arsitektur, Gambar 3 dari 2 foto kalender, Gambar 4 grafik *latency*, dan Gambar 5–6 dari *screenshot* Flutter DevTools) ke dalam berkas Microsoft Word sesuai format *Template JSON 2023*.
