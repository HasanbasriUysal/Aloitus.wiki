#Päivämäärät ja kellonajat
Python ei suoraan sisällä päivämäärä-kellonaika tietotyyppeejä. Ne saa käyttöön pythonin perusasennukseen kuuluvan kirjaton avulla. 

## Päivämäärän muodostaminen

```python
import datetime # Pythonin sisainen kirjasto aikamuotojen kasittelyyn

#Päiväyksen muodostaminen
year = 2023
month = 3
day = 17
date = datetime.datetime(year,month,day)
print(date)
```
## Kuluvan päivän ja kellonaika
```python
#Kuluvan päivän ja kellonajan selvittäminen
just_now = datetime.datetime.now()
print(just_now)
```
## Kahden päivämäärän ero päivinä
```python
#Funktio. joka laskee päivämäärien eron päivinä
def datediff(d1, d2):
    d1 = datetime.datetime.strptime(d1, "%Y-%m-%d")
    d2 = datetime.datetime.strptime(d2, "%Y-%m-%d")
    return abs((d2 - d1).days)

ero = datediff("2023-03-17","2023-01-20")
print(ero)
```
päivämäärien muotoilussa ja käsitelyssä käyttävät muotoilumerkit [löytyvät täältä.](https://www.w3schools.com/python/python_datetime.asp)

## Kahden kellonajan välinen ero
```python
# Funktio, joka laskee kahden kellonajan välisen eron tunteina
def timediff(t1, t2):
    t1 = datetime.datetime.strptime(t1, "%H:%M:%S")
    t2 = datetime.datetime.strptime(t2, "%H:%M:%S")
    seconds = abs((t2 - t1).seconds) # Vain sekunnit ja mikrosekunnit on tuettu timedeltassa
    hours = seconds / 3600
    return hours

kesto = timediff('10:00:00', '14:30:00')
print(kesto)
```