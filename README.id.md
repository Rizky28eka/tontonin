<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Tontonin: penjelajah film dengan API The Movie Database

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Provider](https://img.shields.io/badge/Provider-5C6BC0?style=flat-square)](#tech-stack)

Tontonin menjelajah film dari The Movie Database (TMDB). Aplikasi ini menampilkan film yang sedang tayang dan berperingkat tinggi, memuat daftar panjang per halaman, mencari judul, dan membuka halaman detail dengan sinopsis, genre, anggaran, pendapatan, serta trailer YouTube.

**Bentuk produk:** aplikasi seluler Android dan iOS yang memakai API publik. Ini proyek belajar.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |   |   |   |
|---|---|---|---|
| <img src="https://i.postimg.cc/XqJPC8vq/Jepretan-Layar-2023-06-11-pukul-11-04-26.png" alt="Tontonin 1" width="200" /> | <img src="https://i.postimg.cc/BQRzj2fZ/Jepretan-Layar-2023-06-11-pukul-11-04-32.png" alt="Tontonin 2" width="200" /> | <img src="https://i.postimg.cc/pXm7Vq71/Jepretan-Layar-2023-06-11-pukul-11-04-36.png" alt="Tontonin 3" width="200" /> | <img src="https://i.postimg.cc/7PsdypB2/Jepretan-Layar-2023-06-11-pukul-11-04-49.png" alt="Tontonin 4" width="200" /> |

## Latar belakang

Penjelajah film melatih bagian aplikasi yang dilewati UI statis, seperti paging, status galat, cache gambar, dan video tertanam. Proyek ini memadukan Dio, Provider, get_it, dan dartz agar urusan itu terpisah.

## Fitur

**Jelajah**
- Daftar sedang tayang dan berperingkat tinggi dengan Lihat Semua.
- Paging gulir tanpa akhir.
- Pencarian judul dengan status kosong dan galat.

**Detail**
- Sinopsis, tagline, genre, tanggal rilis, anggaran, pendapatan, dan popularitas.
- Trailer di pemutar YouTube.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Halaman Flutter<br/>Provider"]
    S --> R["Repository<br/>dartz Either"]
    R --> A["API TMDB<br/>Dio"]
    S --> Y["Pemutar YouTube"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Manajemen state | Provider |
| Dependency injection | get_it |
| Jaringan | Dio, dartz (Either for errors) |
| Antarmuka | carousel_slider |
| Media | webview_flutter, youtube_player_flutter |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek belajar. Kunci API TMDB tertulis di kode sumber; pindahkan ke konfigurasi build dan ganti kuncinya sebelum dipakai ulang.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/tontonin.git
cd tontonin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
