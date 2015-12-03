# Gebruik `double` in plaats van `float`

In veel boeken over de programmeertaal C en in veel C programma's die je op het internet vindt, wordt voor het opslaan van een reëel getal een variabele van het type `float` gebruikt. Lang geleden was dit inderdaad gebruikelijk. Ik adviseer je echter, **als je een PC programmeert**, om in plaats van het type `float` het type `double` te gebruiken.

## Nauwkeurigheid van floating point getallen

Variabelen van het type `float` en variabelen van het type `double` zijn allebei bedoeld om reële getallen in op te slaan. Het verschil zit in het aantal bits dat voor de opslag wordt gebruikt. Een variabele van het type `float` wordt opgeslagen in 32 bits (4 bytes). Een variabele van het type `double` wordt opgeslagen in 64 bits (8 bytes). Een `double` heeft dus dubbel zoveel bits als een `float`. Dit verklaart meteen de naam van dit type. Doordat een `double` uit meer bits bestaat kunnen er grotere getallen in worden opgeslagen. Nog veel belangrijker is echter dat een `double` meer significante cijfers heeft en dus veel nauwkeuriger is. Een `float` heeft minimaal 6 en maximaal 9 significante cijfers en een `double` heeft minimaal 15 en maximaal 17 significante cijfers. In het onderstaande programma wordt de waarde 100.0 / 3.0 berekent als `float` en als `double` en afgedrukt met lekker veel cijfers achter de decimale punt.

```
#!C
#include <stdio.h>

int main(void)
{
    float f = 100.0 / 3.0;
    double d = 100.0 / 3.0;
    printf("f = %.20f\n", f);
    printf("d = %.20f\n", d);
    return 0;
}
```

Dit programma geeft als het gecompileerd wordt met gcc 4.8.1 de volgende uitvoer:

```
#!none
f = 33.33333206176757812500
d = 33.33333333333333570181
```

Zoals je weet kunnen `float`-variabelen worden afgedrukt met `printf` door de code `%f` te gebruiken. Variabelen van het type `double` kun je ook afdrukken met `%f`. Je ziet dat een `double` veel nauwkeuriger is dan een `float`.

**Let op!** Om variabelen van het type `double` in te lezen met `scanf` moet je het format `%lf` gebruiken in plaats van `%f`.

Getallen van het type `float` en `double` worden in de computer in het binaire talstelsel opgeslagen. Alle breuken die niet als *a / 2^b* geschreven kunnen worden (waarbij *a* en *b* gehele getallen zijn) moeten dan afgerond worden. In het tientallig stelsel moeten alle breuken die niet als *a / 10^c* geschreven kunnen worden (waarbij *a* en *c* gehele getallen zijn) afgerond worden. Omdat *10^c* gelijk is aan *2^c x 5^c* moeten alle getallen die in het decimale stelsel afgerond moeten worden in het binaire stelsel ook afgerond worden. Maar sommige getallen die in het decimale stelsel niet moeten worden afgerond moeten in het binaire stelsel wel afgerond worden. Bijvoorbeeld 102/10 = 10.2.

```
#!C
#include <stdio.h>

int main(void)
{
    float f = 102.0 / 10.0;
    double d = 102.0 / 10.0;
    printf("f = %.20f\n", f);
    printf("d = %.20f\n", d);
    return 0;
}
```

Dit programma geeft als het gecompileerd wordt met gcc 4.8.1 de volgende uitvoer:

```
#!none
f = 10.19999980926513671875
d = 10.19999999999999928946
```

Je ziet dat het getal 10.2 ook moet worden afgerond. 

 