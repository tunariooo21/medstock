# MedStock — layihə təsviri

Tibbi nümayəndələrin Excel-də apardığı stok, satış, resept və aylıq həkim hesabatını
mobil tətbiqə köçürən sistem.

> **Bu repoda yalnız bu README var; kod artıq burada saxlanılmır.** Bütün dəyişikliklər
> iki əsas repoda aparılır:
>
> - Server (FastAPI): <https://github.com/tunariooo21/medstock-api>
> - Tətbiq (Flutter, mobil + web): <https://github.com/tunariooo21/medstock-app>

## Arxitektura

```
Flutter tətbiqi (telefon/web) ──HTTPS/JSON──► FastAPI ──► Supabase (PostgreSQL)
Admin (brauzer) ──────────────/admin (SQLAdmin)┘
```

## Canlı linklər

- API: <https://medstock-api-crkz.onrender.com> (`/health` gündəlik yoxlanılır)
- API sənədi (Swagger): <https://medstock-api-crkz.onrender.com/docs>
- Admin panel: <https://medstock-api-crkz.onrender.com/admin>
- Web tətbiq (GitHub Pages): <https://tunariooo21.github.io/medstock-app/>
- Android APK (son buraxılış): <https://github.com/tunariooo21/medstock-app/releases/latest/download/MedStock.apk>

## Versiya və uyğunluq (v1.1.0)

| Komponent | Repo | Versiya (git tag) |
|---|---|---|
| Tətbiq (Flutter, web + APK) | <https://github.com/tunariooo21/medstock-app> | **v1.1.0** |
| API (FastAPI) | <https://github.com/tunariooo21/medstock-api> | **v1.1.0** |

- **Tətbiq v1.1.0 ↔ API v1.1.0** birlikdə işləyir. Hər iki repo yoxlamaya hazır
  vəziyyətdə `v1.1.0` tag-i ilə işarələnib.
- APK GitHub Releases (`v1.1.0`) bölməsində yerləşdirilib; web tətbiq `gh-pages`
  branch-indən yayımlanır.
- Köhnə v1.0.0 tətbiqi API v1.1.0 ilə əsas funksiyalar üzrə işləyir, lakin N3–N5
  dəyişikliklərinin tam görünüşü üçün tətbiqi də v1.1.0-a yeniləyin.

## Nə hazırdır (qısa)

- **Giriş və rollar:** admin, menecer, tibbi nümayəndə. Açıq qeydiyyat və özünəxidmət
  şifrə bərpası **yoxdur** (D3, D4): hesabları yalnız admin panel yaradır/deaktiv edir,
  şifrəni dəyişir. 15 dəqiqədə 5 səhv cəhddən sonra giriş müvəqqəti dayandırılır (N1);
  şifrə dəyişmə/deaktivasiya köhnə tokenləri ləğv edir (N2).
- **Admin panel** (`/admin`, Azərbaycanca): istifadəçilər, regionlar, klinikalar,
  həkimlər, aptek/depolar, dərmanlar, qiymətlər, stok hərəkətləri, ayarlar. Edilən
  dəyişikliklər tətbiqdə dərhal əks olunur (N3).
- **Nümayəndə:** aylıq hesabat (qaralama → göndərilib → təsdiq/geri qaytarma),
  qrafiklər, stok (ay və ya iki tarix aralığı), satış/resept/geri qaytarma qeydləri,
  əks qeydlər (səbəblə), tarixçə + Excel ixracı, stok tələbləri və bildirişlər.
- **Menecer:** işçilərin hesabatlarını təsdiqləmə/şərhlə geri qaytarma, geri qaytarmalar,
  satış qiymətləri, yalnız öz işçiləri və regionları üzrə məlumat.
- **Qalıq və qeydlər:** qalıq heç vaxt əllə yazılmır (daxilolma + geri qaytarma − satış);
  yazılmış qeydlər dəyişdirilmir/silinmir, səhv qeyd üçün əks qeyd yazılır.
- **Tətbiq halları (N4):** hər əsas ekranda “Yüklənir”, “Boşdur”, “Xəta + Yenidən cəhd et”,
  “Server oyanır”, “İnternet yoxdur” vəziyyətləri var; texniki xəta mətnləri göstərilmir.
- **Rəqəmlərin uyğunluğu (N5):** qrafik, stok kartları, `/reports/summary` və Excel
  ixracı eyni net satış mənbəyindən hesablanır.

## Sənədlər və yoxlamalar

- API: qurulum, miqrasiyalar, testlər, Render deploy və fayl xəritəsi —
  <https://github.com/tunariooo21/medstock-api/blob/main/README.md>
- Tətbiq: API ünvanı, build (web/APK), testlər, ARB dilləri və struktur —
  <https://github.com/tunariooo21/medstock-app/blob/main/README.md>
- GitHub Actions: `medstock-api`-də gündəlik `/health` yoxlaması və backend testləri;
  `medstock-app`-də `flutter analyze` + `flutter test`.
- Test hesabları və parollar repoda/təhvil sənədində göstərilmir — ayrıca təqdim olunur.
