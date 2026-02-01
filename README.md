# Sweet Dreams Pastry

Website landing page untuk usaha pastry dengan tema pixel art retro 2000s.

## 🎮 Fitur

- **Pixel Art Design**: Tema retro dengan font pixel (Press Start 2P, VT323)
- **Responsive**: Menggunakan Flexbox untuk layout yang responsif
- **Interactive**: Animasi bounce, float, dan hover effects
- **Dark Theme**: Background gelap dengan neon pink & blue accents
- **Order Form**: Form pemesanan dengan validasi

## 🎨 Color Palette

- **Background**: #1A1A2E (dark navy)
- **Pink**: #FF6B9D (neon pink)
- **Blue**: #6BB5FF (neon blue)
- **Purple**: #B86BFF
- **Yellow**: #FFE66B
- **Green**: #6BFFB8

## 📁 Struktur File

```
sweet-dreams-pastry/
├── index.html          # Halaman utama
├── css/
│   └── style.css       # Stylesheet dengan Flexbox
├── js/
│   └── script.js       # JavaScript untuk interaktivitas
└── README.md           # Dokumentasi
```

## 🚀 Cara Deploy ke GitHub Pages

### 1. Buat Repository Baru

1. Buka [GitHub](https://github.com)
2. Klik tombol **+** di pojok kanan atas → **New repository**
3. Isi **Repository name**: `sweet-dreams-pastry`
4. Pilih **Public**
5. Klik **Create repository**

### 2. Upload File

**Opsi A: Via Web Interface**
1. Di halaman repository baru, klik **"uploading an existing file"**
2. Drag & drop semua file:
   - `index.html`
   - Folder `css/` (dengan file `style.css` di dalamnya)
   - Folder `js/` (dengan file `script.js` di dalamnya)
3. Scroll ke bawah, isi commit message: "Initial commit"
4. Klik **Commit changes**

**Opsi B: Via Command Line (jika Git terinstall)**

```bash
# Clone repository (ganti USERNAME dengan username GitHub kamu)
git clone https://github.com/USERNAME/sweet-dreams-pastry.git

# Masuk ke folder
cd sweet-dreams-pastry

# Copy semua file website ke folder ini
# (index.html, css/, js/)

# Add semua file
git add .

# Commit
git commit -m "Initial commit"

# Push ke GitHub
git push origin main
```

### 3. Enable GitHub Pages

1. Di repository, klik tab **Settings**
2. Di sidebar kiri, klik **Pages**
3. Di bagian "Build and deployment":
   - **Source**: Pilih "Deploy from a branch"
   - **Branch**: Pilih `main` (atau `master`)
   - **Folder**: Pilih `/ (root)`
4. Klik **Save**

### 4. Tunggu Deploy

- Tunggu 1-2 menit
- Refresh halaman Settings → Pages
- Link live akan muncul, contoh:
  ```
  https://username.github.io/sweet-dreams-pastry
  ```

### 5. Akses Website

Buka link yang muncul di browser. Website sudah live! 🎉

## 🔧 Troubleshooting

### 404 Not Found

Jika mendapat error 404:

1. **Pastikan file index.html ada di root folder** (bukan di subfolder)
2. **Cek nama file**: Harus `index.html` (huruf kecil)
3. **Tunggu 5-10 menit**: GitHub Pages butuh waktu untuk deploy
4. **Cek Settings → Pages**: Pastikan branch sudah benar (main/master)
5. **Hard refresh**: Tekan `Ctrl + F5` atau `Cmd + Shift + R`

### CSS/JS Tidak Load

Jika styling tidak muncul:

1. **Cek path file**: Pastikan struktur folder benar:
   ```
   index.html
   css/style.css
   js/script.js
   ```

2. **Cek case sensitive**: GitHub Pages case-sensitive
   - ❌ Salah: `CSS/style.css`
   - ✅ Benar: `css/style.css`

3. **Cek di browser console** (F12 → Console) untuk error

### Gambar Tidak Muncul

Website ini menggunakan emoji sebagai placeholder. Untuk gambar nyata:

1. Upload gambar ke folder `images/`
2. Update path di HTML:
   ```html
   <img src="images/nama-gambar.jpg" alt="Deskripsi">
   ```

## 📱 Responsive Breakpoints

- **Desktop**: > 1024px
- **Tablet**: 768px - 1024px
- **Mobile**: < 768px
- **Small Mobile**: < 480px

## 🎯 Teknologi

- HTML5
- CSS3 (Flexbox)
- JavaScript (Vanilla)
- Google Fonts (Press Start 2P, VT323)

## 📝 Lisensi

© 2024 Sweet Dreams Pastry. All rights reserved.

---

**Made with 💕 & 🎮**
