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

Kuvassa on määritelty monta-moneen liitos. Todellisuudessa samaa puhelinnumeroa ei voi kirjoittaa `Liittymä`-tauluun toistamiseen, koska se on olta taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:sta. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `Puhelimen käyttäjä`, joka käyttää viiteavaimina sekä `Puhelinnumero`a että `TyöntekijäID`:tä.

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/a326ab15-2274-4400-a50a-c0cb7a924c40)






