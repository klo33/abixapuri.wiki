## Linkit verkkomateriaaliin

### Miksi AbixApuri näyttää varoituksen _Tehtävänannossasi vaikuttaa olevan linkki verkkomateriaaliin_

Jos varoitus _Tehtävänannossasi vaikuttaa olevan linkki verkkomateriaaliin_ näytetään, jokin materiaali, joka on tehtävänannossa, **ei tule toimimaan kokeessa, vaikka se näyttää toimivan esikatselussa**.

Olet todennäköisesti liittänyt kuvan tehtävänantoon verkkosivulta **Chrome**-selaimella. Firefoxilla vastaavaa ongelmaa ei ole esiintynyt leikepöytää käytettäessä.

### Miten korjaan tilanteen?

1. Poista kuva/linkki tehtävänannosta
2. Lataa ensin kuva paikalliseksi tiedostoksi
3. Liitä kuvatiedosto CKEditorin kuvapainikkeella ![](http://rsz.io/github.com/klo33/klo33.github.io/raw/master/javascript/ckeditor/plugins/icons.png?w=18&h=18&mode=crop&crop-hint-y=414&bgcolor=FFF)

### Tarkempia selityksiä

Jos liität suoraan leikepöydältä kuvan tehtävänantoon CKEditoriin, niin ainakin Chromella on mahdollisuus, että itse kuvan sijaan, liität vain linkin kuvaan. Selain näyttää kuvan kuitenkin kuten kuva olisi editorissa. Ainoa merkki, että itse kuvan sijasta onkin liitetty linkki, on se Koodi-näkymässä näkyy verkko-osoite eikä pitkää kirjainmerkkisarjasotkua (=base-64-koodattua kuvatietoa).

Jotta kuva toimisi Abitti-kokeessa, täytyy viittauksen olla joko liitetiedostoihin, joihin kuva erikseen siirretään, tai vaihtoehtoisesti sisältää itse kuvadata tekstimerkkisotkuna.

AbixApuri varoittaa, jos se havaitsee tehtävänannossa ulkoiseen verkko-osoitteeseen viittaavan linkin.
