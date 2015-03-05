###Käsiteanalyysi
*Käyttäjä<br>
-KäyttäjäNimi      VARCHAR(64) not null<br>
-KäyttäjäSukunimi  VARCHAR(64) not null<br>
-KäyttäjäTunnus    VARCHAR(64) PK, UN<br>
-KäyttäjäSalasana  VARCHAR(256) not null(hash)<br>
<br>
*Salkku<br>
-SalkkuID         PK, AI<br>
-SalkkuNimi       VARCHAR(64)<br>
-SalkkuArvopaperi VARCHAR(64)<br>
-SalkkuArvopaperilkm INT<br>
-SalkkuTuotto     DOUBLE<br>
-SalkkuArvo       DOUBLE<br>
<br>
*Osake<br>
-OsakeNimi PK, UN<br>
<br>
*Tapahtuma<br>
-TapahtumaID PK, AI<br>
-TapahtumaAika DATE<br>
-TapahtumaNimi INT(Osake OsakeNimi)<br>
-TapahtumaHinta DOUBLE(hinta/osake)<br>
-TapahtumaLkm INT<br>
<br>
*Välittäjä
-VälittäjäID PK, AI
-VälittäjäOma VARCHAR(64)
-VälittäjäVieras VARCHAR(64)

###Normalisointi