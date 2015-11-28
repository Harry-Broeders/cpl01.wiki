# Hoe voorkom ik dat mijn programma rare dingen doet als in plaats van een getal een letter wordt ingetypt?

Als je in C programma een getal inleest met `scanf` dan gebeuren er vreemde dingen als je in plaats van een getal letters intypt.

Bijvoorbeeld [probleem.c](https://bitbucket.org/HR_ELEKTRO/cpl01/raw/cb28cf7e964de73a535a778401c88b51963d299e/scanf/progs/probleem.c):


```
#!C

#include <stdio.h>

int main(void)
{
    int getal;
    printf("Geef een geheel getal: ");
    scanf("%d", &getal);
    printf("Het getal is %d.\n", getal);
    return 0;
}
```

Als je dit programma uitvoert en als invoer het woord `Hallo` intypt dan verschijnt de volgende uitvoer:


```
#!none

Geef een geheel getal: Hallo
Het getal is 55.
```
 

 