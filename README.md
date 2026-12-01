# Colombia Open Data

[**English**](README.md) | [Español](README.es.md)

> Explore Colombia's open data with a Flutter application.

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-online-38bdf8?logo=github)](https://jose-alejandro-loaiza-lopez.github.io/colombia-open-data/)
[![License: MIT](https://img.shields.io/badge/License-MIT-34d399.svg)](./LICENSE)

## Overview

A Flutter application that consumes the [API Colombia](https://api-colombia.com/) to explore departments, presidents, tourist attractions and regions. The interface follows Material 3, uses declarative navigation with `go_router` and handles loading, empty and error states explicitly.

## Features

- Four API Colombia endpoints integrated into one experience.
- Dashboard, list and detail views with `go_router`.
- Responsive web build framed in a 9:18 phone layout on desktop.
- Explicit loading, error and retry states.
- Unit and widget tests.
- Automated deployment to GitHub Pages.

## Tech Stack

- Flutter
- Dart
- go_router
- HTTP
- GitHub Actions and GitHub Pages

## Getting Started

### Requirements

- Flutter 3.44 or newer
- Dart 3.11 or newer

### Installation and run

```bash
flutter pub get
flutter run -d chrome
```

### Tests and web build

```bash
flutter test
flutter build web --release
```

## Author

**José Alejandro Loaiza López**

- GitHub: [@jose-alejandro-loaiza-lopez](https://github.com/jose-alejandro-loaiza-lopez)
- University: Universidad Central del Valle del Cauca (UCEVA)

## License

This project is licensed under the [MIT License](./LICENSE).
