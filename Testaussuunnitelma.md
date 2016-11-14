## Testaussuunnitelma				
Tekijä : Simo Samuli Salonen

Testaus kannatta pitää mielessä tai alitajunnassa jo projektin alussa. Kiirettä silloin ei vielä ehkä niin ole.
Bugeja kannattaa etsiä semmoisista paikoista, joista on epävarma, kohta on monimutkainen tai muuten vain epäilyttää.
Tietenkin kannnattaa käyttää myös testlink ohjelmaa jos osaa. Joulua ennen tutustuaan vielä testauskurssilla automaatiotestaukseen,
 jota tämän kirjoitusajankohtana ei vielä ole.

Virheiden etsiminen voi olla tosi ikävää, vaikka kuinka koittaisi rajata ongelmaa osaongelmiin. On ikävää, jos ohjelmasta löytyy 
reikä juuri kun se olisi valmistumassa. Sen takia ohjelmissa pitää olla virheen tunnistus tai tarkistus, jotta jos ohjelmaa ajetaan 
kun se on valmis saattaa ilmetä virhe, jota ei löytynyt, kun sitä vielä tehtiin.

Ohjelmassa kannattaa koodauksen aikana tehdä testejä, jos tulee vaikka virhe tai testata voiko tulla virhe. Ohjelmiston testaukseen
on erilaisia työkaluja, kuten testlink ja automaatiotestaus työkaluja kuten c sharpissa (c#). Osa työkaluista on ilmaisia osa
maksullisia, joten edessä on valtava viidakko, jos haluaa löytää hyvän ja ilmaisen työkalun. Itse ajattelin kokeilla Unity
ohjelmaa, joka on pelimoottori, mutta siinä pitäisi olla myös testaustyökalu. Unity toimii c sharpissa (c#). Unitysta on ilmainen kevytversio.Itseasiassa Visual studiossa on oman unit testing ja Unity pelimoottoria ei tarvitse.

Työelämässä yksikin työ on testataohjelmat. Jonkun funktion voi testata läpi eri arvoilla. Tätä sanotaan dynaamiseksi testaukseksi
ja se suoritetaan esim. silloin kun ohjelma näyttäisi olevan valmis. Testatessa kannattaa testata tärkeimmän
priotieetin (tärkein ohjelman osa) testit ensin. Jos koodi ei joskus ala toimimaan, ei kannata hakata päätään seinään, vaan pyytää
apua. Kysymys onkin, että onko koko suunnitelma edes mahdollinen. Testauksella saadaan selville missä ympäristössä ohjelma toimii,
sen sijaan, että saataisiin selville, että se toimii kaikissa ympäristöissä. Kun ohjelma siirretään ympäristöstä toiseen saattaa
ilmetä vikoja. Jotkut viat eivät johdu koodista, vaan ovat inhimillisiä. Yhteensopivuus toisten ohjelmien tai käyttöjärjestelmien
kanssa voi olla ongelma. Tätä ilmenee esim. kun käyttöjärjestelmään tai johonkin ohjelmaan tulee uusi versio.

Alphatestaus on ensimmäinen testaus. Betatestauksessa ohjelma julkaistaan rajatulle joukolle tai kaikille ja se sisältää vain vähän bugea.
Asiakaspalaute otetaan huomioon ja yritetään saada mahdollisemman monta käyttäjää.

#### Testaustapoja

Laatikkomallin testauksessam musta laatikko tarkoittaa sitä, ettei sisältöä tiedetä, mutta sille voidaan antaa ja siitä voi saada 
arvoja. Valkoinen laatikko tarkoittaa sitä, että kaikki laatikon sisältö tiedetään, ja siihen päästään käsiksi. Harmaa laatikko on
enemmän tai vähemmäm näiden välimuoto. Siinä päästään osittain sisälle, mutta testaus tapahtuu kuitenkin mustan laatikon tasolla.

Integraatiotestaus tarkoittaa sitä, että testataan toimivuus osien välillä.

Regressiotestauksessa ohjelman toimiva osa lakkautetaan toimimasta tarkoitukselliseti. Se tapahtuu usein uusien ja vanhojen osien 
välillä. Uudessa versiossa vanhan version testi ajetaan uudestaan ja katsotaan onko vika korjattu.

Hyväksymistestauksessa tehdään aloitus testaus tai testataan asiakkaalla.

Toimintaan liittymättömässä testauksessa mitataan esim. suorituskykyä, kuormituskykyä, käyttöliittymän ergonomiaa (mukavuus, 
helppous) ja  tietoturvaa. Internationalisointi- ja lokalisointitestaus testaa toimivuutta ulkomailla ja kotimaassa.

Desktruktiivisessa testauksessa yritetään kaataa ohjelma tai sen ja saada selville, kuinka ohjelma kestää käyttöä.

#### Testausten osia

Vaatimusanalyysissä yhdessä ohjelmoija kanssa testaaja katsoo testattavat osat koodista. Testausuunnitelma on tarpeen, jos testattavaa on 
paljon. Testien kehittämisessä valitaan testityökalut. Testien ajossa testaaja suorittava testit ja raportoivat virheistä. Testien 
raportoinnissa tuotetaan kaaviot, raportit ja se voidaanko ohjelmisto julkaista. Testituloksen analysoinnissa yleensä asiakkaan kanssa 
mitä ja milloin virheille tehdään. Regressiotestauksessa kokeillaan miten eri komponentit toimivat keskenää, jolloin komponenteista voi 
olla eri versioita, uusia ja vanhoja.

#### Tuntikirjaus - aikavelhot

Ensimmäiseksi voisi testata koodin alkua, mutta toki voi käyttää mielikuvitusta ja arvioida tulevaisuutta. Tärkein testattava voisi olla opettajan kirjaantuminen, käyttäjätunnus ja salasana. Graafista käyttöliittymää voisi testata sekä varsinaista koodia, pikkuhiljaa työn alkaessa. Kaikki ryhmän jäsenet voivat osallistua omien tai muiden osien testaukseen, mutta voitaisiin nimetä myös testaajahenkilö. Kun testaajia on monta löytyvät virheet helpommin, koska ihmisillä on eri näkökulma. Tosin testaaja voi olla harjaantunut (esim. omia virheitä korjatessaan) ja löytää enemmän virheitä, kuin toiset.

Ohjelmassa esim. pitää tarkistaa, syötetäänkö tuntien määrä lukuina, ettei sekaantuisi kirjaimia. Tärkein testatattava on kuitenkin tietoturvallisuus. Toisaalta on hyvä, että myös käyttöliittymä ja koodi on tarpeeksi eheää. Tietokannat kannattaa tehdä huolella ja onkin luonnollista tarkistaa esim. json- tai xmltiedostojen (jos näitä käytetään) sisältö ajoittain, vaikka ne ovatkin palvelimella. Testaussuunnittelu ja suunnittelu yleensä onkin tulevaisuuden kuvittelua mielikuvituksella.

Myös työnantaja, tässä tapauksessa opettaja voi osallistua testaukseen.

#### Lähteet

Wikiapedia : Ohjelmiston testaaminen






