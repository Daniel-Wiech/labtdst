# Sprawozdanie

- **Link do raportu:** https://github.com/Daniel-Wiech/labtdst/blob/main/lab1/project/results/exercise-summary.json
- **Model:** Gemini 3.8 Flash Medium (Antigravity), Gemini 4 Carbon · Medium

---

## Zadanie 1: Jaki wynik zlecono, jakie zmiany były dozwolone i o jakie informacje do odbioru poproszono agenta?

Zlecono wynik wygenerowania raportu exercise-summary.json, który powstał z pliku exercise.csv. 
W etapie 1 był zakaz modyfikacji kodu i danych zaś w etapie 2 była zmiana etykiety ze ham na spam.
Do odbioru poproszono agenta o wyjaśnienie działania funkcji i i nstrukcji uruchomienia, znaczenie pól w pliku csv, zawartość raportu oraz wynik testu.

---

## Zadanie 2: Jak powstał raport? Wskaż wejście, polecenie, narzędzie, środowisko wykonania i wynik procesu. Dodaj link do końcowego raportu i wyjaśnij jego liczebności.

wejście exercise.csv

polecenie: python describe_data.py --data data/exercise.csv --out results/exercise-summary.json

Narzędzie: terminal windows

środowikso: Windows 11

Wynik: kod 0 + potwierdzenie zapisu pliku

Końcowy raport: 
https://github.com/Daniel-Wiech/labtdst/blob/main/lab1/project/results/exercise-summary.json

8 wiadomości emaiil, 4 ham, 4 spam

---

## Zadanie 3: Który fragment dokumentacji lub kodu wyjaśniłeś? Podaj plik i miejsce, własne wyjaśnienie oraz mały przypadek: przewidywanie, sposób sprawdzenia i wniosek.

Wyjaśniłem funkcję describe(input_path)
Funkcja wczytuje CSV, sprawdza nagłówki jak message_id, text i label, sprawdza unikalność message_id i poprawność etykiet po czym zwraca liczebności

Jest to funkcja opisująca i sprawdzająca dane z pliku csv do dalszego procesowania.  

Przewidywanie - wyliczenie stosunku liczby kategorii do wszystkich wiadomości np dla 5 ham i 3 spam będzie to 62.5% i 37,5%.

---

## Zadanie 4: Jak uruchomiono gotowy test, jaki był wynik i czego dotyczyło sprawdzenie?

uruchomiono poleceniem:
python -m unittest discover -s tests -v

zaś wynik to 
test_cli_writes_expected_counts (test_report.ReportTest.test_cli_writes_expected_counts)
The CLI saves a report for the intended input with counts 3 / 2 / 1. ... ok

Ran 1 test in 0.329s

OK


Test polegał na 3 syntetycznych wiadomościach z messages.csv i sprawdził kod wyjścia "0", wykonanie pliku JSON, sprawdzenie zgodności liczebności 2 ham i 1 spam

- `test-001` z etykietą `ham`,
- `test-002` z etykietą `spam`,
- `test-003` z etykietą `ham`.
---

## Zadanie 5: Jaką etykietę zmieniono w etapie 2? Jakiej zmiany liczebności oczekiwałeś, jakie operacje wybrałeś i dlaczego? Porównaj wynik przed zmianą i po nowym wykonaniu.

zmiana etykiety polegała na: 
- **`message_id`**: `exercise-001`
- **Stara etykieta (`old label`):** `ham`
- **Nowa etykieta (`new label`):** `spam`

oczekiwano spadku ham o 1, wzrostu spam o 1 i braku zmiany total_messages

operacje:Ponowne uruchomienie describe_data.py oraz odczyt pliku wynikowego ponieważ edycja pliku nie uruchamia statycznego raportu json.

Przed zmianą: total_messages: 8, ham: 5, spam: 3
Po nowym wykonaniu: total_messages: 8, ham: 4, spam: 4







obrona:
1. taka informacja udziału procentowego klas jest informacją kontrolną dla osób przeglądających opis danych potwierdzając, że w zbiorze są 2 klasy i ze funkcja poprawnie je zlicza. Tak mała próbka danych daje bardzo dużą wrażliwość na zmianę bo 12,5% na rekord


2. Gdyby taki błąd etykiety trafił do zbioru uczącego, klasyfikator błędnie powiązałby cechy zwykłych list mailingowych oraz doklejanych stopek sponsorów ze spamem, co w praktyce zwiększyłoby liczbę fałszywych alarmów. Gdyby natomiast pozostał w zbiorze testowym, zafałszowałby ocenę jakości modelu


3. Sprawdzenia te potwierdzają jedynie sprawność techniczną skryptu oraz że raport pochodzi z aktualnej wersji pliku csv. Jednakże nie dowodzi to poprawności samych etykiet danych ani gotowości do filtrowania poczty, ponieważ program tylko zlicza istniejące oznaczenia i nie buduje żadnego modelu klasyfikującego nowe wiadomości.
