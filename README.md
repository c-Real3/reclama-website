# RecLama - animacja na GitHub Pages

## Struktura plików

```txt
/
├── index.html
├── style.css
└── assets/
    ├── reclama-mobile.mp4
    └── reclama-desktop.mp4
```

## Co zrobić po pobraniu paczki

1. Rozpakuj ZIP.
2. Do folderu `assets/` wrzuć swoje dwa skompresowane pliki:
   - `reclama-mobile.mp4`
   - `reclama-desktop.mp4`
3. Wrzuć całość do repozytorium GitHub.
4. W GitHub wejdź w:
   `Settings -> Pages -> Build and deployment`.
5. Wybierz:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
6. Zapisz ustawienia.

Mobile do 767 px szerokości ładuje `reclama-mobile.mp4`.
Wszystkie większe ekrany ładują `reclama-desktop.mp4`.
