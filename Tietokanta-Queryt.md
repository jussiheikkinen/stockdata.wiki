### Tietokannan luominen
SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='TRADITIONAL,ALLOW_INVALID_DATES';

-- -----------------------------------------------------
-- Schema H4214_1
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `H4214_1` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci ;
USE `H4214_1` ;

-- -----------------------------------------------------
-- Table `H4214_1`.`Kayttaja`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `H4214_1`.`Kayttaja` (
  `KayttajaId` INT NOT NULL AUTO_INCREMENT,
  `KayttajaTunnus` VARCHAR(64) NOT NULL,
  `KayttajaNimi` VARCHAR(45) NULL,
  `KayttajaSukunimi` VARCHAR(45) NULL,
  `KayttajaSalasana` VARCHAR(256) NOT NULL,
  PRIMARY KEY (`KayttajaId`),
  UNIQUE INDEX `KayttajaNimi_UNIQUE` (`KayttajaTunnus` ASC))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `H4214_1`.`Salkku`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `H4214_1`.`Salkku` (
  `SalkkuId` INT NOT NULL AUTO_INCREMENT,
  `SalkkuNimi` VARCHAR(45) NULL,
  `SalkkuKayttaja` INT NOT NULL,
  PRIMARY KEY (`SalkkuId`),
  INDEX `fk_Salkku_Kayttaja_idx` (`SalkkuKayttaja` ASC),
  CONSTRAINT `fk_Salkku_Kayttaja`
    FOREIGN KEY (`SalkkuKayttaja`)
    REFERENCES `H4214_1`.`Kayttaja` (`KayttajaId`)
    ON DELETE CASCADE
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `H4214_1`.`Tiedot`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `H4214_1`.`Tiedot` (
  `TiedotId` INT NOT NULL AUTO_INCREMENT,
  `TiedotValuutta` VARCHAR(5) NULL DEFAULT 'USD',
  `TiedotMarkkina` VARCHAR(45) NULL DEFAULT 'NASDAQ',
  PRIMARY KEY (`TiedotId`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `H4214_1`.`Osake`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `H4214_1`.`Osake` (
  `OsakeId` INT NOT NULL AUTO_INCREMENT,
  `OsakeNimi` VARCHAR(45) NULL,
  `OsakeTiedot` INT NOT NULL,
  PRIMARY KEY (`OsakeId`),
  INDEX `fk_Osake_Tiedot1_idx` (`OsakeTiedot` ASC),
  CONSTRAINT `fk_Osake_Tiedot1`
    FOREIGN KEY (`OsakeTiedot`)
    REFERENCES `H4214_1`.`Tiedot` (`TiedotId`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `H4214_1`.`Tapahtuma`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `H4214_1`.`Tapahtuma` (
  `TapahtumaId` INT NOT NULL AUTO_INCREMENT,
  `TapahtumaAika` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `TapahtumaLkm` INT NULL,
  `TapahtumaHinta` DOUBLE NULL,
  `TapahtumaSalkku` INT NOT NULL,
  `TapahtumaOsake` INT NOT NULL,
  PRIMARY KEY (`TapahtumaId`),
  INDEX `fk_Tapahtuma_Salkku1_idx` (`TapahtumaSalkku` ASC),
  INDEX `fk_Tapahtuma_Osake1_idx` (`TapahtumaOsake` ASC),
  CONSTRAINT `fk_Tapahtuma_Salkku1`
    FOREIGN KEY (`TapahtumaSalkku`)
    REFERENCES `H4214_1`.`Salkku` (`SalkkuId`)
    ON DELETE CASCADE
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_Tapahtuma_Osake1`
    FOREIGN KEY (`TapahtumaOsake`)
    REFERENCES `H4214_1`.`Osake` (`OsakeId`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;

### Tietojen lisääminen

INSERT INTO Kayttaja (KayttajaTunnus, KayttajaNimi, KayttajaSukunimi, KayttajaSalasana) VALUES('Jussi', 'Jussi', 'Heikkinen', 'salasana'), ('Putini', 'Vladimir', 'Putin', 'salasana');

INSERT INTO Salkku (SalkkuNimi, SalkkuKayttaja) VALUES ('Oletus', 1), ('Oletus', 2);
 
INSERT INTO Tiedot (TiedotValuutta, TiedotMarkkina) VALUES ('USD', 'NASDAQ'), ('EUR', 'OMXH');

INSERT INTO Osake (OsakeNimi, OsakeTiedot) VALUES ('HPQ', 1), ('AAPL', 1);

INSERT INTO Tapahtuma (TapahtumaLkm, TapahtumaHinta, TapahtumaSalkku, TapahtumaOsake) VALUES(100, 10, 1, 1),(100, 10, 2, 1);


### Salkkuraportti
SELECT Tapahtuma.TapahtumaAika,Tapahtuma.TapahtumaLkm,Tapahtuma.TapahtumaHinta,Osake.OsakeNimi,Tiedot.TiedotValuutta 
FROM Tapahtuma INNER JOIN Osake ON Tapahtuma.TapahtumaOsake = Osake.OsakeID 
INNER JOIN Tiedot ON Osake.OsakeTiedot = Tiedot.TiedotId 
INNER JOIN Salkku ON Salkku.SalkkuId = TapahtumaSalkku
INNER JOIN Kayttaja On KayttajaId = SalkkuKayttaja WHERE KayttajaNimi = 'kayttaja';

###Salkun tuotto (ei vielä ihan oikein)
SELECT (Tapahtuma.TapahtumaLkm * Tapahtuma.TapahtumaHinta) AS Arvo, Osake.OsakeNimi FROM Tapahtuma INNER JOIN Osake ON Tapahtuma.TapahtumaOsake = Osake.OsakeID
INNER JOIN Tiedot ON Osake.OsakeTiedot = Tiedot.TiedotId
INNER JOIN Salkku ON Salkku.SalkkuId = TapahtumaSalkku
INNER JOIN Kayttaja On KayttajaId = SalkkuKayttaja WHERE KayttajaNimi = ?;

### Tietojen Päivitys<br>
UPDATE Tapahtuma INNER JOIN Salkku ON Salkku.SalkkuId = TapahtumaSalkku
INNER JOIN Kayttaja On KayttajaId = SalkkuKayttaja SET Tapahtuma.TapahtumaLkm = 100 WHERE KayttajaNimi = 'asd' AND TapahtumaOsake = 7;

### Käyttäjän poisto
DELETE FROM Kayttaja WHERE KayttajaTunnus = 'tunnus';

### Poista tapahtuma
DELETE Tapahtuma.* FROM Tapahtuma INNER JOIN Salkku ON Salkku.SalkkuId = TapahtumaSalkku
INNER JOIN Kayttaja On KayttajaId = SalkkuKayttaja WHERE KayttajaNimi = 'nimi' AND TapahtumaOsake = 1 ;

### Luodaan näkymä
CREATE VIEW Nakyma AS SELECT Osake.OsakeNimi,Tapahtuma.TapahtumaLkm,Tapahtuma.TapahtumaHinta,
        SUM(Tapahtuma.TapahtumaHinta*Tapahtuma.TapahtumaLkm) AS Arvo,Tiedot.TiedotValuutta,Tiedot.TiedotMarkkina,
        Tapahtuma.TapahtumaAika FROM Tapahtuma INNER JOIN Osake ON Tapahtuma.TapahtumaOsake = Osake.OsakeID INNER JOIN Tiedot
        ON Osake.OsakeTiedot = Tiedot.TiedotId INNER JOIN Salkku ON Salkku.SalkkuId = TapahtumaSalkku INNER JOIN Kayttaja
        On KayttajaId = SalkkuKayttaja WHERE KayttajaNimi = ? GROUP BY TapahtumaHinta;