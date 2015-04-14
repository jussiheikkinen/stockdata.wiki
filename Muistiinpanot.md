### Dokumentointi
 Minimidokumentaation muodostavat:<br>
• projektisuunnitelma<br>
• määrittely(dokumentti, -raportti)<br>
• suunnitteluokumentit (tekninen määrittely)<br>
• Testaussuunnitelma<br>
• Lähdekoodin dokumentointi kuuluu luonnollisena osana (siitäkin tärkeimmät osat ja<br>
kokokonaisuudet)<br>
• oliokeskeisyys tänä päivänä yksi tietotekniikan<br>
tärkeimmästä trendeistä<br>


### Olio
 Olio-paradigmaan kuuluu:<br>
• Modulaarisuus, modularity. Ohjelma voidaan rakentaa itsenäisistä<br>
moduuleista, jotka voivat sisältää useita luokkia.<br>
• kapselointi, encapsulation. Olioiden ulkoisen liittymän ja sisäisen rakenteen erottaminen toisistaan<br>
• monimuotoisuus, polymorfism. Monimerkityksellisyys<br>
• periytyminen, inheritance. Luokka saa luokan yliluokkiin liitetyt piirteet ilman erillistä määrittelyä. <br>


### Kaaviot
• Käyttötapauskaaviot: järjestelmän toiminnallisuus - käyttäjäroolin ja järjestelmän vuorovaikutus<br>
• Luokkakaaviot: järjestelmän staattinen rakenne<br>
• Oliokaaviot: järjestelmän staattinen rakenne ajon aikana<br>
• Sekvenssikaaviot: järjestelmän toiminnallisuuden kuvaaminen ajan suhteen olioiden yhteistyöllä<br>
• Yhteistyökaaviot: järjestelmän olioiden välinen vuorovaikutus<br>
• Tilakarttakaaviot: yhden olion käyttäytyminen oman elinkaarensa aikana<br>
• Toimintokaaviot: toiminnallisuuden kuvaamisen apuna eri tasoilla<br>
• Komponenttikaaviot: toiminnallisten osakokonaisuuksien sijoittuminen eri komponentteihin -- alijärjestelmiin, moduuleihin, arkkitehtuurin eri tasoille ja uudelleenkäytettäviin komponentteihin - ja komponenttien väliset yhteydet<br>
• Sijoittelukaaviot: komponenttien ja muiden järjestelmän osien (esim. tietokannat ja middlewarepalvelimet) <br>sijoittuminen eri laitteistoille<br>

### Käsitemalli
 Luokkien tunnistaminen<br>
• Tunnista ja kuvaa lyhyesti järjestelmän kannalta<br>
olennaiset luokat (class) ja niiden vastuut<br>
(responsibilities)<br>
• Tunnista luokkien olennaiset attribuutit (attributes) ja<br>
luokkien väliset asiayhteydet (associations)<br>





päivitys ei toimi
UPDATE Tapahtuma SET TapahtumaLkm = 100 WHERE TapahtumaOsake = 1 AND TapahtumaSalkku = (SELECT Tapahtuma.TapahtumaOsake FROM Tapahtuma INNER JOIN Salkku ON Salkku.SalkkuId = TapahtumaSalkku
INNER JOIN Kayttaja On KayttajaId = SalkkuKayttaja WHERE KayttajaNimi = 'asd')