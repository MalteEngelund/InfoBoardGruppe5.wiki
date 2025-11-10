# Infoboards til medieafdelingen

Denne opgave går ud på at opsætte medieafdelingens digitale informationstavle (infoboard). 

Opgaven skal løses som gruppearbejde med tre elever i hver gruppe.

Som udgangspunkt skal tavlerne bygges i HTML, CSS og Javascript. I må gerne anvende yderligere libraries og frameworks hvis I kan overskue dette. 

## Design:
Eleverne på Mediegrafiker uddannelsen har lavet nogle design som I kan følge eller lade jer inspirere af. I finder deres udkast nederst i opgaven. 

eller i figma [HER](https://www.figma.com/team_invite/redeem/XlTbosOmwjsOvIugF0GBoC)

## Faste elementer på tavlerne:
* Kommende aktiviteter:
Afdelingens kommende aktiviteter skal vises med tid, titel, uddannelse, holdnavn og lokale. I skal udtænke en strategi for hvornår der skiftes mellem aktuelle og fortløbende aktiviteter. 
* Ugens menu:
Det skal være muligt at se hvad kantinen har på menuen i den pågældende uge. Når en dag overskrides fjernes dagens menu fra listen.
* Bustider:
Det skal være muligt at se tider for de fem næste busafgange. Listen skal vises med busnummer, retning og antal minutter til afgang.
* Ur:
Tavlen skal vises med et tydeligt ur.

## Valgfrie ideer:
* Nyhedsfeed:
I kan lave et nyhedsfeed i bunden af skærmen, hvor man får overskrifterne fra de seneste nyheder fra eksempelvis TV2. 
* Aktuelle skolenyheder:
I kan overveje at lave en hero eller videoafspilning der viser en aktuel skolenyhed i fuld skærm med et vis tidsinterval.

## Links til API, feed og dokumentation
* Link til Postman dokumentation:
https://documenter.getpostman.com/view/6540576/TVCZaAub#f1d9ed5e-73ff-4b6d-9534-4f4291bbcb9
* Link til aktivitets API:
https://iws.itcn.dk/techcollege/schedules?departmentcode=smed
* Link til TV2 newsfeed:
https://api.rss2json.com/v1/api.json?rss_url=https%3A%2F%2Fwww.dr.dk%2Fnyheder%2Fservice%2Ffeeds%2Fallenyheder%23
* Link til vejr API:
https://api.openweathermap.org/data/2.5/weather?q=Aalborg&appid=4d58d6f0a435bf7c5a52e2030f17682d&units=metric
* Link til kantine api:
https://infoskaerm.techcollege.dk/umbraco/api/content/getcanteenmenu/?type=json
* Link til rejseplanens API:
https://www.rejseplanen.dk/api/nearbyDepartureBoard?accessId=5b71ed68-7338-4589-8293-f81f0dc92cf2&originCoordLat=57.048731&originCoordLong=9.968186&format=json

## Lidt råd med på vejen
Vi arbejder med eksterne API’er. Det kan betyde at data og loadtid kan være uregelmæssige og det kan tage lang tid at hente data ned fra API’erne og nogle gange er de ikke tilgængelige.

I kan altid kopiere JSON outputtet fra et API og gemme det i en lokal fil og så arbejde op imod den. Så får I selvfølgelig ikke friske data men det kan betale sig i udviklingsprocessen da det er nemt og hurtigt at tilgå en lokal fil. Desuden har flere af API’erne restriktioner på datakald hvilket betyder at I kan blive blokeret, hvis I laver for mange kald.

## Figma designs
[HER](https://www.figma.com/team_invite/redeem/XlTbosOmwjsOvIugF0GBoC)

## Præsentation & aflevering
Sitet skal afleveres som et link til gruppens Github repository.

Som afslutning på opgaven skal hver gruppe præsentere deres site for klassen. Hver præsentation skal vare cirka 10 minutter og indeholde følgende:

* Proces
* Design
* Teknologi
