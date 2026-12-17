---
keywords: Adobe Target;Mitarbeiter;KI;Fähigkeiten;Experimentieren;Recommendations
title: Mitarbeiterqualifikationen für Adobe Target
description: Erfahren Sie mehr über die Fähigkeiten von Mitarbeitern für Adobe Target, einschließlich Experimentanalyse, Aktivitätserstellung von einer Live-Seite, Audience-Komposition und Empfehlungen.
feature: Overview
role: User
level: Beginner, Intermediate
hide: true
source-git-commit: 654832fddd8037b8d0cab5e275a40aceec5d8ef8
workflow-type: tm+mt
source-wordcount: '1020'
ht-degree: 3%
---

# Mitarbeiterqualifikationen für Adobe Target {#coworker-skills}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Entdecken Sie die für Adobe Target verfügbaren Kolleg-Kenntnisse, einschließlich der Fähigkeiten zur Optimierung von Experimenten, zum Erstellen von Aktivitäten auf einer Live-Seite, zum Erstellen von Zielgruppen und zum Verwalten von Recommendations, und finden Sie den neuen Namen jeder vorherigen Fähigkeit.

>[!ENDSHADEBOX]

**Coworker-Seiten:**

* **Mitarbeiterqualifikationen für Adobe Target**
* [Mitarbeiter für Erlebnisoptimierung](/help/main/c-intro/coworker-experience-optimization-skills.md)
* [Mitarbeiter für Adobe Target](/help/main/c-intro/coworker-target-plugin-skills.md)

Mitarbeiter können mit ihren Fähigkeiten Adobe Target-Experten natürliche Sprache verwenden, um ihre Test- und Personalisierungsprogramme zu erkunden, Aktivitäten zu erstellen und zu konfigurieren, Ergebnisse zu analysieren und Bereitstellungsprobleme zu lösen. Die Kenntnisse sind in zwei Plug-ins gruppiert: **Erlebnisoptimierung** und **Adobe Target**. Beschreiben Sie im Kollegen-Chat die Aufgabe und überprüfen Sie dann die zurückgegebenen Empfehlungen, Konfigurationen oder Analysen, bevor Sie Maßnahmen ergreifen.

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
| Verwenden eines AEM-Inhaltsfragments in einer Target-Aktivität | Nein | Ja |
| Empfehlung dessen, was funktioniert und was als Nächstes getestet werden soll | Keine oder allgemeine Ratschläge | Ja |
| Analysieren von Adobe Journey Optimizer (Experimentation Accelerator)-Experimenten, einschließlich Bewertungen, Portfolios und Größenanpassung | Nein | Ja |

## Arbeiten mit Kollegen in Target {#coworker-howto}

Wenn Ihnen Ihre Organisation die Berechtigungen zur Verwendung von „Mitarbeiter“ gewährt hat, wählen Sie das Symbol „Mitarbeiter“ in der Kopfzeile der [!DNL Target]-Benutzeroberfläche, um diese zu öffnen. Das Bedienfeld „Mitarbeiter“ wird rechts neben der Seite geöffnet, an der Sie gerade arbeiten.

![Symbol für Kollegen in der Kopfzeile von Target](assets/coworker_entry.png)

Sie können Coworker auch von den Seiten aus starten, auf denen Sie in der [!DNL Target]-Benutzeroberfläche arbeiten:

* **Aktivitätenliste**: Select **[!UICONTROL Überprüfen Sie meine Live-Tests]**, damit Ihre Live-Aktivitäten von einem Kollegen überprüft werden, oder verwenden Sie das Menü **[!UICONTROL Mitarbeiter fragen]** neben einer Aktivität, um eine Frage dazu zu stellen. [Weitere Informationen](/help/main/c-activities/activities.md#coworker)
* **Umsetzbare Prioritäten**: Klicken Sie auf einer Karte auf die Schaltfläche „Mitarbeiter“, um einen Test zu diagnostizieren, einen Test zu überprüfen, einen Rollout zu planen, einen Test zu entwerfen, Personalisierungsoptionen zu erkunden oder nicht verwendete Zielgruppen zu überprüfen. [Weitere Informationen](/help/main/c-activities/actionable-priorities.md)
* **Audiences-Liste**: Verwenden Sie das Menü **[!UICONTROL Kollegen bitten]** neben einer in [!DNL Target] erstellten Audience, um ihre Regeln zu erläutern, eine verbesserte Kopie zu erstellen, sich überschneidende Audiences zu finden oder zu überprüfen, wo sie verwendet wird. [Weitere Informationen](/help/main/c-target/c-audiences/audiences.md#coworker)
* **Bibliothek mit Code-Angeboten**: Verwenden Sie das Menü **[!UICONTROL Mitarbeiter bitten]** neben einem Angebot, um es auf Fehler zu überprüfen, A/B-Testvarianten zu schreiben, es für Ihre Zielgruppen zu personalisieren, es in einen anderen Arbeitsbereich zu kopieren oder zu überprüfen, wo es verwendet wird. [Weitere Informationen](/help/main/c-experiences/c-manage-content/assets-working.md#coworker)
* **Recommendations-Feeds**: Wenn ein Feed-Upload fehlschlägt, wählen Sie **[!UICONTROL Mitarbeiter um Hilfe bitten]**, um Hilfe zur Behebung des Fehlers zu erhalten. [Weitere Informationen](/help/main/c-recommendations/c-products/feed-statuses.md)

## Kenntnisse nach Plug-in {#coworker-plugins}

Coworker bietet dedizierte Fähigkeiten in diesen beiden Plug-ins:

::::landing-cards-container
:::
![Symbol](https://cdn.experienceleague.adobe.com/icons/chart-line.svg?lang=de)

Erlebnisoptimierung

Planen, Auswerten und Verbessern von Tests in Adobe Target und Experimentation Accelerator (Adobe Journey Optimizer-Experimente).

[Erkunden von Fähigkeiten für die Erlebnisoptimierung](coworker-experience-optimization-skills.md)
:::

:::
![Symbol](https://cdn.experienceleague.adobe.com/icons/bullseye.svg?lang=de)

Adobe Target

Durchsuchen von Target-Ressourcen, Abrufen von Aktivitätsberichten und Verwalten von Aktivitäten, Audiences, Angeboten und Recommendations.

[Erkunden von Kompetenzen für Adobe Target](coworker-target-plugin-skills.md)
:::

::::

## Frühere Kenntnisse und deren Ersatz {#previous-skills}

Mehrere Qualifikationen wurden umbenannt, zusammengeführt oder aufgeteilt. Um die Qualifikation zu finden, die eine frühere ersetzt, verwenden Sie die folgende Tabelle.

| Vorherige Qualifikation | Ersetzt durch | Verwenden Sie die neue Kenntnisse, um |
|---|---|---|
| Durchsuchen von Zielentitäten | [Target-Browser](/help/main/c-intro/coworker-target-plugin-skills.md#target-browse) oder<br>[Optimierungs-Explorer](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer) | Suchen Sie nach Aktivitäten, Audiences, Angeboten und Berichten mit Target Durchsuchen Sie Target, oder verschaffen Sie sich mit dem Optimization Explorer einen Überblick über Target und Adobe Journey Optimizer. |
| Verwalten von Zielentitäten | [Target-Konfiguration](/help/main/c-intro/coworker-target-plugin-skills.md#target-configure) | Aktivitäten, Angebote und Audiences erstellen und aktualisieren und URLs für die QS-Vorschau generieren. |
| Visual Experience Composer in Target | [Target-Konfiguration](/help/main/c-intro/coworker-target-plugin-skills.md#target-configure) | Erstellen und bearbeiten Sie Aktivitäten von Visual Experience Composer, einschließlich einer Beschreibung einer Änderung auf einer Live-Seite. |
| Einrichten der Target-Aktivität | [Optimierungshandbuch](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-guide) | Lassen Sie sich Schritt für Schritt durch den Aufbau und den Start eines Tests führen. Das Handbuch beginnt mit einem Optimierungs-Blueprint. |
| Target-Strategie | [Optimierungs-Blueprint](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-blueprint)<br> oder [Optimierungs-Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio) | Entscheiden Sie, was Sie als Nächstes mit dem Optimierungs-Blueprint testen möchten, oder überprüfen Sie die Ergebnisse Ihrer vorherigen Tests mit Optimization Portfolio. |
| Target-Intelligenz | [Optimierungshygiene](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-hygiene) oder <br>[Optimierungs-Explorer](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer) | Überprüfen Sie Ihr Programm auf Kollisionen, Unordnung und Bereinigungsmöglichkeiten mit Optimierungshygiene, oder durchsuchen Sie KI-generierte Einblicke und Opportunities mit dem Optimierungs-Explorer. |
| Target-Aktivitätsergebnis | [Optimierungsergebnis](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-verdict) | Rufen Sie ein Schiff ab, warten Sie, stoppen Sie, reparieren Sie oder schließen Sie einen Anruf auf einem Test ab, der durch eine Signifikanzberechnung gestützt wird. Die neue Fähigkeit fügt das Ergebnis „Abschließen“ hinzu. |
| Berechnen der Zieltestgröße | [Optimierungsdimensionierung](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-sizing) | Finden Sie heraus, wie viele Besucher ein Test benötigt und wie lange er ausgeführt werden muss. |
| Target Portfolio-Bericht | [Optimierungs-Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio) | Überprüfen Sie den Zustand Ihres Optimierungsprogramms: Live-Experimente, historische Ergebnisse und Testreife. |
| Target-Empfehlungen durchsuchen | [Target-Empfehlungen durchsuchen](/help/main/c-intro/coworker-target-plugin-skills.md#browse-target-recommendations) | Durchsuchen und untersuchen Sie Ihre Recommendations-Kriterien, -Sammlungen, -Designs und -Kataloge. |
| Experiment-Explorer | [Optimierungs-Explorer](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer) | Suchen Sie Ihre Experimente, Aktivitäten und Tests, einschließlich Adobe Journey Optimizer-Experimenten. |
| Experimentanalyse | [Optimierungsergebnis](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-verdict) oder <br>[Optimierungs-Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio) oder <br>[Optimierungsursache](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-root-cause) | Sie erhalten ein Urteil über einen Test mit dem Ergebnis der Optimierung, überprüfen die Ergebnisse Ihres Programms mit Optimization Portfolio oder untersuchen eine Änderung an einer Metrik mit der Ursache der Optimierung. |
| Experiment-Stratege | [Optimierungs-Blueprint](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-blueprint) | Entscheiden Sie, was als Nächstes getestet werden soll, mit einer Blueprint, die bereit zum Erstellen ist. Die Generierung von Creative-Kopien ist für die neue Qualifikation nicht verfügbar. |
| Stichprobendimensionierung für Experimente | [Optimierungsdimensionierung](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-sizing) | Finden Sie heraus, wie viele Besucher ein Test benötigt und wie lange er ausgeführt werden muss. |
| Wissensdatenbank für Experimente | [Wissensdatenbank zur Optimierung](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-knowledge-base) | Durchsuchen Sie, was Ihr Team bereits gelernt hat, oder fügen Sie neue Ergebnisse hinzu, von denen Sie lernen können. |

Drei Fähigkeiten des Adobe Target-Plug-ins haben den Namen nicht geändert: [Zielgruppe erstellen](/help/main/c-intro/coworker-target-plugin-skills.md#compose-target-audience), [Target-Empfehlungen verwalten](/help/main/c-intro/coworker-target-plugin-skills.md#manage-target-recommendations) und [Target-Empfehlungen diagnostizieren](/help/main/c-intro/coworker-target-plugin-skills.md#diagnose-target-recommendations).

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
