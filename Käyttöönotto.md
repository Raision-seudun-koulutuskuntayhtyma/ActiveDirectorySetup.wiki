# Käyttöönotto

## Valmistelut ennen käyttöönottoa
Hakemistopalvelimella pitää olla kiinteä IP-osoite, eikä sen nimeä voi muuttaa enää hakemistopalvelun käyttöönoton jälkeen. Kun käyttöjärjestelmä on asennettu, **Server Manager**-ohjelmalla määritellään palvelimen nimi, IP-asetukset, aikavyöhyke ja tarvittaessa otetaan IE Enhacced Configuration -asetus pois käytöstä pääkäyttäjiltä.

![Server Manager sovelluksen ikkuna](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/ServerManager.png)

_Server Manager -ohjelmalla tehdää käyttöönoton valmistelu ja varsinainen ActiveDirectory-roolin lisäys._

Ensimmäisessä vaiheessa vaihdetaan tietokoneen nimi ja IP-osoite:

![Tietokoneen asetukset Server Manager -ohjelmassa](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/Computerettings.png)

_Tietokoneen nimi (1) ja IP-osoite (2) sekä aikavyöhyke (3) on muutettava ennen AD-roolin lisäystä. Tarvittaessa muutetaan sallittujen selainsivujen asetusta (4) ja etäkäyttöasetuksia (5)._

Seuraavassa kuvassa on päivitetyt asetukset, jotka toimivat luokan A253 HyperV-ympäristössä:

![HyperV-ympärisitön vaatimat asetusmuutokset](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/CorrectedSettings.png)

## Hakemistopalvelinroolin lisäys
ActiveDirectory-rooli lisätään koneen nimi- ja IP-asetusmuutosten jälkeen. Roolin lisäksi ei valita muita rooleja tai ominaisuuksia, joita ohjelma ei valitse automaattisesti. AD-roolin lisäyksen jälkeen voi valita asennettavaksi useampia rooleja samalla kertaa.

![AD-roolin valinta](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/ADRole.png)

Kun rooli on valittu, ohjelma avaa automaattisesti ikkunan, jossa on listattu AD:n hallintaa liittyvät työkalut, jotka asennetaan samalla. Muita ominaisuuksia ei valita näiden lisäksi.

Kun rooli ja siihen liittyvät ominaisuudet on valittu, on mahdollista tallentaa tehdyt valinnat tulevaisuuden automaattiasennuksia varten:

![Asetusten tallentaminen ja automaattinen uudelleen käynnistys](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/RoleSettings.png)

_Palvelin voidaan käynnistää automaattisesti uudelleen roolin lisäyksen jälkeen (1). Tehdyt asetukset saadaan tallennettua XML-muodossa (2)._

# Hakemistopalvelun asetukset
Roolin lisäyksen jälkeen käynnistetään palvelun konfigurointi-ohjelma. 

![Hakemistopalvelun konfigurointivaihtoehdot](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/StartConfiguration.png)

_Ohjelman voi käynnistää roolien lisäys -dialogista (1) tai jos se on jo suljettu ilmoituksista (2)._

Konfigurointiohjelma tarjoaa mahdollisuuden kokonaan uuden AD-järjestelmän luomiseen tai uuden hakemistopalvelimen lisäämiseen olemassa olevaan järjestelmään.

![Käyttööottovaihtoehdot](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/DeploymentChoiset.png)

_Ensin valitaan ollaanko lisäämässä palvelinta olemassa olevaan järjestelmään vai luodaanko uusi järjestelmä (forest) (1). Jos täydennetään olemassa olevaa järjestelmää annetaan toimialueen tai metsän nimi (2) sekä käyttäjätunnus, jolla on oikeudet lisäämiseen (3)._ 

Kun luodaan kokonaisuudessaan uusi järjestelmä luodaan hakemistopuiden **metsä (forest)**. Hakemistopuut koostuvat **toimialueista (domain)**. Suurella yrityksellä saattaa olla useita toimialueita. Esim. firma.com on metsä, jossa on toimialueena emea.firma.com, apac.firma.com ja natam.firma.com. Tarvittaessa toimialue voidaan myös muodostaa pienemmistä osista, esim. finland.emea.firma.com. Pienissä ja keskisuurissa yrityksissä toimialue ja metsä ovat samoja.

![Uuden metsän luominen](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/NewForest.png)

_Kuvassa luodaan uusi metsä ja samalla toimialue `firma.intra`. Toimialuepääte `intra` on tarkoitettu ainoastaa organisaation sisäiseen liikenteeseen._

Kun luodaan ensimmäinen hakemistopalvelin, samalla asennetaan DNS-palvelin ja koneesta tulee metsää hallitseva hakemistopalvelin **Global Catalog Server (GC)**.

![Metsän hallintapalvelimen asetukset](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/ForestSettings.png)

_Asetuksissa määritellään kuinka vanhoja Windows Server -versioita voi käyttää metsässä tai toimialueessa (1), asennetaanko DNS-palvelin (2) ja mikä on hakemistopalvelimen tietojen palautussalasana (3). Termi RODC viittaa palvelimeen, jossa on tarvittavat tiedot, mutta jonka tietoja ei voi suoraan päivittää, vaan se saa tietonsa toiselta palvelimelta._

Koska toimialueen ja metsän verkkotyyppi on `intra`, sitä ei löydy internetin DNS-hierarkiasta. Tästä syystä saadaan varoitus siitä ettei ns. DNS-delegointia voida tehdä. Jos tyyppi olisi esim. `com` delegoinnissa kerrottaisiin com-päätteistä vastaavalle internetin DNS-palvelimelle, mistä IP-osoitteista tämän organisaation DNS-palvelimet löytyvät. Verkkotyypit `intra` ja `local` on erityisesti tarkoitettu verkoille, joiden koneiden ei haluta missään tilanteessa näkyvän internetissä.

![DNS-delegointia koskeva varoitus](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/DelegationWarning.png)

Tehdyt asetukset kannattaa tallentaa, jolloin uudelleenasennus voidaan suorittaa PowerShell-skriptin avulla:

![Asetusten tallentaminen skriptinä](https://github.com/Raision-seudun-koulutuskuntayhtyma/ActiveDirectorySetup/blob/main/docs/pictures/DeploymentScript.png)

Skripti tallentuu väliaikaistiedostona, jonka nimi pitää muuttaa ja tallentaa se järkevään paikkaan.

