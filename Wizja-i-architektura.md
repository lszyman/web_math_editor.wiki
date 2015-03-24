# Wizja
Celem projektu jest wykonanie graficznego edytora wyrażeń algebraicznych, podobnego w zakresie funkcjonalności do Microsoft Word. Aplikacja powinna działać na wszystkich nowoczesnych przeglądarkach i umożliwiać synchronizację (przede wszystkim zapisywanie) w chmurze na Google Drive.

# Architektura
W aplikacji można wyróżnić cztery moduły:  
1. Interfejs użytkownika (przybornik z elementami wyrażeń)  
2. Moduł logiki wyrażenia  
3. Moduł prezentacji wyrażenia  
4. Moduł persystencji  


![](http://cantr-mmorpg.pl/studia/iosr-architektura.png)

1. **Interfejs użytkownika** oznacza widok powiązany z kontrolerem odpowiadającym za przyciski wiążące się z wykonaniem pewnych akcji przekazywanych do modułu logiki wyrażenia. Są to: dodawanie prostych obiektów i złożonych elementów wyrażenia (przyjmujących inne obiekty za argumenty), edytowanie ich i usuwanie z wyrażenia.

2. **Moduł logiki wyrażenia** odpowiada za przechowywanie wewnętrznej reprezentacji wyrażenia, walidację akcji wykonanych przez **moduł interfejsu użytkownika** oraz modyfikację wewnętrznej reprezentacji w przypadku wykonania dozwolonej akcji.

3. **Moduł prezentacji wyrażenia** zajmuje się przedstawieniem w formie graficznej wewnętrznej reprezentacji uzyskanej z **modułu logiki wyrażenia**.

4. **Moduł persystencji** umożliwia zapisanie wewnętrznej reprezentacji wyrażenia z **modułu logiki wyrażenia** w prostym, tekstowym formacie np. LaTeX. Odpowiada także za komunikację z Google Drive i umożliwia zapisywanie, odczytywanie i edycję dokumentów przechowywanych w owej chmurze.