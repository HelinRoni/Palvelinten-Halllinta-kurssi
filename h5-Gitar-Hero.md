# Gitar Hero  

## x) Lue ja tiivistä  
Artikkeli "Pro git - what is git":    
linkki:https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
- Git tallentaa projektin eri versioita, jotta vanhoihin versioihin voidaan halutessaan palata
- Git toimii myös ilman internettiä
- Git on verisonhallintajärjestelmä, jolla voi seurata tiedostoihin tehtyjä muutoksia

Peruskomennot:  
`git add --all`  (Lisää kaikki muutokset tallennettevaksi)
`git commit`  ( Tallentaa muutokset paikalliseen varastoon)  
`git pull` ( Hakee ja yhdistää palvelimen muutokset omalle koneelle)  
`git push` ( Lähettää omat commitit palvelimelle)  


## a) Online  
Tehtävää alottaessa luon uuden repositoryn githubiin nimeltä "RonihelinSunshine". Tälle repositorylle luon README tiedoston ja valitsen GNU public license 3.0. 
<img width="1172" height="867" alt="image" src="https://github.com/user-attachments/assets/33d2cb66-a3f2-4140-8208-2879f9d77587" />  

## b) Dolly  
Ensiksi minun täytyi kloonata luomani "RonihelinSunshine" repository koneellenni jotta voin muokata sitä.  
Tein tämän komennolla:  
`git clone https://github.com/HelinRoni/RonihelinSunshine.git` (Komento kloonaa repositoryn koneelleni)   
<img width="1220" height="530" alt="image" src="https://github.com/user-attachments/assets/437b8b6c-1ce6-476b-b76c-7aeb8e196d0c" />  
Sitten siirryin kansioon "RonihelinSunshine" jotta voin muokata sitä. Siirryin kansioon komennolla:  
`Cd RonihelinSunshine`  

Sitten loin uuden tekstitiedoston "Sunshine.txt" komennolla:  

`echo "Hello worl" > Sunshine.txt `  

Tämän jälkeen lisäsin sen gittiin komennolla:  

`git add`  

Jonka jälkeen committaan muutokset repositoryyn komennolla:  

`git commit -m "add hello world"`  

`git push` (Komennolla siirrän muutokset weppiin ja näkyviin githubissa)
<img width="1168" height="350" alt="image" src="https://github.com/user-attachments/assets/c406040b-5652-404a-b66b-682629aab287" />  
Allaolevasta kuvasta tulee selville, että Sunshine.txt on siirtynyt weppiin niinkuin kuuluukin.  

<img width="1247" height="231" alt="image" src="https://github.com/user-attachments/assets/b0fb46c8-2b3a-4c11-94a5-01a4409a6468" />  

## c) Doh!  
Sitten tein muutoksia sunshine.txt jota en aio oikeasti committaa. Tein sen samoilla komennoilla mitä äsköisessä tehtävässä. Tarkistin sitten gitin statuksen komennolla:  
`git status` (Komennolla näkee jos on muutoksia joita voi lisätä taikka committaa)  
<img width="1141" height="216" alt="image" src="https://github.com/user-attachments/assets/6400c939-2913-4d4f-9246-bff8f78ffad2" />

Sitten en oikeasti halunnut lisätä kyseistä tiedostoa niin poistan sen komennolla:  
`git reset --hard`(Komento poistaa muokkaukset)  
<img width="932" height="33" alt="image" src="https://github.com/user-attachments/assets/19d48153-779c-4ffe-855a-08fab5cd6bea" />  
Kuvasta näkee että tekemäni muokkaukset "sunshine.txt" tiedostoon ovat poistunut. Ainoastaan näkyy aikasemmin luoneeni toinen tekstitiedosto joka odottaa lisäystä.  

## d) Tukki  
Tarkistelen tekemiäni muutoksia. Komennolla:  
`git log --online` (Tulee selkeä listaus muutoksista commiteista)  
`git show` ( Komento näyttää tiedostoihin tehdyt muutokset ja tekijän sähköpostin)  
Nimeni näkyy oikein ja myöskin sähköpostini on oikeassa muodossa.  


<img width="820" height="87" alt="image" src="https://github.com/user-attachments/assets/4301baf7-1054-4f87-a88a-bde0f50c783b" />  
<img width="1018" height="266" alt="image" src="https://github.com/user-attachments/assets/95260894-380e-40b3-aca0-982fbbba1059" />  

## e) Gitanbile    
Ensiksi menin ansible kansiooni. Tämän jälkeen alustin gitin komennolla:  
`git init` (Komento alustaa kansion sisällön muokkauksia varten)  
Tämänjälkeen lisäsin tiedostot gittiin komennolla:  
`git add .`  
Sitten tein ensimmäisen commitin komennolla:  
`git commit -m "Lisää ansible konfiguraatiot"`   

<img width="917" height="155" alt="image" src="https://github.com/user-attachments/assets/a6778156-d2c0-4ee6-9a2d-513b6504d0e3" />    
Allaolevasta kuvasta näkyy, että päivitetty ansible kirja on päivitetty gittiin.
<img width="745" height="82" alt="image" src="https://github.com/user-attachments/assets/9bffb60f-e011-4c22-b240-64f33e34c927" />

# Lähteet:  
https://git-scm.com/book/en/v2  
Kappale:  
https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F  
Ongelmanratkaisuun:   
https://chatgpt.com/













