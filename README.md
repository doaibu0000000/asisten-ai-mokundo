<div align="center">
  <img src="docs/logo.png" alt="Logo Mukundo AI" width="88" />
  <h1>Mukundo AI &mdash; Asisten WhatsApp Otomatis</h1>
  <p><strong>Dashboard Manajemen Asisten AI WhatsApp Bisnis &amp; Analitik Layanan (v1.1)</strong></p>
  <p>
    Platform asisten virtual WhatsApp berbasis web (<strong>Next.js 16 + React 19 + Prisma SQLite + Bun + Baileys</strong>)
    yang dibuat untuk <strong>Mukundo Teknologi Indonesia</strong> (jasa teknik serba bisa, Kalijati&ndash;Subang) &mdash;
    dilengkapi balasan AI otomatis 24 jam, pemahaman suara (ASR) &amp; foto/PDF (VLM), kontrol saklar titik (<code>.</code>)
    per percakapan, broadcast promo, serta laporan analitik prospek.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-16%20%2B%20React%2019-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
    <img src="https://img.shields.io/badge/Runtime-Bun%20%2B%20Node.js-14151A?style=flat-square&logo=bun&logoColor=white" alt="Bun + Node.js" />
    <img src="https://img.shields.io/badge/Database-SQLite%20(WAL)-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite WAL" />
    <img src="https://img.shields.io/badge/WhatsApp-Baileys%20%2B%20Socket.IO-05916B?style=flat-square&logo=whatsapp&logoColor=white" alt="Baileys + Socket.IO" />
    <img src="https://img.shields.io/badge/Antarmuka-Desktop%20%26%20Mobile-1e2a23?style=flat-square" alt="Desktop & Mobile" />
  </p>

  <p>
    <a href="#ringkasan-sistem">Ringkasan</a> &bull;
    <a href="#tampilan-aplikasi">Tampilan Aplikasi</a> &bull;
    <a href="#fitur-utama">Fitur Utama</a> &bull;
    <a href="#apa-yang-bisa-dan-tidak-bisa-di-hosting">Hosting</a> &bull;
    <a href="#pengetahuan-tidak-akan-hilang">Cadangan Data</a> &bull;
    <a href="#instalasi--menjalankan-aplikasi">Instalasi</a>
  </p>
</div>

<br />

<div align="center">
  <img src="docs/screenshots/01-dashboard-utama.webp" alt="Dashboard Utama Mukundo AI" width="100%" />
  <br />
  <sub><em>Beranda utama <b>Mukundo AI</b> dengan status koneksi WhatsApp aktif, jadwal operasional 24 jam, tombol aksi cepat, serta <b>Kontrol AI per Percakapan</b> lengkap dengan saklar titik (<code>.</code>) dari HP.</em></sub>
</div>

---

## Ringkasan Sistem

**Mukundo AI** menyatukan layanan WhatsApp otomatis berbasis **Baileys** dengan dashboard pemantauan *real-time* agar pelanggan mendapatkan respons cepat, ramah, dan akurat selama 24 jam sementara pemilik tetap memegang kendali penuh atas setiap percakapan.

### Nilai Tambah Utama
- **Komunikasi Alami &amp; Cakupan Jasa Serba Bisa:** Asisten virtual (*Rani*) dikalibrasi menyapa ramah layaknya admin manusia (*"Kak"*), empatik, tidak mengarang harga, dan siap menangani layanan AC, kelistrikan PLN, konstruksi/cor jalan, servis HP/laptop, perbaikan mesin, hingga pemasangan CCTV.
- **Pemahaman Multimodal (Suara, Foto &amp; Dokumen PDF):** Mentranskripsi pesan suara klien (ASR), menganalisis foto keluhan perangkat, serta membaca isi file PDF penawaran atau denah (VLM) sebelum menyusun balasan.
- **Kendali Penuh Pemilik (*Handover* &amp; Saklar Titik `.`):** Saat pemilik membalas manual di HP, AI otomatis terjeda sesuai durasi *handover*. Pemilik juga dapat mematikan/menyalakan AI per chat cukup dengan mengirim pesan titik (`.`) dari WhatsApp atau menekan *switch* di dashboard.
- **Deteksi Prospek &amp; Broadcast Promo Terjadwal:** Mengklasifikasikan minat klien secara otomatis (`Baru`, `Potensial`, `Hot`, `Selesai`), dilengkapi pembuatan kampanye promo terjadwal berdasarkan segmen audiens.
- **Keamanan &amp; Portabilitas Pengetahuan:** Tersedia kunci PIN 4&ndash;8 digit untuk melindungi dashboard, 22 item pengetahuan bawaan di `prisma/seed.ts`, serta fitur **Unduh Cadangan** &amp; **Pulihkan** berformat JSON.

---

## Tampilan Aplikasi

### 1. Dashboard Statistik, Tema Gelap &amp; Antarmuka Mobile
Menampilkan ringkasan performa harian (total percakapan, pesan masuk/keluar, balasan AI), grafik tren aktivitas 7 hari terakhir, status persona asisten, aktivitas sistem *real-time*, serta mendukung **Light Mode**, **Dark Mode**, dan tata letak **Mobile** yang ringkas.

<div align="center">
  <img src="docs/screenshots/02-statistik-grafik.webp" alt="Statistik KPI dan Grafik Aktivitas 7 Hari" width="100%" />
  <br />
  <sub><b>Statistik &amp; Grafik Aktivitas 7 Hari</b> — Kartu KPI harian, kurva pesan vs balasan AI, kartu status persona asisten, serta feed aktivitas terbaru.</sub>
</div>

<br />

<table>
  <tr>
    <td width="66%" valign="top" align="center">
      <img src="docs/screenshots/09-dashboard-dark.webp" alt="Dashboard Mukundo AI Dark Mode" width="100%" />
      <p align="center"><sub><b>Tampilan Desktop (Dark Mode)</b> — Nyaman untuk pemantauan malam hari dengan aksen emerald dan kartu kontrol percakapan.</sub></p>
    </td>
    <td width="34%" valign="top" align="center">
      <img src="docs/screenshots/10-mobile-dashboard.webp" alt="Tampilan Mobile Mukundo AI" width="250" />
      <p align="center"><sub><b>Tampilan Mobile</b> — Navigasi laci responsif, kartu status koneksi, aksi cepat, dan kontrol AI per chat dari ponsel.</sub></p>
    </td>
  </tr>
</table>

---

### 2. Koneksi WhatsApp (Scan QR &amp; Kode Pairing)
Menghubungkan nomor WhatsApp bisnis melalui **Scan QR** maupun **Kode Pairing 8 Digit** menggunakan protokol Baileys dengan sesi persisten di server (`mini-services/wa-service/auth/`), dilengkapi indikator tahapan koneksi secara langsung via Socket.IO.

<div align="center">
  <img src="docs/screenshots/03-koneksi-whatsapp.webp" alt="Halaman Koneksi WhatsApp Scan QR dan Kode Pairing" width="100%" />
  <br />
  <sub><b>Koneksi WhatsApp</b> — Mendukung penautan melalui pemindaian kode QR maupun kode pairing nomor telepon lengkap dengan panduan langkah demi langkah.</sub>
</div>

---

### 3. Simulator Uji Balasan AI
Menguji kecerdasan dan gaya bahasa asisten menggunakan pengaturan, jam operasional, dan basis pengetahuan yang sama persis dengan layanan WhatsApp produksi tanpa mengirim pesan ke klien nyata.

<div align="center">
  <img src="docs/screenshots/05-simulator-ai.webp" alt="Simulator Uji Kecerdasan Balasan AI" width="100%" />
  <br />
  <sub><b>Simulator AI</b> — Dilengkapi skenario cepat (<em>Cuci AC</em>, <em>Pasang CCTV</em>, <em>Listrik</em>) untuk menguji kualitas jawaban asisten sebelum aktif ke pelanggan.</sub>
</div>

---

### 4. Basis Pengetahuan &amp; Cadangan Data
Mengelola daftar layanan, keunggulan, area operasional, dan FAQ yang menjadi rujukan utama AI. Di bagian bawah halaman tersedia kartu **Cadangan Pengetahuan** untuk mengekspor dan memulihkan seluruh pengaturan serta item pengetahuan dalam satu berkas JSON.

<div align="center">
  <img src="docs/screenshots/06-basis-pengetahuan.webp" alt="Basis Pengetahuan Layanan dan FAQ" width="100%" />
  <br />
  <sub><b>Basis Pengetahuan</b> — Kartu layanan terstruktur per kategori (<code>layanan</code>, <code>info</code>, <code>faq</code>) dengan kata kunci pemicu dan saklar aktif/nonaktif instan.</sub>
</div>

---

### 5. Broadcast Promo Terjadwal
Mengirimkan pesan promo atau pengingat survei ke seluruh kontak maupun segmen prospek tertentu (`Baru`, `Potensial`, `Hot`, `Selesai`) dengan jeda pengiriman aman (1 pesan per 4&ndash;7 detik), pratinjau penerima, dan pemantauan progres *real-time*.

<div align="center">
  <img src="docs/screenshots/07-broadcast-promo.webp" alt="Halaman Broadcast Promo Massal" width="100%" />
  <br />
  <sub><b>Broadcast Promo</b> — Pemilihan audiens dinamis, sisipan templat balasan cepat, penjadwalan kirim, serta riwayat progres kampanye.</sub>
</div>

---

### 6. Laporan &amp; Analitik Prospek
Menyajikan metrik komparasi 7 atau 30 hari terakhir (*sparkline* dan persentase delta), ringkasan *insight* otomatis, grafik volume percakapan harian (*Klien vs AI vs Manual*), distribusi status *lead*, rincian tipe media, serta ekspor **CSV** dan **Cetak / PDF**.

<div align="center">
  <img src="docs/screenshots/04-laporan-analitik.webp" alt="Laporan dan Analitik Performa Asisten" width="100%" />
  <br />
  <sub><b>Laporan &amp; Analitik</b> — KPI tren periode, <em>Insight Periode Ini</em> otomatis, grafik volume harian, dan diagram donat distribusi prospek.</sub>
</div>

---

### 7. Pengaturan Asisten, Fitur Cerdas &amp; Keamanan PIN
Mengatur identitas bisnis, nama asisten, persona, rentang jeda balas acak agar terasa alami, jadwal jam operasional per hari (WIB), fitur AI multimodal (*transkrip suara, baca foto, baca PDF, deteksi lead, handover manual*), templat balasan cepat, dan PIN pengaman dashboard.

<div align="center">
  <img src="docs/screenshots/08-pengaturan-asisten.webp" alt="Halaman Pengaturan Asisten AI" width="100%" />
  <br />
  <sub><b>Pengaturan Asisten</b> — Pengaturan terorganisir dalam 5 tab (<em>Utama</em>, <em>Pesan</em>, <em>Jam Operasional</em>, <em>Fitur Pintar</em>, <em>Balasan Cepat</em>).</sub>
</div>

---

## Fitur Utama

1. **Asisten Auto-Reply &amp; Kendali Percakapan**
   - Pemrosesan pesan teks, foto, pesan suara (*voice note*), dan dokumen PDF secara otomatis.
   - Deteksi *lead* otomatis (`baru`, `potensial`, `hot`, `selesai`) beserta ringkasan percakapan cepat saat admin mengambil alih.
   - Saklar titik (`.`) dari aplikasi WhatsApp di HP dan *handover* jeda otomatis saat pemilik membalas manual.

2. **Basis Pengetahuan &amp; Simulator**
   - 22 item pengetahuan bawaan Mukundo Teknologi (AC, kelistrikan PLN, *cool storage*, konstruksi/cor jalan, servis HP/laptop, mesin, profil, cara order).
   - Pencarian, filter kategori, pengaktifan per item, dan simulator chat interaktif sebelum perubahan digunakan langsung.

3. **Broadcast Promo, Analitik &amp; Keamanan**
   - Broadcast terjadwal dengan dukungan *Quick Reply* dan pelacakan *reply-rate*.
   - Laporan analitik periode 7/30 hari dengan grafik *Recharts* serta ekspor CSV dan cetak PDF.
   - Proteksi akses dengan **Layar Kunci PIN (4&ndash;8 digit)** dan validasi *socket* terautentikasi.

---

## Apa yang Bisa dan Tidak Bisa di-Hosting?

| Tujuan | Status | Penjelasan |
|---|:---:|---|
| **GitHub (backup kode)** | ✅ Bisa | Gunakan `github-export.sh` untuk menghasilkan salinan bersih tanpa data privat |
| **GitHub Pages** | ❌ Tidak Bisa | GitHub Pages hanya melayani situs statis; aplikasi ini memerlukan server Node.js/Bun &amp; SQLite |
| **Vercel / Netlify** | ⚠️ Terbatas | Dashboard UI dapat berjalan, namun **service WhatsApp (`wa-service`, otak AI yang membalas chat)** tidak berjalan di *serverless* karena membutuhkan proses aktif terus-menerus dan penyimpanan sesi persisten |
| **VPS / Server (Rekomendasi)** | ✅ Bisa | Menjalankan dashboard Next.js, `wa-service` Baileys + Socket.IO, gateway Caddy, dan SQLite bersama secara penuh 24 jam |

---

## Pengetahuan Tidak Akan Hilang

Pengetahuan AI tersimpan aman di **3 lapisan cadangan** &mdash; seluruh konfigurasi ikut terjaga saat proyek diunduh kembali dari GitHub:

1. **`prisma/seed.ts`** &mdash; Berisi 22 item pengetahuan bawaan (layanan, harga, profil, FAQ) yang otomatis terpasang saat menjalankan `bun run db:setup`.
2. **Tombol "Unduh Cadangan"** *(Dashboard &rarr; Basis Pengetahuan)* &mdash; Mengekspor file JSON berisi seluruh item pengetahuan, pengaturan AI, dan jam operasional (PIN keamanan &amp; isi chat privat tidak disertakan).
3. **Tombol "Pulihkan"** &mdash; Mengembalikan seluruh pengetahuan dan konfigurasi dari file JSON cadangan kapan saja di server mana pun.

> **Catatan Keamanan Data:** Berkas `db/custom.db` dan folder sesi autentikasi WhatsApp berisi data privat (nomor klien, riwayat percakapan, serta kredensial sesi) &mdash; **jangan pernah** di-push ke GitHub. Skrip `github-export.sh` otomatis mengecualikan berkas sensitif tersebut.

---

## Struktur Proyek

```text
asisten-ai-mokundo/
├── src/
│   ├── app/
│   │   ├── api/                    # Route API: auth PIN, chats, knowledge, broadcasts, reports, simulate, backup
│   │   ├── globals.css             # Tema emerald WhatsApp (Light & Dark mode) dan utilitas bubble chat
│   │   ├── layout.tsx              # Root layout, metadata Mukundo Teknologi & AppProviders
│   │   └── page.tsx                # Entry point dashboard WaApp
│   ├── components/wa/
│   │   ├── views/                  # 8 halaman: dashboard, koneksi, broadcast, laporan, simulator, knowledge, pengaturan, log
│   │   ├── lock-screen.tsx         # Layar kunci PIN 4-8 digit
│   │   ├── onboarding.tsx          # Checklist & wizard panduan pengguna baru
│   │   ├── socket-provider.tsx     # Klien Socket.IO realtime via ?XTransformPort=3003
│   │   └── wa-app.tsx              # Shell aplikasi responsif (sidebar desktop + Sheet mobile)
│   └── lib/
│       ├── ai-prompt.ts            # System prompt AI, akurasi waktu WIB & humanizeTone (identik dengan wa-service/ai.ts)
│       ├── business-hours.ts       # Logika jadwal operasional Asia/Jakarta
│       └── db.ts                   # Singleton PrismaClient SQLite
├── mini-services/
│   ├── wa-service/                 # Baileys WhatsApp Web + Socket.IO server + engine AI auto-reply (port 3003)
│   └── gemini-web-proxy/           # Layanan proxy pendukung
├── prisma/
│   ├── schema.prisma               # Skema SQLite (WaSession, Contact, Message, AiSetting, KnowledgeItem, Broadcast, BusinessHour, ActivityLog)
│   ├── seed.ts                     # Seeder 22 item pengetahuan awal Mukundo Teknologi
│   └── enable-wal.ts               # Aktivasi SQLite WAL mode untuk akses paralel Next.js & wa-service
├── docs/
│   ├── logo.png                    # Logo dokumentasi Mukundo AI
│   └── screenshots/                # Dokumentasi visual seluruh halaman aplikasi (format WebP)
├── Caddyfile                       # Reverse gateway (:81 -> :3000 & ?XTransformPort=3003 -> :3003)
├── github-export.sh                # Pembuat paket bersih (dist/github-ready/) bebas data privat untuk push GitHub
└── scripts/dev-supervisor.sh       # Penjaga layanan latar belakang di server
```

> **Aturan Mirror Prompt:** `src/lib/ai-prompt.ts` dan `mini-services/wa-service/ai.ts` harus selalu identik agar hasil di halaman **Simulator** sama persis dengan balasan **WhatsApp** produksi.

---

## Instalasi &amp; Menjalankan Aplikasi

### 1. Setup di Server Baru
```bash
# 1) Pasang dependensi proyek utama & service WhatsApp
bun install
cd mini-services/wa-service && bun install && cd ../..

# 2) Konfigurasi environment & inisialisasi database + 22 item pengetahuan
#    Salin .env.example menjadi .env (root & mini-services/wa-service), sesuaikan DATABASE_URL
bun run db:setup        # menjalankan prisma db push + seed pengetahuan Mukundo

# 3) Jalankan dashboard Next.js (port 3000)
bun run dev

# 4) Jalankan service WhatsApp & AI auto-reply (terminal terpisah, port 3003)
cd mini-services/wa-service && bun run dev
```

### 2. Menghubungkan WhatsApp &amp; Akses Gateway
- Jalankan gateway `Caddyfile` (port `:81`) agar koneksi Socket.IO (`?XTransformPort=3003`) terhubung ke `wa-service`.
- Buka dashboard di browser, masuk ke menu **Koneksi WhatsApp**, lalu pindai **Kode QR** atau masukkan **Kode Pairing** dari aplikasi WhatsApp di ponsel Anda.

### 3. Ekspor Bersih untuk Backup GitHub
```bash
bash github-export.sh          # membuat salinan bersih di dist/github-ready/ tanpa db/ dan .env
cd dist/github-ready
git init && git add -A && git commit -m "Mukundo AI"
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```

---

<div align="center">
  <sub>Catatan pengembangan &amp; arsitektur tersedia di <a href="worklog.md">worklog.md</a> &bull; Dikembangkan untuk <b>Mukundo Teknologi Indonesia</b></sub>
</div>
