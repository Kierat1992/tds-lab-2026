# Laboratorium 1 – Podstawy pracy z agentem

**Repozytorium:** https://github.com/Kierat1992/tds-lab-2026

**Aplikacja · model · poziom rozumowania:** Claude Code (aplikacja desktop) · Opus 5.5 · Extra

**Końcowy raport (po zmianie etykiety, etap 2):** [project/results/exercise-summary-etap2.json](project/results/exercise-summary-etap2.json)

**Raport z etapu 1 (przed zmianą, zostawiony do porównania):** [project/results/exercise-summary.json](project/results/exercise-summary.json)

**Zapis sesji:** [sesje/](sesje/)

## 1. Zlecenie: wynik, granice, odbiór

- **Wynik:** raport JSON dla `project/data/exercise.csv`, zapisany w `project/results/exercise-summary.json`.
- **Granice:**
  - Etap 1: bez zmian w kodzie (`describe_data.py`), danych (`data/`) i testach (`tests/`). Jedyny nowy plik to raport utworzony przez skrypt.
  - Etap 2: zmiana etykiety **jednej** wiadomości z `ham` na `spam`, bez ruszania innych pól, kodu i testów, a potem uzyskanie aktualnego raportu. Liczebności w raporcie nie wolno poprawiać ręcznie.
  - Na mój wniosek w etapie 2 stary raport został bez zmian, a nowy powstał obok, w osobnym pliku.
- **Odbiór:** agent miał pokazać:
  - katalog roboczy i wersję Pythona,
  - dokładne polecenie, wydruk i kod wyjścia,
  - treść raportu odczytaną z pliku po uruchomieniu,
  - porównanie `input_file` z wejściem z polecenia i wyjaśnienie liczebności,
  - polecenie i wynik testu,
  - kroki, których nie wykonał.

## 2. Jak powstał raport

- **Wejście:** `project/data/exercise.csv`, 8 wiadomości. Jego `sha256` (`95e9049f…`) był zgodny z `data/manifest.json`, więc była to oryginalna, niezmieniona paczka.
- **Polecenie** (z README, uruchomione z katalogu `project/`):
  ```bash
  python3 describe_data.py --data data/exercise.csv --out results/exercise-summary.json
  ```
- **Narzędzie:** Bash w Claude Code. Model wybrał polecenie, aplikacja wykonała je narzędziem Bash, mój komputer uruchomił skrypt, a wydruk i kod wyjścia wróciły do modelu.
- **Środowisko wykonania:** mój komputer, nie chmura:
  - Linux w WSL2 (Ubuntu-24.04, jądro `6.18.58.1-microsoft-standard-WSL2`), w piaskownicy aplikacji,
  - interpreter `/usr/bin/python3`, Python 3.12.3,
  - katalog roboczy `.../TDS_lab/lab1/project`.
- **Wynik procesu:** kod wyjścia **0**, wydruk `Report saved: .../results/exercise-summary.json` oraz `Messages: 8; labels: {'ham': 5, 'spam': 3}`.
- **Skąd wiem, że raport jest z tego uruchomienia:**
  - przed uruchomieniem folder `results/` nie istniał,
  - plik ma czas zapisu 06:26:38, czyli z tego wywołania,
  - `input_file` w raporcie jest równy `realpath data/exercise.csv`.
- **Liczebności:** `total_messages: 8` = `ham: 5` + `spam: 3`.
  - Niezależne liczenie modułem `csv` dało to samo, a w kolumnie `label` były tylko wartości `'ham'` i `'spam'`.
  - Plik ma 203 linie fizyczne, ale tylko 8 rekordów, bo tekst każdej wiadomości zajmuje kilka linii (rekordy zajmują od 17 do 31 linii pliku). Liczenie linii zamiast rekordów dałoby zły wynik.
- **Raport z etapu 1:** [project/results/exercise-summary.json](project/results/exercise-summary.json). Raport końcowy (po etapie 2) opisuję w pkt 5.

## 3. Wyjaśniony fragment

**Plik i miejsce:** `project/describe_data.py`, linie 13–32 (funkcja `describe`: wczytanie pliku, parsowanie CSV i kontrola poprawności rekordów) oraz linia 36 (`input_sha256`).

**Dlaczego ten fragment:** uczę się pisać skany datasetu pod EDA (pliki, ich typy i „zdrowie”). Ten fragment to właśnie kontrola zdrowia jednego pliku z danymi, a od niego zależą liczebności w raporcie i zachowanie programu przy błędzie.

**Własne wyjaśnienie:**
- Funkcja dostaje ścieżkę do pliku (obiekt `Path`) i wczytuje go jako surowe bajty (`read_bytes()`).
- Bajty dekoduje do tekstu UTF-8. `StringIO` robi z tego tekstu „plik w pamięci”, a `csv.DictReader` zamienia go na rekordy w postaci słowników (nazwa kolumny → wartość).
- `newline=""` **wyłącza** tłumaczenie końców linii. Dzięki temu moduł `csv` sam rozpoznaje entery wewnątrz cudzysłowów, a wiadomość na wiele linii to jeden rekord.
- Najpierw sprawdzany jest nagłówek: kolumny muszą być dokładnie `message_id, text, label`.
- Potem pętla sprawdza każdy rekord po kolei:
  1. **kompletność:** brakujące albo nadmiarowe pole, pole puste albo z samych białych znaków (`strip()` usuwa spacje i entery z brzegów),
  2. **unikalność** `message_id` (zbiór `seen_ids`),
  3. **dozwoloną etykietę:** tylko klucze słownika `counts`, czyli `ham` i `spam`.
- Rekord, który przejdzie wszystkie kontrole, trafia do `seen_ids` i dolicza 1 do licznika **swojej etykiety**. Łączna liczba wiadomości jest liczona dopiero w raporcie (`sum(counts.values())`).
- **Pierwszy** błędny rekord przerywa cały program: `ValueError`, komunikat `Error: ...` i kod wyjścia 1. Raport wtedy nie powstaje.
- Warunek z linii 31 działa tylko wtedy, gdy w pliku nie ma żadnego rekordu, a nie wtedy, gdy wszystkie rekordy są złe.
- `sha256` z linii 36 to odcisk pliku z chwili uruchomienia. Sam niczego nie unieważnia, ale pozwala sprawdzić, czy raport dotyczy aktualnej wersji danych.
- Dlaczego nie pandas: projekt używa tylko biblioteki standardowej, bez instalacji. Pandas domyślnie jest pobłażliwy: puste pola i brakujące wartości zamienia po cichu na `NaN`, a duplikatów nie zgłasza. Te kontrole i tak trzeba by dopisać ręcznie.

**Mały przypadek:** plik `case.csv` z trzema wiadomościami (`m1` ham, `m2` z etykietą **`Spam`** z wielkiej litery, `m3` spam). W miejscu `--out` leży już raport z wcześniejszego, udanego uruchomienia na innych danych.

- **Przewidywanie:** program dojdzie do końca, bo kolumny, etykiety i unikalne id się zgadzają, i zapisze nowy raport. Nie wiedziałem, jaki numer pojawi się w komunikacie.
- **Sprawdzenie:** bezpieczna próba w katalogu tymczasowym, poza projektem, bez zmiany plików projektu.
  1. Najpierw powstał „stary” raport z danych testowych (`tests/fixtures/messages.csv`), z kodem 0.
  2. Potem uruchomiłem skrypt na `case.csv` z tym samym `--out`.
- **Wynik:**
  - komunikat `Error: Record 2: label must be ham or spam.`, kod wyjścia **1**,
  - plik `--out` bez zmian: ten sam hash pliku (`c6033d58…`) i ten sam czas zapisu, a `input_file` dalej wskazywał dane testowe, a nie `case.csv`,
  - rekord `m2` zaczyna się w **linii 5** pliku, a komunikat mówi `Record 2`, więc numer oznacza rekord, a nie linię.
- **Wniosek:**
  - Nie zauważyłem wielkości liter. Porównanie etykiet jest dokładne, znak po znaku, więc `Spam` ≠ `spam`.
  - Jeden zły rekord przerywa całe uruchomienie i nie powstaje raport częściowy.
  - Po nieudanym uruchomieniu stary raport dalej leży na dysku i wygląda normalnie. O tym, czy raport jest aktualny, świadczą kod wyjścia, komunikat oraz `input_file` i `input_sha256`, a nie sama obecność pliku.
  - Nawyk do EDA: zanim zacznę liczyć, wypisuję unikalne wartości kolumny przez `repr()` (albo `value_counts()`), żeby zobaczyć warianty pisowni i ukryte spacje.

## 4. Gotowy test

- **Polecenie** (z katalogu `project/`):
  ```bash
  python3 -m unittest discover -s tests -v
  ```
- **Wynik:** `test_cli_writes_expected_counts ... ok`, `Ran 1 test in 0.033s`, `OK`, kod wyjścia **0**.
- **Czego dotyczyło sprawdzenie:**
  - Test uruchamia `describe_data.py` jako osobny proces na 3 syntetycznych wiadomościach z `tests/fixtures/messages.csv` (2 ham i 1 spam, każda na kilka linii) i zapisuje raport w katalogu tymczasowym.
  - Sprawdza, czy proces skończył się kodem 0, czy raport powstał, czy `input_file` wskazuje na ten plik testowy i czy liczebności to 3 / 2 / 1.
  - Oczekiwane wartości są wpisane w teście na sztywno, a nie liczone przez testowany program.
  - Test nie czyta i nie nadpisuje mojego `exercise-summary.json`: czas zapisu raportu po teście się nie zmienił.
- **Zakres:** test potwierdza poprawność na tym małym wejściu. Nie dowodzi poprawności dla każdego zbioru danych i nic nie mówi o jakości przyszłego modelu.

## 5. Etap 2: zmiana etykiety

- **Zmieniona wiadomość:** `exercise-008` (`[ILUG] Sun Solaris..`), etykieta **`ham` → `spam`**. To celowa zmiana na potrzeby ćwiczenia, a nie ocena treści wiadomości.
- **Jak zmieniono:** `sed -i '203s/^",ham$/",spam/' data/exercise.csv`, czyli zamiana tylko w ostatniej linii tego rekordu.
  - `git diff` pokazał 1 zmienioną linię.
  - Porównanie pole po polu z wersją z repozytorium pokazało 1 zmienione pole (`label` w `exercise-008`).
  - Pierwsza próba zmiany narzędziem Edit usunęła przy okazji spację w separatorze podpisu `-- `, czyli zmieniła też pole `text`. Wykryła to weryfikacja. Plik przywróciliśmy z gita (`git checkout`) i zmianę zrobiliśmy jeszcze raz.
  - Po zmianie nie uruchamialiśmy programu ani testu i nie ruszaliśmy raportu.
- **Czy stary raport opisuje aktualne dane:** nie. Raport to zapis stanu z chwili uruchomienia i sam się nie aktualizuje. Dowód: hash pliku po zmianie (`80706ce8…`) jest inny niż `input_sha256` w starym raporcie (`95e9049f…`).
- **Oczekiwana zmiana:** `ham` 5 → 4, `spam` 3 → 4, `total_messages` bez zmian (8), bo zmieniła się etykieta, a nie liczba wiadomości. `input_sha256` się zmieni, `input_file` zostanie ten sam.
- **Wybrane operacje i powód:**
  1. Porównanie hasha pliku danych z `input_sha256` w starym raporcie, jako dowód, że stary raport jest nieaktualny.
  2. Ponowne uruchomienie skryptu, bo to jedyny sposób na liczebności dla aktualnych danych. Wynik zapisałem do **osobnego pliku**, żeby stary raport został do porównania:
     ```bash
     python3 describe_data.py --data data/exercise.csv --out results/exercise-summary-etap2.json
     ```
  3. Odczyt nowego raportu i sprawdzenie, czy pochodzi z tego uruchomienia: kod wyjścia, czas zapisu, `input_file` i `input_sha256` równy aktualnemu hashowi pliku.
  4. Porównanie przed i po z przewidywaniem.
  - Pominąłem ponowny test, bo nie był wymagany, a test działa na swoich danych syntetycznych i nie czyta `exercise.csv`. Liczebności w raporcie nie poprawiałem ręcznie.
- **Wynik nowego uruchomienia:**
  - kod wyjścia **0**, wydruk `Messages: 8; labels: {'ham': 4, 'spam': 4}`,
  - raport [project/results/exercise-summary-etap2.json](project/results/exercise-summary-etap2.json) zapisany o 06:40:53,
  - `input_sha256` = `80706ce8…`, czyli aktualny hash danych, a `input_file` = `.../project/data/exercise.csv`,
  - stary raport nietknięty: ten sam czas zapisu (06:26:38) i ten sam hash pliku.

| pole | przed (06:26:38) | po (06:40:53) | zmiana | przewidywanie |
|---|---|---|---|---|
| `total_messages` | 8 | 8 | 0 | 8 ✓ |
| `ham` | 5 | 4 | −1 | 4 ✓ |
| `spam` | 3 | 4 | +1 | 4 ✓ |
| `input_file` | `.../data/exercise.csv` | ten sam | bez zmian | bez zmian ✓ |
| `input_sha256` | `95e9049f…` | `80706ce8…` | inny | zmieni się ✓ |

**Wniosek:**
- Zmiana jednej etykiety przeniosła jedną wiadomość z `ham` do `spam`, a łączna liczba się nie zmieniła.
- Stary raport nie zmienił się sam, ponieważ aktualny wynik daje dopiero nowe uruchomienie.
- To, z której wersji danych pochodzi raport, potwierdzają kod wyjścia, czas zapisu i `input_sha256` zgodny z aktualnym plikiem.
- Oryginalna wersja danych jest w historii gita, więc zmianę na tej kopii ćwiczeniowej da się cofnąć.
