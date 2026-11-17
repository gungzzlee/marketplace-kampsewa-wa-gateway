<div align="center">

# 💬 KampSewa WhatsApp Gateway

**Microservice HTTP Gateway Pengiriman OTP & Notifikasi WhatsApp Berbasis Node.js, Express 5 & Baileys untuk Ekosistem Marketplace KampSewa**

[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20.0.0-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5.x-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com)
[![Baileys](https://img.shields.io/badge/WhatsApp-Baileys_7.x-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://github.com/WhiskeySockets/Baileys)
[![ESM](https://img.shields.io/badge/Module-ES_Modules-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://nodejs.org/api/esm.html)
[![Pino](https://img.shields.io/badge/Logger-Pino-687634?style=for-the-badge)](https://getpino.io)

[Tentang](#-tentang-layanan) •
[Ekosistem](#-ekosistem-kampsewa) •
[Arsitektur](#-arsitektur--alur-kerja) •
[Fitur](#-fitur-utama) •
[Tech Stack](#-tech-stack--dependensi) •
[API Reference](#-referensi-api) •
[Instalasi](#-panduan-instalasi--menjalankan) •
[Troubleshooting](#-pemecahan-masalah)

</div>

---

## 📖 Tentang Layanan

**KampSewa WhatsApp Gateway** (`marketplace-kampsewa-wa-gateway`) adalah layanan HTTP API mandiri (*microservice*) berbasis **Node.js** yang menjembatani pengiriman pesan WhatsApp untuk ekosistem **Marketplace KampSewa** menggunakan pustaka multi-device **`@whiskeysockets/baileys`**.

Layanan ini berjalan ringan di port lokal `3000` dengan endpoint utama `POST /api/send-otp` yang digunakan oleh backend Laravel (**[`marketplace-kampsewa-web`](https://github.com/dersterngreifer/marketplace-kampsewa-web)**) untuk mengirimkan kode verifikasi **OTP (Lupa Password & Keamanan Akun)** baik untuk pengguna situs web, administrator, maupun klien aplikasi mobile (**[`marketplace-kampsewa-app`](https://github.com/dersterngreifer/marketplace-kampsewa-app)**).

---

## 🌐 Ekosistem KampSewa

| Repositori | Peran | Teknologi Utama |
|---|---|---|
| 💬 [`marketplace-kampsewa-wa-gateway`](https://github.com/dersterngreifer/marketplace-kampsewa-wa-gateway) | **Gateway Pengiriman OTP WhatsApp** *(repo ini)* | Node.js, Express 5, Baileys, Boom, Pino |
| 🌐 [`marketplace-kampsewa-web`](https://github.com/dersterngreifer/marketplace-kampsewa-web) | **Landing Page, Portal Mitra, Admin Panel & REST API** | Laravel 10, Blade, Sanctum, Reverb, Midtrans, Roboflow |
| 📱 [`marketplace-kampsewa-app`](https://github.com/dersterngreifer/marketplace-kampsewa-app) | **Aplikasi Mobile Penyewa & Mitra (Android / iOS)** | Flutter, Dart, GetX, Dio, SQLite (`sqflite`) |

---

## 🏗️ Arsitektur & Alur Kerja

```mermaid
sequenceDiagram
    autonumber
    participant Client as KampSewa Web / API
    participant GW as WA Gateway (Express :3000)
    participant Auth as Folder session_auth
    participant WA as WhatsApp Server

    Note over GW,WA: Fase 1 — Startup & Tautan Perangkat
    GW->>Auth: Muat sesi (useMultiFileAuthState)
    alt Sesi Belum Terdaftar
        GW->>GW: Tunggu 3 detik & minta input nomor via CLI
        GW->>WA: requestPairingCode(628xxx)
        WA-->>GW: Kode Pairing 8 Karakter
        Note right of GW: Input kode di WA HP (Perangkat Tertaut)
        WA-->>GW: Koneksi Terbuka (connection = open)
        GW->>Auth: Simpan kredensial (saveCreds)
    else Sesi Sudah Terdaftar
        GW->>WA: Hubungkan otomatis dengan sesi tersimpan
    end

    Note over Client,WA: Fase 2 — Pengiriman OTP
    Client->>GW: POST /api/send-otp (phone, message)
    GW->>GW: Normalisasi nomor (08xxx menjadi 628xxx@s.whatsapp.net)
    GW->>WA: sock.sendMessage(jid, text)
    WA-->>Client: Pesan OTP diterima di WhatsApp pengguna
    GW-->>Client: 200 OK (status true, OTP terkirim)
```

---

## ✨ Fitur Utama

- **🔗 Tautan Perangkat via Pairing Code (Tanpa Scan QR):** Saat belum ada sesi login di `session_auth/`, server meminta nomor WhatsApp melalui terminal (`readline`) dan menghasilkan **Kode Pairing** (`sock.requestPairingCode`) sehingga proses penautan mudah dilakukan bahkan di lingkungan server *headless*.
- **💾 Persistensi Sesi Multi-File (`session_auth/`):** Menggunakan `useMultiFileAuthState('session_auth')` dan listener event `creds.update` agar kredensial tersimpan secara persisten dan tidak perlu pairing ulang setiap kali server dijalankan kembali.
- **🔄 Auto-Reconnect Otomatis:** Memantau event `connection.update` menggunakan `@hapi/boom`. Jika koneksi terputus selain karena status `DisconnectReason.loggedOut`, gateway otomatis memanggil ulang `connectToWhatsApp()`.
- **📱 Normalisasi Nomor Telepon Indonesia Otomatis:** Baik saat proses pairing maupun saat request `POST /api/send-otp`, seluruh karakter non-angka (spasi, tanda `+`, `-`) dibersihkan dan awalan `0` (contoh `08123456789`) otomatis diubah menjadi `62` (`628123456789@s.whatsapp.net`).
- **⚡ HTTP API Ringkas & Sinkron Versi Terbaru:** Mengambil versi protokol terbaru dengan `fetchLatestBaileysVersion()` dan menyajikan endpoint JSON melalui Express 5 dengan log error terstruktur via Pino (`level: 'error'`).

---

## 🛠️ Tech Stack & Dependensi

| Paket / Modul | Versi | Kegunaan |
|---|---|---|
| **[`@whiskeysockets/baileys`](https://github.com/WhiskeySockets/Baileys)** | `^7.0.0-rc14` | Klien WebSocket WhatsApp Web Multi-Device & request pairing code |
| **[`express`](https://expressjs.com/)** | `^5.2.1` | HTTP server & routing REST API (`express.json()`) |
| **[`@hapi/boom`](https://hapi.dev/module/boom/)** | `^10.0.1` | Inspeksi status error koneksi saat disconnect untuk logika reconnect |
| **[`pino`](https://getpino.io/)** | `^10.3.1` | Logger ringan untuk instance socket Baileys (`level: 'error'`) |
| **[`qrcode-terminal`](https://www.npmjs.com/package/qrcode-terminal)** | `^0.12.0` | Tercantum di `package.json` *(implementasi aktif pada `server.js` memakai Pairing Code)* |
| **`readline`** | *Built-in Node.js* | Antarmuka input nomor WhatsApp interaktif di terminal saat pairing awal |

---

## 📁 Struktur Proyek

```text
marketplace-kampsewa-wa-gateway/
├── .gitignore            # Mengecualikan node_modules/, session_auth/, .env*, dll.
├── package.json          # Metadata proyek (ESM), konfigurasi & daftar dependensi
├── package-lock.json     # Lockfile versi dependensi npm
├── server.js             # Entry point Express server, koneksi Baileys & endpoint OTP
└── session_auth/         # (Auto-generated & gitignored) Penyimpanan kredensial sesi WA
```

---

## 📡 Referensi API

**Base URL Default:** `http://localhost:3000`

### Kirim Pesan / OTP WhatsApp

```http
POST /api/send-otp
Content-Type: application/json
```

#### Request Body

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `phone` | `string` | Ya | Nomor tujuan WhatsApp (format `08xxx`, `628xxx`, atau `+62 8xx-xxxx`). Karakter non-angka dihapus dan awalan `0` diubah menjadi `62`. |
| `message` | `string` | Ya | Isi pesan teks yang akan dikirimkan ke WhatsApp penerima (mendukung format markdown WhatsApp seperti `*bold*` dan `_italic_`). |

#### Contoh Request

```json
{
  "phone": "081234567890",
  "message": "*TEAM ABBMA*\nKode OTP verifikasi Anda: *123456*\nBerlaku selama 5 menit."
}
```

#### Contoh Respons

<details open>
<summary>✅ <strong>200 OK</strong> — Pesan berhasil dikirim</summary>

```json
{
  "status": true,
  "message": "OTP terkirim."
}
```

</details>

<details>
<summary>⚠️ <strong>400 Bad Request</strong> — Parameter <code>phone</code> atau <code>message</code> kosong</summary>

```json
{
  "status": false,
  "message": "Phone dan message wajib diisi."
}
```

</details>

<details>
<summary>⏳ <strong>503 Service Unavailable</strong> — Socket WhatsApp belum terinisialisasi</summary>

```json
{
  "status": false,
  "message": "Gateway belum siap."
}
```

</details>

<details>
<summary>❌ <strong>500 Internal Server Error</strong> — Terjadi kegagalan saat mengirim pesan</summary>

```json
{
  "status": false,
  "error": "Pesan detail error dari Baileys/Node.js"
}
```

</details>

#### Contoh Pemanggilan Endpoint

**cURL (Linux/macOS/Git Bash):**
```bash
curl -X POST http://localhost:3000/api/send-otp \
  -H "Content-Type: application/json" \
  -d '{
    "phone": "081234567890",
    "message": "Kode OTP KampSewa Anda adalah *482910*"
  }'
```

**PowerShell (Windows):**
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/send-otp" `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"phone":"081234567890","message":"Kode OTP KampSewa Anda adalah *482910*"}'
```

**Laravel HTTP Client (seperti pada `marketplace-kampsewa-web`):**
```php
use Illuminate\Support\Facades\Http;

$response = Http::timeout(10)->post('http://localhost:3000/api/send-otp', [
    'phone'   => $nomorTujuan,
    'message' => $message,
]);
```

---

## 🚀 Panduan Instalasi & Menjalankan

### Prasyarat Sistem

- **Node.js `>= 20.0.0`** *(diwajibkan oleh `@whiskeysockets/baileys` v7 via `engine-requirements.js`)*
- **NPM**
- Akun **WhatsApp** aktif pada ponsel untuk menautkan perangkat (*Pairing Code*)

### Langkah Instalasi

1. **Clone repositori:**
   ```bash
   git clone https://github.com/dersterngreifer/marketplace-kampsewa-wa-gateway.git
   cd marketplace-kampsewa-wa-gateway
   ```

2. **Install dependensi:**
   ```bash
   npm install
   ```

3. **Jalankan server gateway:**
   ```bash
   node server.js
   ```

### Penautan Perangkat Pertama Kali (*First-Time Pairing*)

Saat pertama kali dijalankan (ketika folder `session_auth/` belum memiliki sesi terdaftar):

1. Terminal akan menampilkan:
   ```text
   Server API berjalan di http://localhost:3000
   ```
2. Setelah **3 detik**, terminal akan meminta nomor WhatsApp pengirim:
   ```text
   Masukkan nomor WhatsApp Anda (contoh: 08123456789 atau 628123456789):
   ```
3. Ketik nomor WhatsApp Anda lalu tekan `Enter`. Server akan menampilkan kode pairing:
   ```text
   =======================================
   KODE PAIRING ANDA: XXXXXXXX
   =======================================
   Buka WA di HP > Perangkat Tertaut > Tautkan Perangkat > Tautkan dengan nomor telepon saja.
   ```
4. Buka aplikasi **WhatsApp** di ponsel Anda:
   - Masuk ke **Perangkat Tertaut** (*Linked Devices*)
   - Ketuk **Tautkan Perangkat** (*Link a Device*)
   - Pilih **Tautkan dengan nomor telepon saja** (*Link with phone number instead*)
   - Masukkan kode pairing yang tampil di terminal.
5. Jika berhasil, terminal menampilkan konfirmasi:
   ```text
   WhatsApp Gateway SIAP! Terhubung ke WhatsApp.
   ```
   Sesi akan tersimpan otomatis di `session_auth/`. Pada run berikutnya, server langsung terhubung tanpa meminta kode pairing lagi.

---

## 🔒 Keamanan & Catatan Operasional

> [!IMPORTANT]
> **Jangan pernah mengunggah atau melakukan commit folder `session_auth/` ke repositori publik.** Folder ini berisi kredensial aktif sesi WhatsApp Anda (sudah dikecualikan secara default di [`.gitignore`](.gitignore)).

> [!WARNING]
> Layanan ini berjalan pada `http://localhost:3000` tanpa lapisan autentikasi API key/CORS dan memang ditujukan untuk **komunikasi internal server-to-server** (misalnya dipanggil oleh backend Laravel di host/jaringan privat yang sama). Jika ingin mengekspos gateway ke jaringan publik, tambahkan middleware autentikasi token dan batasi akses melalui firewall/reverse proxy.

---

## 🩹 Pemecahan Masalah

| Masalah | Penyebab Umum | Solusi |
|---|---|---|
| **`npm install` gagal dengan error versi Node** | Versi Node.js di bawah v20 (`Baileys v7` mewajibkan `>= 20.0.0`) | Perbarui Node.js ke versi **20 LTS** atau lebih baru (`node -v`). |
| **Ingin ganti nomor WA / sesi `loggedOut`** | Perangkat ditolak atau di-unlink dari HP (`DisconnectReason.loggedOut`) | Hentikan server (`Ctrl + C`), hapus folder `session_auth/`, lalu jalankan `node server.js` untuk pairing ulang. |
| **API membalas `503 Gateway belum siap.`** | Request masuk sebelum instance socket Baileys terbentuk (`sock === null`) | Tunggu beberapa saat hingga proses startup selesai dan log `WhatsApp Gateway SIAP! Terhubung ke WhatsApp.` tampil di terminal. |
| **Gagal mendapatkan Pairing Code** | Nomor tidak valid, koneksi internet terganggu, atau timeout | Pastikan nomor WA aktif & format benar, lalu restart server (`node server.js`). |
| **Port `3000` sudah dipakai aplikasi lain** | Ada proses lain yang berjalan di port `3000` | Hentikan proses tersebut atau ubah nilai `const PORT = 3000;` di [`server.js`](server.js). |

---

## 💡 Rekomendasi Pengaturan GitHub Repository

Untuk mempercantik halaman repositori di GitHub:

- **About / Description:**
  > `💬 KampSewa WhatsApp Gateway — Layanan HTTP API pengiriman OTP WhatsApp berbasis Node.js, Express 5 & Baileys untuk ekosistem Marketplace KampSewa.`
- **Topics:**
  `whatsapp-gateway` · `baileys` · `nodejs` · `express` · `otp-service` · `whatsapp-api` · `kampsewa` · `esm`

---

## 📄 Lisensi & Atribusi

Proyek ini merupakan bagian dari ekosistem **Marketplace KampSewa** yang dikembangkan oleh **[Agung Kurniawan](https://github.com/dersterngreifer)** bersama **@ABBMA TEAM** untuk keperluan pembelajaran dan portofolio non-komersial.

<p align="center">
  <sub>Dibuat dengan ❤️ oleh <a href="https://github.com/dersterngreifer">Agung Kurniawan</a> &amp; <strong>@ABBMA TEAM</strong> untuk ekosistem Marketplace KampSewa 🏕️</sub>
</p>
