# Laravel Master Template - Universitas Sultan Ageng Tirtayasa

<div align="center">

![Laravel](https://img.shields.io/badge/Laravel-8.x-red?style=flat-square&logo=laravel)
![PHP](https://img.shields.io/badge/PHP-7.3%2B%20|%208.0%2B-blue?style=flat-square&logo=php)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Untirta](https://img.shields.io/badge/Made%20by-UPATIK%20Untirta-orange?style=flat-square)

</div>

<br>

Template Laravel yang lengkap dengan sistem manajemen pengguna, role-based access control (RBAC), dan berbagai fitur standar untuk memulai pengembangan aplikasi web dengan cepat.

> **Dikembangkan oleh Unit Pelaksana Teknis Teknologi Informasi dan Komunikasi (UPATIK)**
> 
> **Universitas Sultan Ageng Tirtayasa (Untirta) - Banten, Indonesia** 🇮🇩

<br>

## 📋 Fitur Utama

- ✅ **Sistem Autentikasi** - Login, register, dan password reset
- ✅ **Manajemen Pengguna** - CRUD lengkap untuk pengguna
- ✅ **Manajemen Grup** - Sistem grup untuk pengguna
- ✅ **Manajemen Unit Kerja** - Sistem unit kerja organisasi
- ✅ **Manajemen Menu** - Sistem menu dinamis dengan hierarki
- ✅ **Manajemen Akses (Action)** - Kontrol akses berbasis action
- ✅ **RBAC (Role-Based Access Control)** - Sistem kontrol akses berbasis role
- ✅ **UI Modern** - AdminLTE 3, Bootstrap 5, Font Awesome 6
- ✅ **DataTables** - Tabel interaktif dengan fitur lengkap
- ✅ **Contoh CRUD** - Template CRUD untuk berbagai relasi database
- ✅ **Laravel Sanctum** - API authentication ready

## 🛠️ Teknologi yang Digunakan

### Backend
- **Laravel 8.x** - PHP Framework
- **PHP 7.3+ atau 8.0+** - Bahasa pemrograman
- **MySQL/MariaDB** - Database
- **PostgreSQL** - Database

### Frontend
- **AdminLTE 3** - Admin dashboard template
- **Bootstrap 5** - CSS Framework
- **Font Awesome 6** - Icon library
- **DataTables** - Advanced table plugin
- **jQuery** - JavaScript library
- **Summernote** - WYSIWYG editor
- **SweetAlert** - Beautiful alert dialogs
- **Alpine.js** - Lightweight JS framework

### Package PHP
- `laravel/sanctum` - API authentication
- `laravelcollective/html` - Form builder
- `yajra/laravel-datatables-oracle` - Server-side DataTables
- `harimayco/laravel-menu` - Menu management
- `mews/captcha` - Captcha support
- `doctrine/dbal` - Database abstraction layer

## 📦 Persyaratan Sistem

- PHP >= 7.3 atau >= 8.0
- Composer
- Node.js & NPM
- MySQL/MariaDB atau database SQL lainnya
- Web server (Apache/Nginx) atau PHP built-in server

## 🚀 Instalasi

> **Note**: Template ini dikembangkan dan dikelola oleh UPATIK Untirta untuk keperluan pengembangan aplikasi web di lingkungan Universitas Sultan Ageng Tirtayasa dan dapat digunakan oleh siapa saja secara bebas.

### 1. Clone Repository

```bash
# Clone dari repository
git clone https://github.com/untirta/a-master-template-laravel.git
cd a-master-template-laravel
```

### 2. Install Dependencies

```bash
# Install PHP dependencies
composer install

# Install Node.js dependencies
npm install
```

### 3. Konfigurasi Environment

```bash
# Copy file environment
cp .env.example .env

# Generate application key
php artisan key:generate
```

Edit file `.env` dan sesuaikan konfigurasi database:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database
DB_USERNAME=username
DB_PASSWORD=password
```

### 4. Jalankan Migration dan Seeder

```bash
# Jalankan migration
php artisan migrate

# Jalankan seeder untuk data awal
php artisan db:seed
```

### 5. Compile Assets (Development)

```bash
# Development
npm run dev

# Watch mode (auto recompile)
npm run watch

# Production
npm run prod
```

### 6. Jalankan Server

```bash
# PHP built-in server
php artisan serve

# Server akan berjalan di http://localhost:8000
```

## 🔐 Login Default

Setelah menjalankan seeder, Anda dapat login dengan kredensial default:

- **Email**: admin@example.com
- **Password**: password

> **⚠️ PENTING**: Segera ubah password default setelah instalasi pertama!

## 📁 Struktur Proyek

```
a-master-template-laravel/
├── app/
│   ├── Console/           # Artisan commands
│   ├── Exceptions/        # Exception handlers
│   ├── Http/
│   │   ├── Controllers/   # Controller aplikasi
│   │   ├── Middleware/    # Middleware custom
│   │   └── Requests/      # Form request validation
│   ├── Models/            # Eloquent models
│   ├── Providers/         # Service providers
│   ├── Traits/            # Reusable traits
│   └── View/              # View components
├── config/                # Konfigurasi aplikasi
├── database/
│   ├── factories/         # Model factories
│   ├── migrations/        # Database migrations
│   └── seeders/           # Database seeders
├── public/                # Public assets
├── resources/
│   ├── views/             # Blade templates
│   ├── css/               # CSS files
│   └── js/                # JavaScript files
├── routes/
│   ├── api.php            # API routes
│   ├── web.php            # Web routes
│   ├── auth.php           # Authentication routes
│   ├── backoffice/        # Backoffice routes
│   └── example/           # Example CRUD routes
├── tests/                 # Test files
└── vendor/                # Composer dependencies
```

## 📚 Fitur Detail

### 1. Manajemen Pengguna

- CRUD lengkap untuk pengguna
- Relasi dengan grup dan unit kerja
- Upload foto profil
- Aktivasi/non-aktifkan pengguna

**Route**: `/backoffice/user`

### 2. Manajemen Grup

- CRUD grup pengguna
- Assign menu item ke grup
- Assign action/permission ke grup
- Assign unit kerja ke grup

**Route**: `/backoffice/group`

### 3. Manajemen Unit Kerja

- CRUD unit kerja
- Hierarki unit kerja
- Relasi dengan pengguna dan grup

**Route**: `/backoffice/work-unit`

### 4. Manajemen Menu

- CRUD menu dan menu item
- Hierarki menu (parent-child)
- Icon support
- URL routing otomatis

**Route**: `/backoffice/menu`

### 5. Manajemen Action (Permission)

- CRUD action/permission
- Kontrol akses berbasis action
- Relasi dengan grup

**Route**: `/backoffice/action`

### 6. Contoh CRUD

Template contoh untuk berbagai jenis relasi:

- **Simple CRUD** - CRUD dasar tanpa relasi
- **One to One** - Relasi one-to-one dengan primary key dan foreign key
- **One to Many** - Relasi one-to-many dengan primary key dan foreign key

**Route**: `/example/crud`, `/example/crudonetoone`, `/example/crudonetomany`

## 🎨 Customization

### Menambah Menu

Tambahkan menu melalui:
1. Database seeder (`database/seeders/MenuSeeder.php`)
2. Atau melalui interface admin di `/backoffice/menu`

### Membuat CRUD Baru

Gunakan contoh CRUD sebagai template:
1. Copy controller dari `app/Http/Controllers/Example/`
2. Copy view dari `resources/views/example/`
3. Buat route baru di `routes/`
4. Buat migration dan model baru

## 📖 Dokumentasi Tambahan

- [Laravel Documentation](https://laravel.com/docs/8.x)
- [AdminLTE Documentation](https://adminlte.io/docs/3.1/)
- [DataTables Documentation](https://datatables.net/)
- [Laravel Collective Forms](https://laravelcollective.com/docs/6.x/html)

## 🔑 Middleware

Proyek ini menggunakan beberapa middleware custom:

### 1. Permission Middleware

Middleware untuk kontrol akses berbasis permission. Digunakan untuk memastikan user memiliki akses ke route tertentu.

**File**: `app/Http/Middleware/Permission.php`

**Penggunaan**:
```php
Route::get('/dashboard', [DashboardController::class, 'index'])
    ->middleware(['auth', 'permission']);
```

### 2. PreventBackHistory Middleware

Middleware untuk mencegah user kembali ke halaman sebelumnya setelah logout atau aksi tertentu.

**File**: `app/Http/Middleware/PreventBackHistory.php`

**Penggunaan**:
```php
Route::post('/logout', [AuthenticatedSessionController::class, 'destroy'])
    ->middleware(['auth', 'prevent-back-history']);
```

### 3. Authenticate Middleware

Custom authentication middleware yang sudah dikonfigurasi.

**File**: `app/Http/Middleware/Authenticate.php`

## 🗄️ Model dan Relasi Database

### Model User (Pengguna)

**Table**: `pengguna`

**Relasi**:
- `belongsToMany` dengan `Group` (many-to-many)
- `hasOne` dengan `WorkUnit` (one-to-one)
- `belongsToMany` dengan `WorkUnit` (many-to-many)

**Primary Key**: `pengguna_id`

**Field Utama**:
- `pengguna_nama` - Nama pengguna
- `pengguna_email` - Email (untuk login)
- `pengguna_password` - Password (hashed)
- `pengguna_unit_kerja_id` - Foreign key ke unit kerja
- `pengguna_nik` - NIK
- `pengguna_nip` - NIP
- `pengguna_telp` - Nomor telepon
- `pengguna_jenis_kelamin` - Jenis kelamin
- `pengguna_agama` - Agama
- `pengguna_alamat` - Alamat

### Model Group (Grup)

**Table**: `grup`

**Relasi**:
- `belongsToMany` dengan `User` (many-to-many)
- `belongsToMany` dengan `MenuItem` (many-to-many)
- `belongsToMany` dengan `Action` (many-to-many)
- `belongsToMany` dengan `WorkUnit` (many-to-many)

### Model WorkUnit (Unit Kerja)

**Table**: `unit_kerja`

**Relasi**:
- `hasOne` dengan `User` (one-to-one)
- `belongsToMany` dengan `User` (many-to-many)
- `belongsToMany` dengan `Group` (many-to-many)

### Model Action (Aksi)

**Table**: `aksi`

**Relasi**:
- `belongsToMany` dengan `Group` (many-to-many)

Digunakan untuk kontrol akses berbasis action/permission.

### Model Menu dan MenuItem

**Table**: `menu` dan `menu_item`

Sistem menu dinamis dengan hierarki parent-child. Menu item dapat memiliki relasi dengan grup untuk kontrol akses.

## 📝 Helper Functions Detail

File `app/Helper.php` menyediakan helper functions yang berguna:

### 1. PermissionMenu()

Cek apakah user memiliki akses ke menu tertentu berdasarkan grup mereka.

```php
$menu = PermissionMenu();
```

### 2. PermissionAction($permission)

Cek apakah user memiliki akses ke action/permission tertentu.

```php
if (PermissionAction('/backoffice/user/create')) {
    // User memiliki akses
}
```

### 3. Helper Functions Lainnya

Baca file `app/Helper.php` untuk melihat semua helper functions yang tersedia.

## 🔒 Sistem Keamanan

### 1. Password Hashing

Semua password di-hash menggunakan Laravel Hash facade.

### 2. CSRF Protection

Laravel CSRF protection sudah aktif. Pastikan semua form POST menggunakan `@csrf` directive.

### 3. XSS Protection

Blade template engine secara otomatis melindungi dari XSS dengan escaping output.

### 4. SQL Injection Protection

Laravel Eloquent ORM melindungi dari SQL injection dengan prepared statements.

### 5. Authentication

Sistem autentikasi menggunakan Laravel Breeze dengan session-based authentication.

### 6. Authorization

Kontrol akses menggunakan sistem RBAC dengan middleware custom.

### Best Practices Keamanan

1. **Jangan commit file `.env`** - File environment tidak boleh di-commit ke repository
2. **Gunakan HTTPS** - Pastikan aplikasi menggunakan HTTPS di production
3. **Update dependencies** - Update package secara berkala untuk patch keamanan
4. **Validasi input** - Selalu validasi input user menggunakan Form Request
5. **Gunakan prepared statements** - Jangan gunakan raw query untuk input user
6. **Limit rate** - Gunakan rate limiting untuk API dan form submission

## ⚡ Optimasi Performa

### 1. Caching

```bash
# Cache config
php artisan config:cache

# Cache routes
php artisan route:cache

# Cache views
php artisan view:cache

# Cache semua (optimasi untuk production)
php artisan optimize
```

### 2. Database Optimization

- Gunakan index pada kolom yang sering di-query
- Gunakan eager loading untuk menghindari N+1 problem
- Gunakan pagination untuk data yang banyak

### 3. Asset Optimization

```bash
# Compile assets untuk production
npm run prod

# Minify CSS dan JS
# Sudah otomatis dilakukan oleh Laravel Mix
```

### 4. Query Optimization

```php
// Gunakan eager loading
$users = User::with('groups', 'workUnit')->get();

// Gunakan select spesifik
$users = User::select('pengguna_id', 'pengguna_nama')->get();

// Gunakan chunk untuk data besar
User::chunk(100, function ($users) {
    foreach ($users as $user) {
        // Process user
    }
});
```

## 🚢 Deployment

### 1. Persiapan Production

```bash
# Install dependencies tanpa dev packages
composer install --optimize-autoloader --no-dev

# Compile assets
npm run prod

# Optimize Laravel
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan optimize
```

### 2. Environment Production

Pastikan file `.env` production memiliki konfigurasi:

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com

# Database
DB_CONNECTION=mysql
DB_HOST=your_host
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password

# Cache
CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis

# Mail
MAIL_MAILER=smtp
MAIL_HOST=your_smtp_host
MAIL_PORT=587
MAIL_USERNAME=your_email
MAIL_PASSWORD=your_password
```

### 3. File Permissions

```bash
# Set permissions untuk storage dan cache
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache
```

### 4. Web Server Configuration

#### Apache (.htaccess sudah disediakan)

Pastikan mod_rewrite aktif:
```bash
sudo a2enmod rewrite
sudo service apache2 restart
```

#### Nginx Configuration

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /path/to/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

### 5. SSL Certificate

Gunakan Let's Encrypt untuk SSL certificate gratis:

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
```

```bash
# Install husky
npm install --save-dev husky

# Setup pre-commit
npx husky install
npx husky add .husky/pre-commit "npm run lint"
```

## 🐛 Troubleshooting

### Masalah: Error "Class not found"

**Solusi**:
```bash
# Clear dan regenerate autoload
composer dump-autoload
```

### Masalah: Error "Route not found"

**Solusi**:
```bash
# Clear route cache
php artisan route:clear
php artisan cache:clear
```

### Masalah: Error "View not found"

**Solusi**:
```bash
# Clear view cache
php artisan view:clear
```

### Masalah: Error saat migration

**Solusi**:
```bash
# Rollback migration terakhir
php artisan migrate:rollback

# Atau reset semua migration (HATI-HATI!)
php artisan migrate:reset
php artisan migrate
```

### Masalah: Assets tidak ter-load

**Solusi**:
```bash
# Recompile assets
npm run dev
# atau
npm run prod

# Clear browser cache
# Atau gunakan hard refresh (Ctrl+Shift+R)
```

### Masalah: Permission denied pada storage

**Solusi**:
```bash
# Set permissions
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache
```

### Masalah: Error "SQLSTATE[HY000] [2002] Connection refused"

**Solusi**:
1. Pastikan MySQL/MariaDB service berjalan
2. Cek konfigurasi database di `.env`
3. Pastikan host, port, username, dan password benar

### Masalah: Error "The stream or file could not be opened"

**Solusi**:
```bash
# Buat symbolic link untuk storage
php artisan storage:link

# Set permissions
chmod -R 775 storage
```

### Masalah: DataTables tidak muncul

**Solusi**:
1. Pastikan jQuery sudah di-load sebelum DataTables
2. Pastikan asset sudah di-compile
3. Cek console browser untuk error JavaScript
4. Pastikan route DataTables sudah benar

## 📊 Database Schema

### Tabel Utama

1. **pengguna** - Data pengguna
2. **grup** - Data grup/role
3. **unit_kerja** - Data unit kerja
4. **menu** - Data menu
5. **menu_item** - Data menu item
6. **aksi** - Data action/permission
7. **pengguna_grup** - Pivot table user dan grup
8. **pengguna_unit_kerja** - Pivot table user dan unit kerja
9. **grup_menu_item** - Pivot table grup dan menu item
10. **grup_aksi** - Pivot table grup dan action
11. **grup_unit_kerja** - Pivot table grup dan unit kerja

### Relasi Database

```
User (pengguna)
├── belongsToMany Group (pengguna_grup)
├── hasOne WorkUnit (pengguna_unit_kerja_id)
└── belongsToMany WorkUnit (pengguna_unit_kerja)

Group (grup)
├── belongsToMany User (pengguna_grup)
├── belongsToMany MenuItem (grup_menu_item)
├── belongsToMany Action (grup_aksi)
└── belongsToMany WorkUnit (grup_unit_kerja)

WorkUnit (unit_kerja)
├── hasOne User (pengguna_unit_kerja_id)
├── belongsToMany User (pengguna_unit_kerja)
└── belongsToMany Group (grup_unit_kerja)

MenuItem (menu_item)
├── belongsTo Menu (menu_id)
└── belongsToMany Group (grup_menu_item)

Action (aksi)
└── belongsToMany Group (grup_aksi)
```

## 📖 Contoh Penggunaan

### Membuat CRUD Baru

#### 1. Buat Migration

```bash
php artisan make:migration create_products_table
```

Edit migration:
```php
Schema::create('products', function (Blueprint $table) {
    $table->uuid('product_id')->primary();
    $table->string('product_nama');
    $table->text('product_deskripsi');
    $table->decimal('product_harga', 10, 2);
    $table->timestamps();
});
```

#### 2. Buat Model

```bash
php artisan make:model Product
```

Edit model:
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use App\Traits\TraitUuid;

class Product extends Model
{
    use TraitUuid;
    
    protected $table = 'products';
    protected $primaryKey = 'product_id';
    
    protected $fillable = [
        'product_nama',
        'product_deskripsi',
        'product_harga',
    ];
}
```

#### 3. Buat Controller

Copy dari `app/Http/Controllers/Example/CrudController.php` dan sesuaikan.

#### 4. Buat Form Request

```bash
php artisan make:request StoreProductRequest
php artisan make:request UpdateProductRequest
```

#### 5. Buat View

Copy dari `resources/views/example/crud/` dan sesuaikan.

#### 6. Buat Route

```php
// routes/web.php atau routes/backoffice/product.php
Route::resource('product', ProductController::class)
    ->middleware(['auth', 'permission']);
```

### Menggunakan DataTables

#### Di Controller:

```php
public function index()
{
    if (request()->ajax()) {
        return DataTables::of(Product::query())
            ->addColumn('action', function ($product) {
                return view('products.action', compact('product'));
            })
            ->make(true);
    }
    
    return view('products.index');
}
```

#### Di View (JavaScript):

```javascript
$(document).ready(function() {
    $('#products-table').DataTable({
        processing: true,
        serverSide: true,
        ajax: "{{ route('product.index') }}",
        columns: [
            { data: 'product_nama', name: 'product_nama' },
            { data: 'product_harga', name: 'product_harga' },
            { data: 'action', name: 'action', orderable: false, searchable: false }
        ]
    });
});
```

### Menggunakan Permission Helper

```php
// Di view Blade
@if(PermissionAction('/backoffice/user/create'))
    <a href="{{ route('user.create') }}" class="btn btn-primary">
        Tambah User
    </a>
@endif
```

### Menggunakan Menu Helper

```php
// Di view Blade
@foreach(PermissionMenu() as $menu)
    <li class="nav-item">
        <a href="{{ $menu->menu_item_tautan }}" class="nav-link">
            <i class="{{ $menu->menu_item_icon }}"></i>
            <p>{{ $menu->menu_item_nama }}</p>
        </a>
    </li>
@endforeach
```

## 🔍 Debugging

### 1. Enable Debug Mode

Di `.env`:
```env
APP_DEBUG=true
```

### 2. Laravel Log

File log ada di `storage/logs/laravel.log`:
```bash
tail -f storage/logs/laravel.log
```

### 3. Tinker

Gunakan Tinker untuk debugging:
```bash
php artisan tinker

# Contoh
$user = User::first();
$user->groups;
```

### 4. Debugbar (Development)

Install Laravel Debugbar:
```bash
composer require barryvdh/laravel-debugbar --dev
```

### 5. Query Log

```php
DB::enableQueryLog();
// Your queries here
dd(DB::getQueryLog());
```

## 📚 Learning Resources

### Laravel
- [Laravel Official Docs](https://laravel.com/docs/8.x)
- [Laracasts](https://laracasts.com)
- [Laravel News](https://laravel-news.com)
- [Laravel Daily](https://laraveldaily.com)

### Frontend
- [Bootstrap 5 Docs](https://getbootstrap.com/docs/5.1/)
- [AdminLTE Docs](https://adminlte.io/docs/3.1/)
- [DataTables Docs](https://datatables.net/manual/)
- [jQuery Docs](https://api.jquery.com/)

### General
- [PHP The Right Way](https://phptherightway.com)
- [Git Handbook](https://guides.github.com/introduction/git-handbook/)

## 🔄 Changelog

### Version 1.0.0
- Initial release
- Sistem autentikasi lengkap
- Manajemen User, Group, Work Unit, Menu, Action
- RBAC system
- AdminLTE 3 integration
- DataTables integration
- Contoh CRUD untuk berbagai relasi
- Docker support

## 📄 Lisensi

Proyek ini menggunakan lisensi [MIT License](https://opensource.org/licenses/MIT).

Dikembangkan oleh **UPATIK - Universitas Sultan Ageng Tirtayasa**

## 📧 Support

Jika Anda memiliki pertanyaan atau butuh bantuan:

- Buat issue di repository ini
- Email UPATIK: upatik@untirta.ac.id
- Website Untirta: [https://untirta.ac.id](https://untirta.ac.id)

## 👥 Authors & Contributors

### Core Development Team

**Unit Pelaksana Teknis Teknologi Informasi dan Komunikasi (UPATIK)**
- Universitas Sultan Ageng Tirtayasa (Untirta)
- Banten, Indonesia

### Contributors

Terima kasih kepada semua kontributor dan developer di UPATIK Untirta yang telah membantu pengembangan template ini!

Jika Anda berkontribusi pada proyek ini, nama Anda akan ditambahkan di sini.

## 🙏 Acknowledgments

- **Universitas Sultan Ageng Tirtayasa (Untirta)** - Dukungan institusi
- **UPATIK Untirta** - Core development team
- [Laravel Framework](https://laravel.com) - PHP Framework yang luar biasa
- [AdminLTE Team](https://adminlte.io) - Admin dashboard template
- [Bootstrap Team](https://getbootstrap.com) - CSS Framework
- [DataTables](https://datatables.net) - Advanced table plugin
- Semua package dan library open source yang digunakan dalam proyek ini
