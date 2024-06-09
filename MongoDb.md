# 1. Wat is het

MongoDB is een veelgebruikte, open-source NoSQL-database die bekend staat om zijn flexibiliteit, schaalbaarheid en prestaties. Het slaat gegevens op in een JSON-achtig formaat (BSON), vereist geen vooraf gedefinieerd schema. Het is populair onder ontwikkelaars vanwege zijn gebruiksvriendelijkheid en brede toepassingsmogelijkheden zoals:

   - Bij CMS Systemen (content manegement systems)

      - MongoDB's flexibele schema maakt het eenvoudig om verschillende soorten content te beheren, zoals artikelen, blogs, video's en afbeeldingen.
        Voorbeelden: WordPress, Drupal. 
   
   - Gaming

      - Games genereren vaak enorme hoeveelheden gebruikersgegevens, scoreborden, en in-game transacties die flexibel en schaalbaar moeten worden 
        beheerd. Voorbeelden: Multiplayer online games, mobiele games.

   - Financiele Diensten
      - Voor financiële transacties en klantgegevens biedt MongoDB een robuuste en flexibele oplossing die schaalbaar is om grote volumes aan gegevens te 
        verwerken. Voorbeelden: Banken, verzekeringsmaatschappijen.

Zoals eerder gezegd de database werkt met NoSQL. Maar wat is dat precies. NoSQL (Not Only SQL) verwijst naar een breed scala aan databasesystemen die ontworpen zijn om verschillende soorten gegevensmodellen te ondersteunen en niet beperkt zijn tot de traditionele relationele database (SQL) aanpak. NoSQL-databases zijn een waardevolle tool voor specifieke gebruiksscenario's waar traditionele relationele databases mogelijk niet de beste optie zijn, vooral als het gaat om schaalbaarheid en het omgaan met verschillende gegevensstructuren.

   - Voordelen 
      - Flexibiliteit: Geschikt voor ongestructureerde en semi-gestructureerde gegevens.
      - Schaalbaarheid: Eenvoudig schaalbaar over meerdere servers.
      - Prestaties: Optimaal voor hoge lees- en schrijfsnelheden.
      - Gevarieerd Gebruik: Geschikt voor verschillende toepassingen zoals big data, real-time web apps, en meer.

   - Nadelen
      - Complexiteit: Kan ingewikkelder zijn om te beheren en af te stemmen dan traditionele relationele databases.
      - Consistentiemodellen: Vaak minder strikt in gegevensconsistentie, wat problemen kan veroorzaken in toepassingen die sterke consistentie vereisen.
      - Beperkte ondersteuning voor transacties: Niet alle NoSQL-databases ondersteunen complexe transacties zoals relationele databases.

Als je de geschiedenis wilt weten van mongoDb hoe wanner waarom en wie het gemaakt heeft dan kan je dat [Hier](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/wiki/MongoDb-Geschiedenis) terugvinden 

# 2. Hoe start je een MongoDb database in Docker.

   - **Tip!** Voor het opzetten/beheren van de database kan het handig zijn voor ook gebruik te maken van [Mongo-express](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/wiki/Mongo%E2%80%90express). Dit maakt het meer user friendly voor de database te managen.

   1. Folder aanmaken:
      - Maak een nieuwe folder aan. Geef de folder een naam naar keuze.
      - Open dan de folder in een text-editor naar keuze, bv visual studio code.

   2. Aanmaken Docker compose file.
      - Maak een nieuw file aan in de folder. 
      - Noem deze file '**docker-compose.yml**'.
      - In de file komt de code voor het aanmaken van de twee containers, (mongoDb, Mongo Express). En voor het opzetten van de database, (zoals te login gegevens en de versie van mongo, ook op welke ports het gaat kunnen op je localhost, etc).

   3. Gegevens voor in de comopse file.

      ![Screenshot 2024-05-23 220558](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/960e3221-6870-4231-ac95-414cfa0c3956)

      - Wat is Wat
         - version: De naam zegt het zelf de versie van docker-compose.
         - SERVECES: Hier in komt alle data terecht die je nodig heb voor de containers te maken.
         - MONGO: Hier in komt de info voor de Mongodb container.
         - IMAGE: De naam van de image en de versie die je wilt pullen.
         - ports: De port waarop de database gaat runnen.
         - Volumes: De plaats waar je de data gaat opslaan van je Mongo container.
         - MONGO-express: Hier komt de info voor de express container.
         - IMAGE: De naam van de image en de versie die je wilt pullen.
         - ports: De port waarop het gaat runnen.
         - ENVIORMENT: Hier komt de data die je nodig hebt voor in dit geval in te loggen tot je database.
         - ME_CONFIG_BASICAUTH_USERNAME: De username die je wilt instellen voor in te loggen tot je database.
         - ME_CONFIG_BASICAUTH_PASSWORD: Het passwoord die je wilt gebruiken voor in te loggen.

   4. De Docker compose file runnen.
      - De volgende stap is de file runnen. 
      - als eerst ga je een terminal openen. dit kan via vscode of gewoon een terminal via de pc zelf.
      - navigeer naar de folder waar je docker compose file in zit. (via de terminal kan dat via cd FOLDER_NAME).
      - Dan ga je de file runnen met een commando van Docker. `docker-compose up`.
      - Als alles goed gaat, Dan ga je alle images pullen en gaan de volumes en de containers aangemaakt worden in docker. Ook gaat dit dan de containers automatisch gaan opstarten. 
      - Als er toch fouten zijn, en kan je het niet kunnen. Kijk dan goed alles na in de file. Ook kijken of alle spaties goed zijn. want dit kan ook voor problemen zorgen. 
      - Als je dan in de Docker app gaat kijken ga je zien dat je 2 containers aan het runnen zijn. Ook als je bij volumes gaat kijken ga je zien dat er een volume is aangemaakt voor MongoDb. Waar al je data word opgeslaan.

# 3. Database beheren.

Doordat we ook Mongo express gebruiken kan je gemakkelijk je database beheren via een interface. Dit doe je zo:

   - Open je favorite browser. 
   - Ga naar http://localhost:8082/ (de poort hangt af van welke poort je hebt gekozen/ geschreven hebt in je compose file).
   - Er opend een promt waar je de inlog gegevens gaat moeten ingeven. 
   - in mijn geval is dit: (username, password).
   - Hier kun je je database dan volledig beheren.

![Screenshot 2024-05-23 231216](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/31234c62-bcf8-4ae7-b5b8-464548cc2905)


# 4. Nieuwe database aanmaken

Door de goede interface is het eigenlijk zeer gemakkelijk om een nieuwe database aan te maken. Je vult simpelweg gewoon de naam in van je nieuwe database en drukt op create. Daarna verschijnt de database mooi bovenaan de andere databases. 

![Screenshot 2024-05-30 154537](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/66ae9b36-5bcd-4f49-8795-af1543275cf7)

Hier heb je bijvoorbeeld van een database die nieuw is aangemaakt

![Screenshot 2024-05-30 155101](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/a9641529-2a1c-4a29-b2bb-7565cb0eb811)

# 5. Database bekijken/beheren.

Voor je database te bekijken en te beheren, Voor nieuwe data in te zetten of te verwijderen. kan je gewoon simpel op de grote groene knop VIEW drukken. deze knop brengt jouw naar een ander scherm met alle info van de geselecteerde database.

![Screenshot 2024-05-30 155710](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/2de8e528-944d-4d4b-9027-31218105ea01)

![Screenshot 2024-05-30 160323](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/13795a6c-06e0-4558-8b49-3e2a06bf3ee0)

# 6. Collecties

Een database werkt het meest van de tijd met tabellen waar je data inzet. Bij MongoDb is dit ook net het zelfde alleen zijn het geen tabellen maar noemen ze collecties. in deze collecties kan je data in opslaan.

Een collectie aanmaken is zeer simpel als je op de pagina van de database zit. (Foto van pagina staat in "Database bekijken"). Kan je recht bovenaan een nieuwe collectie naam schrijven. En daarna op create klikken. 

![Screenshot 2024-05-30 161720](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/ab7abba3-7fb7-4ee6-8130-345341971d6b)

# 7. Data in collectie zetten. 

Voor je collectie te beheren, data er in te zetten data te verwijderen, collectie te hernoemen. Klik je ook simpelweg op de grote groene knop VIEW. Dan kom je op deze pagina terecht. 

![Screenshot 2024-05-30 162544](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/a9664bcd-b0fc-4d88-83f4-cce47f122f26)

# 8. Back-up

Het maken van een back-up van een MongoDB-database is essentieel voor de veiligheid van gegevens en het herstellen van gegevens in geval van nood. Hier is een algemene handleiding over hoe je een back-up kunt maken:

   1. Gebruik mongodump: MongoDB biedt een tool genaamd mongodump waarmee je binaire exports kunt maken van de inhoud van een database. Je kunt het 
      uitvoeren vanaf de commandoregel. Bijvoorbeeld:
      `mongodump --host jouw_host --port jouw_poort --username jouw_gebruikersnaam --password jouw_wachtwoord --out /pad/naar/back-up/directory`

   2. Overweeg opties: Je kunt verschillende opties opgeven met mongodump, zoals --gzip om de uitvoer te comprimeren, --authenticationDatabase om de 
      authenticatiedatabase te specificeren, en meer. Raadpleeg de MongoDB-documentatie voor gedetailleerde opties.

   3. Back-up frequentie: Beslis over de frequentie van je back-ups op basis van de volatiliteit en het belang van je gegevens. Je kunt ervoor kiezen om 
      regelmatig back-ups te plannen, zoals dagelijks of wekelijks.

   4. Opslagoverwegingen: Zorg ervoor dat je voldoende opslagruimte hebt voor je back-ups. Je wilt misschien ook offsite back-ups overwegen voor 
      rampherstel.

   5. Automatiseer back-ups: Automatiseer het back-upproces met behulp van cron jobs (op Linux) of Taakplanner (op Windows) om consistentie en 
      betrouwbaarheid te waarborgen.

   6. Test back-ups: Test je back-ups periodiek door ze te herstellen om te controleren of ze geldig zijn en kunnen worden gebruikt voor herstel indien 
      nodig.

   7. Monitoring: Houd je back-upproces in de gaten om ervoor te zorgen dat het soepel verloopt en dat back-ups succesvol worden gemaakt.






