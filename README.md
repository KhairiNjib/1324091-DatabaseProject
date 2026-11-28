# Sistem Invoice CV Kanthi Harum

Aplikasi web sederhana untuk mengelola data customer, produk, dan invoice. Proyek ini dibuat menggunakan PHP dan MariaDB, dengan Docker Compose untuk menjalankan aplikasi dan database secara lokal.

## Fitur

- Dashboard ringkasan jumlah customer, produk, dan invoice.
- CRUD data customer dan produk.
- Membuat dan mengubah invoice serta detail produk.
- Melihat dan mencetak invoice.

## Teknologi

- PHP 8.2 dengan Apache dan ekstensi `mysqli`
- MariaDB 10.11
- HTML, CSS, JavaScript, dan aset Bootstrap
- Docker Compose

## Struktur data

Database `dbinvoice1` memiliki empat tabel:

| Tabel | Kolom utama |
|---|---|
| `customer` | `customer_id` (PK), `customer_name`, `address`, `city`, `phone` |
| `invoice` | `invoice_id` (PK), `customer_id` (FK, UNIQUE), `invoice_date`, `no_pr`, `no_po`, `payment` |
| `invoice_detail` | `product_id` (FK, UNIQUE), `invoice_id` (FK, UNIQUE), `quantity`, `extension` |
| `product` | `product_id` (PK), `description`, `price`, `unit` |

Relasi menghubungkan customer ke invoice, invoice ke detail invoice, serta product ke detail invoice.

Indeks unik pada dump saat ini membatasi satu invoice per customer, satu detail per invoice, dan satu pemakaian setiap produk di seluruh invoice. Tabel `invoice_detail` tidak memiliki primary key yang dideklarasikan.

## Menjalankan aplikasi

Pastikan Docker Desktop (atau Docker Engine dengan plugin Compose) sudah aktif. Dari direktori utama proyek, jalankan:

```bash
docker compose up --build
```

Buka [http://localhost:8080](http://localhost:8080). Untuk menghentikan layanan, tekan `Ctrl+C`, atau jalankan `docker compose down`.

Compose memakai nilai kredensial lokal bawaan. Untuk menggantinya, buat file `.env` di direktori utama:

```dotenv
MARIADB_USER=invoice_app
MARIADB_PASSWORD=ganti_dengan_password_lokal
MARIADB_ROOT_PASSWORD=ganti_dengan_password_root
```

Database `dbinvoice1` dan data contoh dibuat dari `Aplikasi/dbinvoice1.sql` saat volume database pertama kali diinisialisasi. Perubahan pada file SQL tidak diterapkan otomatis ke database yang sudah ada. **Menghapus volume database akan menghapus seluruh data**; lakukan hanya jika memang ingin membuat ulang database kosong dari dump.

## Struktur proyek

```text
.
├── Aplikasi/
│   ├── customer/          # Halaman pengelolaan customer
│   ├── product/           # Halaman pengelolaan produk
│   ├── invoice-sampel/    # Invoice, detail invoice, dan cetak invoice
│   ├── dbinvoice1.sql     # Skema dan data awal
│   ├── koneksi.php        # Koneksi mysqli melalui environment variable
│   ├── index.php          # Halaman awal
│   └── home.php           # Dashboard
├── docker-compose.yml
├── Laporan BasisData_RasyaKhairi3.docx
└── Praktik_SA03_091_Rasya khairi Najib.pdf
```

## Catatan

- Fitur login/register saat ini berupa halaman antarmuka; autentikasi dan sesi pengguna belum diterapkan. Jangan gunakan aplikasi ini untuk data atau akses produksi.
- Folder invoice bernama `invoice-sampel`, tetapi beberapa tautan navigasi mengarah ke folder `invoice` yang tidak tersedia. Halaman invoice dapat dibuka langsung melalui `http://localhost:8080/invoice-sampel/invoicelihat.php`.
- Dependensi tampilan tertentu dimuat dari CDN, sehingga memerlukan koneksi internet saat membuka halaman.
- Belum ada test otomatis yang disertakan.
