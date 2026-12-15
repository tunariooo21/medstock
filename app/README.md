# MedStock (Flutter tətbiqi)

Tibbi nümayəndə və menecerlərin istifadə etdiyi mobil tətbiq: stok/satış/resept
baxışı, satış və resept qeydləri, aylıq hesabat, qrafiklər, menecerin təsdiqi.
Server — `../medstock-api` (FastAPI), baza tətbiqdə yoxdur; tətbiq yalnız
HTTPS/JSON API ilə danışır. Layihənin ümumi statusu: `../README.md`.

## Tələblər

- Flutter stable (sınaqdan keçib: 3.50.0, Dart 3.14.0)
- İşlək MedStock API (yerli və ya Render ünvanında)

## API ünvanı (vacib)

Ünvan `lib/api_config.dart`-da bir yerdədir və `--dart-define=API_URL=...` ilə verilir:

```dart
const String baseUrl = String.fromEnvironment(
  'API_URL',
  defaultValue: 'http://127.0.0.1:8000',
);
```

| Mühit | Nümunə |
|---|---|
| Windows/Web (server eyni kompüterdə) | `flutter run` (default `127.0.0.1:8000`) |
| Android emulator | `--dart-define=API_URL=http://10.0.2.2:8000` |
| Real telefon (eyni Wi-Fi) | `--dart-define=API_URL=http://192.168.1.10:8000` (IP: `ipconfig`) |
| Canlı server (APK) | `--dart-define=API_URL=https://medstock-api-crkz.onrender.com` |

Real telefonda serveri belə işə salın: `uvicorn main:app --host 0.0.0.0 --port 8000`
və Windows Firewall-da 8000 portuna icazə verin. Telefon `localhost`-a çıxa bilməz.

## İşə salma və yoxlama

```powershell
flutter pub get
flutter run --dart-define=API_URL=http://10.0.2.2:8000
```

```powershell
flutter analyze   # yalnız 'info' xəbərdarlıqları ola bilər (aşağıya bax)
flutter test      # 24 test: admin_refresh, localization_theme, stock_request
```

APK build nümunəsi:

```powershell
flutter build apk --release --dart-define=API_URL=https://medstock-api-crkz.onrender.com
```

iOS (imzasız IPA) Codemagic ilə avtomatlaşdırılıb: `codemagic.yaml`
(`API_URL` dəyişəni orada `https://medstock-api-crkz.onrender.com`-dur).

> ⚠️ **Windows-da yol problemi:** Layihə adı `ə` kimi qeyri-ASCII hərfi olan
> qovluqda (`Sənədlər\...`) olarsa Android build dayanır
> (`GradleWrapperMain` tapılmır / "project path contains non-ASCII characters").
> Həlli: layihəni `C:\Projects\medstock_app` kimi tam ASCII yola köçürün
> və ya build-i ASCII yoldakı surətindən edin. Test APK-si bu üsulla build edilib:
> `PROJECT\MedStock-test.apk` (canlı API ünvanı ilə, 58.5 MB).

## Qeyd: `flutter analyze` xəbərdarlıqları

Flutter 3.50-də `package:flutter/material.dart` import-ları "deprecated" kimi
işarələnir və 34 info xəbərdarlığı çıxır — bu, kod xətası deyil, yeni
`material_ui` paketinin təklifidir. Tətbiq köçürülməyib; köçürmə ayrıca iş kimi planlanmalıdır.

## Struktur (lib/)

| Fayl/qovluq | Nədir |
|---|---|
| `main.dart`, `home_shell.dart` | Tətbiq giriş nöqtəsi, rol üzrə alt naviqasiya (4 tab) |
| `api_config.dart`, `api_client.dart` | `API_URL`, JWT başlığı, sorğu/cavab emalı |
| `auth_service.dart` | Login/register, şifrə bərpası, tokeni `flutter_secure_storage`-da saxlamaq |
| `theme/app_theme.dart` | Material 3 tema: bütün rəng/ölçülər bir yerdə |
| `l10n.dart` | Azərbaycan/rus mətnləri bir yerdə |
| `home_screen.dart`, `stock_screen.dart`, `entry_form.dart` | Ana səhifə, stok kartları, satış/resept/geri qaytarma forması |
| `report_screen.dart`, `charts_screen.dart` | Aylıq hesabat doldurma + qrafiklər (`fl_chart`) |
| `workers_screen.dart`, `manager_reports_screen.dart`, `returns_screen.dart`, `prices_screen.dart` | Menecer ekranları |
| `history_screen.dart`, `stock_request_screen.dart`, `notifications_screen.dart` | Tarixçə/Excel, stok tələbi, bildirişlər |
| `*_service.dart`, `*_models.dart` | API çağırışları və JSON modelləri (ekranlarda hesablama aparılmır) |

## Rollar

- **Nümayəndə**: Ana səhifə · Stok · Hesabat · Profil
- **Menecer**: Ana səhifə · İşçilər · Hesabatlar · Profil

> İcazə əsasən serverdə yoxlanılır; ekranda düyməni gizlətmək təkbaşına kifayət deyil.
