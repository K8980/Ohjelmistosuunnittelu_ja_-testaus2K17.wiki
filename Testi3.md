### Testitapaus ID : TT03

Testitapauksen suunnittelija: Roope Melasniemi

Testitapauksen hyväksyjä: Roope Melasniemi

Luontipvm : 31.03.2017
### Päivityshistoria

versio 0.1 - 31.03.2017 - Roope Melasniemi - testitapaus luotu
### Testitapauksen kuvaus

Testataan, että palvelu osaa lukea ääneen tekstiä.

### Lähde testille

REQ10
[Ominaisuus 3 (ääneen luku)](Ominaisuus3)
### Alkutilanne (Pre-state):

Palvelussa täytyy olla jotain tekstiä, mitä lukea + jokin työkalu, millä valita mitä osioita lukea

### Testiaskeleet (Test Steps)

Avataan palvelu
Valitaan luettavaksi haluttava osio
Kuunnellaan
Siirrytään seuraavaan osioon
Kuunnellaan
Palataan edelliseen osioo
Kuunnellaan
### Huomioitava testin aikana

Ääneen luku ei välttämättä ole täydellinen. Jos ohjelmisto ei tunnista jotain sanaa se lukee vain kirjain kirjaimelta.

### Testin lopputilanne (End-State)

Palvelun jokaisessa osiossa ääneen luku toimi

### Testin "tuomio"/tulos (Pass/Fail Criteria):

## PASS