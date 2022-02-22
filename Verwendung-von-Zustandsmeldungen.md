In diesem Workshop verwenden wir das Paket ASP.NET Core 5.0 HealthChecks für alle Bereiche unserer Lösung.

Alle Anwendungen und APIs stellen zwei Endpunkte bereit (`/liveness` und `/hc`) um den Zustand der aktuellen Anwendung und deren Abhängigkeiten zu prüfen. Der Endpunkt `liveness` kann dabei als liveness probe in Kubernetes und der Endpunkt `hc` als readiness probe in Kubernetes verwendet werden.

## Implementierung von Health Checks in ASP.NET Core

Eine detailierte Beschreibung wie Health Checks in ASP-NET Core 5.0 implementiert werden können ist zu finden unter:

https://docs.microsoft.com/dotnet/standard/microservices-architecture/implement-resilient-applications/monitor-app-health

Ausserdem gibt es dazu einen **netten Blog** von @scottsauber
https://scottsauber.com/2017/05/22/using-the-microsoft-aspnetcore-healthchecks-package/

## Implementierung von Health Checks in diesem Workshop

Der Endpunkt (`/hc`) prüft alle Abhängigkeiten der Anwendung bzw. der API. Die Client-Anwendung Store.ECommerce zum Beispiel ist abhängig von:

* Messaging, ServiceBus (NServiceBus)
* OrdersHub (SignalR)
* Messaging, Queue (RabbitMQ)

Deshalb wurde der folgende Code zu `ConfigureServices` in `Startup` hinzugefügt:

```cs
services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), new[] { "liveness" })
    .AddCheck("servicebus", () => Program.ServiceBusState, new[] { "messaging", "nservicebus" })
    .AddSignalRHub($"http://localhost{OrdersHub.Url}", "orders-hub", tags: new[] { "messaging", "signalr" })
    .AddRabbitMQ(name: "rabbit-mq", rabbitConnectionString: "amqp://guest:guest@rabbitmq:5672", tags: new[] { "messaging", "rabbit-mq" });             
```

Der o.a. Code fügt der Anwendung vier Checks hinzu: Der erste mit dem Namen "self" liefert immer OK zurück, die anderen drei Checks überprüfen die jeweiligen abhängigen Dienste. Als nächsten Schritt müssen die Endpunkte (`/liveness` and `/hc`) bekanntgegeben werden. Dabei ist zu bedenken, dass der Endpunkt `/liveness` immer den Wert HTTP 200 zurückgeben muss. Das Erreichen der so genannten liveness probe bedeutet das der Dienst (hier die Webseite) verfügbar (healthy) ist (auch wenn eventuell abhängigige Dienste das nicht sind).

Die Message-Queue wird dabei indirekt über den für NServiceBus konfigurierten Transport (RabbitMQ) verwendet. Es werden jedoch der Status von RabbitMQ sowie NServiceBus getrennt überwacht.
Das hat den folgenden Grund:
- Die Überwachung von RabbitMQ ermöglicht uns den aktuellken Zustand der RabbitMQ-Infrastruktur zu überwachen
- NServiceBus verwendet RabbitMQ als Transport, und versucht bei einem Verbindungsabbruch, die Verbindung zu RabbitMQ wiederherzustellen. Sollte dies über einen konfigurierten Zeitraum nicht möglich sein, setzt ein so genannter Circuit Breaker ein und der Versuch für eine Wiederhestellung wird abgebrochen. Dies stellt sicher, dass unser Endpunkt im Falle eines langwierigen Ausfall der Infrastruktur das System nicht unnötig belastet, was gerade beim Einsatz vieler Endpunkte starke negative Auswirkungen auf die Leistung des Systems haben könnte.

Durch die getrennte Überwachung ist jetzt vorteilhaft, dass so erkannt werden kann, dass die RabbitMQ-Infrastruktur vielleicht wieder erreichbar ist, die Verarbeitung von Nachrichten jedoch nicht stattfindet, da der ServiceBus keine aktive Verbindung zu RabbitMQ mehr hat.

```cs
app.UseHealthChecks("/liveness", new HealthCheckOptions
{
    Predicate = r => r.Name.Contains("self")
});
```

Über den Prädikatsausdruck (Predicate) wird definiert, welche Checks ausgeführt werden sollen. In diesem Fall für den Enpunkt `/liveness` soll nur eine Prüfung mit dem Namen "self" ausgeführt werden (der immer OK zurückgibt).

In dem nächsten Schritt wird der Endpunkt `/hc` definiert:

```cs
 app.UseHealthChecks("/hc", new HealthCheckOptions()
{
    Predicate = _ => true,
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});
```

Dieser Endpunkt soll **alle definierten Checks** ausführen (deshalb liefern wir im Prädikatsausdruck immer true zurück).