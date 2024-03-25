# Normalisointi
Normalisoinnilla (Normalization) tarkoitetaan tietokannan rakenteen muokkaamista tietokannan hallintajärjestelmän kannalta optimaaliseen muotoon. Normalisointia voidaan tehdä arkisesti pyrkimällä yksi-moneen-yhteyksiin taulujen välillä. Hallintajärjestelmien käyttöohjeissa ja alan kirjallisuudessa puhutaan usein normaalimuodoista (Normal Form) tai käyttämällä lyhenteitä, kuten 1NF kuvaamaan rakenteen muutosta parempaan suuntaan.

## Ensimmäinen normaalimuoto 1NF
Tämä on tavallaan ensimmäinen vaihe normalisointityössä. Tavoitteena on se, että missään taulun sarakkeessa ei olisi useampia arvoja esim. listan muodossa. Seuraavassa kuvassa Henkilö-taulussa on sarake puhelinnumeroita varten. Normalisoidussa versiossa puhelinnumerot ovat erillisessä taulussa, jossa on viiteavain Henkilö_1-tauluun.

![image](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/assets/24242044/89a01d92-1137-4fb9-b3f5-d7002f90d875)
