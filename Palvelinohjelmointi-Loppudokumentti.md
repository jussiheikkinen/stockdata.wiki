**Tämä on iim50300 Palvelinohjelmointi kurssin harjoitustyön loppuraportti**<br>
Tekijä Jussi Heikkinen H4214             pvm: 18.4.2015<br>

**Tärkeimmät funktiot ja tiedostot ovat:**<br>
-feed.php jossa on datan parsiminen nordnet sivustolta sekä kotimaisten osakkeiden ostaminen.<br>
-newstock.php jossa on uusien osakkeiden osto sekä myyntifuntiot.<br><br>
-User.php joka on user sivun näkymä ja jossa on käytetty olioita eniten.<br><br>
-Salkku.class.php jossa on salkun tulostus.<br><br>
-functions.php jossa haetaan dataa Yahoo apista mm.salkkuun lisättäviin osakkeisiin sekä tuoton    laskemiseen.<br><br>
-index.php jossa on kurssikäppyrä ja muuta.<br><br>
-historia.php jossa haetaan käppyrään data.<br><br>
 


### Tehtävän Kuvaus
Tehtävän oli suunnitella ja toteuttaa harjoitustyö käyttäen PHP ohjelmointikieltä. Tarkoituksena oli tehdä työ 2-3 hengen ryhmässä, mutta tehtävän sai tehdä myös itse. Minä päätin tehdä työn itse koska aihe jota työni käsittelee on muutenkin itseäni kiinnostava.

Ohjelmani on tehty pääosin PHP:llä, mutta sen ulkoasu on tehty css, sekä html kieltä käyttäen ja osia ohjelmasta on toteutettu javaScript + Ajax + PHP yhdistelemällä. Kaikki pysyvä data varastoidaan Tietokannat kurssilla toteutettuun mySQL tietokataan.<br><br>

Ohjelmani on tehty kuvaamaan viruaalista osakesalkkua, johon voi lisätä ja josta voi poistaa osakkeita. Käyttäjän on tehtävä oma käyttäjä tunnus jotta ohjelmaa voi käyttää, käyttäjällä on mahdollisuus poistaa käyttäjä tilinsä. Ohjelmassa on myös raportti näkymä, sekä näkymä jossa voi seurata graafista kurssikehitystä. Grafiikka jäi kesken koska se oli javaScriptiä ja en saanut lisättyä siihen kaikkia haluamiani toimintoja, enkä jaksanut tuhlata siihen aikaani.<br><br>

Sovelluksessa on muutamia olioita mm. Taulu, Salkku, Käyttäjä, sekä Osake olioita, mutta kaikille ei loppujenlopuksi ollut käyttöä. Käyttäjä olio luodaan aina luodessa käyttäjä tai poistaessa se, Taulu olio luodaan kun "Stocks" näkymässä haetaan tietoa Yahoo apista sekä Salkku oliota käytetään aina kun salkun sisältö tulostetaan. Alkuun olin suunnitellut asiat toimimaan eri tavalla, mutta oli helpompaa tallentaa tietoa suoraan kantaan kuin käyttää olioita.<br><br>

Tärkeimpiä funktioita on lisäys, tulostus ja poisto funktiot, joille yleensä viedään sessiomuuttujaan tallennettu nimimerkki, Salkku oliossa luotu salkun nimi, joka on tässä tapauksessa aina oletussalkku sekä tapahtumaa koskevan osakkeen nimi. Tiedot lisätään tietokantaan käyttäen PDO prepare, execute käskyjä, joilla estetään SQL injektioiden tekeminen. Muita tietovarastoja ovat Yahoo finance api, jonne lähetetään aina alku ja luppu päivämäärä sekä haettava tunnus, tai pelkkä tunnus. API palauttaa CSV tiedoston, josta luetaan tiedot taulukkoon ja haluttu data tulostetaan tai lisätään tietokantaan. Mainittavaa on etttä kotimaiset datat parsitaan nordnet.fi sivuslton lähdekoodista. Lisäksi sovelluksessa on vielä yksi .txt tietovarasto jossa on riveittäin kaikki NASDAQ ja NYSE:n osakkeet jota luetaan ajaxin ja PHP:n avulla ja ohjelma osaa ehdottaa etsittyä osaketta ostokentässä.
Sovelluksen rakenteesta lisää ohjelmistosuunnittelun materiaalissa: [Ohjelmistosuunnittelu](Ohjelmistosuunnittelu) <br><br>

### Ajankäyttö
Aloitin sovelluksen tekemisen jo ennen kuin tiesin sen olevan kurssin harjoitustyö, ja sovelluksen tekemiseen kului paljon aikaa kun yritin opiskella asioita itse, ja lopulta tein monia osia uudelleen kun opin paremman tavan. En pitänyt tunneista kirjanpitoa, mutta kaikkineen koko kevään aikana sovelluksen tekemiseen on kulunut vähintäänkin yli 100+ tuntia.

### Itsearvio
Olen tyytyväinen lopputulokseen ja työpanokseni oli paljon suurempi kuin mitä kurssilla vaadittiin. Lopputuotoksessa parantamisen varaa olisi siinä että ohjelman osat voisivat olla selkeissä paketeissa joista voisi sitten kasata mieleisensä ohjelman. Nyt koodi saattaa näyttää sekavalta ulkopuolisen katsoessa. Antaisin silti itselleni arvosanan 5 koska käytän työssäni lähes kaikkea kurssilla opittua + paljon muualta opittuja asioita.

  