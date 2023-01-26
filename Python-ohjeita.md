## Ehtolauseke

Ohjelmaan syötetyt koodit:
```python
# Tulostaa Tervetuloa! Ohjelma tulostaa aina  sen mikä ('') sisällä
print('Tervetuloa!') 

 # Tulostaa Kirjoita tunnussana: Ohjelma kysyy siis käyttäjältä tunnussanan. Tähän vastataan terminaalissa. 
 # inputilla kysytään käyttäjältä jotain. esim. Kuinka vanha olet? tai Anna ikäsi.
tunnussana = input("kirjoita tunnussana ")

# Ohjelma tarkistaa onko käyttäjä kirjoittanut tunnussanaksi python tai jotain muuta
if tunnussana == "python": 
# Tunnussana on python. 
    print("Matka voi alkaa...") 
else:
# Tunnussana ei ollut python
    print("Yritä uudestaan...")
```
Kirjoitin oikean tunnussanan. Ohjelma tulostaa:
```
Tervetuloa!
kirjoita tunnussana python
Matka voi alkaa...
```
Kirjoitin väärän tunnussanan. Ohjelma tulostaa:
```
Tervetuloa!
kirjoita tunnussana kookos
Yritä uudestaan...
```

## Merkkijono

Ohjelmaan syötetyt koodit:
```python
# Merkkijonoja ovat esimerkiksi "abc", "Uolevi" ja "kas vain!". Merkkijonoa ympäröivät lainausmerkit (") tai heittomerkit (')
# Merkkijonoja voi yhdistää +-merkillä: "esi" + "merkki" tarkoittaa samaa kuin "esimerkki".
print("Ohjelma alkaa...")
print("eka", "toka", "kolmas")
print("esi" + "merkki")
print("t" + "e" + "s" + "t" + "i")
print("Ohjelma päättyy...")
```

Ohjelma tulostaa:
```
Ohjelma alkaa...
eka toka kolmas
esimerkki
testi
Ohjelma päättyy...
```

Ohjelmaan syötetyt koodit:
```python
# \"Hei\" tarkoittaa että sanaan tulee terminaalissa heittomerkit ""
print("\"Hei\" on merkkijono")

# \n tarkoittaa rivinvaihtoa
print("eka\ntoka\nkolmas")

# kaksi \\ tarkoittaa kenoviivaa
print("c:\\python\\testi.py")
```

Ohjelma tulostaa:
```
"Hei" on merkkijono
eka
toka
kolmas
c:\python\testi.py
```

## Lukuarvoja

-Kokonaisluvun ja liukuluvun ero on siinä, että liukuluvussa on desimaaliosa. Kokonaislukuja ovat esimerkiksi 12, -275 ja 32700, ja liukulukuja ovat esimerkiksi 1.25, 124.0 ja -9239.11.

Lukuarvoilla voi laskea seuraavien laskutoimitusten ja sulkujen avulla:
| selitys | esimerkki | tulos |
|---|---|---|
| yhteenlasku | 3 + 4 | 7 |
| vähennyslasku | 7 - 20 | -13 |
| kertolasku | 11 * 8 | 88
| jakolasku | 17 / 4 | 4.25
| jakolaskun kokonaisosa | 17 // 4 | 4
| jakojäännös | 17 % 4 | 1
| potenssilasku | 2 ** 5 | 32

Ohjelmaan syötetyt koodit:
```python
print(1 + 2 + 3 + 4 + 5)
print(0.01 + 12.783 * (89 - 13))
print("Vuodessa on:")
print(365, "päivää")
print(365 * 24, "tuntia")
print(365 * 24 * 60, "minuuttia")
print(365 * 24 * 60 * 60, "sekuntia")
print("Jos 6 lasta saavat 45 karkkia,")
print("kukin lapsi saa", 45 // 6, "karkkia")
print("ja", 45 % 6, "karkkia jää yli.")
```
Ohjelma tulostaa:
```
15
971.5179999999999 
Vuodessa on:
365 päivää
8760 tuntia
525600 minuuttia
31536000 sekuntia
Jos 6 lasta saavat 45 karkkia,
kukin lapsi saa 7 karkkia
ja 3 karkkia jää yli.
```

## Muuttujat

-Muuttujassa voi olla merkkijono, lukuarvo tai jonkin muun tyyppistä tietoa. Muuttujalle annetaan aluksi arvo = -merkinnällä. Tämän jälkeen 
muuttujan arvoa voi käyttää myöhemmin ohjelmassa tai muuttujalle voi antaa uuden arvon. Muuttujan nimi on ohjelmoijan päätettävissä, ja hyvä nimi kertoo, mitä muuttuja sisältää. Muuttujan nimessä voi olla kirjaimia, numeroita ja alaviivoja, mutta se ei saa alkaa numerolla.


Ohjelmaan syötetyt koodit:
```python
# Muuttujia ovat nimi, vuosi, ika ja arvot Henrikki, 1672, 25
nimi = "Henrikki"
vuosi = 1672
ika = 25

# Ohjelma tulostaa terminaaliin muuttujien tilalle niille laitetut arvot
print(nimi, "on urhea ritari,")
print("syntynyt vuonna", vuosi, "kaukana täältä.")
print(nimi, "on tämän pelin sankari.")
print("Nyt", nimi, "on", ika, "vuotta vanha,")
print("eletään vuotta", vuosi + ika, "siis.")
````

Ohjelma tulostaa:
```
Henrikki on urhea ritari,
syntynyt vuonna 1672 kaukana täältä.
Henrikki on tämän pelin sankari.
Nyt Henrikki on 25 vuotta vanha,
eletään vuotta 1697 siis.
```

## Muuttuja käyttäjältä

-Muuttujan arvon voi kysyä käyttäjältä funktiolla **input**. Seuraavassa käyttäjä antaa **input** funktiolle arvoksi Leo ja Heippa

Ohjelmaan syötetyt koodit:
```python
# Tulostaa Nimi: Ohjelma kysyy siis käyttäjältä nimeä. Tähän vastataan terminaalissa. esim Leo
# inputilla kysytään käyttäjältä jotain. esim. Nimi tai Mikä on nimesi?
nimi = input("Nimi: ")

# Tulostaa viesti: Ohjelma kysyy siis käyttäjältä viestiä Tähän vastataan terminaalissa. esim Heippa
viesti = input("Viesti: ")

# Tulostaa nimen eli Leo ja sanoo:
print(nimi, "sanoo:")

# Tulostaa Heippa, Heippa, Heippa
print(viesti)
print(viesti)
print(viesti)
```

Ohjelma tulostaa:
```
Nimi: Leo
Viesti: Heippa
Leo sanoo:
Heippa
Heippa
Heippa
```

Ohjelmaan syötetyt koodit:
```python
# Tulostaa Nimi: Ohjelma kysyy siis käyttäjältä muuttujan nimi nimeä. Tähän vastataan terminaalissa. esim. Leo
nimi = input("Nimi: ")

# Tulostaa muuttujan jonka käyttäjä antoi nimelle. esim Leo
print(nimi)

# Muuttujan arvoksi muuttuu LeoLeo
nimi = nimi + nimi

# Tulostaa muuttujan jonka käyttäjä antoi nimelle kaksi kertaa. esim leoleo
print(nimi)

# Muuttujan arvoksi muuttuu LeoLeoLeoLeo
nimi = nimi + nimi

# Tulostaa muuttujan jonka käyttäjä antoi nimelle 4k ertaa. esim LeoLeoLeoLeo
print(nimi)
```

Ohjelma tulostaa:
```
Nimi: leo
leo
leoleo
leoleoleoleo
```

## Funktio

| funktio | toiminta |
|---|---|
len | laskee merkkijonon merkkien määrän
int | muuttaa arvon kokonaisluvuksi
float | muuttaa arvon liukuluvuksi
str | muuttaa arvon merkkijonoksi
round | pyöristää luvun halutulle tarkkuudelle
abs | laskee luvun itseisarvon