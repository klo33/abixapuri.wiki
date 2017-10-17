## Pienempi kuin -merkki (<) tehtävänannossa
### Miksi AbixApuri näyttää varoituksen _Tehtävänannossasi vaikuttaa olevan <-merkki_

AbixApuri yrittää tunnistaa onko tehtävänantokentässäsi <-merkkiä (=pienempi kuin -merkkiä). Tämä johtuu siitä, että (ainakin lokakuussa 2017) Abitti ei merkitse <-merkkiä turvallisesti tehtävänannon osaksi. <-merkki on osa WWW-sivuilla käytettävän HTML-kielen syntaksia ja helposti sekoittaa selaimen rikkomaan sivun täysin. Virhe on siis tällä hetkellä itse Abitissa, mutta AbixApuri yrittää huomauttaa siitä.

### Miten korjaan tilanteen?

Pienempi kuin merkki kirjoitetaan HTML-syntaksissa 

     &lt;

AbixApuri yrittää tehdä korvauksen säästäen mahdollisen oikean HTML:n, jos painat _Yritä korjata_-linkkiä.