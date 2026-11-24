# Pizza Fantasia  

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

Seuraavaksi loin playbook.yml redis hakemiston sisälle. Tänne määrittelin 
  
<img width="437" height="381" alt="image" src="https://github.com/user-attachments/assets/51b2617f-b1d5-43e9-a4fd-e731051e4794" />  

Tämän jälkeen suoritin playbookin komennolla:  
  - $ ansible-playbook -i inventory.ini playbook.yml --ask-become-pass (komento suorittaa playbookit inventory.ini ja playbook.yml ja kysyy salasanaa ennen suorittamista)
    
<img width="1456" height="476" alt="image" src="https://github.com/user-attachments/assets/9ebd27a3-dbc7-4df5-8861-c25f6c61d319" />  












