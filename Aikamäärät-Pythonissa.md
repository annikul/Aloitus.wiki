# Päivämäärät ja kellonajat
Python ei suoraan sisällä päivämäärä-kellonaika tietotyyppejä. Ne saa käyttöön pythonin perusasennukseen kuuluvan kirjaston avulla.

```python
# Esimerkkejä päivämäärien, tiedostojen ja JSON-tiedostojen käytöstä

import datetime # Pythonin sisäinen kirjasto aikamuotojen käsittelyyn

# Päiväyksen muodostuminen

year = 2023
mont = 3
day = 17

date = datetime.datetime(year, mont, day)

print(date)
```
Tulostaa:
```
2023-03-17 00:00:00
```

```python
# Kuluvan päivän ja kellonajan selvittäminen

just_now = datetime.datetime.now()

print(just_now)
```
Tulostaa: 
```
2023-03-31 12:50:43.344971
```