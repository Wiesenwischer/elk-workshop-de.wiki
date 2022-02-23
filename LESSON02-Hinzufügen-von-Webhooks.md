In dieser Übung erweitern wir den Health-Monitor um einen Webhook.

Mit Webhooks lassen sich schnell und relativ einfach Integrationen mit Drittsystemen realisieren.

Wir binden zu Übungszwecken dazu Discord an unsere Zustandmeldungen an. Dazu senden wir bei Änderungen eines Zustands eine Meldung an Discord. So werden wir automatisch bei einem Fehler in einem definierten Channel darüber informiert das ein Service gerade nicht verfügbar ist bzw. wieder in einem Healthy-Status überging.

Wer die Schritte für die Implementierung nicht selber ausführen will oder seine Implementierung überprüfen möchte kann zu jeder Zeit auch einen Blick in die fertige Implementierung schauen.
Für Details hiezu siehe [Abrufen des Quellcodes für die Übung](#abrufen-des-quellcodes-f%C3%BCr-die-%C3%BCbung)

> **INHALT**
  - [Voraussetzungen](#voraussetzungen)
  - [Hinzufügen eines Webhooks](#hinzuf%C3%BCgen-eines-webhooks)
    - [Einrichten des Webhooks für einen Discord-Channel](#einrichten-des-webhooks-f%C3%BCr-einen-discord-channel)
  - [Testen des Webhooks](#testen)
  - [Abrufen des Quellcodes für die Übung](#abrufen-des-quellcodes-f%C3%BCr-die-%C3%BCbung)

## Voraussetzungen

Damit wir einen Webhook für Discord verwenden können, muss dieser zunächst in Discord eingerichtet werden.
Wer noch nicht über einen Discord-Server verfügt, kann sich einen für diese Übung kostenlos erstellen. Hardware ist hierfür nicht erforderlich. Weitere Infos mit Links dazu sind aufrufbar unter dem Thema [Zusätzliche Quellen](#zus%C3%A4tzliche-quellen).

## Hinzufügen eines Webhooks

### Einrichten des Webhooks für einen Discord-Channel

1. Um einen Webhook für einen Channel einzurichten erstellen wir zunächst einen neuen Textkanal mit dem Namen `serverstatus`.

    ![](images/Discord/Textkanal-erstellen.png)
    
    ---
    **Hinweis** Alternativ kann der Webhook natürlich auch für einen bestehenden Kanal eingerichtet werden.

    ---

2. Danach rufen die die Einstellungen für die Kanal aus. Dazu wählen wir das Zahnrad neben dem neu erstellenten Kanal aus.
![](images/Discord/Textkanal.png)

3. Auf dem Reiter `Integrationen` finden wir die Schaltfläche um einen Webhook für den Kanal zu erstellen
![](images/Discord/Kanal-bearbeiten-Integrationen.png)

4. Wir können jetzt noch einen Namen und wenn gewünscht auch ein Avatar-Bild festlegen.
Für die Übung reicht es erstmal einen Namen zu vergeben. In dem u.a. Beispiel verwenden wir z.B. den Namen `HealthCare`. 
![](images/Discord/Webhook-erstellen.png)

    ---
    **Anmerkung** Der Name und Avatar wird nacher in den gesendeten Nachrichten für die Anzeige verwendet und kann jederzeit noch nachträglich geändert werden.

    ---

5. Kopieren der Webhook-URL

    Über die Schaltfläche `WebHook-URL kopieren` kopieren wir jetzt noch die Adresse für den Webhook in die Zwischenablage. Wir benötigen die Adresse gleich beim Hinzufügen der Webhook-Integration in unserer Anwendung.

### Registrieren unseres Webhooks

Um den Webhook in unserer Anwendung zu registrieren ändern wir die Anweisung von `services.AddHealthChecks` in der Methode `ConfigureServices` innerhalb der `Startup.cs`   wie folgt ab:

```cs
			services
				.AddHealthChecksUI(settings =>
                {
                    settings.AddWebhookNotification("Discord", "<WEBHOOK_URL>", payload: "", restorePayload: "");
                })
                .AddInMemoryStorage();
```

Dabei ersetzen wir `<WEBHOOK_URL>` mit der eben in die Zwischenablage kopierten Adresse für den Webhook.

### Definieren des Nachrichteninhalts

Über die o.a. derzeit noch als leere Zeichenfolge angegebenen Parameter `payload` und `resporePayload` definieren wir den Inhalt der Nachricht, die an den Webhook gesendet werden soll.

Der Parameter `payload` bestimmt dabei den Inhalt der Nachricht für den Fehlerfall, und der Parameter `restorePayload` den Inhalt der Nachricht für den Fall der Wiederherstellung.

Der Inhalt ist natürlich abhängig von der jeweiligen Integration. Also das Zielsystem gibt gewissermassen vor, wie der Inhalt einer Meldung aussehen kann. Für eine Beschreibung zur Webhook-Unterstützung für Discord, siehe [Discord - Einleitung in Webhooks](https://support.discord.com/hc/de/articles/228383668-Einleitung-in-Webhooks).

Wie genau ein solches Nachrichtentemplate für Discord aufgebaut ist, ist für diese Übung jedoch erst einmal irrelevant. 
Damit das Beispiel sauber und übersichtlich bleibt, können wir den Code für die u.a. Klasse verwenden. Diese stellt über die statischen Methoden `GetPayload` und `GetRestorePayload` bereits vorgefertige Payloads bereit.

Dazu fügen wir folgenden Code unserem Projekt hinzu:
```cs
public static class DiscordMessageTemplate
{
    public static string GetPayload()
    {
        return Payload;
    }

    public static string GetRestorePayload()
    {
        return RestorePayload;
    }

    const string Payload = "{\"content\":\"[[LIVENESS]]: [[FAILURE]] - Description: [[DESCRIPTIONS]]\"}";

    const string RestorePayload = "{\"content\":\"[[LIVENESS]] is back to life\"}";
}
```

Und können dann die beiden Parameter mit den folgenden Anweisungen ersetzen:
```cs
# Übergabe von payload
DiscordMessageTemplate.GetPayload()

# Übergabe von restorePayload
DiscordMessageTemplate.GetRestorePayload()
```

## Testen des Webhooks

Zum Testen des Webhooks fahren sie einfach einen Container runter. Es sollte nach ca. 10s eine entsprechende Meldung in dem gewähltem Discord-Channel erscheinen.
Danacch starten sie den Container wieder. Sobald dieser Hochgefahren ist sollte ebenfalls nach kurzer Zeit eine weitere Meldung in Discord erscheinen.

## Abrufen des Quellcodes für die Übung

Der fertige Quellcode für diese Übung ist in dem Repository auf einem eigenen Brach `lesson2-after` ebenfalls vorhanden. 
Um auf diesen zu wechseln einfach den u.a. Befehl auf der Konsole eingeben:

```
git checkout lession2-after 
```

## Zusätzliche Quellen

- **Discord-Account erstellen** \
  <https://discord.com/register>

- **Download Discord**
  <https://discord.com/>

- **Erstellen eines eigenen Discord-Servers**
  <https://support.discord.com/hc/de/articles/204849977-Wie-erstelle-ich-einen-Server->

- **Discord - Einleitung in Webhooks**
  <https://support.discord.com/hc/de/articles/228383668-Einleitung-in-Webhooks>
