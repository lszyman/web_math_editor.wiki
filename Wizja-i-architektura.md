# Wizja
Celem projektu jest wykonanie graficznego edytora wyrażeń algebraicznych, podobnego w zakresie funkcjonalności do Microsoft Word. Aplikacja powinna działać na wszystkich nowoczesnych przeglądarkach i umożliwiać synchronizację (przede wszystkim zapisywanie) w chmurze na Google Drive.

# Architektura
W aplikacji można wyróżnić cztery moduły:  
1. Interfejs użytkownika (przybornik z elementami wyrażeń)  
2. Moduł logiki wyrażenia  
3. Moduł prezentacji wyrażenia  
4. Moduł persystencji  

![](http://i.imgur.com/apKvjDx.png)

1. **Interfejs użytkownika** oznacza widok powiązany z kontrolerem odpowiadającym za przyciski wiążące się z wykonaniem pewnych akcji przekazywanych do modułu logiki wyrażenia. Są to: dodawanie prostych obiektów i złożonych elementów wyrażenia (przyjmujących za argumenty inne obiekty), edytowanie ich i usuwanie z wyrażenia. Ponadto dostępne będzie pole tekstowe, w którym będzie znajdować się tekstowa reprezentacja wyrażenia i możliwa będzie jej bezpośrednia ręczna modyfikacja. Ma to na celu ułatwienie rozwoju aplikacji oraz zagwarantowanie możliwości ewentualnego własnoręcznego dodania działań, których nie będzie w danej chwili wspierał graficzny edytor.

2. **Moduł logiki wyrażenia** odpowiada za przechowywanie wewnętrznej reprezentacji wyrażenia, walidację akcji wykonanych przez **moduł interfejsu użytkownika** oraz modyfikację wewnętrznej reprezentacji w przypadku wykonania dozwolonej akcji. Po przemyśleniach podjęta została decyzja, że moduł ten będzie przechowywał dane w formacie LaTeX, które będą mogły być udostępnione przez interfejs, co pozwoli na bezpośrednią modyfikację. Skutkiem tej decyzji jest fakt, że reprezentacja wyrażenia w programie jak i tekstowa wersja zapisywana na google drive będzie w istocie tym samym.
W przyszłości poza wyświetlaniem możliwe będzie także ewaluowanie prostych wyrażeń matematycznych.

3. **Moduł prezentacji wyrażenia** zajmuje się przedstawieniem w formie graficznej wewnętrznej reprezentacji uzyskanej z **modułu logiki wyrażenia**. Prawdopodobnie zostanie wykorzystana zewnętrzna otwarta bibliteka do generowania równań [Mathjax](https://www.mathjax.org).

4. **Moduł persystencji** umożliwia zapisanie wewnętrznej reprezentacji wyrażenia z **modułu logiki wyrażenia** w prostym, tekstowym formacie np. LaTeX. Odpowiada także za komunikację z Google Drive:
 - logowanie
 - zapisywanie
 - odczytywanie
 - edycję dokumentów przechowywanych w chmurze