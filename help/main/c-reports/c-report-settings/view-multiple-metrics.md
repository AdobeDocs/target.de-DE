---
keywords: Target;Berichte;Berichteinstellungen;mehrere Metriken;Metriken;angezeigte Metriken;ausgeblendete Metriken
description: Erfahren Sie, wie Sie mit Adobe Target mehrere Metriken auswählen, die in einem Bericht angezeigt werden sollen.
title: Wie kann ich mehrere Metriken in einem Bericht anzeigen?
feature: Reports
role: User
level: Beginner
exl-id: 8d8aedd8-4583-4131-8ae0-df14e071940a
TQID: 'https://experienceleague.adobe.com/mXLlrS1wwfISfxWxq2c-sMDJP1vqxQjbqM-DsLJK9bY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 17%
---
# Anzeigen mehrerer Metriken in einem Bericht {#view-multiple-metrics}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mehrere Metriken auswählen, die in einem Bericht angezeigt werden sollen, und wie Sie sie in den Tabellen- und Diagrammansichten anzeigen können.

>[!ENDSHADEBOX]

Sie können mehrere Metriken auswählen, die in einem [!DNL Adobe Target]-Bericht angezeigt werden sollen. Die ausgewählten Metriken werden sowohl in der **[!UICONTROL Tabellenansicht]** als auch in der **[!UICONTROL Diagrammansicht]** des Berichts angezeigt.

## Zu beachten

Beachten Sie beim Arbeiten mit mehreren Metriken in Berichten die folgenden Informationen:

* Die Möglichkeit, mehrere Metriken anzuzeigen, ist nur für die Aktivitäten [A/B-Test](/help/main/c-activities/t-test-ab/test-ab.md), [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) und [Erlebnis-Targeting](/help/main/c-activities/t-experience-target/experience-target.md) (XT) verfügbar.
* Einem Bericht können nicht mehr als 20 Metriken für eine Aktivität hinzugefügt werden, die [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) verwendet. Für Aktivitäten, die *nicht* A4T verwenden, können Sie so viele Metriken zu Berichten hinzufügen, wie Sie in Ihrer Aktivität haben.
* Sie können die Option [Herunterladen](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) nicht verwenden, um Berichte in CSV herunterzuladen, wenn Sie mehrere Metriken ausgewählt haben. Sie müssen eine einzelne Metrik auswählen, um die Option **[!UICONTROL Herunterladen]** zu aktivieren.
* Es können nicht mehrere Metriken für Aktivitäten angezeigt werden, die vor der Version vom 30. Juli 2015 (0) erstellt wurden.[!DNL Target]

## Metriken in Select {#select-multiple-metrics}

Die anzuzeigenden Metriken werden aus der Dropdown-Liste **[!UICONTROL Berichtsmetrik]** des Berichts ausgewählt.

1. Möchten Sie einen Bericht anzeigen, klicken Sie auf **[!UICONTROL Aktivitäten]**, wählen Sie die gewünschte Aktivität aus der Liste aus und klicken Sie auf die Registerkarte **[!UICONTROL Berichte]**.
1. Klicken Sie auf die Dropdownliste **[!UICONTROL Berichtsmetrik]**, um die Listen **[!UICONTROL Angezeigte Metriken]** und **[!UICONTROL Ausgeblendete Metriken]** anzuzeigen.

   Sie können das Feld **[!UICONTROL Suchen]** verwenden, um schnell die verfügbaren Metriken zu finden, die der Liste **[!UICONTROL Angezeigte Metriken]** hinzugefügt werden können. Sie können mehrere Metriken sowohl in der **[!UICONTROL Tabellenansicht]** als auch in der **[!UICONTROL Diagrammansicht]** des Berichts auswählen.

   ![Dropdown-Liste der Berichtsmetriken mit den Listen Angezeigte Metriken und Ausgeblendete Metriken](/help/main/c-reports/c-report-settings/assets/multiple_metrics.png)

1. Verschieben Sie die gewünschten Metriken aus der Liste **[!UICONTROL Ausgeblendete Metriken]** in die **[!UICONTROL angezeigten Metriken]**.

1. (Optional) Ziehen Sie die Metriken per Drag-and-Drop in die Liste **[!UICONTROL Angezeigte Metriken]** in der gewünschten Reihenfolge. Die ausgewählte Reihenfolge wird in der **[!UICONTROL Tabellenansicht]** und der **[!UICONTROL Diagrammansicht]** angezeigt. Wenn Sie eine Metrik aus der Liste **[!UICONTROL Angezeigte Metriken]** entfernen möchten, bewegen Sie Ihren Mauszeiger über die Metrik und klicken Sie dann auf das **X**-Symbol.

1. Klicken Sie auf **[!UICONTROL Speichern]**, wenn Sie fertig sind.

## Anzeigen der Metriken {#view-the-metrics}

Nachdem Sie die Auswahl gespeichert haben, zeigt der Bericht die ausgewählten Metriken an. Wie Sie mit ihnen arbeiten, hängt von der Ansicht ab.

### Tabellenansicht

Wenn Sie den Bericht in der **[!UICONTROL Tabellenansicht]** anzeigen, bewegen Sie den Mauszeiger über die Spaltenüberschrift einer beliebigen Metrik, um einen blauen Pfeil anzuzeigen. Klicken Sie auf den Pfeil, um die Tabelle zu erweitern und die **[!UICONTROL Steigerung]** und **[!UICONTROL Konfidenz]** dieser Metrik anzuzeigen. Sie können jeweils nur eine Metrik (Spalte) erweitern.

### Grafikansicht

Während Sie den Bericht in der **[!UICONTROL Diagrammansicht]** anzeigen, können Sie die einzelnen Metriken, die angezeigt werden sollen, aus der Dropdown-Liste auswählen.

![Diagrammansicht mit der Dropdown-Liste „Metriken“](/help/main/c-reports/c-report-settings/assets/multiple_metrics_graph.png)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}
