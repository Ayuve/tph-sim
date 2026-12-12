# RS Antre Sehat: Simulasi Antrean dan Penanganan Pasien (Queue & Multi Linked List)

Proyek Tugas Besar Mata Kuliah **Struktur Data** — Program Studi S-1 Sains Data, Fakultas Informatika, Universitas Telkom (2026).

**RS Antre Sehat** adalah aplikasi simulasi layanan antrean reception dan penanganan pasien di ruang poliklinik rumah sakit. Sistem ini menggabungkan dua struktur data dinamis utama:
1. **Patient Queue** menggunakan **Linked List Queue** dengan sisip prioritas (pasien darurat didahulukan, urutan FIFO antar tingkat urgensi tetap terjaga) serta batas kapasitas maksimal antrean (`15`).
2. **Room Treatment** menggunakan **Multi Linked List (1-to-Many)** di mana setiap ruang poli (`ElmRoom`) berperan sebagai *parent* dan daftar pasien yang sedang ditangani (`ElmPasien`) berperan sebagai *child*.

Dilengkapi dengan **implementasi C++ (Desktop GUI & Console)** serta **Web Interactive Visualizer** (`web/index.html`) yang memiliki alur logika setara:
1. **Desktop GUI (Win32 Native C++)** — Jendela aplikasi visual dengan kartu antrean pasien, denah *Treatment Rooms*, interaksi klik kartu, dan panel kontrol (`tph_sim_gui.exe`).
2. **Terminal Dashboard UI (Console)** — Tampilan menu & dashboard berbasis teks (`tph_sim.exe`).
3. **Web Interactive Visualizer (`web/index.html`)** — Simulasi visual interaktif di browser dengan *bubble chat* resepsionis, modal pop-up pengisian data, animasi 2D, efek suara, dan *Mode Struktur Data*.

> 🌐 **Live Web Visualizer:** [https://tph-sim-telkom.vercel.app](https://tph-sim-telkom.vercel.app)

---

## Anggota Kelompok 1
* **Eky Ayu Veriska**
* **Dina Fithratul Khilma**
* **Carrissa Asti Widya Artanti**

---

## Use Case Aplikasi

Pada layanan rawat jalan rumah sakit, bagian resepsionis dan ruang poliklinik menghadapi beberapa skenario operasional nyata: pasien darurat harus segera ditangani tanpa mengacaukan antrean reguler, setiap pasien harus masuk ke poliklinik sesuai keluhannya, kapasitas ruangan terbatas, dan pasien terkadang perlu dipindahkan ke ruangan lain.

| Use Case | Skenario Operasional | Aksi Pengguna | Operasi Struktur Data |
| :--- | :--- | :--- | :--- |
| **UC1 — Pendaftaran & Triase Darurat** | Pasien baru mendaftar di meja resepsionis dengan tingkat urgensi **Biasa (1)** atau **Darurat (2)**. | Klik *bubble chat* **`+ Daftar Pasien`** di atas resepsionis, isi ID, nama, penyakit, dan urgensi. | `enqueue` (ekor antrean) untuk pasien biasa; `sisipPrioritas` (di belakang darurat terakhir) untuk pasien darurat. |
| **UC2 — Pemanggilan ke Poli Cocok** | Petugas memanggil pasien terdepan (`HEAD`) ke ruang poli yang sesuai dengan jenis penyakitnya. | Klik **`Auto-Assign HEAD`** atau klik **`Panggil`** langsung pada kartu pintu ruang poli. | `cariRoomSesuai` → `dequeue` pada `Queue` → `insertPasien` sebagai *child* pada `ElmRoom` (*Multi Linked List*). |
| **UC3 — Penyelesaian Treatment** | Pasien selesai diperiksa dokter dan keluar dari ruang poli agar slot kapasitas kembali tersedia. | Klik **`Selesai`** pada pasien di dalam ruang poli (atau via modal **`Aksi Pasien / Room`**). | `deletePasien` menghapus node `ElmPasien` dari *child list* `ElmRoom` dan memperbarui `totalSelesai`. |
| **UC4 — Pindah Ruang Poli** | Pasien perlu dipindahkan ke ruang poli lain yang memiliki spesialisasi sama dan masih tersedia slot. | Pilih pasien / buka **`Aksi Pasien / Room`**, isi **Tujuan Pindah**, lalu klik **`Pindah`**. | `pindahPasien` melepas pointer `adrPasien` dari room asal dan menyambungkannya ke room tujuan. |
| **UC5 — Pembatalan Antrean** | Pasien mengundurkan diri sebelum sempat dipanggil ke ruang perawatan. | Pilih pasien di antrean / buka **`Aksi Pasien / Room`**, lalu klik **`Batal Antrean`**. | `hapusPasienAntrean` menyambung ulang pointer `prev -> next` dan memperbarui `head`/`tail`. |
| **UC6 — Manajemen Ruang Poli** | Admin menambah ruang poli baru, mengubah kapasitas ruang, atau menghapus ruang kosong. | Buka modal **`Kelola Room`** pada toolbar bawah. | `tambahRoom`, `ubahKapasitas`, dan `hapusRoom` pada daftar *parent* `ListRoom`. |
| **UC7 — Pencarian & Analitik Layanan** | Petugas mencari lokasi pasien (di antrean atau di dalam poli) dan memantau utilisasi rumah sakit. | Buka modal **`Cari & Stats`** atau aktifkan **`Mode Struktur Data`** dari menu pengaturan (`⚙`). | Traversal `cariPasienAntrean`, `cariPasienRoom`, serta kalkulasi beban antrean & persentase utilisasi room. |

---

## Rekonstruksi Sistem ke Struktur Data

Alur layanan rumah sakit direkonstruksi ke dalam model pointer dan node yang didefinisikan pada [`core/types.h`](core/types.h):

```text
[Pasien Baru]
      │
      ▼
  daftarkanPasien() ──► Urgensi 2 (Darurat) ──► sisipPrioritas(Q, P)
      │                 Urgensi 1 (Biasa)   ──► enqueue(Q, P)
      ▼
┌────────────────────────────────────────────────────────────────────┐
│  1. RECEPTION QUEUE (Linked List + Sisip Prioritas, max 15)        │
│     Q.head ──► [103 Andi | DARURAT] ──► [101 Budi] ──► [102 Sari]  │
│                                                          ▲         │
│                                                        Q.tail      │
└───────────────────────────────┬────────────────────────────────────┘
                                │ dequeue(Q) + cek kecocokan penyakit & kapasitas
                                ▼
┌────────────────────────────────────────────────────────────────────┐
│  2. TREATMENT ROOMS (Multi Linked List: Parent -> Child)           │
│                                                                    │
│  L.first ──► [Room 1: Poli Jantung] ──nextRoom──► [Room 2: ...]    │
│                   │                                    │           │
│              firstPasien                          firstPasien      │
│                   ▼                                    ▼           │
│             [103 Andi] ──► nullptr               [101 Budi] ──► …  │
└────────────────────────────────────────────────────────────────────┘
```

### Detail Pemetaan Struktur Data
1. **Linked List Queue dengan Sisip Prioritas (`core/queue.h`, `core/queue.cpp`)**
   - Setiap pasien dibungkus dalam node `ElmPasien` (`info` bertipe `Pasien` dan pointer `next`).
   - `Queue` menyimpan `head`, `tail`, `jumlahAntrean`, dan `maxKapasitas` (`15`).
   - Pasien **Darurat (`urgensi = 2`)** selalu berada di bagian depan antrean mendahului pasien **Biasa (`urgensi = 1`)**, namun tetap menjaga urutan *First-In First-Out* (FIFO) sesama pasien darurat.
2. **Multi Linked List 1-to-Many (`core/mll.h`, `core/mll.cpp`)**
   - *Parent list* (`ListRoom`) menautkan node `ElmRoom` via `nextRoom`.
   - Masing-masing `ElmRoom` menyimpan metadata poliklinik (`idRoom`, `namaRoom`, `jenisPenyakit`, `kapasitas`, `jumlahPasien`) dan pointer `firstPasien` ke *child list* `ElmPasien`.
   - Operasi `pindahPasien` memindahkan node pasien langsung dengan manipulasi pointer antar `ElmRoom`, tanpa realokasi objek pasien.
3. **Paritas C++ & Web Visual (`core/hospital.cpp` ↔ `web/index.html`)**
   - Data awal (*seed data*) yang dimuat otomatis di kedua versi identik:

| ID Room | Nama Poliklinik | Spesialis Penyakit | Kapasitas |
| :---: | :--- | :--- | :---: |
| **1** | Poli Jantung | Jantung | 1 |
| **2** | Poli Umum | Umum | 2 |
| **3** | Poli Saraf | Migrain | 1 |
| **4** | Poli THT | Alergi | 2 |
| **5** | Poli Jiwa | Stres | 2 |

   - Pasien awal di antrean: **`[103] Andi`** (*Jantung*, *Darurat* — otomatis di posisi `HEAD`), **`[101] Budi`** (*Umum*, *Biasa*), dan **`[102] Sari`** (*Migrain*, *Biasa*).
   - Saat **`Mode Struktur Data`** dinyalakan di versi web (ikon `⚙`), visualisasi node `Queue`, hubungan `Parent -> Child` *Multi Linked List*, dan *trace log* operasi yang ekuivalen dengan fungsi C++ tampil secara *real-time*.

---

## Tampilan UI Web Interaktif

### 1. Halaman Utama & Arena Full-Visual
| Halaman Utama (`titleScreen`) | Arena Simulasi Interaktif & *Bubble Chat* Resepsionis |
| :---: | :---: |
| ![Halaman Utama RS Antre Sehat](docs/screenshots/web_landing.png) | ![Arena Simulasi RS Antre Sehat](docs/screenshots/web_arena.png) |

### 2. Modal Pendaftaran Pasien & Tampilan Responsif Mobile
| Modal Pop-up Pendaftaran Pasien | Tampilan Mobile (`390x844`) |
| :---: | :---: |
| ![Modal Daftar Pasien](docs/screenshots/web_modal_daftar.png) | ![Tampilan Mobile RS Antre Sehat](docs/screenshots/web_mobile.png) |

---

## Struktur Proyek

```text
TWO POINT HOSPITAL/
├── core/
│   ├── types.h          # Definisi struct Pasien, Room, ElmPasien, ElmRoom, Queue, ListRoom, HospitalStats
│   ├── queue.h / .cpp   # Operasi primitif Queue + sisipPrioritas + kapasitas maksimal
│   ├── mll.h / .cpp     # Operasi primitif Multi Linked List + ubahKapasitas + pindahPasien
│   └── hospital.h/.cpp  # Logika integrasi mekanik (assign, auto-assign, selesai, seed data)
├── ui/
│   ├── dashboard_ui.h / .cpp  # Terminal Dashboard UI interaktif (Console)
│   └── gui_win32.h / .cpp     # Desktop GUI Visual (Win32 API + GDI, pure C++)
├── web/
│   ├── assets/          # Aset SVG & PNG (background lobi, karakter, pintu, ikon 5 poli, suara)
│   └── index.html       # Web Interactive Flow Visualizer (deploy ke Vercel)
├── docs/
│   └── screenshots/     # Dokumentasi screenshot UI Web untuk README
├── main.cpp             # Entry point versi Console
├── gui_main.cpp         # Entry point versi Desktop GUI
├── build.bat            # Compile & run versi Console (tph_sim.exe)
├── build_gui.bat        # Compile & run versi Desktop GUI (tph_sim_gui.exe)
├── vercel.json          # Konfigurasi output static Vercel ke folder web/
├── .gitignore
└── README.md            # Dokumentasi proyek
```

---

## Cara Kompilasi & Menjalankan Program

### Prasyarat
* Compiler C++ (`g++` / MinGW) yang mendukung minimal **C++11**.

### Cara 1: Menjalankan Versi Web (Tanpa Instalasi)
Buka langsung **[https://tph-sim-telkom.vercel.app](https://tph-sim-telkom.vercel.app)** atau buka file `web/index.html` di browser.

### Cara 2: Menjalankan Versi Desktop GUI (C++ Win32)
Klik dua kali **`tph_sim_gui.exe`** atau **`build_gui.bat`** (untuk compile ulang + langsung buka jendela GUI), atau via terminal:
```cmd
g++ -std=c++11 -Wall -Wextra -Icore -Iui gui_main.cpp core/queue.cpp core/mll.cpp core/hospital.cpp ui/gui_win32.cpp -o tph_sim_gui.exe -lgdi32 -luser32 -mwindows
tph_sim_gui.exe
```

### Cara 3: Menjalankan Versi Console (Terminal Dashboard)
Klik dua kali **`tph_sim.exe`** atau **`build.bat`**, atau kompilasi manual via terminal:
```bash
g++ -std=c++11 -Wall -Wextra -Icore -Iui main.cpp core/queue.cpp core/mll.cpp core/hospital.cpp ui/dashboard_ui.cpp -o tph_sim.exe
```

---

## Panduan Penggunaan Menu (Console & Paritas Fungsi)

Saat program dimulai, sistem otomatis memuat 5 *room* awal (`Poli Jantung`, `Poli Umum`, `Poli Saraf`, `Poli THT`, `Poli Jiwa`) dan 3 pasien awal di antrean reception.

| Menu | Fitur | Struktur Data / Subprogram |
| :--- | :--- | :--- |
| **1** | **Daftarkan Pasien** | `daftarkanPasien` (`enqueue` untuk biasa, `sisipPrioritas` untuk darurat) |
| **2** | **Lihat Detail Antrean** | `tampilAntrean` (traversal Queue) |
| **3** | **Panggil Pasien ke Room** | `assignPasienKeRoom` (pilih ID room) atau `autoAssignPasienKeRoom` (`cariRoomSesuai`) |
| **4** | **Lihat Pasien per Room** | `tampilRoom` (traversal Multi Linked List parent & child) |
| **5** | **Cari Pasien** | `cariPasienAntrean` / `cariPasienRoom` (berdasarkan ID atau Nama) |
| **6** | **Pindah Pasien Antar Room** | `pindahPasien` (melepas dan menyambung pointer child antar parent room) |
| **7** | **Hapus Pasien dari Antrean** | `batalkanAntrean` / `hapusPasienAntrean` |
| **8** | **Selesaikan Treatment** | `selesaikanTreatment` (`deletePasien` dari room, update status & kapasitas) |
| **9** | **Kelola Room** | `tambahRoom` / `hapusRoom` / `ubahKapasitas` |
| **10** | **Statistik Operasional** | Ringkasan beban antrean, utilisasi room (%), dan distribusi penyakit |
| **0** | **Keluar** | Membersihkan seluruh memori dinamis (`destroyQueue`, `destroyListRoom`) |
