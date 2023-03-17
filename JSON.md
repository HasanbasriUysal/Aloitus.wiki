#Javascript Object Notation
JSON on menetelmä objektien ominaisuuksien tallentamiseen avain-arvo-pareina. JSON-objektit ovat tekstimuotoisia (merkkijonoja) ja ne voidaan tallentaa suoraan tekstitiedostoon joko yksitäisinä objekteina tai objekteista muodostuvana listana. JSON-tuki on Pythonin sisäänrakennettu kirjasto.

## Python sanakirjan tallennus JSON-muotoon
```# Määritellään Python-sanakirja
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}

# Luodaan JSON-merkkijono (objekti)
json_jumppari = json.dumps(jumppari)

print(json_jumppari)
```
JSON-muotoon muuttaminen on perusteltua silloin, kun tiedot halutaan tallentaa tiedostoon. Tiedostoksi tallennettaessa käytetään metodia json.dump(data, file), jossa toisena parametrina on tiedosto, johon JSON-objekti (data) halutaan tallentaa. Tiedosto on valmisteltava ennen tallennusta kirjoittamista varten. Kirjoittamisen jälkeen tiedosto on muistettava sulkea, jotta sitä voidaan myöhemmin lukea uudelleen. Seuraavassa taulukossa on tiedoston käsittelyyn liittyvät tärkeimmät komennot:


| Komento tai parametri | Tarkoitus |
| --- |---|
`open(file, mode)` | Avaa nimetyn tiedoston (file) haluttuun tilaan (mode)
`file.close()` | Sulkee tiedoston file
`'r'` | Lukutila (moodi=read): tiedostoa voi vain lukea, mutta ei muokata
`'w'` | Kirjoitustila (write): tiedosto ylikirjoitetaan, vanhat tiedot haviavat
`'a'` | Lisaystila (append): tallennus tapahtuu tiedoston loppuun, vanhat tiedot sailyvat
`'x'` | Luontitila (Create): luo uuden tiedoston, antaa virheen, jos ennestaan olemassa

Edellisiin moodeihin voidaan viela yhtistaa `t` tekstimuoto `b` -binaarimuoto Tekstimuoto on oletus.

## Uuden tiedoston luominen
Perinteista tapaa noudattaen uusi tiedosto voidaan luoda seuraavasti:
```python
#Luodaan tiedosto
file_to_use = open("kuntoilijat.json","x")
file_to_use.close() #Suljetaan tiedosto operaation jälkeen
```
## Sanakirjan tallennus JSON-tiedostoksi
Perinteisella tavalla toteutettu tallennus nayttaa seuraavalta:
```python
#Kirjoitetaan tiedostoon JSON-objekti
file_to_use = open("kuntoilijat.json","w")
json.dump(jumppari,file_to_use) #Muutetaan sanakirja Json muotoon ja tallennetaan se
file_to_use.close() #Suljetaan tiedosto
```
## JSON-tiedoston lukeminen takaisin sanakirjaksi
Perinteisella tavalla toteutettuna lukuoperaatio on  seuraava:
```python
#Luetaan JSON-objekti tiedostosta
file_to_use = open("kuntoilijat.json","r")
data = json.load(file_to_use)  #Luetaan ja muunnetaan alkuperaiseen muotoon
file_to_use.close() #Suljetaan tiedosto
print(data)
```
## Tiedostoon lisääminen with-rakenteen avulla
Seuraavassa esimerkissä on käytetty with-rakennetta, joka huolehtii automaattisesti tiedoston sulkemisesta ja muistin siistimisestä kirjoitusoperaation jälkeen:
```python
# Lisätään toinen JSON-objekti tiedoston loppuun
with open('kuntoilijat.json', 'a') as file_to_use:
    json.dump(jumppari2, file_to_use)
```
## Useamman sanakirjan tallennus JSON-tiedostoksi
Sanakirjasta voi muodostaa listan. Listaa puolestaan voi kayttää pinona, josta saadaan ensimmäisenä sinne viimeeksi lisätty sanakirja:
```python
#Luodaan tyhjä lista pinon perustaksi
jumppari_lista = []

#Määritellään Python-sanakirja
jumppari = {"nimi": "Erkki","Pituus": 171, "Paino": 75.5}
jumppari2 = {"nimi": "Essi","Pituus": 165, "Paino": 61.2}

#Lisätään jumpparit listaan 
jumppari_lista.append(jumppari)
jumppari_lista.append(jumppari2)

# Avatan tiedosto kirjoitustilaan ja tallenetaan lista
with open("kuntoilijat.json","w") as file_to_use:
    json.dump(jumppari_lista,file_to_use,indent=4)

#Avataan tiestosto lukutilaan
with open("kuntoilijat.json","r") as file_to_use:
    read_data = json.load(file_to_use) #Luetaan lista
    last_data = read_data.pop() #Poimitaan pinon viimeinen alkio
    print(last_data)
```

> :bulb: Jos haluaa tehdä JSON-objektilistasta helposti luettavan, voi lisätä sarkauksen dump-komentoon:
`json.dump(jumppari_lista,file_to_use,indent=4)` jolloin saadan 4 välilyönnin mittainen sisennys.
```python
[
    {
        "nimi": "Erkki",
        "Pituus": 171,
        "Paino": 75.5
    },
    {
        "nimi": "Essi",
        "Pituus": 165,
        "Paino": 61.2
    }
]
```