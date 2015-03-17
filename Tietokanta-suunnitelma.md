###Käsiteanalyysi
*Käyttäjä<br>
-KäyttäjäId        INT, PK, AI<br>
-KäyttäjäNimi      VARCHAR(64) not null<br>
-KäyttäjäSukunimi  VARCHAR(64) not null<br>
-KäyttäjäTunnus    VARCHAR(64) UN<br>
-KäyttäjäSalasana  VARCHAR(256) not null(hash)<br>
<br>
*Salkku<br>
-SalkkuId         INT, PK, AI<br>
-SalkkuNimi       VARCHAR(45)<br>
-SalkkuKayttaja   INT, FK<br>
<br>
*Osake<br>
-OsakeId INT, PK, Ai<br>
-OsakeNimi VARCHAR(45)<br>
-OsakeTiedot INT, FK<br>
<br>
*Tapahtuma<br>
-TapahtumaId INT, PK, AI<br>
-TapahtumaAika TIMESTAMP, current_timestamp<br>
-TapahtumaHinta DOUBLE<br>
-TapahtumaOsake INT, FK<br>
-TapahtumaLkm INT, FK<br>
<br>
*Tiedot<br>
-TiedotId INT,PK,AI<br>
-TiedotValuutta VARCHAR(5)<br>
-TiedotMarkkina VARCHAR(45)<br>

[Entity Relationship- Diagram](https://drive.google.com/file/d/0B533S09RKmW0SEp5eG1KWmoxYms/view?usp=sharing)
###Normalisointi