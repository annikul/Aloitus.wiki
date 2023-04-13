# Päivämäärät ja kellonajat
Python ei suoraan sisällä päivämäärä-kellonaika tietotyyppejä. Ne saa käyttöön pythonin perusasennukseen kuuluvan kirjaston avulla.

## Päivänmäärän muodostaminen

```python
import datetime # Pythonin sisäinen kirjasto aikamuotojen käsittelyyn

# Päiväyksen muodostuminen
year = 2023
mont = 3
day = 17
date = datetime.datetime(year, month, day)
print(date)

# Tulostaa:
2023-03-17 00:00:00
```

## Kuluva päivä ja kellonaika

```python
# Kuluvan päivän ja kellonajan selvittäminen
import datetime # Pythonin sisäinen kirjasto aikamuotojen käsittelyyn

just_now = datetime.datetime.now()

print(just_now)

# Tulostaa: 
2023-03-31 12:50:43.344971
```

## Kahden päivämäärän ero päivinä

```python
# Funktio joka laskee päivämäärien eron päivinä
def datediff(d1, d2):  # muuttuja on datediff voi olla minkä niminen vain, sekä d1 ja d2 voi olla mitä vain
    d1 = datetime.datetime.strptime(d1, "%Y-%m-%d")  # eka pvä. Pitää olla 2 datetime eka on moduulista toka on tähä tarkotettu
    d2 = datetime.datetime.strptime(d2, "%Y-%m-%d")   # toka pvä
    return abs((d2 - d1).days)    # abs = jos menee negatiiviseksi abs muuttaa sen positiiviseksi. Muuttaa eron päiviksi. 
                                   # Voisi muuttaa myös vuosiksi, kuukausiksi (days)
ero = datediff('2023-03-17', '2023-01-20') # Tässä eka on d1 ja toka d2. Tässä annetaan d1, d2 kysy indre?
print(ero)

# Tulostaa:
56
```

## Kahden kellonajan välinen ero

```python
# Funktio joka laskee kahden kellonajan välisen eron tunteina
def timediff(t1, t2):
    t1 = datetime.datetime.strptime(t1, "%H:%M:%S")
    t2 = datetime.datetime.strptime(t2, "€H:%M:%S")
    seconds = abs((t2 - t1).seconds) # Vain sekunnit ja mikrosekunnit on tuettu timedeltassa
    hours = seconds / 3600
    return hours

kesto = timediff('10:00:00', '14:30:00')
print(kesto)

# Tulostaa:
4.5
```

Päivämäärien muotoilussa ja käsittelyssä käytettävät muotoilumerkit [löytyvät täältä](https://www.w3schools.com/python/python_datetime.asp)