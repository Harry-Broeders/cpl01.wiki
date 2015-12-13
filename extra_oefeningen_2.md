# Extra oefeningen 2

Deze pagina bevat extra oefenopgaven met uitwerkingen. Deze oefeningen zijn een vervolg op [extra oefeningen 1](extra_oefeningen_1.md). In deze opgaven wordt niet alleen gebruik gemaakt van onthouden, rekenen, beslissen, herhalen, in- en output, maar ook van functies en array's.

Bij elke opdracht staat vermeld welke C-features in de uitwerking worden gebruikt. Bedenk wel dat er altijd vele oplossingen mogelijk zijn.

Alle onderstaande programma's zijn geschreven in C99 en bij het compileren moeten de volgende opties worden gebruikt: `-std=c99 -pedantic -Wall`. 

## Perfecte getallen
Een perfect getal is een getal dat gelijk is aan de som van al zijn eigen delers (behalve zichzelf). 
Bijvoorbeeld: 28 is (slechts) deelbaar door 14, 7, 4, 2 en 1 en 14 + 7 + 4 + 2 + 1 = 28, dus 28 is een perfect getal. 
Zie eventueel voor verdere uitleg [https://nl.wikipedia.org/wiki/Perfect_getal](https://nl.wikipedia.org/wiki/Perfect_getal). 
Het is nog niet bekend hoeveel perfecte getallen er zijn. 
Er zijn slechts 5 perfecte getallen die in een variabele van het type `int` passen, namelijk `6`, `28`, `496`, `8128` en `33550336`.
Er zijn veel meer perfecte getallen bekend maar die zijn allemaal groter van 2^31 (twee tot de macht eenendertig) en die passen dus niet in een variabele van het type `int`.

Schrijf een functie `isPerfect` die bepaalt of een getal van het type `int` perfect is. 
Als dit zo is moet de functie de waarde 1 teruggeven en als dit niet zo is moet de functie de waarde 0 teruggeven. 
Het is niet nodig om rekenkundig te bepalen of het getal perfect is. 
Je kunt het als argument meegegeven getal simpel vergelijken met de 5 perfecte getallen die in een variabele van het type `int` passen.

Gebruik het onderstaande programma om de functie `isPerfect` te testen.

```
#!C
int main(void)
{
    // testprogramma voor isPerfect
    if (
        isPerfect(0) == 0 &&
        isPerfect(1) == 0 &&
        isPerfect(5) == 0 &&
        isPerfect(6) == 1 &&
        isPerfect(7) == 0 &&
        isPerfect(28) == 1 &&
        isPerfect(101) == 0 &&
        isPerfect(496) == 1 &&
        isPerfect(8128) == 1 &&
        isPerfect(33550336) == 1 &&
        isPerfect(-33550336) == 0
    )
    {
        printf("Test geslaagd.\n");
    }
    else
    {
        printf("Test NIET geslaagd!\n");
    }
}
```
In de uitwerking worden de volgende C-features gebruikt: `int`, vergelijken, booleaanse algebra en functie.

Uitwerking: [isPerfect.c](https://bitbucket.org/HR_ELEKTRO/cpl01/src/31a66d8f66678bb0db79f41155952e2239cd27a4/extra_oefeningen_2/progs/perfect.c?at=master).

Hoewel dit een eenvoudige functie is zijn er toch heel veel mogelijke oplossingen, zie [21 goede antwoorden op een eenvoudige programmeervraag](goede_antwoorden.md).

## Minimum

Het bepalen van een minimum uit een reeks getallen wordt vaak gebruikt. Denk hierbij bijvoorbeeld aan het bepalen van de minimale temperatuur van de dag.

Schrijf en implementeer een functie genaamd `min2`, die het minimum teruggeeft van twee gehele getallen.

Schrijf en implementeer een functie genaamd `min5`, die het minimum teruggeeft  van vijf gehele getallen. 
Natuurlijk kan er een functie worden geschreven die via meerdere vergelijkingen het minimum van vijf getallen bepaalt maar dat is niet nodig. 
Je kunt het minimum van meerdere getallen namelijk óók bepalen met behulp van de `min2`-functie. Zo kun je bijvoorbeeld het minimum van drie getallen bepalen door aan één van de parameters van `min2` het minimum van twee getallen door te geven! De `min2`-functie wordt dus gebruikt als argument in een (andere) `min2`-functie.
Implementeer een `min5`-functie die alleen maar `min2`-functies gebruikt.

Gebruik het onderstaande programma om de functie `min5` te testen.

```
#!C
int main(void)
{
    // testprogramma voor min5
    if (
        min5(10, 11, 12, 13, 14) == 10 &&
        min5(11, 10, 12, 13, 14) == 10 &&
        min5(11, 12, 10, 13, 14) == 10 &&
        min5(11, 12, 13, 10, 14) == 10 &&
        min5(11, 12, 13, 14, 10) == 10 &&
        min5(10, 10, 10, 10, 10) == 10 &&
        min5(10, 10, -10, 10, 10) == -10
    )
    {
        printf("Test geslaagd.\n");
    }
    else
    {
        printf("Test NIET geslaagd!\n");
        printf("min5(10, 11, 12, 13, 14) => %d\n", min5(10, 11, 12, 13, 14));
        printf("min5(11, 10, 12, 13, 14) => %d\n", min5(11, 10, 12, 13, 14));
        printf("min5(11, 12, 10, 13, 14) => %d\n", min5(11, 12, 10, 13, 14));
        printf("min5(11, 12, 13, 10, 14) => %d\n", min5(11, 12, 13, 10, 14));
        printf("min5(11, 12, 13, 14, 10) => %d\n", min5(11, 12, 13, 14, 10));
        printf("min5(10, 10, 10, 10, 10) => %d\n", min5(10, 10, 10, 10, 10));
        printf("min5(10, 10, -10, 10, 10) => %d\n", min5(10, 10, -10, 10, 10));
    }
}
```

In de uitwerking worden de volgende C-features gebruikt: `int`, `if`, `else`, `return` en functies.

Uitwerking: [min5.c](https://bitbucket.org/HR_ELEKTRO/cpl01/src/3b7ceb9606991aa649648f8434c4f0746ea50ee9/extra_oefeningen_2/progs/min5.c?at=master).

## Binair afdrukken van een integer

In standaard C kunnen we een integer in het decimale talstelsel afdrukken door `%d` te gebruiken in een `printf`-functieaanroep. 
Het is ook mogelijk om met behulp van de standaard `printf`-functie een integer in het hexadecimale talstelsel af te drukken. 
Zoek zelf uit hoe je dit moet doen op [http://en.cppreference.com/w/c/io/fprintf](http://en.cppreference.com/w/c/io/fprintf). 
Schrijf een C-programma waarmee de waarden 0 t/m 255 in het hexadecimale stelsel worden afgedrukt (16 getallen per regel).

De gewenste uitvoer is:
```
#!None
00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
10 11 12 13 14 15 16 17 18 19 1A 1B 1C 1D 1E 1F
20 21 22 23 24 25 26 27 28 29 2A 2B 2C 2D 2E 2F
30 31 32 33 34 35 36 37 38 39 3A 3B 3C 3D 3E 3F
40 41 42 43 44 45 46 47 48 49 4A 4B 4C 4D 4E 4F
50 51 52 53 54 55 56 57 58 59 5A 5B 5C 5D 5E 5F
60 61 62 63 64 65 66 67 68 69 6A 6B 6C 6D 6E 6F
70 71 72 73 74 75 76 77 78 79 7A 7B 7C 7D 7E 7F
80 81 82 83 84 85 86 87 88 89 8A 8B 8C 8D 8E 8F
90 91 92 93 94 95 96 97 98 99 9A 9B 9C 9D 9E 9F
A0 A1 A2 A3 A4 A5 A6 A7 A8 A9 AA AB AC AD AE AF
B0 B1 B2 B3 B4 B5 B6 B7 B8 B9 BA BB BC BD BE BF
C0 C1 C2 C3 C4 C5 C6 C7 C8 C9 CA CB CC CD CE CF
D0 D1 D2 D3 D4 D5 D6 D7 D8 D9 DA DB DC DD DE DF
E0 E1 E2 E3 E4 E5 E6 E7 E8 E9 EA EB EC ED EE EF
F0 F1 F2 F3 F4 F5 F6 F7 F8 F9 FA FB FC FD FE FF
```

In de uitwerking worden de volgende C-features gebruikt: `int`, `for` en `printf`.

Uitwerking: [hextabel.c](https://bitbucket.org/HR_ELEKTRO/cpl01/src/3b7ceb9606991aa649648f8434c4f0746ea50ee9/extra_oefeningen_2/progs/hextabel.c?at=master).

Er is echter geen standaard manier om een integer in het binaire talstelsel af te drukken. 
Bij sommige implementaties van `printf` is dit mogelijk door `%b` te gebruiken maar in standaard C99 is dit niet toegestaan.

Test of het in Code::Blocks mogelijk is om een integer in het binaire talstelsel af te drukken met `printf("%d (decimaal) = %b (binair)", 189, 189);`. 

Uitwerking: [printf_bin.c](https://bitbucket.org/HR_ELEKTRO/cpl01/src/3b7ceb9606991aa649648f8434c4f0746ea50ee9/extra_oefeningen_2/progs/printf_bin.c?at=master).

De uitvoer van dit programma is:
```
#!None
189 (decimaal) = %b (binair)
```

We zullen dus zelf een functie moeten maken om een integer in het binaire talstelsel af te drukken.

Schrijf een functie `print_binary` waarmee de als argument meegegeven integer tussen 0 en 255 (inclusief) in het binaire talstelsel wordt afgedrukt.

Hint: om te kijken of het hoogste bit (bit 7; we nummeren van 7 t/m 0) een 0 of 1 is, kun je het getal vergelijken met 128, de hoogste macht in een 8-bit binair getal. 
Is het getal 128 of groter, dan is het meest significante bit 1, anders is het 0. 
Als bit 7 de waarde 1 heeft, moet je 128 van het getal aftrekken.
Vervolgens kun je op vergelijkbare wijze de overige bits, van 6 tot 0, een voor een afgaan. 
Door gebruik van een `for`-lus kun je de oplossing efficiënt programmeren.

Gebruik deze functie vervolgens om de waarden 0 t/m 255 in het binaire talstelsel af te drukken (8 getallen per regel).

De gewenste uitvoer is:
```
#!None
00000000 00000001 00000010 00000011 00000100 00000101 00000110 00000111
00001000 00001001 00001010 00001011 00001100 00001101 00001110 00001111
00010000 00010001 00010010 00010011 00010100 00010101 00010110 00010111
00011000 00011001 00011010 00011011 00011100 00011101 00011110 00011111
00100000 00100001 00100010 00100011 00100100 00100101 00100110 00100111
00101000 00101001 00101010 00101011 00101100 00101101 00101110 00101111
00110000 00110001 00110010 00110011 00110100 00110101 00110110 00110111
00111000 00111001 00111010 00111011 00111100 00111101 00111110 00111111
01000000 01000001 01000010 01000011 01000100 01000101 01000110 01000111
01001000 01001001 01001010 01001011 01001100 01001101 01001110 01001111
01010000 01010001 01010010 01010011 01010100 01010101 01010110 01010111
01011000 01011001 01011010 01011011 01011100 01011101 01011110 01011111
01100000 01100001 01100010 01100011 01100100 01100101 01100110 01100111
01101000 01101001 01101010 01101011 01101100 01101101 01101110 01101111
01110000 01110001 01110010 01110011 01110100 01110101 01110110 01110111
01111000 01111001 01111010 01111011 01111100 01111101 01111110 01111111
10000000 10000001 10000010 10000011 10000100 10000101 10000110 10000111
10001000 10001001 10001010 10001011 10001100 10001101 10001110 10001111
10010000 10010001 10010010 10010011 10010100 10010101 10010110 10010111
10011000 10011001 10011010 10011011 10011100 10011101 10011110 10011111
10100000 10100001 10100010 10100011 10100100 10100101 10100110 10100111
10101000 10101001 10101010 10101011 10101100 10101101 10101110 10101111
10110000 10110001 10110010 10110011 10110100 10110101 10110110 10110111
10111000 10111001 10111010 10111011 10111100 10111101 10111110 10111111
11000000 11000001 11000010 11000011 11000100 11000101 11000110 11000111
11001000 11001001 11001010 11001011 11001100 11001101 11001110 11001111
11010000 11010001 11010010 11010011 11010100 11010101 11010110 11010111
11011000 11011001 11011010 11011011 11011100 11011101 11011110 11011111
11100000 11100001 11100010 11100011 11100100 11100101 11100110 11100111
11101000 11101001 11101010 11101011 11101100 11101101 11101110 11101111
11110000 11110001 11110010 11110011 11110100 11110101 11110110 11110111
11111000 11111001 11111010 11111011 11111100 11111101 11111110 11111111
```

In de uitwerking worden de volgende C-features gebruikt: `int`, `if`, `else`, `for`, `printf` en functie.

Uitwerking: [print_binary.c](https://bitbucket.org/HR_ELEKTRO/cpl01/src/3b7ceb9606991aa649648f8434c4f0746ea50ee9/extra_oefeningen_2/progs/print_binary.c?at=master).

##Getallen uitschrijven
Het Genootschap Onze Taal geeft als richtlijn om getallen tot twintig in lopende tekst als woord te schrijven en niet als getal, zie [https://onzetaal.nl/taaladvies/advies/getallen-in-letters-of-cijfers](https://onzetaal.nl/taaladvies/advies/getallen-in-letters-of-cijfers). 
Met behulp van de onderstaande functies kun je getallen automatisch omzetten in woorden.

### Getallen van 1 tot 10 uitschrijven
Schrijf een functie `schrijfTot10` waarmee een als argument meegegeven getal vanaf 0 tot en met 9 als woord wordt uitgeschreven. 
Test deze functie met alle geldige en enkele ongeldig argumenten.

De aanroep `schrijfTot10(8)` moet dus als gevolg hebben dat het woord `acht` op het scherm wordt afgedrukt. 

In de uitwerking worden de volgende C-features gebruikt: `int`, `switch`, `for`, `printf` en functie.

Uitwerking: [schrijfTot10.c](https://bitbucket.org/HR_ELEKTRO/cpl01/src/3b7ceb9606991aa649648f8434c4f0746ea50ee9/extra_oefeningen_2/progs/schrijfTot10.c?at=master).

### Getallen van 1 tot 100 uitschrijven
Schrijf een functie `schrijfTot100` waarmee een als argument meegegeven getal vanaf 0 tot en met 99 als woord wordt uitgeschreven. 
Test deze functie met alle geldige en enkele ongeldig argumenten.

De aanroep `schrijfTot100(99)` moet dus als gevolg hebben dat het woord `negenennegentig` op het scherm wordt afgedrukt. 

Tip: Je kunt slim (2x) gebruik maken van de functie `schrijfTot10` die je eerder hebt gemaakt. 
Bedenk dat je de eenheden van een getal kunt vinden met de formule `getal % 10`. 
De tientallen voor een getal kleiner dan 100 kun je vinden met de formule `getal / 10`.

In de uitwerking worden de volgende C-features gebruikt: `int`, `switch`, `for`, `printf` en functies.

Uitwerking: [schrijfTot100.c](https://bitbucket.org/HR_ELEKTRO/cpl01/src/3b7ceb9606991aa649648f8434c4f0746ea50ee9/extra_oefeningen_2/progs/schrijfTot100.c?at=master).

### Getallen van 1 tot 1000 uitschrijven
Schrijf een functie `schrijfTot1000` waarmee een als argument meegegeven getal vanaf 0 tot en met 999 als woord wordt uitgeschreven. 
Test deze functie met alle geldige en enkele ongeldig argumenten.

De aanroep `schrijfTot1000(713)` moet dus als gevolg hebben dat het woord `zevenhonderddertien` op het scherm wordt afgedrukt. 

Tip: Je kunt slim gebruik maken van de functies `schrijfTot10` en `schrijfTot10` die je eerder hebt gemaakt.

In de uitwerking worden de volgende C-features gebruikt: `int`, `switch`, `for`, `printf` en functies.

Uitwerking: [schrijfTot1000.c](https://bitbucket.org/HR_ELEKTRO/cpl01/src/3b7ceb9606991aa649648f8434c4f0746ea50ee9/extra_oefeningen_2/progs/schrijfTot1000.c?at=master).



