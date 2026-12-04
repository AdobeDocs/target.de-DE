---
keywords: Berichte; Herunterladen von Berichten; csv; Erfolgsmetriken; Bestelldetails
description: Erfahren Sie, wie Sie Daten aus Adobe [!DNL Target]-Aktivitäten im CSV-Format herunterladen können, um sie schnell in Excel, Access oder andere Datenanalyseprogramme zu importieren.
title: Wie lade ich Berichtsdaten in einer CSV-Datei herunter?
feature: Reports
role: User
level: Intermediate
exl-id: b4387184-8730-4367-8bc3-52d8fbe2583e
TQID: 'https://experienceleague.adobe.com/-1FEosKnw-h8hRoK-VTO9VZsi5vIghnMnZp-fUUXo2U'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 16%
---
# Herunterladen von Daten in einer CSV-Datei {#download-csv}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Berichtsdaten im CSV-Format herunterladen können, was jeder exportierte Bericht enthält und welche Einschränkungen gelten.

>[!ENDSHADEBOX]

Durch das Herunterladen von Berichtsdaten im CSV-Format können Sie diese schnell in [!DNL Excel], [!DNL Access] oder andere Datenanalyseprogramme importieren.

## Best Practices

* Übergeben Sie den Parameter `orderTotal`, um eine Bestellung aufzuzeichnen.
* Die über den Mbox-Parameter `ProductPurchasedId` übergebenen Werte werden im Bericht **[!UICONTROL Bestelldetails]** aufgeführt.
* Schließen Sie eine `orderID` und eine `orderTotal` ein, sodass doppelte Bestellungen automatisch ignoriert werden.

## Einschränkungen {#section_49B9590904A645B18E694B4EFFFC1DEF}

Die folgenden Einschränkungen gelten für die Option **[!UICONTROL Herunterladen]**:

| Einschränkung | Details |
|--- |--- |
| Zum Download verfügbare Berichte | Sie können beide Berichte für die Aktivitäten **[!UICONTROL A/B-Test]**, **[!UICONTROL Automated Personalization]**, **[!UICONTROL Experience Targeting]** und **[!UICONTROL Multivarianz]** herunterladen. Der Bericht **[!UICONTROL Erfolgsmetriken]** für **[!UICONTROL Recommendations]**-Aktivitäten kann nicht heruntergeladen werden. |
| Erlebnisse ohne Daten | Erlebnisse ohne verknüpfte Daten werden im heruntergeladenen Bericht nicht erfasst. |
| Zielgruppen | Zielgruppen, die in der Reporting-Benutzeroberfläche von [!DNL Target] angewendet wurden, werden nicht in den heruntergeladenen Bericht übernommen. |
| Mehrere Metriken | Berichte, die als CSV-Dateien zum Herunterladen generiert wurden, sind nicht konsistent, wenn die Aktivität mehr als eine Metrik verwendet. Der herunterladbare Bericht wird nur auf der Grundlage der Berichtseinstellungen generiert und berücksichtigt denselben Wert für alle anderen verwendeten Metriken. Der korrekte Bericht ist immer der in der Benutzeroberfläche von [!DNL Target] angezeigte Bericht. |

## Herunterladen eines Berichts

Zwei Berichte stehen zum Download bereit. Select ist diejenige, die der Analyse entspricht, die Sie durchführen möchten.

1. Klicken Sie auf **[!UICONTROL „Aktivitäten“]** und anschließend in der Liste auf die gewünschte Aktivität. Informationen zum Filtern einer langen Liste von Aktivitäten finden Sie unter [Anzeigen eines Berichts](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Klicken Sie auf die Registerkarte **[!UICONTROL Berichte]**.
1. Klicken Sie auf das Symbol **[!UICONTROL Herunterladen]** ( ![Herunterladen-Symbol](/help/main/assets/icons/Download.svg) ) und wählen Sie dann den Berichtstyp aus, der für die Analyse in [!DNL Excel] und anderen Tools heruntergeladen werden soll:

   * [**[!UICONTROL Exportieren von Berichten in das CSV-Format]**](#section_38BD9743EB254453B5F4A0A6F2720CD3)
   * [**[!UICONTROL Bestelldetails als CSV exportieren]**](#section_96B3F578F91F4CA3AFE38BACA2A0F11E)

   ![Menü herunterladen](assets/download.png)

## [!UICONTROL Exportieren von Berichten in das CSV-Format] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

Der Bericht **[!UICONTROL Erfolgsmetriken]** enthält Informationen zu Ihren Erfolgsmetriken sowie die folgenden Metriken, die in der Benutzeroberfläche von [!DNL Target] nicht verfügbar sind:

* Durchschnittliche Zeit bis zur Konversion in Stunden. Zeigt an, wie lange der durchschnittliche Besucher braucht, um den Konversionspunkt zu erreichen.
* Summe der Einnahmen, quadriert, für Berechnungen des statistischen Konfidenzniveaus im Offline-Betrieb.

Die Daten werden bis zum Ende der Aktivität gespeichert.

>[!NOTE]
>
>Der CSV-Bericht enthält nur Rohdaten. Sie enthält keine berechneten Metriken wie Umsatz pro Besucher, Steigerung oder die für A/B-Tests verwendete Konfidenz. Um diese Metriken zu berechnen, laden Sie die Excel-Datei für den [!DNL Target] [vollständigen Konfidenzrechner](/help/main/assets/complete_confidence_calculator.xlsx) herunter und geben Sie die Werte der Aktivität ein, oder überprüfen Sie [Statistische Berechnungen in A/Bn-Tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## [!UICONTROL Bestelldetails als CSV exportieren] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

Der Bericht **[!UICONTROL Bestelldetails]** enthält Informationen zu Ihren Bestellungen. Es funktioniert nur, wenn man Befehle hat. In der folgenden Tabelle werden die darin enthaltenen Informationen beschrieben:

| Informationen | Details |
|--- |--- |
| Datum und Uhrzeit der Bestellung | Das Datum und die Uhrzeit, zu der die Bestellung aufgegeben wurde. |
| Bestellbetrag | Verfügbar, wenn Sie eine Mbox für Platzierungsaufträge eingefügt haben. |
| Markierung für Reihenfolge | Gibt doppelte oder extreme Bestellungen an. Die Regeln, die bestimmen, wann eine Bestellung als extrem gekennzeichnet wird, finden Sie unter [Ausschließen extremer Werte](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values). |
| Produkt-ID | Die Gesamtlänge der Produkt-IDs, verbunden mit Kommas, darf 255 Zeichen nicht überschreiten. Andernfalls werden die IDs nicht ordnungsgemäß im Bericht angezeigt. Wenn Ihre Bestellung beispielsweise Produkte mit den IDs „aa, bb“ enthält, beträgt die Gesamtlänge „aa,bb“ = 5. |
| Erlebnis | Im Bericht **[!UICONTROL Bestelldetails]** für die Aktivitäten **[!UICONTROL A/B-Test]**, **[!UICONTROL Erlebnis-Targeting]** (XT) und **[!UICONTROL Multivariater Test]** (MVT) enthält die Spalte **[!UICONTROL Erlebnis]** das Erlebnis `localId`. Dies ist die Wert-Ausgabe aus der `$campaign.recipe.id` in Angebots-Token.<br>**[!UICONTROL Automated Personalization &#x200B;]**(AP)-Aktivitäten haben keine&#x200B;**[!UICONTROL &#x200B; Erlebnis &#x200B;]**-Spalte. Die Spalte&#x200B;**[!UICONTROL &#x200B; Algorithmusname &#x200B;]**&#x200B;wurde durch die Terminologie „Kontrolle“ versus „Zielgruppe“ ersetzt, wie an anderer Stelle in [!DNL Target].<br>**[!UICONTROL Recommendations]**-Aktivitäten waren davon nicht betroffen. |

>[!NOTE]
>
>* Zu den Daten des Bestellberichts gehören Daten aus vier Wochen für die Standardumgebung (Hostgruppe) und Daten aus zwei Wochen für alle nicht standardmäßigen Umgebungen.
>* Umsatzmetriken, die auf **[!UICONTROL Anzahl erhöhen und den Benutzer nur für die erste Bestellung desselben Besuchers in den Details zur Aktivitäts-]**-Protokollreihenfolge belassen. Alle nachfolgenden Bestellungen erhöhen die Konversionsanzahl, erhöhen jedoch nicht den Umsatz für RPV, AOV oder Sales und sind auch nicht im Bericht **[!UICONTROL Bestelldetails]** enthalten.


{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}
