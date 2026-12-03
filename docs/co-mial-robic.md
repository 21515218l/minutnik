# Minutnik — co miał robić (wersja spisana z pamięci i uruchomionej aplikacji)

## Co robi

1. Program pokazuje na ekranie odliczany czas w formacie `mm:ss`.
2. Program pozwala wpisać w oknie własną długość czasu pracy (domyślnie 25 minut) i przerwy (domyślnie 5 minut).
3. Program pozwala uruchomić i wstrzymać odliczanie jednym przyciskiem `Start` / `Pauza`.
4. Program pozwala zresetować bieżące odliczanie przyciskiem `Reset`.
5. Program pokazuje aktualny tryb pracy (`Tryb: Praca` albo `Tryb: Przerwa`).
6. Program pokazuje obok zegara licznik skończonych cykli pracy (`Skończone cykle: ...`).
7. Program po zakończeniu czasu pracy sam przełącza się w tryb przerwy i zaczyna ją odliczać bez klikania.
8. Program pokazuje w oknie listę historii ukończonych cykli wraz z godziną zakończenia.

## Czego nie robi

- Program nie odtwarza dźwięku ani nie wysyła powiadomień systemowych po zakończeniu pracy lub przerwy.
- Program nie zapisuje historii skończonych cykli ani ustawionych długości do pliku po zamknięciu okna.
- Program nie pozwala osobno pominąć przerwy ani ręcznie przełączyć trybu bez czekania do `00:00`.
- Program nie ma w oknie przełącznika motywu jasnego/ciemnego ani osobnych statystyk z poprzednich dni.

## Po czym poznam („Kiedy …, to …”)

1. Kiedy uruchomię program, to na ekranie widać czas `25:00`, etykietę `Tryb: Praca`, `Skończone cykle: 0` oraz pustą listę historii.
2. Kiedy kliknę przycisk `Start`, to zegar zaczyna maleć co sekundę, a napis na przycisku zmienia się na `Pauza` (po ponownym kliknięciu odliczanie staje, a napis wraca na `Start`).
3. Kiedy ustawię długość pracy na `1` minutę, kliknę `Start` i odczekam minutę, to licznik `Skończone cykle` rośnie do `1`, na liście historii pojawia się wpis z godziną, a tryb sam zmienia się na `Tryb: Przerwa` i zaczyna odliczać czas przerwy bez klikania.
4. Kiedy przy zatrzymanym minutniku wpiszę w pole `Praca (min)` wartość `25,5` albo `25.5`, to wyświetlacz od razu pokazuje `25:30`.
5. Kiedy podczas odliczania kliknę `Reset`, to odliczanie zatrzymuje się, tryb wraca do `Tryb: Praca`, a zegar wraca do wartości wpisanej w polu czasu pracy.

## Do ustalenia

- Co ma się stać z licznikiem skończonych cykli oraz listą historii, kiedy nacisnę `Reset` w środku przerwy?
- Czy po zakończeniu przerwy kolejna faza pracy ma startować automatycznie, czy czekać na kliknięcie `Start`?
- Co program powinien pokazać, gdy w pole długości wpiszę `0`, liczbę ujemną albo tekst niebędący liczbą?
- Czy zmiana liczby w polu `Praca (min)` lub `Przerwa (min)` podczas trwającego odliczania powinna natychmiast zmienić bieżący zegar, czy zadziałać dopiero w kolejnej fazie?
