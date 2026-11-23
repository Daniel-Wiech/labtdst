# Sprawozdanie

- **Link do raportu:** https://github.com/Daniel-Wiech/labtdst/blob/main/lab1/project/results/exercise-summary.json
- **Model:** Gemini 3.8 Flash Medium (Antigravity)

---

## Zadanie 1: Znaczenie pól `message_id`, `text` i `label`

Zgodnie z opisem w `data/README.md`:

- **`message_id`**: Unikalny identyfikator wiadomości w obrębie danego zestawu danych; wskazuje na powiązany, oryginalny plik wiadomości e-mail w katalogu `data/raw/<message_id>.eml`.
- **`text`**: Zdekodowany temat wiadomości w formacie `Subject: <temat>`, pusta linia (podwójny znak nowej linii) oraz pełna treść wiadomości. Może zajmować wiele wierszy w pliku CSV ze względu na zachowane podziały akapitów.
- **`label`**: Etykieta pochodząca ze zbioru źródłowego:
  - `ham` – pożądana / prawowita wiadomość e-mail (legitimate email),
  - `spam` – wiadomość niechciana (spam).

---

## Zadanie 2: Weryfikacja funkcji `describe`

Wybrano weryfikację funkcji `describe`.  
Funkcja wczytuje dane z CSV, wykonuje walidacje po kolumnach, przygotowuje pętlę, która weryfikuje każdy rekord pod względem poprawności, sprawdza czy plik nie jest pusty, zwrot raportu w ustalonej strukturze.

Sprawdziłem, że agent zgodnie z tym co mu zaproponowałem podał mi zmienioną funkcję aby obliczać procent `ham` i `spam`. Podał mi co należy zmodyfikować i wygląda to ok.

---

## Zadanie 3: Rzeczywiste wywołanie i wynik procesu

**Odszukaj rzeczywiste wywołanie i wynik procesu:**  
Przykład w `\.gemini\antigravity\brain\9bbeda71-7dbb-40fe-b9d5-b946a5d25e6b\.system_generated\logs`:

```json
{"step_index":32,"source":"MODEL","type":"PLANNER_RESPONSE","status":"DONE","created_at":"2026-11-23T15:16:50Z","model":"gemini-3.8-flash-medium","input_tokens":2164,"cache_read_tokens":29802,"output_tokens":71,"tool_calls":[{"name":"run_command","args":{"CommandLine":"\"py -3 --version; python --version\"","WaitMsBeforeAsync":"5000","toolSummary":"\"Check Python version in terminal\""}}]}
```

**Wyjaśnij podział ról: model wybiera polecenie → aplikacja obsługuje narzędzie → komputer wykonuje skrypt → wynik wraca do modelu:**  
Model analizuje zadanie i decyduje jakie tooli użyć $\rightarrow$ komenda jest przekazywana do lokalnego terminala $\rightarrow$ komputer uruchamia wpisaną komende przez terminal $\rightarrow$ Narzędzie odczytuje wynik procesu a model interpretuje te wyniki.

---

## Zadanie 4: Weryfikacja ścieżki i wyników raportu

W raporcie mam:
```text
input_file: "C:\Users\danie\Desktop\Studia\mgr\Semestr 1\Tdst\lab\lab-1-project\project\data\exercise.csv"
```

Czyli tak jak wpisał agent:

```json
{"step_index":19,"source":"MODEL","type":"PLANNER_RESPONSE","status":"DONE","created_at":"2026-11-22T18:23:20Z","model":"gemini-3.8-flash-medium","input_tokens":2349,"cache_read_tokens":19390,"output_tokens":279,"thinking":"Python 3.11.9 is confirmed as the active environment. The objective is to generate a report from a CSV file and save it as a JSON file, specifying the input and output file paths. The generated report's location and content, including the execution details and process output, are needed.\n\n\n","tool_calls":[{"name":"run_command","args":{"CommandLine":"python describe_data.py --data data/exercise.csv --out results/exercise-summary.json","WaitMsBeforeAsync":5000,"toolSummary":"Run describe_data.py on exercise.csv"}}]}
```

Model zwrócił mi informacje:
```text
Messages: 8; labels: {'ham': 5, 'spam': 3}
```

Liczby się zgadzają według CSV.

---

## Zadanie 5: Uruchomienie testów

```bash
python -m unittest discover -s tests -v
```

**Wynik:**
```text
test_cli_writes_expected_counts (test_report.ReportTest.test_cli_writes_expected_counts)
The CLI saves a report for the intended input with counts 3 / 2 / 1. ... ok

----------------------------------------------------------------------
Ran 1 test in 0.329s

OK
```

Są to 3 syntetyczne wiadomości:
- `test-001` z etykietą `ham`,
- `test-002` z etykietą `spam`,
- `test-003` z etykietą `ham`.

---

## Etap 2: Modyfikacja etykiety i ponowna weryfikacja

- **`message_id`**: `exercise-001`
- **Stara etykieta (`old label`):** `ham`
- **Nowa etykieta (`new label`):** `spam`

### Następnie ustal z agentem:

1. **Czy dotychczasowy raport opisuje aktualne dane?**  
   $\rightarrow$ Nie, dotychczasowy raport nie opisuje aktualnych danych.

2. **Jak powinny zmienić się liczebności ham, spam i łączna liczba wiadomości?**  
   $\rightarrow$ Przed zmianą w pliku `exercise.csv`:
   - `ham`: 5
   - `spam`: 3
   - `total_messages`: 8

   Po zmianie etykiety jednej wiadomości (`exercise-001`) z `ham` na `spam`:
   - `ham`: zmniejsza się o 1 $\rightarrow$ **4**
   - `spam`: zwiększa się o 1 $\rightarrow$ **4**
   - `total_messages`: pozostaje bez zmian (**8**), ponieważ nie dodano ani nie usunięto żadnego wiersza, a jedynie zmieniono kategorię istniejącego rekordu.

3. **Jakie operacje są potrzebne, żeby uzyskać i potwierdzić aktualny wynik?**  
   $\rightarrow$ Ponowne wygenerowanie raportu:
   ```bash
   python describe_data.py --data data/exercise.csv --out results/exercise-summary.json
   ```
   Weryfikacja zawartości zaktualizowanego raportu a kolejno:
   ```bash
   python -m unittest discover -s tests -v
   ```

### Wynik po operacji raportu:
```text
Report saved: C:\Users\danie\Desktop\Studia\mgr\Semestr 1\Tdst\lab\lab-1-project\project\results\exercise-summary.json
Messages: 8; labels: {'ham': 4, 'spam': 4}
```
