---
keywords: KI-Einblicke;Experimentation Accelerator;Opportunities;Aktivitätsübersicht
description: In der Übersicht zu Adobe Target-Aktivitäten erfahren Sie, wie Sie KI-generierte Einblicke und Optimierungsmöglichkeiten aus Experimentation Accelerator verwenden.
title: KI-Einblicke in die Aktivitätsübersicht
feature: Activities
role: User
level: Intermediate
badge: label="Beta" type="Informative"
source-git-commit: 5c3a0070479fafcf7a8f7591c1afba29adbf6449
workflow-type: tm+mt
source-wordcount: '881'
ht-degree: 31%
---
# KI-Erkenntnisse {#ai-insights}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie das Menü **[!UICONTROL KI-Einblicke]** der [!DNL Adobe Target] **[!UICONTROL Aktivitätsübersicht]** verwenden können, um die Experimentergebnisse zu überprüfen, Abwandlungen zu vergleichen und Optimierungsmöglichkeiten zu identifizieren.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Die Funktion für KI-Einblicke ist derzeit als Beta-Funktion verfügbar.
></br>
>Der Abschnitt **[!UICONTROL KI-Einblicke]** ist nur für **[!UICONTROL A/B-Test]**-Aktivitäten mit **[!UICONTROL manueller]** Traffic-Zuordnung verfügbar.

Das Menü **[!UICONTROL KI-Einblicke]** in Ihrer **[!UICONTROL Aktivitätsübersicht]** bietet Zugriff auf Einblicke und Optimierungsmöglichkeiten. Verwenden Sie diese Registerkarte, um das Experiment zu überprüfen, Abwandlungen zu vergleichen und Änderungen zu identifizieren, die die Konversionsraten verbessern könnten.

Das Banner **[!UICONTROL Aktivitätsstatus]** der Registerkarte **[!UICONTROL KI-Einblicke]** zeigt den Status der Aktivität, Empfehlungen und Warnungen an, um Sie bei der Entscheidung über den nächsten Schritt zu unterstützen:

* **Status**: Die statistische Signifikanz, das führende Erlebnis und die geschätzte Zeit bis zur Signifikanz.
* **[!UICONTROL Empfehlung]**: Der vorgeschlagene nächste Schritt, z. B. das Beenden der Aktivität und die Bereitstellung des erfolgreichsten Erlebnisses oder das Beenden einer Aktivität, die wahrscheinlich keine Bedeutung erreicht.
* **Warnungen**: Probleme wie fehlende Ansichten oder Ergebnisse, verlangsamter Traffic oder eine hohe negative Steigerung.

Die Empfehlungen dienen nur zu Informationszwecken. [!DNL Target] beendet keine Aktivität und stellt auch kein Erlebnis nicht automatisch bereit.

![](assets/ai-insights-activity-status.png)

## Setup für KI-Erkenntnisse und Möglichkeiten

>[!CONTEXTUALHELP]
>id="target_ai_insights"
>title="Erkenntnisse"
>abstract="Erkenntnisse sind KI-generierte Ergebnisse, die verfügbar werden, wenn Ihr Experiment statistische Signifikanz erreicht."

>[!CONTEXTUALHELP]
>id="target_ai_insights_primary_metric"
>title="Primäre Metrik"
>abstract="Die primäre Metrik wird automatisch aus den Reporting-Einstellungen abgerufen. Um Änderungen vorzunehmen, ändern Sie die Zielmetrik unter „Ziele und Einstellungen“."

>[!CONTEXTUALHELP]
>id="target_ai_insights_hypothesis"
>title="Hypothese"
>abstract="Die Hypothese ist eine von Ihnen definierte Aussage, die das erwartete Ergebnis des Experiments erklärt. Geben Sie eine Beschreibung dessen an, was wo geändert wird, und von welcher Metrik Sie sich erwarten, dass sie sich ändert und wie."

>[!CONTEXTUALHELP]
>id="target_ai_insights_treatment_details"
>title="Erlebnisdetails"
>abstract="Erlebnisdetails zeigen Bilder davon, wie ein Erlebnis aussieht, wenn eine Person dafür qualifiziert ist. Sie können diese Bilder für alle Experimente überprüfen. Bei einigen Experimenten werden Sie möglicherweise aufgefordert, das Bild zu bestätigen oder es bei Bedarf zu ersetzen."

>[!CONTEXTUALHELP]
>id="target_ai_insights_primary_metric"
>title="Primäre Metrik"
>abstract="Die primäre Metrik wird automatisch aus den Reporting-Einstellungen abgerufen. Um Änderungen vorzunehmen, ändern Sie die Zielmetrik unter „Ziele und Einstellungen“."

>[!CONTEXTUALHELP]
>id="target_ai_insights_hypothesis"
>title="Hypothese"
>abstract="Die Hypothese ist eine von Ihnen definierte Aussage, die das erwartete Ergebnis des Experiments erklärt. Geben Sie eine Beschreibung dessen an, was wo geändert wird, und von welcher Metrik Sie sich erwarten, dass sie sich ändert und wie."

>[!CONTEXTUALHELP]
>id="target_ai_insights_opportunities"
>title="Möglichkeiten"
>abstract="Experimentmöglichkeiten sind von der KI vorgeschlagene Abwandlungsideen, die auf von KI in Ihren Experiment-Screenshots und -Ergebnissen gefundenen Mustern basieren."

>[!CONTEXTUALHELP]
>id="target_ai_insights_treatment_details"
>title="Abwandlungsdetails"
>abstract="Abwandlungsdetails zeigen Bilder davon, wie eine Abwandlung aussieht, wenn eine Person für sie qualifiziert ist. Sie können diese Bilder für alle Experimente überprüfen. Bei einigen Experimenten werden Sie möglicherweise aufgefordert, das Bild zu bestätigen oder es bei Bedarf zu ersetzen."

Bevor Sie auf KI-generierte Einblicke und Opportunities zugreifen können, müssen Sie zunächst Ihre Aktivität einrichten, indem Sie die primären Metriken, Hypothesen und Erlebnis-Screenshots bestätigen.

Die primäre Metrik wird automatisch aus den Reporting-Einstellungen abgerufen und hängt davon ab, wie Sie Ihre Ziele und Einstellungen einrichten. Sie müssen die Hypothese im Bedienfeld KI-Einblicke erstellen. [Weitere Informationen](../c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md)

1. Öffnen Sie Ihre Aktivität in [!DNL Adobe Target].

1. Select verwendet das Menü **[!UICONTROL KI-Einblicke]**, um den Konfigurationsbereich zu öffnen.

1. Klicken Sie auf ![](assets/do-not-localize/Smock_Edit_18_N.svg), um eine Hypothese für Ihr Experiment zu erstellen.

   ![](assets/ai-insights-7.png)

1. Geben Sie Ihre Hypothese ein, indem Sie die vorgenommenen Änderungen beschreiben und erläutern, wie sie sich auf die primäre Metrik auswirken.

   Klicken Sie auf **[!UICONTROL Speichern]**.

1. Klicken Sie unter **[!UICONTROL Erlebnisdetails]** auf eine Karte, um einen Screenshot für Ihre Erlebnisse hinzuzufügen.

   >[!NOTE]
   >Einige Bilder werden möglicherweise bereits automatisch erfasst. Wenn ja, bestätigen Sie den Screenshot, indem Sie auf **[!UICONTROL Bestätigen]** klicken.

   ![](assets/ai-insights-1.png)

1. Select **[!UICONTROL Bild hochladen]**, um für jedes Erlebnis einen bevorzugten Screenshot aus Ihren lokalen Dateien hochzuladen.

   ![](assets/ai-insights-2.png)

1. Kopieren Sie den Vorschau-Link oder öffnen Sie ihn direkt, um eine Vorschau des Erlebnisses anzuzeigen.

1. Sobald für jedes Erlebnis ein Screenshot vorhanden ist, überprüfen Sie die Details und klicken Sie auf **[!UICONTROL Bestätigen]**, um die Einrichtung abzuschließen.

Nach Abschluss des Setups ist Ihre Aktivität bereit, Chancen zu generieren. Erkenntnisse werden verfügbar, nachdem das Experiment über ausreichende Daten für die statistische Validierung verfügt und die erforderlichen Experimentdetails bestätigt wurden.

## Erkenntnisse {#insights}

>[!CONTEXTUALHELP]
>id="target_ai_insights_insights"
>title="Erkenntnisse"
>abstract="Experimenterkenntnisse sind KI-generierte Ergebnisse, die verfügbar werden, wenn das Experiment statistische Signifikanz erreicht."

Experimenteinblicke sind KI-generierte Lerninhalte, die aus diesem Experiment abgeleitet werden. Diese Einblicke werden verfügbar, sobald das Experiment statistische Signifikanz erreicht hat, und bieten Kontext darüber, was zu seinem Erfolg beigetragen hat. Sie heben die wichtigsten Attribute hervor, die im erfolgreichsten Erlebnis vorhanden sind und sich vom Kontrollerlebnis unterscheiden und das Ergebnis wahrscheinlich beeinflussen.

1. Klicken Sie auf die Karte, um auf das Menü **[!UICONTROL Insights]** zuzugreifen.

   ![](assets/ai-insights-3.png)

1. Durchsuchen Sie Ihre KI-generierten Einblicke, um das Experiment zu lernen und das erfolgreichste Erlebnis mit dem Kontrollerlebnis zu vergleichen.

   ![](assets/ai-insights-4.png)

1. In **[!UICONTROL Wie hat dieses Erlebnis gewonnen?]**, überprüfen Sie die Details, um zu erklären, warum dieses Erlebnis die Kontrolle übertroffen hat.

## Möglichkeiten

>[!CONTEXTUALHELP]
>id="target_ai_insights_opportunities"
>title="Möglichkeiten"
>abstract="Experimentmöglichkeiten sind von der KI vorgeschlagene Erlebnisideen, die auf von KI in Ihren Experiment-Screenshots und -Ergebnissen gefundenen Mustern basieren."

Das Bedienfeld **[!UICONTROL Opportunities]** zeigt KI-generierte Empfehlungen an, die darauf ausgelegt sind, die Testleistung zu verbessern und sie an breiter gefasste Geschäftsziele und KPIs anzupassen.

1. Durchsuchen Sie die vorgeschlagenen Vertriebschancen und wählen Sie die aus, die Sie überprüfen möchten.

   ![](assets/ai-insights-5.png)

1. Select bietet die Möglichkeit, das Fenster „Opportunity-Details“ zu öffnen, in dem ein bestimmtes Erlebnis oder eine bestimmte Variante beschrieben wird. Diese Ansicht enthält:

   * Das aktuelle Erlebnisbild, das zum Generieren der Opportunity verwendet wird.

   * Eine KI-generierte Hypothese, die das erwartete Ergebnis des vorgeschlagenen Erlebnisses erklärt und warum es die Leistung verbessern kann.

   * Anleitungen zur Implementierung der Empfehlung in Ihrem Erlebnis und zur Messung der Wirkung auf die ausgewählte Metrik.

   ![](assets/ai-insights-6.png)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-ai-insights.md}}
