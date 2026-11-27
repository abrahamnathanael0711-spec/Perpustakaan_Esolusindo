# Dokumentasi Cara Menjalankan Project

## A. Backend Laravel

### Persyaratan
- PHP
- Composer
- MySQL
- XAMPP atau Laragon

### Langkah menjalankan
1. Clone repository GitHub.
2. Masuk ke folder backend-laravel.
3. Jalankan perintah:

```bash
composer install
```

4. Salin `.env.example` menjadi `.env`.
5. Sesuaikan konfigurasi database.
6. Jalankan:

```bash
php artisan key:generate
php artisan migrate
php artisan serve
```

## B. Mobile Flutter

### Persyaratan
- Flutter SDK
- Android Studio atau VS Code
- Perangkat Android atau emulator

### Langkah menjalankan
1. Masuk ke folder mobile-flutter.
2. Jalankan:

```bash
flutter pub get
```

3. Sesuaikan alamat API backend dengan alamat server yang digunakan.
4. Jalankan aplikasi:

```bash
flutter run
```

## C. Membuat APK

Jalankan perintah:

```bash
flutter build apk --release
```

File APK akan tersedia di:

```text
build/app/outputs/flutter-apk/app-release.apk
```