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




