# kesken

<pre>
Tehtävien palautuksen deadline maanantaina 3.5. klo 23.59

Ohjausta tehtävien tekoon ??
</pre>

## palautetaan GitHubin kautta

* palautusta varten tarvitaan yksityinen repositorio, jolla collaboratorina käyttäjä mluukkai
  * kannattaa käyttää samaa repoa kuin edellisten viikkojen tehtävissä
* palautusrepositorion nimi ilmoitetaan tehtävien lopussa olevalla palautuslomakkeella

## 1. ja 2. (kahden rastin tehtävä) KPS yksin- ja kaksinpeli

* repositorion <https://github.com/mluukkai/ohtu2015> hakemistosta __viikko7/KiviPaperiSakset__ löytyy tutun pelin tietokoneversio 
* ohjelmassa on kolme pelimoodia: ihminen vs. ihminen, ihminen vs. yksinkertainen tekoöly ja ihminen vs. monimutkainen tekoäly
* koodi sisältää runsaat määrät copy pastea, muutenkaan oliosuunnittelun periaatteet eivät ole vielä alkuperäisellä ohjelmoijalla olleet hallussa
* poista koodista kaikki toisteisuus ja tee siitä rakenteellisesti luennon 8 hengessä oikeaoppinen
  * pelaa-metodi tulee toteuttaa template-metodina
  * sopivan peliolion (kaksinpeli, helppo yksinpeli, vaikea yksinpeli) luominen tulee toteuttaa staattisen tehdasmetodin avulla
  * pääohjelmalla ei saa olla riippuvuuksia konkreettisiin pelin toteuttaviin luokkiin

* jos teet tehtävän mielestäsi kaikkien tyylisääntöjen mukaan, merkkaa 2 rastia, jos ratkaisu ei ole kaikin osin tyylikäs, merkkaa yksi rasti

## 3. lunttilappu

kertaa koealue ja tee koetta varten käsinkirjoitettu, A4:n kokoinen lunttilappu (molempien puolien käyttö sallittu) ks. [luennon 10 kalvot](https://github.com/mluukkai/ohtu2016/tree/master/kalvot/luento10.pdf)

## 4. referaatti

lue joku allaolevista artikkeleista ja tee siitä noin 0.25 sivun referaatti

* Lauri Suomalaisen kandidaattityö [Ohjelmistotuotantomenetelmien kehittyminen 1950-luvulta nykypäivään](https://drive.google.com/file/d/0ByiOSYfxYXb2ZmJ3bk0xS290N1VydkVSUkpIemhRaW84TGRj/view?usp=sharing)
* Tero Huomon kandidaattityö [Ohjelmistoarkkitehtuurin sisällyttäminen ketteriin ohjelmistotuotantomenetelmiin](http://www.cs.helsinki.fi/u/tahuomo/Kandidaatin_tutkielma_Tero_Huomo.pdf) 
* Kasper Hirvikosken kandidaattityö [Metriikat käytänteiden tukena ohjelmiston laadun arvioimisessa](https://github.com/kasperhirvikoski/kandidaatintutkielma/blob/master/tutkielma/metriikat-kaytanteiden-tukena.pdf?raw=true)
* Kenny Heinosen kandidaattityö [Ohjelmistoala ja ryhmätyöskentely](http://www.cs.helsinki.fi/u/kennyhei/kandi.pdf)
* Eero Laineen kandidaattityö [Johtaminen perinteisissä ja ketterissä ohjelmistotuotantoprojekteissa](http://www.cs.helsinki.fi/u/mluukkai/ohtu/johtaminen.pdf)
* [http://martinfowler.com/articles/designDead.html](http://martinfowler.com/articles/designDead.html)
* [http://www.infoq.com/articles/ddd-evolving-architecture](http://www.infoq.com/articles/ddd-evolving-architecture)
* [http://www.infoq.com/articles/internal-dsls-java](http://www.infoq.com/articles/internal-dsls-java)

Palautus samaan repositorioon mihin palautat viikon muut tehtävät

## 5. kurssipalaute

On taas aika perinteisen kurssipalautteen: [https://ilmo.cs.helsinki.fi/kurssit/servlet/Valinta](https://ilmo.cs.helsinki.fi/kurssit/servlet/Valinta)

## bonustehtävät

*Viikon maksimi on 5, mutta tekemällä seuraavia voit paikata edellisten viikkojen tekemättömiä rasteja tai tämän viikon aiempia tehtäviä*

## 6. toinen artikkelireferaatti

tee referaatti toisesta tehtävän 4 artikkelista

## 7. toinen artikkelireferaatti

tee referaatti kolmannestakin tehtävän 4 artikkelista

## 8. neljäs artikkelireferaatti

tee referaatti vielä neljännestä tehtävän 4 artikkelista

## 9. viides artikkelireferaatti

tee referaatti viidennestä tehtävän 4 artikkelista

## 10. kuudes artikkelireferaatti

tee referaatti vielä kuudennesta tehtävän 4 artikkelista

## tehtävien kirjaaminen palautetuksi

tehtävien kirjaus:

* Kirjaa tekemäsi tehtävät [tänne](http://ohtustats2016.herokuapp.com) 
  * huom: tehtävien palautuksen deadline on **maanantaina** 9.5. klo 23.59

palaute tehtävistä:

* Lisää viikon 1 tehtävässä 11 forkaamasi repositorion omalla nimelläsi olevaan hakemistoon tiedosto nimeltä viikko7
* tee viime viikon tehtävän tapaan pull-request
  * anna tehtävistä palautetta avautuvaan lomakkeeseen
  * huom: jos teeh tehtävät alkuviikosta, voi olla, että edellistä pull-requestiasi ei ole vielä ehditty hyväksyä ja et pääse vielä tekemään uutta requestia