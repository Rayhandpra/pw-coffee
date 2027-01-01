# PW Coffee — Website Menu (v3.15, tampilan 3D)

Website menu untuk **PW COFFEE** (Semarang): HTML + CSS + JavaScript biasa, tanpa framework dan tanpa build.

## Peran website ini

Website ini adalah **etalase menu dan info kafe**, bukan tempat memesan.

1. **Melihat menu** (3D + daftar lengkap), di **tablet depan kasir** maupun dari HP sebelum datang. Cocok untuk bio Instagram dan Google Maps.
2. **Cara pesan**: tablet di depan kasir menampilkan website ini. Pelanggan melihat dan memilih menu di tablet, lalu menyebutkan pesanannya langsung ke kasir. Tidak ada QR meja.
3. **Info kafe**: jam buka **Selasa–Minggu 10.00–23.00 WIB (Senin tutup)**, alamat, tombol Google Maps dan Instagram.

Website tidak memproses pesanan atau pembayaran, jadi tidak perlu server atau database.

## Isi folder

```
pw-coffee-v3/
├── index.html      → seluruh halaman (CSS, JS, dan data menu ada di dalamnya)
├── README.md       → file ini
└── img/            → foto cup, thumbnail, logo, dan img/pwc/ (foto bahan PW Chicken)
```

> Folder `img/` **wajib ikut di-upload**. Kalau tidak, gambar tidak muncul.

## Fitur

- **Menu 3D** untuk Matcha Series, Ice Coffee, dan Non Coffee (21 rasa): satu layar penuh per minuman dengan cup asli PW Coffee, tulisan besar di belakang cup, bahan melayang berupa gambar realistis yang besar dan berlapis (depan kabur, tengah tajam, belakang samar: biji kopi, daun, cokelat, karamel, lemon, leci, krim, cipratan cairan, dan lainnya), warna latar pekat, dan **latar berbeda sesuai karakter menu** (kebun zen untuk matcha, sarang madu untuk honey, daun palem untuk kelapa/aren, gelombang untuk sea salt, awan untuk vanilla cloud, matahari terbenam untuk thai tea, dan lainnya). Ganti rasa dengan panah, thumbnail, geser/tarik layar, atau tombol keyboard ← →. **Transisi antar menu pelan dan halus (sekitar 1,8 detik)**: cup dan bahan keluar bertahap, latar berganti tanpa kedip, lalu cup dan bahan baru masuk satu per satu. Kalau pengunjung menekan berkali-kali dengan cepat, kliknya diantrekan, jadi gerakan tidak patah-patah.
- **Intro logo PW Coffee** saat web pertama kali dibuka (misalnya saat tablet kasir pertama dibuka): logo asli hitam putih, lalu layar terbuka menuju menu 3D. **Intro tidak menutup sendiri**: pengunjung harus menekan tombol "Lihat Menu". Muncul sekali per sesi. Untuk melihatnya lagi, tambahkan `?intro` di akhir alamat web.
- **Jam buka** di bagian Kunjungi Kami dibuat sederhana: lencana Sedang buka/tutup, jam buka dan tutup besar, bilah satu hari penuh, hitung mundur, dan tanda buka setiap hari.
- **PW Chicken** (ayam boneless crispy): bagian khusus dengan warna cerah dan menggugah selera. Slide layar penuh per saus (Paket Original), lalu poster per paket yang miring 3D, kartu pilihan saus, dan daftar ala carte. Bahan melayangnya memakai foto bahan dari Drive pemilik kafe. Detail di bagian *Perubahan v3.12* dan *v3.13*.
- **Daftar menu lengkap** (53 item, 8 kategori): filter Semua/Minuman/Makanan, chip kategori, pencarian, tanda *Habis*.
- **Detail menu**: ketuk baris menu untuk melihat deskripsi, bahan, dan tingkat rasa. Tombol *Lihat di 3D* muncul untuk minuman yang punya adegan 3D.
- **Cara Pesan**: tiga langkah (lihat menu di tablet, pilih menu favorit, pesan ke kasir).
- Status **Buka/Tutup** otomatis (WIB).
- Semua harga dalam **K (000)**, ditulis kecil di daftar menu.
- Logo PW Coffee memakai versi **asli hitam putih** (`img/logo-pw-96.png`, `img/logo-pw-360.png`), tidak diubah warnanya.

## Foto menu

**Sudah memakai foto asli** (dari folder *Menu PW Coffee* di Google Drive, background dihapus):

| Menu di website | Foto |
|---|---|
| Ice Matcha Latte | Matcha Latte Cup with PW Coffee Branding |
| Matcha Caramel Milk | Iced Matcha Caramel Latte |
| Coconut Matcha Latte | Coconut Matcha Latte by PW Coffee |
| Matcha Honey Latte | PW Coffee Honey Matcha Latte |
| Coffee Latte | PW Coffee Iced Latte Product Shot |
| Brown Sugar | PW Coffee Brown Sugar Milk Delight |
| Butterscotch | Iced Butterscotch PW Coffee Product Shot |
| Vanilla Latte | Iced Vanilla Latte with PW Coffee Branding |
| Americano | Iced Americano PW Coffee Cup |
| Coconut Latte | Coconut Latte Product Showcase |
| Pandan Latte | Iced Pandan Latte Product Shot |
| Sea Salt Caramel | Caramel Iced Latte with PW Coffee Logo |
| Vanilla Cloud | Iced Caramel Latte with PW Coffee Logo |
| Creamy Aren | Creamy aren |
| Ice Chocolate | PW Coffee Iced Chocolate |
| Ice Thai Tea | Iced Thai Tea with PW Coffee Branding |

Kopi Tubruk dan Nasi Goreng Special juga memakai foto asli. Mulai v3.5, semua foto cup memakai foto yang sudah kamu hapus latarnya sendiri di Drive (file berawalan angka 1 sampai 20), dipasang apa adanya sesuai namanya, jadi tidak ada lagi tebakan.

**Dihapus di v3.3**: Matcha Palm Sugar, Ice Matcha Mint Milk, Matcha Tiramisu Creamy, Matcha Pink Strawberry.

**Dihapus di v3.5**: Beef Black Pepper Rice dan Beef BBQ Rice (tidak ada menu sapi). Mahkota dan semua gambar cipratan (splash) di belakang cup juga dihapus.

**Elemen melayang (v3.6)**: semua bahan di sekitar cup (biji kopi, daun matcha, lemon, leci, kelapa, karamel, madu, cokelat, vanila, dan lainnya) memakai foto asli dari Drive-mu. Latar putihnya dipotong otomatis jadi transparan dan hasilnya ada di `img/el/` (44 file). Mau ganti salah satu? Taruh PNG transparan dengan nama file yang sama di folder itu.

**Menu baru v3.4**: Iced Tea (5K, sebelumnya bernama Es Teh) dan Le Minerale (5K, foto botol asli tanpa logo PW Coffee). Foto asli juga sudah dipasang untuk Matcha Cocoa Brown, Lemon Tea, dan Lychee Tea, jadi semua menu 3D sekarang memakai foto asli. Deskripsi, bahan, dan tingkat rasa semua menu juga masih contoh.

## Cara mengubah isi

Semuanya ada di `index.html` (cari dengan Ctrl+F):

| Yang diubah | Cari |
|---|---|
| Harga, nama menu, ketersediaan (habis) | `const MENU` |
| Deskripsi, bahan, rasa | `const DETAIL` |
| Warna, kata raksasa, bahan melayang, gaya latar tiap rasa 3D | `const SCENE` |
| Jam buka | `OPEN` dan `CLOSE` |
| PW Chicken: slide saus (warna, kata raksasa, bahan melayang, foto) | `const PWS` |
| PW Chicken: poster paket (harga, isi paket, warna, foto) | `const PWC` |
| Teks Cara Pesan | `id="cara"` |

**Penting:** daftar menu dan harga di website dan di sistem kasir harus sama. Setiap ada perubahan harga atau menu habis, ubah di keduanya.

### Mengganti / menukar foto

1. Siapkan foto cup **tanpa background** (PNG/WebP transparan, tinggi ±900 px).
2. Nama menu huruf kecil, spasi jadi `-`. Contoh: `Brown Sugar` → `brown-sugar`.
3. Simpan sebagai `img/cup-brown-sugar.webp` (besar) dan `img/th-brown-sugar.webp` (thumbnail, tinggi ±150 px). Untuk menukar dua menu, tukar nama file keduanya.
4. Push ulang.

## Deploy (sama seperti tugas CV)

1. Buat repository GitHub **Public**, upload `index.html`, `README.md`, dan folder `img/`.
2. Di Vercel: *Add New Project* → pilih repository tadi → *Deploy* (situs statis, tanpa pengaturan tambahan).

Update setelah ada perubahan:

```
git add .
git commit -m "update menu"
git push
```

## Catatan

- Font (Google Fonts) butuh internet; kalau gagal, tampilan memakai font cadangan.
- Animasi berkurang otomatis bila perangkat memakai pengaturan *reduce motion*.

**Perubahan v3.7**
- Es batu 3D dihapus dari semua menu.
- "Es Teh" diganti nama menjadi **Iced Tea** (harga tetap 5K). File fotonya sekarang `cup-iced-tea.webp` dan `th-iced-tea.webp`. File lama `cup-es-teh.webp` dan `th-es-teh.webp` boleh dihapus di GitHub.
- Le Minerale dan Iced Tea tidak lagi memakai lemon. Di sekitar Le Minerale hanya ada daun mint dan daun berembun. Di sekitar Iced Tea ada daun teh, mint, dan gula batu cokelat. Lemon tetap dipakai di menu Lemon Tea.
- Transisi saat ganti menu diperlambat dan dibuat sangat halus. Kalau terasa terlalu lambat atau terlalu cepat, atur `T_OUT` (waktu keluar) dan `T_IN` (waktu masuk) di bagian skrip pada `index.html`, satuannya milidetik.

**Perubahan v3.8**
- Kalimat "Selamat datang! Lihat menu kami dulu, lalu pesan lewat QR di mejamu." di intro dihapus. Intro sekarang hanya logo, nama, dan tombol "Lihat Menu".
- Semua tulisan soal QR meja dan QRIS dihapus. Bagian **Cara Pesan**, catatan di atas Daftar Menu, dan catatan di jendela detail menu sekarang menjelaskan alur baru: lihat dan pilih di tablet depan kasir, lalu pesan langsung ke kasir.
- **Bahan** semua menu Matcha Series dan Ice Coffee (termasuk Lemon Tea, Lychee Tea, Thai Tea, Ice Chocolate, Jahe Susu, Jahe Madu, Wedang Uwuh) diganti sesuai daftar dari pemilik kafe. Deskripsi singkat yang bertentangan dengan bahan ikut disesuaikan. Menu yang belum ada di daftar (Matcha Cocoa Brown, Coconut Latte, Pandan Latte, Iced Tea, Le Minerale) masih memakai data contoh. Tingkat rasa (manis, kuat, creamy) semua menu juga masih contoh.
- Potongan gambar bahan di tampilan 3D dirapikan ulang: sisa bayangan putih/abu di tepi gula batu, butterscotch, caramel, cokelat, kakao, tongkat madu, teh hitam, dan vanila dibuang. Bayangan di bawah lemon, irisan lemon, dan krim dibuang. Polong vanila sekarang utuh bersama bunganya. Hasilnya diperiksa di latar gelap, hijau, dan terang.
- Teks di footer disederhanakan: di pojok kanan bawah sekarang tertulis "Harga dalam ribuan (K)".

**Perubahan v3.9**
- Urutan halaman: Menu 3D → Minuman (daftar + harga) → **PW Chicken** → Makanan & Cemilan → Cara Pesan → Kunjungi Kami. Menu navigasi dan footer ikut diperbarui.
- Bagian baru **PW Chicken**: foto Paket Jumbo (piring tetap ada, tanpa latar), 4 paket (Original 20, Promo 20, Special 27, Jumbo 34), pilihan saus (Blackpepper, Keju, Hot Lava, Sambal Matah, Mentai; tambah saus +3), dan ala carte. Isinya ada di `body.html` (cari `id="pwchicken"`).
- Foto: `img/pwc-jumbo.webp`. Paket lain belum punya foto.
- Daftar Minuman dan Makanan sekarang terpisah, masing-masing dengan pencarian dan filter kategori sendiri.

**Perubahan v3.10**
- Jam buka: **Selasa–Minggu 10.00–23.00 WIB, Senin tutup.** Lencana di atas, kartu jam, dan judul Kunjungi Kami ikut berubah. Pada hari Senin lencana menjadi "Libur hari ini · buka Selasa 10.00". Hari libur diatur di `app.js` (`CLOSED_DAY`, 1 = Senin).
- Latar bagian PW Chicken diganti ke hijau alpukat–cokelat dengan aksen karamel, senada dengan bagian lain.
- Huruf K di harga PW Chicken dihapus. Keterangan "Harga dalam ribuan (K)" tetap ada di daftar dan footer.
- Foto Paket Jumbo diganti dengan versi tanpa latar buatan sendiri (`img/pwc-jumbo.webp`).

**Perubahan v3.11 — PW Chicken versi slide + poster**
- Slide layar penuh: **Paket Original dengan tiap saus** (Saus Cabai bawaan, Blackpepper, Keju, Hot Lava, Sambal Matah, Mentai). Setiap slide punya warna latar dan kata raksasa sendiri. Harga tiap slide langsung ditulis total: Saus Cabai **20**, saus lain **23** (keterangan kecil "20 + 3, paket + saus"). Ganti slide lewat tombol nama saus, panah, geser jari, atau tombol panah keyboard.
- Di bawahnya ada **poster per paket** (Original, Promo, Special, Jumbo) yang masuk bergantian dari kiri dan kanan saat discroll. Kartunya miring 3D mengikuti kursor atau jari, dan fotonya bergeser sedikit saat discroll.
- Foto Paket Jumbo (drone view tanpa latar) ada di poster Jumbo: `img/pwc-jumbo.webp`. Slide lain menampilkan "Foto segera hadir" sampai fotonya dikirim ke Claude untuk dipasang.
- Deskripsi singkat tiap saus di slide (mis. "Gurih lada hitam yang harum") masih contoh, silakan koreksi.
- Ala carte ditambah **Nasi Putih 5**.

**Perubahan v3.12 — PW Chicken dibuat jauh lebih menarik (gaya video referensi)**
- **Warna PW Chicken kini cerah dan menggugah selera**, berbeda dari bagian lain yang tetap hijau alpukat–cokelat. Ini menggantikan latar hijau–cokelat dari v3.10. Tiap saus punya warna sendiri: Saus Cabai merah, Blackpepper cokelat gelap, Keju kuning, Hot Lava merah api, Sambal Matah hijau, Mentai oranye.
- **Slide per saus**: latar penuh satu warna, kata raksasa bergaya 3D di belakang piring (piring menutupi bagian bawah hurufnya), bahan melayang yang ikut bergeser pelan (cabai, daun jeruk, lada hitam, keju, irisan bawang, serai, telur ikan), nomor besar, daftar isi paket, dan harga besar di kanan bawah (20 untuk Saus Cabai, 23 untuk saus lain, dengan keterangan kecil "20 paket + 3 saus"). Gerakkan kursor atau miringkan layar untuk melihat efek kedalamannya.
- **Poster per paket** ditata ulang: kata raksasa terlihat di atas piring, stiker harga menempel di piring, angka besar bergaris di sisi kosong, dan kartu miring 3D mengikuti kursor. Tampilannya otomatis menyesuaikan lebar layar (desktop, tablet, HP).
- Pita berjalan hitam bertuliskan keunggulan PW Chicken, lalu bagian gelap berisi **Tentang PW Chicken**, **Pilihan saus** (6 kartu; ketuk kartu untuk melompat ke slide saus itu), dan **Ala carte** (Ayam Crispy 15, Nasi Daun Jeruk 7, Nasi Putih 5, Telur Ceplok 5, Kerupuk 3).
- Bagian Makanan & Cemilan kini menyambung dari bagian gelap PW Chicken dengan sudut membulat.
- Huruf K tetap tidak dipakai di semua harga PW Chicken.
- **Font Anton** (Google Fonts) dipakai untuk huruf raksasa PW Chicken. Butuh internet; kalau gagal dimuat, tampilan memakai font tebal cadangan dan ukuran hurufnya tetap menyesuaikan lebar.
- Perbaikan teknis: nama kelas bahan melayang PW Chicken tidak lagi bentrok dengan bahan melayang di Menu 3D.

**Perubahan v3.13 — ejaan Blackpepper, bahan dari Drive, penjelasan ayam boneless crispy**
- **Ejaan diperbaiki: Blackpaper → Blackpepper** di semua tempat (tab saus, slide, kata raksasa BLACKPEPPER, daftar isi paket, kartu saus, dan README).
- **Bahan melayang di PW Chicken kini memakai foto bahan dari Drive-mu**, menggantikan gambar vektor buatan sebelumnya. Latar putihnya dipotong jadi transparan dan hasilnya ada di `img/pwc/` (15 file kecil, total sekitar 380 KB):
  - Saus Cabai dan Hot Lava: `cabai-merah` (cabai + bawang putih), `cabai-pasta` (cabai kering dan sambal), `cabai-minyak` (minyak cabai)
  - Blackpepper: `lada-giling` (lada hitam tumbuk), `lada-mill` (penggiling lada + butir lada), `lada-botol` (botol lada + mangkuk)
  - Keju: `keju-parut`, `keju-leleh`, `keju-saus`
  - Sambal Matah: `bawang-iris` (bawang merah), `serai`, `jeruk-nipis`
  - Mentai: `saus-krim` (saus krim kuning)
  - `daun-kari` dan `telur` tidak dipakai lagi sejak v3.14 (filenya masih ada kalau mau dipakai lagi)
- Foto yang **tidak dipakai** karena tidak ada di daftar saus: *barbecue sauce*, *bbq sauce*, *smoked paprika*, *golden butter sauce*. Foto *garlic fried* (hasil potongnya kurang rapi), *sambel matah* (mirip semangkuk sup), dan *sliced shallot lemongrass* (ada cipratan cat di latarnya) juga belum dipasang. Kalau mau saus BBQ, golden butter, atau salted egg ditambahkan ke menu, kabari saja.
- Kartu **Pilihan saus** juga memakai foto bahan: botol lada (Blackpepper), keju leleh (Keju), cabai + sambal (Hot Lava), bawang + serai + jeruk nipis (Sambal Matah), saus krim (Mentai).
- **Penjelasan ayam boneless crispy** ditambahkan di beberapa tempat: tulisan kecil di atas slide ("PW Chicken · Boneless Crispy Chicken"), kalimat di bawah judul poster, pita berjalan ("Ayam boneless crispy", "Tanpa tulang"), dan bagian **Tentang PW Chicken** (judul "Ayam boneless crispy yang renyah, nasi daun jeruk yang harum", penjelasan bahwa boneless berarti tanpa tulang, dan kartu "Boneless, tanpa tulang"). Nama menu di daftar isi paket dan ala carte tetap "Ayam crispy" supaya sama dengan menu di kasir.
- Posisi bahan melayang digeser sedikit ke bawah supaya tidak tertutup menu atas, dan daun di depan piring dikecilkan di tablet dan HP supaya tidak menutupi ayam.

**Perubahan v3.14**
- **Slide PW Chicken (bagian pertama): semua daun jeruk dihapus** dari keenam slide.
- **Slide Mentai: bulatan oranye (telur ikan) dihapus.** Sebagai gantinya ada dua mangkuk saus krim di kiri dan kanan atas, ditambah satu di kanan bawah.
- **Poster "4 paket. Semuanya kriuk." kembali memakai bahan lama** (cabai, keju, daun, bawang, lada gambar vektor). Foto bahan baru (cabai, telur, daun, dan lainnya) tidak dipakai di poster. Foto bahan baru hanya dipakai di slide saus dan kartu Pilihan saus.

**Perubahan v3.15**
- Poster paket tidak lagi memakai elemen cabai, daun, dan bawang. Yang tersisa hanya keju (Promo) dan lada (Jumbo). Poster Original dan Special kini tanpa bahan melayang.

**Perubahan v3.16**
- **Semua deskripsi PW Chicken kini memakai "boneless crispy chicken"** (sebelumnya "ayam boneless crispy"): tulisan kecil di atas slide, kalimat di bawah judul poster, judul dan paragraf "tentang", serta pita berjalan.
- **22 foto menu baru dari Google Drive dipasang** (latar putih dipotong jadi transparan): Hot Caffe Latte, Kopi Robusta, Kopi Tubruk (diganti), Hot Americano, Jahe Madu, Wedang Uwuh, Wedang Serai Lemon, Jahe Susu, Nasi Goreng Special (diganti), Nasi Goreng Hainan, Nasi Ayam Katsu, Nasi Ayam Geprek, Chicken Salted Egg, Chicken Teriyaki Rice, Mie Creamy Chicken, Mie Kuah / Goreng Special (2 foto: Goreng dan Kuah), Cheesy Fries, Sosis Kentang, Tempe Mendoan, Pisang Goreng Keju, Snack Platter, Kentang Goreng Original.
- **Foto PW Chicken dipasang**: poster Original, Promo, Special; slide Saus Cabai (memakai foto Original dengan sweet chili), Keju, dan Mentai. Tiap foto memakai file `img/pwc-<nama>.webp`.
- Perbaikan kecil: tombol "Lihat di 3D" tidak lagi muncul di menu yang tidak punya adegan 3D.
- Menambah foto menu lain: simpan sebagai `img/cup-<nama-menu>.webp` (besar) dan `img/th-<nama-menu>.webp` (kecil), nama dengan huruf kecil dan tanda hubung, lalu tambahkan nama menunya ke `HAS_IMG` di `index.html`.

**Perubahan v3.17**
- **Foto Kentang Goreng Original diganti** dengan foto baru (kentang dan saus sambal).
- **Varian saus baru: Sweet Chili** (23, +3 untuk saus), sekarang ada 7 slide saus. Foto lama di slide Cabai (ayam dengan sweet chili) dipindah ke Sweet Chili.
- **Foto baru (ayam dengan sachet sambal) dipasang di slide Saus Cabai (20) dan poster Paket Original.**
- **Semua tulisan "pesan ke kasir" dihapus**, termasuk bagian "Cara Pesan" beserta tautannya di menu atas dan footer, catatan di bawah daftar menu, dan catatan di jendela detail menu.

**Perubahan v3.18**
- **Penghapusan background dibuat ulang secara menyeluruh** untuk semua foto menu dan PW Chicken yang baru: sisa putih, abu-abu bayangan, dan tepi putih di sekitar piring, cangkir, gelas, dan poster dibuang (kantong kerupuk putih dan bibir cangkir tetap utuh). Setiap foto diperiksa di atas latar hijau gelap supaya sisa putih kelihatan.
- **Slide Saus Blackpepper (23) kini ada fotonya** (`img/pwc-blackpepper.webp`).
- **Teh Rempah (15K) kini ada fotonya** (`img/cup-teh-rempah.webp` dan `img/th-teh-rempah.webp`).

**Perubahan v3.19**
- **Menu yang habis dihapus**: Hot Butterscotch, Hot Vanilla Latte, Hot Cappuccino, Hot Mocaccino, Kunyit Asam, Pentol Kriwil.
- **Urutan menu dari harga termurah di atas** di setiap kategori (misalnya Non Coffee mulai Le Minerale lalu Iced Tea, Menu Nasi mulai Nasi Goreng Hainan, Menu Mie mulai Mie Kuah / Goreng Special, Cemilan mulai Kentang Goreng Original).

**Perubahan v3.20**
- **Foto baru dipasang**: Mie Chili Chicken, Chicken Black Pepper Rice, dan Nasi Ayam Sambal Matah (foto dari file "nasi ayam geprek.png" di Drive yang isinya sambal matah). Sekarang semua menu makanan sudah punya foto.

**Perubahan v3.21**
- **Es teh di poster Paket Promo dan Paket Special diganti** dengan foto Iced Tea dari daftar minuman (gelas PW Coffee).

**Perubahan v3.22**
- **Skala rasa (Manis, Kuat, Creamy) dihapus** dari tampilan 3D dan jendela detail menu.

**Perubahan v3.23**
- **Nama menu makanan diseragamkan ke bahasa Indonesia** (nama minuman kafe tetap istilah umum seperti Latte, Americano, Iced Tea): Nasi Goreng Spesial, Nasi Ayam Lada Hitam, Nasi Ayam Teriyaki, Nasi Ayam Telur Asin, Mie Kuah / Goreng Spesial, Mie Ayam Cabai, Mie Ayam Creamy, Kentang Goreng Keju, Cemilan Campur. Catatan "Cup Large only" menjadi "Hanya ukuran Large". Nama file foto tidak berubah.

**Perubahan v3.24**: seluruh isi menu (nama menu, kategori, deskripsi, bahan, paket/saus/a la carte PW Chicken) kini satu bahasa: Inggris. Menu khas seperti Wedang Uwuh, Tempe Mendoan, Creamy Aren tetap. Hanya index.html yang berubah.

**Perubahan v3.25**: nama menu dikembalikan ke nama lama (campuran Indonesia/Inggris); jam buka: Selasa–Minggu 10.00–23.00, Senin 10.00–17.00 WIB (status buka & jam melingkar ikut); badge Best Seller (bintang emas) di daftar menu, detail, 3D, dan poster Promo Pack. Hanya index.html yang berubah.

**Perubahan v3.26**: foto Wedang Uwuh diganti dengan foto Wedang Serai Lemon (daftar, detail). Hanya index.html yang berubah.

**Perubahan v3.27**: seluruh teks PW Chicken (paket, saus, ala carte, poster, slide) dikembalikan ke bahasa Indonesia asli. Hanya index.html yang berubah.

**Perubahan v3.28**: daftar Best Seller diperbarui: Nasi Goreng Special menggantikan Nasi Ayam Katsu; ditambah Vanilla Cloud dan Paket Jumbo (Paket Promo tetap). Hanya index.html yang berubah.

**Perubahan v3.29**: keterangan paket PW Chicken memakai "Ayam PW" (Jumbo: "Ayam PW double"), termasuk Ala carte (Ayam PW 15). Hanya index.html yang berubah.

**Perubahan v3.30** — Semua keterangan dan daftar bahan menu kini berbahasa Indonesia dengan deskripsi yang lebih menarik. Bahan minuman dicocokkan dengan kartu resep barista, bahan makanan dan cemilan dicocokkan dengan foto menu. Label 'Ingredients' menjadi 'Bahan', 'Price' menjadi 'Harga', 'Large only' menjadi 'Hanya ukuran Large'.

**Perubahan v3.31** — Whipped cream kini tercantum di tiga menu sesuai resep barista: Sea Salt Caramel, Vanilla Cloud, dan Creamy Aren. Deskripsi Wedang Uwuh disesuaikan dengan fotonya.

**Perubahan v3.32** — Foto Wedang Uwuh diganti dengan foto asli (img/cup-wedang-uwuh.webp dan img/th-wedang-uwuh.webp), dan deskripsinya disesuaikan lagi.

**Perubahan v3.33** — Slide saus Hot Lava dan Sambal Matah kini memakai foto asli (img/pwc-hotlava.webp dan img/pwc-matah.webp), dengan background sudah dipotong.

**Perubahan v3.34** — Typo diperbaiki: 'Hot Caffe Latte' menjadi 'Hot Coffee Latte'. Foto tetap sama.

**Perubahan v3.35**: jam buka kini setiap hari 10.00 – 23.00 WIB (Senin tidak lagi tutup 17.00). Diubah di status buka, jam melingkar, bagian Kunjungi Kami, dan data SEO.

**Perubahan v3.36**: deskripsi Google dan pratinjau link juga memakai jam baru (setiap hari 10.00–23.00 WIB).

**Cara mengganti bahan melayang PW Chicken**
1. Siapkan foto bahan dengan latar putih (atau sudah transparan). Potong latarnya lalu simpan sebagai `.webp` di `img/pwc/`, misalnya `cabai-baru.webp`.
2. Di `index.html` cari `const PWIMG` dan tambahkan `'cabai-baru':[lebar,tinggi]` (ukuran piksel fotonya).
3. Pakai namanya di daftar `fl` pada slide (`const PWS`) atau poster (`const PWC`). Urutannya: `[nama, kiri %, atas %, lebar (vw), putar (derajat), blur, kedalaman, depan?]`. Untuk kartu saus, pakai namanya di `sc:[...]`.

**Cara memasang foto PW Chicken**
1. Foto drone view, tanpa latar, PNG transparan, persegi, piring memenuhi bingkai. Pakai sudut dan jarak yang sama untuk semua saus.
2. Simpan di folder `img/`, misalnya `pwc-saus-blackpepper.webp`.
3. Di `index.html` cari `const PWS`, lalu isi `img:'pwc-saus-blackpepper.webp'` pada saus yang sesuai. Untuk poster, cari `const PWC`.
4. Selama `img` masih kosong, slide menampilkan "Foto segera hadir". Saat ini foto sudah terpasang di 4 poster paket dan 5 slide saus (Cabai, Blackpepper, Keju, Sweet Chili, Mentai). Slide Hot Lava dan Sambal Matah masih menunggu foto.
