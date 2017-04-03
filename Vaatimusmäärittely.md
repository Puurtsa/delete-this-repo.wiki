TTOS0100 Kurssin harjoitustyö

# Vaatimusmäärittely

## Sisällysluettelo

* [Johdanto](#johdanto)
* [Palvelukuvaus](#palvelukuvaus)
* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-ja-profiilikuvaukset)
* [Asiakaspolku](#asiakaspolku)
* [Touchpoint-kuva](#touchpoint-kuva)
* [Yleiset käyttötapaukset](#yleiset-k%C3%A4ytt%C3%B6tapaukset)
* [Yleiset toiminnalliset vaatimukset](#palvelun-yleiset-toiminnaliset-vaatimukset)
* [Yleiset ei-toiminnalliset vaatimukset](#palvelun-yleiset-ei-toiminnalliset-vaatimukset)
* [Ominaisuudet ja Testitapaukset](#yleiset-ominaisuudet-ja-testitapaukset)
* [MockUp-prototyyppi](#mockup-prototyyppi)

## Johdanto
Asiakas (Karo) on tilannut opinnäytetyöpalvelu -järjestelmän, jonka avulla voisi helposti, nopeasti ja sähköisesti toteuttaa JAMKin opinnäytetöiden arviointia ja valmistelua.

## Palvelukuvaus
Tehtäväksi on langennut suunnitella palvelu, jonka tarkoitus olisi sähköistää eli nykyaikaistaa opinnäytetöiden arviointiprosessi ja sen keskeiset vaiheet. 

## Asiakastarina

Opiskelija saa valtavan hien, veren, kyyneleiden ja tuskan jälkeen opinnäytetyönsä siihen pisteeseen, että se on hänen mielestään valmis arvioitavaksi. Opiskelija lähettää työnsä opinnäytetyön ohjaajalle, joka taas puolestaan lähettää työstä kopiot niin ohjaajille kuin myös vertaisille arvioitavaksi. Opiskelija tekee työstään myös itsearvioinnin. Aika kuluu, kunnes eräänä päivänä opiskelija saa tietää työnsä lopullisen arvosanan.

## Sidosryhmät ja profiilikuvaukset

### Asiakasprofiilit

|Profiili|Toimenkuva|Nimi|Rooli|
| ---- | ---- | ---- | ---- |
| [Profiili 1](https://github.com/Puurtsa/delete-this-repo/wiki/Profiili1) | Opiskelija       | Pate     |     ONT:n tekijä |
| [Profiili 2](https://github.com/Puurtsa/delete-this-repo/wiki/Profiili2) | Opiskelija       | Jussi    | Vertaisarvijoija |
| [Profiili 3](https://github.com/Puurtsa/delete-this-repo/wiki/Profiili3) | Opettaja         | Jorma    |          Ohjaaja |
| [Profiili 4](https://github.com/Puurtsa/delete-this-repo/wiki/Profiili4) | Opettaja         | Pentti   |          Ohjaaja | 
| [Profiili 5](https://github.com/Puurtsa/delete-this-repo/wiki/Profiili5) | Koulutusvastaava | Karoliina|               KV |
| [Profiili 6](https://github.com/Puurtsa/delete-this-repo/wiki/Profiili6) | Asiakas          | Uolevi   |          Tilaaja |

### Sidosryhmäkartta

![http://image.prntscr.com/image/f36ae2856ebe44bd95d7432ce51b2e20.png](http://image.prntscr.com/image/f36ae2856ebe44bd95d7432ce51b2e20.png)

## Asiakaspolku

### Palvelupolku asiakkaan näkökulmasta

![http://image.prntscr.com/image/04936eb6c96d407e8ee2531cab795846.png](http://image.prntscr.com/image/04936eb6c96d407e8ee2531cab795846.png)

![]()

## Touchpoint-kuva

![http://i.imgur.com/wPwtz3s.png](http://i.imgur.com/wPwtz3s.png)

## Yleiset käyttötapaukset
### [Salasanan vaihto & Työn arviointi](https://github.com/Puurtsa/delete-this-repo/wiki/User-Cases)

## User case 1. Uuden salasanan luominen vanhan unohtuessa

![http://i.imgur.com/EK8xSOK.png](http://i.imgur.com/EK8xSOK.png)

## User case 2. Opinnäytetyön arviointi

![http://i.imgur.com/M8sH9xi.png](http://i.imgur.com/M8sH9xi.png)

## Palvelun yleiset toiminnaliset vaatimukset

|Id|Vaatimuksen kuvaus|
| --- | --- |
|Vaa001| Palveluun voi kirjautua vain JAMKIlta saaduilla tunnuksilla                                                  |
|Vaa002| Arviointia täytyy pystyä kommentoimaan.                                                                      |
|Vaa003| Työn arvioinnin voi jättää kesken tallentamalla sen, ja jatkamalla myöhemmin siitä mihin jäi.                |
|Vaa004| palvelun yläreunassa on help painikkeet, kielipainikkeet (english, sweden?) ja asetukset.                    |
|Vaa005| Palvelun täytyy voida tukea yleisiä tiedostomuotoja.                                                         |
|Vaa006| Palvelussa mobiilituki (android, IOS).                                                                       |
|Vaa007| Unohtunut salasana pystytään vaihtamaan, samoin nimi/muut tiedot.                                            |
|Vaa008| Palveluun pääsee muutakin kautta kun kirjoittamalla nimi googleen (elmosta, intrasta, Optimasta, Asiosta jne.|
|Vaa009| palvelu 24/7 (lukuunottamatta huoltokatkoja).                                                                |
|Vaa010| Opiskelijat eivät näe muiden opiskelijoiden töitä ilman lupaa (ei koske vertaisarvjioijia).                  |




## Palvelun yleiset ei-toiminnalliset vaatimukset
|Id|Vaatimuksen kuvaus|Kategoria|
| --- | --- | --- |
| ETT001 |  Salattu yhteys                                                                   |Tietoturva|
| ETT002 |  Autentikoidut käyttäjät, eli identiteetin varmistus                              |Tietoturva|
| ETT003 |  Käyttäjätunnukset tilaajille vain Jamkin henkilöstön kautta                      |Tietoturva|
| ETS001 |  Pystytään seuraamaan kuinka paljon resursseja järjestelmä vie                    |Suorituskyky|
| ETS002 |  Toimii hitaammillakin laitteilla (kevyt käyttöiittymä)                           |Suorituskyky|
| ETM001 |  Soveltuu tableteille ja puhelimille                                              |Suorituskyky|
| ETM002 |  Tietokannan tulisi päivittyä mahd. nopeasti, reaaliajassa                        |Käytettävyys|
| ETM003 |  Pilvitietokannan tulisi olla helppokäyttöinen ja helposti saatavissa suuremmaksi |Yleinen|
| ETM004 |  Rakenne olisi ns. mahdollissimman dynaaminen                                     |Yleinen|
| ETM005 |  Afkissa tarpeeksi kauan -> istunnon aikakatkaisu                                 |Yleinen|
| ETM006 |  Paljon varmuuskopioita ja backuppeja                                             |Luotettavuus|

* ETT = ei-toiminnallinen tietoturvavaatimus
* ETS = ei-toiminnallinen suorituskykyvaatimus
* ETM = ei-toiminnallinen muu vaatimus

## Yleiset ominaisuudet ja testitapaukset

### [Ominaisuudet](https://github.com/Puurtsa/delete-this-repo/wiki/Ominaisuudet)

# Ominaisuus 1: Salasanan palautus

## Kuvaus

Unohditko salasanasi? Ei hätää! onneksi tämäkin palvelu on sen verran fiksusti koodattu että yhtenä ominaisuutena on salasanan palautus mikäli olet hajamielinen etkä muista salasanaasi.


*[User case -käyttäjätapaus ominaisuudesta](https://github.com/Puurtsa/delete-this-repo/wiki/User-Cases#user-case-1-uuden-salasanan-luominen-vanhan-unohtuessa)

* Kuvassa tilanne kun asiakas on turhautunut eikä muista salasanaansa ja harkitsee vaihtamista.
![http://i.imgur.com/cLRVcam.png](http://i.imgur.com/cLRVcam.png)

# Ominaisuus 2: Kielen vaihto

Tällä ominaisuudella pystyy vaihtamaan kieltä. toistaiseksi epäselvää monta kieltä todellisuudessa tarvitsee, mutta tässä ainakin on kolme hyvää esimerkkiä.

![http://image.prntscr.com/image/fcca119d8504437c95361d7ded0b6a08.png](http://image.prntscr.com/image/fcca119d8504437c95361d7ded0b6a08.png)


# Ominaisuus 3: Opinnäytetyön arvionti

Tällä ominaisuudella pystyt arvioimaan opinnäytetyötä vaivattomasti, nykyaikaisesti sekä sähköisesti, missä oikeastaan koko palvelussa idea onkin.


![http://image.prntscr.com/image/0a780ae38bb14678be2ac53616bdd118.png](http://image.prntscr.com/image/0a780ae38bb14678be2ac53616bdd118.png)

### [Testitapaukset](https://github.com/Puurtsa/delete-this-repo/wiki/Testitapaukset)

* [Testitapaus 1](https://github.com/Puurtsa/delete-this-repo/wiki/Testitapaukset#testitapaus1-kirjautuminen)
* [Testitapaus 2](https://github.com/Puurtsa/delete-this-repo/wiki/Testitapaukset#testitapaus2-salasanan-vaihtaminen)
* [Testitapaus 3](https://github.com/Puurtsa/delete-this-repo/wiki/Testitapaukset#testitapaus3-viestin-l%C3%A4hett%C3%A4minen)
* [Testitapaus 4](https://github.com/Puurtsa/delete-this-repo/wiki/Testitapaukset#testitapaus4-itsearviointi)
* [Testitapaus 5](https://github.com/Puurtsa/delete-this-repo/wiki/Testitapaukset#testitapaus5-kieltenvaihto-testi)

## MockUp-prototyyppi


[MockUp](https://www.fluidui.com/editor/live/)

![http://image.prntscr.com/image/f5e78bef557f47daa68f349f01aa1733.png](http://image.prntscr.com/image/f5e78bef557f47daa68f349f01aa1733.png)

##


#### Tiedot

* Puurtsa
* Versionumero 6.2