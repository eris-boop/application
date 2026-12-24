# Productivity & Wellness App

Prototipe aplikasi mobile untuk mencatat aktivitas produktivitas, olahraga, dan nutrisi. Sumber aplikasi berada di direktori Expo.

## Arsitektur

Prototipe Expo mengelompokkan layar menurut aktivitas dan memakai komponen serta data contoh.

```mermaid
flowchart TD
  U[User] --> E[Expo Router]
  E --> P[Productivity screen]
  E --> F[Fitness screen]
  E --> N[Nutrition screen]
  P --> C[UI components]
  F --> C
  N --> C
  C --> M[Sample data]
```

## Fitur dalam prototipe

- Tampilan produktivitas dan kebiasaan
- Layar aktivitas kebugaran
- Pencatatan nutrisi dengan data contoh

## Menjalankan

Masuk ke direktori aplikasi

```sh
cd "sample application.1.1/=1/APP"
```

Proyek menyediakan `bun.lock` serta skrip Rork untuk menjalankan lingkungan pengembangan. Dengan Bun dan akses ke layanan Rork yang diperlukan

```sh
bun install --frozen-lockfile
bun run start
```

Skrip menggunakan identitas proyek Rork yang sudah dikonfigurasi. Pastikan akun Anda memiliki akses. Konfigurasi Expo dan dependensi terdapat di `package.json`.

## Struktur

- `Tabs/` berisi layar utama.
- `components/` berisi komponen antarmuka.
- `mocks/` berisi data contoh.
- `assets/` berisi aset visual.
