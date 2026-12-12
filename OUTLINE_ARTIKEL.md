# Outline Artikel Jurnal: mySiklus (Target: Jurnal Sistem Komputer dan Informatika / JSON — SINTA 3)

Dokumen ini disusun sebagai **Tahap 1 (Outline & Pemetaan Sitasi)** berdasarkan aturan pada [Template JSON 2023 Indonesia.docx](file:///c:/Users/user/Documents/semester%207/artikel_mySiklus/Template%20JSON%202023%20Indonesia.docx), fakta teknis kode pada folder `mySiklus/` (read-only), data pengujian pada [Laporan_Uji_Performa_mySiklus.docx](file:///c:/Users/user/Documents/semester%207/artikel_mySiklus/Laporan_Uji_Performa_mySiklus.docx), serta 18 PDF referensi di folder `artikel_mySiklus/`.

---

## 1. Usulan Judul Artikel (Maksimum 14 Kata, Title Case)

### Opsi 1 (Fokus pada Mesin Pencari NLP & Pelacakan Masa Suci)
* **Bahasa Indonesia (13 kata):**
  **Implementasi TF-IDF dan Cosine Similarity untuk Temu Kembali Panduan Fiqh pada Aplikasi mySiklus**
* **Bahasa Inggris (13 kata):**
  **Implementation of TF-IDF and Cosine Similarity for Fiqh Guidance Retrieval in mySiklus Application**

### Opsi 2 (Fokus pada Arsitektur Offline-First, Pencatatan Siklus, & Performa Mobile)
* **Bahasa Indonesia (14 kata):**
  **Rancang Bangun Aplikasi Pencatatan Masa Suci Berbasis Flutter dengan Temu Kembali Fiqh TF-IDF**
* **Bahasa Inggris (13 kata):**
  **Design and Performance Evaluation of Flutter-Based Purity Tracker Using TF-IDF Fiqh Information Retrieval**

---

## 2. Kerangka Struktur Artikel (Mengikuti Template JSON 2023 Indonesia)

* **Format Dokumen:** 1 kolom, kertas A4, margin Atas 3 cm, Kiri 3 cm, Bawah 1,5 cm, Kanan 2 cm, Times New Roman 10 pt, spasi tunggal, **maksimal 13 halaman**.
* **Format Kutipan:** IEEE (`[1]`, `[2]`, ...) menggunakan Mendeley/EndNote.
* **Aturan Bahasa:** Istilah asing ditulis miring (*italic*).

| Bagian Artikel | Sub-Bagian yang Direncanakan | Target Panjang | Catatan Aturan Template |
| :--- | :--- | :--- | :--- |
| **Judul, Penulis, & Metadata** | Judul, Nama Penulis, Afiliasi, Email Korespondensi (`*`), Tanggal Submitted/Accepted/Published | — | Judul TNR 15 Bold Center (maks. 14 kata); metadata sesuai template. |
| **Abstrak & Kata Kunci** | `Abstrak–` (Indonesia) + 5 Kata Kunci (`;`)<br>`Abstract–` (Inggris) + 5 Keywords (`;`) | **90 – 230 kata** (masing-masing) | Memuat masalah utama, solusi, tujuan, metode, dan hasil angka/persentase (`0,183 ms`, `88,24%`, `97,06%`, `59 FPS`, `~220 MB`). |
| **1. PENDAHULUAN** | Latar Belakang Masalah → Solusi yang Ditawarkan → Tinjauan Penelitian Terkait (min. 5 studi 5 tahun terakhir) → *Gap Analysis* → Tujuan & Harapan Penelitian | **Min. 700 kata** (target ~850–1.000 kata) | Wajib ada minimal 5 penelitian terkait 5 tahun terakhir untuk memunculkan *Research Gap*. |
| **2. METODOLOGI PENELITIAN** | **2.1 Tahapan Penelitian** (wajib ada, dilengkapi diagram alir)<br>**2.2 Arsitektur Sistem & Skema Basis Data** (Clean Feature-First, Flutter-Riverpod, Supabase RLS, *Offline-First* `SharedPreferences`)<br>**2.3 Mesin Temu Kembali Informasi NLP** (`TextPreprocessor`, pembobotan TF-IDF, dan *Cosine Similarity* beserta rumus bernomor `(1)`, `(2)`, `(3)`)<br>**2.4 Skenario Pengujian Performa & Fungsional** (20 kueri NLP, unit/widget test, serta *profiling* Flutter DevTools pada perangkat fisik Android) | **Min. 500 kata** (target ~900–1.200 kata) | Sub-judul 2.1 *Tahapan Penelitian* wajib ada; rumus menggunakan Equation Editor bernomor urut `(1)`, `(2)`. |
| **3. HASIL DAN PEMBAHASAN** | **3.1 Implementasi Antarmuka & Sinkronisasi Siklus** (Beranda, Kalender *Read-Only*, Panduan Fiqh, & perbaikan bug sinkronisasi/*race condition*)<br>**3.2 Hasil Pengujian Kecepatan & Akurasi Mesin NLP** (analisis 20 kueri: 17 relevan + 3 *zero-match*, Macro/Micro P-R-F1, Hit@1)<br>**3.3 Hasil Pengujian Performa UI & Memori (Flutter DevTools)** (Frame rate 59 FPS, UI/Raster time, RSS ~220 MB, Dart Heap ~20–35 MB)<br>**3.4 Pembahasan & Perbandingan Penelitian Terdahulu** (perbandingan pendekatan IR vs sistem pakar biner/statis) | **Min. 1.800 kata** (target ~2.000–2.400 kata) | List menggunakan huruf kecil (`a, b, c`) menjorok 5 mm; tabel tanpa garis vertikal; gambar resolusi tinggi. |
| **4. KESIMPULAN** | Ringkasan jawaban tujuan penelitian, capaian metrik utama, keterbatasan penelitian (korpus 12 artikel, belum ada kamus sinonim & uji SUS), serta saran pengembangan lanjutan. | **Min. 200 kata** (target ~250–320 kata) | **Wajib berbentuk paragraf** (bukan poin-poin). |
| **REFERENCES** | Minimal **18 referensi** format IEEE (80% literatur primer ≤5 tahun; 20% literatur sekunder seperti buku/website terpercaya ≤10 tahun). | **Min. 18 referensi** | Semua yang tertulis di Daftar Pustaka **wajib dikutip** di dalam naskah. |

---

## 3. Pemetaan Sitasi dari 18 PDF Referensi

Berikut adalah pemetaan lengkap 18 PDF yang tersedia di `artikel_mySiklus/` berdasarkan isi asli masing-masing dokumen:

### A. Latar Belakang & Urgensi (Konteks Kesehatan Reproduksi, Fiqh Wanita, & Aplikasi Mobile)
1. **Syarof, Astuti, & Asnawi (2022)** — *"Aplikasi Sistem Pakar Penentu Hukum Darah Kewanitaan dengan Menggunakan Metode Forward Chaining"* (JEBE, Vol. 3, No. 2, pp. 311–320).
   * **Poin yang dikutip:** Kompleksitas penentuan hukum darah kewanitaan (haid, nifas, istihadhah) dalam Islam karena berpengaruh langsung pada keabsahan ibadah harian (salat dan puasa), serta minimnya pemahaman muslimah awam terhadap batasan dan kaidah fiqh darah wanita.
2. **Rizki, Supriyono, Wibowo, & Hamka (2026)** — *"Sistem Pemantau Siklus Haid Sebagai Media Manajemen Kesehatan Reproduksi Menggunakan Metode Forward Chaining dan Certainty Factor"* (Bulletin of Computer Science Research, Vol. 6, No. 3, pp. 920–930).
   * **Poin yang dikutip:** Keterbatasan aplikasi pelacak haid konvensional yang hanya mencatat tanggal tanpa memberikan wawasan edukatif/analisis yang memadai, serta pentingnya pencatatan siklus yang terstruktur pada perangkat digital.
3. **Bachtiar, Rokhmawati, Pradana, & Habibie (2021)** — *"Evaluasi Usability Aplikasi Elektronik-Kesehatan Ibu dan Anak (e-KIA)"* (JTIIK, Vol. 8, No. 6, pp. 1277–1286).
   * **Poin yang dikutip:** Urgensi digitalisasi pencatatan kesehatan ibu/wanita berbasis Android untuk menggantikan pencatatan manual yang rawan hilang dan terbatasnya akses informasi kesehatan secara *real-time*.
4. **Kusumaningtyas & Prihandoko (2024)** — *"Evaluasi Layanan Kesehatan Aplikasi Depok Single Window dengan Metode System Usability Scale dan Heuristic Evaluation"* (JTIIK, Vol. 11, No. 1, pp. 167–174).
   * **Poin yang dikutip:** Pentingnya aspek *usability* dan kecepatan *loading time* (< 1 detik) pada aplikasi layanan kesehatan mobile agar pengguna tidak meninggalkan aplikasi.

### B. Tinjauan Pustaka / *State of the Art* & *Research Gap* (Pendekatan IR vs Sistem Pakar Biner/Aturan Statis)
1. **Syarof et al. (2022)** *(JEBE, Vol. 3, No. 2)*:
   * **Posisi SOTA:** Menggunakan metode *Forward Chaining* berbasis *decision tree* (53 gejala, 19 aturan) pada platform web untuk menghasilkan keputusan hukum darah biner/kaku (*Haid*, *Nifas*, *Istihadhah*).
   * **Gap:** Pendekatan tanya-jawab biner bersifat kaku untuk kasus keluhan naratif yang beragam dan belum terintegrasi dengan kalender pencatatan siklus harian secara *mobile offline-first*.
2. **Rizki et al. (2026)** *(Bulletin of Computer Science Research, Vol. 6, No. 3)*:
   * **Posisi SOTA:** Menggabungkan *Forward Chaining* dan *Certainty Factor* pada aplikasi pelacak haid berbasis web (PHP/MySQL) dengan fokus diagnosis gangguan medis menstruasi (Amenore, Oligomenorea, Hipermenorea, dll.).
   * **Gap:** Berfokus pada skrining gangguan medis klinis dengan aturan statis dan bergantung pada server web, belum menyediakan temu kembali literatur hukum fiqh ibadah (Mazhab Syafi'i) berbasis bahasa alami (*Information Retrieval*).
3. **Kartika & Priyawati (2026)** — *"Pengembangan Sistem Absensi Mobile Berbasis Flutter dengan QR Code dan GPS"* (Jurnal Sistem Komputer dan Informatika [JSON], Vol. 7, No. 4, pp. 1255–1266).
   * **Posisi SOTA:** Mengembangkan aplikasi Android lintas platform menggunakan Flutter dan *backend* Supabase (PostgreSQL), serta melakukan evaluasi performa menggunakan Flutter DevTools (59–60 FPS) dan Android Profiler.
   * **Gap:** Berfokus pada sistem presensi *online* berbasis QR/GPS yang bergantung pada koneksi internet, belum menerapkan arsitektur *offline-first* lokal maupun mesin pencarian NLP (*TF-IDF & Cosine Similarity*) di sisi klien.
4. **Mahendra & Asmarajaya (2022)** — *"Evaluation Using Black Box Testing and System Usability Scale in the Kidung Sekar Madya Application"* (Sinkron, Vol. 6, No. 4, pp. 2292–2302).
   * **Posisi SOTA:** Digitalisasi literatur keagamaan/budaya ke dalam aplikasi Android berbasis Kotlin/Firebase dengan pengujian *Black Box* dan SUS.
   * **Gap:** Hanya menampilkan daftar konten statis tanpa algoritma temu kembali informasi berbasis kemiripan teks untuk kueri bahasa sehari-hari.
5. **Novita & Magdalena (2026)** — *"DTUF-PS: A Design Thinking-Based Usability Framework for Android Harvest Monitoring in Oil Palm Plantations"* (Sinkron, Vol. 10, No. 3, pp. 1580–1590).
   * **Posisi SOTA:** Menekankan pentingnya penyimpanan lokal (*offline storage*) pada aplikasi Android saat koneksi internet tidak stabil serta pengujian skenario *edge-case*.
   * **Gap:** Diterapkan pada domain perkebunan, belum pada domain kesehatan reproduksi/fiqh wanita dengan mekanisme sinkronisasi hibrida lokal-cloud.
6. **Putra, Candiasa, & Dewi (2023)** — *"Usability Evaluation of SIDUMAS Badung Using Think Aloud, Heuristic Evaluation and SUS"* (Sinkron, Vol. 7, No. 1, pp. 368–379) & **Alawi, Ghofur, Santi, & Audytra (2026)** — *"Usability Evaluation of the PSP Mobile Application Based on User Experience"* (Sinkron, Vol. 10, No. 4, pp. 2361–2367).
   * **Posisi SOTA:** Menunjukkan bahwa tata letak navigasi, kejelasan informasi, dan konsistensi antarmuka sangat menentukan keberhasilan adopsi aplikasi mobile oleh pengguna awam.

> **Kesimpulan *Research Gap*:** Belum ada aplikasi mobile Android berbasis Flutter dengan arsitektur *offline-first* yang mengintegrasikan pencatatan siklus haid & masa suci secara *real-time* (sinkronisasi lokal `SharedPreferences` + *cloud* Supabase RLS) dengan mesin temu kembali informasi (*Information Retrieval*) berbasis **TF-IDF dan *Cosine Similarity*** untuk panduan fiqh darah wanita (Mazhab Syafi'i) yang telah teruji baik dari sisi akurasi NLP maupun performa *rendering* (FPS) dan memori pada perangkat fisik.

### C. Metodologi & Pembahasan (Arsitektur Flutter/Supabase, Pengujian Fungsional/Unit, & Profiling Performa)
1. **Kartika & Priyawati (2026)** *(JSON, Vol. 7, No. 4)*:
   * Referensi utama untuk penggunaan **Flutter SDK & Dart**, **Supabase (PostgreSQL)** sebagai *Backend-as-a-Service* (BaaS), serta metodologi *profiling* performa menggunakan **Flutter DevTools** (standar *frame rate* 60 FPS / ≤ 16 ms per frame) dan analisis penggunaan memori/resource.
2. **Iffatunadia, Sukamto, & Wahyudin (2026)** — *"Penerapan Automated Black Box Testing pada Sistem Monitoring Pembangunan Sekolah Menggunakan Katalon Studio"* (JSON, Vol. 8, No. 1, pp. 251–263).
   * Referensi untuk pentingnya pengujian otomatis (*automated testing*), klasifikasi *bug* berdasarkan tingkat keparahan (*severity*), dan temuan masalah sinkronisasi data antar-modul serta validasi input (relevan dengan pembahasan perbaikan *bug* sinkronisasi `CalendarScreen` & `HomeScreen` pada `mySiklus`).
3. **Maulana, Susanto, & Christianto (2024)** — *"Pengujian Black Box dengan Teknik Equivalence Partitioning pada Aplikasi Monitoring Pemberian Obat Filariasis Berbasis Android"* (KLIK, Vol. 4, No. 4, pp. 2179–2187).
   * Referensi untuk pengujian fungsional aplikasi kesehatan berbasis Android dan kejelasan pesan *feedback* kepada pengguna.
4. **Ratwiyanti, Ismono, & Rahmani (2024)** — *"Implementation of Equivalence Partitioning Techniques and ISO/IEC 25010 Functional Suitability Standards for Testing SCM Applications in Small-Scale Automotive Industries"* (Edu Komputika, Vol. 11, No. 2, pp. 147–156).
   * Referensi untuk aspek kualitas perangkat lunak (*Functional Suitability*: *Appropriateness, Completeness, Correctness*).
5. **Nasir et al. (2025)** *(STRING, Vol. 9, No. 3)*, **Putri & Susanto (2024)** *(Sinkron, Vol. 8, No. 2)*, **Langit, Voutama, & Ridha (2024)** *(STRING, Vol. 8, No. 3)*, **Megawati, Miwa, & Palevi (2023)** *(Sinkron, Vol. 7, No. 2)*, **Saputra & Astuti (2023)** *(KLIK, Vol. 4, No. 1)*, **Malik & Frimadani (2022)** *(Jurnal RESTI, Vol. 6, No. 6)*.
   * Referensi pendukung untuk metodologi pengujian fungsional/*edge-case*, perhitungan rasio keberhasilan uji, serta kerangka evaluasi *usability* (SUS) sebagai arah pengembangan lanjutan (Sprint 4).

> **Catatan Kebutuhan Referensi Tambahan (untuk dicek sebelum penulisan):**
> 1. Dari 18 PDF yang ada, belum terdapat makalah/buku khusus tentang **algoritma TF-IDF & *Cosine Similarity*** (misalnya Manning, Raghavan, & Schütze — *Introduction to Information Retrieval*, atau jurnal TF-IDF bahasa Indonesia 5 tahun terakhir) serta **minimal 2 buku sekunder** sesuai syarat template JSON (`80% primer, 20% sekunder minimal 2 buku`).
> 2. Pada tahap penulisan nanti, referensi TF-IDF/*Cosine Similarity* dan 2 buku tersebut dapat ditambahkan (dengan sumber yang valid dan terverifikasi) atau dikonfirmasi bersama Anda.

---

## 4. Rencana Tabel & Gambar (Bab Hasil dan Pembahasan)

Seluruh data tabel dan gambar bersumber langsung dari kode `mySiklus/`, [Laporan_Uji_Performa_mySiklus.docx](file:///c:/Users/user/Documents/semester%207/artikel_mySiklus/Laporan_Uji_Performa_mySiklus.docx), dan 4 file gambar di `artikel_mySiklus/`.

### Rencana Tabel
| Nomor Tabel | Judul Tabel | Sumber Data & Konten Utama |
| :--- | :--- | :--- |
| **Tabel 1** | Spesifikasi Lingkungan Pengujian Perangkat Keras dan Lunak | Vivo V2110 (Android 13, API 33, arm64), Windows 11, Flutter 3.29.3 / Dart 3.7.2, Impeller, Flutter DevTools 2.42.3, Supabase + `SharedPreferences`, 12 artikel `default_fiqh_corpus.dart`. |
| **Tabel 2** | Ringkasan Metrik Performa dan Akurasi Mesin NLP (20 Kueri) | Avg Latency: **0,183 ms** (Min 0,042 ms, Max 2,420 ms); Top-1 Accuracy (Hit@1): **88,24% (15/17)**; Macro Recall: **97,06% (0,9706)**; Micro Recall: **94,44% (0,9444)**; Zero-Match Handling: **100% (3/3)**; Macro Precision: **0,3333**; Macro F1: **0,4941** (ceiling Top-3: 0,50). |
| **Tabel 3** | Rincian Hasil Pengujian 20 Kueri Uji NLP (`topK = 3`, `threshold = 0,01`) | Data lengkap 17 kueri relevan + 3 kueri luar domain (kueri #1–#20, latency ms, Top-3 *retrieved*, *ground truth*, P, R, F1, status *MATCH* / *ZERO-MATCH OK*), termasuk analisis kueri #2 dan #4 yang berada di peringkat 3 dan 2. |
| **Tabel 4** | Perbandingan Perbaikan *Bug* Kritis Sinkronisasi Kalender & Cache (*Before/After*) | (1) *Race condition* Reset Cache (`calendar_screen.dart`: penambahan `await prefs.clear()` & pengosongan *state* memori); (2) *Fallback* `startHaid` (`home_screen.dart`: mencegah penarikan `riwayatHaid.first` lama saat `ongoingHaidStart == null`); didukung hasil lulus `test/riwayat_haid_storage_test.dart`. |
| **Tabel 5** | Hasil Profiling Performa Rendering UI (Flutter DevTools — *Performance*) | Sesi 1 (Frame 1791–1827): **59 FPS**, UI 1–6 ms, Raster 8–15 ms, 1 jank ringan (~19 ms); Sesi 2 (Frame 1983–2018): **59 FPS**, UI 1–6 ms, Raster 4–11 ms, **0 jank**. |
| **Tabel 6** | Hasil Profiling Efisiensi Memori (Flutter DevTools — *Memory*) | RSS stabil **~215–225 MB** (rata-rata ~220 MB), Dart Heap **~20–35 MB**, GC periodik terkendali, **0 *memory leak***, inisialisasi Supabase sukses tanpa *exception*. |

### Rencana Gambar
| Nomor Gambar | Deskripsi Gambar | Sumber File / Penempatan |
| :--- | :--- | :--- |
| **Gambar 1** | Diagram Alir Tahapan Penelitian | Di Bab 2 (Metodologi Penelitian — Sub-bab 2.1 Tahapan Penelitian). |
| **Gambar 2** | Arsitektur Sistem *Clean Feature-First* dan Alur *Information Retrieval* TF-IDF `mySiklus` | Di Bab 2 (Metodologi Penelitian — Sub-bab 2.2/2.3), merepresentasikan `TextPreprocessor`, `TfidfEngine`, `CycleNotifier`, `SharedPreferences`, dan Supabase RLS. |
| **Gambar 3** | Perbandingan Antarmuka Kalender Siklus & Masa Suci (*Before vs After* Perbaikan Sinkronisasi & Reset Cache) | Menggunakan [WhatsApp Image 2026-12-12 at 10.58.45 (1).jpeg](file:///c:/Users/user/Documents/semester%207/artikel_mySiklus/WhatsApp%20Image%202026-12-12%20at%2010.58.45%20(1).jpeg) (tampilan kalender dengan rentang haid tercatat) dan [WhatsApp Image 2026-12-12 at 10.58.45.jpeg](file:///c:/Users/user/Documents/semester%207/artikel_mySiklus/WhatsApp%20Image%202026-12-12%20at%2010.58.45.jpeg) (tampilan kalender *read-only* pasca-sinkronisasi). |
| **Gambar 4** | Grafik Perbandingan Latency (ms) 20 Kueri Uji NLP | Visualisasi data Tabel 3 (menyoroti *cold start* 2,420 ms pada kueri #1 dan kestabilan sub-milidetik 0,042–0,140 ms pada kueri #2–#20). |
| **Gambar 5** | Hasil Profiling Flutter DevTools *Performance* (Sesi 2 — 59 FPS, 0 Jank) | Menggunakan [Screenshot 2026-12-12 104608.png](file:///c:/Users/user/Documents/semester%207/artikel_mySiklus/Screenshot%202026-12-12%20104608.png). |
| **Gambar 6** | Hasil Profiling Flutter DevTools *Memory* (Stabilitas RSS ~220 MB & Dart Heap ~20–35 MB) | Menggunakan [Screenshot 2026-12-12 104816.png](file:///c:/Users/user/Documents/semester%207/artikel_mySiklus/Screenshot%202026-12-12%20104816.png). |
