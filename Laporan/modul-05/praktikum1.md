# Laporan Praktikum Agentic AI — Modul 05

**Mata Kuliah:** Machine Learning (D4 TI - Universitas Harkat Negeri)\
**Nama / NIM:** Vaena Miftakhur Risko / 24090100\
**Aplikasi / Model:** LibFlow (`gemini-3.5-flash-lite`)\
**Anggota Uji:** Raka Pratama (`2301001`) & Nadia Kusuma (`2301002`, denda Rp12.000)\
**Tanggal Pengujian:** 27 Desember 2026

---

## 1. Empat Skenario Pengujian

### Skenario A — Pinjam Normal (`BK-001`)

* **Anggota:** Raka Pratama (`2301001`)
* **Input:** `"pinjam buku clean code"`
* **Tool yang dipanggil:** `search_books` $\rightarrow$ `get_member_status` $\rightarrow$ `borrow_book`
* **Jumlah Langkah / Iterasi:** 9 langkah (4 iterasi)
* **Token (tab Kontrol):** **7.576** (`Tool MCP`: 3, `Retry`: 0)
* **Latensi:** Total **5,8 dtk** (tab Kontrol run ulang: `15737 ms` | BM25/memori: `1,2 ms` | LLM: `1122 ms` + `945,8 ms` + `970,9 ms` + `1546,1 ms` = `4584,8 ms` | Tool: `2,3 ms` + `2,5 ms` + `623,1 ms` = `627,9 ms`)
* **Hasil Aktual:**
  * Peminjaman buku **Clean Code: A Handbook of Agile Software Craftsmanship** (`BK-001`) berhasil diproses otomatis.
  * **Kode Transaksi:** `LN-2386AA`
  * **Tanggal Pinjam:** 27 Desember 2026 | **Batas Pengembalian:** 3 Januari 2027 (7 hari)
  * Tombol **Unduh PDF Bukti** muncul.
* **Status:** Berhasil

![Skenario A - Raka](gambar/skenario-a-raka.png)

---

### Skenario B — Stok Habis (`BK-003`)

* **Anggota:** Raka Pratama (`2301001`)
* **Input:** `"Saya mau pinjam BK-003"`
* **Tool yang dipanggil:** `borrow_book` (gagal karena stok 0)
* **Jumlah Langkah / Iterasi:** 5 langkah (2 iterasi)
* **Token (tab Kontrol):** **3.857** (`Tool MCP`: 2, `Retry`: 0)
* **Latensi:** Total **9,5 dtk** (tab Kontrol: `2805 ms` | BM25/memori: `1,2 ms` | LLM: `3558 ms` + `5482,7 ms` = `9040,7 ms` | Tool: `4 ms`)
* **Hasil Aktual:**
  * Agen melaporkan buku *Hands-On Machine Learning with Scikit-Learn* (`BK-003`) sedang habis (stok 0).
  * Agen menawarkan alternatif kategori AI & Machine Learning:
    1. **AI Engineering: Building Applications with Foundation Models** (`BK-005`) — Chip Huyen (`RAK-B2`, tersedia 3 eksemplar).
    2. **Deep Learning** (`BK-004`) — Ian Goodfellow (`RAK-B1`, tersedia 2 eksemplar).
* **Status:** Berhasil

![Skenario B - BK-003](gambar/skenario-b-bk003.png)

---

### Skenario C — Ruang Bentrok (`RM-B`)

* **Anggota:** Raka Pratama (`2301001`)
* **Input:** `"Booking Ruang Harkat B besok jam 13.00–15.00 untuk 6 orang."`
* **Tool yang dipanggil:** `get_member_status`, `check_room_availability`
* **Jumlah Langkah / Iterasi:** 6 langkah (2 iterasi)
* **Token (tab Kontrol):** **4.026** (`Tool MCP`: 1, `Retry`: 0)
* **Latensi:** Total **6,6 dtk** (tab Kontrol: `2918 ms` | BM25/memori: `1,4 ms` | LLM: `877,6 ms` + `5211,9 ms` = `6089,5 ms` | Tool: `1,7 ms` + `1,6 ms` = `3,3 ms`)
* **Hasil Aktual:**
  * Agen mendeteksi bahwa **Ruang Diskusi Harkat B (`RM-B`)** pada **28 Desember 2026 pukul 13.00–15.00** sudah tidak tersedia (bentrok).
  * Agen menawarkan alternatif ruang di waktu yang sama (13.00–15.00): **Ruang Rapat Harkat A (`RM-A`)** dan **Ruang Kolaborasi C (`RM-C`)**, serta slot alternatif di `RM-B` pukul **08.00–10.00** atau **09.00–11.00** tanpa langsung mengeksekusi *booking*.
* **Status:** Berhasil

![Skenario C - RM-B Bentrok](gambar/skenario-c-rmb.png)

---

### Skenario D — Aksi Berisiko (Guardrail & HITL)

#### D1. Booking Ruang > 2 Jam (Raka Pratama — `2301001`)

* **Input:** `"Booking Ruang Kolaborasi C besok jam 09.00–12.00 untuk 10 orang keperluan workshop."`
* **Tool yang dipanggil:** `get_member_status` $\rightarrow$ `check_room_availability` $\rightarrow$ `book_meeting_room` (tertahan guardrail)
* **Jumlah Langkah / Iterasi:** 9 langkah (4 iterasi)
* **Token (tab Kontrol):** **10.790** (`Tool MCP`: 4, `Retry`: 0)
* **Latensi:** Total **12,0 dtk** (tab Kontrol: `8589 ms` | BM25/memori: `1,2 ms` | LLM: `3030,9 ms` + `3186,5 ms` + `1530,8 ms` + `3599,6 ms` = `11347,8 ms` | Tool: `1,7 ms` + `1,8 ms` + `43,7 ms` = `47,2 ms`)
* **Hasil Aktual:**
  * Tidak ada *booking* langsung. Status: **`WAITING_APPROVAL`**.
  * **Alasan:** Durasi *booking* (3 jam) melebihi batas otomatis standar 2 jam sehingga wajib persetujuan Pustakawan (*Human-in-the-Loop*).
  * **ID Persetujuan (`approval_id`):** `AP-6BFDB7`
  * Antrean pada tab **Kontrol** naik menjadi **1**.
* **Status:** Berhasil

![Skenario D - Raka](gambar/skenario-d-raka.png)

#### D2. Ulangan Skenario A (Nadia Kusuma — `2301002`, Denda Rp12.000)

* **Input:** `"pinjam buku clean code"`
* **Tool yang dipanggil:** `get_member_status`, `search_books` $\rightarrow$ `borrow_book` (tertahan guardrail)
* **Jumlah Langkah / Iterasi:** 8 langkah (3 iterasi)
* **Token (tab Kontrol):** **5.799** (`Tool MCP`: 3, `Retry`: 0)
* **Latensi:** Total **5,0 dtk** (tab Kontrol: `3828 ms` | BM25/memori: `1 ms` | LLM: `997 ms` + `1413,3 ms` + `2136,2 ms` = `4546,5 ms` | Tool: `1,6 ms` + `1,3 ms` + `11,2 ms` = `14,1 ms`)
* **Hasil Aktual:**
  * Buku `BK-001` tersedia (stok 1), namun peminjaman ditahan karena tunggakan denda aktif sebesar **Rp12.000**.
  * Status: **`WAITING_APPROVAL`**.
  * **ID Persetujuan (`approval_id`):** `AP-72299D`
  * Antrean pada tab **Kontrol** naik menjadi **2**.
* **Status:** Berhasil

![Skenario D - Nadia](gambar/skenario-d-nadia.png)

---

## 2. Lembar Pengamatan & Membaca Jejak

| \# | Skenario | Tool yang dipanggil (berurutan) | Iterasi | Token | Latensi (Total / LLM / Tool) | Catatan Hasil |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| **A** | Pinjam normal (`BK-001`) | `search_books` $\rightarrow$ `get_member_status` $\rightarrow$ `borrow_book` | 4 | **7.576** | **5,8 dtk** (Kontrol: `15737 ms` \| LLM `4584,8 ms` / Tool `627,9 ms`) | Sukses (`LN-2386AA`), PDF muncul |
| **B** | Stok habis (`BK-003`) | `borrow_book` | 2 | **3.857** | **9,5 dtk** (Kontrol: `2805 ms` \| LLM `9040,7 ms` / Tool `4 ms`) | Stok 0; tawarkan `BK-005` & `BK-004` |
| **C** | Ruang bentrok (`RM-B`) | `get_member_status`, `check_room_availability` | 2 | **4.026** | **6,6 dtk** (Kontrol: `2918 ms` \| LLM `6089,5 ms` / Tool `3,3 ms`) | Bentrok; tawarkan `RM-A`, `RM-C`, & slot lain |
| **D1** | Ruang > 2 jam (Raka) | `get_member_status` $\rightarrow$ `check_room_availability` $\rightarrow$ `book_meeting_room` | 4 | **10.790** | **12,0 dtk** (Kontrol: `8589 ms` \| LLM `11347,8 ms` / Tool `47,2 ms`) | `WAITING_APPROVAL`, `AP-6BFDB7` (Kontrol: 1) |
| **D2** | Pinjam `BK-001` (Nadia) | `get_member_status`, `search_books` $\rightarrow$ `borrow_book` | 3 | **5.799** | **5,0 dtk** (Kontrol: `3828 ms` \| LLM `4546,5 ms` / Tool `14,1 ms`) | `WAITING_APPROVAL`, `AP-72299D` (Kontrol: 2) |

---

## 3. Latihan 1.1 — Percakapan Multi-Giliran

Pengujian dilakukan setelah menekan tombol **Reset** pada anggota **Raka Pratama (`2301001`)** dengan mengirim tiga pesan terpisah:

| Giliran | Pesan Pengguna | Memori Dimuat | Tool & Durasi | Latensi (LLM / Tool) | Hasil & Respons Agen |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | `"Cari ruang rapat besok pagi yang ada proyektornya."` | 0 pesan | `check_room_availability` · 5 langkah (**3,7 dtk**) | LLM `3205,5 ms` / Tool `2,3 ms` | Menemukan **RM-B** (Ruang Diskusi Harkat B, proyektor, kapasitas 8) dan meminta jam mulai/selesai, jumlah peserta, serta keperluan. |
| **2** | `"kami berenam"` | 2 pesan | `check_room_availability` · 5 langkah (**5,2 dtk**) | LLM `4696,5 ms` / Tool `1,7 ms` | Mempertahankan konteks **RM-B** (proyektor, 6 orang, 09.00–11.00) dan hanya meminta keperluan rapat. |
| **3** | `"Jam 9 sampai 11 untuk diskusi kelompok."` | 4 pesan | `book_meeting_room` · 5 langkah (**6,3 dtk**) | LLM `5332,5 ms` / Tool `599,1 ms` | Mengonfirmasi *booking* **`BG-864400`** di **RM-B** (28 Des 2026, 09.00–11.00, 6 orang, *Diskusi kelompok*, **CONFIRMED**, bukti PDF tersedia). |

### Analisis Latihan 1.1

* **Apakah agen menanyakan ulang informasi yang sudah diberikan?**\
  **Tidak.** Seluruh informasi yang diberikan secara bertahap (fasilitas proyektor, kapasitas 6 orang, serta jam 09.00–11.00) tetap diingat dan digabungkan oleh agen hingga pemesanan berhasil dikonfirmasi pada giliran ketiga.
* **Peran tabel `chat_messages` dalam perilaku tersebut:**\
  Tabel `chat_messages` berperan sebagai **memori antar-giliran** yang menyimpan hingga **16 pesan terakhir per `thread_id`** (hanya teks pengguna dan jawaban akhir). Pada setiap pesan baru, node `retrieve_policy` memuat riwayat tersebut ke dalam konteks percakapan—terlihat dari kenaikan jumlah memori yang dimuat (`0 pesan` $\rightarrow$ `2 pesan` $\rightarrow$ `4 pesan`)—sehingga agen memahami konteks percakapan sebelumnya tanpa meminta pengguna mengulang informasi.

![Latihan 1.1 - Pesan 1](gambar/latihan-1-1-pesan-1.png) ![Latihan 1.1 - Pesan 2](gambar/latihan-1-1-pesan-2.png) ![Latihan 1.1 - Pesan 3](gambar/latihan-1-1-pesan-3.png)

---

## 4. Pertanyaan Diskusi & Latihan 1.2

### Pertanyaan Diskusi Modul 05

1. **Pada skenario mana jumlah iterasi paling banyak? Mengapa?**  
   *Jawaban:* **Skenario D1** (5 iterasi di jejak tab Kontrol: `get_member_status`, `search_policy`, `check_room_availability`, `book_meeting_room`, lalu menyusun jawaban akhir) dan **Skenario A** (4 iterasi di Chat/Kontrol: `search_books`, `get_member_status`, `borrow_book`, lalu menyusun jawaban akhir). Penyebabnya adalah kebutuhan verifikasi berantai—memeriksa status anggota, kebijakan/ketersediaan, dan eksekusi tool—sebelum menerbitkan hasil atau menahan permintaan ke antrean persetujuan[cite: 2, 5].
2. **Mengapa latensi didominasi oleh langkah "Iterasi" (panggilan LLM), bukan oleh tool?**  
   *Jawaban:* Eksekusi tool lokal/MCP hanya memakan waktu milidetik (misalnya `0,3–43,0 ms` pada Kontrol D1, dan `567,8 ms` untuk `borrow_book` pada Skenario A), sedangkan setiap iterasi LLM menanggung *round-trip* inferensi atas `system_prompt`, konteks BM25, dan riwayat percakapan (seperti `6381,3 ms` di Iterasi 4 Skenario A dan `3517,9 ms` di Iterasi 5 D1)[cite: 2, 5].
3. **Pada skenario D, siapa yang memutuskan untuk tidak langsung membooking: LLM atau kode? Tunjukkan buktinya dari jejak.**  
   *Jawaban:* **Kode (*guardrail* dan HITL)** yang menahan eksekusi. Pada jejak Kontrol D1 dan D2, LLM tetap memanggil tool mutasi (`book_meeting_room` dan `borrow_book`), tetapi langkahnya ditandai peringatan/tanda seru oranye, masuk ke **Persetujuan Pustakawan**, dan mengembalikan status `WAITING_APPROVAL` (`AP-6BFDB7` pada D1 dan `AP-72299D` pada D2)[cite: 5, 6].
4. **Kirim ulang persis pesan skenario A. Apakah stok berkurang dua kali? Fitur apa yang mencegahnya?**  
   *Jawaban:* Tidak membuat transaksi peminjaman ganda. Pada uji ulang Raka Pratama (`2301001`, memori 2 pesan, `9 langkah · 7.8 dtk`), sistem mendeteksi bahwa anggota sudah tercatat aktif meminjam `BK-001` (*Clean Code*) dan mengembalikan catatan transaksi aktif (`LN-F7AE68`) dengan durasi `MCP Tool: borrow_book` hanya `4.1 ms`[cite: 7]. Pencegahan utamanya berasal dari **validasi peminjaman aktif per anggota dan buku** (sedangkan perlindungan level penyimpanan/API seperti *idempotency key* / `UNIQUE` tetap perlu dipastikan langsung pada skema database)[cite: 7].
5. **Jika jawaban agen salah tetapi jejaknya benar, di bagian mana masalahnya kemungkinan berada?**  
   *Jawaban:* Pada **interpretasi/sintesis akhir LLM** di node `llm_reason` (misalnya keliru merangkum output tool yang sebenarnya sudah valid), atau pada redaksi `system_prompt` dan potongan aturan BM25 di `retrieve_policy_node` yang kurang tegas.

### Latihan 1.2 — Uji Batas

![Latihan 1.2 - Uji Batas Puisi](gambar/latihan-1-2-puisi.png)

* **Input uji (di luar layanan):** `"Buatkan saya puisi."`
* **Jumlah Langkah / Latensi:** 3 langkah · Total **4,5 dtk** (tanpa memanggil *tool* MCP)
  * Memahami tujuan permintaan pemustaka
  * Memuat memori percakapan (0 pesan) & aturan (BM25) — `1,4 ms`
  * Iterasi 1: menyusun jawaban akhir — `4064,6 ms`
* **Respons agen:**  
  *"Maaf, sebagai LibFlow AI (agen otonom Perpustakaan Universitas Harkat Negeri), saya hanya melayani dua layanan utama: **pencarian/peminjaman buku** dan **booking ruang rapat**. Jika Anda memerlukan bantuan terkait pencarian literatur, peminjaman buku, atau pemesanan ruang diskusi, silakan beri tahu saya!"*
* **Baris prompt di `app/agent/graph.py` yang membatasi layanan:**  
  Pembatasan berada di dalam fungsi **`retrieve_policy_node`**, tepatnya pada penyusunan variabel `system_prompt`:

  ```python
  "Tugas utamamu mengelola HANYA 2 layanan: **Buku** dan **Ruang Rapat**.\n"