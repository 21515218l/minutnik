# Zadanie 3.1 — Minutnik, który spełnia siedem zasad naraz

- **Data pomiaru:** 2026-11-19
- **Narzędzie i model:** Antigravity IDE (model Google Gemini)
- **Tokenizer użyty do pomiaru:** The Tokenizer Playground (`https://huggingface.co/spaces/Xenova/the-tokenizer-playground`)

---

## 1. Cztery liczby z lekcji 3a

1. **Liczba tokenów pierwszej wiadomości po polsku:** **132 tokeny** (w tokenizerze `o200k_base` / **158 tokenów** w `cl100k_base`, dla tekstu o długości 459 znaków / 68 słów):
   > „Zbuduj minutnik w tym projekcie Avalonia. Ma odmierzać 25 minut pracy, potem 5 minut przerwy, i liczyć skończone cykle. Obie długości mają być do zmiany w oknie. Jeden przycisk start/pauza, drugi reset. Czas widoczny jako mm:ss, licznik cykli widoczny obok. Po skończonej pracy przerwa ma ruszyć sama. Interfejs po polsku, nazwy w kodzie po angielsku, bez dodatkowych bibliotek. Cała logika wprost w pliku MainWindow.axaml.cs, bez osobnych klas pośredniczących.”

2. **Liczba tokenów tej samej wiadomości po angielsku:** **94 tokeny** (w tokenizerze `o200k_base` / **96 tokenów** w `cl100k_base`, dla tekstu o długości 492 znaków / 77 słów):
   > "Build a timer in this Avalonia project. It should count down 25 minutes of work, then 5 minutes of break, and count completed cycles. Both durations must be editable in the window. One start/pause button, a second reset button. Time displayed as mm:ss, cycle counter visible next to it. After work finishes, the break must start automatically. Interface in Polish, code identifiers in English, no extra libraries. All logic directly in MainWindow.axaml.cs, without separate intermediate classes."

3. **Okno kontekstu modelu (Context window):** **1 000 000 (1M) tokenów wejścia**
   - Źródło: [Google Gemini API — Models overview](https://ai.google.dev/gemini-api/docs/models) (stan sprawdzony: 2026-11-19).

4. **Maksymalna długość jednej odpowiedzi modelu (Max output tokens):** **64 000 (65 536) tokenów wyjścia**
   - Źródło: [Google Gemini API — Models overview](https://ai.google.dev/gemini-api/docs/models) (stan sprawdzony: 2026-11-19).

---

## 2. Wynik próby wpisania `25,5` oraz `25.5` w pole długości czasu

- **Przed poprawką parsowania (przy zwykłym `int.TryParse`):**
  - Wpisanie `25,5` (z przecinkiem): `int.TryParse` zwraca `false`, ponieważ oczekuje liczby całkowitej bez części ułamkowej — aplikacja odrzuca wartość i przywraca domyślne `25:00`.
  - Wpisanie `25.5` (z kropką): `int.TryParse` również zwraca `false` i aplikacja wraca do domyślnego `25:00` (natomiast przy zwykłym `double.TryParse` w domyślnej polskiej kulturze systemu `pl-PL` wartość `25,5` z przecinkiem zostaje rozpoznana jako 25,5 minuty, a `25.5` z kropką zostaje odrzucone).
- **Po ujednoliceniu separatora dziesiętnego w kodzie (`input.Trim().Replace(',', '.')` + `double.TryParse(..., CultureInfo.InvariantCulture)`):**
  - Wpisanie **`25,5`**: wartość jest poprawnie przeliczana na `25.5 * 60 = 1530` sekund, a wyświetlacz od razu pokazuje **`25:30`**.
  - Wpisanie **`25.5`**: kropka jest również traktowana jako separator dziesiętny (`1530` sekund) i wyświetlacz pokazuje dokładnie **`25:30`**.

---

## 3. Zadanie 4.1 — Rozbiór promptu z pokazu (lekcja 2a: aplikacja „Fiszki”)

Każdy konkretny wymóg z promptu pokazowego z lekcji 2a oznaczony jako **CO** (co ma powstać), **JAK** (język, biblioteka, lokalizacja plików, sposób pracy) lub **PO CZYM POZNAĆ** (kryterium ukończenia):

1. `Build a desktop flashcard application called "Fiszki" for learning vocabulary.` — **CO**
2. `C# on .NET 8, WPF, Windows.` — **JAK**
3. `Create the project in the current directory (it is already created and empty). The project name is Fiszki.` — **JAK**
4. `No external NuGet packages unless you decide one is truly necessary. If you add one, record why in DECISIONS.md.` — **JAK**
5. `1. The user can create decks (for example "Angielski — unit 3") and delete them. In the Polish UI a deck is called "zestaw" (plural "zestawy") — do not use the word "talia".` — **CO**
6. `2. Inside a deck the user can add, edit and delete cards. A card has a front (question) and a back (answer).` — **CO**
7. `3. Review mode: front of a card, text box, disabled "Sprawdź" button until typed, comparison feedback, "Umiem" / "Nie umiem" scheduling.` — **CO**
8. `4. Everything persists between runs of the application. Storage format and location — you decide.` — **CO**
9. `5. The list of decks shows, for each deck, how many cards are due for review today.` — **CO**
10. `6. On first run the app must not start empty: create three example decks pre-filled with sample cards when no saved data exists yet.` — **CO**
11. `7. The app has an "Instrukcja" button showing a short guide in Polish (usage and scheduling logic).` — **CO**
12. `8. All UI text is in Polish, with correct diacritics (ą ć ę ł ń ó ś ź ż).` — **CO**
13. `Do not ask questions. When something is unspecified, decide yourself and record the decision in DECISIONS.md (one line per decision, naming the rejected alternative).` — **JAK**
14. `The task is done when dotnet build finishes with no errors and dotnet run starts the application. Verify this yourself before you finish.` — **PO CZYM POZNAĆ**
15. `At the end, write README.md in Polish: how to run the application, and what you did not manage to do.` — **JAK**

**Podsumowanie liczb:**
- **CO ma powstać:** 9
- **JAK (stack, pliki, ograniczenia):** 5
- **PO CZYM POZNAĆ, że skończone:** 1

Najmniej jest zdań określających **po czym poznać, że zadanie jest skończone** (zaledwie 1 punkt), i w dodatku sprawdza ono wyłącznie samo budowanie (`dotnet build`) oraz uruchomienie okna (`dotnet run`), a nie działanie żadnego z ośmiu wymagań funkcjonalnych.

---

## 4. Zadanie 4.1 — Co ma się stać z licznikiem cykli po kliknięciu `Reset` w środku przerwy?

- **Co program robi dzisiaj:** Sprawdziłem `OnResetClick` w `minutnik/MainWindow.axaml.cs` (linie 83–91) — kliknięcie `Reset` w środku przerwy zatrzymuje zegar, przełącza aplikację z powrotem na `Tryb: Praca` i przywraca czas pracy z pola `WorkMinutesBox`, ale **nie zeruje licznika `_cycles` ani listy `_history`**.
- **Czyja to decyzja:** To była **decyzja modelu**, ponieważ żadna z siedmiu zasad z lekcji 3a nie określała zachowania przycisku `Reset` w trakcie przerwy.
- **Moja decyzja (docelowe zachowanie):** `Reset` w środku przerwy **powinien zachować dotychczasowy licznik skończonych cykli** (ponieważ tamte cykle pracy zostały już realnie wykonane) i resetować wyłącznie aktualnie odliczany zegar z powrotem do początku fazy pracy.
