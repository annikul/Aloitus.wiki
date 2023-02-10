# Jakelun luominen

Python-sovellus vaatii käyttäjältä Python-tulkin toimiakseen. Jos halutaan tehdä ilman tulkkia toimiva sovellus, luodaan asennuspaketti, joka sisältää Python-linkkikirjaston (dll) ja tarvittavat Python-kirjastot ja moduulit sekä muut sovelluksen käyttämät tiedostot. Asennuspaketin lisäksi voidaan luoda asennusohjelma (installer).

## Jakelu Github-repositoriosta

## Työvaiheet
1. Kloonataan repositorio paikalliselle koneelle
2. Luodaan Python-virtuaaliympäristö
3. Päivitetään `pip` uusimpaan versioon
4. Ladataan tarvittavat ulkoiset kirjastot `pip`-komentojen avulla

### Virtuaaliympäristön luominen

Jotta sovelluksen vaatimat kirjastot eivät sotkisi koneen muiden Python-ohjelmien toimintaa, luodaan virtuaaliympäristö, jonka Python-tulkkia käytetään sovelluksen ohjelmoinnissa, ja johon lisäkirjastot asennetaan. Virtuaaliympäristö luodaan terminaalissa komennolla `python -m venv venv`. Komento luo hakemiston `venv`. Sen alihakemistosta löytyy aktivointikomento `Activate.ps1` joka käynnistetään terminaalissa komennolla `...\venv\Scripts> .\Activate`. Merkintä `...` tarkoittaa polun alkuosaa, joka riippuu siitä, mihin hakemistoon repositorio on kloonattu. Aktivoinnin jälkeen vaihdetaan Python-tulkiksi `venv`-hakemiston Python tulkki.


### Kirjastojen lataaminen

Sovellus saattaa käyttää kirjastoja. Python-terminologiassa kaikki Python-tiedostot, joita ohjelma käyttää, ovat moduuleja (module). Yleisesti käytetään kuitenkin termiä kirjasto, kun tarkoitetaan erikseen ladattavaa Python tiedostoa, jonka joku toinen on kirjoittanut yleiseen käyttöön. Kirjasto voi olla ulkoinen kirjasto, joka on otettava käyttöön erikseen asentamalla tai sisäinen kirjasto, joka tulee Python-tulkin mukana.

Esimerkiksi jos sovellus tarvitsee **Qt**-käyttöliittymän kirjastoja, ne asennetaan komennolla `pip install PyQt5`. Ennen kirjastojen asennusta kannattaa päivittä kirjastojen asennusohjelma komennolla `pip install --upgrade pip`.

### Pyinstaller

Ohjelman avulla luodaan ajettava tiedosto Python-projektista. Se asennetaan komennolla 
`pip install -U pyinstaller`. Sovelluksen pääohjelman (maintainGui.py) avulla luodaan esimääritys tulevasta sovelluksesta komennolla `pyinstaller maintainGui.py`se luo `build`ja `dist`hakemistot joihin ohjelman ajokelpoinen koodi luodaan. Projektin juurihakemistoon luodaan `spec`-tiedosto, esimerkissä `maintainGui.spec`tiedostoa muokkaamalla sisällytetään tarvittavat muut tiedostot asennusohjelmaan.

