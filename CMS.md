# 1. Gekozen CMS

Als CMS heb ik Joomla gekozen. Deze keuze is door dat ik al eerder van Joomla had gehoord. Maar heb nog nooit de kans ge had om het te proberen. Ook na wat opzoekwerk van verschillende CMS systems had ik het gevoel dat Joomle persoonlijk de beste keuze voor mij was. Dit komt omdat Joomla ook werk met PHP. En ik heb in het verleden een opleiding gedaan van PHP/MySQL. Dus mijn keuze was vrij snel gemaakt.
Joomla wordt gebruikt in bekende wesites zoals ebay en denk ook zelf door wat websites van de overheid van België.

![Screenshot 2024-05-30 162756](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/616fa47d-6243-4e83-844b-ecde87b8e72f)

Maar wat is een CMS eigenlijk? 

Een CMS, of Content Management System, is een softwaretoepassing die wordt gebruikt om digitale inhoud te maken, te beheren en te bewerken. Het maakt het voor gebruikers mogelijk om zonder diepgaande technische kennis websites te bouwen en te onderhouden. Hier zijn enkele kernaspecten van een CMS:

Gebruiksvriendelijkheid: CMS'en zijn ontworpen om intuïtief te zijn, zodat ook mensen zonder programmeerkennis eenvoudig content kunnen toevoegen en aanpassen.

Templates en Thema's: De meeste CMS'en bieden een verscheidenheid aan kant-en-klare templates en thema's, zodat gebruikers snel een professionele uitstraling aan hun website kunnen geven zonder zelf designwerk te hoeven doen.

Contentbeheer: Een CMS maakt het eenvoudig om verschillende soorten content (zoals tekst, afbeeldingen, video's) te organiseren en te beheren. Dit kan vaak door middel van een grafische interface die lijkt op een tekstverwerker.

Plug-ins en Extensies: CMS'en bieden vaak uitbreidbare functionaliteit via plug-ins of extensies. Dit kunnen extra functies zijn zoals SEO-tools, e-commerce mogelijkheden, contactformulieren, etc.


# 2. Opstarten Joomla in Docker

Voor het opstarten van de De Docker container heb ik 2 images van Docker gebruikt. En de documentatie voor het op te zetten heb ik gevonden op de website van Docker. Maar voor kleine probleempjes heb ik het gwn op YouTube opgezocht.

**Gebruikte Images:**
- Joomla image
   - Voor de Joomla applicatie zelf.
- Mysql image
   - Voor de database van de CMS.

**Opstarten CMS**

1. Image pullen van Joomla
   - `docker pull joomla`

2. Image pullen van mysql
   - `docker pull mysql`

3. Netwerk maken 
   - `docker network create joomlaNetwork`

4. Volume maken voor het opslaan van de database data.
   - `docker volume create mysqlJoomlaData`

5. Opstarten van de container met het gebruik van het gemaakte netwerk en sql data volume. 
   - container naam: joomladb
   - volume locatie: mysqlJoomlaData:/var/lib/mysql
   - netwerk: joomlaNetwork
   - database ROOT wachtwoord: tibo1234
   - database account name: joomla
   - database account wachtwoord: tibo1234
   - database name: joomla
   - `docker run -d --name joomladb  -v mysqlJoomlaData:/var/lib/mysql --network joomlaNetwork -e "MYSQL_ROOT_PASSWORD=tibo1234" -e MYSQL_USER=joomla -e "MYSQL_PASSWORD=tibo1234" -e "MYSQL_DATABASE=joomla" mysql`

6. volume maken voor de data op te slaan van Joomla
   - `docker volume create joomlaData`

7. opstarten van joomla container met het gemaakte netwerk en joomla data volume
   - container naam: joomla
   - gestart op poort: 80:80
   - locatie van volume: joomlaData:/var/www/html
   - netwerk: joomlaNetwerk
   - host van de database: joomladb (containernaam van de database)
   - database user: joomla
   - database wachtwoord: tibo1234
   - `docker run -d --name joomla -p 80:80 -v joomlaData:/var/www/html --network joomlaNetwork -e JOOMLA_DB_HOST=joomladb -e JOOMLA_DB_USER=joomla -e JOOMLA_DB_PASSWORD=tibo1234
 joomla`

8. open je localhost en ga naar poort 80:80
   - maak een joomla account aan.
   - inloggen van database.

9. stoppen van containers 
   - `docker container stop joomla`
   - `docker container stop joomladb`

10. terug starten van containers
    - `docker container start joomla`
    - `docker container start joomladb`

# 3. Joomla Application 

Start je joomla en mysql container op in docker en ga naar je localhost. Als PORT gebruik je de poort dat staat lang je joomla container. op je gaat gewoon op de app en start via daar de localhost op.

1. Website aanmaken
   - Vul de naam in van je website. Druk dan op aanmaken  (THtech)
   - Voor de supergebruiker voor je je echte naam in (Tibo Humblet)
   - Vul dan je username in (TH)
   - Kies dan een wachtwoord (OpdrachtITLandscape)
   - Vul dan je email in (tibo.humblet@student.ucll.be)
   - Druk dan op database verbinding instellen.
   - Selecteer het database type (MySQLi)
   - Vul de hostnaam in (joomladb)
   - Vul de gebruikersnaam in (joomla)
   - Vul Het wachtwoord van MySql (tibo1234)
   - Vul de database naam in (joomla)

Als alles correct is ingevuld gaat joomla alles installeren en dan krijg je het start scherm. Voor je website te openen of te beheren.


# 4. Joomla Interface

Voor aan je website te beginnen zorg je eerst dat je Docker containers runnen. Daarna kan je navigeren naar je localhost. zorg dat je naar de juiste port gaat. 
Nu kom je terecht op je 'Home' pagina van je Joomla website. Voor je website te beheren en aan te passen, Moet je in je url naar localhost/administration gaan. Dan ga je normaal een inlog scherm krijgen van Joomla. Als je eenmaal aangemeld bent kan je avontuur beginnen. 
! voor trug te gaan naar de website zelf klik je gewoon rechts boven op de naar van jouw website.

**Home Dashboard Joomla**

![Screenshot 2024-05-29 214313](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/caa3a944-e3e9-4098-9e0f-40c33fd76b39)

Er staan dus veel knopjes maar de knoppen dat we het vaakst gaan gebruiken staan mooi opgelijst aan de rechterkant van het scherm. Onder de titel Joomla! zie je het menu staan. hiermee ga je de website customizen. 

** Joomla Menu**

![Screenshot 2024-05-29 215222](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/9d1eea28-3565-4994-98a4-53c6d36383e5)

In het menu zie je dus verschillende zaken staan maar waarvoor dienen ze.

1. **Home dashboard**
   - Hiermee ga je terug naar de start pagina (waar je je nu bevind).
2. **content**
   - Hier staan De verschillende content types dat je kunt hebben/maken op je pagina. 
   - Je kan er ook zelf nieuwe maken.
   - in de content staan ook de modules. hiermee kun je dan zelf modules aanmaken, waaronder dus ook nieuwe content types.
3. **Menus**
   - Hier vind je de pagina's terug die ja aangemaakt heb. 
   - menus worden eigenlijk dus gezien als de verschillende pagina's
4. **Componets**
   - Dit zijn eigenlijk de extensies van joomla. deze kun je gebruiken voor allerlei zaken, bv het maken van banners.
   - Je kan er altijd nieuwe bijmaken, bij installeren. 
5. **Users**
   - Hier kan je alles regelen van rollen tot nieuwe users aanmaken tot de toegang van gebruikers en meer.
6. **Systeem**
   - Hier kan je van alles terug vinden. 
   - Je taal aanpassen
   - installaties beheren
   - Templates beheren installeren
   - cash settings van de site
   - extenties 
   - Plugins
   - ETC
7. **Help**
   - Dit kan je raadplegen bij problemen
   - of voor info te krijgen gewoon

# 5. Website bouwen.

In Joomla start je met een website die gebruikt maakt van een standaard template(cassatopia). Dit is de default van Jommla maar dit kun je aanpassen naar andere templates via Het systeem menu Via daar kan je naar templates gaan en andere downloaden/kopen. maar voor het simpel te houden ga ik gewoon de default gebruiken, dit is al meer als genoeg voor Joomla te leren. 

1. Een Nieuwe pagina toevoegen/maken

   - Ga links van je scherm naar de menus pagina. 
   - Je klikt dan op main menu tab.
   - Dan staat er bovenaan een groene knop 'new' hiermee voeg je een pagina toe.

![Screenshot 2024-06-05 201104](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/aa9032ed-3d6d-46f4-996e-bca74de73b70)

   - Daarna kom je terecht op deze pagina hier kan je de pagina creeren opties aanpassen van de pagina Je kan instellen wie de pagina kan zien wie de pagina mag aanpassen etc. 

![Screenshot 2024-06-05 203117](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/ef2bed50-8f23-446e-8255-6f1f4b8409a8)

   - Voor Een artickel of blog of etc op de pagina te zetten. Druk je met menu-item type op select en hier kan je kizen tussen een lijst van zaken.

![Screenshot 2024-06-05 203839](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/bf80a2bd-277f-401b-a7ac-f27ea8904a77)

![Screenshot 2024-06-05 204001](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/54b1df95-862b-4464-8459-f268747a5c92)

   - Voor een simpele pagina te maken kies je dan gewoon voor een single artickel. en dan krijg je een text editor waar je content kunt in schrijven voor op die pagina. 

![Screenshot 2024-05-23 161604](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/e0a63243-70d0-485a-8145-9a7e3c7a3945)

   - klik dan gewoon overal op save en bekijk je pagina of alles er mooi opstaat. 

2. css op de pagina aanpassen.

Joomla werkt dus met templates je kan er vinden op internet en kopen of gratis verkrijgen. Of je kan ook custom templates maken. maar voor nu ga ik gewoon de css aanpassen op de defaut template van Joomla. Voor dit te doen gaan we de css van de template overschrijven met onze eigen CSS. Dit doe je door een nieuwe CSS aan te maken in de template folder. in de file kan je dan je eigen css schrijven. Voor de Class namen te vinden voor aanpassingen te doen op de pagina kun je gewoon via de browser inpector vinden. 

3. De css file aanmaken.

Klik lang de zijkant in de menu op Systeem. dan krijg je deze pagina te zien.

![Screenshot 2024-06-05 211012](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/7a1b69c4-a2c8-4758-a725-ad4a47173871)

Klik dan onder Templates op Site teplates. 

![Screenshot 2024-06-05 210954](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/fdc3f24b-2664-46fc-b66a-d9c5e209fb15)

Als je op de pagina bent kan je op de default template klikken. Hier onder zie je welke. 

![Screenshot 2024-06-05 211423](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/0b7aa588-609e-47ed-b19a-296ee1820333)

Hier op deze pagina kan je files toevoegen aan de templates wij gaan een css file toevoegen. Klik bovenaan op New File. 

![Screenshot 2024-06-05 211441](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/e009aab8-d79f-4044-858d-2a917250755a)

Als je op niew file het geklikt komt er een promp voor een file toe te voegen kies een file name. En dan als file type kies je CSS. Druk dan op create. 

![Screenshot 2024-06-05 211512](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/12866d69-96df-4075-9d4a-597acc3a11d5)

Dan kan je de file terug vinden aan de linkerkant van het scherm en als je de css file opendoed krijg je een editor en hier kan je je eigen css voor de template toevoegen. 

![Screenshot 2024-06-05 211525](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/26ec5b29-6a4d-4612-b3d0-bff17dc852e9)

![Screenshot 2024-06-05 211536](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/bc2279a9-310d-4f68-94f9-1c1caa2d20b7)

Voor De class namen te krijgen van de elementen ga je op je website in de Dev inspect. en daar kan je de namen terug vinden. 

![Screenshot 2024-06-05 213731](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/ec215d0d-a6b4-494f-a02c-169c449f8229)

# 6. Hoe Mijn pagina er uit ziet.

De pagina is vrij basic maar alle info die nodig is staat er in en alles functioneerd ook. Voor een veel mooiere en ingewikkeldere website te maken ga je eigenlijk veel zaken moeten doen in joomla maar dit is de basic versie van een cv pagina en al een goeie opdracht voor de CMS te leren gebruiken.

![Screenshot 2024-06-06 150829](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/fb856052-79e5-45ff-aa6d-8e7e255e9baa)

![Screenshot 2024-06-06 150846](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/44367235-5574-4158-bd08-01f47ff8b739)

![Screenshot 2024-06-06 150906](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/a78da5d5-38d5-45d9-af41-2bb7869f7f75)

![Screenshot 2024-06-06 150935](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/5662aa63-2129-4ebf-bc24-4d51847165b3)










