# Muuttujat

Ohjelmissa käytetään yksinkertaisia muuttujia (variable of simple data type), joihin voidaan sijoitus lauseessa tallentaa yksi arvo kerrallaan, sekä rakenteellisia muuttujia (variable of constructed data type), joihin voidaan tallentaa useampia arvoja. Muuttujien käytön suhteen Python on erittäin joustava. Muuttujien nimet kirjoitetaan pienellä. Nimissä ei saa käyttää erikoismerkkejä tai skandinaavisia kirjaimia. Nimi ei myöskään voi alkaa numerolla. Useammasta osasta koostuvat nimet kirjoitetaan ns. snake case merkinnällä esim. matkan_pituus

# Yksinkertaiset muuttujat

| Tyyppi | Esimerkki | Huomautukset |
|---|---|---|
Kokonaisluku | osallistujat = 4 | tietotyyppi **int**
Liukuluku | lampotila = 25.5 | tietotyyppi ***float**
Merkkijono | etunimi = Kullervo | tietotyyppi **string**, arvo kirjoitetaan puolilainausmerkkien `'`tai lainausmerkkien `"`sisälle
Totuusarvo | pois_kaytosta = True | tietotyyppi boolean, vaihtoehdit **True** (tosi) ja **False** (epätosi)

## Tietotyypin muuttaminen

Monissa tilanteissa muuttujan tietotyyppiä on muutettava. Esimerkiksi konsolista syötetty tieto on aina merkkijono (**string**) ja sitä pitäisi ohjelmassa käsitellä numeerisena tietona. Syötetty tieto muutetaan tarpeen mukaan joko kokonaisluvukksi (int) tai liukuluvuksi (**float**). Joissakin tilanteissa tietotyypin muunnos voi tapahtua automaattisesti, esimerkiksi jakolaskun tuloksena kokonaisluku voi muuttua liukuluvuksi ilman muunnosfunktiota `float()`

```python
# Luetaan arvo näppäimistöltä (merkkijono)
syntymavuosi_str = input('Minä vuonna olet syntynyt? ')

# Muutetaan kokonaisluvuksi
syntymavuosi = int(syntymavuosi_str)

ika = 2021 - syntymavuosi
print('täytät tänä vuonna', ika, 'vuotta')

luku = 313

# Muunnetaan kokonaisluku merkkijonoksi
numerosarja = str(luku)
print('numerosarjassa', luku,  'on', len(numerosarja), 'numeroa' )

# Muunnetaan kokonaisluku liukuluvuksi 
print(luku, 'on desimaalilukuna', float(luku))
```

## Rakenteeliset muuttujat

Rakenteellisen tietotyypin jäsenenä (alkiona) voi olla mikä tahansa yksinkertainen tietotyyppi, kuten kokonais- ja liukuluku, totuusarvo tai merkkijono. Jäsenenä voi tietyin rajoituksin olla myös toinen rakenteellinen tietotyyppi. Taulukon esimerkeissä jäseninä on jokin merkkijono.

| Tyyppi | Esimerkki | Huomautukset |
|---|---|---|
Lista | kaupungit = ['Turku', 'Tampere', 'Oulu'] | tietotyyppi **list**, jäseniin viitataan indeksillä esim. kaupungit[0] on ensimmäinen jäsen (Turku), yksittäisen jäsenen arvon voi muuttaa
Monikko | kunnat = ('Nousiainen', 'Munamäki', 'Vehmaa' | tietotyyppi **tuple**, jäseniin viitataan indeksillä, yksittäisen jäsenen arvoa ei voi muuttaa
Joukko | kotielaiment = {'koira', 'kissa', 'lehmä'} | tietotyyppi **set**, jäseniin ei voi viitata indeksillä, eikä niiden arvoa voi muuttaa
Sanakirja | elain_ruotsiksi = {'koira':'hund', 'kissa':'katt', 'possu':'gris'} | tietotyyppi **dict**, avain-arvo-parit, arvoja voi muuttaa, avainten oltava ainutkertaisia, arvot haetaan avaimen perusteella

> 💡 Erilaisten sulkujen nimet on hyvä opetella sekä suomeksi että englanniksi: ( kaarisulku, **bracket** [ hakasulku, **square bracket** { aaltosulku, **curly bracket**.