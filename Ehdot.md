[Takaisin](Ohjekirja)

# Ehtorakenteet

Ehtorakenteet muodostuvat seuraavasti:
```
IF nimi = "Uolevi" THEN
    PRINT "Moikka!"
END IF
```
```
IF nimi = "Uolevi" THEN
    PRINT "Moikka!"
ELSE
    PRINT "Häivy!"
END IF
```
```
IF nimi = "Uolevi" THEN
    PRINT "Moikka!"
ELSEIF nimi = "Maija" THEN
    PRINT "Heippa!"
ELSE
    PRINT "Häivy!"
END IF
```
Jos ehdon haarassa on vain yksi komento, sen voi kirjoittaa myös näin:
```
IF nimi = "Uolevi" THEN PRINT "Moikka!"
```
Ehdoissa voi käyttää seuraavia vertailuja:

* `a = b` - `a` on sama kuin `b`
* `a <> b` - `a` on eri kuin `b`
* `a < b` - `a` on pienempi kuin `b`
* `a <= b` - `a` on pienempi tai sama kuin `b`
* `a > b` - `a` on suurempi kuin `b`
* `a >= b` - `a` on suurempi tai sama kuin `b`

Lisäksi ehtoja voi yhdistellä näin:

* `x AND y` - `x` pätee ja `y` pätee
* `x OR y` - `x` pätee tai `y` pätee
* `NOT x` - `x` ei päde