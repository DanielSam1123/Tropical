# 🌴 Paradise – Strona Biura Podróży

Responsywna strona landing page biura podróży zbudowana w HTML, SCSS i czystym JavaScript.

## Funkcjonalności

- Pełnoekranowa sekcja hero z efektem paralaksy
- Animowane menu hamburgera z płynnym wysuwaniem
- Sekcja "Marzenia" – naprzemienne układy zdjęć i tekstu
- Sekcja wysp – interaktywne karty z efektem obrotu (flip)
- Sekcja ofert – pakiety podróżne z efektami hover
- Karuzela opinii oparta na Slick Slider (autoplay, responsywna)
- Formularz kontaktowy
- Stopka z linkami do mediów społecznościowych i dynamicznym rokiem
- W pełni responsywna (podejście mobile-first)

## Technologie

| Technologia | Zastosowanie |
|---|---|
| HTML5 | Struktura strony |
| SCSS | Stylowanie |
| Vanilla JavaScript | Nawigacja, obserwator scrolla, animacje |
| jQuery + Slick Slider | Karuzela opinii |
| AOS | Animacje przy przewijaniu |
| Google Fonts | Czcionki (Open Sans, Dancing Script) |

## Jak uruchomić

1. Sklonuj repozytorium
```bash
   git clone https://github.com/DanielSam1123/Tropical.git
   cd Tropical
```

2. Otwórz plik `index.html` w przeglądarce

3. Aby edytować style, skompiluj SCSS:
```bash
   sass --watch sass/main.scss css/main.css
```

## Responsywność

| Breakpoint | Układ |
|---|---|
| < 576px | Mobile – jedna kolumna |
| ≥ 576px | Oferty i marzenia w 2 kolumnach |
| ≥ 768px | Wielokolumnowa stopka, karty wysp |
| ≥ 992px | Desktop – pełny układ |
| ≥ 1100px | Karty wysp w 3 kolumnach |

## Licencja

Licencja MIT
