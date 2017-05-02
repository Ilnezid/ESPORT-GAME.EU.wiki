02.05.2017:

- 03:29: Tymczasowe zdezaktywowanie powiadomień debugujących o ostatnio wysłanym requeście do silnika.
- 03:30: Poprawa błędu związanego z wartością zwracaną przez obiekt Player dotyczącą tego, ile użytkownik może posiadać maksymalnie wiadomości w skrzynce odbiorczej oraz wysłać ich dziennie (wcześniej: 1.25, obecnie: 1).
- 03:31: Całkowite usunięcie starego systemu rang.
- 04:00: Zaimplementowanie poczty (na razie jedynie wyświetlanie listy wiadomości) do nowego wyglądu gry, zmiana zawartości danych które zawiera kolumna poprzez usunięcie dwóch przycisków tj. "Pokaż" oraz "Usuń" a zastąpienie ich tzw. dropdown'owym przyciskiem który po kliknięciu zawiera dwa z treścią wspomnianą wcześniej. Jednocześnie tabela z wiadomościami zyskała dodatkowo jedną kolumnę tj. z typem wiadomości. Treść ta będzie podświetlana odpowiednio w zależności od jej typu. Funkcja w przygotowaniu.
- 04:10: Ukończenie przycisków "Nowa wiadomość" (poprzednio "New") oraz "Opróżnij skrzynkę" (poprzednio "Opróżnij") tj. po ich kliknięciu funkcje dotyczące ich są wywoływane, nie jak uprzednio - brak reakcji. Jednocześnie usunięto zawartość kodu ze starego wyglądu jeśli chodzi o listę wiadomości.
- 05:04: Wprowadzenie systemu tworzenia nowej wiadomości w nowym wyglądzie gry.
- 05:15: Dodano sprawdzanie tego, czy wpisany nick w funkcji tworzenia wiadomości nie należy do nas. Jednocześnie dodano powiadomienia dotyczące w/w systemu w formie kilkusekundowych alertów.
- 05:29: Alerty wspomniane wyżej zostały zastosowane także w funkcji wysłania wiadomości. Dodatkowo po poprawnym wysłaniu wiadomości w nowej wersji gry zostajemy przeniesieni na listę wiadomości i widzimy powiadomienie alertowe.
- 06:32: Po kliknięciu "Usuń wiadomość" przy w kolumnie zarządzania wiadomościami, dana wiadomość jest usuwana bez przeładowania okna zakładki. Opcja ta działa także na usuwanie wszystkich wiadomości. Stan liczby wiadomości w nagłówku tejże zakładki aktualizuje się. Dodatkowo funkcja ta zawiera alerty.