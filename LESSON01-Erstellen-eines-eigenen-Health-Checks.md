In dieser Übung implementieren wir einen eigenen individuellen Health Check und fügen diesen einem Endpunkt hinzu.

Den eigenen Health Check erstellen und verwenden wir im `Store.Sales` Projekt. Der Health Check führt dabei einfach nur einen einfachen Ping an den `Store.ECommerce` aus.

Wer die Schritte für die Implementierung nicht selber ausführen will oder seine Implementierung überprüfen möchte kann zu jeder Zeit auch einen Blick in die fertige Implementierung schauen.
Für Details hiezu siehe [Abrufen des Quellcodes für die Übung](#abrufen-des-quellcodes-f%C3%BCr-die-%C3%BCbung)

> **INHALT**
  - [Implementierung eines Health Checks](#implementierung-eines-health-checks)
(#Zugriff-auf-den-Logger)
  - [Anwenden des Health Checks](#anwenden-des-health-checks)
  - [Testen des Health Checks](#testen)
  - [Abrufen des Quellcodes für die Übung](#abrufen-des-quellcodes-f%C3%BCr-die-%C3%BCbung)

## Implementierung eines Health Checks

Um einen eigenen Health Check zu erstellen müssen wir die Schnittstelle `IHealthCheck` implementieren. Dazu erstellen wir eine eigene Klasse und implementieren die Methode `CheckHealthAsync`. Die Methode liefert ein `HealthCheckResult` zurück.

Dazu führen wir die folgenden Schritte durch:

1. Hinzufügen einer neuen Klasse zum Projekt Store.Sales

    Als erstes erstellen wir eine neue Klasse mit dem Namen `PingHealthCheck`.

    ```cs
    public class PingHealthCheck
    {
    }
    ```

2. Implementieren der Schnittstelle `HealtchCheck`

    Beginnen wir nun mit der Implementierung der Klasse. Wie erwähnt muss dazu die Schnittstelle `IHealthCheck` implementiert werdenm, die im Namensraum Microsoft.Extensions.Diagnostics definiert ist. Wir fügen also zunächst die benötigten using-Anweisungen hinzu.

    ```cs
    using System.Threading;
    using System.Threading.Tasks;    
    using Microsoft.Extensions.Diagnostics.HealthChecks;
    ```

    Die Namensräume `System.Threading` und `System.Threading.Tasks` werden benötigt, das die Methode `CheckHealthAsync`, wie man anhand des Namens bereits erschließen kann, asynchron ist.

    Jetzt geben wir bekannt das die Klasse die Schnittstelle `IHealthCheck` implementiert und erstellen zunächst den Methodenrumpf.

    ```cs
    public class PingHealthCheck : IHealthCheck
    {
        public async Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken cancellationToken = new CancellationToken())
        {
            throw new System.NotImplementedException();
        }
    }    
    ```

    Kommen wir jetzt zur eigentlichen Implementierung. Für den Ping können wir die im .NET Framework vorhande Klasse `Ping` aus dem namensraum `System.Net.NetworkInformation` verwenden.
    Ergänzen wir zunächst also die using-Direktiven um den Eintrag:

    ```cs
    using System.Net.NetworkInformation;
    ```

    Und ergänzen unsere Methode wie folgt:
    ```cs
    public async Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken cancellationToken = new CancellationToken())
    {
        try
        {
            var ping = new Ping();
            var reply = await ping.SendPingAsync("store-ecommerce");
            if (reply.Status != IPStatus.Success)
            {
                return HealthCheckResult.Unhealthy();
            }

            return reply.RoundtripTime > 100 ? HealthCheckResult.Degraded() : HealthCheckResult.Healthy();
        }
        catch
        {
            return HealthCheckResult.Unhealthy();
        }
    }
    ```

    Bei einem Fehler oder wenn der Ping nicht erfolgreich war wird `Unhealthy` zurückgegeben.
    Ist der Ping erfolgreich und wir erhalten eine Antwort innerhalb von 100ms dann ist der Health Check erfolgrecich und liefert `Healthy` zurück.
    In dem Fall das die Antwort länger als 100ms auf sich warten lässt wird `Degraded` zurückgegeben, da der Ping ja erfolgreich war, aber aufgrund des langen Roundtrips zumindest als eine Beeinträchtigung gewertet wird.


Der gesamte Code aus `PingHealthCheck.cs` sollte jetzt wie folgt aussehen:

```cs
using Microsoft.Extensions.Diagnostics.HealthChecks;
using System.Net.NetworkInformation;
using System.Threading;
using System.Threading.Tasks;

namespace Store.Sales
{
    public class PingHealthCheck :  IHealthCheck
    {
        public async Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken cancellationToken = new CancellationToken())
        {
            try
            {
                var ping = new Ping();
                var reply = await ping.SendPingAsync("store-ecommerce");

                if (reply.Status != IPStatus.Success)
                {
                    return HealthCheckResult.Unhealthy();
                }

                return reply.RoundtripTime > 100 ? HealthCheckResult.Degraded() : HealthCheckResult.Healthy();
            }
            catch
            {
                return HealthCheckResult.Unhealthy();
            }
        }
    }
}
```

### Anwenden des Health Checks

Um den Health Check anzuwenden muss unsere Klasse als weiterer Check entsprechend registriert werden. Dazu erweitern wir die Checks in der `Startup.cs` mittels der Erweiterungsmethode `AddCheck`:

```cs
.AddChecks<PingHealthCheck>("e-Commerce")
```

Die Methode `ConfigureService` sollte danach wie folgt aussehen:
```cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddHealthChecks()
        .AddCheck("self", () => HealthCheckResult.Healthy(), new[] { "liveness" })
        .AddCheck("servicebus", () => Program.ServiceBusState, new[] { "messaging", "nservicebus" })
        .AddRabbitMQ(name: "rabbit-mq", rabbitConnectionString: "amqp://guest:guest@rabbitmq:5672", tags: new[] { "messaging", "rabbit-mq" })
        .AddCheck<PingHealthCheck>("e-commerce");

    services.AddSingleton<IHostedService>(new ProceedIfRabbitMqIsAlive("rabbitmq"));
}
```

### Testen des Health Checks

Wir können jetzt unsere Anwendung neu bauen und unseren Health Check testen.
Dazu verwenden wir entweder Visual Studio und Bauen und Starten die Anwendubng mittels F5 oder alternativ über die Console.

## Abrufen des Quellcodes für die Übung

Der fertige Quellcode für diese Übung ist in dem Repository auf einem eigenen Brach `lesson1-after` ebenfalls vorhanden. 
Um auf diesen zu wechseln einfach den u.a. Befehl auf der Konsole eingeben:

```
git checkout lession1-after 
```
