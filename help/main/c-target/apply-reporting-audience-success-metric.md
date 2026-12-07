---
keywords: Targeting; Zielgruppe; Berichterstellung; Erfolgsmetrik
description: Erfahren Sie, wie Sie in [!DNL Adobe Target] eine Erfolgsmetrik auswählen, die den Benutzer für die Reporting-Zielgruppe qualifiziert.
title: Kann ich eine Reporting-Zielgruppe auf eine Erfolgsmetrik anwenden?
feature: Success Metrics
role: User
level: Intermediate
exl-id: 6b2f6669-6178-4da4-850d-8b1ce796a50d
TQID: 'https://experienceleague.adobe.com/n3iyCzlY5oDOrCEqvo6nO51PvknlySPCMasQZ0JfIEM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 6%
---
# Anwenden einer Reporting-Zielgruppe auf eine Erfolgsmetrik {#apply-reporting-audience}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine berichtende Zielgruppe auf eine Erfolgsmetrik anwenden, sodass die Berichterstellung ab dem ausgewählten Zeitpunkt der Aktivität Daten für diese Zielgruppe anzeigt.

>[!ENDSHADEBOX]

Für alle Aktivitäten wird in der Dropdown-Liste **[!UICONTROL Angewendet um]** eine Zielgruppe auf eine Erfolgsmetrik angewendet, sodass Berichtszahlen nach Erreichen der Metrik und für nachfolgende Aktionen angezeigt werden können. Eine Aktivität zielt beispielsweise auf alle Besucher ab, die von der Startseite aus eintreten und die Konversionsseite erreichen. Um einen Drilldown für die Besucher durchzuführen, die vor der Konvertierung mehr als 50 USD in den Warenkorb gelegt haben, wenden Sie die Zielgruppe auf die Erfolgsmetrik an, die an diesem Punkt erreicht wird.

Bild zu ![success_metric](assets/success_metric.png)

## Auswählen, wo die Audience gilt {#applied-at}

Die Dropdown-Liste **[!UICONTROL Angewendet um]** enthält möglicherweise drei Kategorien. Jede Kategorie entspricht einer Mbox, die der Besucher erreicht haben muss.

| Kategorie | Der Besucher muss erreicht haben |
| --- | --- |
| Alle Besucher der Aktivität | Eine Mbox auf der Einstiegsseite der Aktivität |
| Nur Besucher, die einen bestimmten Schritt in der Aktivität erreichen | Eine Mbox, die einen Punkt in der Mitte der Aktivität definiert |
| Nur Besucher, die eine Konversion erreichen | Die Konversions-Mbox am Ende der Aktivität |

>[!NOTE]
>
>[Erfolgsmetriken](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) sind nur verfügbar, wenn sie für die Aktivität konfiguriert sind. Wenn keine Erfolgsmetriken definiert sind, zeigt die Dropdown-Liste nur zwei Optionen an: **[!UICONTROL Kampagneneintrag]** und **[!UICONTROL Konversion]**.

## Filtern der Daten durch die Audience {#how-it-filters}

Die Metriken werden in der Aktivitätsdefinition in ihrer Reihenfolge berücksichtigt, wobei das **[!UICONTROL Primäre Ziel]** das letzte ist. Nur die Erfolgsmetriken, die mit der Erfolgsmetrik beginnen, auf die die Zielgruppe angewendet wird, zeigen Berichtsdaten, die nach Zielgruppe segmentiert sind. Die Erfolgsmetriken, die davor liegen, werden nicht nach Zielgruppe segmentiert und zeigen alle Besucherdaten an.

Nehmen wir zum Beispiel eine Aktivität mit Erfolgsmetrik1, Erfolgsmetrik2, Erfolgsmetrik3 und dem Primären Ziel. Die Berichterstellung für Audience1 ist auf „Eintritt“ und für Audience2 auf Erfolgsmetrik2 festgelegt. Die Zielgruppen filtern die Berichtsdaten wie folgt:

|  | Besuchern | Erfolgsmetrik1 | Erfolgsmetrik2 | Erfolgsmetrik3 | Primäres Ziel |
|---|---|---|---|---|---|
| Audience1 | Angewendet | Angewendet | Angewendet | Angewendet | Angewendet |
| Audience2 | Nicht angewendet | Nicht angewendet | Angewendet | Angewendet | Angewendet |

## Anzeigen der Segmentierung in Berichten {#view-segmentation}

Um die Segmentierung im Reporting anzuzeigen, wählen Sie die gewünschte Zielgruppe aus der Dropdown-Liste **[!UICONTROL Zielgruppe]** im Bericht der Aktivität aus.

![reporting_audience_dropdown image](assets/reporting_audience_dropdown.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}
