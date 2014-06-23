[Takaisin](Ohjekirja)

# Taulukot

| Komento | Kuvaus |
|:-------:|:------:|
|[LEN](#len)|palauttaa taulukon arvojen määrän|
|[MAX](#max)|etsii taulukon suurimman luvun|
|[MIN](#min)|etsii taulukon pienimmän luvun|
|[RANGE](#range)|palauttaa lukuvälin taulukkona|
|[REVERSE](#reverse)|kääntää taulukon toisinpäin|
|[SHUFFLE](#shuffle)|sekoittaa taulukon|
|[SORT](#sort)|järjestää taulukon|
|[SUM](#sum)|laskee taulukon lukujen summan|

### LEN

Funktio `LEN(t)` palauttaa taulukon `t` arvojen määrän.

Esimerkki:
```
DIM a[10] AS INTEGER
PRINT LEN(a) ' tulostaa 10
```

### MAX

Funktio `MAX(t)` palauttaa suurimman taulukon `t` luvuista.

Esimerkki:
```
DIM a[] = [2, 4, 1, 9, 7]
PRINT MAX(a) ' tulostaa 9
```

### MIN

Funktio `MIN(t)` palauttaa pienimmän taulukon `t` luvuista.

Esimerkki:
```
DIM a[] = [2, 4, 1, 9, 7]
PRINT MIN(a) ' tulostaa 1
```
### RANGE

Funktio `RANGE(a, b)` palauttaa taulukon, joka sisältää luvut väliltä `a`..`b`.

Esimerkki:
```
PRINT RANGE(3, 7) ' tulostaa [3, 4, 5, 6, 7]
```

### REVERSE

Funktio `REVERSE(t)` kääntää taulukon `t` sisällön toisinpäin.

Esimerkki:
```
DIM a[] = [1, 2, 3, 4, 5]
PRINT REVERSE(a) ' tulostaa [5, 4, 3, 2, 1]
```

### SHUFFLE

Funktio `SHUFFLE(t)` sekoittaa taulukon `t`.

Esimerkki:
```
DIM a[] = [1, 2, 3, 4, 5]
PRINT SHUFFLE(a) ' tulostaa esim. [3, 1, 2, 5, 4]
```

### SORT

Funktio `SORT(t)` järjestää taulukon `t`.

Esimerkki:
```
DIM a[] = [3, 1, 2, 5, 4]
PRINT SORT(a) ' tulostaa [1, 2, 3, 4, 5]
```

### SUM

Funktio `SUM(t)` laskee taulukon lukujen summan.

Esimerkki:
```
DIM a[] = [3, 1, 4, 2, 5]
PRINT SUM(a) ' tulostaa 15
```