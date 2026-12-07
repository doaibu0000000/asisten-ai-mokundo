<div align="center">
  <img src="docs/logo.png" alt="Logo Mukundo AI" width="84" height="84" />

  <h1>Mukundo AI</h1>
  <p><strong>Dashboard Asisten WhatsApp Bisnis Otomatis 24 Jam &amp; Analitik Prospek</strong></p>

  <p>
    Aplikasi dashboard untuk mengelola asisten WhatsApp otomatis yang membalas chat pelanggan selama 24 jam.
    Dilengkapi pemantauan percakapan, saklar jeda AI saat admin membalas manual, basis pengetahuan layanan,
    simulator uji balasan, broadcast promo terjadwal, dan laporan prospek.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-React%20%2B%20SQLite-0F172A?style=flat-square" alt="Next.js SQLite" />
    <img src="https://img.shields.io/badge/WhatsApp-Auto%20Reply%2024%20Jam-059669?style=flat-square" alt="Auto Reply 24 Jam" />
    <img src="https://img.shields.io/badge/Keamanan-Kunci%20PIN%20Dashboard-1E293B?style=flat-square" alt="Kunci PIN" />
  </p>

  <p>
    <a href="#tentang-proyek">Tentang</a> &bull;
    <a href="#tampilan-aplikasi">Tampilan</a> &bull;
    <a href="#fitur-utama">Fitur</a> &bull;
    <a href="#teknologi--keamanan">Teknologi</a>
  </p>
</div>

<p align="center">
  <img src="docs/screenshots/01-dashboard-utama.webp" alt="Dashboard Utama Mukundo AI" width="100%" />
  <br />
  <sub><em>Beranda utama untuk memantau koneksi WhatsApp, jadwal operasional 24 jam, dan kontrol AI tiap percakapan.</em></sub>
</p>

---

## Tentang Proyek

**Mukundo AI** dibuat untuk membantu bisnis jasa merespons pesan WhatsApp pelanggan dengan cepat setiap saat tanpa kehilangan sentuhan manusia. Pemilik bisnis tetap memegang kendali penuh: begitu admin membalas langsung dari HP, asisten otomatis berhenti sementara agar tidak saling tumpang tindih.

---

## Tampilan Aplikasi

<table>
  <tr>
    <th width="66%">Tampilan Desktop (Mode Gelap)</th>
    <th width="34%">Tampilan Mobile</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/09-dashboard-dark.webp" alt="Dashboard Mukundo AI Dark Mode" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/10-mobile-dashboard.webp" alt="Tampilan Mobile Mukundo AI" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%">Statistik &amp; Grafik Aktivitas</th>
    <th width="50%">Laporan Analitik Prospek</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/02-statistik-grafik.webp" alt="Statistik Aktivitas 7 Hari" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/04-laporan-analitik.webp" alt="Laporan dan Analitik Prospek" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%">Koneksi WhatsApp (QR &amp; Pairing)</th>
    <th width="50%">Simulator Uji Balasan AI</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/03-koneksi-whatsapp.webp" alt="Koneksi WhatsApp" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/05-simulator-ai.webp" alt="Simulator Uji Balasan AI" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%">Basis Pengetahuan Layanan</th>
    <th width="50%">Broadcast Promo &amp; Pengaturan</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/06-basis-pengetahuan.webp" alt="Basis Pengetahuan Layanan" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/07-broadcast-promo.webp" alt="Broadcast Promo Terjadwal" width="100%" />
    </td>
  </tr>
</table>

---

## Fitur Utama

- **Balas Otomatis Teks, Suara, Foto &amp; PDF** - Mampu memahami pesan teks, *voice note*, foto keluhan pelanggan, hingga dokumen PDF sebelum memberi jawaban yang sopan dan sesuai katalog jasa.
- **Kendali Penuh dari HP &amp; Dashboard** - Otomatis jeda saat pemilik membalas manual, serta bisa mematikan atau menyalakan AI per percakapan lewat tombol dashboard maupun pesan titik (`.`) dari HP.
- **Basis Pengetahuan &amp; Cadangan Data** - Simpan daftar layanan, area kerja, dan FAQ yang bisa diuji dulu di **Simulator AI** serta dicadangkan/dipulihkan kapan saja dalam file JSON.
- **Klasifikasi Prospek &amp; Broadcast Promo** - Mengelompokkan calon pelanggan (*Baru, Potensial, Hot, Selesai*) dan mengirim pesan promo terjadwal dengan jeda pengiriman yang aman.
- **Laporan &amp; Ekspor Data** - Grafik aktivitas 7/30 hari dengan opsi ekspor CSV dan cetak PDF.

---

## Teknologi &amp; Keamanan

Dibangun menggunakan **Next.js**, **React**, **TypeScript**, **SQLite**, **Bun**, **Socket.IO**, dan layanan WhatsApp yang berjalan penuh di server mandiri (VPS/lokal) agar koneksi aktif 24 jam.

> **Catatan Privasi &amp; Keamanan:** Dashboard dilindungi kunci PIN 4-8 digit. Seluruh data percakapan pelanggan, basis data aktif, dan berkas sesi WhatsApp tersimpan terpisah di server pengguna dan tidak pernah dipublikasikan ke repositori.

---

<p align="center">
  <sub>Mukundo AI &middot; Asisten WhatsApp Bisnis Otomatis 24 Jam</sub>
</p>
