# Sisällysluettelo

# Tietoa tekijöistä

# Sovelluksen yleiskuvaus
Sivusta kuvattu avaruusräiskintäpeli.

Ominaisuudet: 
* Eri vaikeusasteet (casual, hardcore, nightmare)
* Eri näyttötilat
* Tavaraluettelo ja kauppa
* Co-op

Sisältää:
* Erityyppisiä vihollisia
* Erityyppisiä aseita
* Powerups, upgrades, collectibles yms.

# Kenelle sovellus on suunnattu, kohdeyleisö
3-30 vuotiaat lapset, casual- ja hardcorepelaajat. Alustana Windows 10.

# Käyttöympäristö ja käytetyt teknologiat

* C#
* UWP
* XAML
* MonoGame

# Rakennekaavio
![Luokkakaavio](https://github.com/VilRan/SpaceShooter/blob/master/Documentation/ClassDiagram%20v0.1.1.PNG?raw=true)

## SpaceShooterGame
Pelin pääluokka, joka sisältää (käyttöliittymää lukuunottamatta) kaiken peliin kuuluvan sisällään. Se luodaan kerran ohjelman suorituksen alussa ja sitä käytetään sen loppuun asti. Periytyy MonoGamen Game-luokasta.

## AssetManager
Pitää tallessa viittaukset pelin käyttämiin assetteihin, kuten tekstuureihin ja LevelBlueprintteihin. Säilyy koko ohjelman suorituksen ajan.

## LevelBlueprint
Ohjaa Level-luokan toimintaa tiedoilla, jotka eivät muutu pelin aikana.

## Session
Luodaan kun pelaaja aloittaa uuden pelin. Sisältää kaikki kenttien välillä säilyvät tiedot kuten pistemäärän ja pelaajien tiedot. Sisältää lisäksi aktiivisen kentän. Tämän luokan sisältö tallennetaan kun peli tallentuu.

## Player
Session-luokan palvelija, joka pitää yllä yksittäisten pelaajien tietoja.

## Level
Näyttämö, jolla pelin pääesitys tapahtuu. Sisältää listat esiintyjistä (DynamicObject) sekä lavasteista (Particle.)

## GameObject
Abstrakti luokka, joka sisältää pelissä näytöllä liikkuvien olioiden perusominaisuuksia, kuten paikka, nopeus ja tekstuuri.

## DynamicObject
Toinen abstrakti luokka, joka lisää törmäystarkistuksen GameObject-luokan toimintoihin.

## PlayerShip, Bullet, Asteroid
Konkreettisia esimerkkejä DynamicObject-luokasta. Niissä määritellään tarkat ominaisuudet ja käyttäytyminen pelimaailmassa. PlayerShip esimerkiksi reagoi pelaajan syötteeseen ja asteroidit lentävät suoraan johonkin suuntaan.

## Weapon, Machinegun
Weapon on abstakti luokka joka määrittää pelaajan (ja ehkä joidenkin vihollisten) aseille yhteisen käyttäytymisen. Machinegun-luokka on luokan ensimmäinen konkreettinen toteutus.

## Particle
Kevyt ja "tyhmä" olio, jota päivitetään vain piirto-syklin aikana. Käytetään erikoistehosteissa eikä vaikuta suoraan pelimekaniikkoihin.


# Työnjako
| Viikko | Tehtävä | Suun (h) | Tote (h) | Vastuu |
| ------ | ------- | -------- | -------- | ------ |
| 8 | Ryhmä ja aihe | | 1 | Kaikki |
| 10 | Suunnitelma, aloitus | | 3,5 | Kaikki |
| 10 | Prototyyppi | | 4 | Ville |
| 10 | UML ja luokat | 2 | 3 | Ville/Kaikki |
| 11 | Mockups | | 1,5 | Kari |
| 11 | Pelisuunnittelu | | 2 | Miska/Kaikki |
| 11 | Pelimoottori | | 1 | Ville |
| 12 | Esitelmä valmiiksi | | 1,5 | Miska |
| 12 | Suunnitelma valmiiksi | | 1 | Kari |
| 14 | Prototyyppi 2 | | | Kaikki |
| ? | Alustavat grafiikat | | | Miska |
| ? | Äänet | | | Kaikki |
| ? | Musiikki | | | Ville/Miska |
| ? | Päävalikko/Uusi peli | | | Kari |
| ? | Asetukset/Highscore | | | Miska |
| ? | Tavaraluettelo/Kauppa | | | Ville |


Työaikasuunnitelma (mitä aiotaan tehdään ja minä päivänä/viikkona, suunnitellut resurssit), kerää toteuma päivittäin/viikottain, esitä suunnitelmassa muutama tuleva viikko. Pohdi kuitenkin kokonaisuutta.

# Näyttösuunnitelmat, mockups (sisällytä raporttiin ja kerro näytöistä).

Pelin käyttöliittymä 

![](https://github.com/VilRan/SpaceShooter/blob/master/Documentation/SpaceShooterGame.png)

Päävalikko 

![](https://github.com/VilRan/SpaceShooter/blob/master/Documentation/SpaceShooterMainMenu.png) 

Options-valikko 

![](https://github.com/VilRan/SpaceShooter/blob/master/Documentation/SpaceShooterOptions.png) 

Uuden pelin valikko 

![](https://github.com/VilRan/SpaceShooter/blob/master/Documentation/SpaceShooterNewGame.png) 

Highscore-valikko 

![](https://github.com/VilRan/SpaceShooter/blob/master/Documentation/SpaceShooterHighScore.png) 

Kauppavalikko 

![](https://github.com/VilRan/SpaceShooter/blob/master/Documentation/SpaceShooterShop.png) 
