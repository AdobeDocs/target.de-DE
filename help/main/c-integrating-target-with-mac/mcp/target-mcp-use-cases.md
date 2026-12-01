---
solution: Target
product: target
title: Anwendungsbeispiele und exemplarische Vorgehensweisen für den Adobe Target MCP-Server
description: Erkunden Sie häufige Anwendungsfälle und schrittweise Anleitungen für den Adobe Target MCP-Server.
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
source-wordcount: '925'
ht-degree: 1%
---
# Anwendungsfälle und exemplarische Vorgehensweisen für den [!DNL Adobe Target] MCP-Server {#target-mcp-use-cases}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, welche Aufgaben der [!DNL Adobe Target] MCP-Server über Eingabeaufforderungen in natürlicher Sprache mit Beispielaufforderungen und den Tools ausführt, die der KI-Assistent verwendet.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Der MCP-Server [!DNL Adobe Target] steht allen Kunden in **Public Beta** zur Verfügung. Es wird derzeit in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** und **ChatGPT** unterstützt.

Der [!DNL Adobe Target] MCP-Server verarbeitet Aufgaben, die als Eingabeaufforderungen in natürlicher Sprache ausgedrückt werden, von Schnellsuchen bis hin zu mehrstufigen Analysen und Berichten.

>[!IMPORTANT]
>
>Das Model Context Protocol (MCP) ist ein aufstrebender Open-Source-Standard, der Sicherheits- oder Zuverlässigkeitsrisiken mit sich bringen kann. Adobe MCP-Server-Integrationen und die zugehörige Dokumentation werden ohne Mängelgewähr und ohne Gewährleistung jeglicher Art bereitgestellt.
>
>Die Verbindung von MCP-Clients oder -Servern mit Adobe-Produkten ist eine vom Kunden gewählte Konfiguration, und die Kunden sind dafür verantwortlich, die Sicherheit und Eignung jeder MCP-Integration zu bewerten. Adobe übernimmt keine Verantwortung für Probleme, die sich aus einer Fehlkonfiguration, einer fehlerhaften Verwendung des MCP, Sicherheitslücken in Drittanbieterimplementierungen oder unbeabsichtigten Aktionen ergeben, die über MCP-fähige Workflows ausgeführt werden.
>
>Um Risiken zu reduzieren, empfiehlt Adobe, Integrationen vor der produktiven Verwendung in einer Sandbox-Umgebung zu testen und alle MCP-initiierten Aktionen und Antworten sorgfältig zu überprüfen und zu validieren, bevor sie bestätigt oder sich auf sie verlassen.

## Anwendungsszenarien {#mcp-use-cases}

Im folgenden Beispiel werden Eingabeaufforderungen für die Hauptaufgaben des [!DNL Adobe Target] MCP-Servers angezeigt:

| Ziel | Beispiel-Eingabeaufforderung |
|---|---|
| **Status-Audit des Experiments** | „Welche A/B-Tests sind derzeit auf der Homepage aktiv? Anzeigen des Status, der Traffic-Zuordnung und der Ausführungsdauer jeder Aktivität.“ |
| **Leistungsüberprüfung** | „Zeigen Sie mir alle aktiven Tests, die statistische Signifikanz erreicht haben - welche Erlebnisse gewinnen?“ |
| **Umsatzanalyse** | „Rufen Sie den Bericht zu Bestellungen und Umsatz für die Aktivität AT4821 ab und fassen Sie zusammen, welches Erlebnis pro Besucher den meisten Umsatz generiert.“ |
| **A4T-Reporting** | „Rufen Sie den A4T-Bericht für meinen Checkout-Optimierungstest ab und fassen Sie die Analytics-seitigen Konversionsdaten zusammen.“ |
| **Aktivitätserkenntnisse** | „Erhalten Sie Einblicke in meinen Test für „Summer Sale Banner“ - wie sieht die Leistung aus und gibt es Anomalien?“ |
| **Zielgruppen-Management** | „Listen Sie alle Audiences auf, die mobile Benutzende ansprechen, und zeigen Sie mir, welchen Aktivitäten sie zugeordnet sind.“ |
| **QS und Vorschau** | „Generieren Sie QA-Vorschau-URLs für die Aktivität 12345, damit ich vor der Aktivierung alle Varianten überprüfen kann.“ |
| **Implementierungsprüfung** | „Welche Version von at.js ist konfiguriert und welche Antwort-Token sind derzeit aktiv?“ |
| **Audit ändern** | „Zeigen Sie mir alle Änderungen, die in den letzten 30 Tagen an der Aktivität 98765 vorgenommen wurden, und wer sie vorgenommen hat.“ |
| **Erstellen eines A/B-Tests** | „Erstellen Sie einen A/B-Test namens „Homepage Hero Image Test“ mit zwei Erlebnissen: „Kontrolle“ und „Variante“, die auf die homepage-hero mbox abzielen.“ |
| **Angebot erstellen** | „Erstellen Sie ein HTML-Angebot mit dem Namen „Banner für den Sommerverkauf“ und dem Werbebanner „20 % Rabatt auf alle Sommerartikel“.“ |
| **Zielgruppe erstellen** | „Erstellen Sie eine Audience mit dem Namen &#39;Mobile Visitors from California&#39;, die auf mobile Benutzende in Kalifornien abzielt.“ |
| **XT-Aktivität erstellen** | „Erstellen Sie eine Experience Targeting-Aktivität namens „Geo Personalization&quot;, die verschiedene Hero-Banner für Besuchende aus verschiedenen Regionen anzeigt.“ |
| **Aktivität planen** | „Aktualisieren Sie den Zeitplan für die Aktivität 12345, die am 1. Juni beginnen und am 30. Juni enden soll.“ |
| **Aktivieren oder Pausieren** | „Activity 12345 aktivieren“ oder „Startseiten-Hero-Test pausieren“. |
| **Traffic-Aufteilung aktualisieren** | „Ändern Sie die Traffic-Aufteilung für Aktivität 12345 auf 70 % Kontrolle und 30 % Variante A.“ |
| **Variante hinzufügen** | „Fügen Sie eine neue Variante mit dem Namen „Feiertagsthema“ mithilfe von 67890 zu A/B-12345 hinzu.“ |

<!-- | **Recommendations review** | "List all Recommendations criteria configured in this account and summarize the algorithm types in use." | -->

## exemplarische Vorgehensweisen für Anwendungsfälle {#mcp-use-case-walkthroughs}

In jeder exemplarischen Vorgehensweise wird eine allgemeine Aufgabe sowie das Tool angezeigt, mit dem der KI-Assistent diese abschließt.

+++Erstellen eines A/B-Tests

**Eingabeaufforderung:**
„Erstellen Sie einen A/B-Test namens „Homepage Hero Image Test“ mit zwei Erlebnissen: „Control“ zeigt den aktuellen Helden und „Variant“ zeigt ein neues Hero-Bild mit Sommerthema. Targeting der Homepage-Mbox.“

Der KI-Assistent verwendet das Tool `create_ab_activity`, um die Aktivität mit der beschriebenen Konfiguration zu erstellen. Das Tool gibt die ID der neuen Aktivität und eine Bestätigung der erstellten Erlebnisse zurück.

+++

+++Überprüfen der Leistung einer Aktivität

**Eingabeaufforderung:**
„Zeigen Sie mir die Leistungsmetriken für meine Aktivität „Checkout-Flussoptimierung“ in den letzten 30 Tagen.“

Der KI-Assistent verwendet `get_ab_performance_report` oder `get_xt_performance_report`, je nach Aktivitätstyp, um die Konversionsraten, Besucherzahlen und andere Metriken für das angegebene Zeitfenster abzurufen.

+++

+++Angebote verwalten

**Eingabeaufforderung:**
„Erstellen Sie ein HTML-Angebot mit dem Namen „Banner für den Sommerverkauf“ und einem Werbebanner, das „20 % Rabatt auf alle Sommerartikel“ enthält.“

Der KI-Assistent verwendet das Tool `create_target_offer`, um das Angebot mit dem angegebenen HTML-Inhalt zu erstellen, und gibt eine Bestätigung mit der ID des neuen Angebots zurück.

+++

+++Erstellen einer Zielgruppe

**Eingabeaufforderung:**
„Erstellen Sie eine Zielgruppe namens „Mobile Besucher aus Kalifornien“, die Benutzende auf Mobilgeräten mit Standort in Kalifornien anspricht.“

Der KI-Assistent verwendet das Tool `create_target_audience` mit aus der Beschreibung abgeleiteten Zielgruppenbestimmungsregeln.

+++

+++QA-Vorschau-Links erzeugen

**Eingabeaufforderung:**
„Generieren Sie Vorschau-URLs für 12345, damit ich jedes Erlebnis testen kann.“

Der KI-Assistent verwendet das Tool `preview_activity`, um anklickbare URLs zu generieren, die das Audience-Targeting umgehen, sodass jedes Erlebnis direkt im Browser angezeigt werden kann.

+++

+++Erstellen einer Erlebnis-Targeting-Aktivität

**Eingabeaufforderung:**
„Erstellen Sie eine Experience Targeting-Aktivität namens „Geo Personalization&quot;, die verschiedene Hero-Banner für Besuchende aus verschiedenen Regionen anzeigt.“

Der KI-Assistent verwendet `create_xt_activity`, um die Aktivität mit einer zielgruppenbasierten Erlebniszuordnung zu erstellen, die den beschriebenen Regionen folgt.

+++

+++Planen einer Aktivität

**Eingabeaufforderung:**
„Aktualisieren Sie den Zeitplan für die Aktivität 12345, die am 1. Mai beginnen und am 31. Mai enden soll.“

Der KI-Assistent verwendet das Tool `update_activity_schedule`, um das neue Start- und Enddatum auf die Aktivität anzuwenden.

+++

## Verwandte Ressourcen {#mcp-use-cases-related}

* [Überblick](target-mcp.md)
* [Erste Schritte](target-mcp-get-started.md)
* [MCP Server Tools-Referenz](target-mcp-tools-reference.md)
* [Dokumentation zum Modellkontextprotokoll](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target] Admin-API-Referenz](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-use-cases.md}}
