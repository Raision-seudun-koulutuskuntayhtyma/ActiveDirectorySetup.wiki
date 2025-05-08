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
