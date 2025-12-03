# RBV Downloader - Enhanced

Automated RBV image fetcher with resume, semi-automatic session management, dynamic delay, and **Searchable PDF (OCR)** capability.

This repository contains `rbvscrapperv2.py` — a script that downloads image pages from the RBV (pustaka.ut.ac.id) reader service, tracks progress with a manifest file, supports resuming interrupted downloads, can combine downloaded images into a single PDF, dan yang terpenting, dapat membuat **Searchable PDF** dari hasil unduhan.

> 🔑 **Penting:** Script ini sekarang memiliki alur semi-otomatis untuk otentikasi. Anda **TIDAK PERLU** lagi mengedit file `rbvscrapperv2.py` untuk memperbarui kuki.

---

## 🚀 Requirements

Selain Python dan koneksi internet, fitur OCR memerlukan dua dependensi sistem eksternal:

1.  **Python 3.8+**
2.  **Tesseract OCR (v4.1.1 atau lebih baru):** Harus terinstal di sistem dan ditambahkan ke PATH.
3.  **Ghostscript (v9.54 atau lebih baru):** Harus terinstal di sistem dan ditambahkan ke PATH.
4.  Akses (login) ke https://pustaka.ut.ac.id.

### Instalasi Dependensi Python

```bash
git clone [https://github.com/priawan-ut-044681976/rbv_downloader.git](https://github.com/priawan-ut-044681976/rbv_downloader.git)
cd rbv_downloader

# Pastikan file requirements.txt sudah menyertakan 'ocrmypdf'
# requirements.txt:
# requests>=2.28
# Pillow>=9.0
# ocrmypdf

# Buat dan aktifkan virtual environment
python -m venv .venv
# di Windows Command Prompt/PowerShell:
.venv\Scripts\activate
# di Git Bash/macOS/Linux:
source .venv/bin/activate

# Instal semua kebutuhan, termasuk ocrmypdf
pip install -r requirements.txt