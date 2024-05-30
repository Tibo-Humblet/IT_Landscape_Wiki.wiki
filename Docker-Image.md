Wat is een Docker Image?
Een Docker image is een lichtgewicht, zelfstandig, uitvoerbaar pakket dat alles bevat wat nodig is om een stuk software uit te voeren. Dit omvat de code, runtime, bibliotheken, omgevingsvariabelen en configuratiebestanden. Docker images worden gebruikt om containers te maken, die geïsoleerde omgevingen zijn waarin applicaties draaien.

Belangrijkste Kenmerken van Docker Images
Immutability (Onveranderlijkheid):

Eenmaal gebouwd, kan een Docker image niet meer worden gewijzigd. Dit zorgt voor consistentie en betrouwbaarheid in de ontwikkel- en productieomgeving.
Laaggebaseerd Systeem:

Docker images bestaan uit een reeks lagen. Elke laag vertegenwoordigt een stap in het Dockerfile, en nieuwe lagen worden bovenop eerdere lagen toegevoegd. Dit maakt het proces van het bouwen van images efficiënt, omdat lagen kunnen worden hergebruikt tussen verschillende images.
Portability (Draagbaarheid):

Docker images zijn platformonafhankelijk. Een image die op een ontwikkelmachine werkt, zal ook werken op een productieomgeving, zolang Docker geïnstalleerd is.
Hoe werkt een Docker Image?
Een Docker image wordt opgebouwd uit een Dockerfile. Een Dockerfile bevat een reeks instructies die de bouw van een image specificeren. Elke instructie in de Dockerfile creëert een nieuwe laag in de image. Hier is hoe het proces werkt:

Schrijf een Dockerfile: Definieer in een tekstbestand wat je nodig hebt voor je applicatie, zoals de basisimage, geïnstalleerde software, en kopieerbare bestanden.

Bouw de Image: Gebruik het docker build commando om de image te bouwen uit de Dockerfile. Elke instructie in de Dockerfile wordt vertaald naar een laag in de uiteindelijke image.

Opslag en Distributie: Docker images kunnen worden opgeslagen in een Docker registry zoals Docker Hub, zodat ze gemakkelijk gedeeld en gedistribueerd kunnen worden.

Voorbeeld van een Docker Image
Stel dat je een eenvoudige webapplicatie hebt geschreven in Python met Flask. Je Dockerfile zou er als volgt uit kunnen zien:

dockerfile
Code kopiëren
`Gebruik een officiële Python runtime als basisimage`
`FROM python:3.8-slim`

`Stel de werkdirectory in in de container`
`WORKDIR /app`

`Kopieer de vereistenbestand naar de werkdirectory`
`COPY requirements.txt ./`

`Installeer de Python afhankelijkheden`
`RUN pip install --no-cache-dir -r requirements.txt`

`Kopieer de rest van de applicatiecode naar de werkdirectory`
`COPY . .`

`Geef aan welke poort de container luistert`
`EXPOSE 5000`

`Definieer de omgevingsvariabele`
`ENV FLASK_ENV=production`

`Geef het commando om de applicatie te starten`
`CMD ["python", "app.py"]`
Bouwen van de Docker Image
Met de Dockerfile in dezelfde directory, kun je de Docker image bouwen met het volgende commando:

bash
Code kopiëren
docker build -t mijnapp:latest .
Hierdoor wordt een nieuwe Docker image genaamd mijnapp met de tag latest gemaakt.

Runnen van een Container uit de Docker Image
Eenmaal de image gebouwd, kun je een container starten met:

bash
Code kopiëren
docker run -p 5000:5000 mijnapp:latest
Dit commando start een container die de webapplicatie draait en bindt poort 5000 van de host naar poort 5000 van de container.