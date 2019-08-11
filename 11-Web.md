# Dienste
Im Internet finden sich unendlich viele Daten und Dienste, die wir downloaden oder anzapfen können, um eine bestimmte Anforderung zu lösen.  

In der GIS-Welt müssen z.B. häufig Koordinaten von einem System in ein anderes umgerechnet werden. Den Algorithmus zur Transformation müssen wir nicht selber entwickeln, sondern können dazu einen Dienst im Internet nutzen.  

# Requests
Die swisstopo stellt z.B. einen Dienst (Service) zur Verfügung, mit dem solche Koordinatentransformationen vorgenommen werden können.
https://www.swisstopo.admin.ch/de/karten-daten-online/calculation-services/m2m.html  

Auf der Webseite heisst es sinngemäss, dass wir über eine bestimmte URL mit der Übergabe der Parameter `easting` und `northig` die umgerechneten Koordinaten erhalten.  

Anhand des aufgeführten Beispiels wissen wir, dass unsere URL so aussehen muss:  
https://geodesy.geo.admin.ch/reframe/wgs84tolv03?easting=7.452&northing=46.928&format=json  

Im Browserfenster sehen wir nun das Resultat  
`{"easting": "601017.990423179", "northing": "197433.9052806796"}`

Nun gilt es das, was wir im Internetbrowser können, mit Python nachzustellen. 
Wir basteln die URL mit den Parametern zusammen zusammen und verwenden Variablen für die Koordinaten.

***
_Für die Kommunikation mit dem Internet ist das Modul `requests` bestens geeignet.  
Dieses ist nicht im Standardpaket von Python enthalten und muss zuerst installiert werden._  

_Innerhalb des Bundesnetzes müssen noch ein par Hürden überwunden werden, bis wir ins Internet kommen._  
_So muss ein Proxy angegeben werden und die Verschlüsselungsprüfung explizit ausgeschaltet werden._  
_Im Beispielcode sind diese Stellen mit Kommentaren markiert._
***

```python
import requests

e = 2600000
n = 1200000

# nur innerhalb des Bundesnetzes nötig
proxy = "https://proxy-bvcol.admin.ch:8080"
proxy_dict = {"http": proxy,
              "https": proxy}

service = "http://geodesy.geo.admin.ch/reframe/lv95towgs84"

parameter = {"easting": e,
             "northing": n,
             "format": "json"}

response = requests.get(url=service, 
                        params=parameter, 
                        proxies=proxy_dict,  # nur innerhalb des Bundesnetzes nötig
                        verify=False)  # nur innerhalb des Bundesnetzes nötig
result = response.json()

print(result["easting"])
print(result["northing"])
```

> **Übung: Koordinatentransformation**  
> `koordinaten.py`
>
> Das Gebäude von swisstopo hat die WGS84-Koordinaten 46.928°N 7.452°E. Unser Schulungsgebäude liegt bei der LV03-Koordinate 600050m 198760m.  
> - Wie weit sind die beiden Gebäude (Luftlinie) voneinander entfernt?
> - Runde das Resultat auf 10m genau
> 
> _Tipps:_
> - gehe schrittweise vor
> - programmiere zuerst die Transformation
> - berechne danach die Distanz (Pythagoras)
***
> **Übung: Webdienste BGDI**  
> `adresse.py`
> 1. Studiere die Dokumentation zu den Webdiensten der Bundes-Geodateninfrastruktur.  
> https://api3.geo.admin.ch/services/sdiservices.html#search  
> 2. Versuche zu einer beliebigen Adresse die Koordinaten zu erhalten.  
> https://api3.geo.admin.ch/rest/services/api/SearchServer?searchText=wabern&type=locations