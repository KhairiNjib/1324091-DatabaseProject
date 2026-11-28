# Sistem Invoice CV Kanthi Harum

Aplikasi web sederhana untuk mengelola data customer, produk, dan invoice. Proyek ini dibuat menggunakan PHP dan MariaDB, dengan Docker Compose untuk menjalankan aplikasi dan database secara lokal.

## Fitur

- Dashboard ringkasan jumlah customer, produk, dan invoice.
- CRUD data customer dan produk.
- Membuat dan mengubah invoice serta detail produk.
- Melihat dan mencetak invoice.

## Tampilan

Contoh dashboard diambil dari tangkapan layar pada laporan proyek; angka yang terlihat adalah data contoh.

![Dashboard Sistem Invoice](docs/screenshots/dashboard.png)

## Teknologi

- PHP 8.2 dengan Apache dan ekstensi `mysqli`
- MariaDB 10.11
- HTML, CSS, JavaScript, dan aset Bootstrap
- Docker Compose

## Struktur data (LRS)

LRS aplikasi terdiri dari empat tabel:

| Tabel | Kolom utama |
|---|---|
| `customer` | `customer_id` (PK), `customer_name`, `address`, `city`, `phone` |
| `invoice` | `invoice_id` (PK), `customer_id` (FK), `no_po`, `no_pr`, `payment`, `invoice_date` |
| `detail_invoice` | `invoice_id` (PK, FK), `product_id` (PK, FK), `quantity`, `no_pr`, `extension` |
| `product` | `product_id` (PK), `unit`, `description`, `price` |

`detail_invoice` memakai primary key gabungan (`invoice_id`, `product_id`) untuk mengidentifikasi baris produk pada sebuah invoice. Relasi satu-ke-banyaknya: customer → invoice, invoice → detail invoice, dan product → detail invoice.

![LRS Sistem Invoice CV Kanthi Harum](docs/data-model.svg)

**Perbedaan implementasi:** LRS ini mengikuti diagram yang diberikan. SQL yang dijalankan Compose (`Aplikasi/dbinvoice1.sql`) belum sama: tabelnya bernama `invoice_detail`, tidak memiliki kolom `no_pr` pada tabel detail, dan indeks `UNIQUE` membatasi satu invoice per customer serta satu detail per invoice/produk. Perlu menyelaraskan SQL dengan LRS sebelum mengandalkan relasi satu-ke-banyak yang digambarkan.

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
├── docs/
│   ├── data-model.svg      # Diagram LRS yang diberikan
│   └── screenshots/       # Tangkapan layar GUI untuk README
├── docker-compose.yml
├── Laporan BasisData_RasyaKhairi3.docx
└── Praktik_SA03_091_Rasya khairi Najib.pdf
```

## Catatan

- Fitur login/register saat ini berupa halaman antarmuka; autentikasi dan sesi pengguna belum diterapkan. Jangan gunakan aplikasi ini untuk data atau akses produksi.
- Folder invoice bernama `invoice-sampel`, tetapi beberapa tautan navigasi mengarah ke folder `invoice` yang tidak tersedia. Halaman invoice dapat dibuka langsung melalui `http://localhost:8080/invoice-sampel/invoicelihat.php`.
- Indeks unik pada dump database saat ini membatasi satu invoice per customer, satu detail per invoice, dan satu pemakaian setiap produk di seluruh detail invoice. Tinjau skema sebelum memakai data nyata atau membutuhkan banyak baris produk per invoice.
- Dependensi tampilan tertentu dimuat dari CDN, sehingga memerlukan koneksi internet saat membuka halaman.
- Belum ada test otomatis yang disertakan.
