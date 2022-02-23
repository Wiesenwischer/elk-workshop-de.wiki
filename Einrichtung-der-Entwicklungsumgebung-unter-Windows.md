## Bauen und Starten der Beispielanwendung

Nach der Installation von **Docker Desktop für Windows** sind die Vorraussetzungen erfüllt um die Beispielanwendung über die Kommandozeile zu starten.
Dafür sind folgende Schritte nötig:

### 1. Erstellen eines Verzeichnisses für das Repository

Erstelle ein Verzeichnis im Dateisystem an gewünschter Stelle. Ein Verzeichnis wie z.B. `C:\Users\<username>\source` wäre denkbar.

### 2. Klonen des Repositories [elk-workshop-de](https://github.com/Wiesenwischer/elk-workshop-de.git) auf GitHub 

```console
git clone https://github.com/Wiesenwischer/elk-workshop-de.git
```

### 3. Bauen der Anwendung

```console
cd elk-workshop-de\src
docker-compose build
```

### 4. Veröffentlichen und starten der Anwendung auf dem lokalen Docker host

```console
docker-compose up -d
```

Nachdem alle Container gestartet wurden kann unter der Adresse <http://host.docker.internal:5602/> oder <http://localhost:5602/> der Status der Container und Dienste abgefragt werden.

## Ausprobieren der Anwendung

Wenn alle Container/Dienste bereit sind kann jetzt mit dem [Ausprobieren der Anwendung](Einführung-in-die-Beispielanwendung) gestartet werden oder aber optional Visual Studio eingerichtet werden.

## Optional - Verwendung von Visual Studio

Wenn der Code analisiert und die Anwendung mit angefügtem Debugger getestet werden soll ist eine Installation von Visual Studio notwendig.
Es sollte mind. **Visual Studio 2022** oder höher installiert sein. Die aktuellste Version kann unter <https://visualstudio.microsoft.com/vs/> heruntergeladen werden.

**Stelle zudem sicher, dass das .NET 4.8 SDK (Verfügbar auf <https://dotnet.microsoft.com/download/dotnet>) installiert ist.**

Während der Installation wähle die folgenden Workloads aus:
- .NET cross-platform development

### Deaktivieren der Docker Hintergrundaufgaben beim Öffnen des Projektes

Visual Studio führt beim Öffnen eines Projektes mit aktivierter Docker-Unterstützung ein paar Aufgaben zur Vorbereitung durch. Um einer Verlangsamung des System zu umgehen können diese Aufgabend deaktiviert werden:

![](images/requirements/Container-warmup.PNG)

### Öffnen der Projektmappe NServiceBusStore in Visual Studio

Zum Testen und Arbeiten mit der Beispielanwendung die Projektmappe **NServiceBus.sln** öffnen

In der Projektmappe ist ein extra Docker-Projekt vorhanden. Dieses ist das Standardprojekt und über die dazu vorhandene Konfiguration werden alle Container im lokalen Docker Host bereitgestellt und gestartet.

### Bauen und Starten der Anwendung mit F5 oder Ctrl+F5

#### Das Project docker-compose als Standard Startprojekt festlegen

**WICHTIG**: Sollte das **"Projekt docker-compose"** nicht das eingestellte Standard Startprojekt sein, mittels Rechtsklick auf den Knoten "docker-compose" und Auswählen des Kontextmenueintrages "Set as Startup Project" als Startprojekt festlegen.

Danach kann die gesamte Projektmappe gebaut werden und einfach über Betätigung von F5 oder der Bedienschaltfläche "Play", die jetzt die Beschriftung "Docker Compose haben solle", gestartet werden.

Schlussendlich sollte aufgrund der hinterlegten Konfiguration der im System definierte Standardbrowser gestartet werden und die Hauptseite der MVC-Anwendung **Store.ECommerce** geöffnet werden.

## Optional - Verwendung von Visual Studio Code

Nach der Installation von <a href='https://code.visualstudio.com/'>Visual Studio Code</a> kann eine einzelne Datei bearbeitet oder aber auch der gesamte Projektmappenordner geöffnet werden.

Es wird zudem empfohlen die Erweiterungen **C# for Visual Studio Code** und **Docker** zu installieren.