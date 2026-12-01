---
solution: Target
product: target
title: Adobe Target MCP-Server - Übersicht
description: Erfahren Sie, was der Adobe Target MCP-Server ist, welche wichtigen Funktionen er bietet und wie er eine Verbindung zu Ihrem KI-Assistenten herstellt.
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1029'
ht-degree: 0%
---
# [!DNL Adobe Target] MCP-Server {#target-mcp}

Mit der [!DNL Adobe Target] MCP-Integration können Sie A/B-Tests und Personalisierungsaktivitäten direkt von Ihrem KI-Assistenten aus überprüfen, analysieren und verwalten. Verwandeln Sie die Experimentier- und Personalisierungsdaten von [!DNL Target] in fremdsprachige Workflows - prüfen Sie Ihr Experimentierportfolio, prüfen Sie Leistungsberichte, erkunden Sie Zielgruppen und Angebote, erstellen Sie Aktivitäten und nehmen Sie Aktualisierungen vor, ohne in der Benutzeroberfläche zu navigieren oder API-Aufrufe zu schreiben.

>[!AVAILABILITY]
>
>Der [!DNL Adobe Target] MCP-Server wird derzeit in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** und **ChatGPT** unterstützt. In zukünftigen Versionen wird Unterstützung für weitere MCP-kompatible Anwendungen hinzugefügt.


## Was ist das Modell-Kontextprotokoll? {#mcp-overview}

Marketing- und Optimierungsteams verlassen sich zunehmend auf Chat-basierte Anwendungen und Entwickler-Tools - wie Anthropic Claude, OpenAI ChatGPT, Cursor und Microsoft Copilot Studio - um ihre tägliche Arbeit zu optimieren. Diese Anwendungen unterstützen das **Model Context Protocol (MCP)**, einen offenen Standard, mit dem Anwendungen Backend-Tools auf einheitliche Weise für große Sprachmodelle (LLMs) verfügbar machen können.

[!DNL Adobe Target] bietet jetzt einen MCP-Server, der Experimentier- und Personalisierungsvorgänge direkt in jeder MCP-kompatiblen Anwendung aufzeigt. [!DNL Adobe Target] fungiert als Entscheidungs- und Ausführungsebene, während der KI-Assistent das Argumentieren und Erläutern verarbeitet. So erhalten Teams schneller Zugriff auf Optimierungseinblicke, ohne durch mehrere Produktbildschirme zu navigieren oder Abfragen für die [!DNL Adobe Target] REST-API zu schreiben.


>[!IMPORTANT]
>
>Das Model Context Protocol (MCP) ist ein aufstrebender Open-Source-Standard, der Sicherheits- oder Zuverlässigkeitsrisiken mit sich bringen kann. Adobe MCP-Server-Integrationen und die zugehörige Dokumentation werden ohne Mängelgewähr und ohne Gewährleistung jeglicher Art bereitgestellt.
>
>Die Verbindung von MCP-Clients oder -Servern mit Adobe-Produkten ist eine vom Kunden gewählte Konfiguration, und die Kunden sind dafür verantwortlich, die Sicherheit und Eignung jeder MCP-Integration zu bewerten. Adobe übernimmt keine Verantwortung für Probleme, die sich aus einer Fehlkonfiguration, einer fehlerhaften Verwendung des MCP, Sicherheitslücken in Drittanbieterimplementierungen oder unbeabsichtigten Aktionen ergeben, die über MCP-fähige Workflows ausgeführt werden.
>
>Um Risiken zu reduzieren, empfiehlt Adobe, Integrationen vor der produktiven Verwendung in einer Sandbox-Umgebung zu testen und alle MCP-initiierten Aktionen und Antworten sorgfältig zu überprüfen und zu validieren, bevor sie bestätigt oder sich auf sie verlassen.

## Wichtigste Funktionen {#mcp-capabilities}

Der MCP-Server [!DNL Adobe Target] bietet Lese- und Schreibzugriff auf Aktivitäten, Zielgruppen, Angebote und die Implementierungskonfiguration. Mit der Integration können Sie:

* **Experimente überprüfen und prüfen** - Links zur Status-, Leistungs-, Änderungs- und QA-Vorschau für Aktivitäten abrufen, ohne in der Benutzeroberfläche zu navigieren.
* **Ergebnisse analysieren** - Abrufen von Performance-, Umsatz- und A4T-Berichten für A/B-, XT-, AP- und Auto-Target-Aktivitäten.
* **Aktivitäten erkunden** - Auflisten, Überprüfen und Analysieren von A/B- und XT-Aktivitäten.
* **Aktivitäten erstellen und aktualisieren** - Neue A/B- und Experience Targeting-Aktivitäten erstellen, Konfigurationen aktualisieren, Traffic-Aufspaltungen verwalten, Varianten hinzufügen oder entfernen und den Aktivitätsstatus steuern (aktivieren, pausieren, deaktivieren).
* **Erkunden und Verwalten von Audiences und Angeboten** - Auflisten, Überprüfen, Erstellen und Aktualisieren von Audiences, HTML-Angeboten und JSON-Angeboten.
* **Empfehlungen verwalten** - Kriterien, Sammlungen, Designs, Promotions und Ausschlüsse auflisten, untersuchen, erstellen und aktualisieren und den Produktkatalog durchsuchen. Erfordert eine Berechtigung für Target Premium.
* **Audit-Implementierung** - Überprüfen Sie die at.js-Einstellungen, Antwort-Token und den Revisionsverlauf pro Entität.

Der [!DNL Adobe Target] MCP-Server stellt 62 Tools in 11 Kategorien zur Verfügung - von der Aktivitätserstellung und Berichterstellung bis zur Zielgruppenverwaltung, QS-Vorschau und Recommendations-Konfiguration. Die vollständige Parameterreferenz finden Sie unter [MCP-Server-Tools-Referenz](target-mcp-tools-reference.md).

Informationen zu den Funktionen des [!DNL Adobe Target] MCP-Servers, einschließlich schrittweiser Anleitungen zu Eingabeaufforderungen, finden Sie unter [Anwendungsfälle und Anleitungen](target-mcp-use-cases.md).

Informationen zum Verbinden des [!DNL Adobe Target] MCP-Servers mit Ihrem KI-Assistenten - einschließlich Voraussetzungen, Client-spezifischer Konfiguration und Fehlerbehebung - finden Sie unter [Erste Schritte](target-mcp-get-started.md).

## Häufig gestellte Fragen {#mcp-faq}

+++Welche MCP-Clients werden unterstützt?

Der [!DNL Adobe Target] MCP-Server ist derzeit verfügbar für **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** und **ChatGPT**. Die Unterstützung für weitere MCP-kompatible Anwendungen kann in zukünftigen Versionen hinzugefügt werden.
+++

+++Auf welche [!DNL Adobe Target] Objekte kann ich über MCP zugreifen?

Sie können auf Aktivitäten (A/B, XT, AP), Zielgruppen, Angebote, Eigenschaften, Mboxes, Antwort-Token, at.js-Konfiguration, A4T-Berichte, den Entitätsüberarbeitungsverlauf und die Recommendations-Konfiguration (Kriterien, Sammlungen, Designs, Promotions, Ausschlüsse und Katalogsuche) zugreifen und diese verwalten. Der MCP-Server stellt 62 Tools bereit, die sowohl Lese- als auch Schreibvorgänge abdecken. Recommendations-Tools erfordern eine Berechtigung für Target Premium und sind nicht für Nicht-Premium-Konten verfügbar.
+++

+++Kann der MCP-Server Aktivitäten erstellen oder ändern?

Ja. Der MCP-Server unterstützt Schreibvorgänge, darunter das Erstellen von A/B- und Erlebnis-Targeting-Aktivitäten, das Aktualisieren von Aktivitätskonfigurationen, das Verwalten von Traffic-Aufspaltungen, das Hinzufügen oder Entfernen von Varianten sowie das Aktivieren, Anhalten und Deaktivieren von Aktivitäten. Für Schreibvorgänge ist die Editor-Rolle oder eine höhere Rolle erforderlich. Für die Aktivierung und Deaktivierung ist die Rolle der genehmigenden Person erforderlich.
+++

+++Benötige ich Entwicklerzugriff, um den MCP-Server zu verwenden?

Nein. Der MCP-Server ist sowohl für Marketing- als auch für technische Personas konzipiert. Marketing-Experten können damit interagieren, indem sie natürliche Spracheingaben in jedem unterstützten MCP-Client verwenden, während Entwickler sie in Tools wie Claude Code oder Cursor verwenden können.
+++

+++Werden meine [!DNL Adobe Target]-Daten an den MCP-Client-Anbieter gesendet?

Wenn Sie eine Eingabeaufforderung senden, kann der MCP-Client relevante Kontextdaten (einschließlich [!DNL Adobe Target] vom MCP-Server zurückgegebener Daten) zur Verarbeitung an sein Modell senden. Überprüfen Sie die Datenschutz- und Datenverarbeitungsrichtlinien Ihres MCP-Client-Anbieters, bevor Sie eine Verbindung zu Produktionsdaten herstellen. Die Datenverarbeitung in Adobe unterliegt den [Adobe-Datenschutzrichtlinien](https://www.adobe.com/de/privacy.html) und [Datenschutzbestimmungen](https://www.adobe.com/go/dpt-ww).
+++

+++Können Schreibvorgänge zu unbeabsichtigten Änderungen an Live-Aktivitäten führen?

Schreib-Tools beinhalten Sicherheitsanmerkungen und Bestätigungs-Gates, sodass keine zustandsändernde Aktion ohne explizite Benutzerbestätigung ausgeführt wird. Adobe empfiehlt, Integrationen in einer Sandbox-Umgebung zu testen, bevor Sie Schreib-Tools in der Produktion verwenden, und alle MCP-initiierten Aktionen sorgfältig zu überprüfen, bevor Sie sie bestätigen.
+++

+++Welche Berechtigungen benötige ich in [!DNL Adobe Target]?

Die **Beobachterrolle** oder höher gewährt Zugriff auf alle schreibgeschützten Tools. Für Schreib-Tools (Erstellen, Aktualisieren) ist die Rolle **Editor** oder höher erforderlich. Für Tools zur Statusänderung (aktivieren, deaktivieren) ist die Rolle **Genehmiger** erforderlich. Wenden Sie sich an Ihren [!DNL Adobe Target]-Administrator, wenn Sie sich bezüglich Ihrer aktuellen Zugriffsebene nicht sicher sind.
+++

+++Kann ich den MCP-Server für mehrere Target-Organisationen oder -Eigenschaften verwenden?

Der MCP-Server führt Vorgänge für die Organisation durch, die mit Ihren authentifizierten Adobe IMS-Anmeldeinformationen verknüpft ist. Wenn Sie Zugriff auf mehrere Eigenschaften innerhalb dieser Organisation haben, können Sie mit dem Tool `list_target_properties` eine Abfrage nach Eigenschaften durchführen und nachfolgende Anfragen entsprechend filtern.
+++

## Verwandte Ressourcen {#mcp-related}

* [Erste Schritte](target-mcp-get-started.md)
* [Anwendungsbeispiele und exemplarische Vorgehensweisen](target-mcp-use-cases.md)
* [MCP Server Tools-Referenz](target-mcp-tools-reference.md)
* [Dokumentation zum Modellkontextprotokoll](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target] Admin-API-Referenz](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [Cursor-Dokumentation](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
