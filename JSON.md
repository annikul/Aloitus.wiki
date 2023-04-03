# Javascript Object Notation
JSON on menetelmä objektien ominaisuuksien tallentamisen avain-arvo-pareina. JSON-objektit ovat tekstimuotoisia (merkkijonoja) ja ne voidaan tallentaa suoraan tekstitiedostoon joko yksittäisinä objekteina tai objekteista muodostuvana listana. JSON-tuki on Pythonin sisäänrakennettu kirjasto.

## Python sanakirjan tallennus JSON -muotoon

```python
# Määritellään Python-sanakirja
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}

# Luodaan JSON-merkkijono (objekti)
json_jumppari = json.dumps(jumppari)

print(json_jumppari)

# Tulostaa:
{"nimi": "Erkki", "Pituus": 171, "Paino": 75.5}
```

JSON-muotoon muuttaminen on perusteltua silloin, kun tiedot halutaan tallentaa tiedostoon. Tiedostoksi tallennettaessa käytetään metodia `json.dump(data, file)`, jossa toisena parametrina on tiedosto, johon JSON-objekti (data) halutaan tallentaa. Tiedosto on valmisteltava ennen tallennusta kirjoittamista varten. Kirjoittamisen jälkeen tiedosto on muistettava sulkea, jotta sitä voidaan myöhemmin lukea uudelleen. Seuraaassa taulukossa on tiedoston käsittelyyn liittyvät tärkeimmät komennot:

|Komento tai parametri | Tarkoitus |
|--|--|
`open(file,mode)` | Avaa nimetyn tiedoston (file) haluttuun tilaan (mode)
`file.close()`| Sulkee tiedoston file
`'r'` | Lukumoodi: tiedostoa voi vain lukea, mutta ei muokata

