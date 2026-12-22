<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Tontonin: movie browser on The Movie Database API

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Provider](https://img.shields.io/badge/Provider-5C6BC0?style=flat-square)](#tech-stack)

Tontonin browses films from The Movie Database (TMDB). It lists now-playing and top-rated films, pages through long lists, searches by title and opens a detail page with overview, genres, budget, revenue and a YouTube trailer.

**Product form:** a mobile app for Android and iOS that talks to a public API. It is a learning project.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |   |   |   |
|---|---|---|---|
| <img src="https://i.postimg.cc/XqJPC8vq/Jepretan-Layar-2023-06-11-pukul-11-04-26.png" alt="Tontonin 1" width="200" /> | <img src="https://i.postimg.cc/BQRzj2fZ/Jepretan-Layar-2023-06-11-pukul-11-04-32.png" alt="Tontonin 2" width="200" /> | <img src="https://i.postimg.cc/pXm7Vq71/Jepretan-Layar-2023-06-11-pukul-11-04-36.png" alt="Tontonin 3" width="200" /> | <img src="https://i.postimg.cc/7PsdypB2/Jepretan-Layar-2023-06-11-pukul-11-04-49.png" alt="Tontonin 4" width="200" /> |

## Background

A movie browser exercises the parts of an app that static UI work skips, such as paging, error states, image caching and embedded video. This project combines Dio, Provider, get_it and dartz to keep those concerns apart.

## Features

**Discover**
- Now playing and top rated lists with See All.
- Infinite scroll pagination.
- Search by title with empty and error states.

**Detail**
- Overview, tagline, genres, release date, budget, revenue and popularity.
- Trailer in a YouTube player.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter pages<br/>Provider"]
    S --> R["Repository<br/>dartz Either"]
    R --> A["TMDB API<br/>Dio"]
    S --> Y["YouTube player"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| State management | Provider |
| Dependency injection | get_it |
| Network | Dio, dartz (Either for errors) |
| Interface | carousel_slider |
| Media | webview_flutter, youtube_player_flutter |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A learning project. The TMDB API key is written in the source code; move it to build configuration and rotate it before reuse.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/tontonin.git
cd tontonin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
