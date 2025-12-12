# Pegasus-Detective

## Hunt down social media accounts by username across social networks

<p align="center">
  <img src="docs/images/sherlock-logo.png" alt="Pegasus Detective Logo">
</p>

Pegasus-Detective adalah sebuah alat intelijen sumber terbuka (OSINT) yang digunakan untuk menemukan akun media sosial berdasarkan nama pengguna di berbagai situs web. Proyek ini didedikasikan untuk melanjutkan pengembangan dengan fitur-fitur baru dan pemeliharaan aktif.

## Tentang Penulis

Proyek ini dikelola dan dikembangkan oleh:

**Lettu Kes dr. Muhammad Sobri Maulana, S.Kom, CEH, OSCP, OSCE**

-   **Github:** [github.com/sobri3195](https://github.com/sobri3195)
-   **Email:** [muhammadsobrimaulana31@gmail.com](mailto:muhammadsobrimaulana31@gmail.com)
-   **Website:** [muhammadsobrimaulana.netlify.app](https://muhammadsobrimaulana.netlify.app)

## Terhubung dengan Saya

-   **YouTube:** [@muhammadsobrimaulana6013](https://www.youtube.com/@muhammadsobrimaulana6013)
-   **Telegram:** [t.me/winlin_exploit](https://t.me/winlin_exploit)
-   **TikTok:** [@dr.sobri](https://www.tiktok.com/@dr.sobri)
-   **Grup Whatsapp:** [Gabung di sini](https://chat.whatsapp.com/B8nwRZOBMo64GjTwdXV8Bl)

## 💖 Dukung Proyek Ini

Jika Anda merasa proyek ini bermanfaat, pertimbangkan untuk memberikan donasi untuk mendukung pengembangan lebih lanjut. Setiap kontribusi sangat dihargai!

-   **lynk.id:** [lynk.id/muhsobrimaulana](https://lynk.id/muhsobrimaulana)
-   **Trakteer:** [trakteer.id/g9mkave5gauns962u07t](https://trakteer.id/g9mkave5gauns962u07t)
-   **Karyakarsa:** [karyakarsa.com/muhammadsobrimaulana](https://karyakarsa.com/muhammadsobrimaulana)
-   **Saweria:** [nyawer.co/MuhammadSobriMaulana](https://nyawer.co/MuhammadSobriMaulana)
-   **Gumroad:** [maulanasobri.gumroad.com](https://maulanasobri.gumroad.com/)
-   **Sevalla:** [muhammad-sobri-maulana-kvr6a.sevalla.page](https://muhammad-sobri-maulana-kvr6a.sevalla.page/)

## Toko Online

Kunjungi juga toko online saya untuk produk-produk menarik lainnya:
-   **Toko Online Sobri:** [pegasus-shop.netlify.app](https://pegasus-shop.netlify.app)

---

## Fitur Utama

*   **Pencarian di Ratusan Situs:** Terintegrasi dengan lebih dari 300 situs dan terus bertambah.
*   **Dukungan Proxy:** Lakukan pencarian melalui proxy (HTTP, SOCKS4, SOCKS5).
*   **Ekspor Hasil:** Simpan hasil dalam berbagai format, termasuk `.txt`, `.csv`, dan `.xlsx`.
*   **Pencarian Ganda:** Cari beberapa nama pengguna sekaligus.
*   **Manajemen Output:** Simpan hasil dari beberapa pengguna ke dalam folder terpisah.
*   **Fleksibel & Cepat:** Atur batas waktu (timeout) untuk permintaan agar tidak menunggu terlalu lama.
*   **Filter Situs:** Batasi pencarian hanya pada situs-situs tertentu yang Anda inginkan.
*   **Mode Debug:** Opsi `--verbose` untuk melihat output yang lebih detail.

## Instalasi

\`\`\`bash
# 1. Clone repositori ini
git clone https://github.com/sobri3195/pegasus-detective.git

# 2. Masuk ke direktori proyek
cd pegasus-detective

# 3. (Opsional tapi direkomendasikan) Buat dan aktifkan virtual environment
python -m venv .venv
source .venv/bin/activate  # Untuk Linux/macOS
# .\.venv\Scripts\activate   # Untuk Windows

# 4. Instal dependensi yang dibutuhkan
pip install -r requirements.txt
\`\`\`

## Penggunaan

Jalankan skrip utama dari direktori root proyek.

### Sintaks Dasar

\`\`\`bash
python pegasus_detective/pegasus_detective.py <username>
\`\`\`

### Contoh Penggunaan

*   **Mencari satu nama pengguna:**

    \`\`\`bash
    python pegasus_detective/pegasus_detective.py johndoe
    \`\`\`

*   **Mencari beberapa nama pengguna:**

    \`\`\`bash
    python pegasus_detective/pegasus_detective.py johndoe janedoe batman
    \`\`\`

*   **Menyimpan hasil ke file `.csv`:**

    \`\`\`bash
    python pegasus_detective/pegasus_detective.py johndoe --csv
    \`\`\`

*   **Mencari hanya di situs tertentu (misal: GitHub, Twitter, Instagram):**

    \`\`\`bash
    python pegasus_detective/pegasus_detective.py johndoe --site github --site twitter --site instagram
    \`\`\`

*   **Menggunakan proxy SOCKS5:**

    \`\`\`bash
    python pegasus_detective/pegasus_detective.py johndoe --proxy socks5://127.0.0.1:1080
    \`\`\`

*   **Membuka semua hasil yang ditemukan di browser:**

    \`\`\`bash
    python pegasus_detective/pegasus_detective.py johndoe --browse
    \`\`\`

### Opsi Lainnya

Gunakan flag `--help` untuk melihat semua opsi yang tersedia:

\`\`\`bash
python pegasus_detective/pegasus_detective.py --help
\`\`\`
