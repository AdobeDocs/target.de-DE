---
solution: Target
product: target
title: Adobe Target MCP-Server - Übersicht
description: Erfahren Sie, was der Adobe Target MCP-Server ist, was er tun kann und wie er Target mit einem KI-Assistenten verbindet.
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
source-wordcount: '1057'
ht-degree: 0%
---
# [!DNL Adobe Target] MCP-Server {#target-mcp}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, was der [!DNL Adobe Target] MCP-Server ist, was er tun kann und wie er [!DNL Target] mit einem KI-Assistenten verbindet.

>[!ENDSHADEBOX]

Die [!DNL Adobe Target]-MCP-Integration bietet einem KI-Assistenten direkten Zugriff auf A/B-Tests und Personalisierungsaktivitäten, um diese zu überprüfen, zu analysieren und zu verwalten. Die Experimentier- und Personalisierungsdaten von [!DNL Target] werden über Workflows in verständlicher Sprache verfügbar: das Testen des Experimentportfolios, das Überprüfen von Leistungsberichten, das Untersuchen von Zielgruppen und Angeboten, das Erstellen von Aktivitäten und das Vornehmen von Aktualisierungen, ohne die Benutzeroberfläche zu navigieren oder API-Aufrufe zu schreiben.

>[!AVAILABILITY]
>
>Der [!DNL Adobe Target] MCP-Server wird derzeit in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** und **ChatGPT** unterstützt. In zukünftigen Versionen wird Unterstützung für weitere MCP-kompatible Anwendungen hinzugefügt.

## Was ist das Modell-Kontextprotokoll? {#mcp-overview}

Marketing- und Optimierungsteams verlassen sich bei ihrer täglichen Arbeit zunehmend auf Chat-basierte Anwendungen und Entwickler-Tools wie Anthropic Claude, OpenAI ChatGPT, Cursor und Microsoft Copilot Studio. Diese Anwendungen unterstützen das **Model Context Protocol (MCP)**, einen offenen Standard, mit dem Anwendungen Backend-Tools auf einheitliche Weise für große Sprachmodelle (LLMs) verfügbar machen können.

[!DNL Adobe Target] stellt einen MCP-Server bereit, der Experimentier- und Personalisierungsvorgänge in jeder MCP-kompatiblen Anwendung verfügbar macht. [!DNL Adobe Target] fungiert als Entscheidungsebene und Ausführungsebene, und der KI-Assistent verarbeitet das Argumentieren und die Erläuterung. Teams erreichen dann Optimierungseinblicke, ohne durch mehrere Produktbildschirme zu navigieren oder Abfragen für die [!DNL Adobe Target] REST-API zu schreiben.

>[!IMPORTANT]
>
>Das Model Context Protocol (MCP) ist ein aufstrebender Open-Source-Standard, der Sicherheits- oder Zuverlässigkeitsrisiken mit sich bringen kann. Adobe MCP-Server-Integrationen und die zugehörige Dokumentation werden ohne Mängelgewähr und ohne Gewährleistung jeglicher Art bereitgestellt.
>
>Die Verbindung von MCP-Clients oder -Servern mit Adobe-Produkten ist eine vom Kunden gewählte Konfiguration, und die Kunden sind dafür verantwortlich, die Sicherheit und Eignung jeder MCP-Integration zu bewerten. Adobe übernimmt keine Verantwortung für Probleme, die sich aus einer Fehlkonfiguration, einer fehlerhaften Verwendung des MCP, Sicherheitslücken in Drittanbieterimplementierungen oder unbeabsichtigten Aktionen ergeben, die über MCP-fähige Workflows ausgeführt werden.
>
>Um Risiken zu reduzieren, empfiehlt Adobe, Integrationen vor der produktiven Verwendung in einer Sandbox-Umgebung zu testen und alle MCP-initiierten Aktionen und Antworten sorgfältig zu überprüfen und zu validieren, bevor sie bestätigt oder sich auf sie verlassen.

## Wichtigste Funktionen {#mcp-capabilities}

Der MCP-Server [!DNL Adobe Target] bietet Lese- und Schreibzugriff auf Aktivitäten, Zielgruppen, Angebote und die Implementierungskonfiguration. Die Integration unterstützt die folgenden Aufgaben:

* **Experimente überprüfen und prüfen**: Rufen Sie die Links Status, Leistung, Änderungsverlauf und QS-Vorschau einer Aktivität ab, ohne in der Benutzeroberfläche zu navigieren.
* **Ergebnisse analysieren**: Abrufen von Performance-, Umsatz- und A4T-Berichten für A/B-, XT-, AP- und Auto-Target-Aktivitäten.
* **Aktivitäten erkunden**: Listet A/B- und XT-Aktivitäten auf, prüft sie und analysiert sie.
* **Aktivitäten erstellen und aktualisieren**: Erstellen Sie A/B- und Experience Targeting-Aktivitäten, aktualisieren Sie Konfigurationen, verwalten Sie Traffic-Aufspaltungen, fügen Sie Varianten hinzu oder entfernen Sie sie und steuern Sie den Aktivitätsstatus (aktivieren, pausieren, deaktivieren).
* **Erkunden und Verwalten von Audiences und Angeboten**: Auflisten, Überprüfen, Erstellen und Aktualisieren von Audiences, HTML-Angeboten und JSON-Angeboten.
* **Empfehlungen verwalten**: Kriterien, Sammlungen, Designs, Promotions und Ausschlüsse auflisten, untersuchen, erstellen und aktualisieren und den Produktkatalog durchsuchen. Dies erfordert eine Berechtigung [!DNL Target Premium].
* **Implementierung überprüfen**: Überprüfen Sie die at.js-Einstellungen, die Antwort-Token und den Revisionsverlauf jeder Entität.

Der [!DNL Adobe Target] MCP-Server stellt 62 Tools in 11 Kategorien zur Verfügung, von der Aktivitätserstellung und Berichterstellung bis zur Zielgruppenverwaltung, QS-Vorschau und Recommendations-Konfiguration. Die vollständige Parameterreferenz finden Sie unter [MCP-Server-Tools-Referenz](target-mcp-tools-reference.md).

Beispiele für Aufgaben mit dem MCP-Server [!DNL Adobe Target], einschließlich schrittweiser Anleitungen zu Eingabeaufforderungen, finden Sie unter [Anwendungsfälle und Anleitungen](target-mcp-use-cases.md).

Informationen zur Verbindung des [!DNL Adobe Target] MCP-Servers mit einem KI-Assistenten, einschließlich Voraussetzungen, Client-spezifischer Konfiguration und Fehlerbehebung, finden Sie unter [Erste Schritte](target-mcp-get-started.md).

## Häufig gestellte Fragen {#mcp-faq}

+++Welche MCP-Clients werden unterstützt?

Der [!DNL Adobe Target] MCP-Server ist derzeit verfügbar für **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** und **ChatGPT**. Die Unterstützung für weitere MCP-kompatible Anwendungen kann in zukünftigen Versionen hinzugefügt werden.
+++

+++Welche [!DNL Adobe Target] Objekte sind über MCP verfügbar?

Der MCP-Server ermöglicht den Zugriff auf Aktivitäten (A/B, XT, AP), Zielgruppen, Angebote, Eigenschaften, Mboxes, Antwort-Token, die at.js-Konfiguration, A4T-Berichte, den Revisionsverlauf von Entitäten und die Recommendations-Konfiguration (Kriterien, Sammlungen, Designs, Promotions, Ausschlüsse und Katalogsuche). Die 62 Tools decken Lese- und Schreibvorgänge ab. Für die Recommendations-Tools ist eine Berechtigung für [!DNL Target Premium] erforderlich und sie sind nicht für andere Konten verfügbar.
+++

+++Kann der MCP-Server Aktivitäten erstellen oder ändern?

Ja. Der MCP-Server unterstützt Schreibvorgänge, darunter das Erstellen von A/B- und Experience Targeting-Aktivitäten, das Aktualisieren von Aktivitätskonfigurationen, das Verwalten von Traffic-Aufspaltungen, das Hinzufügen oder Entfernen von Varianten sowie das Aktivieren, Anhalten und Deaktivieren von Aktivitäten. Schreibvorgänge erfordern die Rolle des Editors oder höher und Aktivierung und Deaktivierung erfordern die Rolle der genehmigenden Person.
+++

+++Ist der Entwicklerzugriff erforderlich, um den MCP-Server zu verwenden?

Nein. Der MCP-Server wurde für Marketing- und technische Personas entwickelt. Marketing-Experten interagieren mit ihr über Eingabeaufforderungen in natürlicher Sprache in jedem unterstützten MCP-Client, und Entwickler können sie in Tools wie Claude Code oder Cursor verwenden.
+++

+++Werden [!DNL Adobe Target] Daten an den MCP-Client-Anbieter gesendet?

Wenn eine Eingabeaufforderung gesendet wird, kann der MCP-Client relevanten Kontext, einschließlich [!DNL Adobe Target] vom MCP-Server zurückgegebener Daten, zur Verarbeitung an sein Modell senden. Überprüfen Sie die Datenschutz- und Datenverarbeitungsrichtlinien des MCP-Client-Anbieters, bevor Sie eine Verbindung zu Produktionsdaten herstellen. Die Datenverarbeitung von Adobe unterliegt den [Datenschutzrichtlinien von Adobe](https://www.adobe.com/de/privacy.html) und den [Datenschutzbedingungen](https://www.adobe.com/go/dpt-ww).
+++

+++Können Schreibvorgänge zu unbeabsichtigten Änderungen an Live-Aktivitäten führen?

Schreib-Tools beinhalten Sicherheitsanmerkungen und Bestätigungs-Gates, sodass keine zustandsändernde Aktion ohne eine explizite Bestätigung durch den Benutzer ausgeführt wird. Adobe empfiehlt, Integrationen in einer Sandbox-Umgebung zu testen, bevor Sie Schreib-Tools in der Produktion verwenden, und alle MCP-initiierten Aktionen sorgfältig zu überprüfen, bevor Sie sie bestätigen.
+++

+++Welche Berechtigungen sind in [!DNL Adobe Target] erforderlich?

Die Rolle **Beobachter** oder höher gewährt Zugriff auf alle schreibgeschützten Tools. Die Rolle **Editor** oder höher ist für Schreib-Tools (Erstellen, Aktualisieren) erforderlich. Die Rolle **Genehmiger** ist für Tools zur Statusänderung (aktivieren, deaktivieren) erforderlich. Wenden Sie sich im Zweifel an die aktuelle Zugriffsebene an den [!DNL Adobe Target]-Administrator.
+++

+++Kann der MCP-Server für mehrere Target-Organisationen oder -Eigenschaften verwendet werden?

Der MCP-Server beschränkt Vorgänge auf die Organisation, die mit den authentifizierten Adobe IMS-Anmeldeinformationen verknüpft ist. Mit Zugriff auf mehrere Eigenschaften innerhalb dieser Organisation listet das Tool `list_target_properties` sie auf, und die folgenden Anfragen können nach Eigenschaft gefiltert werden.
+++

## Verwandte Ressourcen {#mcp-related}

* [Erste Schritte](target-mcp-get-started.md)
* [Anwendungsbeispiele und exemplarische Vorgehensweisen](target-mcp-use-cases.md)
* [MCP Server Tools-Referenz](target-mcp-tools-reference.md)
* [Dokumentation zum Modellkontextprotokoll](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target] Admin-API-Referenz](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [Cursor-Dokumentation](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
