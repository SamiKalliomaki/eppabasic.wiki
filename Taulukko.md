[Takaisin](Ohjekirja)

# Taulukko

Taulukon määrittelyssä annetaan hakasuluissa taulukon koko:
```
DIM a[10] AS INTEGER
```
Tämän jälkeen taulukon arvoihin voi viitata näin:
```
a[3] = 23
PRINT a[7] - a[2]
```
Taulukon määrittelyssä voi myös antaa suoraan sisällön, jolloin taulukon tyyppi ja koko päätellään automaattisesti:
```
DIM a[] = [4, 2, 7, 1]
```
Moniulotteista taulukkoa voi käyttää näin:
```
DIM a[5, 4] AS INTEGER
a[2, 1] = 4
```