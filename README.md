# MedStock — layihə statusu

Tibbi nümayəndələrin Excel-də apardığı stok, satış, resept və aylıq həkim
hesabatını mobil tətbiqə köçürən sistem. Texniki Tapşırıq (TT): 18 səhifəlik PDF.

```
Flutter tətbiqi (telefon) ──HTTPS/JSON──► FastAPI ──► Supabase (PostgreSQL)
Admin (brauzer) ───────────/admin(SQLAdmin)┘
```

| Qovluq | Nədir |
|---|---|
| `api/` | FastAPI serveri (Python + SQLModel + SQLAdmin). Bax: [`api/README.md`](api/README.md) |
| `app/` | Flutter tətbiqi (Dart). Bax: [`app/README.md`](app/README.md) |

Bu repo hər iki komponenti bir yerdə saxlayır: `api/` və `app/`.
Son sinxronizasiya: 2026-12-15.

## TT modullarının vəziyyəti (2026-12-08 yoxlanışı)

| Modul | TT tələbi | Vəziyyət |
|---|---|---|
| M1 — Giriş və profil | bcrypt + JWT (7 gün), rol dependency-si, `/auth/login`, `/me`, `/me/password` | ✅ İşləyir (`auth.py`, `security.py`). Əlavə: register, e-poçtla şifrə bərpası, profil şəkli |
| M2 — Admin panel | SQLAdmin `/admin`, yalnız admin; region/klinika/həkim/aptek/dərman/qiymət/istifadəçi | ✅ İşləyir (`admin_panel.py` — 10 bölmə) |
| M3 — Aylıq hesabat + qrafiklər | `/reports/monthly` oxu/saxla/göndər, statuslar, `GET /reports/summary` | ✅ İşləyir (`routes_reports.py`, `routes_summary.py`; qrafiklər tətbiqdə `fl_chart`) |
| M4 — Stok/satış/resept | `GET /stock`, `POST /movements`, `POST /prescriptions`, kartlar, formalar | ✅ İşləyir (`routes_stock.py`) — parametr fərqi aşağıda |
| M5 — Menecer paneli | `/manager/...`, təsdiq/geri qaytarma (şərh ilə), geri qaytarmalar, qiymətlər | ✅ İşləyir (`routes_manager.py`, `routes_prices.py`) — serverdə 403 yoxlanışı var |
| Yerləşdirmə | Render (Frankfurt) + Supabase, APK paylama | ✅ Canlı: https://medstock-api-crkz.onrender.com — `GET /` 200 |

TT-dən **əlavə** edilmiş funksiyalar: tarixçə + audit + Excel ixracı
(`/history`), stok tələbləri və bildirişlər (`/stock-requests`, `/notifications`),
açıq qeydiyyat, şifrə bərpası (e-poçt kodu), profil şəkli.

## Yoxlama nəticələri (2026-12-08)

| Yoxlama | Nəticə |
|---|---|
| `python -m py_compile` (bütün backend faylları, venv Python 3.13.14) | ✅ |
| `test_auth.py` (SQLite smoke test) | ✅ BÜTÜN TESTLƏR KEÇDİ |
| `test_stock_requests.py` (21 unittest) | ✅ OK (17 s) |
| `main:app` import + `GET /` (TestClient) | ✅ 200, 39 API yolu qeydiyyatdadır |
| Canlı Render `GET /` | ✅ 200 `{"mesaj": "MedStock API işləyir"}` |
| `flutter test` | ✅ 24/24 keçdi |
| `flutter analyze` | ⚠️ 34 `info` xəbərdarlığı — error yoxdur (Flutter 3.50-nin `material_ui` təklifi, bax `app/README.md`) |
| Git status (hər iki repo) | ✅ təmiz (dəyişiklik edilmədən əvvəl) |

## TT ilə fərqlər — qərar lazım olanlar

1. **`GET /stock` parametri.** TT-də `?from=&to=` (iki tarix) yazılıb; kodda
   `?month=YYYY-MM` var və Flutter tətbiqi də `month=` göndərir. İki tərəf
   bir-biri ilə uyğundur, amma TT-dən fərqlidir. İstəsəniz geriyə uyğunluq üçün
   `from/to` dəstəyi əlavə etmək olar.
2. **Açıq qeydiyyat.** TT deyir: "Qeydiyyat yoxdur, istifadəçiləri admin yaradır."
   Hazırda `POST /auth/register` hər kəsə `representative` hesabı açır
   (region/menecer təyin olunmayıb). Açıq saxlamaq təhlükəsizdirmi — qərar verin.
3. **Şifrə bərpası demo rejimi.** SMTP qurulu deyilsə, 6 rəqəmli kod API cavabında
   qaytarılır (lokal test üçün əlverişlidir, amma canlıda hesab ələ keçirmək olar).
   Real istifadə üçün SMTP qurun və ya demo rejimini söndürün.
4. **Cədvəl sayı.** TT: 12 cədvəl. Kodda: 19 (əlavə funksiyalara görə:
   `record_audits`, `stock_requests(+rows)`, `notifications`, `user_photos`,
   `password_resets` və s.).

## Bu yoxlanışda düzəldilənlər

- `api/requirements.txt` UTF-16 kodlaşdırmasından UTF-8-ə çevrildi
  (Render/Linux-da `pip install -r` üçün təhlükəsiz) — məzmun dəyişmədi, 77 sətir.
- `api/database.py` / `api/auth.py`: `DATABASE_URL` / `JWT_SECRET` yoxdursa, anlaşılmaz
  `KeyError` əvəzinə `.env`-i necə quracağını deyən aydın xəta mesajı.
- Sənədlər yaradıldı: bu fayl, `api/README.md`, `api/.env.example`,
  `app/README.md` (əvvəllər backend-də README/.env.example yox idi,
  Flutter README-si şablon mətn idi).

## Sonrakı addımlar (təklif)

- [ ] Yuxarıdakı 3 qərar: `/stock` parametri, açıq register, demo şifrə bərpası
- [ ] Təhvil verməzdən əvvəl test parollarını dəyişmək (`seed.py`: `Test-Menecer-1`, `Test-Numayende-1`)
- [ ] Təzə Supabase-də tam axın sınağı: `create_tables.py` → `seed.py` → `seed_settings.py` → login
- [ ] APK-ni canlı ünvanla build edib mobil internetlə real telefonda sınaq
- [ ] `requirements.txt`-i birbaşa asılılıqlara yığcamlaşdırmaq (hazırda `pip freeze` — 77 paket)
