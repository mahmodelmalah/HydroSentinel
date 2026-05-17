<div align="center">

# 🏭 HydroSentinel

### Industrial Water Intelligence Platform

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

*Industrial IoT dashboard for cooling tower and reverse-osmosis chemistry monitoring, computing six water quality indices (LSI, RSI, PSI) with real-time alerts.*

</div>

---

## 📋 Overview

**HydroSentinel** is a comprehensive industrial IoT dashboard designed to monitor and manage the chemistry of cooling towers and reverse-osmosis (RO) systems. It automates the complex calculations required to maintain optimal water quality and prevent costly scaling, corrosion, or fouling in industrial equipment.

## ✨ Features

- 💧 **Water Quality Indices** — Automatically computes 6 key indices (LSI, RSI, PSI, etc.)
- 🏭 **Equipment Monitoring** — Support for both Cooling Towers and RO systems
- 🚨 **Real-Time Alerts** — Automated scaling, corrosion, and fouling risk detection
- 📊 **Interactive Dashboard** — Flutter-based data visualization and reporting
- ☁️ **Cloud Synchronization** — Supabase backend for real-time data sync across devices
- 🧪 **Chemical Engineering Algorithms** — Industry-standard thermodynamic calculations

## 🗂️ Project Structure

```
HydroSentinel/
├── lib/
│   ├── main.dart
│   ├── core/
│   │   ├── algorithms/          # Chemical calculations (LSI, RSI, etc.)
│   │   ├── constants/           # Thermodynamics constants
│   │   └── theme/               # Industrial UI theme
│   ├── models/                  # Data models
│   ├── services/
│   │   ├── supabase_service.dart # Database interactions
│   │   └── alert_service.dart   # Real-time monitoring
│   └── ui/
│       ├── screens/             # Dashboard, Equipment, Alerts
│       └── widgets/             # Reusable UI components
├── test/
│   └── algorithms_test.dart     # Validation of chemical calculations
├── pubspec.yaml
├── LICENSE
└── README.md
```

## 🚀 Quick Start

```bash
git clone https://github.com/mahmodelmalah/HydroSentinel.git
cd HydroSentinel

# Install dependencies
flutter pub get

# Run on available device/emulator
flutter run
```

## 📬 Contact

**Mahmoud Elmalah** — [mahmodcool5@gmail.com](mailto:mahmodcool5@gmail.com)

## 📝 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
