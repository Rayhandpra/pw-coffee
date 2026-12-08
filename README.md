# PW Coffee — Website Menu (v3, tampilan 3D)

Website menu untuk **PW COFFEE** (Semarang): HTML + CSS + JavaScript biasa, tanpa framework dan tanpa build.

## Isi folder

```
pw-coffee-v3/
├── index.html      → seluruh halaman (CSS, JS, dan data menu ada di dalamnya)
├── README.md       → file ini
└── img/            → gambar cup, thumbnail, dan logo
```

> Folder `img/` **wajib ikut di-upload**. Kalau tidak, gambar tidak muncul.

## Fitur

- **Menu 3D** untuk Matcha Series, Ice Coffee, dan Non Coffee (23 rasa): satu layar penuh per minuman, tulisan besar di belakang cup, bahan melayang (daun, es batu 3D, biji kopi, dll.), warna latar berubah per rasa. Ganti rasa dengan tombol panah, thumbnail, geser/tarik layar, atau tombol keyboard ← →.
- **Daftar menu lengkap** (57 item, 8 kategori): filter Semua/Minuman/Makanan, chip kategori, pencarian, tanda *Habis*.
- **Detail menu**: ketuk baris menu mana pun untuk melihat deskripsi, bahan, dan tingkat rasa (Manis/Kuat/Creamy). Tombol *Lihat di 3D* muncul untuk minuman yang punya adegan 3D.
- Status **Buka/Tutup** otomatis (WIB), jam buka 15.00–23.00.
- Harga ditulis dalam **K**: angka `20` berarti Rp20.000 (ada penjelasannya di halaman).
- Logo PW Coffee memakai versi **asli hitam putih** (`img/logo-pw-96.png`, `img/logo-pw-360.png`) dan tidak diubah warnanya.

## Data dummy (sementara)

Karena belum ada foto, hal-hal ini **masih dummy**:

- Gambar cup 23 minuman 3D dibuat dari foto cup **Vanilla Latte** yang diwarnai ulang sesuai nama dan bahannya.
- Deskripsi, bahan, dan tingkat rasa di setiap menu adalah contoh yang dibuat serealistis mungkin.
- Foto asli yang sudah ada: **Kopi Tubruk** dan **Nasi Goreng Special**. Menu lain memakai gambar/placeholder sementara.

## Cara mengubah isi

Semuanya ada di `index.html` (cari nama variabelnya dengan Ctrl+F):

| Yang diubah | Cari |
|---|---|
| Harga, nama menu, ketersediaan (habis) | `const MENU` |
| Deskripsi, bahan, rasa | `const DETAIL` |
| Warna/bahan melayang tiap rasa 3D | `const SCENE` |
| Jam buka | `OPEN` dan `CLOSE` |

### Mengganti dengan foto asli

1. Siapkan foto cup **tanpa background** (PNG/WebP transparan).
2. Ubah nama menjadi huruf kecil, spasi jadi `-`. Contoh: `Brown Sugar` → `brown-sugar`.
3. Simpan sebagai `img/cup-brown-sugar.webp` (besar, ±560 px) dan `img/th-brown-sugar.webp` (thumbnail, ±120 px).
4. Tambahkan nama menunya ke daftar `HAS_IMG` di `index.html`.
5. Push ulang (langkah di bawah).

## Deploy (sama seperti tugas CV)

1. Buat repository GitHub **Public**, upload `index.html`, `README.md`, dan folder `img/`.
2. Di Vercel: *Add New Project* → pilih repository tadi → *Deploy* (tanpa pengaturan tambahan, ini situs statis).

### Update setelah ada perubahan

```
git add .
git commit -m "update menu"
git push
```

Vercel akan otomatis deploy ulang.

## Catatan

- Font (Google Fonts) butuh internet; kalau gagal dimuat, tampilan memakai font cadangan.
- Animasi otomatis berkurang bila perangkat memakai pengaturan *reduce motion*.
