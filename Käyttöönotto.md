# Käyttöönotto

## Valmistelut ennen käyttöönottoa
Hakemistopalvelimella pitää olla kiinteä IP-osoite, eikä sej nimeä voi muuttaa enää hakemistopalvelun 
käyttöönoton jälkeen. Kun käyttöjärjestelmä on asennettu, **Server Manager** -ohjemalla määritellään
plavelimen nimi, IP-asetukset, aikavyöhyke ja tarvittaessa otetaan IE enhacced Configuration -asetus pois
käytöstä pääkäyttäjiltä.

![image](https://github.com/user-attachments/assets/165814ab-eb65-460b-ba7a-6c227bb3bf5a)

_Server manager -ohjelmalla tehdään käyttöönoton valmistelu ja varsinainen active directory

Ensimmäisessä vaiheessa vaihdetaan tietokoneen nimi ja IP-osoite

![firefox_3CHid7h2hq](https://github.com/user-attachments/assets/eb199e51-daa0-4f80-b276-d8bf0df6f636)

![computer settings](https://github.com/user-attachments/assets/aff2ac43-6a49-4fdc-859b-a79d80074699)

_Tietokoneen nimi(1) ja IP-osoite(2) sekä aikavyöhyke(3) on muunnettava Ennen AD-roolin lisäystä.
Tarvittaessa muutetaan sallittujen selainsivustojen asetusta(5) ja etäkäyttöasetuksia(5)_

seuraavassa kuvassa on päivitetyt asetukset, jotka toimivat luokan A253 HyperV-ympäristössä

![image](https://github.com/user-attachments/assets/b05db2a7-f8f0-48c4-833e-2596a80c6d78)

##Hakemistopalvelinroolin lisäys
ActiveDirectory-rooli lisätään koneen nimi ja IP-asetusmuutosten jälkeen. Roolin lisäksi ei valita muita 
rooleja tai ominaisuuksia , joita ohjelma ei valitse automaattisesti. AD-roolin lisäyksen jälkeen voi 
valita asennettavaksi useampia rooleja samalla kertaa.


![ad roolit](https://github.com/user-attachments/assets/31dfe768-0cff-4154-b353-82821f6f8937)

kun rooli on valittu, ohjelma avaa automaattisesti ikkunan, joissa on listattu AD:n hallintaa liittyvät
työkalut,jotka asennetaa samalla. Muita ominaisuuksia ei valita näiden lisäksi

![rolesettings](https://github.com/user-attachments/assets/69c83107-33bf-4e49-b652-4d7114ff7ac4)

_Palvelin voidaan käynnistää automaattisesti uudelleen roolin lisäyksen jälkeen (1). Tehdyt asetukset 
saadaan tallennettua XML-muotoon(2)._

#Hakemistopalvelujen asetukset
Roolin lisäyksen jälkeen käynnistetään uudelleen

![deployment choices](https://github.com/user-attachments/assets/c1f118ca-22bb-4abc-8c74-fce0c202efad)

![rolesettings](https://github.com/user-attachments/assets/84949ad1-4340-49d6-a7e6-f709f600d490)


_Ohjelman voi käynnistää roolien lisäys -dialogista (1) tai jos se on suljettu ilmoituksista (2)._

Konfigurointiohjelma tarjoaa mahdollisuuden kokonaan uuden AD-järjestelmän luomiseen tai uuden
hakemisto palvelimen  lisäämiseen olemassa olevaan järjestelmään


![deployment choices](https://github.com/user-attachments/assets/0f963686-1abf-4090-bb42-015b3bb3a72b)

_Ensin valitaan ollaanko lisäämässä palvelinta olemassa olevaan järjestelmään vai luodaanko uusi
järjestelmä  (forest)(1) . Jos täydennetään olemassa olevaa järjestelmää annetaan toimialueen tai metsän 
nimi sekä käyttäjätunnus, joilla on oikeudet lisäämiseen (3)._

Kun luodaan kokonaisuudessaan uusi järjestelmä  luodaan hakemisto puiden **metsä (forest)).** Hakemistopuut
kkostuvat **toimialueista(domain)**. Suurella yrityksellä saattaa olla useita toimialueita. Esim. 
firma.com on metsä, jossa on toimialueena emea.firma.com, apac.firma.com ja natam.firma.com. Tarvittaessa
toimialue voidaan myös muodostaa pienemmistä osista, esim. finland.emea.firma.com. pienemmissä ja keskisuurissa yrityksissä toimialue ja metsä ovat samoja

![forest settings](https://github.com/user-attachments/assets/e3006177-87d2-4c96-9d88-dac93c65164a)


_Kuvassa luodaan uusi metsä ja samalla toimialue `firma.intra´. toimialuepääte
`intra´ on tarkoitettu ainoastaan organisaation sisäiseen liikenteeseen._

kun luodaan ensimmäinen hakemisto palvelin, samalla asennetaan DNS-palvelin ja koneesta tulee metsää 
hallitseva hakemisto palvelin **Global Catalog Server(GS)**

![forest settings](https://github.com/user-attachments/assets/e3006177-87d2-4c96-9d88-dac93c65164a)

_Asetuksissa määritellään kuinak vanhoja Windows Server -versiota voi käyttää metsässä tai toimialueessa
(1), asennetaanko  DNS-palvelin ja mikä on hakemisto palvelimen tietojen palautussalasana(3)- Termi RODC
viittaa palvelimeen, jossa on tarvittavat tiedot, mutta jonka tieotoja ei voi suoraan päivittää ,vaan se saa tietonsa  toiselta palvelimelta._

Koska toimialueen ja metsän verkkotyypin on `intra´, sitä ei löydy internetin DNS-hierarkiasta. Tästä 
syystä saadaan varoitus siitä ettei ns. DNS-delegointi voida tehdä. Jos tyyppi olisi esim, `com`
delegoinnissa kerrottaisiin com-päätteistä vastaavalle internetin DNS-palvelimelle, mistäö IP-osoiteista
tämän organisaation DNS-palvelimet löytyvät. Verkkotyypi ìntra` ja `local`on erityisesti tarkoitettu verkoille 
, joiden koneiden ei haluta missään tilanteessa näkyvän internetissä.

Tehdyt asetukset kannattaa tallentaa, jolloin uudelleenasennus voidaan suorittaa Powershel-skriptin avulla:

skripti tallnetuu väliaikaistiedostona, jonka nimi pitää muuttaa ja 

