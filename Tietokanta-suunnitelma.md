###Käsiteanalyysi
****Käyttäjä<br>
-KäyttäjäNimi      VARCHAR(64) not null<br>
-KäyttäjäSukunimi  VARCHAR(64) not null<br>
-KäyttäjäTunnus    VARCHAR(64) PK,unique<br>
-KäyttäjäSalasana  VARCHAR(256) not null(hash)<br>
<br>
****Salkku<br>
-SalkkuID         PK, AI<br>
-SalkkuNimi       VARCHAR(64)<br>
-SalkkuArvopaperi VARCHAR(64)<br>
-SalkkuArvopaperilkm INT<br>
-SalkkuTuotto     DOUBLE<br>
-SalkkuArvo       DOUBLE<br>
<br>
****Osake
-Osake
-Osake
-Osake


###Normalisointi