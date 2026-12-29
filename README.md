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

## Versiya və uyğunluq (v1.1.1)

| Komponent | Repo | Versiya (git tag) |
|---|---|---|
| Tətbiq (Flutter, web + APK) | <https://github.com/tunariooo21/medstock-app> | **v1.1.1** |
| API (FastAPI) | <https://github.com/tunariooo21/medstock-api> | **v1.1.1** |

- **Tətbiq v1.1.1 ↔ API v1.1.1** birlikdə işləyir. Hər iki repo yoxlamaya hazır
  vəziyyətdə `v1.1.1` tag-i ilə işarələnib.
- APK GitHub Releases (`v1.1.1`) bölməsində yerləşdirilib; web tətbiq `gh-pages`
  branch-indən yayımlanır.
- Köhnə v1.1.0 tətbiqi API v1.1.1 ilə əsas funksiyalar üzrə işləyir, lakin
  nümayəndə təcridi, dərman rənglərinin unikallığı və düzəldilmiş Excel izahı üçün
  tətbiqi də v1.1.1-ə yeniləyin.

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
- **Nümayəndə təcridi (v1.1.1):** nümayəndə tarixçədə yalnız öz qeydlərini və ümumi
  daxilolmaları görür; eyni regiondakı digər nümayəndənin adı və fəaliyyəti görünmür,
  auditə də yalnız öz qeydi üçün baxa bilir. Menecer yalnız öz işçilərini görür.
- **Dərman rəngləri (v1.1.1):** hər aktiv dərmanın sabit, unikal rəngi var; iki fərqli
  dərman eyni rəngdə görünmür.
- **Baza və demo məlumatlar (2026-12-29):** yalnız 6 real istifadəçi qalıb (müvəqqəti
  test hesabları silinib); sentyabr–dekabr 2026 stok hərəkətləri və reseptləri
  realistik yenidən qurulub (hər yerdə resept sayı satışdan çoxdur); bütün
  nümayəndələrin hesabatları `qaralama` statusundadır (heç biri göndərilməyib),
  noyabr hesabatlarındakı həkim × dərman sayları realistikdir.

## Sənədlər və yoxlamalar

- API: qurulum, miqrasiyalar, testlər, Render deploy və fayl xəritəsi —
  <https://github.com/tunariooo21/medstock-api/blob/main/README.md>
- Tətbiq: API ünvanı, build (web/APK), testlər, ARB dilləri və struktur —
  <https://github.com/tunariooo21/medstock-app/blob/main/README.md>
- GitHub Actions: `medstock-api`-də gündəlik `/health` yoxlaması və backend testləri;
  `medstock-app`-də `flutter analyze` + `flutter test`.
- Hesabların parolları repoda/təhvil sənədində göstərilmir; müvəqqəti test hesabları
  2026-12-29-da silinib, bazada yalnız 6 real hesab qalıb.
