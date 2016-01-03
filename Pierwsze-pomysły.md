## budowa symulatora

Symulator składa się z nastepujących części:

* rejestr kwantowy, realizowany przez grupę aktorów, gdzie jeden jest odpowiedzialny za jeden kubit rejestru
* moduł wykonujący program kwantowy na podanym rejestrze, wykonanie jest sterowane przez wysyłanie wiadomośći
* moduł zapewniający wgląd w aktualny stan symulacji, potrzebny do prezentacji algorytmu


### rejestr kwantowy

* zbudowany z rodziny aktorów, 
* po jednym aktorze na kubit rejestru
* sterowany odbieranymi wiadomościami
* zmienia wektor kubitu przez aplikację na nim bramek/operatorów      
* świadomy i zdolny wymieniać informacje z innymi kubitami/aktorami
* indeksowany, zna swoją pozycję
* udostąpniający informację o swoim stanie na żądanie

### moduł wykonujący program kwantowy

* steruje rejestrem poprzez wysyłanie do jego aktorów wiadomości
* śwadom rozmiaru rejestru 
* komunikujący się z modułem prezentacji danych o aktualnym stanie symulacji

### wiadomości sterujące rejestrem

* `aplikacja operatorów`, zarówno jedno- jak wielokubitowych, zawierają informacje o:
    * operatorze do obliczenia
    * numerze sekwencyjnym: pozwalającym na chronologiczne wykonanie kroków programu
    * dodatkowe, zależności od innych kubitów, są 
* wiadomości sterujące wykonaniem, np `PAUSE`

### moduł zapewniający wgląd w stan rejestru

* kolekcjonowanie stanu rejestru 
* otrzymuje wiadomości od aktorów rejestru o aktualnym stanie po każdym kroku programu
* udostepniający tą wiedzę użycia


## budowa programów kwantowych

### podstawy 

* zbudowane z listy operatorów do wykonania, jedno- i wielokubitowych
* operatory mogą być proste (np proste bramki) jak i złożone (z wielu bramek prostych)
* operatory są opisane macierzami rzadkimi, implementowane z użyciem tablic asocjacyjnych 


### wykonanie

* wykonanie każdego opratora to wysłanie go do aktora w celu zaaplikowania na jego kubicie
* jeśli operator jest wielokubitowy otrzymują wszystkie kubity zaangażowane w kod
* każdy operator do wykonania ma numer kolejny przez co aktorzy są w stanie jednocześnie:
    * wykonywać operacje
    * nie zaburzać chronologi operatorów
* wykonanie krokowe uzyskane poprzez wiadomości zarządzające (PAUSE)


### równoległość

* uzyskana dzięki zrównolegleniu obliczeń niezależnych od siebie:
    * prostych bramek na różnych kubitach
    * opratorów na niezależnych kubitach rejestru operator A1 działający na q0-q3 moze być wykonany równolegle do operatora A2 na kubiice q6

### inteligencja

* aktor analizując fragment macierzy operatora jaki otrzymał jest w stan rozpoznać, czy wymaga stanu sąsiednich kubitów
* `tutaj mógłby się pojawić obrazek poglądowy`
* każda wiadomość zarządcy do rejestru ma numer sekwencyjny, ów numer jest globalny dla całego rejestru
* aktor/kubit otrzymując chronologicznie operatory do wykonania (pewnik Akki) może je szeregować
* kubit otrzymując dwie wiadomości z większą przerwą w sumerze sekwencyjnym rozpoznaje, żę tutaj był fragment walgorytmu nie dotyczący go
* kubit otrzymując operator wielokubitowy rozpoznaje od których kubitów potrzebuje informacji i negocjuje z nimi tą informację