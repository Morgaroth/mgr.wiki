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

###### Schemat części serwerowej
 
 