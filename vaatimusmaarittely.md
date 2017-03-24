# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Tilaaja (Karo) on heittänyt ilmoille tilauksen, jossa hän pyyttää, että hänelle suunniteltaisiin järjestelmä päättötyön arviointi prosessiin. Karolla on tällä hetkellä itsetehty sivu (karua katseltavaa), joka ajaa osaa tästä prosessista (itse arviointi).



### Palvelukuvaus
Asiakas haluaa mahdollisimman automatisoidun järjestelmän, jossa ensimmäinen askel on, että käyttäjä: Oppilas submittaa järjestelmään päättötyöehdotuksen, joka menee automaattisesti siitä vaiheittain eteenpäin, ensin KV-vastaavalle, joka hyväksyttyään päättötyön, submittaa sen eteenpäin ohjaajille (2kpl), joista pääasiallinen ohjaaja pompottelee päättötyötä opiskelijan kanssa, kunnes päästään aikalailla lopulliseen versioon, tämä submitataan kakkos ohjaajalle, joka lukaisee päättötyön läpi ja submittaa vielä viimeiset korjausehdotukset. Opiskelija korjaa viimeiset ehdotukset ja submittaa version 1.0 arviointiin. Arviointikone lähettaa mailit kaikille arvioijille joissa on linkki arvionti lomakkeeseen, vastaukset saatuaan arviointi kone submittaa arvostelun eteenpäin, arviointijärjestelmän ulkopuolelle.



## Asiakastarina
Olli Opeskelija on opiskelija JAMKissa. Hän on neljännen vuoden opiskelija ja opinnäytetyö on valmistumassa. Hän on HackerMan. Ollilla ei ole harmainta hajua miten hänen opinnäytetyö tullaan arvioimaan ja arviointoi pdf tiedostoa on vaikea hänen ymmärtää. Onneksi karon helpolla arviointi ohjelmalla hän pystyi arvioimaan oman työnsä ja huomasi puutteita omassa työssään, joita ryhtyi tämän jälkeen kunnostamaan. Nyt Olli on tyytyväinen opinnäytetyöhönsä ja valmiina saamaan virallisen arvioinnin työstään kyseisellä arviointi ohjelmalla, johon ei kulu paljoa aikaa. :) 

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
### Palvelunkehittäjä (Karo)
Hän on palvelun luoja, joka ottaa palautetta vastaan ja tekee ohjelmaa oikeaan suuntaan.

### Tilaajat (asiakkaat/oppilaat)
Tilaajat ovat opiskelijoita ja opettajia jotka käyttävät Karon luomaa palvelua. Opettaja arvioi ohjelmalla opinnäytetyöt ja oppilaat saavat palautetta. Oppilaat tekevät itsearviointia ohjelmalla. 

### Ohjaajat 
Ohjaajat auttavat Karoa palvelun luonnissa, antavat palautetta ja ohjaavat häntä eteenpäin.

### Vertainen
Vertainen arvio karon ohjelman ja antaa hänelle tästä arvosanan.

### Koulutusvastaava
Koulutusvastaava hyväksyy opinnäytetyön aiheen ja on oleellinen, mutta pieni osa palvelun luomis prosessia.

## Sidosryhmäkuva (Stakeholder map)



![](https://i.imgur.com/vsZmk8Q.png)

## Asiakaspolku (Customer Journey)
![](http://i.imgur.com/LFQ8tOD.png)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | sign in mahdollisuus | toiminnalliset vaatimukset | kaikki käyttäjät | 
| REQ002 | login mahdollisuus | toiminnalliset vaatimukset | kaikki käyttäjät | 
| REQ003 | käyttö ilman login | toiminnalliset vaatimukset | Kaikki käyttäjät | 
| REQ004 | palautteen anto mahdollisuus | toiminnalliset vaatimukset | kaikki käyttäjät | 
| REQ005 | jos palvelu crashaa, käyttäjälle aukeaa ilmoitus josta hän voi ilmoittaa crasista palveluntarjoajalle | toiminnalliset vaatimukset | kaikki käyttäjät |
| REQ001 | Ruotsin kielinen arviointi mahdollisuus | toiminnalliset vaatimukset | ruotsinkieliset käyttäjät | 
| REQ001 | Isommat click ruudut (vaikka saman kokoiset kuin punaiset alueet jotka tulevat kun valitaan vaihtoehto) | toiminnalliset vaatimukset | kaikki käyttäjät | 
| REQ001 | print | toiminnalliset vaatimukset | kaikki käyttäjät | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Ei lagaa | Suorituskyky | Host | 
| REQ00x | Tulostaa arvioinnin 5 sekunnissa | Suorituskyky | Host | 
| REQ00x | Ei crashaa | Suorituskyky | Host | 

### Luotettavuus?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Laskee ka 2desimaalin tarkkuudella | Luotettavuus | Palvelutarjoaja  | 
| REQ00x | Antaa todenmukaisen palautteen | Luotettavuus | Palvelutarjoaja  | 
| REQ00x | Jos palvelu kaatuu, tiedot ei katoa | Luotettavuus | Palvelutarjoaja | 


### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Ulkopuoliset ei saa toisten arviointeja käsiin | Tietoturva | Host | 
| REQ00x | Ulkopuoliset ei saa toisen henk.koht. tietoja käsiin | Tietoturva | Host | 
| REQ00x | Tietoja ei tallenneta julkisesti | Tietoturva | Host | 
| REQ00x | Palvelulle jokin "virustorjunta" ettei vakoiluohjelmilla tms. saada toisten tietoja käsiin | Tietoturva | Host | 
| REQ00x | Palvelun tulee saada joltain palvelulta "tietoturvallisesti luotettavan" -palvelun titteli | Tietoturva | Host | 
| REQ00x | Palvelusta ei tule viruksia | Tietoturva | Host | 

### Käytettävyys

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Visuaalisesti luotettavan sivun näköinen | Käytettävyys | Palvelutarjoaja  | 
| REQ00x | Mahdollisimman yksin kertainen | Käytettävyys | Palvelutarjoaja | 
| REQ00x | Palvelulle käyttöohjeet, joista mummokin osaisi käyttää palvelua | Käytettävyys | Palvelutarjoaja  | 
| REQ00x | Ei palvelua peittäviä mainoksia sivulle/palvelulle | Käytettävyys | Palvelutarjoaja  | 
| REQ00x | ilmainen? | Käytettävyys | Palvelutarjoaja  | 


## Palvelu MockUp-prototyyppi




![](http://i.imgur.com/Xwtx3Ke.png)
https://ninjamock.com/s/17FWJ


## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 
