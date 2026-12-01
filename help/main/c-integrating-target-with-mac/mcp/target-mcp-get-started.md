---
solution: Target
product: target
title: Erste Schritte mit dem Adobe Target MCP-Server
description: Erfahren Sie, wie Sie den Adobe Target MCP-Server mit Ihrem KI-Assistenten verbinden, einschließlich Voraussetzungen, Client-Konfiguration und Fehlerbehebung.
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
source-git-commit: e40476928a33591d0812ff466314bc714cfe131b
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 0%
---
# Erste Schritte mit dem MCP-Server [!DNL Adobe Target] {#target-mcp-get-started}

>[!AVAILABILITY]
>
>Der MCP-Server [!DNL Adobe Target] steht allen Kunden in **Public Beta** zur Verfügung. Es wird derzeit in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** und **ChatGPT** unterstützt.

Diese Seite führt Sie durch alles, was Sie benötigen, um den [!DNL Adobe Target] MCP-Server mit Ihrem KI-Assistenten zu verbinden und Ihre Einrichtung zu überprüfen.

>[!IMPORTANT]
>
>Das Model Context Protocol (MCP) ist ein aufstrebender Open-Source-Standard, der Sicherheits- oder Zuverlässigkeitsrisiken mit sich bringen kann. Adobe MCP-Server-Integrationen und die zugehörige Dokumentation werden ohne Mängelgewähr und ohne Gewährleistung jeglicher Art bereitgestellt.
>
>Die Verbindung von MCP-Clients oder -Servern mit Adobe-Produkten ist eine vom Kunden gewählte Konfiguration, und die Kunden sind dafür verantwortlich, die Sicherheit und Eignung jeder MCP-Integration zu bewerten. Adobe übernimmt keine Verantwortung für Probleme, die sich aus einer Fehlkonfiguration, einer fehlerhaften Verwendung des MCP, Sicherheitslücken in Drittanbieterimplementierungen oder unbeabsichtigten Aktionen ergeben, die über MCP-fähige Workflows ausgeführt werden.
>
>Um Risiken zu reduzieren, empfiehlt Adobe, Integrationen vor der produktiven Verwendung in einer Sandbox-Umgebung zu testen und alle MCP-initiierten Aktionen und Antworten sorgfältig zu überprüfen und zu validieren, bevor sie bestätigt oder sich auf sie verlassen.

## Voraussetzungen {#mcp-prerequisites}

Bevor Sie den [!DNL Adobe Target] MCP-Server mit Ihrem MCP-Client verbinden, stellen Sie Folgendes sicher:

* Sie besitzen eine aktive [!DNL Adobe Target]-Lizenz (Adobe Experience Cloud-Abonnement) bei einem Adobe Experience Platform-Unternehmen.
* Sie haben eine unterstützte MCP-kompatible Anwendung (derzeit Claude Web, Claude Desktop, Claude Code, Cursor oder ChatGPT).
* Sie haben [!DNL Adobe Target] Berechtigungen in Adobe Admin Console konfiguriert. Die erforderliche Rolle hängt von den Vorgängen ab, die Sie ausführen möchten:
  * **Beobachterrolle** oder höher: Zugriff auf alle schreibgeschützten Tools (Prüfen, Bericht, Audit)
  * **Editor**-Rolle oder höher: Zugriff auf Lese- und Schreib-Tools (Erstellen, Aktualisieren)
  * Rolle **Genehmiger**: Zugriff auf alle Tools, einschließlich Aktivierung und Deaktivierung

## [!DNL Adobe Target] MCP-Server verbinden {#mcp-connect}

>[!NOTE]
>
>Der MCP-Server [!DNL Adobe Target] verwendet OAuth 2.0 zur Authentifizierung. Wenn Sie ein Target-MCP-Tool zum ersten Mal verwenden, werden Sie zur Adobe Experience Cloud weitergeleitet, um sich anzumelden, Ihr Unternehmen auszuwählen und die angeforderten Berechtigungen zu erteilen. Es sind keine statischen Anmeldeinformationen erforderlich.

**Verbindung von Claude Desktop oder Claude Web herstellen:**

1. Öffnen Sie Ihre MCP-Client-Einstellungen und fügen Sie einen neuen MCP-Server hinzu.
1. Server-URL eingeben: `https://targetmcp.adobe.io/mcp`
1. Wenn Sie dazu aufgefordert werden, vervollständigen Sie die OAuth-Anmeldung bei Adobe IMS mit Ihren Adobe Experience Cloud-Anmeldeinformationen.
1. Nach der Authentifizierung sind alle Tools sofort verfügbar. „Alle aktiven Target-Aktivitäten auflisten“ versuchen, die Verbindung zu überprüfen.

**Verbindung von Claude-Code herstellen:**

Fügen Sie Ihrer Claude Code-MCP-Konfiguration Folgendes hinzu:

```json
{
  "mcpServers": {
    "adobe-target": {
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

Schließen Sie den OAuth-Browser-Fluss ab, wenn Sie bei der ersten Verwendung dazu aufgefordert werden.

**Vom Cursor aus verbinden:**

1. Öffnen Sie **Cursor** und navigieren Sie zu **Einstellungen** → **MCP** → **Neuen globalen MCP-Server hinzufügen**.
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

1. Speichern Sie die Konfiguration. Der MCP-Server [!DNL Target] wird auf den verfügbaren MCP-Servern angezeigt.

>[!TIP]
>
>Wenn Aktivitäten oder Daten aus der falschen Organisation angezeigt werden, melden Sie sich vollständig von Adobe Experience Cloud ab, verbinden Sie den MCP-Server erneut und wählen Sie während der erneuten Authentifizierung sorgfältig die richtige Organisation aus.

## Fehlerbehebung {#mcp-troubleshooting}

+++OAuth-Fluss schlägt fehl oder wird falsch umgeleitet

1. Melden Sie sich vollständig von Adobe Experience Cloud ab.
1. Löschen Sie Browser-Cookies für adobe.com Domains.
1. Wiederholen Sie den Authentifizierungsfluss.
1. Stellen Sie sicher, dass Sie bei Aufforderung die richtige Organisation auswählen.
+++

+++Aktivitäten oder Daten aus der falschen Organisation werden angezeigt

1. Melden Sie sich vollständig von Adobe Experience Cloud ab.
1. Trennen Sie die Verbindung zum MCP-Server und stellen Sie sie in den Client-Einstellungen wieder her.
1. Wählen Sie bei der erneuten Authentifizierung sorgfältig die richtige Organisation aus.
+++

+++Ein Tool gibt eine Fehlermeldung zurück

1. Vergewissern Sie sich, dass Sie die erforderliche Rolle in [!DNL Adobe Target] für den Vorgang haben, den Sie durchführen möchten (siehe [Voraussetzungen](#mcp-prerequisites)). Schreibgeschützte Tools erfordern einen Beobachter (Observer) oder höher; Schreibwerkzeuge erfordern einen Editor (Editor) oder höher; Aktivierung und Deaktivierung erfordern eine genehmigende Person.
1. Überprüfen Sie, ob die referenzierten Ressourcen - Aktivitäten, Angebote, Zielgruppen - in Ihrer Organisation vorhanden sind.
1. Überprüfen Sie, ob Aktivitäts-IDs und andere Kennungen korrekt sind.
+++

+++Verbindung mit dem MCP-Server nicht möglich

1. Überprüfen Sie Ihre Internetverbindung.
1. Vergewissern Sie sich, dass die MCP-Server-URL in Ihrer Client-Konfiguration korrekt eingegeben wurde.
1. Versuchen Sie, den Server aus den MCP-Client-Einstellungen zu entfernen und erneut hinzuzufügen.
+++

## Sicherheit und Berechtigungen {#mcp-security}

Der MCP-Server [!DNL Adobe Target] kann nur auf Daten zugreifen, die Ihr Adobe-Benutzerkonto anzeigen oder ändern darf. Bei allen Vorgängen werden Ihre [!DNL Target] Rollenzuweisungen und Arbeitsbereichsberechtigungen berücksichtigt.

Der -Server fordert die folgenden OAuth-Bereiche an:

* `AdobeID` - Einfache Adobe-Identität
* `openid` — OpenID Connect-Authentifizierung
* `additional_info.projectedProductContext` — Mandantenerkennung
* `read_organizations` — Vorgänge auf Organisationsebene
* `additional_info.roles` - Rollenbasierte Zugriffssteuerung

OAuth-Token werden bei jeder Anfrage anhand von Adobe IMS validiert, werden nicht dauerhaft vom MCP-Server gespeichert und die gesamte Kommunikation verwendet HTTPS.

## Verwandte Ressourcen {#mcp-get-started-related}

* [Überblick](target-mcp.md)
* [Anwendungsbeispiele und exemplarische Vorgehensweisen](target-mcp-use-cases.md)
* [MCP Server Tools-Referenz](target-mcp-tools-reference.md)
* [Dokumentation zum Modellkontextprotokoll](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target] Admin-API-Referenz](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-get-started.md}}
