###”Kaupankäynti”-tietokanta<br>
Työryhmä: Jussi Heikkinen<br>
5.3.2015<br>

### 1. Johdanto
Tietokanta tehdään tietokannat: IIZO3050 opintojakson harjoitustyötä, sekä palvelinohjelmointi: IIM50300 harjoitustyötä varten. Tietokantaan on tarkoitus varastoida tietoa käyttäjistä, salkuista, osakkeista, sekä kaupankäynnistä. Tietoa pitää voida myös hallita. Tietokannasta voidaan tulostaa raportteja käyttäjistä, salkuista, sekä tapahtumista. 
<br>
### 2. Yleiskuvaus
Tietokanta sekä sovellus sijoitetaan omalle kotipalvelimelleni(koulun palvelin on hidas). Tavoitteena on että salkku-raportit voidaan tulostaa tietokannasta ulkopuolista käyttöliittymää käyttäen, ja loput tiedot mySQL tietokanta työkalulla. Tietokanta toteutetaan mySQL kieltä käyttäen. Työkaluna käytän mySQL workbench sekä MySQL Command-Line Tool työkaluja. Taulujen käyttöoikeudet määritellään tietokantatyökalulla. 
<br>
### 3. Toiminnot
Pakollisia toimintoja ovat:

* Käyttäjien(nimi, sukunimi, käyttäjätunnus, salasana) ylläpito. 

* Salkkujen, tapahtumien lisäys ja ylläpito.

* Raportti(käyttäjästä) käyttäjän salkun sisällöstä, tapahtumista, kehityksestä voidaan tulostaa

### 4. Muut ominaisuudet
* Suorituskyky: Tietokannan pitää olla kylliksi tehokas, jotta sitä voisi ajatella käyttävänsä usein, eli hakujen täytyy kestää alle 1 sekuntia.

* Tietoturvasta on huolehdittu tekemällä käyttäjien salasanoista tiivisteet, sekä estämällä SQL-injektiot.

* Tietokannan käytettävyys ja ylläpidettävyys täytyy toimia loogisesti ja johdonmukaisesti.

* Tietokannasta voidaan ottaa varmuuskopio ja siirtää se toiseen tietokantaan.