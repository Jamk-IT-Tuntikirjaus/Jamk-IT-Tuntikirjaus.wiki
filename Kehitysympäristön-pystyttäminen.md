Kehitys tapahtuu Ubuntulla, jollei sinulla ole Ubuntua, lataa VirtualBox Oraclelta.  
Lataa ubuntu mate 16.04.1 desktop.  
Virtuaalikoneen luonnissa valitse tyypiksi Linux ja versioksi Ubuntu 64 bit.  
Muistinmääräksi haluamasi määrä, tässä tapauksessa 4gigaa.  
Luo virtuaalikovalevy.  
Valitse kansioksi D:\ jos teet labranetissä.  
16gb, VDI ja Fixed size.  
Tämän jälkeen mene asetuksiin ja valitse general - advanced ja muuta snapshot kansio myös D:lle.  
System - Processor -> 4 CPU.  
Display - Screen -> Video memory 128mb, monitor count 2 jos on.  
Storage -> Vaihda controller ideen aikaisemmin ladattu ubuntun .ISO tiedosto, klikkaamalla attribuutin alla olevaa   levykkeen kuvaa (oikeassa sivussa) pääset valitsemaan tiedoston.  
Käynnistä virtuaalikone.  
Asenna Ubuntu Mate.  
Päivitykset mukaan.  
Pyyhi levy ja asenna.  
Kun olet päässyt Ubuntuun sisään, avaa terminaali.  
Kirjoita sudo add-apt-repository ppa:webupd8team/atom, sudo apt update ja sen jälkeen sudo apt install atom.  
Sitten sudo apt install curl.  
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -   
sudo apt-get install -y nodejs  
Tämän jälkeen npm version komennolla näkee versiot, katso kohtaa node, jos versio näyttää hyvältä, jatka eteenpäin.  
Mene githubbiin ja forkkaa angular2.  
Sitten terminaaliin git clone *repositoryn osoite*.  
Mene terminaalissa angularin kansioon ja aja komennot:  
sudo npm install --global  
sudo npm install  
sudo npm run server  
Nyt virtuaali koneella pystyy menemään localhost:3000 selaimella.  
HUOM. Jos serveri komennosta tulee erroria / et pääse localhostiin, saatat joutua forkkaamaan uudestaan angular2 repon.  
Jos sivu tulee näkyviin, onneksi olkoon, kaikki meni hyvin.  
Avaa atom ja mene siellä file ja etsi angular2 kansio, sieltä src ja index.html. Tätä sivua muokkaamalla localhost sivu   muuttuu.  
Halutessasi voit asentaa atomiin seuraavia packageja:  
atom-typescript  
markdown-writer  
  
Tämän jälkeen kopioi tuntikirjauksen wiki jos haluat muokata sitä lokaalisti.  
Avaa uusi terminaali tai sulje serveri.  
Jos olet vielä angular kansiossa, mene roottiin komennolla cd ..  
Rootissa aja komento git clone *repon wiki sivun linkki*  
Jos haluat Ubuntu Maten ikkunan isommaksi, mene Maten sisällä System - Preferences - Hardware - Display ja vaihda ruudun  
kokoa omaa näyttöä vastaavaksi.  

bootstrap lisäys npm install ng2-bootstrap --save  
lisää bootstrap material linkki app/index.html tiedoston headeriin:
<link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" rel="stylesheet">  
