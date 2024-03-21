# Relaatiot
Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relaatiotermiä kuitenkin käytetään silloin kun puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avulla. Pyrkimyksenä on estää virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla voidaan myös rajoittaa tietojen päivittämistä ja poistamista tietokannasta.

Taulujen välisiä relaatioita on esim. seuraavat:

* Yksi-yhteen -> turha, taulut voidaan yhdistää yhdeksi tauluksi
* Yksi-moneen -> tavoite
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/4c028549-99ae-4774-91cf-bddf82a54b2e)

Ylläolevassa kuvassa on yksi-moneen-relaatio `Työntekijä`-taulun ja `Liittymä`-taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijällä on nolla, yksi tai monta liittymää". Kuvass on standardoitu esitystapa. Useimmat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa:

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/2926a2dc-4d8f-4cf9-8ef0-380cfa093b37)

Avain kuvaa yhtä ja äärettömän merkki monta.

## Yksi-yhteen relaatio
Seuraavassa esimerkissä yhdellä työntekijälle on yksi työnimike. Relaatio on sallittu, mutta turha, sillä taulut voidaan yhdistää.

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/a04bde96-cf44-412f-9071-82d69d99aeec)

Yhdistämisen jälkeen tilanne on tämä:

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/f6120007-9d71-4286-9354-a07b7114c8c1)

## Monta-moneen-relaatio
Monta-moneen relaatiot ovat mahdollisia ja jopa sallittuja monissa SQL-toteutuksissa. Hyvä tapa on kuitenkin hankkiutua niistä eroon purkamalla relaatio kahdeksi yksi-moneen relaatioksi. Esimerkissä työntekijällä voi olla monta puhelinta, mutta yhtä puhelinta ei voi käyttää useampi henkilö:

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/1b10807b-1823-4ffa-bf99-8b4beb4f5ea9)

Kuvassa on määritelty monta-moneen liitos. Todellisuudessa samaa puhelinnumeroa ei voi kirjoittaa `Liittymä`-tauluun toistamiseen, koska se on olta taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:sta. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `Liittymän käyttäjä`, joka käyttää viiteavaimina sekä `Puhelinnumero`a että `TyöntekijäID`:tä.

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/a326ab15-2274-4400-a50a-c0cb7a924c40)

Taulussa tiedot ova viiteavaimina, jolloin alkuperäisten taulujen perusavainrakennetta ei tarvinnut muuttaa. Jos tauluissa on jo syötettyjä tietoja, perusavainmuutokset eivät yleensä enää onnistu.

## Viite-eheys
Relaatioiden avulla on tarkoitus ylläpitää tietojen oikeellisuutta eli viite-eheyttä(referential integrity) tietokannassa. Perus-viiteavain-pari estää sellaisen tiedon käyttämisen viiteavaimena, jota ei löydy perusavaimen taulusta. Tämä on tärkeää tietoja syötettäessä (INSERT). Päivitystä (UPDATE) ja poistoja varten voidaan tehdä lisäasetuksia, joiden avulla perusavaimen muutos tai poisto päivittyy automaattisesti viiteavaimeen.

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/34f6b64e-faa0-48ff-b3f2-78cf547f6812)

* `Cascade` (vyörytys): perusavaimen muutokset vaikuttavat viiteavaimeen
* `No Action`: viiteavain jää ennalleen
* `Restrict`: Jos tietoa on käytetty viiteavaimena, sitä ei voi muuttaa tai poistaa
* `Set Null`: Poistetaan viiteavaimen arvo asettamalla se tyhjäksi
* `Set Default`: Asetetaam viiteavaimen arvoksi sille määritelty oletusarvo

Taulun tietojen pakollisuus vaikuttaa oleellisesti siihen, mitä vaihtoehtoja voi valita.

# Liitosehdot
Relaatiot vaikuttavat tietojen syöttöön, päivittämiseen ja poistamiseen. Vastaavasti tietojen hakemiseen (SELECT) halutaan vaikuttaa määrittelmeällä liitosehtoja (JOIN). SQL Server luo liitosehtoja automaattisesti relaatioiden perusteella helpottaen ohjelmoijan työtä. Muissa tietokannan hallintajärjestelmissä näin ei tehdä, vaan ohjelmoija joutuu määrittelemään liitosehdot käsin.

* Sisäliitos (INNER JOIN) -> tulee oletuksena perus-viiteavain-parista
* Ristiliitos (CROSS JOIN) -> ehdot puuttuvat kokonaan, kaikki mahdolliset kombinaatiot
* Vasen ulkoliitos (LEFT OUTER JOIN)
* Oikea ulkoliitos (RIGHT OUTER JOIN)
* Täydellinen ulkoliitos (FULL OUTER JOIN)
* Luonnollinen liitos (NATURAL JOIN)

Liitokset voidaan korvata oikean tulosjoukon (Result set) saamiseksi korvata myös sopivilla WHERE-ehdoilla, mutta liitoksia käyttämällä saadaan parempi suorituskyky.

## Ristiliitos
Jos liitosehtoa tai WHERE-ehtoja ei määritellä saadaan ristiliitos, jossa on taulujen rivimäärien tulon verran tietoja.

```tsql
-- Liitosehto puuttuu -> CROSS JOIN
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija, Liittyma
```

## Sisäliitos
Yleisin tyyppi, haluamme tiedot kaikista työntekijöistä, joille on merkitty puhelinnumero `Liittymä`-tauluun

```tsql
-- Sisäliitos taulujen välillä
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija INNER JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.TyontekijaID
```
Taulujen määrää voi halutessaan kasvattaa määrittelemällä lisää liitosehtoja:

```tsql
-- Sisäliitos kolmen taulun välillä
SELECT Sukunimi, Etunimi, Puhelinnumero, Liittymatyyppiteksti
FROM Tyontekija INNER JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.TyontekijaID
INNER JOIN Liitymatyyppi ON 
Liittyma.LiittymatyyppiID = Liitymatyyppi.LiittymatyyppiID;
```
## Vasen ja oikea ulkoliitos
Sisäliitos näyttää vain ne rivit, joissa vastinkenttien arvot ovat samat. Jos tarvitaan luettelo kaikista työntekijöistä ja heidän numeroistaan, myös puhelimettomista se tehtäisiin seuraavasti:

-- Vasen ulkoliitos
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija LEFT JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.TyontekijaID

SQL Server tukee muotoa `LEFT JOIN`, jolloin `OUTER`-sanan voi jättää pois. Koska koodissa `Työntekijä`-taulu on `Liittymä`-taulun vasemmalla puolella, käytetään `LEFT JOIN`-liitosta.

## Luonnollinen liitos
SQL Server ei tue luonnollista liitosta. Joissakin muissa SQL-murteissa (esim. PostgreSQL) se on tuettu. Jos tauluissa on saman nimisiä sarakkeita, niistä tulee automaattisesti sisäliitosta vastaava ehto:

```sql
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija NATURAL JOIN Liittyma
```
Luonnollisen liitoksen käyttämistä pidetään yleisesti huonona ohjelmointitapana.

