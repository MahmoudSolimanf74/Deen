# Deen · Islamic companion app

A small Flutter app for daily worship: prayer times based on your location, a Quran reading library, and a first-run introduction.

## Features

- Prayer times calculated from your location (`adhan`, `geolocator`)
- Quran reading library
- First-run introduction screens
- Local preferences that survive restarts

## Built with

| Area | Choice |
| :--- | :--- |
| State | `flutter_bloc` |
| Prayer times | `adhan`, `geolocator` |
| Quran | `quran_library` |
| Storage | `get_storage`, `path_provider` |
| UI | `introduction_screen`, `gap`, `intl` |

## Run it

```bash
git clone https://github.com/MahmoudSolimanf74/Deen.git
cd Deen
flutter pub get
flutter run
```

## Contact

Mahmoud Soliman · MahmoudSolimanf74@gmail.com
