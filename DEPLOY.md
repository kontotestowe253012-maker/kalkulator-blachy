# Instrukcja Wdrożenia na Netlify

## Szybkie wdrożenie (5 minut)

### Krok 1: Przygotuj GitHub
1. Utwórz konto na GitHub (https://github.com)
2. Utwórz nowe repozytorium o nazwie `kalkulator-blachy`
3. Wrzuć pliki z tego projektu do repozytorium

### Krok 2: Połącz z Netlify
1. Przejdź na https://netlify.com
2. Kliknij "Sign up" i zaloguj się przez GitHub
3. Kliknij "New site from Git"
4. Wybierz repozytorium `kalkulator-blachy`
5. Kliknij "Deploy"

### Krok 3: Gotowe!
Netlify automatycznie wdroży aplikację i przypisze Ci adres URL:
- `https://kalkulator-blachy.netlify.app` (lub podobny)

## Pliki do wrzucenia na GitHub:
- index.html
- app.js
- styles.css
- manifest.json
- service-worker.js
- package.json
- README.md
- netlify.toml
- .gitignore

## Wskazówki:
- Aplikacja jest w pełni statyczna - nie wymaga budowania
- Netlify automatycznie obsługuje redirecty (zobacz netlify.toml)
- Możesz kupić domenę i przypisać ją do aplikacji
- Darmowy plan Netlify wystarczy dla tej aplikacji

## Pomoc:
Jeśli masz problemy, odwiedź https://docs.netlify.com
