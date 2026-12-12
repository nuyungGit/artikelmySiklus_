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

---

### Catatan Daftar Referensi Sementara (Terkutip di Bab 1 & Bab 2)
* `[1]` A. Z. Syarof, E. D. Astuti, and M. F. Asnawi, "Aplikasi Sistem Pakar Penentu Hukum Darah Kewanitaan dengan Menggunakan Metode Forward Chaining," *J. Econ. Bus. Eng. (JEBE)*, vol. 3, no. 2, pp. 311–320, Apr. 2022.
* `[2]` D. A. Rizki, Supriyono, F. Wibowo, and M. Hamka, "Sistem Pemantau Siklus Haid Sebagai Media Manajemen Kesehatan Reproduksi Menggunakan Metode Forward Chaining dan Certainty Factor," *Bull. Comput. Sci. Res.*, vol. 6, no. 3, pp. 920–930, Apr. 2026.
* `[3]` F. A. Bachtiar, R. I. Rokhmawati, F. Pradana, and I. Y. Habibie, "Evaluasi Usability Aplikasi Elektronik-Kesehatan Ibu dan Anak (e-KIA)," *J. Teknol. Inf. dan Ilmu Komput. (JTIIK)*, vol. 8, no. 6, pp. 1277–1286, Dec. 2021.
* `[4]` A. Kusumaningtyas and Prihandoko, "Evaluasi Layanan Kesehatan Aplikasi Depok Single Window dengan Metode System Usability Scale dan Heuristic Evaluation," *J. Teknol. Inf. dan Ilmu Komput. (JTIIK)*, vol. 11, no. 1, pp. 167–174, Feb. 2024.
* `[5]` G. S. Mahendra and I. K. A. Asmarajaya, "Evaluation Using Black Box Testing and System Usability Scale in the Kidung Sekar Madya Application," *Sinkron: J. dan Penelit. Tek. Inform.*, vol. 6, no. 4, pp. 2292–2302, Oct. 2022.
* `[6]` N. F. Kartika and D. Priyawati, "Pengembangan Sistem Absensi Mobile Berbasis Flutter dengan QR Code dan GPS," *J. Sist. Komput. dan Inform. (JSON)*, vol. 7, no. 4, pp. 1255–1266, Jun. 2026.
* `[7]` Novita and H. Magdalena, "DTUF-PS: A Design Thinking-Based Usability Framework for Android Harvest Monitoring in Oil Palm Plantations," *Sinkron: J. dan Penelit. Tek. Inform.*, vol. 10, no. 3, pp. 1580–1590, Jul. 2026.
* `[8]` I. N. G. A. Y. Putra, I. M. Candiasa, and L. J. E. Dewi, "Usability Evaluation of SIDUMAS Badung Using Think Aloud, Heuristic Evaluation and SUS," *Sinkron: J. dan Penelit. Tek. Inform.*, vol. 7, no. 1, pp. 368–379, Jan. 2023.
* `[9]` Z. Alawi, M. A. Ghofur, N. C. Santi, and H. Audytra, "Usability Evaluation of the PSP Mobile Application Based on User Experience," *Sinkron: J. dan Penelit. Tek. Inform.*, vol. 10, no. 4, pp. 2361–2367, Jul. 2026.
* `[10]` T. Iffatunadia, R. A. Sukamto, and A. Wahyudin, "Penerapan Automated Black Box Testing pada Sistem Monitoring Pembangunan Sekolah Menggunakan Katalon Studio," *J. Sist. Komput. dan Inform. (JSON)*, vol. 8, no. 1, pp. 251–263, Sep. 2026.
* `[11]` M. R. Maulana, E. B. Susanto, and P. A. Christianto, "Pengujian Black Box dengan Teknik Equivalence Partitioning pada Aplikasi Monitoring Pemberian Obat Filariasis Berbasis Android," *KLIK: Kajian Ilmiah Informatika dan Komputer*, vol. 4, no. 4, pp. 2179–2187, Feb. 2024.
* `[12]` P. Ratwiyanti, A. Ismono, and A. D. Rahmani, "Implementation of Equivalence Partitioning Techniques and ISO/IEC 25010 Functional Suitability Standards for Testing SCM Applications in Small-Scale Automotive Industries," *Edu Komputika J.*, vol. 11, no. 2, pp. 147–156, Dec. 2024.
* `[TODO: Sitasi TF-IDF]` — Referensi algoritma TF-IDF, *Cosine Similarity*, dan metrik evaluasi *Information Retrieval* (akan ditambahkan pada tahap finalisasi daftar pustaka).
