# Willkommen zum ELK-Workshop!

In diesem Workshop beschäftigen wir uns mit dem ELK-Stack, der einen Hauptbestandteil unserer Infrastruktur bereitstellt, um in einer Microservice-Architektur einen zentralen Anlaufpunkt für die Systemanalyse und Überwachung bereitzustellen.

Für die Überwachung der Zustände unserer Microservices verwenden wir so genannte Health-Checks, die Auskunft über die die aktuellen Zustände geben und in einer Monitor-Anwendung dartgeestellt werden.

Neben der Theorie schauen wir uns das Ganze in der Praxis - anhand einer Beispielanwendung - an.

Die Beispielanwendung für diesen Workshop basiert auf dem [On-Premises Showcase](https://docs.particular.net/samples/showcase/on-premise) von Particular.
Dies bot sich an, da als ServiceBus-Implementation `NServcieBus` eingesetzt wird.
Für den Workshop wurde die Anwendung wie folgt modifiziert:
  - Support für Docker
  - Verwenduing von RabbitMQ als Nachrichtentransport
  - Strukturiertes Logging mit Serilog

Eine nähere Beschreibung der Originalanwendung ist zu finden unter: 
https://docs.particular.net/samples/showcase/on-premises/

## Zusätzliche Quellen

- **Website von Particular** \
  <https://docs.particular.net/>

