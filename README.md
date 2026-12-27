# Praktikum Agentic AI — LibFlow AI

Pengerjaan Praktikum 1, 2, dan 3 Modul Praktikum Agentic AI (Machine Learning, D4 Teknik Informatika, Universitas Harkat Negeri).

* **Kelas:** 5A
* **Repositori:** `vaena-miftakhur/Agentic_AI` (dikembangkan dari `kucingcoder/Agentic-AI`)
* **Kode:** `libflow-ai/`
* **Laporan:**
  * `Laporan/modul-05/praktikum1.md`
  * `Laporan/modul-06/praktikum2.md`
  * `Laporan/modul-07/praktikum3.md`

## Menjalankan

```bat
cd libflow-ai
copy .env.example .env
uv venv
uv pip install -e ".[dev]"
uv run pytest
uv run python -m app.main
