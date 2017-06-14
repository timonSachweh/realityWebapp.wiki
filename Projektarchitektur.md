# Projektarchitektur
Das Projekt setzt auf dem [Architekturmodell von Microservices](https://dzone.com/articles/microservice-architecture-with-spring-cloud-and-do) auf. Diese Microservices werden in Docker-Containern deployed, welches mithilfe von Docker, sowie Docker-Compose geschieht. Dafür wird in jedem Microservice ein Dockerfile eingefügt, welches mit Angaben für den entsprechenden Container befüllt wird.
Zusätzlich existiert ein Docker-Compose File, welches eine Zusammenstellung aller Container enthält und somit das gesamte Projekt zusammenführt. Mittels eines Kommandozeilen-Befehls kann dieses gesamte Projekt durch das Tool [Docker-Compose](https://docs.docker.com/compose/) gebuildet und deployed werden.

## Frontend


## Backend