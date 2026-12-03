# 🧩 Sensoryka dla Smyka — strona pracowni

![Status](https://img.shields.io/badge/status-w%20rozwoju-E3A857?style=flat-square)
![Hosting](https://img.shields.io/badge/hosting-Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)
![Repo](https://img.shields.io/badge/repo-GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Search Console](https://img.shields.io/badge/Google-Search%20Console-4285F4?style=flat-square&logo=google&logoColor=white)
![Stack](https://img.shields.io/badge/stack-HTML%20%2B%20CSS-E34F26?style=flat-square&logo=html5&logoColor=white)

Strona internetowa **Pracowni Integracji Sensorycznej „Sensoryka dla Smyka”** w Płońsku.

🌐 **Adres:** [sensorykaplonsk.pl](https://sensorykaplonsk.pl/)

---

## 📁 Struktura

| Plik | Opis |
|---|---|
| `index.html` | Strona główna |
| `oferta.html` | Oferta i cennik |
| `o-nas.html` | Zespół i sylwetki specjalistek |
| `kontakt.html` | Dane kontaktowe |
| `polityka-prywatnosci.html` | Polityka prywatności |
| `diagnoza-…`, `terapia-…`, `psycholog-dzieciecy.html` | Podstrony usług |
| `img/` | Obrazki strony (WebP) |
| `favicon.ico`, `icon-192.png`, `apple-touch-icon.png` | Ikony strony |
| `404.html`, `robots.txt`, `sitemap.xml`, `netlify.toml` | Strona błędu, pliki dla wyszukiwarek, konfiguracja Netlify |
| `google…html` | Plik weryfikacyjny Google Search Console — **nie usuwać** |

## 🚀 Wdrażanie

Każdy `push` na gałąź `main` automatycznie publikuje stronę przez **Netlify**.

- Build command: *brak* (czysty HTML)
- Publish directory: katalog główny repozytorium

---

## 📝 Dziennik prac

### 2026-11-30

- ✅ `[infra]` Wyniesiono projekt do repozytorium GitHub (`sensoryka-dla-smyka`)
- ✅ `[infra]` Podłączono repozytorium do Netlify — automatyczne wdrożenia z gałęzi `main`
- ✅ `[seo]` Dodano plik weryfikacyjny Google Search Console
- ⏳ `[seo]` Potwierdzenie weryfikacji własności w Search Console
- 🔍 `[seo]` Wykonano audyt SEO strony — lista zadań poniżej

### 2026-12-01

- ✅ `[wydajność]` Wyciągnięto 10 obrazków z kodu (base64) do folderu `img/` jako WebP — strony z ~0,9–2,1 MB do ~22–37 KB
- ✅ `[wydajność]` Dodano `width`/`height`, `loading="lazy"` i `fetchpriority="high"` do obrazków
- ✅ `[infra]` Dodano `.gitignore` (IntelliJ, pliki systemowe)
- ✅ `[wydajność]` Czcionki Google ładowane asynchronicznie + czcionki zastępcze z dopasowanymi metrykami (mniej CLS)
- ✅ `[wydajność]` Ponowna kompresja obrazków WebP (łącznie ~100 KB zamiast ~190 KB)
- ✅ `[dostępność]` Poprawiony kontrast kolorów (zielony, terakota, złoty, niebieski, różowy, przycisk)
- ✅ `[dostępność]` Poprawiona hierarchia nagłówków (`h3`/`h4`/`h5` → właściwe poziomy)
- ✅ `[kod]` Logo i podpis wyświetlane w naturalnych proporcjach; hero bez animacji wejścia
- ✅ `[treść]` Ujednolicono nazwę marki na „Sensoryka dla Smyka” (tytuły, opisy, stopka, polityka prywatności)
- ✅ `[meta]` Nowe tytuły stron z frazą i lokalizacją
- ✅ `[meta]` Dodano favicon (`favicon.ico`, `icon-192.png`, `apple-touch-icon.png`) i `theme-color`
- ✅ `[lokalne-seo]` Pełny adres w stopce z linkiem do Google Maps
- ✅ `[treść]` Nowy `<h1>`: „Integracja sensoryczna dla dzieci w Płońsku”
- ✅ `[lokalne-seo]` Dane strukturalne schema.org (`LocalBusiness` z cennikiem, `WebSite`)
- ✅ `[lokalne-seo]` Mapa Google na stronie kontaktowej (ładowana po kliknięciu — bez cookies Google na starcie)
- ✅ `[meta]` `canonical` (krótkie adresy, np. `/oferta`), Open Graph i grafika `img/og-image.jpg` (1200×630)
- ✅ `[infra]` `robots.txt`, `sitemap.xml`, `404.html`
- ✅ `[infra]` `netlify.toml`: nagłówki bezpieczeństwa (CSP, HSTS, COOP itd.) i cache obrazków (30 dni)
- ✅ `[treść]` Kotwice w ofercie (`#diagnostyka`, `#terapia`, `#konsultacje`), linki w stopce i w treści strony głównej
- ✅ `[wydajność]` `srcset` (480/680/835 px) i `preload` zdjęcia sali; więcej czcionek zastępczych (Linux/Android)
- ✅ `[kod]` Usunięte komentarze TODO, dodane brakujące `</body>`

### 2026-12-03

- ✅ `[treść]` 5 podstron usług: diagnoza SI, diagnoza ADOS-2, terapia SI, terapia ręki, psycholog dziecięcy (z danymi `Service`, `BreadcrumbList` i `FAQPage`)
- ✅ `[treść]` Sekcja FAQ na stronie głównej (8 pytań, dane `FAQPage`)
- ✅ `[lokalne-seo]` Godziny otwarcia pon.–pt. 14:00–20:00 w stopce, na stronie kontaktowej i w schema.org
- ✅ `[treść]` Linki z cennika, kafelków usług i stopki do podstron; kotwice do sylwetek zespołu na stronie „O nas”
- ✅ `[treść]` Poprawiona literówka: „Trening Umiejętności Społecznych”
- ✅ `[infra]` `sitemap.xml` uzupełniona o nowe podstrony (10 adresów)

---

## 🎯 Do zrobienia — SEO

### 🔴 Wysoki priorytet
- [x] `[wydajność]` Wyciągnąć obrazki z kodu (base64) do osobnych plików WebP
- [x] `[lokalne-seo]` Dodać pełny adres pracowni (ulica, numer, godziny otwarcia)
- [x] `[lokalne-seo]` Dodać dane strukturalne schema.org (`LocalBusiness`)
- [x] `[treść]` Ujednolicić nazwę: „Sensoryka dla Smyka” vs „Sensoryka Płońsk”
- [x] `[treść]` Dodać frazę i lokalizację do nagłówka `<h1>`

### 🟡 Średni priorytet
- [x] `[meta]` Dodać `canonical` na każdej podstronie
- [x] `[meta]` Dodać tagi Open Graph (podgląd linku na Facebooku)
- [x] `[meta]` Dodać favicon
- [x] `[infra]` Dodać `robots.txt` i `sitemap.xml`

### 🟢 Drobne
- [x] `[wydajność]` Usunąć animację `.reveal` z sekcji hero
- [x] `[treść]` Kotwice w linkach stopki (np. `oferta.html#diagnoza-si`)
- [x] `[kod]` Poprawić hierarchię nagłówków (`h4`/`h5`)
- [x] `[kod]` Usunąć nieaktualne komentarze TODO

---

## 📊 Wyniki pomiarów
1. [Raport z 1 gru 2026, 20:28:41] — przed optymalizacją obrazków
https://pagespeed.web.dev/analysis/https-sensorykaplonsk-pl/0ibn1yxy6xsxa41g7a8dmq?form_factor=mobile
***
2. [Raport z 1 gru 2026, 20:28:41] — Po optymalizacji obrazków
https://pagespeed.web.dev/analysis/https-sensorykaplonsk-pl/c23ymvatghtk09szgp5djw?form_factor=desktop
***
3. [Raport z 1 gru 2026, 21:32:33] — Asynchroniczne czcionki z dopasowanymi czcionkami zastępczymi, mocniejsza 
kompresja WebP (~100 KB zamiast ~190 KB), poprawiony kontrast kolorów, właściwa hierarchia nagłówków oraz logo 
w naturalnych proporcjach i hero bez animacji wejścia.
https://pagespeed.web.dev/analysis/https-sensorykaplonsk-pl/677x0e8wvhp4tw851nyrsq?form_factor=mobile
***
4. [Raport z 1 gru 2026, 22:21:03] — Nowy 'h1' i ujednolicona nazwa marki, adres w stopce, schema.org z cennikiem, 
canonical, Open Graph, favicon, sitemap, robots, strona 404, kotwice w ofercie, mapa po kliknięciu, mniejsze wersje 
zdjęcia sali z preloadem i nagłówki bezpieczeństwa w netlify.toml.  
https://pagespeed.web.dev/analysis/https-sensorykaplonsk-pl/u920ow17yuv33qfaut1665?form_factor=mobile
***

5. [Raport z 3 gru 2026, 12:36:21] — Dodano wizytówkę Google  
   https://pagespeed.web.dev/analysis/https-sensorykaplonsk-pl/smceppk6e11n7y1jrwpmxg?form_factor=mobile
***
