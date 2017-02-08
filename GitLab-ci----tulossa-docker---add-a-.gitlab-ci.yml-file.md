author: Simo Samuli Salonen

# Englanniksi runners, suomeksi juoksijat

# Kannattaa olla varovainen rekisterien eli salasanojen kanssa, koska ulkopuoliset voivat päästä muokkaamaan niillä koodia!! (Tätä olisi hyvä selvittää vielä lisää!!)

-Hae tietoa googlesta sanalla "gitlab ci". Kannattaakin käydä läpi ohjeet.

-Valinta jaetun/yhteisen/shared ja määritellyn/specified välillä tehdään rekisteröinnissä asennuksen jälkeen.

-Jaetussa moodissa älä käytä salaista/herkkää tietoa.

-Jaetussa/Yhteisessä kaikki käännetään (shared).

-Määritellyssä vain valitut käännetään (specified).

-Määritellyssä ajaa vain määritelty projekti.

-Jaetussa voi ajaa mitä tahanssa, joka on valittu optiolla "Allow shared runners".

-Jaettussa samantapaisia ohjelmia. Sen sijaan, että moni tekee monta projektia, harva tekee monta samanlaista projektia. Tällöin on helpompi ylläpitää ja päivittää ajajia.

-Määritellyssä projektissa on nimensä mukaisesti omat erikoisominaisuutensa. Tässä voidaan määrittää esim. yksi ohjelmoija tekemään jonkun erikoisosan ja tällöin ohjelmoijan ei tarvitse keskittyä muuhun. Tosin ohjelmoijalle voidaan määrittää muitakin tehtäviä, muttei automaattisesti vaan erikseen manuaalisesti.

-GitLab Runner:ia ei suositella ajettavaksi samalla koneella, koska se voi kuluttaa (työkalujen mukaan) muistia ja koska eri koneella asennettuna se on tietoturvallisempaa varsinkin itseasentuvilla ohjelmilla. Kun käytät ci ominaisuuksia, käytä eri konetta.

-Asennuksessa on oma rekisteritöimisensä. Asentaminen on muuten helppoa ohjeiden mukaan, mutta rekisteröintiosuus vaatii enemmän osaamista. Lauri varmaan voi auttaa?

-Voit rekisteröidä vain jaetun jos olet ylläpitäjä (en tiedä miksei mahdollista määriteltyä)

-GitLabista haetaan käsittääkseni rekisteri, joka on käsittääkseni eräänlainen salasana jolla aktivoidaan.

-"Tagit" auttavat ohjelmoijaa etsimään omaa koodia.

-Yhteisestä runnerista voi tehdä määritellyn, mutta ei päinvastoin.

# .gitlab-ci.yml

-Repositoryn juuressa.

-Katsoo tiedoston kun pushataan.

-Käytä spaceja ei tabeja.


# Docker

-Docker Engine rakentamaan ja testaamaan docker-pohjaisia projekteja. Myös docker-compose (multi-container) yms..


add a .gitlab-ci.yml file 

Lähde : https://about.gitlab.com/gitlab-ci/