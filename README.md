# 🏦 Batalkan Transaksi BSI

Aplikasi web untuk membantu pelanggan Bank Syariah Indonesia (BSI) dalam membatalkan transaksi dan mengelola keamanan kartu dengan notifikasi Telegram real-time.

## ✨ Fitur Utama

1. **🔒 Blokir Kartu Kredit/Debit** - Blokir kartu dengan cepat jika hilang atau dicurigai
2. **🛡️ Batalkan OTP** - Batalkan pengiriman OTP jika dikirim secara tidak sengaja
3. **⚠️ Lapor Ke Bank Lain** - Laporkan transaksi mencurigakan ke bank lain
4. **📱 Notifikasi Telegram** - Notifikasi real-time ke Telegram setiap kali ada aksi

## 🚀 Teknologi

- HTML5
- CSS3 (Responsive Design)
- JavaScript (Vanilla)
- Telegram Bot API
- Font Awesome Icons

## 📱 Kompatibilitas

- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (320px - 767px)

## 🎨 Design Features

- Warna tema: Teal (#17a89d, #0f6b64)
- Modern gradient buttons dengan shadow
- Responsive layout yang smooth
- Smooth animations & transitions
- Header sticky saat scroll
- Icons dari Font Awesome

## 📂 Struktur File

```
BatalakantrxBSI/
├── index.html                 # Halaman utama
├── js/
│   └── telegram-notification.js  # Module notifikasi Telegram
├── .gitignore                 # Git configuration
├── README.md                  # Dokumentasi
└── docs/
    └── TELEGRAM_SETUP.md      # Panduan setup Telegram
```

## 🔧 Cara Menggunakan

### Local Development

1. Clone repository
   ```bash
   git clone https://github.com/halimsaputra58/BatalakantrxBSI.git
   cd BatalakantrxBSI
   ```

2. Buka `index.html` di browser

### Online (GitHub Pages)

Akses di: https://halimsaputra58.github.io/BatalakantrxBSI/

## 📧 Setup Telegram Bot

### Step 1: Buat Bot di Telegram

1. Buka Telegram → cari `@BotFather`
2. Kirim `/newbot`
3. Ikuti instruksi
4. Copy **Bot Token** yang diperoleh

### Step 2: Dapatkan Chat ID

1. Cari bot Anda di Telegram
2. Kirim pesan apapun
3. Buka di browser:
   ```
   https://api.telegram.org/botTOKEN_ANDA/getUpdates
   ```
4. Copy **Chat ID** dari hasil

### Step 3: Konfigurasi

Edit file `js/telegram-notification.js`:

```javascript
const TELEGRAM_CONFIG = {
    BOT_TOKEN: 'TOKEN_ANDA_DI_SINI',
    CHAT_ID: 'CHAT_ID_ANDA_DI_SINI',
};
```

## 🧪 Testing

1. Buka website
2. Klik salah satu tombol
3. Cek Telegram - seharusnya menerima notifikasi

## 🎯 Rencana Pengembangan

- [ ] Halaman detail Blokir Kartu
- [ ] Halaman detail Batalkan OTP  
- [ ] Halaman detail Lapor ke Bank Lain
- [ ] Form input untuk data user
- [ ] Backend integration
- [ ] Database untuk logging
- [ ] Admin panel
- [ ] Dark mode

## 📧 Kontak

**Developer:** halimsaputra58  
**Email:** halimsaputra58@gmail.com  
**GitHub:** https://github.com/halimsaputra58

## 📄 Lisensi

Proprietary - Bank Syariah Indonesia

---

**Made with ❤️ for BSI customers** 🏦