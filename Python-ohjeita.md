## Ehtolauseke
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

## Merkkijono
```python
# Merkkijonoja ovat esimerkiksi "abc", "Uolevi" ja "kas vain!". Merkkijonoa ympäröivät lainausmerkit (") tai heittomerkit (')
# Merkkijonoja voi yhdistää +-merkillä: "esi" + "merkki" tarkoittaa samaa kuin "esimerkki".
print("Ohjelma alkaa...")
print("eka", "toka", "kolmas")
print("esi" + "merkki")
print("t" + "e" + "s" + "t" + "i")
print("Ohjelma päättyy...")
```
```
Ohjelma alkaa...
eka toka kolmas
esimerkki
testi
Ohjelma päättyy...
```

```python
# \"Hei\" tarkoittaa että sanaan tulee terminaalissa heittomerkit ""
print("\"Hei\" on merkkijono")

# \n tarkoittaa rivinvaihtoa
print("eka\ntoka\nkolmas")

# kaksi \\ tarkoittaa kenoviivaa
print("c:\\python\\testi.py")
```
```

"Hei" on merkkijono
eka
toka
kolmas
c:\python\testi.py
```