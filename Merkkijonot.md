[Takaisin](Ohjekirja)

# Merkkijonot

| Komento | Kuvaus |
|:-------:|:------:|
|[ASC](#asc)|muuttaa merkin merkkikoodiksi|
|[CHR](#chr)|muuttaa merkkikoodin merkiksi|
|[INSTR](#instr)|etsii merkkijonosta|
|[JOIN](#join)|muodostaa taulukosta merkkijonon|
|[LEFT](#left)|erottaa osan merkkijonon alusta|
|[LEN](#len)|laskee merkkijonon pituuden|
|[LCASE](#lcase)|muuttaa merkit pieniksi|
|[MATCH](#match)|tarkistaa merkkijonon muodon|
|[MID](#mid)|erottaa osan merkkijonon keskeltä|
|[REPEAT](#repeat)|luo merkkijonon toistamalla|
|[REVERSE](#reverse)|kääntää merkkijonon toisinpäin|
|[RIGHT](#right)|erottaa osan merkkijonon lopusta|
|[ROT13](#rot13)|tekee ROT13-muunnoksen|
|[SPLIT](#split)|muodostaa merkkijonosta taulukon|
|[TRIM](#trim)|poistaa tyhjän merkkijonon ympäriltä|
|[UCASE](#ucase)|muuttaa merkit suuriksi|

### ASC

Funktio `ASC(x)` palauttaa merkkiä `x` vastaavan merkkikoodin.

Esimerkki:
```
PRINT ASC("A") ' tulostaa 65
```

### CHR

Funktio `CHR(x)` palauttaa merkkikoodia `x` vastavan merkin.

Esimerkki:
```
PRINT CHR(65) ' tulostaa "A"
```
### INSTR

Funktio `INSTR(a, b)` palauttaa ensimmäisen kohdan, jossa merkkijono `b` esiintyy merkkijonossa `a`. Jos tällaista kohtaa ei ole, funktio palauttaa arvon 0.

Funktio `INSTR(a, b, x)` palauttaa ensimmäisen kohdan, jossa merkkijono `b` esiintyy merkkijonossa `a` kohdasta `x` alkaen. Jos tällaista kohtaa ei ole, funktio palauttaa arvon 0.

Esimerkki:
```
PRINT INSTR("kalakukko", "laku") ' tulostaa 3
PRINT INSTR("kalakukko", "laki") ' tulostaa 0
PRINT INSTR("kalakukko", "k", 3) ' tulostaa 5
PRINT INSTR("kalakukko", "k", 7) ' tulostaa 7
PRINT INSTR("kalakukko", "k", 9) ' tulostaa 0
```
### JOIN

Funktio `JOIN(t, x)` muodostaa taulukosta `t` merkkijonon ja laittaa joka väliin merkkijonon `x`.

Esimerkki:
```
DIM t[3] AS STRING
t[1] = "APINA"
t[2] = "BANAANI"
t[3] = "CEMBALO"
PRINT JOIN(t, ",") ' tulostaa "APINA,BANAANI,CEMBALO"
```
### LEFT

Funktio `LEFT(t, x)` erottaa ensimmäiset `x` merkkiä merkkijonosta `t`.

Esimerkki:
```
PRINT LEFT("apina", 3) ' tulostaa "api"
```

### LEN

Funktio `LEN` palauttaa merkkijonon merkkien määrän.

Esimerkki:
```
PRINT LEN("cembalo") ' tulostaa 7
```

### LCASE

Funktio `LCASE(t)` muuttaa merkkijonon `t` merkit pieniksi.

Esimerkki:
```
PRINT LCASE("mOiKkA!") ' tulostaa "moikka!"
```

### MATCH

Funktio `MATCH(t, r)` tarkistaa, täsmääkö merkkijono `t` säännölliseen lausekkeeseen `r`. Jos merkkijono täsmää, funktio palauttaa 1, ja muuten 0.

Esimerkki:
```
PRINT MATCH("apina", "a.*a") ' tulostaa 1
PRINT MATCH("apina", "a.*p") ' tulostaa 0
```

### MID

Funktio `MID(t, x)` erottaa merkkijonon merkit kohdasta `x` alkaen.

Funktio `MID(t, x, c)` erottaa merkkijonosta `c` merkkiä kohdasta `x` alkaen.

Esimerkki:
```
PRINT MID("cembalo", 3) ' tulostaa "mbalo"
PRINT MID("cembalo", 3, 4) ' tulostaa "mbal"
```

### RIGHT

Funktio `RIGHT(t, x)` erottaa viimeiset `x` merkkiä merkkijonosta `t`.

Esimerkki:
```
PRINT RIGHT("apina", 3) ' tulostaa "ina"
```

### UCASE

Funktio `UCASE(t)` muuttaa merkkijonon `t` merkit suuriksi.

Esimerkki:
```
PRINT UCASE("mOiKkA!") ' tulostaa "MOIKKA!"
```

### REPEAT

Funktio `REPEAT(t, c)` palauttaa merkkijonon, jossa on merkkijonoa `t` peräkkäin `c` kertaa.

Esimerkki:
```
PRINT REPEAT("abc", 4) ' tulostaa "abcabcabcabc"
```

### REVERSE

Funktio `REVERSE(t)` palauttaa merkkijonon `t` toisinpäin käännettynä.

Esimerkki:
```
PRINT REVERSE("cembalo") ' tulostaa "olabmec"
```

### ROT13

Funktio `ROT13(t)` palauttaa merkkijonon `t` ROT13-muunnettuna.

Esimerkki:
```
PRINT ROT13("cembalo") ' tulostaa "przonyb"
```

### SPLIT

Funktio `SPLIT(t, x)` jakaa merkkijonon taulukoksi käyttäen erottimena merkkijonoa `x`.

Esimerkki:
```
DIM a[] = SPLIT("APINA,BANAANI,CEMBALO", ",")
PRINT a[1] ' tulostaa "APINA"
PRINT a[2] ' tulostaa "BANAANI"
PRINT a[3] ' tulostaa "CEMBALO"
```

### TRIM

Funktio `TRIM(t)` poistaa merkkijonon `t` ympäriltä välilyönnit ja muun tyhjän.

Esimerkki:
```
PRINT TRIM("   hei!  ") ' tulostaa "hei!"
```