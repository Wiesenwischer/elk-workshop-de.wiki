In diesem Workshop verwenden wir das Paket ASP.NET Core 5.0 HealthChecks für alle Bereiche unserer Lösung.

Alle Anwendungen und APIs stellen zwei Endpunkte bereit (`/liveness` und `/hc`) um den Zustand der aktuellen Anwendung und deren Abhängigkeiten zu prüfen. Der Endpunkt `liveness` kann dabei als liveness probe in Kubernetes und der Endpunkt `hc` als readiness probe in Kubernetes verwendet werden.

## Implementierung von Health Checks in ASP.NET Core

Eine detailierte Beschreibung wie Health Checks in ASP-NET Core 5.0 implementiert werden können ist zu finden unter:

https://docs.microsoft.com/dotnet/standard/microservices-architecture/implement-resilient-applications/monitor-app-health

Ausserdem gibt es dazu einen **netten Blog** von @scottsauber
https://scottsauber.com/2017/05/22/using-the-microsoft-aspnetcore-healthchecks-package/

## Implementierung von Health Checks in diesem Workshop

Der Endpunkt (`/hc`) prüft alle Abhängigkeiten der Anwendung bzw. der API. Die Client-Anwendung zum Beispiel ist abhängig von den folgenden Diensten:

* Web purchasing BFF
* Web marketing BFF
* Identity API

Deshalb wurde der folgende Code zu `ConfigureServices` in `Startup` hinzugefügt:

```cs
services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy())
    .AddUrlGroup(new Uri(configuration["PurchaseUrlHC"]), name: "purchaseapigw-check", tags: new string[] { "purchaseapigw" })
    .AddUrlGroup(new Uri(configuration["MarketingUrlHC"]), name: "marketingapigw-check", tags: new string[] { "marketingapigw" })
    .AddUrlGroup(new Uri(configuration["IdentityUrlHC"]), name: "identityapi-check", tags: new string[] { "identityapi" });                
return services;
```

Der o.a. Code fügt der Anwendung vier Checks hinzu: Der erste mit dem Namen "self" liefert immer OK zurück, die anderen drei Checks überprüfen die jeweiligen abhängigen Dienste. Als nächsten Schritt müssen die Endpunkte (`/liveness` and `/hc`) bekanntgegeben werden. Dabei ist zu bedenken, dass der Endpunkt `/liveness` immer den Wert HTTP 200 zurückgeben muss. Das Erreichen der so genannten liveness probe bedeutet das der Dienst (hier die Webseite) verfügbar (healthy) ist (auch wenn eventuell abhängigige Dienste das nicht sind).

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