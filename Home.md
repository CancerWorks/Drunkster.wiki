# Johdanto

Drunkster on ohjelma, joka mahdollistaa erilaisten drinkkeihin tulevien aineiden ja drinkkien ohjeiden kirjaamisen tietokantaan. Voit valita kirjatuista aineista, ne joita sinulta löytyy kotoa. Jos näistä aineksista on mahdollista tehdä tietokannasta löytyvä drinkki, ohjelma listaa mahdolliset drinkit selattavaksi teko-ohjeineen.

+ Työpöytäsovellus
+ Swing GUI
+ MySQL tietokanta
+ JDBC-yhteys
+ MVC-malli
+ Datasidonnaiset-käyttöliittymäkomponentit
+ Yksikkötestit

# Käyttöliittymä

![](https://github.com/CancerWorks/Drunkster/blob/master/drunkster%20gui2.JPG) ![](https://github.com/CancerWorks/Drunkster/blob/master/drunkster%20gui1.JPG)

# Tietokanta

Tietokantana käytettiin JAMKIN puolesta opiskelijoille tarjottua MySQL-tietokantaa. Sisältää vain kaksi taulua. Luotiin aluksi relaatiotietokantojen perspektiivistä well-formediksi. Ainekset olivat erikseen, joihin oli linkattuna Tyyppi taulu viiteavaimella, jolloin joka Aineksella oli oma tyyppi. Drinkit taulusta puolestaan kaikki viisi ainesta olivat viitteitä Ainestaulun aineksiin. Tämä relaatiomalli aiheutti kuitenkin epäedullisia rakenteita ja tarpeettoman monimutkaisia kyselylauseita. Tämä monimutkaisuus ei tuonut mitään lisäarvoa projektiin, joten tietokanta uudelleenrakennettiin kyselyjen ja koodin toiminnallisuuden puolesta yksinkertaisemmaksi. Taulut eivät viittaa toisiinsa kannassa, mutta koodi vertaa aineksia drinkit-taulussa, aineisiin aines-taulussa merkkijonoina. 

![tietokantamalli](https://github.com/CancerWorks/Drunkster/blob/master/uusitietokantamalli.JPG) 

# Luokkakaavio

# Käyttötapauskaavio

![käyttötapauskaavio](https://github.com/CancerWorks/Drunkster/blob/master/drunkster_use_case.png)
