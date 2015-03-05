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
*Välittäjä<br>
-VälittäjäID PK, AI<br>
-VälittäjäOma VARCHAR(64)<br>
-VälittäjäVieras VARCHAR(64)<br>
[Entity Relationship- Diagram](https://drive.google.com/file/d/0B533S09RKmW0SEp5eG1KWmoxYms/view?usp=sharing)
###Normalisointi