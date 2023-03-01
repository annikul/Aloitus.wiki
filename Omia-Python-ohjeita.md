## Komento `print` 
-Lainausmerkeillä merkitään merkkijono, joka tulostuu ruudulle sellaisenaan

```python
print('Moi kaikki!')
```
Ohjelma tulostaa:
```
Moi kaikki!
```

-Jos kirjoitat monta komentoa peräkkäin, ne suoritetaan järjestyksessä ylhäältä alas.

```python
print("Tervetuloa opettelemaan ohjelmointia!")
print("Aluksi harjoitellaan print-komennon käyttöä.")
print("Tämä ohjelma tulostaa ruudulle kolme riviä tekstiä.")
```
Ohjelma tulostaa:
```
Tervetuloa opettelemaan ohjelmointia!
Aluksi harjoitellaan print-komennon käyttöä.
Tämä ohjelma tulostaa ruudulle kolme riviä tekstiä. 
```

-Teksti lainausmerkkeihin. Laita tuplahipsut.

```python
print('"Heti takaisin", poliisi huusi.') 
```
Ohjelma tulostaa:
```
"Heti takaisin", poliisi huusi.
```

## Laskutoimitukset 
-Jos laitamme `print` komennon sisälle laskutoimituksen, tulostuu ruudulle laskutoimituksen tulos. Laskutoimituksen ympärille ei laiteta lainausmerkkejä `''`. 

```python
print(2 + 5)
print(3 * 3)
print(2 + 2 * 10)
````
Ohjelma tulostaa:
```
7
9
22
```

-Lainausmerkeillä merkitään merkkijono, joka tulostetaan ruudulle sellaisenaan.

```python
print(2 + 2 * 10)
print("2 + 2 * 10")
```
Ohjelma tulostaa:
```
22
2 + 2 * 10
```

-Esimerkki merkkijonosta ja laskutoimituksesta:

```python
print("Tuntien määrä vuodessa:")
# vuodessa on 365 päivää ja jokaisessa 24 tuntia
print(365*24)
```
Ohjelma tulostaa:
```
Tuntien määrä vuodessa:
8760
```

## Funktio `input`
-Kysytään käyttäjältä jotain. ***Syöte*** tarkoittaa tietoa, jonka ohjelman käyttäjä antaa ohjelmalle.

```python
nimi = input("Anna nimesi: ")
print("Moi vaan, " + nimi)
```
Ohjelma tulostaa:
```
Anna nimesi: # Käyttäjä antaa nimensä esim. Pekka Python jonka jälkeen tulostuu
Moi vaan, Pekka Python
```

## Muuttujat
-Edellisessä ohjelmassa esiintyvä nimi on ***muuttuja***. Muuttujalla tarkoitetaan paikkaa, johon voidaan tallentaa jokin ***arvo*** kuten merkkijono tai lukuarvo. (esim. edellä tehdyt) Tämä arvo voidaan myöhemmin lukea tai sitten voidaan muuttaa.
-Muuttujat voi nimetä vapaasti, tiettyjä Python-kielen asettamia rajoituksia noudattaen.

-Muuttujaan viittaaminen. Muuttujaan voidaan viitata ohjelmassa useasti.

```python
nimi = input("Anna nimesi: ")

print("Moi, " + nimi + "!")
print(nimi + " on aika kiva nimi.")
```
Ohjelma tulostaa:
```
Anna nimesi: # Käyttäjä antaa nimensä esim. Pauli Python jonka jälkeen tulostuu
Moi, Pauli Python!
Pauli Python on aika kiva nimi.
```

-`print`-komennolla annetaan merkkijono, johon on yhdistetty valmista tekstiä ja käyttäjän syöte. Nämä on yhdistetty toisiinsa `+` joka yhdistää kaksi merkkijonoa yhdeksi uudeksi merkkijonoksi. Merkkijonoja voidaan yhdistää muuttujien arvoihin vapaasti. `nimi = muuttuja`

```python
nimi = input('Anna nimesi: ')
print('Moi ' + nimi + '! Varmistan vielä: nimesi on siis ' + nimi + '?')
```
Ohjelma tulostaa:
```
Anna nimesi: # Käyttäjä antaa nimensä esim. Leo jonka jälkeen tulostuu
Moi Leo! Varmistan vielä: nimesi on siis Leo?
```

-Ohjelmassa voi lukea useamman eri syötteen. Huomaa, että jokainen `input`-komennon kysymä merkkijono tallennetaan eri muuttujaan.

```python
nimi = input("Anna nimesi: ")
sposti = input("Anna sähköpostiosoitteesi: ")
lempinimi = input("Anna lempinimesi: ")

print("Varmistetaan vielä, että tiedot menivät oikein")
print("Nimesi: " + nimi)
print("Sähköpostiosoitteesi: " + sposti)
print("Lempinimesi: " + lempinimi)
```
Ohjelma tulostaa:
```
Anna nimesi: # Käyttäjä antaa nimensä esim. Nassu jonka jälkeen tulostuu
Anna sähköpostiosoitteesi: # Kyttäjä antaa s.postinsa esim. nassu@gmail.com jonka jälkeen tulostuu
Anna lempinimesi: # Käyttäjä antaa lempinimensä esim. naskali jonka jälkeen tulostuu
Varmistetaan vielä, että tiedot menivät oikein
Nimesi: Nassu
Sähköpostiosoitteesi: nassu@gmail.com
Lempinimesi: naskali
```

-Jos samaan muuttujaan luetaan syöte useamman kerran, uusi arvo ylikirjoittaa aina edellisen. 

```python
osoite = input("Mikä on osoitteesi? ")
print("Asut siis osoitteessa " + osoite)

osoite = input("Anna uusi osoite: ")
print("Osoite on nyt " + osoite)
```
Ohjelma tulostaa:
```
Mikä on osoitteesi? Pythonpolku 1 A 10
Asut siis osoitteessa Pythonpolku 1 A 10
Anna uusi osoite: Uusikatu 999
Osoite on nyt Uusikatu 999
```

-Jos samaan muuttujaan luetaan kaksi syötettä peräkkäin, ei ensimmäisenä syötettyyn arvoon siis pääse enää käsiksi.

```python
osoite = input("Mikä on osoitteesi? ")
osoite = input("Anna uusi osoite: ")

print("Osoite on nyt " + osoite)
```
Ohjelma tulostaa:
```
Mikä on osoitteesi? Pythonpolku 10
Anna uusi osoite: Ohjelmoijanraitti 230
Osoite on nyt Ohjelmoijanraitti 230
```

-Voimme tallentaa muuttujiin mitä tahansa sellaista tietoa, jota tarvitaan ohjelmassa myöhemmin.
-Muuttuja luodaan Pythonissa seuraavasti: muuttujan_nimi = input('...')
-Tässä ... tarkoittaa arvoa, joka tallennetaan muuttujaan jonka käyttäjä antaa. `input` on funktio joka ottaa yhden parametrin (Anna nimesi on tässä parametri) joka tulostetaan käyttäjälle terminaalissa esim. ***anna nimesi*** ja palauttaa käyttäjän syötteen muuttujaan

```python
nimi = input("Anna nimesi: ")
print("Moi, " + nimi)
```
Ohjelma tulostaa: 
```
Anna nimesi: # Käyttäjä antaa nimensä esim. Lenni jonka jälkeen tulostuu
Moi, Lenni
```

-Muuttujille voidaan antaa arvoja myös esimerkiksi näin.
-Tässä tapauksessa muuttujan arvo ei tule käyttäjältä vaan se on sama ohjelman jokaisella suoritus kerralla.

```python
etunimi = "Pekka"
sukunimi = "Pythonen"

nimi = etunimi + " " + sukunimi

print(nimi)
```
Ohjelma tulostaa:
```
Pekka Pythonen
```

## Muuttujan arvon muuttaminen.
-Muuttujan arvo voi nimensä mukaisesti muuttua. Niin kuin edellisessä osassa todettiin, uusi arvo ylikirjoittaa vanhan arvon.
-Esimerkiksi seuraavassa ohjelmassa muuttuja sana saa kolme eri arvoa. Muuttujan sisältö siis vaihtuu jokaisen sijoituksen yhteydessä

```python
sana = input("Anna sana: ")
print(sana)

sana = input("Anna toinen sana: ")
print(sana)

sana = "kaappi"
print(sana)
```
Ohjelma tulostaa:
```
Anna sana: # Käyttäjä antaa sanan esim. tyyny jonka jälkeen tulostuu
tyyny
Anna toinen sana: # Käyttäjä antaa toisen sanan esim. peitto jonka jälkeen tulostuu
peitto
kaappi # tätä ei kysytä käyttäjältä koska se on aikaisemmin itse päätetty ylhäällä että sana on kaappi
```

-Muuttujan sisältö siis vaihtuu jokaisen sijoituksen yhteydessä.
-Muuttujan uusi arvo voi myös perustua sen vanhaan arvoon. Esimerkiksi seuraavassa muuttuja sana saa ensin arvoksi käyttäjän syötteen. Tämän jälkeen muuttuja saa arvoksi vanhan arvonsa, jonka perään on lisätty kolme huutomerkkiä:

```python
sana = input("Anna sana: ")
print(sana)

sana = sana + "!!!"
print(sana)
```
Ohjelma tulostaa:
```
Anna sana: # Käyttäjä antaa sanan esim. testi jonka jälkeen tulostuu
testi
testi!!!
```

### Lisää muuttujan nimen valinnasta
-Muuttujat kannattaa nimetä niiden käyttötarkoituksen mukaan. Esimerkiksi jos muuttujassa on sana, nimi sana on parempi kuin a.

-Python ei rajoita muuttujien nimien pituutta, mutta eräitä muita sääntöjä muuttujien nimiin liittyy. Nimen täytyy alkaa kirjaimella ja se saa sisältää vain kirjaimia, numeroita ja alaviivoja _.

-Huomaa myös, että pienet ja isot kirjaimet ovat eri merkkejä. Muuttuja nimi on siis eri muuttuja kuin Nimi tai NIMI.

-Pythonissa muuttujien nimet on tapana kirjoittaa pienillä kirjaimilla. Jos nimessä on useita sanoja, niiden välissä on alaviiva.

## Kokonaisluvut
-Kokonaisluvun ympärille ei kirjoiteta lainausmerkkejä. Itse asiassa luvun ympärille kirjoitettavat lainausmerkit tarkoittavat, että kyseessä ei ole luku vaan merkkijono (joka tosin saattaa sisältää numeroita).

```python
ika = 24  # ikä on muuttuja, jonka sisältönä on kokonaisluku
print(ika)
```
Ohjelma tulostaa:
```
24
```

-Mitä eroa muuttujan tyypeillä siis on, kun seuraava ohjelma tulostaa samat arvot?

```python
luku1 = 100
luku2 = "100"

print(luku1)
print(luku2)
```
Ohjelma tulostaa:
```
100
100
```

-Tyypeillä on merkitystä, koska erilaiset operaatiot vaikuttavat eri tavalla erityyppisiin muuttujiin. Tarkastellaan seuraavaa esimerkkiä:

```python
luku1 = 100
luku2 = "100"

print(luku1 + luku1)
print(luku2 + luku2)
```
Ohjelma tulostaa:
```
200
100100
```
-Kahdelle lukuarvolle `+` `-` operaattori siis merkitsee yhteenlaskua, merkkijonoille taas yhdistämistä peräkkäin.

## Arvojen yhdistäminen tulostettaessa
-Seuraava ohjelma ei toimi, koska `"Tulos on "` ja `tulos` ovat erityyppisiä:

```python
tulos = 10 * 25
# seuraava rivi tuottaa virheen
print("Tulos on " + tulos)
```
Ohjelma tulostaa:
```
TypeError: unsupported operand type(s) for +: 'str' and 'int'
```

-Python kertoo, ettei kahden erityyppisen arvon yhdistäminen toimi. Tässä tapauksessa arvon `"Tulos on"` tyyppi on merkkijono ja arvon `tulos` tyyppi on kokonaisluku. Jos haluamme tulostaa yhdellä komennolla merkkijonon ja luvun, yhdistäminen onnistuu kuitenkin muuttamalla luku merkkijonoksi `str`-funktiolla. Esimerkiksi:

```python
tulos = 10 * 25
print("Tulos on " + str(tulos))
```
Ohjelma tulostaa:
```
Tulos on 250
```

-Toinen mahdollisuus on käyttää pilkkua `print`-komennossa. Tällöin komento tulostaa kaikki pilkuilla erotetut arvot riippumatta niiden tyypistä

```python
tulos = 10 * 25
print("Tulos on", tulos)
```
Ohjelma tulostaa:
```
Tulos on 250
```
-Huomaa, että tässä tapauksessa arvojen väliin ilmestyy automaattisesti yksi välilyönti tulostuksessa.

## Tulostaminen f-merkkijonojen avulla
-Niin sanotut f-merkkijonot tarjoavat kolmannen edellisiä joustavamman ja jopa helppokäyttöisemmän tavan tulostuksen muotoiluun.

-Aiempi tekstin ja kokonaisluvun tulostava esimerkki tehtäisiin f-merkkijonojen avulla seuraavasti:

```python
tulos = 10 * 25.              # Tulostettavan merkkijonon alussa on kirjain **f**, joka tarkoittaa, että 
print(f"Tulos on {tulos}")    # kyseessä on f-merkkijono. Merkkijonon sisälle on sijoitettu aaltosuluissa
                              # muuttuja `tulos`, jonka arvo tulee tulostuvan merkkijonon osaksi. 
                              # Tulostus on täsmälleen sama kuin aiemmissa esimerkeissä 
```  
Ohjelma tulostaa:
```
Tulos on 250
```

-Yksittäisen f-merkkijonon sisälle on mahdollista laittaa useampiakin muuttujia. Esimerkiksi

```python
nimi = "Arto"
ika = 39
kaupunki = "Espoo"
print(f"Hei {nimi}, olet {ika}-vuotias. Asuinpaikkasi on {kaupunki}.")
```
Ohjelma tulostaa:
```
Hei Arto, olet 39-vuotias. Asuinpaikkasi on Espoo.
```

-Huomaa, että täsmälleen tämän esimerkin kaltaista tulostusta on mahdotonta saada aikaan käyttämällä `print`-komennossa pilkkua:

```python
nimi = "Arto"
ika = 39
kaupunki = "Espoo"
print("Hei", nimi, ", olet", ika, "-vuotias. Asuinpaikkasi on", kaupunki, ".")
```
Ohjelma tulostaa:
```
Hei Arto , olet 39 -vuotias. Asuinpaikkasi on Espoo .
```
-Tulostuksessa on nyt välilyönti jokaisen erillisen osan välissä ja muutamassa kohdassa se aiheuttaa ongelman. Vaikka pilkullinen muoto `print`-komennosta on joskus kätevä, se aiheuttaa välillä harmaita hiuksia ja silloin on parempi käyttää f-merkkijonoja.

```python
nimi = "Teppo Testaaja"
ika = 20
taito1 = "python"
taso1 = "aloittelija"
taito2 = "java"
taso2 = "veteraani"
taito3 = "ohjelmointi"
taso3 = "puoliammattilainen"
ala = 2000
yla = 3000

print(f'nimeni on {nimi}, olen {ika} -vuotias \n') # saat välin näkymään terminaalissa kun laitat \n

print('taitoihini kuuluvat')
print(f' - {taito1} ({taso1})')
print(f' - {taito2} ({taso2})')
print(f' - {taito3} ({taso3})')

print('haen työtä, josta maksetaan palkkaa ' + str(ala) + ('-') + str(yla) + ' euroa kuussa' )

# Tarvittaessa jätä väli hipsu ja teksti väli esim: 'euroa = 2000-3000euroa  ja ' euroa = 2000-3000 euroa.
```
Ohjelma tulostaa:
```
nimeni on Teppo Testaaja, olen 20-vuotias

taitoihini kuuluvat
 - python (aloittelija)
 - java (veteraani)
 - ohjelmointi (puoliammattilainen)

haen työtä, josta maksetaan palkkaa 2000-3000 euroa kuussa
```

## Liukuluvut
-Liukuluku on käytännössä desimaalilukua. Liukulukuja voidaan käyttää melko samalla tavalla kuin kokonaislukuja.

```python
luku1 = 2.5
luku2 = -1.25
luku3 = 3.62

keskiarvo = (luku1 + luku2 + luku3) / 3
print(f"Keskiarvo: {keskiarvo}")
```
Ohjelma tulostaa:
```
Keskiarvo: 1.6233333333333333
```

```python
x = 27  # Nämä luvut voi vaihtaa ja silti laskutoimitukset toimii koska siinä on f
y = 15

yhteenlasku = (x + y)
vahennyslasku = (x - y)
kertolasku = (x * y)
jakolasku = (x / y)

print(f'{x} + {y} = {yhteenlasku}')
print(f'{x} - {y} = {vahennyslasku}')
print(f'{x} * {y} = {kertolasku}')
print(f'{x} / {y} = {jakolasku}')
```
Ohjelma tulostaa:
```
27 + 15 = 42
27 - 15 = 12
27 * 15 = 405
27 / 15 = 1.8
```

## `print`-komennon lisäparametri
-Jos `print`-komennolle annetaan lisäparametri `end='', ohjelma ei tulosta seuraavaa rivinvaihtoa merkkijonon jälkeen. end='' vaikuttaa aina vain seuraavaan riviin.

```python
# Koska kaikkien perässä on ,end='' tulostuu nyt kaikki printit yhdellä riville. 
print(5, end='')
print(" + ", end='')
print(8, end='')
print(" - ", end='')
print(4, end='')
print(" = ", end='')
print(5 + 8 - 4) # Tässä ei tarvita `end=''`koska ei ole seuraavaa riviä
```
Ohjelma tulostaa:
```
5 + 8 - 4 = 9
```

## Laskentaa luvuilla

| Merkki | Merkitys | Esimerkki | Tulos |
|---|---|---|---|
| `+` | Yhteenlasku | `2 + 4` | `6` |
| `-` | Vähennyslasku | `10 - 2.5` | `7.5` |
| `*` | Kertolasku | `-2 * 123` | `-246` |
| `/` | Jakolasku (liukuluku) | `9 /2` | `4.5`|
| `//` | Jakolasku (kokonaisluku) | `9 // 2` | `4` |
| `%` | Jakojäännös | `9 % 2`| `1` |
| `**` | Potenssi | `2 ** 3`| `8` |

-Laskujärjestys: potenssilaskut, kerto- ja jakolaskut ja lopuksi yhteen- ja vähennyslaskut. Järjestysvoidaan muuttaa sulkujen avulla.

```python
print(2 + 3 * 3)
print((2 + 3) * 3)
```
Ohjelma tulostaa:
```
11
15
```

## Operandit, operaattorit ja tyypit
-Laskutoimituksen osana on yleensä operandeja ja operaattoreita:
<img width="324" alt="Screenshot 2023-02-19 at 18 57 26" src="https://user-images.githubusercontent.com/122267866/219962703-8321c07b-6d13-4ec4-924e-802943f630b5.png">

-Yleensä operandien tyyppi ratkaisee lopputuloksen tyypin: jos lasketaan yhteen kaksi kokonaislukua, myös tulos on kokonaisluku. Jos taas vähennetään liukuluku toisesta liukuluvusta, myös tulos on liukuluku. Itse asiassa tulos on liukuluku, jos edes yksi operandeista lausekkeessa on liukuluku.
-Jakolasku / muodostaa Pythonissa poikkeuksen sääntöön: sen tulos on liukuluku, vaikka operandit olisivatkin kokonaislukuja (esim. 1 / 5 tuottaa liukuluvun 0.2).

```python
pituus = 172.5
paino = 68.55

# Painoindeki lasketaan jakamalla paino pituuden neliöllä
# Pituus ilmoitetaan kaavassa metreinä
bmi = paino / (pituus / 100) ** 2

print(f'Painoindeksi on {bmi}')
```
Ohjelma tulostaa:
```
Painoindeksi on 23.037177063642087
```

-Huomaa, että Pythonissa on myös kokonaislukujakolaskuoperaattori //, joka tuottaa kokonaisluvun, jos sen operandit ovat kokonaislukuja. Vastaus pyöristetään alaspäin kokonaisluvuksi

```python
x = 3
y = 2

print(f'/operaattori {x/y}')
print(f'//operaattori {x//y}')
```
Ohjelma tulostaa:
```
/-operaattori 1.5
//-operaattori 1
```

## Merkkijonon muuttaminen kokonaisluvuksi.
-Voimme muuttaa merkkijonon kokonaisluvuksi funktiolla `int`. Seuraava ohjelma lukee käyttäjältä syntymävuoden muuttujaan syote ja luo sitten toisen muuttujan vuosi, jossa on vuosi kokonaisluvuksi muutettuna. Tämän jälkeen voimme suorittaa laskun 2023-vuosi, jossa on mukana käyttäjän antama vuosi.

```python
syote = input("Minä vuonna olet syntynyt? ")
vuosi = int(syote)
print(f"Ikäsi vuoden 2023 lopussa: {2023 - vuosi}" )
```
Ohjelma tulostaa:
```
Minä vuonna olet syntynyt? # Käyttäjä antaa vuosiluvun esim. 1989, jonka jälkeen tulostuu
Ikäsi vuoden 2023 lopussa: 34
```

-Yleensä ei kannata luoda kahta muuttujaa (tässä `syöte` ja `vuosi`) lukuarvon lukemista varten, vaan voimme samalla kertaa lukea merkkijonon `ìnput`-funktiolla ja muuttaa sen kokonaisluvuksi `int`-funktiolla

```python
vuosi = int(input('Minä vuonna olet syntynyt? '))
print(f'Ikäsi vuoden 2020 lopussa: {2020 - vuosi}' )
```

## Merkkijonon muuttaminen liukuluvuksi.
-Voimme muuttaa merkkijonon liukuluvuksi fuktiolla `float`. Seuraava ohjelma kysyy käyttäjän painon ja pituuden ja laskee näiden tietojen avulla painoindeksin.

```python
pituus = float(input('Anna pituus: '))
paino = float(input('Anna paino: '))

pituus = pituus / 100
bmi = paino /pituus ** 2

print(f'Painoindeksi on {bmi}')
```
Ohjelma tulostaa:
```
Anna pituus: 163
Anna paino: 74.45
Painoindeksi on 28.02137829801649
```

-Ohjelma kysyy käyttäjältä lukua ja tulostaa luvun kerrottuna viidellä.

```python
luku = int(input('Anna luku: '))
yhteensa = luku * 5

print(f'Kun kerrotaan: {luku} luvulla 5, saadaan {yhteensa}')

# luku = int(input('Anna luku: ')) * 5 (jos pitäsi saada vain loppu summa niin voit tehdä kaiken yhdelle riville)
# print(luku)
````
Ohjelma tulostaa:
```
Anna luku: # Käyttäjä antaa jonkun luvun esim. 5
Kun kerrotaan: 5 luvulla 5, saadaan 25
```

-Ohjelma kysyy käyttäjältä tämän nimen ja syntymävuoden ja tulostaa sitten viestin.

```python
nimi = input('Anna nimi: ') # on parempi laittaa ikä erikseen
vuosi = int(input ('Anna syntymävuosi: ')) 
ika = 2023 - vuosi # on parempi laittaa ikä erikseen kuin vuodenkaa samaan

print(f'Moi {nimi}, olet {ika} vuotta vanha vuoden 2023 lopussa')
```
Ohjelma tulostaa:
```
Anna nimi: # Käyttäjä antaa nimen esim. Nassu. Tulostuu
Anna syntymävuosi: # Käyttäjä antaa syntymävuoden esim. 2020. Tulostuu
Moi Nassu, olet 3 vuotta vanha vuoden 2023 lopussa
```

## Muuttujien käyttöä
-Ohjelma laskee kolmen käyttäjän syöttämän luvun yhteen.

```python
luku1 = int(input('Ensimmäinen luku: '))
luku2 = int(input('Toinen luku: '))
luku3 = int(input('Kolmas luku: '))

summa = luku1 + luku2 + luku3
print(f'Lukujen summa: {summa}')
```
Ohjelma tulostaa:
```
Ensimmäinen luku: # Käyttäjä antaa luvun esim. 5
Toinen luku: # Käyttäjä antaa luvun esim. 21
Kolmas luku: # Käyttäjä antaa luvun esim. 7
Lukujen summa: 33  # Ohjelma tulostaa käyttäjän antamien lukujen summan
```

-Kaikki käyttäjän syötteet luetaan muuttujaan luku, jonka arvolla kasvatetaan muuttujan summa arvoa joka kerta sen jälkeen kun käyttäjältä on saatu uusi syöte.

Seuraava komento siis kasvattaa muuttujassa summa olevaa arvoa muuttujan luku arvolla. Esimerkiksi jos ennen komentoa summa on 3 ja luku on 2, niin komennon suorittamisen jälkeen muuttujan summa arvona on 5.
```
summa = summa + luku
```
Koska muuttujan arvon kasvattaminen on usein tarvittava toiminto, voimme kirjoittaa sen myös lyhyemmin näin:
```
summa += luku
```
-Tämän avulla saamme kirjoitettua ohjelman koodin tiiviimmin

```python
summa = 0

luku = int(input('Ensimmäinen luku: '))
summa += luku

luku = int(input('Toinen luku: '))
summa += luku

luku = int(input('Kolmas luku: '))
summa += luku

print(f'Lukujen summa: {summa}')
```
Ohjelma tulostaa:
```
Ensimmäinen luku: # Käyttäjä antaa luvun esim. 5
Toinen luku: # Käyttäjä antaa luvun esim. 21
Kolmas luku: # Käyttäjä antaa luvun esim. 7
Lukujen summa: 33  # Ohjelma tulostaa käyttäjän antamien lukujen summan
```

-Apumuuttujaa luku ei välttämättä tarvita ollenkaan. Käyttäjän antamat syötteet voitaisiin lisätätä yksi kerrallaan muuttujaan summa myös seuraavasti:

```python

```