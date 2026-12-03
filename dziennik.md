# Dziennik weryfikacji — Minutnik

## 2026-12-03 — weryfikacja specyfikacji `docs/co-mial-robic.md` (Zadanie 4.1)

- **Sprawdzone (pięć zdań „Kiedy …, to …”):** 4 z 5 zdań (zdania 1, 2, 4 i 5) dało się sprawdzić od razu w kilka sekund przez uruchomienie programu, natomiast zdania 3 (automatyczne przejście do przerwy i dopisanie cyklu po skończonej pracy) nie dało się sprawdzić od ręki bez odczekania pełnego czasu pracy (co najmniej 1 minuty albo wpisania ułamka np. `0,05` min), ponieważ aplikacja nie ma przycisku przyspieszenia czasu.
- **Sprawdzone (`Reset` w środku przerwy w `minutnik/MainWindow.axaml.cs`):** metoda `OnResetClick` zatrzymuje zegar, przełącza `_isBreak = false` i ustawia czas pracy, pozostawiając `_cycles` oraz `_history` bez zmian.
- **Nie wiadomo:** czy użytkownik oczekuje osobnego przycisku do wyzerowania samego licznika cykli i historii bez zamykania aplikacji.
