###Käsiteanalyysi
*Käyttäjä<br>
-KäyttäjäId        PK, AI<br>
-KäyttäjäNimi      VARCHAR(64) not null<br>
-KäyttäjäSukunimi  VARCHAR(64) not null<br>
-KäyttäjäTunnus    VARCHAR(64) UN<br>
-KäyttäjäSalasana  VARCHAR(256) not null(hash)<br>
<br>
*Salkku<br>
-SalkkuId         PK, AI<br>
-SalkkuNimi       VARCHAR(64)<br>
-SalkkuArvopaperi INT<br>
-SalkkuArvopaperilkm INT<br>
-SalkkuTuotto     DOUBLE<br>
-SalkkuArvo       DOUBLE<br>
<br>
*Osake<br>
-OsakeId PK, Ai<br>
-OsakeNimi VARCHAR(64)<br>
-OsakeLkm INT<br>
-OsakeHinta DOUBLE<br>
<br>
*Tapahtuma<br>
-TapahtumaID PK, AI<br>
-TapahtumaAika DATE, current_date<br>
-TapahtumaOsake INT(hinta/osake)<br>
-TapahtumaLkm INT<br>
<br>
*Välittäjä<br>
-VälittäjäID PK, AI<br>
-VälittäjäOma VARCHAR(64)<br>
-VälittäjäVieras VARCHAR(64)<br>
[Entity Relationship- Diagram](https://drive.google.com/file/d/0B533S09RKmW0SEp5eG1KWmoxYms/view?usp=sharing)
###Normalisointi