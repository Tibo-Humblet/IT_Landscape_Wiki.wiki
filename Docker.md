# 1. Wat is Docker

Docker is een software dat wordt gebruikt voor het maken en runnen van applicaties op een snelle en veilige manier.
Ook is het gemakkelijk om met Docker jouw applicaties te delen met anderen, 
waardoor het gemakkelijk is om in team aan projecten te werken. Dit kom vooral omdat de software en code die je nodig hebt om je applicatie te runnen niet moet geïnstalleerd staan op je pc. 
Docker runt in een eigen werkomgeving die zorgt dat je alle tools die je nodig heb aanwezig zijn.
Met de functies die Docker heeft moet je vooral niet denken dat Docker een VM (virtual machine) is. Docker gebruikt namelijk nog altijd de operating system van de host machine. Docker kan je gebruiken aan de hand van een terminal of via de desktop app.

![Screenshot 2024-05-30 152720](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/70ed7603-9eca-4de3-9150-dd03765c3a40)

# 2. Docker installatie

Docker installeren is vrij simpel volg deze simpele stappen:

   1. Ga naar de Docker website. ([Docker install](https://docs.docker.com/engine/install/))
   2. Download de juiste versie voor jouw operating systeem.
   3. Installeer nu het gedownloade file. 
   4 Volg de installatie stappen van Docker. je gaat ook een account moeten aanmaken.
   5. Als alles afgerond is kan je Docker opstarten en beginnen.
   6. Controleer ook zeker of het wel degelijk geinstalleerd is via de terminal of CMD.
   7. Type in je terminal `docker -v`. Via dit commando ga je de versie controlleren van je docker. als alles goed is zo de versie tevoorschijn moeten 
      komen. 
   
   
![Screenshot 2024-05-30 211756](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/a931db3f-5497-4ed3-81e6-3940ccbb4cf0)

   8. Als Dat inorde is kan je zonder problemen de docker desktop opstarten. En kan zo je dit scherm moeten krijgen.
   
   
![Screenshot 2024-05-30 212412](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/assets/161525601/3c3dcdfd-c35d-4a53-bfd0-bee2c233a7e5)

# 3. Hoe werkt Docker

Docker werkt aan de hand van 3 simpele principes: 

1. Dockerfile
   - De file wordt gebruikt om een image te maken van je applicatie. In de file staat een reeks van instructies die er voor zorgen dat de image alle services die nodig zijn mee worden gegeven. (bv node.js, PHP, operating systeem, juiste versie van software, database, ..).
   - [Hier](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/wiki/Docker-File) vind je een meer gedetailleerde uitleg

2. Images
   - Een image is een template (blueprint) van de applicatie. De image zorgt ervoor dat alle tools aanwezig zijn om een container te maken en zorgt ervoor dat alle libraries aanwezig zijn voor dat je applicatie alles heeft om te runnen.
   - [Hier](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/wiki/Docker-Image) vind je een gedetailleerde uitleg

3. Containers
   - Een container is een omgeving die gemaakt wordt waarin je applicatie kan runnen. De container is een geen virtuele machine, waardoor dat de container nog altijd je eigen host machine gebruikt, waaronder dus ook dezelfde operating system en componenten.
   - [Hier](https://github.com/Tibo-Humblet/IT_Landscape_Wiki/wiki/Docker-Container) vind je een gedetailleerde uitleg van containers terug

Maar er is nog meer beschikbaar met Docker bv bij complexe applicaties kan het zijn dat je meerdere containers nodig hebt die samen moeten runnen. en dus moeten communiceren met elkaar. (bv als je applicatie een database nodig heeft.) één container bevat dan de applicatie en de andere een database. Maar hoe laat je dan de containers communiceren dit kan op verschillende manieren.

1. Docker netwerk
   - je kan een eigen netwerk aanmaken en dus dan meerdere containers laten connecteren op dat netwerk waardoor de containers via netwerk communiceren. dit is een goede oplossing maar niet de handigste omdat je dan elke container ook apart moet opstarten. 

2. Docker compose
   - Via compose is heb je geen netwerk nodig voor te communiceren met containers. Dit word gedaan door een composefile aan te maken deze file zorgt ervoor dat communiceren heel gemakkelijk is. Je moet dan ook niet elke container apart opstarten. De containers worden dan met een commando allemaal samen opgestart via de file.

Nu we onze containers kunnen connecteren en onze applicatie kunt. Moeten we ook onze data ergens opslaan. zodat als je applicatie update en een nieuwe image maakt je data niet verloren gaat. Dit kan via Docker volume.

- Docker Volume
   - Met volumes kan je data van containers opslaan en delen met elke container. deze data word lokaal opgeslagen op je hard drive. 

Nu dat je weet hoe Docker werkt zo het ook handig kunnen zijn voor je applicaties te delen met anderen. Hiervoor heeft Docker ook een oplossing.
Namelijk Docker Hub. Hiermee kun je je Images publiceren dat ze voor elke gebruiker beschikbaar zijn. En via de containers is het dan heel gemakkelijk voor anderen voor de applicatie te runnen.

# 4. Docker Commands

Met Docker kan je alles doen via commandos hier zijn al heel wat die je zeker gaat moeten gebruiken. maar als je zeker wilt zijn dat alles goed gaat en alles wat je aan het typen bent en uitvoeren bent gewerkt heeft. Is er altijd de Docker Desktop. in de applicatie kan je al jouw images en containers zien, starten, stoppen, volumes maken en netwerken maken. hier zijn alvast wat commandos opgelijst.

1. **Docker run**
   - Hiermee kun je van een image een container maken. 
     > `docker run IMAGE NAME`

2. **Docker stop** 
   - Hiermee stop je de container
     > `docker stop`

3. **Docker ps**
   - Hiermee krijg je een lijst van al de containers die runnen.
     > `docker ps --all`

4. **Docker netwerk**
   - Je krijgt een lijst van al je gemaakte netwerken.
     > `docker network ls`
   - Om een netwerk te maken.
     > `docker network create CHOOSE_NAME`

5. **Docker volume**
   - om een volume aan te maken.
     > `docker volume create CHOOSE_NAME`

 





