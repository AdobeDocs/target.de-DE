---
keywords: Berichte;IP-Adresse blockieren;Besucher von IP-Adresse blockieren;Berichte herunterladen;CSV;Berichte
description: Optimieren Sie Ihre Aktivitäten, indem Sie die Reporting-Funktionen von [!DNL Adobe Target] beherrschen, um die Entscheidungsfindung zu verbessern und den ROI zu steigern.
title: Wie kann ich Berichte anzeigen?
feature: Reports
role: User, Admin
level: Beginner
exl-id: c5710eb3-0c72-47f8-870d-df50453ecf08
TQID: 'https://experienceleague.adobe.com/aRp-t-Z-Hfu5O01RqfxnKyHHL2suM2ahkteDQJShGQI'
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '951'
ht-degree: 25%
---
# Erste Schritte mit Berichten

Berichte enthalten Informationen über den Fortschritt und die Ergebnisse Ihrer [!DNL Adobe Target] -Aktivitäten, die Ihnen bei datenbasierten Entscheidungen helfen. Berichtsdaten können Ihnen bei der Entscheidung helfen, wann eine Aktivität beendet werden soll, zeigen Ihnen, welches Erlebnis oder Angebot der Gewinner ist, und bieten Einblicke oder Erkenntnisse, die Sie benötigen, um die nächsten Aktionen zu bestimmen.

## Anzeigen eines Berichts {#section_C4591A32F6D04C95A1AD5A377C27C28B}

1. Klicken Sie auf **[!UICONTROL „Aktivitäten“]** und anschließend in der Liste auf die gewünschte Aktivität.

   Wenn Sie viele Aktivitäten haben, können Sie auf das Filtersymbol ( ![Filtersymbol](/help/main/assets/icons/Filter.svg) ) klicken, um die Liste zu filtern, indem Sie Optionen aus den Listen [!UICONTROL Typ], [!UICONTROL Status], [!UICONTROL Reporting-Source], [!UICONTROL Experience Composer], [!UICONTROL Metriktyp], [!UICONTROL Entscheidungsmethode] und [!UICONTROL Aktivität-Source] auswählen.

   Sie können beispielsweise [!UICONTROL A/B-Test] und [!UICONTROL Erlebnis-Targeting] aus der Dropdown-Liste [!UICONTROL Typ] und [!UICONTROL Live] aus der Dropdown-Liste [!UICONTROL Status] auswählen, um nur [!UICONTROL A/B-Test]- und [!UICONTROL Erlebnis-Targeting]-Aktivitäten anzuzeigen, die sich im aktiven Status befinden.

   Die folgende Abbildung zeigt die Dropdownliste [!UICONTROL Typ] mit zwei ausgewählten Typen: [!UICONTROL A/B-Test] und [!UICONTROL Erlebnis-Targeting]. Beachten Sie, dass die drei Typen von A/B-Tests (manuell, [automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) und [automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md)) standardmäßig ausgewählt sind. Sie können einen oder mehrere Typen nach Bedarf aufheben.

   ![Berichte nach Typ filtern](/help/main/c-reports/assets/report-filters-refresh.png)

1. Klicken Sie auf die gewünschte Aktivität aus der Liste, um die Seite [!UICONTROL Übersicht] anzuzeigen.

1. Klicken Sie in der linken Leiste auf die Registerkarte **[!UICONTROL Berichte]**.

   ![A/B-Bericht](/help/main/c-reports/assets/reports-refresh.png)

   Jeder Bericht enthält eine Legende zum besseren Verständnis des Berichts.

   Die Legende enthält folgende Informationen:

   * den Aktivitätsstatus, einschließlich des Datumsbereichs, in dem die Aktivität ausgeführt wurde
   * Das [prognostizierte Gewinnererlebnis](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) (falls verfügbar).

   >[!NOTE]
   >
   >Erlebnisergebnisse werden angezeigt, nachdem mindestens ein Teilnehmer das Erlebnis gesehen hat.

1. (Optional) [Konfigurieren Sie den Bericht](/help/main/c-reports/c-report-settings/report-settings.md#concept_4BB6A7FDAB6F4806A632F9CD989B8BFA), indem Sie auf das Berichteinstellungen-Symbol ( ![Berichteinstellungen-Symbol](/help/main/assets/icons/Setting.svg) ) klicken.
1. (Optional) Klicken Sie auf das Symbol Berichte herunterladen ( ![Symbol Berichte herunterladen](/help/main/assets/icons/Download.svg) ), um [den Bericht im CSV-Format herunterzuladen](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) zur Analyse in Excel und anderen Tools.

   Die folgenden Optionen sind verfügbar:

   * [!UICONTROL Exportieren von Berichten in das CSV-Format]
   * [!UICONTROL Bestelldetails als CSV exportieren]

1. (Optional) Klicken Sie auf die Symbole **[!UICONTROL Tabellenansicht]** ( ![Tabellenansichtssymbol](/help/main/assets/icons/Table.svg) ) und **[!UICONTROL Diagrammansicht]** ( ![Diagrammansichtssymbol](/help/main/assets/icons/GraphTrend.svg) ), um zwischen Berichtsformaten zu wechseln.

   Je nach ausgewähltem Berichtstyp stehen möglicherweise andere Ansichten und Berichte zur Verfügung:

   | Berichtstyp | Ansicht |
   | --- | --- |
   | [[!UICONTROL Automatisches Targeting]](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Klicken Sie auf die Symbole **[!UICONTROL Automatisierte Segmente]** ( ![Bericht zu automatisierten Segmenten](/help/main/assets/icons/AutomatedSegment.svg) ) oder **[!UICONTROL Wichtige Attribute]** ( ![Symbol für wichtige Attribute](/help/main/assets/icons/ViewList.svg) ).<ul><li>Der Bericht [[!UICONTROL Automatisierte Segmente]](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) zeigt, wie verschiedene Besucher unterschiedlich auf die Angebote und Erlebnisse in Ihrer [!UICONTROL Automated Personalization]- oder [!UICONTROL automatischen Targeting]-Aktivität reagieren. Dieser Bericht zeigt, wie verschiedene von den Personalisierungsmodellen [!DNL Target] definierte automatisierte Segmente auf die Angebote und Erlebnisse in der Aktivität reagiert haben.</li><li>Der Bericht [[!UICONTROL Wichtige Attribute]](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md) zeigt, wie bei verschiedenen Aktivitäten verschiedene Attribute für die Personalisierungsentscheidung des Modells wichtiger (oder weniger) sind. Dieser Bericht stellt die wichtigsten Attribute, die das Modell beeinflusst haben, und ihre relative Bedeutung dar.</li></ul> |
   | [[!UICONTROL Automated Personalization]](/help/main/c-activities/t-automated-personalization/automated-personalization.md) (AP) | Zusätzlich zu den [[!UICONTROL Automated Personalization-Zusammenfassungsberichten]](/help/main/c-reports/personalization-reports/reports-ap.md) können Sie auf die Symbole **[!UICONTROL Automatisierte Segmente]** (![Bericht zu automatisierten Segmenten](/help/main/assets/icons/AutomatedSegment.svg) ) oder **[!UICONTROL Wichtige Attribute]** (![Symbol für wichtige Attribute](/help/main/assets/icons/ViewList.svg) ) klicken.<ul><li>Der Bericht [[!UICONTROL Automatisierte Segmente]](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) zeigt, wie verschiedene Besucher unterschiedlich auf die Angebote und Erlebnisse in Ihrer [!UICONTROL Automated Personalization]- oder [!UICONTROL automatischen Targeting]-Aktivität reagieren. Dieser Bericht zeigt, wie verschiedene von den Personalisierungsmodellen [!DNL Target] definierte automatisierte Segmente auf die Angebote und Erlebnisse in der Aktivität reagiert haben.</li><li>Der Bericht [[!UICONTROL Wichtige Attribute]](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md) zeigt, wie bei verschiedenen Aktivitäten verschiedene Attribute für die Personalisierungsentscheidung des Modells wichtiger (oder weniger) sind. Dieser Bericht stellt die wichtigsten Attribute, die das Modell beeinflusst haben, und ihre relative Bedeutung dar.</li></ul> |
   | [[!UICONTROL Multivariate Tests]](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) (MVT) | Zusätzlich zum Bericht [[!UICONTROL Erlebnisleistung]](/help/main/c-reports/multivariate-test-reports/experience-performance-report.md) können Sie auf das Symbol [[!UICONTROL Standortbeitrag]](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) (![Standortbeitragssymbol](/help/main/assets/icons/LocationContribution.svg) ) klicken, um den Bericht so umzuschalten, dass der Beitrag nach Standort angezeigt wird. |

## Zusätzliche Berichtsdaten zu bestimmten Aktivitätstypen {#section_DFE037B9E1C345D3B3BDFCB3AC0359CA}

Neben den allgemeinen Reporting-Informationen in diesem Thema und seinen Unterthemen sind folgende zusätzliche Informationen zu den einzelnen Aktivitätstypen in dieser Anleitung verfügbar:

| Aktivitätstyp | Details |
|--- |--- |
| [[!UICONTROL A/B-Test]](/help/main/c-activities/t-test-ab/test-ab.md) | Informationen zur Steigerung und Konfidenz sowie zu den in [!DNL Target] verwendeten statistischen Konzepten finden Sie unter [Planen eines A/B-Tests](/help/main/c-activities/t-test-ab/sample-size-determination.md). |
| [Interpretieren [!UICONTROL Berichte mit automatisierter Zuordnung]](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) | Interpretieren Sie die Ergebnisse einer [!UICONTROL A/B-Aktivität mit automatisierter Zuordnung], indem Sie wichtige Indikatoren wie Steigerung und Konfidenz in der Benutzeroberfläche von [!DNL Target] untersuchen. |
| [[!UICONTROL Automatisches Targeting]](/help/main/c-activities/auto-target/auto-target-to-optimize.md) (AT) | Informationen zum [!UICONTROL Zusammenfassungsbericht] für AT-Aktivitäten. Weitere Informationen finden Sie im [[!UICONTROL Bericht zur automatischen Targeting-Zusammenfassung].<br>Informationen zu den beiden [!UICONTROL Berichten zu Personalization Insights] für AT- und AP-Aktivitäten: [!UICONTROL Bericht zu automatisierten Segmenten] und [!UICONTROL Bericht zu wichtigen Attributen]. &#x200B;](/help/main/c-reports/personalization-reports/auto-target-summary-report.md)Weitere Informationen finden Sie unter [Personalization Insights-Berichte](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md). |
| [[!UICONTROL Automated Personalization]](/help/main/c-activities/t-automated-personalization/automated-personalization.md) (AP) | Informationen zu den beiden [!UICONTROL Automated Personalization-Zusammenfassungsberichten] für AP-Aktivitäten: [!UICONTROL Bericht der Aktivitätsebene] und [!UICONTROL Bericht der Angebotsebene]. Weitere Informationen finden Sie unter [Automated Personalization-Zusammenfassungsberichte](/help/main/c-reports/personalization-reports/reports-ap.md).<br>Informationen zu den beiden [!UICONTROL Personalization Insights]-Berichten für AT- und AP-Aktivitäten: [!UICONTROL Bericht zu automatisierten Segmenten] und [!UICONTROL Bericht zu wichtigen Attributen]. Weitere Informationen finden Sie unter [Personalization Insights-Berichte](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md). |
| [[!UICONTROL Multivariate Tests]](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) (MVT) | Informationen zu den beiden Berichten für MVT-Aktivitäten: [!UICONTROL Bericht zur Erlebnisleistung] und [!UICONTROL Bericht zum Standortbeitrag]. Weitere Informationen finden Sie unter [Erlebnisleistungsbericht](/help/main/c-reports/multivariate-test-reports/experience-performance-report.md) (MVT) und [Standortbeitragsbericht](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) (MVT). |
| [[!DNL Adobe Analytics] als Reporting-Source für Adobe Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) | Informationen zur Verwendung von [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Target] (A4T). Mit A4T erhalten Sie Zugriff auf [!DNL Analytics]-Berichte für Ihre [!DNL Target]-Aktivitäten. Weitere Informationen finden Sie unter [Analytics für Target-Berichterstellung (A4T)](/help/main/c-reports/analytics-for-target-a4t-reporting.md). |
| [[!DNL Target] Reporting in [!DNL Adobe Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md) | Informationen zur Integration zwischen [Adobe Customer Journey Analytics](https://experienceleague.adobe.com/de/docs/customer-journey-analytics){target=_blank} und [!DNL Target], die leistungsstarke Analyse- und Zeitsparungs-Tools für Ihr Optimierungsprogramm bereitstellt. |

## Blockieren von Berichtsdaten aus angegebenen IP-Adressen

Sie können Besucher von bestimmten IP-Adressen für die Aufnahme in Berichten blockieren. Diese Option ist beispielsweise hilfreich, um Berichtsdaten von internen Besuchern zu blockieren.

[Wenden Sie sich an die Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C), um IP-Filter einzurichten. Diese Filterung gilt nicht, wenn [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md#concept_7540C8C04259434AB6EE33B09F47A1DE) (A4T) als Berichtsquelle verwendet wird.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reports.md}}
