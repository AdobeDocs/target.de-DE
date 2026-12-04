---
keywords: Target; Berichte; Berichtseinstellungen; extreme Bestellungen; Extremwerte
description: Erfahren Sie, wie Sie in Adobe [!DNL Target] Extremwerte von den Berichten ausschließen, sodass einige ungewöhnliche Bestellungen sich nicht auf Ihre Aktivitätsergebnisse auswirken.
title: Wie kann ich extreme Werte in Berichten ausschließen?
feature: Reports
role: User
level: Intermediate
exl-id: fd2d0c18-62c0-41e0-800c-b2ae123f0e74
TQID: 'https://experienceleague.adobe.com/yQtG4u-sLVJ66PezWW9ZgmY8ZuK177m-hLdQq-zlmfI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '376'
ht-degree: 3%
---
# Ausschließen von Extremwerten {#exclude-extreme-values}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie extreme Bestellwerte in [!DNL Adobe Target] Berichten gekennzeichnet sind und wie Sie sie aus Ihren Berichtsdaten ausschließen.

>[!ENDSHADEBOX]

Der Ausschluss extremer Werte verhindert, dass einige ungewöhnliche Bestellungen die Ergebnisse einer Aktivität in [!DNL Adobe Target] Berichten beeinflussen. Ein Beispiel für eine ungewöhnliche Bestellung ist ein Coach, der Uniformen für ein ganzes Team kauft, im Gegensatz zu einzelnen Käufern, die einzelne Uniformen kaufen.

>[!NOTE]
>
>Die Markierung **[!UICONTROL Extreme Werte ausschließen]** ist nur für Aktivitäten mit den Metriktypen **[!UICONTROL Umsatz]** und **[!UICONTROL Interaktion]** verfügbar.

## Kennzeichnen von Extremwerten

[!DNL Target] kennzeichnet extreme Werte automatisch gemäß den folgenden Regeln. Sie können zwischen dem Anzeigen und Ausschließen der gekennzeichneten Werte in Ihren Berichten wechseln.

* Die Extremwerte einer Aktivität werden ausgeschlossen, sobald die Aktivität eine Stunde lang ausgeführt wurde oder 15 Bestellungen erhalten hat, je nachdem, was früher eintritt.
* Ein Wert ist extrem, wenn er mehr als 3 Standardabweichungen über oder unter dem durchschnittlichen Bestellwert liegt. Bei der Berechnung wird der letzte Monat der Daten bis zu dem Zeitpunkt verwendet, an dem sie durchgeführt werden.
* Der Bestellwert einer gekennzeichneten Bestellung wird durch den durchschnittlichen Bestellwert des Erlebnisses für den letzten Monat ersetzt, ohne die Extreme. Die Bestellung wird auch im Bericht **[!UICONTROL Bestelldetails]** und im CSV-Download als extrem gekennzeichnet, um tägliche Ergebnisse zu erhalten.

## Verwendung des Filters

Der Filter ist besonders bei RPV nützlich. RPV kombiniert Konversionsrate und durchschnittlichen Bestellwert, was häufig die Volatilität beider Metriken anzeigt. Wenn Sie RPV verwenden und die Bestellungen nicht normal verteilt zu sein scheinen, kann die Anwendung des Filters für extreme Bestellungen normalere Ergebnisse erzielen.

## Ausschließen von Extremwerten aus Ihren Berichten

Aktivieren Sie den Umschalter **[!UICONTROL Extreme Werte ausschließen]** in den Berichtseinstellungen der Aktivität.

1. Öffnen Sie eine Aktivität mit dem Metriktyp **[!UICONTROL Umsatz]** oder **[!UICONTROL Interaktion]** und klicken Sie auf die Registerkarte **[!UICONTROL Berichte]**.
1. Klicken Sie auf das Symbol **[!UICONTROL Berichteinstellungen]** ( Symbol ![Berichteinstellungen](/help/main/assets/icons/Setting.svg) ), um das Dialogfeld **[!UICONTROL Einstellungen]** zu öffnen.

   ![Dialogfeld „Einstellungen“ mit dem Umschalter „Extreme Werte ausschließen“](/help/main/c-reports/c-report-settings/assets/exclude_extreme_values.png)

1. Stellen Sie den Umschalter **[!UICONTROL Extreme Werte ausschließen]** nach Bedarf auf Ein oder Aus.
1. Klicken Sie auf **[!UICONTROL „Speichern“]**.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
