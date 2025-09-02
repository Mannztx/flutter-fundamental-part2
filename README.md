# layout_flutter

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.


# Layouting & Button (Pertemuan 3)

NIM : 362458302101
Nama : Firman Ardiansyah
Kelas : 2D TRPL

## Dokumentasi Praktikum 1: Membangun Layout di Flutter
- Buka Command Prompt
- Pastikan flutter sudah berhasil terinstall dengan mengetikkan "flutter"
- Buat project baru dengan mengetikkan "flutter create nama_project" (layout_flutter)
- Tunggu proses pembuatan project selesai
- Open folder project layout_flutter di vscode
- Buka file lib/main.dart
- Kemudian ketikkan code seperti gambar dibawah ini
- [gambar 1.1](images/gambar1.1.png)
- Identifikasi layout diagram (4 elemen disusun disusun menjadi kolom)
- Tambahkan kode seperti gambar dibawah ini di bagian atas metode build() di dalam kelas MyApp, untuk membuat kolom bagian kiri pada judul
- [gambar 1.2](images/gambar1.2.png)


## Dokumentasi Praktikum 2: Implementasi Button Row
- Buat method Column _buildButtonColumn pada file "lib/main.dart"
- Buat widget buttonSection, untuk menambahkan ikon langsung ke kolom
- baris yang berisi kolom-kolom ini dengan memanggil fungsi dan set warna, Icon, dan teks khusus melalui parameter ke kolom tersebut
- Sejajarkan kolom di sepanjang sumbu utama menggunakan MainAxisAlignment.spaceEvenly untuk mengatur ruang kosong
- Tambah button section ke body, Tambahkan variabel buttonSection ke dalam body
- [Code lengkap praktikum 2](images/gambar2.1.png)


## Dokumentasi Praktikum 3: Implementasi Text Section
- [Code lengkap praktikum 3](images/gambar3.1.png)


## Dokumentasi Praktikum 4: Implementasi Image Section
- [Code lengkap praktikum 4](images/gambar3.1.png)


## Output Praktikum 1-4
- [Wisata gunung panderman](images/gunung-batu.webp)