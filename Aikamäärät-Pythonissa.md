#Päivämäärät ja kellonajat
Python ei suoraan sisällä päivämäärä-kellonaika tietotyyppeejä. Ne saa käyttöön pythonin perusasennukseen kuuluvan kirjaton avulla. 

##Päivämäärän muodostaminen

```python
import datetime # Pythonin sisainen kirjasto aikamuotojen kasittelyyn

#Päiväyksen muodostaminen
year = 2023
month = 3
day = 17
date = datetime.datetime(year,month,day)
print(date)
```
```
#Kuluvan päivän ja kellonajan selvittäminen
just_now = datetime.datetime.now()
print(just_now)
```