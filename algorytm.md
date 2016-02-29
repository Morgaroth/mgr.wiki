## algorytm

### struktura symulatora

Symulator składać się będzie z:

* rodziny aktorów budujących rejestr kwantowy, w szczególności:
    * aktorzy odpowiadają za niezerowe stany rejestru
    * istnieją aktorzy zarządzajacy:
        * aktor tworzący aktora z zerową amplitudą stanu
        <!--* aktor realizujący wykonanie aplikacji bramki-->

* modułu komunikacji z komputerem kwantowym przez protokół HTTP
    * odbierania zleceń wykonania bramki
    * monitorowania stanu komputera kwantowego
    
    
    
###### Poglądowy schemat całości symulatora

![Simulator](http://i.imgur.com/9naA2hY.png)

###### Schemat komputera kwantowego

![Computer](http://i.imgur.com/OoS6fBQ.png)

###### Schemat serwera

![Imgur](http://i.imgur.com/1pYDoeK.png)
 
###### Schemat komunikacji z użytkownikiem

![Imgur](http://i.imgur.com/drkR1kX.png)

###### Aktor reprezentuje stan

Aktor reprezentuje jeden ze stanów rejestru kwantowego, posiada:

* nazwę, którą jest ten stan, np 
    * <b>1010111001</b> => (akka://quide/user/comp1/1010111001), 
    * <b>1001</b> => (akka://quide/user/comp1/1001)
    * <b>100</b> => (akka://quide/user/comp1/100)
* amplitudę dla tego stanu, niezerową (aktor z zerową amplitudą powinien umrzeć)

###### Schemat algorytmu wykonania bramki

![Imgur](http://i.imgur.com/QNn46gn.png)

 * wysłanie informacji (operator + numery qbitów, na których ma być wykonany) do wszystkich aktorów rejestru
 * każdy aktor w rejestrze:
    * odbiera zlecenie wykonania operatora i numer qbitu
    * oblicza nazwę aktora do pary bazując na swoim stanie
        * aktor znając swoją nazwę i numer q-bitu, na którym operator ma być wykonany,
        zamieniając bit w swojej nazwie otrzymuje nazwę stanu przeciwnego
    * wynajduje aktora do pary po nazwie i wysyła mu swoją amplitudę
        * używając ActorSelection
    * otrzymuje wartość od aktora z pary wartość i oblicza nową wartość swojej amplitudy
    * sprawdza czy jego amplituda nie jest zbyt mała, jeśli jest, umiera
 * w przypadku gdy drugim aktorem z pary jest aktor nieistniejący zgłasza się specjalny aktor obsługujący tę 
    sytuację 
    * z użyciem mechanizmu dead-letters udostępnianego przez Akkę