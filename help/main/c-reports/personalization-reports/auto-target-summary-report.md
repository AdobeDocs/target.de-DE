---
keywords: Berichte;automatisches Targeting;automatisches Targeting;AT;Bericht
description: Erfahren Sie, wie der Zusammenfassungsbericht für automatisches Targeting in Adobe Target interpretiert wird. Von diesem Bericht aus können Sie zu den Berichten Automatisierte Segmente und Wichtige Attribute wechseln.
title: Wie verwende ich den automatischen Targeting- Zusammenfassungsbericht?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 098fcc0e-8e17-4898-ab2f-ec74472562ff
TQID: 'https://experienceleague.adobe.com/de9ST0undYRSL-BMmwEhvbU7PsfHgYieNAWY-qsQ-Z8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '666'
ht-degree: 35%
---
# [!UICONTROL Automatisches Targeting-(AT)-Zusammenfassungsbericht]

Informationen zur Interpretation der [!UICONTROL Berichte mit automatischem Targeting] in [!DNL Adobe Target].

>[!NOTE]
>
>[!UICONTROL Automatisches Targeting] ist als Teil der [!DNL Target Premium]-Lösung verfügbar. Sie ist nicht in [!DNL Target Standard] ohne [Target Premium-Lizenz](/help/main/c-intro/intro.md#premium) enthalten.

So zeigen Sie die Berichte [!UICONTROL Automatisches Targeting - Zusammenfassung] an:

1. Klicken Sie auf der Seite [!UICONTROL Aktivitäten] auf die gewünschte [!UICONTROL automatische Targeting]-Aktivität.

   Wenn Sie viele Aktivitäten haben, klicken Sie auf das Symbol Filtern ( ![Filtersymbol](/help/main/assets/icons/Filter.svg) ), um die Liste zu filtern, indem Sie Optionen aus den Dropdownlisten [!UICONTROL Typ], [!UICONTROL Status], [!UICONTROL Reporting-Source], [!UICONTROL Experience Composer], [!UICONTROL Metriktyp] und [!UICONTROL Aktivitäts-Source] auswählen.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Berichte]** und dann auf das gewünschte Symbol:

   * **[!UICONTROL Tabellenansicht]** ( ![Tabellenansichtssymbol](/help/main/assets/icons/Table.svg) )
   * **[!UICONTROL Diagrammansicht]** ( ![Symbol für Diagrammansicht](/help/main/assets/icons/GraphTrend.svg) )
   * **[!UICONTROL Automatisierte Segmente]** ( ![Bericht zu automatisierten Segmenten](/help/main/assets/icons/AutomatedSegment.svg) )
   * [!UICONTROL Wichtige Attribute]** ( ![Symbol für wichtige Attribute](/help/main/assets/icons/ViewList.svg) )

## Tabellenansicht

Tipps und Hinweise zur Interpretation Ihrer [!UICONTROL Berichte für automatisches Targeting]:

* Die verschiedenen Zeilen in der Tabelle helfen Ihnen, die Performance der Aktivität zu verstehen.

  * Die beiden obersten Zeilen der Tabelle auf der Berichtseite zeigen die Ergebnisse eines A/B-Tests zwischen den Besuchern, die dem Steuerelement zugewiesen wurden (d. h. zufällig bereitgestellte Erlebnisse), und den Besuchern, die dem Personalisierungsalgorithmus zugewiesen wurden. Diese Informationen können verwendet werden, um zu messen, wie der Personalisierungsalgorithmus im Vergleich zur zufällig bereitgestellten Kontrolle ausgeführt wurde.
  * In den restlichen Zeilen werden Ergebnisse auf Erlebnisebene angezeigt. Für jedes Erlebnis gibt es einen Vergleich zwischen der durchschnittlichen Antwort der Besucher, denen dieses Erlebnis als eine zufallsgestützte Kontrolle angezeigt wird, und der durchschnittlichen Antwort der Besucher, denen das Erlebnis mit dem Personalisierungsalgorithmus angezeigt wird.

* Das grüne Häkchensymbol neben den einzelnen Erlebnissen im Bericht gibt an, dass für dieses Erlebnis ein Modell für das personalisierte maschinelle Lernen generiert wurde. Das Uhrensymbol gibt an, dass nicht genügend Traffic verarbeitet wurde, um das Modell zu erstellen.

  * Da das Modell pro Erlebnis erstellt wird, ist es möglich, dass ein Modell für einige Erlebnisse mit einem grünen Häkchen und andere mit einem Uhrensymbol angezeigt werden.
  * In diesem Fall wird den Erlebnissen mit nicht erstellten Modellen zusätzlicher Traffic gesendet, um die Geschwindigkeit der Aktivität zu erhöhen, für die für alle Erlebnisse Modelle erstellt sind.
  * Es müssen mindestens zwei Erlebnisse mit erstellten Modellen (grünes Häkchen) vorhanden sein, damit die Personalisierung gestartet wird.

* Der Vergleich der Konversionsrate von Erlebnis A mit der von Erlebnis B ist in [!UICONTROL automatischem Targeting] nicht richtig. Es stellt sich die Frage, ob Erlebnis A eine bessere Leistung erzielt, wenn es intelligent bereitgestellt wird, als wenn es auf zufällige Weise bereitgestellt wird (d. h. im Vergleich zur Kontrolle). Marketer sollten die Steigerungen einzelner Erlebnisse vorsichtig interpretieren, da der Personalisierungsalgorithmus versucht, die Optimierung für die Erfolgsmetrik über die gesamte Aktivität und nicht für jedes einzelne Erlebnis vorzunehmen.
* Für Erlebnisse mit der höchsten Steigerung kann davon ausgegangen werden, dass dort die höchste Differenzierung der Population vorliegt. Das heißt, der Algorithmus hat ein Segment gefunden, das dieses bestimmte Erlebnis am meisten mag.
* Die verschiedenen Spalten in der Tabelle zeigen die Anzahl der Besuche, die Konversionsrate, den durchschnittlichen Anstieg und das Konfidenzniveau sowie die Konfidenz. Weitere Informationen finden Sie unter [Statistische Berechnungen in A/B-Tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## Grafikansicht

Verwenden Sie die beiden Dropdown-Listen, um die gewünschten Metriken, die Zählmethodik und mehr auszuwählen. Weitere Informationen finden Sie unter [Berichtseinstellungen - Übersicht](/help/main/c-reports/c-report-settings/report-settings.md):

## Automatisierte Segmente

Dieser Bericht zeigt, wie verschiedene Besucher unterschiedlich auf die Angebote/Erlebnisse in Ihrer AP/AT-Aktivität reagieren. Dieser Bericht zeigt, wie verschiedene von den Personalisierungsmodellen [!DNL Target] definierte automatisierte Segmente auf die Angebote/Erlebnisse in der Aktivität reagiert haben.

Weitere Informationen finden Sie im Bericht [Automatisierte Segmente](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md).

## Wichtige Attribute

Dieser Bericht zeigt, wie in verschiedenen Aktivitäten verschiedene Attribute für die Personalisierungsentscheidung des Modells mehr (oder weniger) wichtig sind. Dieser Bericht stellt die wichtigsten Attribute, die das Modell beeinflusst haben, und ihre relative Bedeutung dar.

Weitere Informationen finden Sie im Bericht [Wichtige Attribute](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}
