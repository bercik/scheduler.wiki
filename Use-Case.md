**​1.  Dodaj przedmiot - opcja podstawowa aplikacji , służy do dodania do**
**bazy danych nowego przedmiotu oraz informacji z nich związanych, system**
**korzysta z tych informacji przy wyświetlaniu danych. Brak dodania**
**jakiegokolwiek przedmiotu skutuje brakiem możliwości edycji bądź**
**usunięcia przedmiotów. Wyświetla się pusty plan zajęć**

Nazwa : Dodaj przedmiot

Identyfikator : UC001

Opis: Użytkownik dodaje przedmiot do bazy .

Aktorzy : Użytkownik  (Student)

Poziom : podfunkcji

Cel: Dodanie przedmiotu do bazy przedmiotów danego użytkownika, w celu
umożliwienia informacji z nim związanych .

Cele użytkowników : 

* Student: prosty szybki sposób dodanie informacji  o przedmiocie na
który uczęszcza.

* Student: posiadanie aktualnych informacji

Warunki początkowe :

*        Uruchomiona aplikacja

*        Informacja zewnętrzna (pochodzenie : uczelnia )   o istniejącym
przedmiocie

*        Informacja zewnętrzna ( pochodzenie: uczelnia ) o przedmiocie,
na który należy uczęszczać

Warunki końcowe :

*        Informacja poprawnie dodana do bazy

Założenia:

* Program dysponuje odpowiednio skonstruowaną bazą danych

* Program umożliwia dodanie nowych rekordów do bazy         

Częstotliwość:

*        Kilkakrotnie w okresie semestru ( 4-5 m-cy )

Wyzwalacz:

*        Użytkownik wybiera akcję: Dodaj przedmiot w dowolnym momencie
przypadku użycia.

Podstawowy przebieg :

1.  uruchomiony system umożliwia wybranie akcji : Dodaj przedmiot
2.  użytkownik wypełnia formularz, który pojawia się po wybraniu akcji:
    Dodaj przedmiot
3.  użytkownik wypełnia informacje :godzina startu zajęć, godzina
    zakończenia zajęć , dzień, sala, prowadzący
4.  System stwierdza że :

1.  godzina startu równa jest godzinie zakończenia zajęć
2.  system poprawnie dodaje przedmiot , przedmiot wyświetla się na
    liście przedmiotów

      5. Użytkownik anuluje akcje : Dodaj przedmiot wybierając “x” w
prawym górnym rogu

Przebieg alternatywny

        4.a - system wyświetla informacje o niepoprawnie wprowadzonych
danych

-   aplikacja umożliwia ponowne dodanie informacji
-   dalszy przebieg według głównego scenariusza

**​2. Edytuj przedmiot : akcja umożliwiająca zmianę istniejących danych.**
<br/>
<br/>

Nazwa : Edytuj przedmiot

Identyfikator : UC002

Opis: Użytkownik chce edytować wcześniej dodany przedmiot

Aktorzy : Użytkownik  ( Student)

Poziom : podfunkcji

Cel: Edycja wcześniej dodanego przedmioty, w celu uaktualnienia danych  

Cele użytkowników :

\*Student: prosty szybki sposób edycji  informacji  o przedmiocie na
który uczęszcza.

\*Student: posiadanie aktualnych informacji

Warunki początkowe :

        Uruchomiona aplikacja

        Przedmiot już dodany do bazy danych

        Informacja zewnętrzna ( pochodzenie : uczelnia ) o zmianie
dotyczącej przedmiotu

         

Warunki końcowe :

        Poprawnie zaktualizowana baza danych

Założenia:

Program dysponuje odpowiednio skonstruowaną bazą danych

Program posiada informacje o danym przedmiocie

Program umożliwia dodanie nowych rekordów do bazy         

Częstotliwość:

        Kilkakrotnie w okresie semestru ( 4-5 m-cy )

Wyzwalacz:

        Użytkownik zaznacza z listy znajdującej sie po lewej stronie
 przedmiot który chce edytować a następnie  akcję edytuj w dowolnym
momencie przypadku użycia

Podstawowy przebieg :

1.  uruchomiony system umożliwia wybranie akcji : Edytuj przedmiot
2.  użytkownik wybiera z listy przedmiotów, przedmiot który chce
    edytować
3.  użytkownik wybiera kację :edytuj przedmiot
4.  użytkownik wypełnia informacje :godzina startu zajęć, godzina
    zakończenia zajęć , dzień, sala, prowadzący
5.  System stwierdza że :

1.  godzina startu równa jest godzinie zakończenia zajęć
2.  system poprawnie edytuje przedmiot , przedmiot wyświetla się na
    liście przedmiotów

      6.  Użytkownik anuluje akcje :Edytuj przedmiot wybierając “x” w
prawym górnym rogu

Przebieg alternatywny

        4.a - system wyświetla informacje o niepoprawnie wprowadzonych
danych

-   aplikacja umożliwia ponowne dodanie informacji
-   dalszy przebieg według głównego scenariusza

\
\
3. Usuń przedmiot - umożliwia usunięcie istniejących danych z bazy ,
skutkuje usunięciem wszelkich informacji bezpowrotnie

Nazwa : Usun przedmiot

Identyfikator : UC003

Opis: Użytkownik chce usunąć wcześniej dodany przedmiot

Aktorzy : Użytkownik  ( Student)

Poziom : podfunkcji

Cel: Edycja wcześniej dodanego przedmioty, w celu uaktualnienia danych  

Cele użytkowników :

\*Student: usunięcie przedmiotu z listy oraz informacji z nim związanych

\*Student: posiadanie aktualnych informacji

Warunki początkowe :

        Uruchomiona aplikacja

USE CASES.\
\
1.  Dodaj przedmiot - opcja podstawowa aplikacji , służy do dodania do
bazy danych nowego przedmiotu oraz informacji z nich związanych, system
korzysta z tych informacji przy wyświetlaniu danych. Brak dodania
jakiegokolwiek przedmiotu skutuje brakiem możliwości edycji bądź
usunięcia przedmiotów. Wyświetla się pusty plan zajęć\
Nazwa : Dodaj przedmiot\
Identyfikator : UC001 \
Opis: Użytkownik dodaje przedmiot do bazy .\
Aktorzy : Użytkownik  ( Student)\
Poziom : podfunkcji\
Cel: Dodanie przedmiotu do bazy przedmiotów danego użytkownika, w celu
umożliwienia informacji z nim związanych . \
Cele użytkowników :\
\*Student: prosty szybki sposób dodanie informacji  o przedmiocie na
który uczęszcza. \
\*Student: posiadanie aktualnych informacji\
Warunki początkowe :\
        Uruchomiona aplikacja\
        Informacja zewnętrzna (pochodzenie : uczelnia )   o istniejącym
przedmiocie\
        Informacja zewnętrzna ( pochodzenie: uczelnia ) o przedmiocie,
na który należy uczęszczać\
Warunki końcowe :\
        Informacja poprawnie dodana do bazy \
Założenia:\
Program dysponuje odpowiednio skonstruowaną bazą danych\
Program umożliwia dodanie nowych rekordów do bazy         \
Częstotliwość:\
        Kilkakrotnie w okresie semestru ( 4-5 m-cy )\
Wyzwalacz:\
        Użytkownik wybiera akcję: Dodaj przedmiot w dowolnym momencie
przypadku użycia.\
Podstawowy przebieg :\
uruchomiony system umożliwia wybranie akcji : Dodaj przedmiot\
użytkownik wypełnia formularz, który pojawia się po wybraniu akcji:
Dodaj przedmiot\
użytkownik wypełnia informacje :godzina startu zajęć, godzina
zakończenia zajęć , dzień, sala, prowadzący\
System stwierdza że :\
godzina startu równa jest godzinie zakończenia zajęć \
system poprawnie dodaje przedmiot , przedmiot wyświetla się na liście
przedmiotów \
\
      5. Użytkownik anuluje akcje : Dodaj przedmiot wybierając “x” w
prawym górnym rogu \
Przebieg alternatywny \
        4.a - system wyświetla informacje o niepoprawnie wprowadzonych
danych\
aplikacja umożliwia ponowne dodanie informacji\
dalszy przebieg według głównego scenariusza \
\
\
2. Edytuj przedmiot : akcja umożliwiająca zmianę istniejących danych.\
Nazwa : Edytuj przedmiot \
Identyfikator : UC002\
Opis: Użytkownik chce edytować wcześniej dodany przedmiot \
Aktorzy : Użytkownik  ( Student)\
Poziom : podfunkcji\
Cel: Edycja wcześniej dodanego przedmioty, w celu uaktualnienia danych
 \
Cele użytkowników :\
\*Student: prosty szybki sposób edycji  informacji  o przedmiocie na
który uczęszcza. \
\*Student: posiadanie aktualnych informacji\
Warunki początkowe :\
        Uruchomiona aplikacja\
        Przedmiot już dodany do bazy danych \
        Informacja zewnętrzna ( pochodzenie : uczelnia ) o zmianie
dotyczącej przedmiotu\
         \
Warunki końcowe :\
        Poprawnie zaktualizowana baza danych \
Założenia:\
Program dysponuje odpowiednio skonstruowaną bazą danych\
Program posiada informacje o danym przedmiocie \
Program umożliwia dodanie nowych rekordów do bazy         \
Częstotliwość:\
        Kilkakrotnie w okresie semestru ( 4-5 m-cy )\
Wyzwalacz:\
        Użytkownik zaznacza z listy znajdującej sie po lewej stronie
 przedmiot który chce edytować a następnie  akcję edytuj w dowolnym
momencie przypadku użycia \
Podstawowy przebieg :\
uruchomiony system umożliwia wybranie akcji : Edytuj przedmiot \
użytkownik wybiera z listy przedmiotów, przedmiot który chce edytować \
użytkownik wybiera kację :edytuj przedmiot \
użytkownik wypełnia informacje :godzina startu zajęć, godzina
zakończenia zajęć , dzień, sala, prowadzący \
System stwierdza że :\
godzina startu równa jest godzinie zakończenia zajęć \
system poprawnie edytuje przedmiot , przedmiot wyświetla się na liście
przedmiotów \
      6.  Użytkownik anuluje akcje :Edytuj przedmiot wybierając “x” w
prawym górnym rogu \
Przebieg alternatywny \
        4.a - system wyświetla informacje o niepoprawnie wprowadzonych
danych\
aplikacja umożliwia ponowne dodanie informacji\
dalszy przebieg według głównego scenariusza \
\
\
\
**3. Usuń przedmiot - umożliwia usunięcie istniejących danych z bazy ,**
**skutkuje usunięciem wszelkich informacji bezpowrotnie \**
Nazwa : Usun przedmiot \
Identyfikator : UC003\
Opis: Użytkownik chce usunąć wcześniej dodany przedmiot \
Aktorzy : Użytkownik  ( Student)\
Poziom : podfunkcji\
Cel: Edycja wcześniej dodanego przedmioty, w celu uaktualnienia danych
 \
Cele użytkowników :\
\*Student: usunięcie przedmiotu z listy oraz informacji z nim związanych
\
\*Student: posiadanie aktualnych informacji\
Warunki początkowe :\
        Uruchomiona aplikacja\
        Przedmiot już dodany do bazy danych \
        Informacja zewnętrzna ( pochodzenie : uczelnia ) o zmianie
dotyczącej przedmiotu\
         \
Warunki końcowe :\
        Poprawnie zaktualizowana baza danych \
Założenia:\
Program dysponuje odpowiednio skonstruowaną bazą danych\
Program posiada informacje o danym przedmiocie \
Program umożliwia usunięcie danych \
Częstotliwość:\
        Kilkakrotnie w okresie semestru ( 4-5 m-cy )\
Wyzwalacz:\
        Użytkownik zaznacza z listy znajdującej sie po lewej stronie
 przedmiot który chce usunąć  a następnie  akcję : Usuń przedmiot w
dowolnym momencie przypadku użycia \
Podstawowy przebieg :\
uruchomiony system wyświetla listę przedmiotów \
użytkownik wybiera z listy przedmiotów, przedmiot który chce usunąć\
użytkownik wybiera akcję :  Usuń  przedmiot \
System :\
 wyświetla okno zapytania : Czy na pewno usunąć przedmiot\
użytkownik wybiera akcję  \
tak\
nie\
     c. system powraca do okna głównego \
\
     Przebieg alternatywny \
        4.b.A - system usuwa dany przedmiot z listy przedmiotów\
dalszy przebieg według podstawowego scenariusza\
        4.b.B - system nie usuwa przemiotu z listy przedmiotów \
dalszy przebieg według scenariusza głównego \
 \
\
\
\
\
\
