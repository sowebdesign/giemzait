---
title: Dlaczego używam Far Managera i Total Commandera
description: "Far Manager i Total Commander: SFTP na kluczach, szybka edycja, wtyczki i bezpieczeństwo. Do tego porównanie z Double Commanderem i innymi programami."
date: 2027-01-02
kategorie:
  - Programy
tags:
  - far manager
  - total commander
  - double commander
  - sftp
  - windows
draft: false
---

Far Manager wygląda jak program z czasów DOS-a. Dwa panele, tekst, niebieskie tło i żadnych ikonek. Używam go, bo w jednym oknie mam pliki, wiersz poleceń, edytor i połączenie z serwerem. Obok niego mam Total Commandera i też go używam. Poniżej piszę, co robię w którym i co wybrać, jeśli żaden z nich Ci nie pasuje.

<!--more-->

## Czym jest Far Manager

Far to dwupanelowy menedżer plików działający w konsoli Windows. Nazwa to skrót od *File and ARchive Manager*. Pierwszą wersję wydał w 1996 roku Eugene Roshal, ten od formatu RAR, a od 2000 roku program rozwija Far Group. Dziś jest [darmowy i otwarty, na licencji BSD](https://github.com/FarGroup/FarManager), i ma polską wersję językową.

Obsługa jest klawiaturowa i każdy, kto pamięta Norton Commandera, poczuje się jak w domu:

| Klawisz | Co robi |
|---|---|
| `F3` / `F4` | podgląd / edycja pliku |
| `F5` / `F6` | kopiowanie / przenoszenie i zmiana nazwy |
| `F7` / `F8` | nowy folder / usuwanie |
| `F11` | menu wtyczek |
| `Alt+F1` / `Alt+F2` | wybór dysku w lewym / prawym panelu |
| `Ctrl+O` | ukrywa panele i pokazuje konsolę |

Najbardziej lubię to ostatnie. Pod panelami jest prawdziwy wiersz poleceń. Wchodzę do folderu, wpisuję `git status` albo `hugo server`, widzę wynik i wracam do plików. Nie muszę otwierać osobnego terminala.

## SFTP na kluczach, bez hasła

Sam Far ma w zestawie zwykłego klienta FTP. Do SFTP doinstalowuje się darmową wtyczkę [NetBox](https://github.com/michaellukashov/Far-NetBox). Nie jest to przypadkowy dodatek: NetBox powstał na kodzie WinSCP i PuTTY, czyli programów, których od lat używa się do łączenia z serwerami. Oprócz SFTP obsługuje SCP, FTPS, WebDAV i Amazon S3. Jest też aktualizowany: w 2026 roku dostał [nowsze wersje WinSCP, OpenSSL i PuTTY](https://github.com/michaellukashov/Far-NetBox/releases).

SFTP szyfruje całe połączenie, a zamiast hasła mogę użyć pary kluczy. Klucz publiczny leży na serwerze, prywatny zostaje na moim komputerze i nigdy nie jest wysyłany. Nie ma więc hasła, które ktoś mógłby podejrzeć albo odgadnąć.

Klucz generuję narzędziem wbudowanym w Windows:

1. W PowerShellu wpisz `ssh-keygen -t ed25519` i ustaw hasło do klucza.
2. Zawartość pliku `id_ed25519.pub` z folderu `.ssh` dodaj na serwerze, zwykle w panelu hostingu.
3. W Farze naciśnij `F11`, wybierz NetBox i utwórz sesję SFTP.
4. W ustawieniach sesji wskaż klucz prywatny, czyli plik `id_ed25519` bez rozszerzenia. Jeśli wtyczka zaproponuje konwersję do formatu `.ppk`, zgódź się.

Przy pierwszym połączeniu program pokaże odcisk klucza serwera. Warto go porównać z tym, który podaje hosting, zamiast od razu klikać „Tak”.

Od tej chwili serwer jest po prostu drugim panelem. `F5` wysyła plik, `F4` otwiera go do edycji.

## Szybka edycja z kolorowaniem składni

Far ma własny edytor. Ustawiam kursor na pliku, naciskam `F4`, zmieniam, co trzeba, zapisuję przez `F2` i wychodzę klawiszem `Esc`. Przy poprawce jednej linijki w konfiguracji trwa to krócej niż uruchomienie dużego edytora kodu. `Shift+F4` tworzy nowy plik.

Tak samo działa to na serwerze. Otwieram plik przez SFTP, poprawiam i zapisuję, a wtyczka odsyła go z powrotem. Nie muszę go ręcznie pobierać i wysyłać. Przed zmianą ważnego pliku na działającej stronie i tak robię kopię.

Składnię koloruje wtyczka [FarColorer](https://github.com/colorer/FarColorer), dołączona do Fara, więc niczego nie trzeba doinstalowywać. Rozpoznaje popularne języki, między innymi HTML, CSS, JavaScript i PHP. Jedno ograniczenie: kolory są w edytorze pod `F4`, a w zwykłym podglądzie pod `F3` już nie.

Total Commander pod `F4` domyślnie otwiera Notatnik, ale można tam ustawić dowolny edytor, na przykład Notepad++. To też dobre rozwiązanie, tylko że edytor jest wtedy osobnym programem.

![far-manager](far-manager.jpg)

## Rozszerzalność

Archiwa, FTP, przeglądanie sieci i kolorowanie składni to w Farze wtyczki dołączone do programu. Kolejne można pobrać z katalogu [PlugRing](https://plugring.farmanager.com). Do tego dochodzą makra w języku Lua: nagrywam serię klawiszy i przypisuję ją do skrótu, a bardziej złożone rzeczy można napisać ręcznie. Kto programuje, może tworzyć własne wtyczki, także w .NET i PowerShellu.

Total Commander też ma mnóstwo wtyczek: do archiwów, podglądu, systemów plików i dodatkowych kolumn. Różnica jest w charakterze. Far jest bliżej narzędzia, które sam sobie programujesz. Total Commander jest bliżej gotowego programu, do którego dokładasz klocki.

## Far Manager a Total Commander

| | Far Manager | Total Commander |
|---|---|---|
| Interfejs | konsola, tekst | okna, ikony, pasek przycisków |
| Cena | darmowy | shareware, 30 dni testów, potem [ok. 50 euro](https://www.pcwelt.de/article/1141552/total-commander.html) |
| Kod źródłowy | otwarty | zamknięty |
| SFTP | wtyczka NetBox | osobna wtyczka od autora programu |
| Logowanie kluczem SSH | tak | tak |
| Edytor pod `F4` | wbudowany, z kolorowaniem składni | zewnętrzny, do wyboru |
| Automatyzacja | makra Lua, wtyczki | przyciski, własne polecenia, wtyczki |
| Próg wejścia | wysoki | średni |
| Pochodzenie | Rosja | Szwajcaria |

**Total Commander wygrywa**, gdy potrzebuję narzędzi pod ręką. Zbiorcza zmiana nazw, porównywanie i synchronizacja katalogów czy podgląd miniatur są w nim gotowe i wygodne. Łatwiej go też polecić komuś, kto całe życie używał Eksploratora. Licencję kupuje się raz, a [aktualizacje są dla zarejestrowanych użytkowników darmowe](https://www.pcwelt.de/article/3105544/total-commander-11-57-ist-da-geniales-tool-in-neuer-version.html).

**Far wygrywa**, gdy pracuję z klawiatury, w konsoli i na serwerze albo chcę szybko coś poprawić w pliku. Jest lekki i nie odrywa mnie od wiersza poleceń.

Nie traktuję ich więc jak konkurentów. Skróty są podobne, więc przesiadka z jednego na drugi nic nie kosztuje.

## Far jest rosyjski. Czy to problem?

Tak, Far Manager ma rosyjskie korzenie. Rozumiem, że ktoś z tego powodu go nie zainstaluje, i nie zamierzam nikogo przekonywać na siłę.

Sam patrzę na to inaczej. Gdybym miał oceniać programy po tym, co robi rząd kraju, z którego pochodzą, musiałbym odstawić też amerykańskie. Stany Zjednoczone również atakują inne państwa. W lutym 2026 roku razem z Izraelem [rozpoczęły naloty na Iran](https://www.cfr.org/global-conflict-tracker/conflict/confrontation-between-united-states-and-iran). Mimo to nikt nie odinstalowuje z tego powodu Windowsa. Nie usprawiedliwia to ani jednych, ani drugich. Po prostu autor menedżera plików to nie to samo co rząd jego kraju.

Ważniejsze jest dla mnie pytanie, czy program jest bezpieczny. Moim zdaniem Far jest pod tym względem równie godny zaufania jak Total Commander:

- **Kod Fara jest publiczny.** Każdy może go przejrzeć i samodzielnie skompilować. W Total Commanderze trzeba zaufać autorowi, który pracuje na to zaufanie od lat 90.
- **Far ma czystą historię.** W bazie znanych podatności figuruje [jedna luka, z 2003 roku](https://cvefeed.io/vuln/product/82254/rarlabfar_manager). Brak zgłoszeń nie jest gwarancją, ale to dobry znak. W Total Commanderze też znajdowano błędy, jak w każdym popularnym programie.
- **Oba są tak bezpieczne, jak to, co do nich doinstalujesz.** Wtyczka ma te same uprawnienia co program.

Dlatego trzymam się kilku zasad: pobieram programy tylko z oficjalnych stron ([farmanager.com](https://www.farmanager.com) i [ghisler.com](https://www.ghisler.com)), instaluję tylko potrzebne wtyczki, aktualizuję je razem z programem i nie pracuję na co dzień jako administrator.

## A co z innymi programami?

### Okienkowe

- **Double Commander** to darmowy i otwarty program wzorowany na Total Commanderze. Działa na Windows, Linuksie i macOS. Jeśli chcesz wygody Total Commandera bez płacenia albo pracujesz na kilku systemach, zacznij od niego.
- **Directory Opus** jest płatny i bardzo rozbudowany, pomyślany jako pełny zamiennik Eksploratora. Można go [testować 30 dni, z opcją przedłużenia do 60](https://gpsoft.com.au/). Jeśli potrzebujesz tylko dwóch paneli, to armata na muchę.
- **XYplorer** też jest płatny: [34,95 dolara z rokiem aktualizacji albo 69,95 dolara z dożywotnimi](https://xyplorer.com/). Bliżej mu do ulepszonego Eksploratora niż do Norton Commandera.
- **WinSCP** jest darmowy i służy głównie do połączeń z serwerami. Jeśli chodzi Ci tylko o SFTP, wystarczy.

### Konsolowe

- **Midnight Commander** to klasyk z Linuksa. Na Windows działa jako [osobny port](https://sourceforge.net/projects/mcwin32/), też z obsługą SFTP. Na serwerze z Linuksem jest świetny, ale na Windows Far pasuje mi bardziej, bo od początku powstawał dla tego systemu.
- **Yazi** to nowoczesny i szybki menedżer napisany w Ruście, z podglądem plików i skrótami w stylu Vima. Jego autorzy zaznaczają, że [wsparcie dla Windows jest na wczesnym etapie](https://yazi-rs.github.io/docs/installation). Nie ma też klasycznego układu dwóch paneli.

## Co wybrać

- Lubisz klawiaturę i konsolę, łączysz się z serwerami: **Far Manager**.
- Chcesz dopracowanego programu z okienkami i możesz zapłacić: **Total Commander**.
- Chcesz czegoś podobnego za darmo: **Double Commander**.
- Potrzebujesz tylko SFTP: **WinSCP**.

Ja zostaję przy dwóch pierwszych. Far otwieram do pracy z serwerem i konsolą, a Total Commandera do większych porządków w plikach. Jeśli nigdy nie używałeś Fara, daj mu tydzień. Pierwszego dnia będzie dziwnie, a potem zaczniesz naciskać `F5` w Eksploratorze i dziwić się, że nic się nie kopiuje.
