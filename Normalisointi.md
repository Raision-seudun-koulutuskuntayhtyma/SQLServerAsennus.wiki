# Normalisointi
Normalisoinnilla (Normalization) tarkoitetaan tietokannan rakenteen muokkaamista tietokannan hallintajärjestelmän kannalta optimaaliseen muotoon. Normalisointia voidaan tehdä arkisesti pyrkimällä yksi-moneen-yhteyksiin taulujen välillä. Hallintajärjestelmien käyttöohjeissa ja alan kirjallisuudessa puhutaan usein normaalimuodoista (Normal Form) tai käyttämällä lyhenteitä, kuten 1NF kuvaamaan rakenteen muutosta parempaan suuntaan.

## Ensimmäinen normaalimuoto 1NF
Tämä on tavallaan ensimmäinen vaihe normalisointityössä. Tavoitteena on se, että missään taulun sarakkeessa ei olisi useampia arvoja esim. listan muodossa. Seuraavassa kuvassa Henkilö-taulussa on sarake puhelinnumeroita varten. Normalisoidussa versiossa puhelinnumerot ovat erillisessä taulussa, jossa on viiteavain Henkilö_1-tauluun.

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/89a01d92-1137-4fb9-b3f5-d7002f90d875)

> :warning: Moderneissa tietokantojen hallintajärjestelmissä, kuten PostgreSQL on mahdollista käyttää rakenteellisia tietotyyppejä, kuten vektoreita tai vaikkapa kokonaisia XML-dokumentteja. Joskus on järkevämpää tallentaa tietoja normalisoimatta. Maalaisjärjen käyttö on sallittua. Ensimmäinen normaalimuoto on asetettu tavoitteeksi aikana, jolloin rakenteellisten tietotyyppien tukea ei ole ollut käytettävissä.

## Toinen normaalimuoto 2NF
Toisessa normaalimuodossa otetaan kantaa kaksoisavainten (composite key) käyttämiseen. Esimerkissä on julkaisun taulu julkaisun tietojen tallentamiseen. Ensimmäisessä ratkaisussa on luotu kaksoisavain nimestä ja formaatista (Painettu tai e-kirja). Kaksoisavainta tarvitaan kuitenkin vain hinnan määrittämiseen. Muut tiedot ovat samat formaatista riippumatta. Siksi normalisoitaessa tehdään kaksi taulua:

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/db72492d-b4bc-4dc8-95b0-34f538c34997)
