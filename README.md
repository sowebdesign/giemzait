# giemza.it

Blog zbudowany w Hugo z motywem PaperMod, publikowany przez GitHub Pages.

## Nowy wpis

1. W `content/wpisy/` utwórz folder. Jego nazwa będzie adresem, np. `moj-nowy-wpis` (małe litery, myślniki, bez polskich znaków).
2. W folderze utwórz notatkę `index` i wstaw szablon „Nowy wpis”.
3. Gdy tekst jest gotowy, zmień `draft: true` na `draft: false` i wyślij zmiany na GitHub.

## Nowy projekt lub notatka

Tak samo jak wpis, ale folder utwórz w `content/projekty/` albo `content/notatki/` i wstaw szablon „Nowy projekt” lub „Nowa notatka”.
Na stronie głównej widać 3 najnowsze z każdego działu. Nie trafiają do kategorii bloga. Adres to np. `giemza.it/notatki/nazwa-folderu/`.

To repozytorium jest publiczne: szkice też są w nim widoczne.
Prywatne notatki trzymaj w `_prywatne/`. Ten folder nie trafia na GitHub, więc nie ma też kopii zapasowej.

## Grafika udostępniania

`static/og-domyslny.jpg` (1200 × 630) pokazuje się przy linku wklejonym np. na Facebooku. Na samej stronie jej nie widać.

## Ustawienia

- Teksty strony głównej, autor, kontakt i linki: `hugo.yaml`
- Kolory i fonty: `assets/css/extended/giemza.css` (nagłówki Outfit, tekst Inter, pliki w `static/fonts/`, tylko znaki łacińskie, w tym polskie)
- Wygląd wzorowany na szablonie astro-cloudflare-starter (MIT, Milzam Shidqi Z)
- Motyw: PaperMod, commit `2ede2cd` z 20.12.2026. Folderu `themes/` nie edytuj.
- Hugo: 0.173.2, ustawione w `.github/workflows/publikacja.yml`
