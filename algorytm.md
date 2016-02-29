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

###### Schemat algorytmu wykonania bramki

![Imgur](http://i.imgur.com/RINrwOc.png)