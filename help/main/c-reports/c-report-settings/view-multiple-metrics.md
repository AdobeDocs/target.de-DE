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
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '439'
ht-degree: 55%
---
# Anzeigen mehrerer Metriken in einem Bericht

Sie können mehrere Metriken auswählen, die in einem [!DNL Adobe Target]-Bericht angezeigt werden sollen.

Beachten Sie beim Arbeiten mit mehreren Metriken in Berichten die folgenden Informationen:

* Die Möglichkeit, mehrere Metriken anzuzeigen, ist nur für die Aktivitäten [A/B-Test](/help/main/c-activities/t-test-ab/test-ab.md), [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) und [Erlebnis-Targeting](/help/main/c-activities/t-experience-target/experience-target.md) (XT) verfügbar.
* Einem Bericht können nicht mehr als 20 Metriken für eine Aktivität hinzugefügt werden, die [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) verwendet. Sie können so viele Metriken wie in Ihrer Aktivität zu Berichten für Aktivitäten hinzufügen, die *nicht* A4T verwenden.
* Sie können die Option [Herunterladen](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) nicht verwenden, um Berichte in CSV herunterzuladen, wenn Sie mehrere Metriken ausgewählt haben. Zum Aktivieren der Option [!UICONTROL Download] dürfen Sie nur eine einzelne Metrik auswählen.
* Es können nicht mehrere Metriken für Aktivitäten angezeigt werden, die vor der Version vom 30. Juli 2015 (0) erstellt wurden.[!DNL Target]

**So wählen Sie mehrere Metriken für die Anzeige im Bericht aus:**

1. Möchten Sie einen Bericht anzeigen, klicken Sie auf **[!UICONTROL Aktivitäten]**, wählen Sie die gewünschte Aktivität aus der Liste aus und klicken Sie auf die Registerkarte **[!UICONTROL Berichte]**.
1. Klicken Sie auf die Dropdownliste **[!UICONTROL Berichtsmetrik]**, um die Listen [!UICONTROL Angezeigte Metriken] und [!UICONTROL Ausgeblendete Metriken] anzuzeigen.

   Mithilfe des Feldes [!UICONTROL Suche] können Sie schnell verfügbare Metriken finden, die der Liste [!UICONTROL Angezeigte Metriken] hinzugefügt werden sollen.

   Beachten Sie, dass Sie in den beiden Modi [!UICONTROL Tabellenansicht] und [!UICONTROL Diagrammansicht] des Berichts mehrere Metriken auswählen können.

1. Bewegen Sie den Mauszeiger über die gewünschten Metriken in der Liste [!UICONTROL Ausgeblendete Metriken] und klicken Sie dann auf **[!UICONTROL Auswählen]**, um sie in die Liste [!UICONTROL Angezeigte Metriken] zu verschieben.

   Oder

   Verschieben Sie die gewünschten Metriken per Drag-and-drop von der Liste [!UICONTROL Ausgeblendete Metriken] in die Liste [!UICONTROL Angezeigte Metriken].

   Die Liste [!UICONTROL Angezeigte Metriken] muss mindestens eine Metrik enthalten.

   Sie können die Metriken neu anordnen, indem Sie sie per Drag-and-drop in der Liste [!UICONTROL Angezeigte Metriken] in die gewünschte Reihenfolge bringen. Die ausgewählte Reihenfolge wird in der [!UICONTROL Tabellenansicht] und der [!UICONTROL Diagrammansicht] angezeigt. Wenn Sie eine Metrik aus der Liste [!UICONTROL Angezeigte Metriken] entfernen möchten, bewegen Sie Ihren Mauszeiger über die Metrik und klicken Sie dann auf das **X**-Symbol.

1. Klicken Sie auf **[!UICONTROL Speichern]**, wenn Sie fertig sind.
1. (Bedingt) Wenn Sie den Bericht in der [!UICONTROL Tabellenansicht] anzeigen, bewegen Sie den Mauszeiger über die Spaltenüberschrift einer Metrik, um einen blauen Pfeil anzuzeigen. Klicken Sie auf den Pfeil, um die Tabelle zu erweitern und [!UICONTROL Lift] und [!UICONTROL Vertrauen] für die jeweilige Metrik anzuzeigen.

   Sie können nur jeweils eine Metrik/Spalte erweitern. Klicken Sie erneut auf den Pfeil, um die Spalten zu reduzieren.

1. (Bedingt) Beim Anzeigen des Berichts in der [!UICONTROL Diagrammansicht] können Sie einzelne Metriken aus der Dropdown-Liste auswählen, die angezeigt werden sollen.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}
