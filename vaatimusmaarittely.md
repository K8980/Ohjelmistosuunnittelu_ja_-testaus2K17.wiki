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
Asiakas haluaa mahdollisimman automatisoidun järjestelmän, jossa ensimmäinen askel on, että käyttäjä: Oppilas submittaa järjestelmään päättötyöehdotuksen, joka menee automaattisesti siitä vaiheittain eteenpäin, ensin KV-vastaavalle, joka hyväksyttyään päättötyön, submittaa sen eteenpäin ohjaajille (2kpl), joista pääasiallinen ohjaaja pompottelee päättötyötä opiskelijan kanssa, kunnes päästään aikalailla lopulliseen versioon, tämä submitataan kakkos ohjaajalle, joka lukaisee päättötyön läpi ja submittaa vielä viimeiset korjausehdotukset. Opiskelija korjaa viimeiset ehdotukset ja submittaa tämän version arviointiin. Arviointikone lähettaa mailit kaikille arvioijille joissa on linkki arvionti lomakkeeseen, vastaukset saatuaan arviointi kone submittaa arvostelun eteenpäin, arviointijärjestelmän ulkopuolelle.

## Vaatimusmäärittelytyön tilaaja

Työn tilaajana toimi Karo Saharinen Lehtori, Senior Lecturer IT, Institute of Information Technology Teknologia, School of Technology

##Vaatimusmäärittelyn toimittaja

Toimittajana toimi Roope Melasniemi, Opiskelija, JAMK, ohjelmointi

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

## Touchpoint
![](http://i.imgur.com/9mdsrjS.png)

## Käyttötapauksia
![](http://i.imgur.com/S9dAFUM.png)

Ohjaajalle tulee järjestelmästä ilmoitus, että hänelle on annettu ohjattava oppilas ja että jossain vaiheessa tulee ilmootusta tarkastettavasta raportista.

Opiskelija tekee opinäytetyö raporttia kotona koulussa missä nyt tekeekään.

Johonkin tiettyyn pisteeseen asti päästyään, opiskelija lähettää työn järjestelmään ja kuittaa sen omalta osaltaan "valmiiksi" ohjaajan tarkastusta varten.

Ohjaaja saa ilmoituksen jörjestelmästä, että uusi tarkastettava työ on nyt saatavilla.

Ohjaaja lataa raportin koneelleen ja tarkastaa sen, jonka jälkeen ohjaaja palaa järjestelmään ja täyttää lomakkeen jossa kertoo mitä lisää mitä parantaa ja mikä on ns. Pielessä. Ja kuittaa työn tarkastetuksi mutta ei valmiiksi.

Työ palaa takaisin opiskelijalle ja rumba alkaa alusta, kunnes opettaja kuittaa päättötyön valmiiksi, jossa vaiheessa päättötyö menee arviointiin.

![](http://i.imgur.com/2F3DHDE.png)

Ohjaaja 2 saa ilmoituksen järjestelmästä, että uusi raportti (versio 0.99) on luettavissa järjestelmässä ja odottaa arviointia / kuittausta. Ohjaaja 2 lukee ja kuittaa raportin jos hyväksytty, tai pompauttaa vielä kerran oppilaalle ehdotuksineen ja korjauspyyntöineen josta tulee sitten versio 1.0.

Kaikki arviointi prosessissa mukana olevat ihmiset, saavat tiedon järjestelmästä, että uusi raportti on tullut arvioitavaksi ja odottaa kuittausta. ilmoituksen mukana tulee linkki raporttiin.

Järjestelmä voisi lähettää arviointi lomake linkin vaikka päivän myöhemmin raportin latauksen jälkeen, jonne jokainen voi käydä syöttämässä arvionsa raportista.

kaikkien arvosana syötteiden jälkeen, arvosana menee eteenpäin järjestelmän ulkopuolelle jossa sitten palaveerataan arvosana jne...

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
| [Arvosanan anto] | Antaa oikean arvosanan likiarvona | Arvosanan anto toimii kuten pitääkin |
| [Valittavat vaihtoehdot] | Palvelun käyttäjä voi valita eniten vastaavan vaihtoehdon (0-5) | Vahtoehdoista lasketaan keskiarvo riippuen antaako minkä arvosanan (0-5) |
| [Helppokäyttöisyys] | Palvelua pitää olla helppo käyttää | Palvelu on helppokäyttöinen |






# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Pystyykö vaihtoehtoja clickaamaan | Testattavuus | Testaaja | 
| REQ00x | Aukeaako palvelu aina | Testattavuus | Testaaja | 
| REQ00x | Kaatuuko palvelu jos paljon käyttäjiä | Testattavuus | Testaaja | 
| REQ00x | Laskeeko palvelu keskiarvon annetuista vaihtoehdoista oikein | Testattavuus | Testaaja | 
| REQ00x | Yleiskatsaus | Testattavuus | Testaaja | 




### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | |
