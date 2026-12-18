---
keywords: Adobe Target;Mitarbeiter;KI;Fähigkeiten;Experimentieren;Recommendations
title: Mitarbeiterqualifikationen für Adobe Target
description: Erfahren Sie mehr über die für Adobe Target verfügbaren Coworker-Fähigkeiten, einschließlich Aktivitätserkennung, Testerstellung, Analyse, Audience-Komposition und Empfehlungen zur Fehlerbehebung.
feature: Overview
role: User
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
source-git-commit: becb999cbae913fa02a5dc3b72e7fc3a8306f049
workflow-type: tm+mt
source-wordcount: '848'
ht-degree: 2%
---

# Mitarbeiterqualifikationen für Adobe Target {#coworker-skills}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Entdecken Sie die für Adobe Target verfügbaren Kolleg-Kenntnisse, einschließlich der Kenntnisse zum Untersuchen von Aktivitäten und Zielgruppen, Erstellen und Konfigurieren von Tests, Analysieren der Leistung, Erstellen von Zielgruppen und Verwalten von Recommendations.

>[!ENDSHADEBOX]

Mitarbeiter können mit ihren Fähigkeiten Adobe Target-Experten natürliche Sprache verwenden, um ihre Test- und Personalisierungsprogramme zu erkunden, Aktivitäten zu erstellen und zu konfigurieren, Ergebnisse zu analysieren und Bereitstellungsprobleme zu lösen. Beschreiben Sie im Kollegen-Chat die Aufgabe und überprüfen Sie dann die zurückgegebenen Empfehlungen, Konfigurationen oder Analysen, bevor Sie Maßnahmen ergreifen.

[!DNL Adobe Target] MCP-Tools und Coworker sind separat dokumentiert und bieten verschiedene Funktionen:

* [Target-MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md) dokumentiert die einzelnen Tools, die vom direkten MCP-Server verfügbar gemacht werden, einschließlich der unterstützten Aktivitätstypen, Parameter, Berechtigungen und Lese- oder Schreibbereiche.
* [Mitarbeiter](https://experienceleague.adobe.com/de/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview#target-activities-and-audiences) bietet eine separate Orchestrierungsschicht für natürliche Sprachen, die Funktionen kombinieren und zusätzliche Workflows anwenden kann.

In der folgenden Tabelle finden Sie einen allgemeinen Vergleich der zugehörigen Funktionen.

| Funktion | Ziel-MCP | Coworker |
|---|---|---|
| Auflisten von laufenden Experimenten, Zielgruppen, Angeboten oder kürzlich geänderten Elementen | Ja | Ja |
| Erstellen einer Automated Personalization-Aktivität | Nein | Nein |
| Erstellen einer Target-Zielgruppe | Ja | Ja |
| Erstellen einer VEC-Zielaktivität, einer Erlebnis-Targeting-Aktivität oder eines A/B-Tests | Ja | Ja |
| Erstellen einer Target Recommendations-Aktivität | Ja | Ja |
| Erstellen eines HTML- oder JSON-Angebots in Target | Ja | Ja |
| Suchen eines Seitenelements, das in einfacher Sprache beschrieben wird, und Anzeigen einer Vorschau einer Änderung vor dem Speichern | Nein | Ja |
| Verwenden eines AEM-Inhaltsfragments in einer Target-Aktivität | Nein | Ja |
| Empfehlung dessen, was funktioniert und was als Nächstes getestet werden soll | Keine oder allgemeine Ratschläge | Ja |

## Target-Modul {#target-plugin}

Unter dem Plug-in **Target** sind folgende Fähigkeiten verfügbar.

| Skill | Funktion | Beispiel-Eingabeaufforderungen |
|---|---|---|
| **Zielentitäten durchsuchen** | Ermöglicht die schreibgeschützte Erkennung, Überprüfung und Zählung von Target-Entitäten, einschließlich Aktivitäten, Zielgruppen, Angeboten und zugehöriger Konfigurationen. | „Listen Sie meine aktiven Aktivitäten auf.“<br>„Wie viele Aktivitäten werden derzeit ausgeführt?“<br>„Zeigen Sie mir die von dieser Aktivität verwendeten Zielgruppen und Angebote.“ |
| **Target-Aktivitäts-Urteil** | Bestimmt mithilfe von Signifikanzberechnungen und Konfigurationsprüfungen, ob eine Aktivität versandbereit ist, auf weitere Daten warten soll, beendet werden soll oder eine Fehlerbehebung erfordert. | „Soll ich diesen Test versenden?“<br>„Ist diese Aktivität bereit zum Anhalten?“<br>„Gibt es Probleme mit der aktuellen Aktivitätskonfiguration?“ |
| **Zielentitäten verwalten** | Erstellt und konfiguriert Aktivitäten und Angebote, generiert QA-URLs und verfasst oder optimiert Angebotsinhalte. | „Erstellen Sie einen A/B-Test für die Startseite.“<br>„Erstellen Sie ein Angebot für das wiederkehrende Besuchererlebnis.“<br>„Generieren Sie eine QA-URL für diese Aktivität.“ |
| **Target Visual Experience Composer** | Erstellt und bearbeitet Visual Experience Composer-Aktivitäten und deren Seitenbereitstellungs-Zielgruppen mit Vorschauen und Nachschauen. | „Erstellen Sie einen VEC A/B-Test für die Startseite.“<br>„Bearbeiten Sie die Hero-Überschrift in meiner VEC-Aktivität.“<br>„Erstellen Sie eine Zielgruppe für den Seitenversand für diese VEC-Aktivität.“ |
| **Target-Seite** | Liest eine Webseite, findet die beschriebenen Elemente und plant Änderungen mit einer Vorschau vor und nach der Vorschau und Ihrer Genehmigung vor dem Speichern. | „Was ist auf `<URL>`?“<br>„Suchen Sie die Hauptseite von CTA.“<br>„Ändern Sie den Hero CTA-Text in „Shop Summer“.“ |
| **Target-Aktivität einrichten** | Handbücher zur vollständigen Erstellung von A/B-, Erlebnis-Targeting- oder Visual Experience Composer-Aktivitäten, einschließlich Voraussetzungen, Zeitplan, Qualitätssicherung und Aktivierung. | „Helfen Sie mir, meinen ersten Test zu erstellen.“<br>„Was benötige ich, bevor ich eine Experience Targeting-Aktivität erstellen kann?“<br>„Führen Sie mich durch die Planung, Qualitätssicherung und Aktivierung dieser Aktivität.“ |
| **Target-Intelligenz** | Audits zielen auf Programme auf Risiken, Kollisionen, Fehlkonfigurationen, Hygieneprobleme und schnelle Erfolge ab. | „Meine Target-Aktivitäten überprüfen.“<br>„Kollisionen oder Konfigurationsrisiken in allen meinen Aktivitäten finden.“<br>„Welche schnellen Erfolge können die Hygiene meines Target-Programms verbessern?“ |
| **Target-Strategie** | Analysiert historische Zielgruppendaten für erfolgreichste Muster und empfiehlt zukünftige Tests. | „Was soll ich als Nächstes auf der Grundlage früherer Ergebnisse testen?“<br>„Welche Muster erscheinen in meinen Tests mit der höchsten Leistung?“<br>„Empfiehlt einen Folgetest auf der Grundlage der Ergebnisse dieser Aktivität.“ |
| **Zieltestgröße berechnen** | Plant A/B/N-Stichprobengröße, -dauer und erkennbare Steigerung für Konversions- und Umsatzmetriken mit Bonferroni-Korrektur für mehrere Vergleiche. | „Welche Stichprobengröße benötige ich?“<br>„Wie lange sollte ich diesen A/B-Test ausführen, um eine Steigerung von 5 % zu erkennen?“<br>„Welche nachweisbare Steigerung kann ich mit diesem Traffic messen?“ |
| **Target-Portfolio-Bericht** | Bietet schreibgeschützte, programmweite Performance-Rollups und Aktivitätstrend- und Momentum-Analysen. | „Welches sind meine besten und welches meine schlechtesten Tests?“<br>„Zeigen Sie mir die Leistungstrends meiner Aktivitäten.“<br>„Welche Aktivitäten haben in letzter Zeit an Dynamik gewonnen oder verloren?“ |
| **Zielgruppe erstellen** | Erstellt oder bearbeitet Target-native Zielgruppen aus Beschreibungen oder expliziten Regeln in natürlicher Sprache. | „Erstellen Sie eine Zielgruppe für wiederkehrende mobile Besucher.“<br>„Bearbeiten Sie diese Zielgruppe, um Besucher aus der organischen Suche einzuschließen.“<br>„Erstellen Sie eine Zielgruppe für Besucher, die die Preisseite angesehen haben.“ |
| **Target-Empfehlungen verwalten** | Verwaltet und verwendet Target Recommendations-Aktivitäten und -Konfigurationen. | „Erstellen Sie eine Recommendations-Aktivität.“<br>„Zeigen Sie mir meine Recommendations-Aktivitäten und -Konfigurationen an.“<br>„Aktualisieren Sie die Einstellungen für diese Recommendations-Aktivität.“ |
| **Target-Empfehlungen diagnostizieren** | Diagnostiziert Bereitstellungs-, Konfigurations-, Katalog- und Feed-Probleme für Recommendations. | „Warum werden meine Empfehlungen nicht angezeigt?“<br>„Diagnostizieren Sie die Feed- und Katalogkonfiguration für diese Recommendations-Aktivität.“<br>„Wirken sich Versand- oder Konfigurationsprobleme auf meine Empfehlungen aus?“ |

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
