---
keywords: Berichte;automatisches Targeting;automatisches Targeting;AT;Bericht
description: Erfahren Sie, wie der Zusammenfassungsbericht für automatisches Targeting in Adobe Target interpretiert wird. Von diesem Bericht aus können Sie zu den Berichten Automatisierte Segmente und Wichtige Attribute wechseln.
title: Wie verwende ich den automatischen Targeting- Zusammenfassungsbericht?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '699'
ht-degree: 5%
---
# [!UICONTROL Automatisches Targeting-(AT)-Zusammenfassungsbericht] {#auto-target-summary-report}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie den Bericht **[!UICONTROL Automatisches Targeting - Zusammenfassung]** anzeigen und interpretieren, der die Leistung personalisierter und zufällig bereitgestellter Erlebnisse vergleicht.

>[!ENDSHADEBOX]

Der Bericht **[!UICONTROL Automatisches Targeting - Zusammenfassung]** zeigt die Leistung des Personalisierungsalgorithmus einer **[!UICONTROL automatischen Targeting]**-Aktivität im Vergleich zu zufällig bereitgestellten Erlebnissen. Dies hilft Ihnen, die Ergebnisse der Aktivität in [!DNL Adobe Target] auszuwerten.

>[!NOTE]
>
>**[!UICONTROL Automatisches Targeting]** ist als Teil der [!DNL Target Premium]-Lösung verfügbar. Sie ist nicht in [!DNL Target Standard] ohne [Target Premium-Lizenz](/help/main/c-intro/intro.md#premium) enthalten.

## Anzeigen des Berichts

Der Bericht ist auf der Registerkarte **[!UICONTROL Berichte]** der Aktivität verfügbar.

1. Klicken Sie auf der Seite **[!UICONTROL Aktivitäten]** auf die gewünschte **[!UICONTROL automatische Targeting]**-Aktivität. Informationen zum Filtern einer langen Liste von Aktivitäten finden Sie unter [Anzeigen eines Berichts](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Klicken Sie auf die Registerkarte **[!UICONTROL Berichte]** und dann auf das Symbol der Ansicht, die Sie anzeigen möchten:

   | Symbol | Bericht |
   |--- |--- |
   | **[!UICONTROL Tabellenansicht]** ( ![Tabellenansichtssymbol](/help/main/assets/icons/Table.svg) ) | Der Bericht als Tabelle. Siehe [Tabellenansicht](#table-view). |
   | **[!UICONTROL Diagrammansicht]** ( ![Symbol für Diagrammansicht](/help/main/assets/icons/GraphTrend.svg) ) | Der Bericht als Diagramm. Siehe [Diagrammansicht](#graph-view). |
   | **[!UICONTROL Automatisierte Segmente]** ( ![Bericht zu automatisierten Segmenten](/help/main/assets/icons/AutomatedSegment.svg) ) | Der Bericht [**[!UICONTROL Automatisierte Segmente &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). |
   | **[!UICONTROL Wichtige Attribute]** ( ![Symbol für wichtige Attribute](/help/main/assets/icons/ViewList.svg) ) | Der Bericht [**[!UICONTROL Wichtige Attribute &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). |

## Tabellenansicht {#table-view}

In den folgenden Abschnitten finden Sie Tipps und Hinweise zur Interpretation der **[!UICONTROL Tabellenansicht]** eines **[!UICONTROL Berichts zum automatischen Targeting]**.

### Zeilen und Spalten der Tabelle

Die Zeilen der Tabelle helfen Ihnen, die Leistung der Aktivität zu verstehen:

* Die beiden obersten Zeilen zeigen die Ergebnisse eines A/B-Tests zwischen den Besucherinnen und Besuchern, die dem Steuerelement zugewiesen wurden (d. h. zufällig bereitgestellte Erlebnisse), und den Besucherinnen und Besuchern, die dem Personalisierungsalgorithmus zugewiesen wurden. Diese Informationen messen die Leistung des Personalisierungsalgorithmus im Vergleich zur zufällig bereitgestellten Steuerung.
* In den restlichen Zeilen werden Ergebnisse auf Erlebnisebene angezeigt. Für jedes Erlebnis wird die durchschnittliche Reaktion der Besucher, denen dieses Erlebnis als zufällig bereitgestellte Kontrolle angezeigt wurde, mit der durchschnittlichen Reaktion der Besucher verglichen, denen das Erlebnis durch den Personalisierungsalgorithmus angezeigt wurde.

Die Spalten der Tabelle zeigen die Anzahl der Besuche, die Konversionsrate, den durchschnittlichen Anstieg und das Konfidenzniveau sowie die Konfidenz. Weitere Informationen finden Sie unter [Statistische Berechnungen in A/B-Tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

### Modellsymbole

Ein grünes Häkchensymbol neben einem Erlebnis zeigt an, dass für dieses Erlebnis ein Modell für personalisiertes maschinelles Lernen generiert wurde. Ein Uhrensymbol zeigt an, dass nicht genügend Traffic bereitgestellt wurde, um das Modell zu erstellen.

Das Modell wird pro Erlebnis erstellt, sodass einige Erlebnisse ein grünes Häkchen und andere ein Uhrensymbol anzeigen können. In diesem Fall wird zusätzlicher Traffic an die Erlebnisse mit nicht erstellten Modellen gesendet, um die Erstellung von Modellen für alle Erlebnisse zu beschleunigen. Mindestens zwei Erlebnisse müssen Modelle erstellt haben (grünes Häkchen), damit die Personalisierung gestartet wird.

### Interpretieren der Steigerung

* Der Vergleich der Konversionsrate von Erlebnis A mit der von Erlebnis B ist in **[!UICONTROL automatischem Targeting]** nicht richtig. Die Frage ist, ob Erlebnis A besser funktioniert, wenn es auf intelligente Weise bereitgestellt wird, als wenn es auf zufällige Weise bereitgestellt wird (mit anderen Worten, gegenüber der Kontrolle). Seien Sie vorsichtig, wenn Sie die Steigerung einzelner Erlebnisse interpretieren, da der Personalisierungsalgorithmus versucht, die Erfolgsmetrik über die gesamte Aktivität und nicht über jedes einzelne Erlebnis zu optimieren.
* Für Erlebnisse mit der höchsten Steigerung kann davon ausgegangen werden, dass dort die höchste Differenzierung der Population vorliegt. Das heißt, der Algorithmus hat ein Segment gefunden, das dieses bestimmte Erlebnis am meisten bevorzugt.

## Grafikansicht {#graph-view}

Verwenden Sie die beiden Dropdown-Listen des Diagramms, um die gewünschten Metriken, die Zählmethodik und mehr auszuwählen. Weitere Informationen finden Sie unter [Erste Schritte mit Berichteinstellungen](/help/main/c-reports/c-report-settings/report-settings.md).

## Berichte zu Personalization Insights

Die Symbole **[!UICONTROL Automatisierte Segmente]** und **[!UICONTROL Wichtige Attribute]** öffnen die beiden **[!UICONTROL Personalization Insights]**-Berichte. Der Bericht **[!UICONTROL Automatisierte Segmente]** zeigt, wie automatisierte Segmente, die von den [!DNL Target] Personalisierungsmodellen definiert wurden, auf die Angebote und Erlebnisse in der Aktivität reagiert haben. Der Bericht **[!UICONTROL Wichtige Attribute]** zeigt die wichtigsten Attribute an, die das Modell beeinflusst haben, sowie ihre relative Bedeutung. Weitere Informationen finden Sie unter [Personalization Insights-Berichte](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md).

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}
