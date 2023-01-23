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
Kirjoitin oikean tunnussanan
```
Tervetuloa!
kirjoita tunnussana python
Matka voi alkaa...
```
Kirjoitin väärän tunnussanan
```
Tervetuloa!
kirjoita tunnussana kookos
Yritä uudestaan...
```