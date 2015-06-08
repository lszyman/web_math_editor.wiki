## 20.03.2015
Celem jest generowanie reprezentacji wizualnej dla wzorów matematycznych, podobnie jak edytor wyrażeń w Word.

Nie chodzi o ewaluację wyrażeń, ale byłby to dodatkowy atut, gdyby wyliczał najprostsze działania (+-*/, nawiasy, potęgi i pierwiastki).
Przykład działania: zaznaczasz równanie, wciskasz prawym i wybierasz z listy "ewaluacja" - można zostawić to na przyszłość.

Niezbędna jest możliwość przeglądania, odczytywania i zapisywania wyrażeń na google drive. Sugestia: możemy oprzeć się na Open Document Format lub LaTeX - wziąć podzbiór języka i wykorzystać do własnych celów.

Do wykonania na za tydzień:
 - przenieść wymagania do historyjek użytkownika
 - diagram architektury
 - heroku i ciągła integracja
 - (opcjonalnie) rozpocząć implementowanie

Powinniśmy kłaść nacisk na implementację i testowanie.

## 27.03.2015
Następne spotkanie odbędzie się za dwa tygodnie. Implementacja to w tym momencie dobry kierunek. Na razie należy skupić się przede wszystkim na wykonaniu CRUD-a, który będzie łączył się z Google SDK, aby zobaczyć czy to dobry pomysł i nasze prace idą w dobrym kierunku.
Gdy pojawią się konkretne moduły to konieczne będzie uaktualnienie diagramu architektury.
Należy znaleźć bibliotekę do generowania grafiki w JavaScript wystarczającą do realizacji postawionego przed nami zadania.

## 10.04.2015
Jak na razie wszystko jest dobrze.
Należy doprecyzować diagram architektur i wymagania na podstawie doświadczeń z CRUD. Powinna pojawić się ogólna wizja layoutu itp.
Należy zamienić historyjki użytkownika na issues itp.

## 17.04.2015
Następne spotkanie 8.05.2015.
W następnej iteracji: przybornik, wykorzystanie MathJax (wypisywanie na podstawie LaTeX).
Należy pisać od razu z testami jednostkowymi.

Na razie bez ewaluacji. W przyszłej iteracji można pomyśleć o jakichś testach integracyjnych itp.


## 24.04.2015
Spotkanie odbyło się wcześniej z powodu niemożności spotkania się 8.05.2015.
Zadania do wykonania na 16.05.2015:
 - elementy wyrażenia powinny być wstawiane w miejscu położenia kursowa, a nie na końcu
 - pisanie kodu należy zaczynać od testów
 - trzymać się zasad inżynierii oprogramowania

Plan:
 - ewaluacja, wygląd strony
Oczekiwania:
 - na spotkaniu 15.05 powinno być wszystko prawie gotowe. Inaczej nie zdążymy później zrobić współpracy z google drive.


## 22.05.2015
Ważna uwaga: tworzenie templatów html w javascript - lepsze niż ręczne tworzenie htmla

Pozostały do zrobienia lub usprawnienia:
 - logowanie
 - zapisywanie
 - współpraca przy edycji
 - poprawki kodu (np. te templaty)

Jest nieźle, najważniejsze elementy systemu zostały zrobione. Za tydzień formalnie zakończenie, ale się nie spotykamy wtedy, lecz dopiero 29.05.

## 29.05.2015
Projekt w zasadzie jest skończony - za tydzień nie ma zajęć - wystarczy wykonać poprawki.
Zastanowić się nad kwestiami bezpieczeństwa.
Jak poprawimy to należy przesłać maila, że projekt jest gotowy do oceny.

Bugi i do zrobienia:
 - przy współpracy i pisaniu w środku tekstu kursor przeskakuje na koniec tekstu nawet dla piszącego
 - testy autentykacji i innych rzeczy zrobionych w angularze

Spotkanie może odbyć się na przykład 12 czerwca.
