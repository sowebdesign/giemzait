---
title: "Blog na Hugo zamiast WordPressa: 100/100 w teście Google krok po kroku"
description: Jak postawiłem bloga bez WordPressa i bez opłat za hosting. Hugo, GitHub Pages, Obsidian i Git, od pustego folderu do 100/100 w PageSpeed.
date: 2026-12-29
kategorie:
  - Narzędzia
tags:
  - hugo
  - github pages
  - obsidian
  - git
  - wordpress
  - pagespeed
aliases:
  - /jak-powstal-ten-blog/
draft: false
---

Chciałem prostego bloga. Tekst, kilka kategorii, wyszukiwarka i koniec. WordPress dałby mi do tego bazę danych, panel logowania, wtyczki i stałą listę rzeczy do aktualizowania. Trochę jak wynajęcie TIR-a, żeby przewieźć rower.

<!--more-->

Postawiłem więc bloga na Hugo i trzymam go za darmo na GitHubie. W teście Google PageSpeed dostał 100/100 we wszystkich czterech kategoriach, i to w wersji na telefon.

Poniżej cała droga, razem z błędami, które zrobiłem po drodze.

## Dlaczego nie WordPress

WordPress to dobre narzędzie. Problem w tym, że często wybieramy go z przyzwyczajenia, a nie z potrzeby.

Gdy wchodzisz na stronę WordPress serwer uruchamia kod, pyta bazę danych i dopiero odsyła wynik. Można to przyspieszyć wtyczką do cache, ale to kolejna rzecz do pilnowania. Hugo robi to raz, przy publikacji. Potem na serwerze leżą gotowe pliki.

| Cecha | WordPress | Hugo + GitHub Pages |
|---|---|---|
| Baza danych | tak | nie |
| Panel logowania | tak | nie |
| Aktualizacje | system, motyw, wtyczki | motyw i Hugo, kiedy chcę |
| Koszt hostingu | płatny | 0 zł |
| Pisanie | w przeglądarce | w dowolnym edytorze |
| Próg wejścia | niski | średni |

Nie ma panelu logowania, więc boty nie mają czego atakować. Do pilnowania zostaje konto na GitHubie, dlatego mam logowanie dwuskładnikowe.

**WordPress nadal ma sens**, gdy potrzebujesz sklepu, rezerwacji, kont użytkowników albo gdy stronę ma edytować ktoś, kto nie chce słyszeć o Gicie. GitHub Pages zresztą [nie jest przeznaczone do prowadzenia sklepu ani biznesu online](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits).

## Z czego składa się mój blog

- **Hugo** zamienia pliki tekstowe w stronę.
- **PaperMod** to darmowy motyw: tryb ciemny, wyszukiwarka, spis treści.
- **GitHub** przechowuje pliki i całą historię zmian.
- **GitHub Pages** udostępnia stronę w sieci.
- **Obsidian** to mój edytor.

Za samego bloga płacę tylko tyle, ile kosztuje domena, czyli 24 zł rocznie.

## Krok 1: folder i repozytorium

Potrzebujesz konta na GitHubie i programu GitHub Desktop. Tworzysz w nim repozytorium i wrzucasz do folderu dwie rzeczy: motyw [PaperMod](https://github.com/adityatelange/hugo-PaperMod) do `themes/PaperMod` oraz plik `hugo.yaml`. Na start wystarczy tyle:

```yaml
baseURL: https://twojadomena.pl/
title: Nazwa bloga
locale: pl-PL
defaultContentLanguage: pl
theme: PaperMod

params:
  env: production
  description: O czym jest blog, w jednym zdaniu.
  author: Imię i nazwisko
  mainSections: [wpisy]
```

Na darmowym koncie repozytorium musi być **publiczne**, inaczej GitHub Pages nie zadziała. W tym folderze nie przechowuj żadnych haseł ani prywatnych notatek. Szkice też są w repozytorium widoczne.

**Mój błąd:** GitHub Desktop założył repozytorium w podfolderze, a pliki bloga leżały poziom wyżej. Publikacja świeciła na zielono, a strona była pusta. Sprawdź, czy `hugo.yaml` widać na GitHubie od razu po wejściu do repozytorium.

## Krok 2: automatyczna publikacja

Hugo nie muszę mieć na komputerze. Robi to za mnie GitHub Actions: po każdym wysłaniu zmian uruchamia Hugo i publikuje gotową stronę.

1. W repozytorium wejdź w **Settings → Pages** i jako źródło wybierz **GitHub Actions**.
2. Dodaj plik `.github/workflows/publikacja.yml`. Mój możesz [skopiować z repozytorium](https://github.com/sowebdesign/giemzait/blob/main/.github/workflows/publikacja.yml).

Od tej pory publikacja to jedno kliknięcie.

## Krok 3: własna domena

Domenę mam w Hostido, więc tam zmieniłem DNS:

| Typ | Nazwa | Wartość |
|---|---|---|
| A | domena główna | `185.199.108.153` |
| A | domena główna | `185.199.109.153` |
| A | domena główna | `185.199.110.153` |
| A | domena główna | `185.199.111.153` |
| CNAME | `www` | `twojlogin.github.io` |

Stare rekordy A dla domeny i `www` trzeba usunąć. Rekordów poczty nie ruszaj. Potem wpisujesz domenę w **Settings → Pages** i zaznaczasz **Enforce HTTPS**. Certyfikat wystawia GitHub.

**Mój drugi błąd:** opublikowałem stronę, zanim HTTPS zaczął działać. Wszystkie linki i mapa witryny miały `http://`. Po podpięciu domeny zajrzyj do `twojadomena.pl/sitemap.xml` i sprawdź, czy adresy zaczynają się od `https://`.

## Krok 4: pisanie w Obsidianie

Folder z repozytorium otwieram w Obsidianie jako zwykły vault. Każdy wpis to folder z plikiem `index.md`, a nazwa folderu staje się adresem. Na górze pliku jest kilka pól:

```yaml
title: "Tytuł wpisu"
description: Jedno lub dwa zdania do wyników Google.
date: 2026-12-29
draft: true
```

Dopóki jest `draft: true`, wpisu nie ma na stronie.

W ustawieniach Obsidiana wyłącz **Wikilinki**. Linki w stylu `[[notatka]]` działają tylko w Obsidianie, na blogu zostaną zwykłym tekstem w nawiasach.

![Vault Obsidiana z Hugo](obsidian-hugo.webp)

## Krok 5: publikowanie przez Git

Żeby nie skakać między programami, zainstalowałem w Obsidianie wtyczkę **Git**. Piszę, zmieniam `draft` na `false`, uruchamiam polecenie (Ctrl+P) **Commit-and-sync** i po chwili wpis jest w sieci.

Automatyczną synchronizację mam wyłączoną. Tutaj każde wysłanie zmian to publikacja, a nie chcę, żeby pół zdania trafiło na stronę, bo poszedłem zrobić kawę.

Przy okazji mam kopię zapasową z historią. Każdą wersję każdego wpisu mogę przywrócić.

## Skąd wzięło się 100/100

Nie z magicznej wtyczki, tylko z tego, czego na stronie nie ma:

- **Zoptymalizowany kod.** Na stronie jest tylko to, czego potrzebuję.
- **Mało obrazków.** Na stronie głównej jest jedno małe zdjęcie i karty z tekstem.
- **Brak skryptów śledzących.** Nie ma Google Analytics, więc nie ma też banera cookies.
- **Gotowe pliki HTML.** Serwer niczego nie liczy.

Efekt: na symulowanym telefonie z wolnym internetem główna treść pojawia się po 0,8 sekundy.

Dla porządku: 100 w kategorii SEO nie oznacza pierwszego miejsca w Google. Oznacza, że technicznie nic nie przeszkadza. Resztę musi zrobić treść.

![Wynik PageSpeed 100/100](pagespeed-100.webp)

## Czy polecam

Tak, jeśli piszesz głównie teksty i nie przeraża Cię edycja pliku konfiguracyjnego. Pierwsze ustawienie wymaga cierpliwości. Ja korzystałem przy tym z pomocy Claude Code i dzięki temu poszło dużo szybciej. Od pomysłu do publikacji posta minęło mniej niż 2 godziny :-)

Nie, jeśli potrzebujesz sklepu albo chcesz wszystko wyklikać.

Zanim więc odruchowo zainstalujesz WordPressa, zadaj sobie jedno pytanie: co na tej stronie będzie się zmieniać oprócz tekstu? Jeśli nic, to TIR może zostać na parkingu.

Zdjęcie Hugo: [Komputer Świat](https://www.komputerswiat.pl/dom/rozrywka/pamietacie-ten-program-przyciagal-przed-telewizory-cala-polske/scp263e)

*Tomek Giemza*
