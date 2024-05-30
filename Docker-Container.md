Een Docker container is een lichtgewicht, draagbare, en zelfvoorzienende omgeving die alle benodigde software bevat om een applicatie te draaien. Containers bieden een manier om applicaties en hun afhankelijkheden te isoleren van het onderliggende systeem en van andere applicaties, waardoor consistentie en betrouwbaarheid worden gegarandeerd bij het uitrollen naar verschillende omgevingen.

Belangrijkste Kenmerken van Docker Containers
Isolatie:

Containers draaien geïsoleerd van elkaar en van het host-besturingssysteem, wat betekent dat ze hun eigen CPU, geheugen, I/O, en netwerkbronnen hebben.
Dit zorgt ervoor dat een probleem in één container geen invloed heeft op andere containers.
Draagbaarheid:

Omdat containers alle benodigde componenten bevatten om de applicatie uit te voeren, kunnen ze gemakkelijk van de ene omgeving naar de andere worden verplaatst (bijvoorbeeld van ontwikkelomgeving naar productie).
Efficiëntie:

Containers delen de kernel van het host-besturingssysteem, waardoor ze veel minder overhead hebben dan traditionele virtual machines (VM's).
Snelle Opstarttijd:

Containers kunnen in enkele seconden worden gestart, in tegenstelling tot VM's die minuten kunnen duren om volledig op te starten.
Hoe Werkt een Docker Container?
Een Docker container wordt gemaakt uit een Docker image. Een Docker image bevat alle bestanden, configuraties, en afhankelijkheden die nodig zijn om een applicatie uit te voeren. Hier is hoe het proces werkt:

Maak een Docker Image: Bouw een image met behulp van een Dockerfile, waarin je de basisimage, afhankelijkheden en configuraties definieert.

Start een Container: Gebruik het docker run commando om een container te starten van de image. Dit maakt een instantie van de image die draait als een zelfstandig proces op de host-machine.