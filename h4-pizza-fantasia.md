# Pizza Fantasia  

## x) Lue ja tiivistä  
Artikkelissa Karvinen 2023: Configuration Management of Distributed Systems over Unreliable and Hostile Networks  
### Kohdassa 4.12.1 Size and Complexity of Some DSLs:  
- Saltissa on 510 toimintoa ja puppetissa 113, tämäntakia konfiguraatiokielet voivat olla laajoja ja monimutkaisia
- Vaikka toimintoja on paljon niiden käyttäminen vaatii ylläpitäjältä perehtymistä ja ymmärrystä aiheeseen.
### Kohdassa 4.12.2 Use of DSL Functions in Case Configuration:
- Yleisimpiä toimintoja ovat package, file ja service joilla voi asentaa ohjelmia ja hallita tiedostoja ja käynnistää palveluita.
- Samoja perustoimintoja voiaan käyttää monenlaisissa palvelimien ja sovellusten määrityksissä.
### Kohdassa 4.12.3.1 Dependencies Between Main Functions:  
- Konfiguraationhallinnan tärkeimpiä perustoimia ovat file ja exec, joiden avulla pystyy hallita tiedostoja ja suorittaa ohjelmia.
- Idempotenttius tarkoittaa, että muutoksia tehdään vain silloin kun järjestelmiä ei ole halututssa tilassa.


### Oma pohdinta:  
Idempontenttius on hyvä ominaisuus sillä ansible playbookkia voi suorittaa useita kertoja ilman turhia muokkauksia.



## a) Räpylä  
Asennan demonin Redis. Redis:  
- Redis on muistipohjainen tietovarasto
- Sitä voi käyttää esimerkiksi välimuistina
- Esimerkiksi verkkosivusto voi tallentaa usein tarvittavia tietoja Redisiin
Ensiksi täytyy päivittää järjestelmä ja sitten ladata redis. Käytin tähän komentoja:

- $ sudo apt update (Päivittää paketit ja järjestelmän)
- $ sudo apt install redis-server -y (Asentaa redis paketin järjestelmään)

Kuvassa esimerkki tulostetta mitä komentojen jälkeen tuli

<img width="1407" height="687" alt="image" src="https://github.com/user-attachments/assets/d9787256-b0cd-492f-b21a-6c7d58e20d87" />  

Tämän jälkeen käynnistin redis demonin jotta pystyin testaamaan demonin tilaa. Käytin komentoja:  
  - $ sudo systemctl start redis-server (Käynnistämään redis ohjelman)
  - $ sudo systemctl status redis-server (Tarkistamaan redis ohjelman tila)

Kuvassa näkyy, että redis ohjelman tila on "active(running)" joka tarkoittaa, että sain asennettua ohjelman koneelleni ja se käynnistyi normaalisti.  

<img width="1341" height="415" alt="image" src="https://github.com/user-attachments/assets/b84dc714-2891-485b-a5c7-04eb8967b37d" />  

Sitten testasin vielä toimiiko redis niinkuin kuuluu. Testasin tätä tietojen tallentamisella. Käytin komentoja:  
  - $ redis-cli (Tällä komennolla pääsin redis editorin sisälle)
  Sitten kirjoitin editorin sisälle:

- SET testi "ohjelma toimii" (Tämä loi sinne tiedoston testi jonka tulostus on "ohjelma toimii"
- GET testi (Tämä taas tulostaa testin tiedot)
<img width="667" height="140" alt="image" src="https://github.com/user-attachments/assets/2182e94b-0941-40ab-ad1b-47928ed23235" />


## b) Automaatti  

Ensiksi kun aloitan automatisoimaan demonin asennusta ansiblella luon hakemiston "redis" jonka sisälle määrittelen asennuksen automatisoinnin. Teen tämän komennolla:  
  - $ mkdir "redis" (luo redis hakemiston)

Sitten siirryn luomaani hakemistoon komennolla:  
   - $ cd redis (Siirtyy hakemistossa haluttuun kohtaan)
     
Kun siirryin redis kansioon luon sen sisälle "inventory.ini" tiedoston jonka sisisälle määrttelen palvelin ryhmän "redis" ja kerron, että yhteys tehdään paikallisesti. Myöskin, että ansible suorittaa tehtävät suoraan samalla konella.
<img width="915" height="302" alt="image" src="https://github.com/user-attachments/assets/ea7cfb82-cd6f-423a-b279-2f7a6f9bdfb3" />  

Kun siirryin redis kansioon luon sen sisälle "inventory.ini" tiedoston jonka sisisälle määrttelen palvelin ryhmän "redis" ja kerron, että yhteys tehdään paikallisesti. Myöskin, että ansible suorittaa tehtävät suoraan samalla konella.  
  - $ nano inventory.ini (tämä komento luo inventory.ini tiedoston jonka sisälle voin kirjottaa sääntöjä. Myöskin jos olen jo luonut inventory.ini niin tällä komennolla pystyn mennä muokkaamaan tiedoston sääntöjä.)
    

  
<img width="418" height="76" alt="image" src="https://github.com/user-attachments/assets/9fe4ef3b-b940-4ab2-a8d4-34c031542b3c">

Seuraavaksi loin playbook.yml redis hakemiston sisälle. Tänne määrittelin playbookin nimen ja sen hostin. Myöskin määrittelin tänne automaattisen rediksen asennuksen kun kirja ajetaan. Myöskin määrittelin redis ohjelman käynnistyksen sen jälkeen kun se on asentanut sen.
  
<img width="437" height="381" alt="image" src="https://github.com/user-attachments/assets/51b2617f-b1d5-43e9-a4fd-e731051e4794" />  

Tämän jälkeen suoritin playbookin komennolla:  
  - $ ansible-playbook -i inventory.ini playbook.yml --ask-become-pass (komento suorittaa playbookit inventory.ini ja playbook.yml ja kysyy salasanaa ennen suorittamista)
    
<img width="1456" height="476" alt="image" src="https://github.com/user-attachments/assets/9ebd27a3-dbc7-4df5-8861-c25f6c61d319" />  

## c) Asetus  

Tällähetkellä redis kuuntelee vain paikallisyhteyttä, joten muokkaan redis palvelimen portiksi 6380 oletusportin 6379 sijasta. Muokkasin playbook.yml tietoja uudestaan jotta ne vaihtavat portin numeron.  

<img width="562" height="572" alt="image" src="https://github.com/user-attachments/assets/26142fa7-44f2-4638-b00d-eac71e5e75b8" />    

Lisäsin myös handlers kohdan, joka on ansiblen toiminto, joka suoritetaan vain jos jokin tehtävä ilmottaa sille muutoksesta.  

<img width="386" height="160" alt="image" src="https://github.com/user-attachments/assets/26d0c955-449c-43b8-926b-2563f43ace06" />    

Tämän jälkeen ajan playbookkini ja kuvasta näkee että tiedostoissa oli muuttunut tietoa joka tarkoittaa, että asetukset tulivat käyttöön.

<img width="1447" height="617" alt="image" src="https://github.com/user-attachments/assets/cc6b16ce-0eba-41b5-89ad-fa5f617d6587" />  

Testasin vielä ping komennolla, että vastasiko redis portista 6380. Kuvasta näkee tulosteen pong, joka tarkoittaa että tämä vastaa portista 6380 ja asetukset tulivat oikein käyttöön.  

<img width="963" height="60" alt="image" src="https://github.com/user-attachments/assets/1a60e6fb-93f1-4a43-ab55-388f607a3263" />  

## d) Paikka remonttiin    

Tarkistaakseni että ansible korjaa demonini oikein kun käynnistän sen uudelleen vaihdoin vastaavaksi portiksi 6390 oikeasta 6380 portista. Tein tämän muokkaamalla redis configuroituja asetuksia. Käytin tähän komentoa:  
  - $ sudo nano /etc/redis/redis.conf (avaa redis asetus tiedoston)
Kun olin asetustiedostossa painoin "ctrl + w", joka avasi hakukentän ja kirjoitin sinne port 6380. Kun Tämä asetus löytyi tiedostosta muokkasin portin numeroksi 6390 ja tallensin sen painamalla "ctrl + s" ja poistuin editorista painamalla "ctrl + x".

<img width="492" height="381" alt="image" src="https://github.com/user-attachments/assets/bc627bbe-90a3-4a14-9199-07e19ce282f0" />  

Tämän jälkeen käynnistin rediksen uudelleen, jotta muokkaamani asetukset tulevat voimaan. Pingasin portin 6390 jonka äsken olin määritellyt portiksi ja testasin pingaantuuko se. Käytin komentoa:    


  - $ sudo systemctl restart redis-server
  - $ redis-cli -p 6390 ping
<img width="836" height="50" alt="image" src="https://github.com/user-attachments/assets/af33c139-58d7-4b2d-a9d8-cbc7edc72bd1" />


Tämän jälkeen siirryin takaisin hakemistoon "redis" jotta pystyn ajamaan playbookkini jonka pitäisi vaihtaa asetukset takaisin oletettuun, elikkä portin pitäisi vaihtua 6380. Ajoin playbookkini komennolla:  
  - $ ansible-playbook -i inventory.ini playbook.yml --ask-become-pass (ajaa playbookkini ja kysyy sudo salasanaani ennen kun komento ajetaan)

Kuvasta näkee, että kun playbookki ajettiin se taas muokkasi tiedostoja. Joka viittaa siihen, että portti vaihdettiin takaisin oikeaksi.
<img width="1397" height="607" alt="image" src="https://github.com/user-attachments/assets/26eb814b-f80d-42de-bae0-a4954195eaaf" />    

Testasin pingaamalla portin 6380, jotta näen pingaantuukose/vastaako portti kuten sen pitää. Kuvasta näkee tulostuksen "PONG" joka meinaa, että portti pingaantuu ja toimii niinkun kuuluisikin.  

<img width="981" height="57" alt="image" src="https://github.com/user-attachments/assets/c2ff1dba-6aec-4822-8a71-14c7d54d32b0" />  

Tarkistin vielä rediksen asetuskansion, että onko port numero vaihtunut takaisin 6380 ja portin numero oli muuttunut takaisin oletukseen joka tarkoittaa, että asetukset toimivat ja jos muokkailen rediksen tietoja jotenkin epäkuntoon, silloin ansible pystyy lataamaan sen takaisin ja korjaamaan demonin kun playbookki ajetaan.  

<img width="786" height="68" alt="image" src="https://github.com/user-attachments/assets/bb90c597-c061-4e4c-81e4-21bff5b35381" />  

## e) Idempotentti  

Idempotentti tarkoittaa, että järjestelmä on oikeassa tilassa ja kun ajamme playbookin niin ei tule turhia muutoksia taikka häiriöitä. 
Testasin onko järjestelmäni idempotentti ajamalla playbookin muutaman kerran putkeen. Tulostuksessa tuli, että ok=4 ja changed=0. Tämä meinaa, että järjestelmäni on idempotentti tilassa.  
<img width="1375" height="617" alt="image" src="https://github.com/user-attachments/assets/981308d3-0a6d-44d3-946a-738337fd7b03" />  

## Löhteet:    
Artikkeli pdf muodossa:  

https://westminsterresearch.westminster.ac.uk/download/4cc417566aa9af60fe3826d690719e390abdb7a3c8672f3d51b1eb4ca75e7624/1427236/karvinen-2023-configuration-management-of-distributed-systems.pdf


Sivusto josta Tero Karvisen artikkeli vuodelta 2024 löytyy:  

https://westminsterresearch.westminster.ac.uk/item/w7vvz/configuration-management-of-distributed-systems-over-unreliable-and-hostile-networks  

Ongelmatilanteissa ja tiedonhaku apuvälineenä käytössä:  
https://chatgpt.com/















