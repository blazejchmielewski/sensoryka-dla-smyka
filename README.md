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
| `img/` | Obrazki strony (WebP) |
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

---

## 🎯 Do zrobienia — SEO

### 🔴 Wysoki priorytet
- [x] `[wydajność]` Wyciągnąć obrazki z kodu (base64) do osobnych plików WebP
- [ ] `[lokalne-seo]` Dodać pełny adres pracowni (ulica, numer, godziny otwarcia)
- [ ] `[lokalne-seo]` Dodać dane strukturalne schema.org (`LocalBusiness`)
- [ ] `[treść]` Ujednolicić nazwę: „Sensoryka dla Smyka” vs „Sensoryka Płońsk”
- [ ] `[treść]` Dodać frazę i lokalizację do nagłówka `<h1>`

### 🟡 Średni priorytet
- [ ] `[meta]` Dodać `canonical` na każdej podstronie
- [ ] `[meta]` Dodać tagi Open Graph (podgląd linku na Facebooku)
- [ ] `[meta]` Dodać favicon
- [ ] `[infra]` Dodać `robots.txt` i `sitemap.xml`

### 🟢 Drobne
- [x] `[wydajność]` Usunąć animację `.reveal` z sekcji hero
- [ ] `[treść]` Kotwice w linkach stopki (np. `oferta.html#diagnoza-si`)
- [x] `[kod]` Poprawić hierarchię nagłówków (`h4`/`h5`)
- [ ] `[kod]` Usunąć nieaktualne komentarze TODO

---

## 📊 Wyniki pomiarów
1. [Raport z 1 gru 2026, 20:28:41] — przed optymalizacją obrazków
https://pagespeed.web.dev/analysis/https-sensorykaplonsk-pl/0ibn1yxy6xsxa41g7a8dmq?form_factor=mobile
***
2. [Raport z 1 gru 2026, 20:28:41] — Po optymalizacji obrazków
https://pagespeed.web.dev/analysis/https-sensorykaplonsk-pl/c23ymvatghtk09szgp5djw?form_factor=desktop
***
3. [Raport z … — uzupełnić] — Po szybkiej rundzie technicznej
> 📝 Asynchroniczne czcionki z dopasowanymi czcionkami zastępczymi, mocniejsza kompresja WebP (~100 KB zamiast ~190 KB), poprawiony kontrast kolorów, właściwa hierarchia nagłówków oraz logo w naturalnych proporcjach i hero bez animacji wejścia.

(link do raportu)
***
