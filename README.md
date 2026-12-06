# Wordle po polsku

## 1. Nazwa projektu/aplikacji
Wordle po polsku

## 2. Pomysł i krótki opis aplikacji
Webowa gra słowna Wordle wzbogacona o możliwość dostosowywania i łączenia wielu poziomów trudności, użytkownik może swobodnie mieszać ze sobą następujące tryby:
1. Wybranie długości odgadywanego słowa,
2. Ukryta podpowiedź - losowo wybrana litera z wpisanego słowa nie generuje żadnego feedbacku,
3. Zakres widoczności - widoczna jest tylko ostatnio wpisana próba z jej wynikami,
4. Odwrócona logika - losowa zamiana znaczenia podpowiedzi wizualnych. Na przykład: zielony oznacza brak litery, zółty właściwą literę na właściwej pozycji, a szary, że litera jest właściwa, ale na innej pozycji,
5. Timer - regulowany czas na wprowadzenie pojedynczej próby, przekroczenie limitu skutkuje utratą próby.

Dodatkowo gra oferuje: 
1. System logowania i rejestracji użytkowników,
2. Statystyki rozegranych partii dla każdego użytkownika, 
3. Rankingi graczy z największą liczbą gier oraz największą liczbą wygranych gier,
4. Licznik graczy zalogowanych w czasie rzeczywistym.

## 3. Osoby uczestniczące w projekcie z podziałem na funkcję
* **Frontend** - Krystian Mazur
* **Backend** - Yevhenii Kiliarov, Kacper Kusz
* **Baza** - Kacper Kusz
* **Devops** - Yevhenii Kiliarov
* **TM** - Yevhenii Kiliarov

## 4. Narzędzia do współpracy
* **Komunikacja** - Messenger
* **Taski** - Github Projects

## 5. Propozycja gdzie można postawić aplikację
render.com

## 6. Pełen opis funkcjonalności

Aplikacja Wordle po polsku udostępnia grę słowną po polsku z obsługą kont użytkowników, statystyk, rankingów, podglądu liczby zalogowanych graczy oraz łączeniem trybów trudności przed rozpoczęciem partii
Cała aplikacja webowa Wordle po polsku jest dostępna dopiero po zalogowaniu się. W przeciwnym razie użytkownik widzi tylko ekran logowania oraz rejestracji

### Diagram przypadków użycia

![Diagram przypadków użycia](Diagramy/UseCase.jpg)

### Moduł 1 – Użytkownicy i statystyki

- Rejestracja i logowanie użytkowników.
- Wyświetlanie własnych statystyk rozegranych partii.
- Rankingi graczy:
  - ranking według liczby rozegranych gier,
  - ranking według liczby wygranych gier.
- W przypadku remisu w rankingu wyżej znajduje się użytkownik, który wcześniej osiągnął dany wynik.
- Licznik użytkowników zalogowanych online.

1.1 Rejestracja

Opis i przebieg: Użytkownik zakłada nowe konto w systemie, podając wymagane dane nazwę użytkownika i hasło, które są weryfikowane po stronie backendu.

Wyjątki: zajęty login, puste pole loginu lub hasła albo przekroczenie maksymalnej długości loginu lub hasła kończy się odrzuceniem rejestracji i komunikatem o błędzie (przyklad: „Login jest już zajęty” albo „Login/hasło przekracza maksymalną długość").

Przykład: nowy gracz rejestruje konto "player" i wpisuje nie zbyt długie hasło i od razu może zalogować się na swój profil.

1.2 Logowanie

Opis i przebieg: Użytkownik uwierzytelnia się w aplikacji (loginem i hasłem), aby uzyskać dostęp do funkcji przypisanych do konta.

Wyjątki: puste pola, błędny login lub hasło albo przekroczenie maksymalnej długości kończy się odmową logowania i czytelnym komunikatem.

Przykład: Użytkownik "player" podaje poprawne dane logowania i przechodzi do widoku głównego panelu gry.

1.3 Przeglądanie własnych statystyk

Opis i przebieg: Użytkownik widzi podsumowanie swoich rozegranych partii (liczbę gier, wygranych, serię wygranycych, liczbę prób na partię), aktualizowane po zakończeniu rozgrywki.

Wyjątki: Brak zapisanych partii (przykład: na nowym koncie) skutkuje wyświetleniem zerowych wartości początkowych.

Przykład: Po wygranej w 3 próbie liczba rozegranych gier oraz wygranych rośnie o 1, a statystyka prób rejestruje skuteczność w 3 turze.

1.4 Przeglądanie rankingu liczby gier

Opis i przebieg: Użytkownik przegląda listę graczy posortowanych według największej liczby rozegranych partii.

Wyjątki: Brak danych w rankingu skutkuje czytelnym komunikatem o braku wyników, a przy remisie w liczbie rozegranych gier wyższe miejsce zajmuje gracz, który osiągnął tę liczbę jako pierwszy.

Przykład: Dwóch graczy ma po 50 rozegranych gier — wyżej plasuje się ten, kto jako pierwszy osiągnął 50. partię.

1.5 Przeglądanie rankingu liczby wygranych

Opis i przebieg: Użytkownik przegląda listę graczy posortowanych według największej liczby wygranych partii.

Wyjątki: Brak wygranych w systemie skutkuje czytelnym komunikatem o braku wyników, a przy remisie w liczbie wygranych wyższe miejsce zajmuje gracz, który osiągnął tę liczbę jako pierwszy.

Przykład: Dwóch graczy ma po 20 wygranych gier, wyżej w rankingu znajduje się gracz, który jako pierwszy zdobył dwudziestą wygraną.

1.6 Podgląd licznika zalogowanych graczy

Opis i przebieg: Użytkownik widzi aktualną liczbę zalogowanych graczy, odświeżaną w czasie rzeczywistym.

Wyjątki: Zanik połączenia sieciowego lub nagłe zamknięcie karty mogą spowodować niewielkie opóźnienie aktualizacji licznika.

Przykład: Gdy zalogowanych jest 12 osób i dołącza 13. zalogowany gracz, licznik aktualizuje się do wartości 13.

### Moduł 2 – Rozgrywka

- Rozpoczęcie nowej partii.
- Wykonywanie prób odgadnięcia słowa.
- Możliwość wyboru długości odgadywanego słowa.
- Możliwość włączenia trybu ukrytej podpowiedzi.
- Możliwość ograniczenia widoczności prób do ostatnio wpisanej próby wraz z jej wynikami.
- Możliwość włączenia trybu odwróconej logiki podpowiedzi wizualnych.
- Możliwość ustawienia limitu czasu na wprowadzenie pojedynczej próby. Przekroczenie limitu skutkuje utratą próby.

2.1 Rozpocznij partię

Opis i przebieg: Użytkownik uruchamia nową grę, system przygotowuje partię (partię podstawową bądź z wybranymi przez użytkownika trybami trudności) i losuje hasło do odgadnięcia.

Wyjątki: Błąd komunikacji z serwerem lub przerwanie połączenia w trakcie gry może przerwać aktywną partię (partia zostanie zapisana jako przegrana).

Przykład: Użytkownik klika przycisk rozpoczęcia gry z domyślnymi ustawieniami i otrzymuje czystą planszę do odgadywania polskiego słowa.

2.2 Wykonanie próby

Opis i przebieg: W rozpoczętej partii użytkownik wpisuje i zatwierdza kolejne słowo, a system sprawdza poprawność próby, ocenia litery względem hasła i aktualizuje stan rozgrywki (wygrana, przegrana lub kolejna próba).

Wyjątki: Słowo o niezgodnej długości, nieobecne w słowniku lub puste pole powoduje odrzucenie próby z komunikatem błędu bez utraty tury (chyba że zadziała limit czasu timera).

Przykład: Użytkownik wpisuje słowo "słowo" i zatwierdza próbę, później system ocenia dopasowanie liter i przechodzi do kolejnego kroku.

2.3 Wybierz długość słowa do odgadnięcia

Opis i przebieg: Przed startem partii użytkownik określa liczbę liter odgadywanego słowa, a system losuje hasło o wskazanej długości.

Wyjątki: Brak słowa o wybranej długości w bazie skutkuje odpowiednim komunikatem.

Przykład: Użytkownik wybiera długość 7 liter i losuje 7-literowe hasło.

2.4 Tryb ukrytej podpowiedzi

Opis i przebieg: W trybie aktywnym przy ocenie próby losowo wybrana litera z wpisanego słowa nie generuje żadnego feedbacku wizualnego.

Wyjątki: Jeśli próba jest niepoprawna (brak w słowniku), system odrzuca próbę i nie zużywa ukrytej podpowiedzi na błędny wpis.

Przykład: Przy 5-literowym słowie "mosty" litera na 3. pozycji („s”) nie otrzymuje podpowiedzi, podczas gdy pozostałe litery pokazują normalny wynik.

2.5 Tryb zmniejszenia zakresu widoczności

Opis i przebieg: W trakcie partii widoczna jest wyłącznie ostatnio wpisana próba wraz z jej wynikami, bez pokazywania wcześniejszych prób.

Wyjątki: Przed pierwszą próbą plansza jest pusta, a po zakończeniu gry pojawia się podsumowanie wyniku partii.

Przykład: Po wpisaniu trzeciego słowa na ekranie widoczny jest tylko wynik trzeciej próby, a wyniki z pierwszej i drugiej próby nie są wyświetlane.

2.6 Tryb odwróconej logiki

Opis i przebieg: W trybie aktywnym znaczenie podpowiedzi wizualnych zostaje losowo odwrócone względem klasycznego Wordle.

Wyjątki: Przy jednoczesnym włączeniu trybu ukrytej podpowiedzi litera bez podpowiedzi nadal nie ma wskazówki, a pozostałe oceniane litery stosują odwróconą regułę.

Przykład: Zielony oznacza brak litery w słowie, żółty właściwą literę na właściwej pozycji, a szary właściwą literę na innej pozycji.

2.7 Partia z timerem

Opis i przebieg: W trybie aktywnym użytkownik ma regulowany limit czasu na wprowadzenie pojedynczej próby, przekroczenie limitu skutkuje utratą próby i rozpoczęciem kolejnego odliczania (końcem gry przy wyczerpaniu prób).

Wyjątki: Brak.

Przykład: Ustawiono timer 20 sekund na próbę, użytkownik nie zdąży zatwierdzić słowa przed upływem 20 sekund, więc traci tę próbę i przechodzi do kolejnej.

## 7. Stos technologiczny

| Warstwa | Technologie / Narzędzia | Rola w projekcie |
|---|---|---|
| Frontend | HTLM + CSS + JavaScript | Interfejs gry, obsługa trybów trudności i timera, wyświetlanie statystyk oraz rankingów |
| Backend | Java oraz Spring Boot (Spring Security + JWT, JPA) | Logika gry i trybów trudności, walidacja danych, rejestracja i logowanie użytkowników, zliczanie statystyk oraz generowanie rankingów |
| Komunikacja API | REST API (HTTP/HTTPS, format JSON) | Wymiana danych między frontendem a backendem (rozgrywka, konta, rankingi, okresowe odświeżanie licznika graczy online) |
| Baza danych | PostgreSQL (hosting: Neon.tech) | Przechowywanie kont użytkowników, historii partii, wyników rankingowych oraz bazy/słownika słów |
| DevOps | GitHub, Render.com | Postawienie aplikacji, przechowywanie kodu, budowanie i wdrożanie aplikacji


## 8. Materiały źródłowe

* **Dokumentacja:**
  * [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/reference/index.html)
  * [MDN Web Docs (HTML, CSS, JavaScript)](https://developer.mozilla.org/en-US/)
* **Tutoriale i przewodniki:**
  * [Spring Guides](https://spring.io/guides/)
  * [The Modern JavaScript Tutorial (javascript.info)](https://javascript.info/)
  * [web.dev — Learn HTML, CSS & JavaScript](https://web.dev/learn)


