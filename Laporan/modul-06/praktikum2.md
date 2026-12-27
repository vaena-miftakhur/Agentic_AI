# Laporan Praktikum 2 (Modul 06): Membedah Otak Agen & Menambah Tool

* **Mata Kuliah:** Agentic AI (D4 TI · UHN)
* **Topik:** Koneksi LLM (`llm.py`), Skema Pydantic (`schemas.py`), Graf & Memori (`graph.py`), Tool `list_my_loans`, Eksperimen Prompt & Tantangan `get_room_detail`
* **Direktori:** `praktikum/modul-06/`

## 1. Ringkasan Arsitektur (Bagian A–C)

* **Bagian A — `app/agent/llm.py`:** `get_llm_client()` memakai SDK OpenAI (`vendor-agnostic` via `base_url`), dilengkapi `timeout=45.0` dan `max_retries=3`.
* **Bagian B — Tool & Skema Pydantic:** Sinkronisasi 3 bagian — skema `BaseModel` di `app/agent/schemas.py`, entri `TOOL_DEFINITIONS`, dan cabang `elif` di `_dispatch_tool` (`app/agent/graph.py`). Validasi `model_validate` menolak argumen invalid sebelum menyentuh database.
* **Bagian C — Graf & Memori:** `StateGraph(AgentState)` dengan alur `retrieve_policy` $\rightarrow$ `llm_reason` $\leftrightarrow$ `execute_tools` (dikontrol `route_after_llm`). Memori jangka pendek (`messages` di state) dan antar-giliran (tabel `chat_messages`, 16 pesan terakhir per `thread_id`).

## 2. Latihan 2.0 — Pemanasan (`model-ngawur`)

* **Perubahan:** `DEEPSEEK_MODEL=model-ngawur` di `.env`, restart server, uji 1 pesan (`"mau pinjam buku clean code"` oleh Raka Pratama, `2301001`), lalu kembalikan ke nilai semula.
* **Jejak & Latensi:** `3 langkah · 1.1 dtk` (`Memuat memori percakapan (0 pesan) & aturan (BM25)` `1.2 ms`, lalu `Eksekusi gagal` tanpa pemanggilan tool MCP).
* **Pesan Galat Aktual:** `Maaf, terjadi gangguan saat menghubungi mesin AI: Error code: 404`
* **Kesimpulan `try/except` pada `run_library_agent`:** Blok `try/except` mencegah *crash* aplikasi (`500 Internal Server Error`) dan menjaga konsistensi data (tidak ada transaksi/mutasi tool yang dieksekusi), sekaligus menerjemahkan galat API `404` menjadi respons terkendali bagi pengguna.

![Latihan 2.0 - Model Ngawur](gambar/latihan-2-0-model-ngawur.png)

## 3. Latihan 2.1 — Tool `list_my_loans`

* **Empat Langkah Utama:**
  1. Skema `MyLoansInput(nim: str)` di `app/agent/schemas.py`.
  2. Impor `MyLoansInput` di `app/agent/graph.py`.
  3. Entri `list_my_loans` di `TOOL_DEFINITIONS` (setelah `renew_book_loan`).
  4. Cabang `elif name == "list_my_loans":` di `_dispatch_tool` (sebelum `renew_book_loan`), memfilter `status == "ACTIVE"`.
* **Opsional MCP:** Ekspos `@mcp.tool() def list_my_loans(nim: str)` di `app/mcp_server/server.py`.
* **Hasil Uji (Nadia Kusuma, `2301002`):** Berhasil memanggil `MCP Tool: list_my_loans` (`1.6 ms`) dalam `5 langkah · 3.7 dtk`, dengan metrik Kontrol Latensi `3713 ms`, Token `3.966`, Tool MCP `1`, dan Retry `0`. Agen menampilkan transaksi aktif `LN-SEED01` (**Hands-On Machine Learning with Scikit-Learn**, `BK-003`, pinjam `14-12-2026`, jatuh tempo `21-12-2026`, status terlambat/lewat jatuh tempo, perpanjangan `0`, dan denda `Rp12.000`).

![Latihan 2.1 - Chat list_my_loans](gambar/latihan-2-1-list-loans-chat.png) ![Latihan 2.1 - Kontrol list_my_loans](gambar/latihan-2-1-list-loans-kontrol.png)

## 4. Latihan 2.2 — Eksperimen Prompt

* **Perubahan:** Menambahkan instruksi *"Akhiri setiap jawaban dengan satu kalimat motivasi belajar yang singkat."* pada prinsip ke-7 di `retrieve_policy_node` (`app/agent/graph.py`).
* **Hasil Uji Dua Pesan (Nadia Kusuma, `2301002`):**
  * **Pesan 1 (`list_my_loans`):** Mengembalikan tabel pinjaman aktif `LN-SEED01` (*Hands-On Machine Learning with Scikit-Learn*, `14-12-2026` s.d. `21-12-2026`, `Aktif (Terlambat)`) dan diakhiri motivasi: *"Tetaplah bersemangat dalam menuntut ilmu dan mengejar cita-citamu!"*
  * **Pesan 2 (`"Cek ketersediaan ruang rapat besok jam 10 sampai 12."`):** `5 langkah · 3.1 dtk` (`Memuat memori percakapan (2 pesan) & aturan (BM25)` `0.9 ms`, `MCP Tool: check_room_availability` `1.8 ms`), menampilkan ruang tersedia untuk **Minggu, 28 Desember 2026 (10:00–12:00)** (`RM-D`, `RM-A`, `RM-B`, `RM-C`) dan diakhiri motivasi: *"Setiap langkah kecil hari ini adalah investasi besar untuk kesuksesan masa depanmu."*
* **Mengapa aturan `denda > Rp0 wajib persetujuan` tidak cukup di prompt saja?** Instruksi di *system prompt* bersifat probabilistik (tetap berisiko terlewat atau diabaikan saat konteks panjang/variasi model), sedangkan aturan kritis seperti *approval* denda wajib ditegakkan secara deterministik di kode *service*/guardrail/database.

![Latihan 2.2 - Eksperimen Prompt](gambar/latihan-2-2-motivasi-prompt.png)

## 5. Latihan 2.3 — Tantangan Mandiri (`get_room_detail`)

* **Implementasi:** Mengikuti pola empat langkah — skema input `room_id`, impor di `graph.py`, definisi `get_room_detail` di `TOOL_DEFINITIONS`, dan cabang `elif name == "get_room_detail":` di `_dispatch_tool` yang menyaring `library_service.list_rooms()` berdasarkan `room_id`.
* **Hasil Uji (Raka Pratama, `2301001` — `"Fasilitas apa saja di RM-C?"`):** Berhasil memanggil `MCP Tool: get_room_detail` (`1.5 ms`) dalam `5 langkah · 2.6 dtk`. Agen mengembalikan detail **Ruang Kolaborasi C (RM-C)** (Lantai 3, kapasitas maksimal 12 orang, fasilitas: Smartboard, Video Conference, dan AC), serta tetap konsisten menutup jawaban dengan kalimat motivasi: *"Tetaplah semangat dalam mengeksplorasi ilmu dan mewujudkan prestasi akademik yang gemilang!"*

![Latihan 2.3 - get_room_detail](gambar/latihan-2-3-room-detail.png)

## 6. Pertanyaan Diskusi

1. **Hapus kata `"jatuh tempo"` dari deskripsi tool & uji ulang:** Setelah kata `"jatuh tempo"` dihapus sementara dari `description` `list_my_loans` di `TOOL_DEFINITIONS`, pengujian dengan `"Kapan jatuh tempo buku yang sedang saya pinjam?"` (Nadia Kusuma, `2301002`) tetap memanggil `MCP Tool: list_my_loans` (`1.5 ms`) dan mengembalikan jatuh tempo `21 Desember 2026` (`LN-SEED01`), namun total waktu naik menjadi `5 langkah · 6.2 dtk` (penyusunan jawaban akhir `4155.5 ms`). Meski nama tool & konteks domain masih membantu *routing*, deskripsi yang spesifik tetap penting agar pemilihan tool tidak ambigu saat katalog tool membesar atau kueri makin bervariasi. ![Diskusi 1 - Tanpa Jatuh Tempo](gambar/diskusi-1-tanpa-jatuh-tempo.png)
2. **Filter `ACTIVE` sebelum dikirim ke LLM (token & privasi):** Mengurangi payload konteks (menghemat token/latensi) dan mencegah paparan riwayat pinjaman lama/selesai yang tidak relevan ke model.
3. **Risiko `nim` dari LLM pada `list_my_loans` & perbaikan:** LLM bisa salah menebak atau memanipulasi parameter `nim` (misalnya lintas pengguna). Perbaikannya: ambil identitas terautentikasi dari `state["nim"]` di sisi server/dispatch, bukan mengandalkan argumen bebas dari model.

## 7. Commit Git
## Status Git
* **Repositori:** `https://github.com/vaena-miftakhur/Agentic_AI` (branch `main`, *upstream*: `kucingcoder/Agentic-AI`)
* **Status:** Sudah di-*commit* dan di-*push* ke `origin/main` (tergabung dalam *commit* bersih hasil *squash* riwayat lokal beserta `README.md` dan berkas laporan Modul 05–07).
