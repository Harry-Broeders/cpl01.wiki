# Extra oefeningen 1

Deze pagina bevat extra oefenopgaven met uitwerkingen. Om deze opgaven te kunnen maken moet je de computer de volgende opdrachten kunnen geven:

- onthouden
- rekenen
- beslissen
- herhalen
- in- en output

Bij elke opdracht staat vermeld welke C-functionaliteit in de uitwerking wordt gebruikt. Bedenk wel dat er altijd vele oplossingen mogelijk zijn. Zelfs voor een kleine opdracht.

# Kerstboom

Een kerstboom is natuurlijk onmisbaar met Kerstmis. Om het aantal verbruikte kerstbomen te minderen moet je een programma schrijven dat een kerstboom met '+'-tekens afdrukt. De gebruiker voert een getal n (4 < n < 80) in dat de breedte van de kerstboom voorstelt. Het afdrukken van de kerstboom begint met de top (in het midden) en dijt per afgedrukte regel met twee ‘+’-tekens uit. De kerstboom moet natuurlijk wel een stam en een ‘voet’ of standaard hebben. Deze stam en voet moeten met '*'-tekens worden afgedrukt. De afmetingen van de stam en de voet zijn (als je het netjes doet) ook afhankelijk van n. Zorg ervoor dat het programma goed omgaat met de invoer n ≤ 4 en n ≥ 80. Aan het einde van het programma moet aan de gebruiker worden gevraagd of het programma herhaald moet worden. Als de gebruiker deze vraag beantwoord met 'j' of 'J', dan moet het programma herhaald worden.

Deze opdracht is veel moeilijker dan hij lijkt. 

In de uitwerking worden de volgende C-features gebruikt: `char`, `int`, rekenen (inclusief modulo `%`), `do while,` `for`, `scanf`, `printf` en `fflush`.

Als je `fflush` nog niet kent, lees dan: [Hoe voorkom ik dat mijn programma rare dingen doet als in plaats van een getal een letter wordt ingetypt?](scanf.md)

Uitwerking: [kerstboom.c]()
Dit programma is geschreven in C99 en bij het compileren moeten de volgende opties worden gebruikt: `-std=c99 -pedantic -Wall`. 

Hier zijn enkele voorbeelden van kerstbomen die met het bovenstaande programma kunnen worden gemaakt:

n=5
```
#!none
  +
 +++
+++++
  *
 ***
``` 

n=10
```
#!none
    ++
   ++++
  ++++++
 ++++++++
++++++++++
    **
  ******
```

n=23
```
#!none
           +
          +++
         +++++
        +++++++
       +++++++++
      +++++++++++
     +++++++++++++
    +++++++++++++++
   +++++++++++++++++
  +++++++++++++++++++
 +++++++++++++++++++++
+++++++++++++++++++++++
          ***
          ***
          ***
       *********
```

n=41
```
                    +
                   +++
                  +++++
                 +++++++
                +++++++++
               +++++++++++
              +++++++++++++
             +++++++++++++++
            +++++++++++++++++
           +++++++++++++++++++
          +++++++++++++++++++++
         +++++++++++++++++++++++
        +++++++++++++++++++++++++
       +++++++++++++++++++++++++++
      +++++++++++++++++++++++++++++
     +++++++++++++++++++++++++++++++
    +++++++++++++++++++++++++++++++++
   +++++++++++++++++++++++++++++++++++
  +++++++++++++++++++++++++++++++++++++
 +++++++++++++++++++++++++++++++++++++++
+++++++++++++++++++++++++++++++++++++++++
                   ***
                   ***
                   ***
                   ***
                   ***
                *********
                *********
``` 