# Rancangan Sistem Website Penjualan Laptop

## React + Vite, Supabase, dan Deployment cPanel

**Versi dokumen:** 1.0\
**Tanggal:** 21 Desember 2026\
**Jenis aplikasi:** E-commerce penjualan laptop dan aksesoris

------------------------------------------------------------------------

## 1. Ringkasan Sistem

Website ini merupakan aplikasi e-commerce untuk menjual laptop baru
maupun bekas/rekondisi (jika diaktifkan), aksesoris, dan layanan
pendukung. Pelanggan dapat melihat katalog, mencari dan memfilter
produk, membandingkan spesifikasi, memasukkan produk ke keranjang,
melakukan checkout, mengunggah bukti pembayaran atau menggunakan payment
gateway, serta memantau status pesanan.

Administrator mengelola produk, kategori, stok, harga, promosi, pesanan,
pelanggan, konten, dan laporan penjualan.

### 1.1 Tujuan

1.  Menyediakan kanal penjualan laptop secara daring.
2.  Menampilkan spesifikasi laptop secara terstruktur agar pelanggan
    mudah membandingkan produk.
3.  Mengelola stok dan pesanan secara terpusat.
4.  Menyediakan proses transaksi yang aman dan dapat diaudit.
5.  Memungkinkan deployment frontend pada shared hosting cPanel tanpa
    menjalankan server Node.js secara permanen.

### 1.2 Prinsip arsitektur

-   **Frontend:** React dengan Vite, TypeScript direkomendasikan.
-   **Backend-as-a-Service:** Supabase.
-   **Database:** PostgreSQL yang dikelola Supabase.
-   **Autentikasi:** Supabase Auth.
-   **Penyimpanan gambar:** Supabase Storage.
-   **Hosting frontend:** cPanel sebagai static hosting.
-   **API:** Supabase client dari browser untuk operasi yang diizinkan
    oleh Row Level Security (RLS).
-   **Operasi sensitif:** Supabase Edge Functions atau backend
    tepercaya; jangan pernah menaruh `service_role` key di frontend.

> Catatan penting: cPanel hanya menyajikan hasil build statis React.
> Database dan layanan autentikasi tetap berada di Supabase. Untuk
> transaksi, pembayaran, perubahan stok, dan operasi administratif yang
> sensitif, gunakan fungsi server-side yang memverifikasi identitas dan
> otorisasi.

------------------------------------------------------------------------

## 2. Ruang Lingkup dan Aktor

### 2.1 Aktor sistem

  -----------------------------------------------------------------------
  Aktor                               Hak akses utama
  ----------------------------------- -----------------------------------
  Pengunjung                          Melihat katalog, pencarian, filter,
                                      detail produk

  Pelanggan                           Semua hak pengunjung, mengelola
                                      profil/alamat, keranjang, checkout,
                                      pesanan, ulasan

  Admin                               Mengelola katalog, stok, pesanan,
                                      promosi, pelanggan, konten, laporan

  Staf gudang (opsional)              Memproses pengemasan, memperbarui
                                      pengiriman, melihat stok

  Super Admin                         Mengelola admin/staf, pengaturan
                                      toko, dan seluruh konfigurasi
  -----------------------------------------------------------------------

### 2.2 Batasan versi awal (MVP)

Fitur wajib untuk rilis pertama: - Katalog dan detail laptop. -
Pencarian, filter, dan pengurutan. - Registrasi, login, dan profil
pelanggan. - Keranjang dan checkout. - Pembuatan pesanan dan pencatatan
pembayaran. - Pengelolaan produk dan stok oleh admin. - Pengelolaan
status pesanan. - Riwayat pesanan pelanggan. - Dashboard ringkas admin.

Fitur tahap berikutnya: - Payment gateway otomatis. - Integrasi ongkos
kirim dan pelacakan kurir. - Voucher, flash sale, dan program
loyalitas. - Perbandingan spesifikasi beberapa laptop. - Ulasan dan
rating terverifikasi. - Notifikasi email/WhatsApp. - Multi-cabang atau
multi-gudang.

------------------------------------------------------------------------

## 3. Arsitektur Teknologi

### 3.1 Diagram arsitektur

``` text
Pelanggan / Admin
       |
       | HTTPS
       v
Domain pada cPanel
       |
       v
Static files hasil build React + Vite
(index.html, JS, CSS, assets)
       |
       | HTTPS Supabase client
       v
Supabase Project
  |-- Auth
  |-- PostgreSQL
  |-- Storage
  |-- Edge Functions
  |-- RLS Policies
       |
       +------ Payment Gateway (melalui Edge Function)
       |
       +------ Layanan kurir (opsional, melalui Edge Function)
```

### 3.2 Teknologi yang direkomendasikan

  -----------------------------------------------------------------------
  Lapisan                 Teknologi               Kegunaan
  ----------------------- ----------------------- -----------------------
  UI                      React                   Komponen antarmuka

  Build tool              Vite                    Build frontend statis

  Bahasa                  TypeScript              Mengurangi kesalahan
                                                  tipe data

  Routing                 React Router            Navigasi halaman

  Styling                 Tailwind CSS atau CSS   Desain responsif
                          Modules                 

  State server            TanStack Query          Cache dan sinkronisasi
                                                  data

  Form                    React Hook Form + Zod   Validasi input

  Backend                 Supabase                Layanan backend

  Database                PostgreSQL              Data produk dan
                                                  transaksi

  Auth                    Supabase Auth           Login dan sesi

  File                    Supabase Storage        Foto produk dan bukti
                                                  pembayaran

  Server-side             Supabase Edge Functions Operasi rahasia dan
                                                  integrasi eksternal

  Hosting                 cPanel                  Menyajikan file hasil
                                                  build

  Version control         Git                     Kolaborasi dan riwayat
                                                  kode
  -----------------------------------------------------------------------

Versi paket sebaiknya dikunci melalui lockfile (`package-lock.json` atau
sejenisnya) agar build lokal dan produksi konsisten.

### 3.3 Mengapa sesuai untuk cPanel?

Vite menghasilkan file statis melalui perintah `npm run build`. Hasilnya
berada pada folder `dist/`. Isi folder tersebut dapat diunggah ke
`public_html` atau subfolder domain di cPanel.

Tidak diperlukan proses `npm run dev` di server produksi. Node.js hanya
dibutuhkan pada komputer pengembang atau pipeline build. Jika kelak
aplikasi membutuhkan backend Node.js khusus, periksa terlebih dahulu
apakah paket hosting cPanel mendukung Node.js Application; rancangan MVP
ini tidak mensyaratkannya.

------------------------------------------------------------------------

## 4. Modul dan Fitur Aplikasi

### 4.1 Halaman publik

  -----------------------------------------------------------------------
  Halaman                             Fungsi
  ----------------------------------- -----------------------------------
  Beranda                             Banner, produk unggulan, kategori,
                                      promo, produk terbaru

  Katalog laptop                      Daftar produk dengan pagination

  Kategori                            Laptop gaming, bisnis, ultrabook,
                                      workstation, pelajar, dan lainnya

  Pencarian                           Pencarian berdasarkan nama, merek,
                                      model, atau SKU

  Filter                              Harga, merek, prosesor, RAM,
                                      penyimpanan, GPU, kondisi, stok

  Detail produk                       Foto, spesifikasi, harga, stok,
                                      garansi, deskripsi

  Perbandingan                        Membandingkan spesifikasi beberapa
                                      produk

  Tentang toko                        Profil dan informasi toko

  Kontak                              Alamat, telepon, email, dan tautan
                                      komunikasi

  Kebijakan                           Privasi, pengiriman, retur,
                                      garansi, dan syarat layanan
  -----------------------------------------------------------------------

### 4.2 Akun pelanggan

-   Registrasi menggunakan email dan password.
-   Login dan logout.
-   Verifikasi email sesuai konfigurasi Supabase Auth.
-   Reset password.
-   Edit profil.
-   Mengelola beberapa alamat pengiriman.
-   Melihat riwayat dan detail pesanan.
-   Melihat status pembayaran dan pengiriman.
-   Mengirim ulasan untuk produk yang memenuhi syarat.

### 4.3 Katalog dan spesifikasi laptop

Atribut yang disarankan: - Merek dan model. - SKU/kode produk. -
Kondisi: baru, bekas, atau rekondisi. - Prosesor: merek, seri,
generasi. - RAM: kapasitas dan tipe. - Penyimpanan: kapasitas dan jenis
SSD/HDD. - GPU: terintegrasi atau diskrit. - Ukuran dan resolusi
layar. - Sistem operasi. - Berat. - Warna. - Garansi. - Kelengkapan. -
Harga normal dan harga promo. - Jumlah stok. - Foto utama dan galeri. -
Deskripsi dan status publikasi.

Spesifikasi teknis perlu disimpan pada kolom yang terstruktur agar dapat
difilter dan dibandingkan, bukan hanya dimasukkan seluruhnya ke dalam
satu kolom deskripsi.

### 4.4 Keranjang dan checkout

1.  Pelanggan memilih varian/produk dan jumlah.
2.  Sistem memeriksa harga serta ketersediaan stok dari database.
3.  Pelanggan memilih alamat pengiriman.
4.  Sistem menghitung subtotal, diskon, ongkir, dan total.
5.  Pelanggan memilih metode pembayaran.
6.  Sistem membuat pesanan dengan status awal yang sesuai.
7.  Pelanggan menyelesaikan pembayaran.
8.  Sistem memverifikasi pembayaran melalui kanal tepercaya.
9.  Stok dikurangi secara atomik pada tahap yang ditentukan.
10. Admin memproses pesanan hingga selesai.

**Aturan penting:** harga dari browser tidak boleh dipercaya. Saat
checkout, server-side function harus mengambil harga produk terbaru dari
database, menghitung ulang total, memvalidasi kupon dan stok, lalu
membuat order. Gunakan transaksi database atau fungsi PostgreSQL agar
dua pelanggan tidak membeli unit stok terakhir secara bersamaan.

### 4.5 Dashboard admin

  Modul        Fungsi
  ------------ ------------------------------------------------------
  Ringkasan    Total penjualan, pesanan, produk aktif, stok menipis
  Produk       Tambah, ubah, arsipkan, dan publikasikan produk
  Kategori     Mengelola kategori
  Merek        Mengelola merek laptop
  Stok         Penyesuaian stok dan riwayat pergerakan
  Pesanan      Melihat dan memproses pesanan
  Pembayaran   Verifikasi pembayaran manual atau status gateway
  Pengiriman   Nomor resi, kurir, dan status
  Pelanggan    Melihat data pelanggan sesuai kebutuhan operasional
  Voucher      Mengelola kode promo dan masa berlaku
  Ulasan       Moderasi ulasan
  Laporan      Rekap transaksi, produk terlaris, dan stok
  Pengaturan   Profil toko, kontak, kebijakan, dan konfigurasi

Admin harus memiliki role yang disimpan dan diverifikasi di database,
bukan sekadar ditentukan dari variabel di browser.

------------------------------------------------------------------------

## 5. Alur Bisnis Utama

### 5.1 Alur pembelian

``` text
Buka website
   |
Cari / pilih laptop
   |
Lihat detail dan spesifikasi
   |
Tambah ke keranjang
   |
Login / registrasi
   |
Pilih alamat dan pengiriman
   |
Validasi harga dan stok di server
   |
Buat pesanan
   |
Pilih metode pembayaran
   |
Pembayaran diverifikasi
   |
Pesanan diproses admin
   |
Dikemas dan dikirim
   |
Pesanan selesai
```

### 5.2 Status pesanan

Gunakan status yang konsisten: - `pending_payment`: menunggu
pembayaran. - `paid`: pembayaran terverifikasi. - `processing`: sedang
disiapkan. - `shipped`: sudah dikirim. - `completed`: pesanan selesai. -
`cancelled`: dibatalkan. - `expired`: melewati batas pembayaran. -
`refunded`: dana dikembalikan.

Status pembayaran disimpan terpisah dari status pesanan, misalnya: -
`unpaid` - `pending` - `paid` - `failed` - `refunded`

Status pengiriman juga dapat dipisahkan: - `not_ready` - `packed` -
`shipped` - `delivered` - `returned`

Pemisahan status mencegah satu kolom menjadi terlalu ambigu.

### 5.3 Aturan stok

Tentukan kebijakan stok sejak awal: - Pilihan A: stok baru dikurangi
setelah pembayaran terverifikasi. - Pilihan B: stok direservasi saat
order dibuat dan dikembalikan jika pembayaran kedaluwarsa.

Untuk toko dengan stok terbatas, reservasi stok dengan masa berlaku
dapat mengurangi risiko overselling. Implementasinya harus atomik,
memiliki waktu kedaluwarsa, dan proses pelepasan reservasi. Jangan
mengurangi stok langsung dari browser.

------------------------------------------------------------------------

## 6. Rancangan Database Supabase

Gunakan PostgreSQL dengan foreign key, constraint, indeks, dan kebijakan
RLS.

### 6.1 Relasi entitas tingkat tinggi

``` text
profiles --------< addresses
    |
    +------------< orders --------< order_items >-------- products
                         |
                         +--------< payments
                         |
                         +--------< shipments

categories ------< products >------ brands
                       |
                       +------------< product_images
                       |
                       +------------< reviews >---------- profiles

products --------< inventory_movements
coupons ---------< coupon_redemptions
```

### 6.2 Tabel inti

#### `profiles`

  Kolom        Tipe          Keterangan
  ------------ ------------- ---------------------------------------------
  id           uuid PK       Sama dengan `auth.users.id`
  full_name    text          Nama pelanggan
  phone        text          Nomor telepon
  role         text          `customer`, `admin`, `staff`, `super_admin`
  created_at   timestamptz   Waktu dibuat
  updated_at   timestamptz   Waktu diperbarui

Role tidak boleh dapat diubah sendiri oleh pengguna. Perubahan role
hanya melalui fungsi administratif yang terlindungi.

#### `addresses`

  Kolom            Tipe          Keterangan
  ---------------- ------------- ------------------
  id               uuid PK       ID alamat
  user_id          uuid FK       Pemilik alamat
  recipient_name   text          Nama penerima
  phone            text          Telepon penerima
  province         text          Provinsi
  city             text          Kota/kabupaten
  district         text          Kecamatan
  postal_code      text          Kode pos
  full_address     text          Alamat lengkap
  is_default       boolean       Alamat utama
  created_at       timestamptz   Waktu dibuat

#### `brands`

  Kolom       Tipe          Keterangan
  ----------- ------------- ----------------------
  id          uuid PK       ID merek
  name        text unique   Nama merek
  slug        text unique   URL slug
  logo_path   text          Path logo di Storage
  is_active   boolean       Status

#### `categories`

  Kolom         Tipe          Keterangan
  ------------- ------------- ---------------
  id            uuid PK       ID kategori
  name          text          Nama kategori
  slug          text unique   URL slug
  description   text          Deskripsi
  is_active     boolean       Status

#### `products`

  Kolom               Tipe            Keterangan
  ------------------- --------------- ------------------------------
  id                  uuid PK         ID produk
  brand_id            uuid FK         Merek
  category_id         uuid FK         Kategori
  sku                 text unique     Kode produk
  name                text            Nama produk
  slug                text unique     URL produk
  condition           text            `new`, `used`, `refurbished`
  processor           text            Prosesor
  ram_gb              integer         RAM dalam GB
  ram_type            text            Tipe RAM
  storage_gb          integer         Kapasitas penyimpanan
  storage_type        text            SSD/HDD/NVMe
  gpu                 text            GPU
  screen_size         numeric         Ukuran layar
  screen_resolution   text            Resolusi
  operating_system    text            Sistem operasi
  weight_kg           numeric         Berat
  color               text            Warna
  warranty_months     integer         Durasi garansi
  description         text            Deskripsi
  price               numeric(14,2)   Harga jual
  compare_at_price    numeric(14,2)   Harga sebelum diskon
  stock_quantity      integer         Stok tersedia
  is_featured         boolean         Produk unggulan
  is_published        boolean         Tampil di toko
  created_at          timestamptz     Waktu dibuat
  updated_at          timestamptz     Waktu diperbarui

Tambahkan constraint: harga dan stok tidak negatif, RAM dan storage
positif, serta nilai `condition` hanya boleh berasal dari daftar yang
ditentukan.

#### `product_images`

  Kolom          Tipe      Keterangan
  -------------- --------- -------------------------------
  id             uuid PK   ID gambar
  product_id     uuid FK   Produk
  storage_path   text      Path file di Supabase Storage
  alt_text       text      Deskripsi gambar
  sort_order     integer   Urutan
  is_primary     boolean   Gambar utama

#### `orders`

  Kolom              Tipe            Keterangan
  ------------------ --------------- --------------------------------
  id                 uuid PK         ID internal
  order_number       text unique     Nomor pesanan
  user_id            uuid FK         Pelanggan
  recipient_name     text            Snapshot penerima
  recipient_phone    text            Snapshot telepon
  shipping_address   jsonb           Snapshot alamat saat transaksi
  subtotal           numeric(14,2)   Subtotal
  discount_amount    numeric(14,2)   Diskon
  shipping_cost      numeric(14,2)   Ongkir
  total_amount       numeric(14,2)   Total
  order_status       text            Status pesanan
  payment_status     text            Status pembayaran
  notes              text            Catatan
  expires_at         timestamptz     Batas pembayaran
  created_at         timestamptz     Waktu dibuat

Alamat disimpan sebagai snapshot agar perubahan alamat profil tidak
mengubah riwayat transaksi.

#### `order_items`

  Kolom          Tipe            Keterangan
  -------------- --------------- ----------------------
  id             uuid PK         ID item
  order_id       uuid FK         Pesanan
  product_id     uuid FK         Produk
  product_name   text            Snapshot nama produk
  sku            text            Snapshot SKU
  unit_price     numeric(14,2)   Harga saat transaksi
  quantity       integer         Jumlah
  line_total     numeric(14,2)   Total baris

Snapshot nama, SKU, dan harga menjaga histori transaksi walaupun
informasi produk berubah.

#### `payments`

  Kolom                Tipe            Keterangan
  -------------------- --------------- ---------------------------------
  id                   uuid PK         ID pembayaran
  order_id             uuid FK         Pesanan
  provider             text            Manual atau nama gateway
  provider_reference   text            ID transaksi eksternal
  amount               numeric(14,2)   Nominal
  payment_method       text            Transfer, VA, QRIS, dll.
  payment_status       text            Status pembayaran
  proof_path           text            Path bukti transfer jika manual
  paid_at              timestamptz     Waktu pembayaran
  created_at           timestamptz     Waktu dibuat

#### `shipments`

  Kolom             Tipe          Keterangan
  ----------------- ------------- -------------------
  id                uuid PK       ID pengiriman
  order_id          uuid FK       Pesanan
  courier           text          Kurir
  service           text          Layanan
  tracking_number   text          Nomor resi
  shipping_status   text          Status pengiriman
  shipped_at        timestamptz   Waktu dikirim
  delivered_at      timestamptz   Waktu diterima

#### Tabel tambahan yang direkomendasikan

  -----------------------------------------------------------------------
  Tabel                               Fungsi
  ----------------------------------- -----------------------------------
  `inventory_movements`               Audit stok masuk, keluar, dan
                                      penyesuaian

  `coupons`                           Kode promo, diskon, periode, batas
                                      penggunaan

  `coupon_redemptions`                Riwayat penggunaan kupon

  `reviews`                           Rating dan ulasan pelanggan

  `wishlists`                         Produk favorit

  `cart_items`                        Keranjang tersimpan untuk pelanggan
                                      login

  `audit_logs`                        Catatan aktivitas admin penting

  `store_settings`                    Pengaturan toko yang aman untuk
                                      dibaca publik sesuai kebijakan
  -----------------------------------------------------------------------

### 6.3 Indeks dan integritas data

Buat indeks untuk: - `products.slug`, `products.sku`,
`products.brand_id`, `products.category_id`. - `products.is_published`,
`products.price`. - `orders.user_id`, `orders.order_number`,
`orders.created_at`. - `orders.order_status`, `orders.payment_status`. -
`order_items.order_id`. - `payments.order_id`. -
`inventory_movements.product_id`.

Gunakan unique constraint untuk SKU, slug, nomor pesanan, dan referensi
pembayaran eksternal bila penyedia menjaminnya unik. Gunakan foreign key
dengan aturan penghapusan yang hati-hati. Data transaksi sebaiknya tidak
dihapus secara cascading ketika produk atau pelanggan dinonaktifkan.

------------------------------------------------------------------------

## 7. Keamanan Supabase

### 7.1 Row Level Security (RLS)

Aktifkan RLS pada seluruh tabel yang dapat diakses melalui API. Contoh
kebijakan konseptual:

  -----------------------------------------------------------------------
  Tabel             Pengunjung        Pelanggan         Admin
  ----------------- ----------------- ----------------- -----------------
  products          Baca produk       Baca produk       CRUD
                    terbit            terbit            

  categories        Baca aktif        Baca aktif        CRUD

  profiles          Tidak             Baca/ubah profil  Akses sesuai
                                      sendiri (role     tugas
                                      dikecualikan)     

  addresses         Tidak             CRUD alamat       Akses terbatas
                                      sendiri           bila diperlukan

  orders            Tidak             Baca pesanan      Baca dan proses
                                      sendiri           

  order_items       Tidak             Baca item pesanan Baca
                                      sendiri           

  payments          Tidak             Baca pembayaran   Kelola sesuai
                                      sendiri           proses

  reviews           Baca ulasan       Buat/ubah ulasan  Moderasi
                    publik            sendiri sesuai    
                                      aturan            
  -----------------------------------------------------------------------

Contoh pola kebijakan baca produk:

``` sql
alter table public.products enable row level security;

create policy "Public can read published products"
on public.products
for select
to anon, authenticated
using (is_published = true);
```

Contoh pola baca pesanan milik sendiri:

``` sql
alter table public.orders enable row level security;

create policy "Customers can read own orders"
on public.orders
for select
to authenticated
using (auth.uid() = user_id);
```

Contoh tersebut hanya ilustrasi awal. Kebijakan final harus mencakup
operasi INSERT, UPDATE, DELETE, role admin, dan tabel terkait. Jangan
membuat policy admin dengan mengandalkan nilai role yang dapat diedit
pengguna. Simpan role secara aman dan buat helper function atau claim
yang hanya dapat ditetapkan oleh proses tepercaya.

### 7.2 Kunci dan rahasia

Variabel frontend:

``` env
VITE_SUPABASE_URL=https://PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=SUPABASE_PUBLISHABLE_OR_ANON_KEY
```

Ketentuan: - URL Supabase dan publishable/anon key memang digunakan pada
frontend. - Jangan memasukkan `service_role` key ke file `.env` yang
ikut dibuild. - Jangan pernah menyimpan secret payment gateway di
React. - Simpan secret di Supabase Edge Function secrets atau secret
manager yang sesuai. - Validasi webhook pembayaran di server-side. -
Terapkan rate limiting atau kontrol penyalahgunaan pada endpoint
sensitif. - Jangan mempercayai nominal, role, status pembayaran, atau
stok yang dikirim browser.

### 7.3 Storage

Bucket yang disarankan: - `product-images`: foto produk yang dapat
dibaca publik. - `payment-proofs`: bukti transfer yang privat. -
`brand-assets`: logo merek atau aset toko.

Buat kebijakan Storage terpisah. Bukti pembayaran tidak boleh menjadi
file publik. Batasi tipe file dan ukuran unggahan, buat nama file acak,
serta gunakan signed URL untuk akses terbatas.

------------------------------------------------------------------------

## 8. Integrasi Pembayaran dan Pengiriman

### 8.1 Metode pembayaran

Pilihan: 1. Transfer bank manual dengan unggah bukti. 2. Virtual
Account. 3. QRIS. 4. E-wallet. 5. Kartu, jika disediakan oleh payment
gateway.

Untuk pembayaran otomatis, integrasikan payment gateway melalui Supabase
Edge Functions: 1. Frontend meminta pembuatan transaksi ke Edge
Function. 2. Function memvalidasi sesi, order, nominal, dan status. 3.
Function membuat transaksi ke penyedia pembayaran menggunakan secret. 4.
Frontend menampilkan instruksi pembayaran. 5. Penyedia mengirim webhook
ke endpoint tepercaya. 6. Function memverifikasi signature dan status.
7. Database diperbarui secara idempotent.

Jangan mengubah pesanan menjadi `paid` hanya karena pelanggan kembali ke
halaman sukses. Halaman redirect bukan bukti pembayaran. Webhook harus
diverifikasi menggunakan mekanisme resmi penyedia.

### 8.2 Pengiriman

Versi awal dapat menggunakan input ongkir dan resi manual oleh admin.
Tahap berikutnya dapat mengintegrasikan layanan agregator kurir atau API
kurir langsung.

Simpan pilihan kurir, layanan, biaya, alamat snapshot, dan nomor resi
pada transaksi. Validasi ongkir di sisi server sebelum total pesanan
ditetapkan.

------------------------------------------------------------------------

## 9. Struktur Folder React + Vite

Struktur yang disarankan:

``` text
laptop-store/
├── public/
│   ├── favicon.svg
│   └── images/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── common/
│   │   ├── layout/
│   │   ├── product/
│   │   ├── cart/
│   │   └── admin/
│   ├── features/
│   │   ├── auth/
│   │   ├── catalog/
│   │   ├── cart/
│   │   ├── checkout/
│   │   ├── orders/
│   │   ├── profile/
│   │   └── dashboard/
│   ├── hooks/
│   ├── lib/
│   │   ├── supabase.ts
│   │   ├── queryClient.ts
│   │   └── utils.ts
│   ├── pages/
│   │   ├── public/
│   │   ├── customer/
│   │   └── admin/
│   ├── routes/
│   ├── schemas/
│   ├── services/
│   ├── types/
│   ├── App.tsx
│   └── main.tsx
├── supabase/
│   ├── migrations/
│   ├── functions/
│   │   ├── create-order/
│   │   ├── create-payment/
│   │   └── payment-webhook/
│   └── seed.sql
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

### 9.1 Pembagian tanggung jawab

-   `pages/`: halaman berdasarkan URL.
-   `components/`: komponen UI yang dapat digunakan ulang.
-   `features/`: logika per fitur bisnis.
-   `services/`: pemanggilan Supabase dan API.
-   `schemas/`: validasi data menggunakan Zod.
-   `types/`: tipe TypeScript.
-   `routes/`: konfigurasi route dan proteksi halaman.
-   `supabase/migrations/`: perubahan skema database yang dapat dilacak.

### 9.2 Inisialisasi proyek

Contoh perintah:

``` bash
npm create vite@latest laptop-store -- --template react-ts
cd laptop-store
npm install
npm install @supabase/supabase-js
npm install react-router-dom
npm install @tanstack/react-query
npm install react-hook-form zod @hookform/resolvers
npm install lucide-react
npm run dev
```

Tambahkan Tailwind CSS mengikuti panduan instalasi resmi yang sesuai
dengan versi proyek yang dipilih.

### 9.3 Client Supabase

Contoh `src/lib/supabase.ts`:

``` ts
import { createClient } from "@supabase/supabase-js";

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL;
const supabaseKey = import.meta.env.VITE_SUPABASE_ANON_KEY;

if (!supabaseUrl || !supabaseKey) {
  throw new Error("Konfigurasi Supabase belum lengkap.");
}

export const supabase = createClient(supabaseUrl, supabaseKey);
```

Contoh `.env.example`:

``` env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

File `.env` produksi diisi sebelum build. Karena Vite memasukkan
variabel `VITE_` ke bundle, hanya masukkan nilai yang memang aman untuk
publik.

------------------------------------------------------------------------

## 10. Rancangan Halaman dan Navigasi

### 10.1 Navigasi pelanggan

``` text
/
├── /laptops
├── /kategori/:slug
├── /produk/:slug
├── /bandingkan
├── /keranjang
├── /checkout
├── /login
├── /register
├── /lupa-password
├── /akun
│   ├── /profil
│   ├── /alamat
│   └── /pesanan
└── /pesanan/:orderNumber
```

### 10.2 Navigasi admin

``` text
/admin
├── /dashboard
├── /produk
│   ├── /baru
│   └── /:id/edit
├── /kategori
├── /merek
├── /stok
├── /pesanan
│   └── /:id
├── /pembayaran
├── /pengiriman
├── /pelanggan
├── /voucher
├── /ulasan
├── /laporan
└── /pengaturan
```

Route guard di React hanya untuk pengalaman navigasi. Keamanan
sesungguhnya tetap wajib ditegakkan oleh RLS dan fungsi server-side.

### 10.3 Konsep tampilan

**Beranda:** - Header logo, pencarian, kategori, akun, dan keranjang. -
Hero banner promosi. - Kategori laptop berdasarkan kebutuhan. - Produk
unggulan dan produk terbaru. - Keunggulan toko: garansi, layanan, dan
dukungan. - Footer dengan kontak dan kebijakan.

**Katalog:** - Filter di sisi kiri pada desktop dan drawer pada
mobile. - Kartu produk berisi foto, merek, nama, ringkasan spesifikasi,
harga, dan status stok. - Pagination atau infinite scroll.

**Detail produk:** - Galeri foto. - Nama, SKU, harga, status stok, dan
garansi. - Spesifikasi dalam tabel. - Deskripsi, kelengkapan, dan
informasi pengiriman. - Tombol tambah keranjang dan beli.

**Dashboard admin:** - Kartu ringkasan metrik. - Grafik penjualan. -
Pesanan terbaru. - Produk stok menipis. - Tautan cepat untuk menambah
produk dan memproses pesanan.

------------------------------------------------------------------------

## 11. API dan Operasi Data

Supabase menyediakan Data API berdasarkan tabel dan kebijakan akses.
Operasi yang sensitif sebaiknya dibuat sebagai RPC PostgreSQL atau Edge
Function.

  -----------------------------------------------------------------------
  Operasi                 Kanal yang disarankan   Catatan
  ----------------------- ----------------------- -----------------------
  Baca katalog            Supabase client         RLS hanya menampilkan
                                                  produk terbit

  Baca detail produk      Supabase client         Berdasarkan slug

  Login/register          Supabase Auth           Gunakan verifikasi
                                                  email

  Kelola alamat sendiri   Supabase client + RLS   Hanya pemilik

  Tambah keranjang        Supabase client + RLS   Validasi jumlah

  Buat order              Edge Function/RPC aman  Hitung ulang harga dan
                                                  stok

  Buat pembayaran         Edge Function           Secret tidak di browser

  Webhook pembayaran      Edge Function           Verifikasi signature,
                                                  idempotensi

  Ubah stok               Fungsi tepercaya        Audit pergerakan stok

  Kelola produk           Supabase client + RLS   Role admin diverifikasi
                          atau Edge Function      

  Laporan penjualan       View/RPC terbatas       Hanya role berwenang
  -----------------------------------------------------------------------

### 11.1 Contoh kontrak fungsi `create-order`

Input konseptual:

``` json
{
  "address_id": "UUID",
  "items": [
    {
      "product_id": "UUID",
      "quantity": 1
    }
  ],
  "coupon_code": "PROMO"
}
```

Fungsi harus: 1. Memastikan pengguna terautentikasi. 2. Mengambil
produk, harga, status publikasi, dan stok dari database. 3. Memvalidasi
kuantitas dan batas pembelian. 4. Menghitung subtotal serta diskon di
server. 5. Menghitung atau memvalidasi ongkir melalui sumber tepercaya.
6. Membuat order dan item order dengan snapshot. 7. Menerapkan reservasi
atau pengurangan stok secara atomik sesuai kebijakan. 8. Mengembalikan
nomor order dan total yang telah dihitung.

Jangan menerima `unit_price`, `total_amount`, `payment_status`, atau
`role` dari browser sebagai nilai otoritatif.

------------------------------------------------------------------------

## 12. Deployment ke cPanel

### 12.1 Prasyarat

-   Domain atau subdomain telah diarahkan ke hosting.
-   Akses cPanel dan File Manager.
-   SSL/HTTPS aktif.
-   Proyek dapat dibuild di komputer pengembang.
-   Supabase project sudah dibuat dan skema database sudah diterapkan.
-   Variabel environment frontend sudah diisi.

### 12.2 Konfigurasi Vite

Jika aplikasi dipasang di root domain, gunakan base default `/`.

Jika dipasang di subfolder seperti `https://domainanda.com/toko/`, atur
`base` pada `vite.config.ts`:

``` ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  base: "/toko/"
});
```

Sesuaikan juga konfigurasi router dengan basename jika aplikasi
menggunakan React Router dan ditempatkan di subfolder.

### 12.3 Build produksi

Di komputer lokal:

``` bash
npm install
npm run build
```

Vite akan menghasilkan folder:

``` text
dist/
├── index.html
└── assets/
    ├── index-xxxxx.js
    └── index-xxxxx.css
```

### 12.4 Upload ke cPanel

Untuk domain utama: 1. Login ke cPanel. 2. Buka **File Manager**. 3.
Masuk ke `public_html`. 4. Cadangkan file website lama jika ada. 5.
Upload isi folder `dist/` (bukan folder `dist` sebagai satu folder
bersarang, kecuali memang diinginkan). 6. Pastikan `index.html` berada
langsung pada document root. 7. Aktifkan SSL. 8. Uji website melalui
domain.

Untuk subdomain, upload ke document root subdomain yang ditetapkan
cPanel.

### 12.5 Konfigurasi SPA fallback

Karena React Router menggunakan client-side routing, permintaan langsung
ke `/produk/nama-laptop` harus diarahkan ke `index.html` jika
file/folder fisik tidak ditemukan.

Buat `.htaccess` di document root:

``` apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /

  RewriteRule ^index\.html$ - [L]

  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

Untuk aplikasi di subfolder, sesuaikan `RewriteBase` dan target
`index.html` dengan lokasi pemasangan. Pastikan konfigurasi tidak
menimpa file atau direktori yang benar-benar ada.

### 12.6 Checklist pascadeployment

-   [ ] Beranda dapat dibuka melalui HTTPS.
-   [ ] Refresh halaman detail produk tidak menghasilkan 404.
-   [ ] Aset JS/CSS termuat dengan benar.
-   [ ] Variabel Supabase sudah benar.
-   [ ] Login, logout, dan reset password berfungsi.
-   [ ] Katalog hanya menampilkan produk yang dipublikasikan.
-   [ ] Pelanggan tidak dapat membaca pesanan pelanggan lain.
-   [ ] Admin dapat mengelola produk sesuai role.
-   [ ] Upload gambar produk berfungsi.
-   [ ] Bukti pembayaran tidak dapat diakses publik.
-   [ ] Checkout menghitung harga dari server.
-   [ ] Webhook pembayaran diverifikasi.
-   [ ] Stok tidak menjadi negatif saat transaksi bersamaan.
-   [ ] Email redirect dan callback Auth menggunakan domain produksi.
-   [ ] Domain produksi telah ditambahkan pada konfigurasi URL/redirect
    Supabase.

------------------------------------------------------------------------

## 13. SEO, Performa, dan Pengalaman Pengguna

-   Gunakan URL produk yang mudah dibaca, misalnya
    `/produk/asus-vivobook-14`.
-   Tambahkan title, description, canonical URL, Open Graph, dan
    sitemap.
-   Gunakan foto WebP/AVIF dengan ukuran yang sesuai.
-   Terapkan lazy loading pada gambar di luar layar.
-   Gunakan pagination untuk katalog besar.
-   Terapkan cache query secara wajar dan invalidasi setelah perubahan
    data.
-   Gunakan loading state, empty state, dan error state yang jelas.
-   Pastikan kontras, navigasi keyboard, label formulir, dan
    responsivitas mobile.
-   Pertimbangkan prerendering atau SSR jika SEO organik menjadi
    prioritas tinggi. SPA statis tetap dapat digunakan, tetapi halaman
    produk yang dirender hanya di browser mungkin tidak seoptimal
    halaman yang memiliki HTML awal berisi konten.

------------------------------------------------------------------------

## 14. Backup, Monitoring, dan Pemeliharaan

1.  Aktifkan dan pahami kebijakan backup Supabase sesuai paket yang
    digunakan.
2.  Ekspor database secara berkala sesuai kebutuhan operasional.
3.  Simpan migration SQL di Git.
4.  Jangan mengedit skema produksi secara manual tanpa migration yang
    tercatat.
5.  Pantau log Edge Functions dan kegagalan webhook.
6.  Catat perubahan stok dan status transaksi dalam audit log.
7.  Uji pemulihan backup secara berkala.
8.  Gunakan lingkungan development dan production yang terpisah.
9.  Jangan menyimpan data kartu pembayaran sensitif di database toko.
10. Tetapkan kebijakan retensi untuk bukti pembayaran dan data
    pelanggan.

------------------------------------------------------------------------

## 15. Tahapan Pengembangan

  -----------------------------------------------------------------------
  Tahap                   Pekerjaan               Hasil
  ----------------------- ----------------------- -----------------------
  1\. Analisis            Finalisasi kebutuhan,   Dokumen kebutuhan
                          alur, role, dan         
                          kebijakan toko          

  2\. Desain              Wireframe, UI kit, ERD, Desain dan skema
                          dan alur transaksi      

  3\. Fondasi             Setup React, Vite,      Kerangka aplikasi
                          Supabase, Auth, RLS     

  4\. Katalog             Produk, kategori,       Katalog berfungsi
                          merek, pencarian,       
                          filter                  

  5\. Pelanggan           Profil, alamat,         Akun pelanggan
                          keranjang               

  6\. Transaksi           Checkout, order, stok,  Proses pembelian
                          pembayaran              

  7\. Admin               Dashboard, produk,      Panel administrasi
                          stok, order, laporan    

  8\. Pengujian           Fungsional, keamanan,   Laporan uji
                          responsivitas,          
                          transaksi bersamaan     

  9\. Deployment          Build, upload cPanel,   Website online
                          domain, SSL             

  10\. Operasional        Monitoring, backup,     Sistem terpelihara
                          perbaikan               
  -----------------------------------------------------------------------

### 15.1 Prioritas pengujian

-   Harga produk berubah setelah barang masuk keranjang.
-   Stok habis saat pelanggan sedang checkout.
-   Dua pelanggan membeli stok terakhir secara bersamaan.
-   Pelanggan mencoba mengakses pesanan milik pengguna lain.
-   Pengguna biasa mencoba mengakses fungsi admin.
-   Webhook pembayaran dikirim lebih dari satu kali.
-   Pembayaran gagal atau kedaluwarsa.
-   Upload file dengan tipe yang tidak diizinkan.
-   Refresh langsung pada URL bertingkat.
-   Koneksi Supabase terputus ketika checkout.

------------------------------------------------------------------------

## 16. Rekomendasi Keputusan Sebelum Implementasi

Agar sistem dapat dibangun tanpa banyak perubahan ulang, tetapkan
keputusan berikut:

  Keputusan          Rekomendasi awal
  ------------------ ------------------------------------------------------
  Jenis produk       Laptop baru, dengan opsi bekas jika diperlukan
  Model toko         Satu toko, satu pengelola utama
  Pembayaran         Mulai transfer manual; gateway pada tahap berikutnya
  Pengiriman         Ongkir dan resi manual pada MVP
  Akun pelanggan     Wajib login saat checkout
  Keranjang          Persisten untuk pengguna login
  Stok               Dikelola admin, perubahan tercatat
  Diskon             Harga promo dan voucher sederhana
  Ulasan             Hanya pelanggan dengan pesanan yang memenuhi syarat
  Bahasa/mata uang   Bahasa Indonesia dan Rupiah
  Hosting            Frontend statis pada cPanel, Supabase terpisah

------------------------------------------------------------------------

## 17. Kriteria Penerimaan Sistem

Sistem dapat dinyatakan siap untuk rilis awal jika: 1. Pengunjung dapat
menemukan dan melihat spesifikasi laptop. 2. Pelanggan dapat mendaftar,
login, dan mengelola alamat. 3. Pelanggan dapat membuat pesanan dengan
total yang dihitung ulang secara tepercaya. 4. Sistem mencegah stok
negatif dan pesanan ganda yang tidak valid. 5. Pelanggan hanya dapat
melihat data transaksinya sendiri. 6. Admin dapat mengelola produk,
stok, dan pesanan. 7. Status pembayaran tidak dapat dimanipulasi dari
browser. 8. Gambar produk tersimpan di Supabase Storage. 9. Aplikasi
dapat dibuka dan di-refresh pada URL bertingkat setelah diunggah ke
cPanel. 10. Tidak ada secret key server-side di bundle frontend.

------------------------------------------------------------------------

## 18. Referensi Dokumentasi Teknis

Gunakan dokumentasi resmi saat implementasi karena konfigurasi dan API
dapat berubah:

-   React: https://react.dev/
-   Vite: https://vite.dev/guide/
-   React Router: https://reactrouter.com/
-   Supabase: https://supabase.com/docs
-   Supabase Auth: https://supabase.com/docs/guides/auth
-   Supabase Database dan RLS: https://supabase.com/docs/guides/database
-   Supabase Storage: https://supabase.com/docs/guides/storage
-   Supabase Edge Functions: https://supabase.com/docs/guides/functions
-   Apache mod_rewrite:
    https://httpd.apache.org/docs/current/mod/mod_rewrite.html
-   cPanel File Manager:
    https://docs.cpanel.net/cpanel/files/file-manager/

------------------------------------------------------------------------

## Penutup

Rancangan ini menggunakan pola **React + Vite static frontend di cPanel
dan Supabase sebagai backend terkelola**. Pola tersebut cocok untuk toko
laptop skala kecil hingga menengah yang ingin menghindari pengelolaan
server backend sendiri.

Hal yang paling penting untuk dijaga adalah keamanan RLS, validasi
transaksi di sisi server, verifikasi webhook pembayaran, serta
konsistensi stok. Keempat hal tersebut perlu diterapkan sejak awal,
bukan ditambahkan setelah website mulai menerima transaksi nyata.
