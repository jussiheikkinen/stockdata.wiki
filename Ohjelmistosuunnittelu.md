## Projektisuunnitelma
1. ### Yleiskuvaus ongelmasta
Tarvitaan tuote jolla voi pitää kirjaa omista arvo omistuksista. Tuote ei ole riippuvainen pankkien toiminnasta, eikä sen käyttö vaadi tietämystä, tai osaamista markkinoilla liikkuvista arvopapereista. Tätä työkalua voi hyödyntää leikkimielisesti ja tutustua sijoittamiseen ilman oikeaa riskiä, tai toisaalta tätä voi käyttää jo kokenut sijoittaja joka haluaa seurata salkun kehitystä tarvitsematta kirjautua pankin arvo-osuustilille.
<br>

2. ### Hahmotelma (mock)
Hahmotelma ohjelmasta. Tavoitteena oli että käyttäjä pystyy lisäilemään mieleisiään arvopapereita salkkuuun ja myydä/ poistaa niitä myöhemmin, sekä tarkastella arvopapereiden arvokehitystä.<br>
![](http://88.114.143.213/stockdata/Kuvat/mock.png)
![](http://88.114.143.213/stockdata/Kuvat/mock1.png)
<br>

3. ### Käyttötapaus kaavio (Use Cases)
![usecase](http://88.114.143.213/stockdata/Kuvat/usecase.png)
**Muutamia käyttötapauksia:**<br>
-Uusi käyttäjä voi tehdä käyttäjän.<br>
-Käyttäjä voi kirjautua sisään.<br>
-Käyttäjä voi ostaa ulkomaisia osakkeita.<br>
-Käyttäjä voi myydä ulkomaisia osakkeita.<br>
-Anonyymi voi seura osakkeiden kurssikehitystä.<br>
-Käyttäjä voi seurata osakkeiden kurssikehitystä.<br>
-Käyttäjä voi tulostaa salkkuraportin.<br>
-Käyttäjä voi ostaa kotimaisia osakkeita.<br>
-Käyttäjä voi ostaa myydä osakkeita.<br>
<br><br>
**Käyttötapauskuvaus:**<br>
Käyttäjä roolit: uusi käyttäjä, käyttäjä.<br>
-Uusi käyttäjä tekee käyttäjän.<br>
-Ohjelma tulostaa käyttäjätietokaavakkeen.<br>
-Uusi käyttäjä syöttää: etunimen, sukunimen, nimimerkin sekä salasanan.<br>
-Käyttäjä kirjautuu sisään.<br>
-Käyttäjä lisää osakkeen salkkuun.<br>
-Ohjelma lisää osakkeen näkymään.<br>
-Käyttäjä myy osakkeen.<br>
-Ohjelma poistaa osakkeen näkymästä.<br>
-Käyttäjä kirjautuu ulos.<br>
**Vaihtoehtoiset tapahtumat:**<br>
-Käyttäjä tarkastelee osakkeen kurssikehitystä, ohjelma tulostaa kehityksen.<br>
-Käyttäjä poistaa käyttäjän, ohjelma poistaa käyttäjän ja kirjautuu ulos.<br>
-Käyttäjä haluaa nähdä salkkuraportin ja klikkaa view painiketta, ohjelma tulostaa raportointinäkymän.<br>
 
4. ### Käsitemallit UML
![](http://88.114.143.213/stockdata/Kuvat/käsitemalli.png)

5. ### Luokkamallit UML
![](http://88.114.143.213/stockdata/Kuvat/luokkamalli.png)

6. ### Sekvenssikaavio olioiden vuorovaikutuksesta
![](http://88.114.143.213/stockdata/Kuvat/sekvenssiolio.png)
Teorissa oliot vouorovaikuttavat vastaavasti, mutta ohjelmassani osakkeet lisätään kantaan tarkistuksien, jälkeen ja olioita ei luoda, kuin poistaessa tai luodessa käyttäjiä sekä, "Stocks" sivun kurssinseuranta taulua luodessa, sekä aina kun "User" sivu avataan luodaan Salkku olio ja tehdään sen vaatimat temput ja tulostukset.<br><br>
Tietokannasta
![](http://88.114.143.213/stockdata/Kuvat/sekvenssikanta.png)
7. ### Työnjako, vastuut, tuntimäärät

Toteutan harjoitustyön itse eli koodaan sovelluksen, suunnittelen ja toteutan tietokannan, sekä suunnittelen ja teen suunnitelmat.<br>
**Suunnittelu**<br>
Arvioitu ajankäyttö ~ 20 tuntia<br>
Toteutunut ~15<br>
<br>
**Tietokanta**<br>
~Omatoiminen opiskelu SQL Toolkit (Tommi Lahtonen. 2002) ~2h<br>
~Testikannan sunnittelu luominen ja testaus sekä php implementaatio ~8h<br>
~Lopullinen kanta ja näkymät yms 15h<br>
Arvioitu ajankäyttö ~25h<br>
Toteunut ~25h<br>
<br>
**Ohjelmointi**<br>
~Arvioutu ajankäyttö 50h<br>
~Toteutunut <100h 

<br>
8. ### E&R -kaavio tietokannasta

![](http://88.114.143.213/stockdata/Kuvat/tietokanta.png)
9. ### Kokonaisarkkitehtuurin kuvaus vapaamuotoisesti  (ckage diagram tai deployment diagram

 UML:ssä)esim. tasomalli, pa

