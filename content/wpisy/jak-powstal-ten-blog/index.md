---
title: "Jak powstał ten blog: Hugo, PaperMod i GitHub Pages"
description: Blog bez bazy danych i bez panelu administracyjnego. Z czego się składa i jak trafia do sieci.
date: 2026-12-28
kategorie:
  - Narzędzia
tags:
  - hugo
  - github pages
  - obsidian
draft: true
---

Ten blog nie ma bazy danych ani panelu administracyjnego. Każdy wpis to zwykły plik tekstowy, a strona jest zestawem gotowych plików HTML.

<!--more-->

## Z czego się składa

- **Hugo** zamienia pliki tekstowe w gotową stronę.
- **PaperMod** odpowiada za wygląd: układ, tryb ciemny i wyszukiwarkę.
- **Obsidian** służy do pisania.
- **GitHub** przechowuje pliki i historię zmian.
- **GitHub Pages** udostępnia stronę w sieci.

## Jak wpis trafia na stronę

1. Piszę tekst w Obsidianie.
2. Wysyłam zmiany na GitHub.
3. GitHub Actions uruchamia Hugo i buduje stronę.
4. Nowa wersja pojawia się pod adresem bloga.

Dopóki w nagłówku pliku jest ustawienie `draft: true`, wpis się nie publikuje:

```yaml
title: "Tytuł wpisu"
draft: true
```

## Co to daje

Nie ma bazy danych do aktualizowania ani wtyczek do pilnowania. Wszystkie teksty są w plikach Markdown, więc można je przenieść do innego narzędzia bez eksportu.
