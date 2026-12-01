---
solution: Target
product: target
title: Erste Schritte mit dem Adobe Target MCP-Server
description: Erfahren Sie, wie Sie den Adobe Target MCP-Server mit einem KI-Assistenten verbinden, einschließlich Voraussetzungen, Client-Konfiguration und Fehlerbehebung.
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: User, Developer
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '771'
ht-degree: 0%
---
# Erste Schritte mit dem MCP-Server [!DNL Adobe Target] {#target-mcp-get-started}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie den [!DNL Adobe Target] MCP-Server mit einem KI-Assistenten verbinden, die Verbindung überprüfen und gängige Verbindungsprobleme lösen.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Der MCP-Server [!DNL Adobe Target] steht allen Kunden in **Public Beta** zur Verfügung. Es wird derzeit in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** und **ChatGPT** unterstützt.

Durch das Verbinden des MCP-Servers [!DNL Adobe Target] mit einem KI-Assistenten werden die [!DNL Target]-Tools in diesem Assistenten verfügbar, sodass Aktivitäten, Zielgruppen und Angebote über Eingabeaufforderungen überprüft und verwaltet werden können.

>[!IMPORTANT]
>
>Das Model Context Protocol (MCP) ist ein aufstrebender Open-Source-Standard, der Sicherheits- oder Zuverlässigkeitsrisiken mit sich bringen kann. Adobe MCP-Server-Integrationen und die zugehörige Dokumentation werden ohne Mängelgewähr und ohne Gewährleistung jeglicher Art bereitgestellt.
>
>Die Verbindung von MCP-Clients oder -Servern mit Adobe-Produkten ist eine vom Kunden gewählte Konfiguration, und die Kunden sind dafür verantwortlich, die Sicherheit und Eignung jeder MCP-Integration zu bewerten. Adobe übernimmt keine Verantwortung für Probleme, die sich aus einer Fehlkonfiguration, einer fehlerhaften Verwendung des MCP, Sicherheitslücken in Drittanbieterimplementierungen oder unbeabsichtigten Aktionen ergeben, die über MCP-fähige Workflows ausgeführt werden.
>
>Um Risiken zu reduzieren, empfiehlt Adobe, Integrationen vor der produktiven Verwendung in einer Sandbox-Umgebung zu testen und alle MCP-initiierten Aktionen und Antworten sorgfältig zu überprüfen und zu validieren, bevor sie bestätigt oder sich auf sie verlassen.

## Voraussetzungen {#mcp-prerequisites}

Die folgenden Bedingungen müssen erfüllt sein, bevor der [!DNL Adobe Target] MCP-Server mit einem MCP-Client verbunden wird:

* Eine aktive [!DNL Adobe Target]-Lizenz (Adobe Experience Cloud-Abonnement) mit einer Adobe Experience Platform-Organisation.
* Eine unterstützte MCP-kompatible Anwendung (derzeit Claude Web, Claude Desktop, Claude Code, Cursor oder ChatGPT).
* [!DNL Adobe Target] Berechtigungen in Adobe Admin Console konfiguriert. Die erforderliche Rolle hängt von den auszuführenden Vorgängen ab:
  * **Beobachterrolle** oder höher: Zugriff auf alle schreibgeschützten Tools (Prüfen, Bericht, Audit)
  * **Editor**-Rolle oder höher: Zugriff auf die Lese- und Schreib-Tools (Erstellen, Aktualisieren)
  * Rolle **Genehmiger**: Zugriff auf alle Tools, einschließlich Aktivierung und Deaktivierung

## [!DNL Adobe Target] MCP-Server verbinden {#mcp-connect}

Jeder MCP-Client registriert den Server mit derselben URL, und die erste Verwendung eines Tools schließt die Authentifizierung ab.

>[!NOTE]
>
>Der MCP-Server [!DNL Adobe Target] verwendet OAuth 2.0 zur Authentifizierung. Bei der ersten Verwendung eines [!DNL Target] MCP-Tools leitet der Browser zur Adobe Experience Cloud um, um sich anzumelden, die Organisation auszuwählen und die angeforderten Berechtigungen zu gewähren. Es sind keine statischen Anmeldeinformationen erforderlich.

**Verbindung von Claude Desktop oder Claude Web herstellen:**

1. Öffnen Sie die Einstellungen des MCP-Clients und fügen Sie einen MCP-Server hinzu.
1. Server-URL eingeben: `https://targetmcp.adobe.io/mcp`
1. Wenn Sie dazu aufgefordert werden, vervollständigen Sie die OAuth-Anmeldung bei Adobe IMS mit den Adobe Experience Cloud-Anmeldeinformationen.
1. Nach der Authentifizierung stehen alle Tools zur Verfügung. Um die Verbindung zu überprüfen, versuchen Sie die Eingabeaufforderung „Alle aktiven Target-Aktivitäten auflisten“.

**Verbindung von Claude-Code herstellen:**

Fügen Sie der MCP-Konfiguration von Claude Code Folgendes hinzu:

```json
{
  "mcpServers": {
    "adobe-target": {
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

Schließen Sie bei der ersten Verwendung den OAuth-Browser-Fluss ab, wenn Sie dazu aufgefordert werden.

**Vom Cursor aus verbinden:**

1. Öffnen Sie **Cursor** und navigieren Sie zu **Einstellungen** > **MCP** > **Neuen globalen MCP-Server hinzufügen**.
1. Fügen Sie die folgende Konfiguration hinzu:

   ```json
   {
     "mcpServers": {
       "target": {
         "type": "streamable-http",
         "url": "https://targetmcp.adobe.io/mcp"
       }
     }
   }
   ```

1. Speichern Sie die Konfiguration. Der MCP-Server [!DNL Target] wird dann unter den verfügbaren MCP-Servern angezeigt.

## Fehlerbehebung {#mcp-troubleshooting}

+++OAuth-Fluss schlägt fehl oder wird falsch umgeleitet

1. Melden Sie sich vollständig von Adobe Experience Cloud ab.
1. Löschen Sie die Browser-Cookies für die Domains adobe.com.
1. Wiederholen Sie den Authentifizierungsfluss.
1. Wählen Sie bei Aufforderung die richtige Organisation aus.
+++

+++Aktivitäten oder Daten aus der falschen Organisation werden angezeigt

1. Melden Sie sich vollständig von Adobe Experience Cloud ab.
1. Trennen Sie die Verbindung zum MCP-Server und stellen Sie sie in den Client-Einstellungen wieder her.
1. Wählen Sie bei der erneuten Authentifizierung sorgfältig die richtige Organisation aus.
+++

+++Ein Tool gibt eine Fehlermeldung zurück

1. Vergewissern Sie sich, dass der Benutzer über die für den Vorgang erforderliche Rolle [!DNL Adobe Target] verfügt (siehe [Voraussetzungen](#mcp-prerequisites)). Schreibgeschützte Tools erfordern einen Beobachter oder höher, Schreibwerkzeuge benötigen einen Editor oder höher und Aktivierung und Deaktivierung erfordern eine genehmigende Person.
1. Überprüfen Sie, ob die referenzierten Ressourcen (Aktivitäten, Angebote, Zielgruppen) in der Organisation vorhanden sind.
1. Überprüfen Sie, ob die Aktivitäts-IDs und andere Kennungen korrekt sind.
+++

+++Verbindung mit dem MCP-Server nicht möglich

1. Überprüfen Sie die Internetverbindung.
1. Überprüfen Sie, ob die URL des MCP-Servers in der Client-Konfiguration korrekt eingegeben wurde.
1. Entfernen Sie den Server und fügen Sie ihn erneut in den MCP-Client-Einstellungen hinzu.
+++

## Sicherheit und Berechtigungen {#mcp-security}

Der MCP-Server [!DNL Adobe Target] kann nur auf die Daten zugreifen, die das Adobe-Benutzerkonto anzeigen oder ändern darf. Bei allen Vorgängen werden die Rollenzuweisungen und Arbeitsbereichsberechtigungen dieses Benutzers berücksichtigt.[!DNL Target]

Der -Server fordert die folgenden OAuth-Bereiche an:

* `AdobeID`: Einfache Adobe-Identität
* `openid`: OpenID Connect-Authentifizierung
* `additional_info.projectedProductContext`: Mandantenerkennung
* `read_organizations`: Vorgänge auf Organisationsebene
* `additional_info.roles`: Rollenbasierte Zugriffssteuerung

OAuth-Token werden bei jeder Anfrage anhand von Adobe IMS validiert und nicht dauerhaft vom MCP-Server gespeichert. Die gesamte Kommunikation verwendet HTTPS.

## Verwandte Ressourcen {#mcp-get-started-related}

* [Überblick](target-mcp.md)
* [Anwendungsbeispiele und exemplarische Vorgehensweisen](target-mcp-use-cases.md)
* [MCP Server Tools-Referenz](target-mcp-tools-reference.md)
* [Dokumentation zum Modellkontextprotokoll](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target] Admin-API-Referenz](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-get-started.md}}
