gemini 4 neon extra high

https://github.com/Daniel-Wiech/labtdst/tree/main/lab2

1.Cel i zakres.

Co otrzymuje: Otrzymuje pliki z danymi (dane trenujące), konfigurację modelu i dane validacyjne. Do predykcji otrzymuje sam tekst wiadomości
Co zwraca: Dla każdej wiadomości message_id + etykieta (spam/ham) + prawdopodobieństwo spamu. Zwraca również ocene modelu 
Do czego służy: Do predykcji czy dana wiadomość jest spamem

2. Zostaną wczytane pliki train.csv oraz validation.csv a następnie zostanie wykonana weryfikacja sum SHA-256 i liczebności z manifest.json. Do walidacji zostanie zastosowany mechanizm Cross validation bo mamy małą ilość danych. Zostanie przetwarzany tekst więc zostanie użyty model Baseline TF-IDF do prostej reprezentacji tekstu w postaci wektorowej. Głównym modelem będzie model binarny "Regresja logistyczna" oraz model Naiwnej klasyfikacji Bayesa (lekki model do porównania zakładający niezależność cech). Wybrano to podejście bo łączy ze sobą proste i szybkie techniki.
Modele będą skalować swoje parametry w zależności czy wcześniej wystąpił ham czy spam. Wybrałem regresję bo dobrze działa z korelacją cech słów zaś NB zakłada niezależnośc cech czyli w naszym przypadków słów a to może nie być pewne.
3.
1. Wczytanie train.csv i validation.csv oraz weryfikacja sum SHA-256 i liczebności z manifest.json - dane
2. transformacja tekstu na wektory (TF-IDF) - wektory
3. uruchomienie treningu z cross validation na modelach - parametry i wyniki
4. porównanie wyników i wybór najlepszego modelu - ocena i wybór modelu
5. finalne douczenie na całym train.csv (wcześniej sprawdzaliśmy który model, a teraz ostatecznie uczymy) - model z parametrami
6. Ocena modelu na zbiorze validation (macierz pomyłek, błędy FP i FN) - ocena modelu

4. 
ocena robocza na części danych train.csv na potrzeby wyboru modelu oraz osateczna ocena na validation.csv. Zostanie użyta macierz pomyłek aby sprawdzić liczba przeoczonych spamów i nieprawidłowych przypsiań spamu (FN i FP), recall dla spamu czyli kontrola nad false negative (jak skutecznie został wyłapany spam). Te oceny zostały wybrane bo jasno pokazują jak dobrze model będzie przewidywał spam i ham.

5. Wymaga jeszcze sprawdzenie czy model regresji będzie rzeczywiście lepszy od NB więc gdyby okazało się inaczej to należałoby przetrenować model NB na danych validacyjnych i sprawdzić jak będzie działał.
