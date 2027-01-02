---
title: Jaki menedżer haseł wybrać? Polecam Bitwarden
description: "Bitwarden, KeePass, 1Password i Proton Pass: wady, zalety i ceny w 2027. Do tego 2 darmowe aplikacje 2FA i powody, by nie zapisywać haseł w Chrome."
date: 2027-01-02
kategorie:
  - Programy
tags:
  - bezpieczeństwo
  - hasła
  - bitwarden
  - keepass
  - 1password
  - proton pass
  - 2fa
draft: false
---

Masz jedno hasło do wszystkiego, prawda? No dobrze, trzy. To z wykrzyknikiem jest do banku.

<!--more-->

Problem polega na tym, że wystarczy wyciek z jednego sklepu z karmą dla kota, żeby ktoś spróbował tego samego hasła na Twojej poczcie. Robią to automaty, więc nie trzeba być nikim ważnym.

Rozwiązanie jest proste: do każdego konta inne, długie, losowe hasło. Nikt tego nie zapamięta, dlatego są menedżery haseł. Ja od lat korzystam z **Bitwardena** i większości osób polecam jego darmową wersję. Poniżej wyjaśniam dlaczego i pokazuję, kiedy lepiej wybrać coś innego.

## Zapisywanie haseł w przeglądarce to zły pomysł

Przeglądarka sama pyta: „Zapisać hasło?”. Klikasz „Tak” i masz spokój. Do czasu.

- **To pierwsze miejsce, w które zagląda złośliwe oprogramowanie.** Istnieje cała kategoria programów, tzw. infostealery, które wyciągają z przeglądarki hasła, ciasteczka i dane kart. Chrome ma na to dodatkowe zabezpieczenie, ale wykryty w grudniu 2026 [AmcaStealer potrafi je obejść](https://www.ghacks.net/2026/12/30/amcastealer-chrome-app-bound-encryption-bypass/).
- **Odblokowany komputer to często otwarty sejf.** Kto usiądzie przy Twoim biurku, może po prostu zalogować się na Twoje konta.
- **Jesteś przywiązany do jednej przeglądarki.** Hasło do programu na komputerze albo aplikacji w telefonie? Bywa różnie.

Uczciwie: menedżer haseł też nie uratuje zainfekowanego komputera. Jeśli wirus siedzi w systemie, a Ty odblokujesz sejf, masz problem. Ale zablokowany sejf z osobnym hasłem głównym to dużo trudniejszy cel niż hasła leżące w przeglądarce.

## „Zaloguj się przez Google” to też zły pomysł

Jeden przycisk i gotowe. Google, Facebook, Apple, co kto lubi. Wygodne, tylko że właśnie powiesiłeś wszystkie klucze na jednym haczyku.

- **Tracisz jedno konto, tracisz resztę.** Wystarczy blokada konta na Facebooku, na przykład przez pomyłkę automatu, i nie wejdziesz do serwisów, które z Facebookiem nie mają nic wspólnego.
- **Włamywacz dostaje pakiet.** Kto przejmie Twoje konto Google, wejdzie wszędzie tam, gdzie się nim logujesz.
- **Oddajesz dane.** Google czy Facebook wie, z jakich serwisów korzystasz, a serwis dostaje od nich co najmniej Twój e-mail i nazwisko.

Jest to lepsze niż jedno hasło „Kasia123” do wszystkiego. Ale przy menedżerze haseł założenie zwykłego konta trwa kilka sekund dłużej i nie zależysz od nikogo.

## Porównanie w skrócie

| Program | Dla kogo | Darmowa wersja | Cena płatnej wersji |
|---|---|---|---|
| **Bitwarden** | dla większości | tak, bez limitu haseł i urządzeń | 19,80 USD rocznie |
| **KeePass** | dla zaawansowanych | cały program jest darmowy | brak |
| **1Password** | dla ceniących wygodę | nie, 14 dni próby | 47,88 USD rocznie |
| **Proton Pass** | dla dbających o prywatność | tak, z ograniczeniami | 35,88 USD rocznie |

Ceny dotyczą planów dla jednej osoby przy płatności za rok. Sprawdzałem je na początku stycznia 2027, podatek może zostać doliczony.

## 1. Bitwarden: mój wybór

[Bitwarden](https://bitwarden.com/) działa na komputerze, w telefonie i jako dodatek do przeglądarki. Zapisujesz hasło w jednym miejscu, a masz je wszędzie.

![Sejf Bitwarden otwarty jako dodatek w przeglądarce Chrome, nazwy kont zasłonięte](bitwarden-sejf-w-przegladarce.webp)

**Zalety:**

- darmowa wersja bez limitu haseł i urządzeń
- otwarty kod, który każdy może sprawdzić
- obsługa kluczy dostępu (passkeys)
- możliwość udostępniania haseł jednej osobie za darmo
- można go postawić na własnym serwerze
- eksport danych, więc w każdej chwili możesz odejść

**Wady:**

- wygląda poprawnie i tyle, 1Password jest ładniejszy
- kody 2FA w sejfie, raporty o słabych hasłach i dostęp awaryjny są tylko w wersji płatnej
- wersja Premium podrożała w styczniu 2026 z 10 do 19,80 USD rocznie
- zapomnisz hasła głównego, tracisz dostęp do sejfu i obsługa Ci go nie przypomni

Jest jeszcze jedna sprawa, o której warto wiedzieć. W lutym 2026 badacze z ETH Zurich [opisali słabości](https://www.securityweek.com/password-managers-vulnerable-to-vault-compromise-under-malicious-server) kilku menedżerów w chmurze, w tym Bitwardena. Ataki zakładały, że przestępca w pełni przejął serwery firmy. Bitwarden podał, że z 10 zgłoszonych problemów siedem naprawił lub naprawia, a trzy uznał za świadome decyzje projektowe. Nie przestałem go używać, ale udawanie, że tematu nie ma, byłoby nie w porządku.

**Cena:** 0 zł. Premium kosztuje 19,80 USD rocznie, a plan rodzinny dla 6 osób 47,88 USD. [Cennik Bitwarden](https://bitwarden.com/pricing/).

**Polecam wersję darmową.** To nie jest wersja próbna, która po miesiącu zaczyna prosić o kartę. Masz w niej wszystko, czego potrzeba do normalnego korzystania z haseł.

## 2. KeePass: dla zaawansowanych

[KeePass](https://keepass.info/) działa odwrotnie. Nie ma konta, chmury ani firmy, która trzyma Twoje dane. Jest jeden zaszyfrowany plik i to Ty decydujesz, gdzie leży.

Oryginalny KeePass powstał dla Windowsa i wygląda, jakby dalej był rok 2005. Na komputer wygodniejszy jest [KeePassXC](https://keepassxc.org/), który działa na Windowsie, macOS i Linuksie. W telefonie ten sam plik otworzysz na przykład w KeePassDX (Android) albo Strongbox (iPhone).

**Zalety:**

- w pełni darmowy, z otwartym kodem
- baza haseł jest tylko u Ciebie
- działa bez internetu
- ogromne możliwości ustawień

**Wady:**

- synchronizację między komputerem i telefonem organizujesz sam
- kopia zapasowa to wyłącznie Twoja sprawa
- na każde urządzenie dobierasz osobny program
- mało przyjazny na początek

**Mój test:** jeśli słowa „plik KDBX na własnym serwerze” brzmią jak plan na miły wieczór, KeePass jest dla Ciebie. Jeśli brzmią jak awaria, wróć do punktu pierwszego.

## 3. 1Password: płatny i bardzo wygodny

[1Password](https://1password.com/) jest dopracowany i przyjemny w obsłudze. Oprócz hasła głównego używa też tajnego klucza, więc samo odgadnięcie hasła nie wystarczy, żeby otworzyć sejf na nowym urządzeniu.

**Zalety:**

- świetne aplikacje i wygodne wypełnianie formularzy
- dodatkowy tajny klucz
- Watchtower, czyli ostrzeżenia o słabych i wykradzionych hasłach
- dobry plan rodzinny ze wspólnymi sejfami

**Wady:**

- brak darmowej wersji
- zamknięty kod
- zgubisz tajny klucz i nie masz już zalogowanego urządzenia, robi się nieprzyjemnie
- w marcu 2026 podrożał o 12 USD rocznie

**Cena:** 3,99 USD miesięcznie za jedną osobę (47,88 USD rocznie) i 5,99 USD za rodzinę do 5 osób (71,88 USD rocznie). Nowi klienci płacą w pierwszym roku mniej: 2,99 i 4,49 USD miesięcznie. [Cennik 1Password](https://1password.com/pricing/password-manager).

## 4. Proton Pass: płatny, z naciskiem na prywatność

[Proton Pass](https://proton.me/pass) robi szwajcarska firma znana z Proton Mail. Jego najciekawsza funkcja to aliasy, czyli zastępcze adresy e-mail. Sklep dostaje alias, a nie Twój prawdziwy adres. Gdy zacznie spamować, wyłączasz alias i po sprawie.

**Zalety:**

- aliasy e-mail, 10 za darmo i bez limitu w wersji Plus
- otwarty kod
- darmowa wersja bez limitu haseł i urządzeń
- w wersji Plus kody 2FA i monitoring wycieków

**Wady:**

- droższy od Bitwarden Premium
- darmowa wersja ma tylko 2 sejfy i nie obejmuje kodów 2FA
- młodszy od reszty, powstał w 2023 roku

**Cena:** Pass Plus kosztuje 2,99 USD miesięcznie przy płatności za rok (35,88 USD), plan rodzinny dla 6 osób 4,99 USD miesięcznie (59,88 USD rocznie). [Cennik Proton Pass](https://proton.me/pass/pricing).

## Dwie darmowe aplikacje do 2FA

Hasło to jeden zamek. 2FA, czyli logowanie dwuskładnikowe, to drugi: oprócz hasła podajesz kod z telefonu, który zmienia się co 30 sekund. Nawet jeśli ktoś pozna Twoje hasło, bez kodu nie wejdzie.

Kody można trzymać w menedżerze haseł, ale bezpieczniej je rozdzielić: hasła w jednym miejscu, kody w drugim. Wtedy jedno włamanie nie otwiera wszystkiego.

### Ente Auth

[Ente Auth](https://ente.io/auth/) działa na Androidzie, iPhonie, Windowsie, macOS, Linuksie i w przeglądarce.

- **Zalety:** darmowa, otwarty kod, szyfrowana synchronizacja między urządzeniami, aplikacja na komputer, eksport kodów.
- **Wady:** do synchronizacji potrzebujesz konta, czyli masz kolejne hasło do zapamiętania. Bez konta też działa, ale o kopię dbasz sam.

### 2FAS

[2FAS](https://2fas.com/auth/) to prosta aplikacja na Androida i iPhone'a. Wybierz ją, jeśli wystarczy Ci telefon.

- **Zalety:** darmowa, otwarty kod, nie wymaga konta, działa bez internetu, kopia na iCloud lub Dysku Google. Ma dodatek do przeglądarki, więc zamiast przepisywać kod, potwierdzasz logowanie w telefonie.
- **Wady:** brak osobnej aplikacji na komputer, bez telefonu się nie zalogujesz. Kopię musisz włączyć, więc zrób to od razu.

## Jak zacząć w jeden wieczór

1. **Załóż darmowe konto** na [bitwarden.com](https://bitwarden.com/). Przy rejestracji możesz wybrać serwer w Unii Europejskiej.
2. **Wymyśl długie hasło główne.** Cztery lub pięć przypadkowych słów jest lepsze niż „Qw3rty!”. Nie używaj go nigdzie indziej.
3. **Zapisz je na kartce** i schowaj w domu. Serio. Haker z drugiego końca świata nie zajrzy Ci do szuflady.
4. **Zainstaluj dodatek do przeglądarki i aplikację w telefonie.**
5. **Przenieś hasła z przeglądarki.** Wyeksportuj je do pliku, zaimportuj do Bitwardena, a potem usuń plik i hasła z przeglądarki. Plik nie jest zaszyfrowany, więc nie zostawiaj go w Pobranych. Na koniec wyłącz w przeglądarce zapisywanie haseł.
6. **Włącz 2FA** w Bitwardenie, na poczcie i w mediach społecznościowych. Kod odzyskiwania do Bitwardena zapisz na tej samej kartce, a nie w samym Bitwardenie. Klucz zamknięty w sejfie, który otwiera, to słaby plan.
7. **Zmień najważniejsze hasła.** Zacznij od poczty, bo przez nią można zresetować całą resztę. Pozostałe zmieniaj przy okazji logowania.

## Co wybrać

- **Nie wiesz, co wybrać?** Darmowy Bitwarden.
- **Lubisz mieć wszystko u siebie i wiesz, jak zrobić kopię?** KeePass.
- **Chcesz wygody i nie przeszkadza Ci abonament?** 1Password.
- **Zależy Ci na ukrywaniu adresu e-mail?** Proton Pass.

Każdy z nich jest lepszy niż jedno hasło do wszystkiego. Nawet to z wykrzyknikiem.

*Tomasz Giemza*
