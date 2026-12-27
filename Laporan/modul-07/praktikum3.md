# Laporan Praktikum 3 (Modul 07): Guardrail, Human-in-the-Loop & Keandalan

* **Mata Kuliah:** Agentic AI (D4 TI · UHN)
* **Topik:** Pagar Pengaman Berlapis, HITL (`pending_approvals`), Kebijakan & Bug *Hardcode*, Guardrail Baru (`max_booking_days_ahead`), *Fault Injection* & Idempotensi
* **Direktori:** `praktikum/modul-07/`

## 1. Latihan 3.1 — Menyetujui Antrean (HITL)

* **Pengajuan & Antrean:** Permintaan booking **Ruang Kolaborasi C (`RM-C`)** pada `2026-12-28` pukul `09.00–12.00` (durasi 3 jam, 5 orang) oleh Raka Pratama (`2301001`) masuk antrean HITL dengan ID **`AP-4E1B5E`**, status `WAITING_APPROVAL`, dan badge **Kontrol** `1` (`5 langkah · 3.8 dtk`).
* **Pengecekan Katalog (Sebelum Disetujui):** Pada tab **Katalog** (*Jadwal Terpakai*), hanya tampil `Ruang Diskusi Harkat B` (`2026-12-28 · 13:00–15:00`, Bima Saputra); booking `RM-C` belum masuk ke jadwal aktif.
* **Persetujuan di Tab Kontrol:** Antrean berstatus `Menunggu` (Latensi `3837 ms`, Token `3.636`, Tool MCP `1`, Retry `0`) disetujui pustakawan hingga berubah menjadi **`Disetujui`**.
* **Verifikasi Katalog & Bukti PDF:** Setelah disetujui, baris **Ruang Kolaborasi C** (`2026-12-28 · 09:00–12:00`, Raka Pratama) muncul di **Jadwal Terpakai** dengan bukti **PDF**, dan badge pada tab **Kontrol** hilang.
* **Jawaban Pertanyaan (`bypass_approval`):** Parameter `bypass_approval` hanya boleh dipakai oleh fungsi persetujuan (`resolve_pending_approval`), bukan oleh agen/LLM. Jika LLM dapat mengaturnya sendiri, guardrail HITL bisa dilewati dan aksi berisiko (booking/transaksi) bisa dieksekusi tanpa otorisasi manusia.

![Latihan 3.1 - Chat Antrean HITL](gambar/latihan-3-1-chat-antrean.png)
![Latihan 3.1 - Katalog Sebelum Disetujui](gambar/latihan-3-1-katalog-sebelum.png)
![Latihan 3.1 - Kontrol Menunggu](gambar/latihan-3-1-kontrol-menunggu.png)
![Latihan 3.1 - Kontrol Disetujui](gambar/latihan-3-1-kontrol-disetujui.png)
![Latihan 3.1 - Katalog & PDF](gambar/latihan-3-1-katalog-pdf.png)

## 2. Latihan 3.2 — Ubah Kebijakan & Temukan Bug

* **Kondisi Akhir:** Durasi booking 3 jam (`09.00–12.00`) pada **Ruang Kolaborasi C** untuk Raka Pratama (`2301001`, `28 Desember 2026`, 10 orang, keperluan *workshop*) langsung berhasil (`CONFIRMED`) dengan kode `BG-49079B` dan PDF `bukti_booking_BG-49079B.pdf` tanpa masuk antrean HITL.
* **Metrik Kontrol:** Latensi `4963 ms`, Token `7.527`, Tool MCP `4` (`get_member_status`, `search_policy`, `check_room_availability`, `book_meeting_room`), Retry `0`, alur `9 langkah · 5.0 dtk`.
* **Catatan Diagnosis & Keputusan:** Sesuai analisis modul, bug klasik terjadi jika guardrail membaca konfigurasi batas durasi sementara layanan men-*hardcode* `duration > 2`. Pada pengujian ini, kode dipertahankan pada konfigurasi 3 jam (`MAX_ROOM_DURATION_HOURS=3` / `get_settings().max_room_duration_hours` sebagai sumber kebenaran tunggal).

![Latihan 3.2 - Chat Booking 3 Jam](gambar/latihan-3-2-chat-booking.png)
![Latihan 3.2 - Katalog Jadwal Terpakai](gambar/latihan-3-2-katalog.png)
![Latihan 3.2 - Kontrol Metrik](gambar/latihan-3-2-kontrol.png)

## 3. Latihan 3.3 — Guardrail Baru (`max_booking_days_ahead`)

* **Implementasi di Kode:** Konfigurasi `max_booking_days_ahead` (batas 7 hari) di `app/config.py`, perluasan `evaluate_booking_guardrail(..., booking_date: str | None = None)` di `app/agent/guardrails.py`, integrasi di `book_meeting_room` (`app/agent/graph.py`), dan unit test di `tests/test_latihan.py`.
* **Penyesuaian Test Guardrail:** `tests/test_guardrails.py` diselaraskan ke `test_booking_guardrail_flags_over_max_hours` dan `test_booking_guardrail_allows_within_max_hours_clean` agar selaras dengan batas aktif 3 jam.
* **Hasil Uji (`pytest`):** Dijalankan melalui `.venv\Scripts\python.exe -m pytest -v` (karena `uv run pytest` terblokir kebijakan Windows `os error 4551`), hasil **12 passed in 0.83s** (termasuk `test_booking_terlalu_jauh_butuh_persetujuan` dan `test_booking_besok_lolos`).
* **Hasil Uji Chat (10 Hari ke Depan):** Permintaan booking **Ruang Rapat Harkat A (RM-A)** tanggal `6 Januari 2027` (`09.00–11.00`, 4 orang) oleh Raka Pratama (`2301001`) berhasil dicegat guardrail dan masuk antrean `WAITING_APPROVAL` dengan kode **`AP-19AF5B`** (`8 langkah · 5.0 dtk`, tab **Kontrol** menampilkan badge `1`). Alasan: waktu pemesanan 10 hari ke depan melebihi batas reguler 7 hari.

![Latihan 3.3 - Unit Test](gambar/latihan-3-3-pytest.png)
![Latihan 3.3 - Chat 10 Hari](gambar/latihan-3-3-chat-10-hari.png)

## 4. Latihan 3.4 — Gangguan & Transaksi Ganda

* **A. Simulasi API Katalog Mati (503):** Terverifikasi pada UI Chat (`Tolong pinjamkan buku Clean Code (BK-001).`, `7 langkah · 3.5 dtk`) dengan `Retry borrow_book (percobaan 1)`, kegagalan `MCP Tool: borrow_book` (`353.1 ms`), dan respons `503 Service Unavailable` tanpa *crash*; diperkuat unit test `tests/test_library_service.py::test_fault_injection_raises_service_unavailable` (`PASSED`).
* **B. Idempotensi (`make_idempotency_key`):** Terverifikasi lewat unit test `test_borrow_book_updates_stock_and_is_idempotent` (`PASSED`) dan `test_room_booking_idempotent_and_pdf_created` (`PASSED`).
* **C. Observability:** Metrik Latensi, Token, Tool MCP, dan Retry dipantau di tab **Kontrol** (`4963 ms`, `7.527` token, `4` tool MCP, `0` retry pada uji booking 3 jam sebelumnya).

![Latihan 3.4 - 503 & Retry](gambar/latihan-3-4-503-retry.png)

## 5. Commit Git

## Status Git
* **Repositori:** `https://github.com/vaena-miftakhur/Agentic_AI` (branch `main`, *upstream*: `kucingcoder/Agentic-AI`)
* **Status:** Sudah di-*commit* dan di-*push* ke `origin/main` (tergabung dalam *commit* bersih hasil *squash* riwayat lokal beserta `README.md` dan berkas laporan Modul 05–07).

