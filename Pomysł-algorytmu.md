 
## algorytm bazowy

#### algorytm opisany przez Joannę Patrzyk w swojej pracy magisterskiej

 * możliwe stany rejestru N-qbitowego przechowywane w słowniku
 * o kluczach będących nazwami stanów: |01010..>
 * wartości w słowniku są aplitudami tych stanów
 * stany o wartości 0 nie są przechowywane w słowniku
 
 * aplikacja bramki 1-qbitowej na qbicie n-tym polega na podzieleniu słownika stanów na pary stanów różniących się tym 
 bitem - np ⍺|01<b>0</b>11> i β|01<b>1</b>11>, ⍺|01<b>0</b>01> i β|01<b>1</b>01> itd ...
 * jeśli w słowniku nie ma pary do danego stanu, wówczas aplituda dla nieistniejącego stanu jest brane **0**
 * podane pary aplitud tworzą wektor dwuelementowy, który bez problemu mnoży się przez macierz operatora jednokubitowego
 * wynikowy wektor zawiera nowe aplitudy dla użytych stanów
 * bramka 2/3-qbitowa na chwilę obecną jest tylko bramką *controlled* i zachowuje się analogicznie

### Podparcie

* praca Joanny Patrzyk
* Unconventional Models of Computation: Third International Conference, UMC 2002, Kobe, Japan, October 15-19, 2002.str 230+
* [cos podobnego do pozycji wyzej](http://arxiv.org/pdf/quant-ph/0201042.pdf)

* ciężko znaleźć coś wgl w artykułach

### Inne

* jest z użyciem OpenMP, ale nie zrozumiałem zbyt wiele, no i nijak ma się do oszczędzania miejsca
  
## adaptacja algorytmu bazowego na środowisko aktorów

#### Założenia:
 
 * aktor może być odpowiedzialny za jeden stan o niezerowej amplitudzie
 * nazwa aktora jest jednoczenie stanem, np 0001, 1010, ...
 * Akka udostępnia mechanizm ActorSelection
 * aktor jest świadom stanu, który reprezentuje
 
#### Algorytm aplikacji bramki na rejestrze qbitowym:
 
 * wysłanie informacji (operator + numery qbitów na których ma być wykonany)
 * wykonanie bramki 1-qbitowej aktor:
 
    * odbiera zlecenie wykonania operatora i numer qbitu
    * oblicza nazwę aktora do pary bazując na swoim stanie
    * wynajduje aktora do pary po nazwie i wysyła mu swoją amplitudę
    * otrzymuje wartość od aktora z pary wartość i oblicza nową wartość swojej amplitudy
    * sprawdza czy jego amplituda nie jest zbyt mała, jeśli jest, umiera
    * w przypadku gdy drugim aktorem z pary jest aktor nieistniejący zgłasza się specjalny aktor obsługujący tę 
    sytuację

 * wykonanie bramki dwukubitowej: algorytm analogiczny do bramki 1-qbitowej
    
    * samopogrupowanie aktorów we czwórki
    * wymiana aplitud miedzy nimi interesowanymi aktorami
    * obliczenie nowych aplitud dla stanów

#### Algorytm wykonania algorytmu złożonego z listy bramek:
 
 * wykonanie synchroniczne wszystkich bramek z listy


#### Pomysły na ulepszenie zarządzania pamięcią

[źródło str 9](http://arxiv.org/pdf/quant-ph/9804039.pdf)

Nie do końca rozumiem ich strukturę do trzymania stanów rejestru, ale mają pomysł jak to jeszcze
zoptymalizować.