# 1. Wat is het

MongoDB is een veelgebruikte, open-source NoSQL-database die bekend staat om zijn flexibiliteit, schaalbaarheid en prestaties. Het slaat gegevens op in een JSON-achtig formaat (BSON), vereist geen vooraf gedefinieerd schema. Het is populair onder ontwikkelaars vanwege zijn gebruiksvriendelijkheid en brede toepassingsmogelijkheden.

# 2. Hoe start je een MongoDb database in Docker.

   - **Tip!** Voor het opzetten/beheren van de database kan het handig zijn voor ook gebruik te maken van Mongo Express. Dit maakt het meer user friendly voor de database te managen.

   1. Folder aanmaken:
      - Maak een nieuwe folder aan. Geef de folder een naam naar keuze.
      - Open dan de folder in een text-editor naar keuze, bv visual studio code.

   2. Aanmaken Docker compose file.
      - Maak een nieuw file aan in de folder. 
      - Noem deze file '**docker-compose.yml**'.
      - In de file komt de code voor het aanmaken van de twee containers, (mongoDb, Mongo Express). En voor het opzetten van de database, (zoals te login gegevens en de versie van mongo, ook op welke ports het gaat kunnen op je localhost, etc).

   3. Gegevens voor in de com0pse file.
       version: '3.8'

services:
  mongo:
    image: 'mongo:latest'
    ports:
      - 27018:27017
    volumes:
      - my-data:/var/lib/mongodb/data

  mongo-express:
    image: 'mongo-express:latest'
    ports:
      - 8082:8081
    environment:
      ME_CONFIG_BASICAUTH_USERNAME: username
      ME_CONFIG_BASICAUTH_PASSWORD: password

volumes:
  my-data:



