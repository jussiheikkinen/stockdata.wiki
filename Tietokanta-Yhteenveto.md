Osake Tietokanta | Jussi Heikkinen | iizo3030 | H4214

### Haasteet ja niiden ratkaisut

Tietokannan järkevä toteuttaminen on hieman haastavaa koska on vaikea huomioida kaikkia käsitteitä ja asiayhteyksiä kantaa suunnitellessa. Tekemäni kanta muuttui hieman projektin aikana koska sinne piti lisäillä joitakin käsitteitä ja unique arvoja. Kaiken kaikkiaan kannata tuli omasta mielestä hyvä, tosin triggereitä en huomioinut ollenkaan, ja niillä olisi saanut minimoitua virheellisen tiedon kannassa. Tietokannassa on huomioitu normalisoiti ja kantaan ei tallenneta mitään dataa kahteen kertaan aikä samaa asiaa tallenneta useaan tauluun poislukien indeksit, jotka ovat autoincrement tyyppisiä pää avaimia.

Tietojen muuttaminen on helppoa, mutta sen vati jonkin verran aikaa kun piti yhdistellä viittä taulua jotta saadaan oikeaa dataa ulos. Näkymässä yhdistetään kaikki oleellinen data josta näytetään kullekkin käyttäjälle vain häntä koskeva data.
Vaatimusmäärittely | [Tietokannan Vaatimusmäärittely](Tietokanta Vaatimusmäärittely)

Arvosanaehdotus 5 | Kaiken kaikkiaan kannasta tuli hyvä ja toimiva. Yhdelle henkilölle tässä oli ihan kylliksi opeteltavaa ja tehtävää.