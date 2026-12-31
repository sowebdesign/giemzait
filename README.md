# giemza.it

Blog zbudowany w Hugo z motywem PaperMod, publikowany przez GitHub Pages.

## Nowy wpis

1. W `content/wpisy/` utwórz folder. Jego nazwa będzie adresem, np. `moj-nowy-wpis` (małe litery, myślniki, bez polskich znaków).
2. W folderze utwórz notatkę `index` i wstaw szablon „Nowy wpis”.
3. Gdy tekst jest gotowy, zmień `draft: true` na `draft: false` i wyślij zmiany na GitHub.

To repozytorium jest publiczne: szkice też są w nim widoczne.
Prywatne notatki trzymaj w `_prywatne/`. Ten folder nie trafia na GitHub, więc nie ma też kopii zapasowej.

## Grafika udostępniania

`static/og-domyslny.jpg` (1200 × 630) pokazuje się przy linku wklejonym np. na Facebooku. Na samej stronie jej nie widać.

## Ustawienia

- Teksty strony głównej, autor, kontakt i linki: `hugo.yaml`
- Kolory i fonty: `assets/css/extended/giemza.css` (nagłówki Outfit, tekst Inter, pliki w `static/fonts/`)
- Oferta: `content/oferta/index.md`, kontakt: `content/kontakt/index.md` (e-mail i telefon: `hugo.yaml`), sekcja na głównej: `content/_index.md`.
  Nagłówek `##` zaczyna sekcję, lista `-` zamienia się w karty, a lista `1.` w kroki.
- Wygląd wzorowany na szablonie astro-cloudflare-starter (MIT, Milzam Shidqi Z)
- Motyw: PaperMod, commit `2ede2cd` z 20.12.2026. Folderu `themes/` nie edytuj.
- Hugo: 0.173.2, ustawione w `.github/workflows/publikacja.yml`
