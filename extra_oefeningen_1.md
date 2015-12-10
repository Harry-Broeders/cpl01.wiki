# Extra oefeningen 1

Deze pagina bevat extra oefenopgaven met uitwerkingen. Om deze opgaven te kunnen maken moet je de computer de volgende opdrachten kunnen geven:

- onthouden
- rekenen
- beslissen
- herhalen
- in- en output

Bij elke opdracht staat vermeld welke C-functionaliteit in de uitwerking wordt gebruikt. Bedenk wel dat er altijd vele oplossingen mogelijk zijn. Zelfs voor een kleine opdracht.

# Even en oneven

Ontwerp een programma dat de gebruiker vraagt om positieve gehele getallen in te voeren. Dit programma moet net zo lang getallen inlezen totdat het getal 0 wordt ingevoerd. Hierna moet het programma afdrukken hoeveel even en hoeveel oneven getallen door de gebruiker zijn ingevoerd. Als de gebruiker negatieve getallen invoert dan moeten die niet worden meegeteld.

Tip: Een even getal is deelbaar door 2 en een oneven getal is niet deelbaar door 2. Als een getal `x` deelbaar is door 2 dan is `x % 2` gelijk aan 0. Als een getal `y` niet deelbaar is door 2 dan is `y % 2` gelijk aan 1.

In de uitwerking worden de volgende C-features gebruikt: `int`, rekenen (inclusief modulo `%`), `if`, `else`, `do while`, `scanf`, `printf` en `fflush`.

Als je `fflush` nog niet kent, lees dan: [Hoe voorkom ik dat mijn programma rare dingen doet als in plaats van een getal een letter wordt ingetypt?](scanf.md)

Uitwerking: [evenoneven.c](https://bitbucket.org/HR_ELEKTRO/cpl01/src/ffc2a5dbeaf9a8f2f3dfa8369643c6482273326b/extra_oefeningen_1/progs/evenoneven.c?at=master)
Dit programma is geschreven in C99 en bij het compileren moeten de volgende opties worden gebruikt: `-std=c99 -pedantic -Wall`. 

Mogelijke uitvoer van het bovenstaande programma (de invoer van de gebruiker is *cursief* weergegeven):

```
#!None
Geef een geheel getal groter dan of 0 om te stoppen: *7*
Geef een geheel getal groter dan of 0 om te stoppen: *34*
Geef een geheel getal groter dan of 0 om te stoppen: *19*
Geef een geheel getal groter dan of 0 om te stoppen: **-7**
Negatief getal genegeerd!
Geef een geheel getal groter dan of 0 om te stoppen: *101*
Geef een geheel getal groter dan of 0 om te stoppen: *0*

Het aantal even getallen is 1
Het aantal oneven getallen is 3
```

# Kerstboom

Een kerstboom is natuurlijk onmisbaar met Kerstmis. Om het aantal verbruikte kerstbomen te minderen moet je een programma schrijven dat een kerstboom met `+`-tekens afdrukt. De gebruiker voert een getal *n* (4 < *n* < 80) in dat de breedte van de kerstboom voorstelt. Het afdrukken van de kerstboom begint met de top (in het midden) en dijt per afgedrukte regel met twee `+`-tekens uit. De kerstboom moet natuurlijk wel een stam en een 'voet' of standaard hebben. Deze stam en voet moeten met `*`-tekens worden afgedrukt. De afmetingen van de stam en de voet zijn (als je het netjes doet) ook afhankelijk van $n$. Zorg ervoor dat het programma goed omgaat met de invoer $n$ ≤ 4 en $n$ ≥ 80. Aan het einde van het programma moet aan de gebruiker worden gevraagd of het programma herhaald moet worden. Als de gebruiker deze vraag beantwoord met `j` of `J`, dan moet het programma herhaald worden.

Deze opdracht is veel moeilijker dan hij lijkt. 

In de uitwerking worden de volgende C-features gebruikt: `char`, `int`, rekenen (inclusief modulo `%`), `do while`, `for`, `scanf`, `printf` en `fflush`.

Als je `fflush` nog niet kent, lees dan: [Hoe voorkom ik dat mijn programma rare dingen doet als in plaats van een getal een letter wordt ingetypt?](scanf.md)

Uitwerking: [kerstboom.c](https://bitbucket.org/HR_ELEKTRO/cpl01/src/ffc2a5dbeaf9a8f2f3dfa8369643c6482273326b/extra_oefeningen_1/progs/kerstboom.c?at=master)
Dit programma is geschreven in C99 en bij het compileren moeten de volgende opties worden gebruikt: `-std=c99 -pedantic -Wall`. 

Hier zijn enkele voorbeelden van kerstbomen die met het bovenstaande programma kunnen worden gemaakt:

`n`=5
```
#!none
  +
 +++
+++++
  *
 ***
``` 

`n`=10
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

`n`=23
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

`n`=41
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