[Takaisin](Ohjekirja)

# Muuttujat

EppaBasicin muuttujatyypit ovat:

* `INTEGER` - kokonaisluku, esim. 17
* `DECIMAL` - desimaaliluku, esim. 6.23
* `STRING` - merkkijono, esim. "apina"

## Määrittely

Muuttujia määritellään seuraavasti:
```
DIM a AS INTEGER
DIM b AS DECIMAL
DIM c AS STRING
```
Määrittelyjä voi myös yhdistää:
```
DIM a AS INTEGER, b AS DECIMAL
```


Muuttujalle voi antaa myös arvon määrittelyssä, jolloin sen tyyppi päätellään automaattisesti:
```
DIM a = 12
DIM b = 7.22
DIM c = "abc"
```

## Lukumuuttujat

Lukumuuttujilla voi laskea seuraavaan tapaan:
```
DIM a = 3
DIM b = 7
DIM c = a + b
DIM d = 3 * c - 8
```
Mahdolliset operaatiot ovat `+`, `-`, `*`, `/` sekä `MOD`. Lisäksi voi käyttää sulkuja.

## Merkkijonot

Merkkijonoja voi yhdistää seuraavasti:
```
DIM a = "abc"
DIM b = "def"
DIM c = a + b
```

## Muunnokset

Funktio `STR` muuttaa lukumuuttujan merkkijonoksi, ja funktio `VAL` muuttaa merkkijonon lukumuuttujaksi.

Esimerkki:
```
DIM a AS INTEGER
DIM b AS STRING
a = 34
b = STR(a)
```