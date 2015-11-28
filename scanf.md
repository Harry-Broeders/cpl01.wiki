# Hoe voorkom ik dat mijn programma rare dingen doet als in plaats van een getal een letter wordt ingetypt?

Als je in C programma een getal inleest met `scanf` dan gebeuren er vreemde dingen als je in plaats van een getal letters intypt.

Bijvoorbeeld:

```
#c
#include <stdio.h>

int main(void)
{
    int getal;
    printf("Geef een geheel getal: ");
    scanf("%d", &getal);
    printf("Het getal is %d.\n", getal);
    return 0;
}

 