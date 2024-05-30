Een Dockerfile is een tekstbestand met instructies om een Docker-image te bouwen. Docker-images zijn lichtgewicht, standalone, uitvoerbare pakketten die alles bevatten wat nodig is om een stukje software uit te voeren, inclusief de code, runtime, bibliotheken en afhankelijkheden. Een Dockerfile beschrijft stap voor stap hoe dit image moet worden gebouwd.

Opbouw van een Dockerfile
Hier zijn de basiscomponenten en instructies die vaak in een Dockerfile voorkomen, samen met een volledige uitleg:

1. FROM
Dit is de eerste regel in elke Dockerfile en specificeert de basisimage waarvan je wilt beginnen. Bijvoorbeeld:

dockerfile
Code kopiëren
`FROM ubuntu:20.04`
Dit geeft aan dat de image wordt gebaseerd op Ubuntu 20.04.

2. LABEL
Met deze instructie kun je metadata aan de image toevoegen, zoals de auteur en een beschrijving:

dockerfile
Code kopiëren
`LABEL maintainer="jouwnaam@example.com"`
`LABEL description="Dit is een voorbeeldimage"`
3. RUN
Deze instructie voert een opdracht uit in de container tijdens het bouwen van de image. Het wordt vaak gebruikt om softwarepakketten te installeren:

dockerfile
Code kopiëren
`RUN apt-get update && apt-get install -y python3 python3-pip`
4. COPY en ADD
Deze instructies kopiëren bestanden van je lokale machine naar de image. COPY is de voorkeur omdat het eenvoudiger en voorspelbaarder is dan ADD:

dockerfile
Code kopiëren
`COPY . /app`
Dit kopieert de inhoud van de huidige directory naar de /app directory in de image.

5. WORKDIR
Stelt de werkdirectory in voor de volgende instructies:

dockerfile
Code kopiëren
`WORKDIR /app`
Dit maakt /app de huidige werkdirectory voor de rest van de Dockerfile-instructies.

6. CMD en ENTRYPOINT
Beide worden gebruikt om een container te starten, maar er zijn verschillen. CMD specificeert de standaardcommando's die moeten worden uitgevoerd:

dockerfile
Code kopiëren
`CMD ["python3", "app.py"]`
ENTRYPOINT stelt een vaste uitvoerbare opdracht in:

dockerfile
Code kopiëren
`ENTRYPOINT ["python3", "app.py"]`
Als je beide gebruikt, wordt CMD als argument voor ENTRYPOINT doorgegeven.

7. EXPOSE
Geeft aan welke poorten de container luistert:

dockerfile
Code kopiëren
`EXPOSE 80`
8. ENV
Stelt omgevingsvariabelen in:

dockerfile
Code kopiëren
`ENV APP_ENV=production`
9. VOLUME
Maakt een volume en markeert het als een plek waar gegevens moeten worden opgeslagen:

dockerfile
Code kopiëren
`VOLUME ["/data"]`
Voorbeeld van een complete Dockerfile
Hier is een voorbeeld van een volledige Dockerfile voor een eenvoudige Python-toepassing:

dockerfile
Code kopiëren
Gebruik een officiële Python runtime als basisimage
`FROM python:3.8-slim`

Stel de werkdirectory in in de container
`WORKDIR /app`

Kopieer de vereistenbestand naar de werkdirectory
COPY requirements.txt ./

Installeer de Python afhankelijkheden
`RUN pip install --no-cache-dir -r requirements.txt`

Kopieer de rest van de applicatiecode naar de werkdirectory
`COPY . .`

Geef aan welke poort de container luistert
`EXPOSE 5000`

Definieer de omgevingsvariabele
`ENV FLASK_ENV=production`

Geef het commando om de applicatie te starten
`CMD ["python", "app.py"]`
Hoe gebruik je een Dockerfile?
Maak een Dockerfile: Maak een bestand met de naam Dockerfile en plaats de bovenstaande instructies erin.

Bouw de Docker-image: Gebruik het docker build commando om de image te bouwen. Bijvoorbeeld:

bash
Code kopiëren
`docker build -t mijnapp:latest .`
Run de container: Start een container met de nieuwe image:

bash
Code kopiëren
`docker run -p 5000:5000 mijnapp:latest`