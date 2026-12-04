---
keywords: Targeting; AP-Berichte; Automatisierte Personalisierung-Berichte; auto-target; auto target; Auto-Target-Bericht; auto-target-Bericht; Personalisierung; Insights; automatisierte Segmente; FAQ; häufig gestellte Fragen
description: Erfahren Sie, wie verschiedene von Adobe [!DNL Target]-Personalisierungsmodellen definierte Segmente auf Angebote/Erlebnisse in der Aktivität reagieren, indem Sie den Bericht „Automatisierte Segmente“ anzeigen.
title: Was ist der Bericht „Automatisierte Segmente“?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: d21517b7-770b-4618-9899-7ac4948c2a8b
TQID: 'https://experienceleague.adobe.com/ZC68Nd--YErTUrEfPs3GOVUsG03-QiTjos81TPRr2Yg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '1223'
ht-degree: 30%
---

# [!UICONTROL Bericht zu automatisierten Segmenten] {#automated-segments-report}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie auf den Bericht zu **[!UICONTROL automatisierten Segmenten]** zugreifen und ihn interpretieren können. In diesem Bericht wird gezeigt, wie verschiedene Besucher auf die Angebote und Erlebnisse einer AP- oder AT-Aktivität reagieren.

>[!ENDSHADEBOX]

Der Bericht **[!UICONTROL Automatisierte Segmente]** ist einer der beiden **[!UICONTROL Personalization Insights]**-Berichte, die Benutzern von **[!UICONTROL Automated Personalization]** (AP)- und **[!UICONTROL automatischen Targeting]** (AT)-Aktivitäten zur Verfügung stehen. Verschiedene Besucher reagieren unterschiedlich auf die Angebote und Erlebnisse in Ihrer AP- oder AT-Aktivität. Dieser Bericht zeigt, wie verschiedene von den [!DNL Target] Personalisierungsmodellen definierte automatisierte Segmente darauf reagiert haben.

Die Anforderungen, die eine Aktivität erfüllen muss, um den Bericht anzuzeigen, finden Sie unter [Überlegungen](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Zugriff auf den Bericht {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

Um auf den Bericht zuzugreifen, führen Sie die Schritte in [Zugriff auf die Berichte](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) aus und klicken Sie dann auf das Symbol **[!UICONTROL Automated Segments]** (![Bericht zu automatisierten Segmenten](/help/main/assets/icons/AutomatedSegment.svg) ). Der Bericht ist frühestens 15 Tage nach Aktivierung der Aktivität verfügbar.

Die verfügbaren Datumsbereiche sind 15 Tage, 30 Tage und 60 Tage. Wenn Sie den Bericht im CSV-Format herunterladen, enthält der Download zusätzliche automatisierte Segmente, die über die Top-Segmente der Benutzeroberfläche hinausgehen, und die Leistung dieser Segmente im Vergleich zu Ihren Angeboten oder Erlebnissen.

## Interpretieren des Berichts

Folgende Tabelle enthält Informationen dazu, wie der Bericht zu interpretieren ist, und beschreibt seine Bestandteile:

| Element | Details |
|--- |--- |
| Linker Bereich | Im linken Seitenbereich werden bis zu 100 der größten automatisierten Segmente aufgelistet, die durch die [!DNL Target] Personalisierungsmodelle für diese Aktivität identifiziert werden. Ein automatisiertes Segment ist wie eine Zielgruppe, wird jedoch durch die Personalisierungsmodelle [!DNL Target] und nicht durch den Marketing-Experten definiert. Jedes automatisierte Segment besteht aus bestimmten Werten (oder Wertbereichen) für spezifische Attribute.<br>Automatisierte Segmente können sich überschneiden. Automatisierte Segmente können über ein, zwei, drei oder vier Attribute definiert werden. Weitere Informationen finden Sie in den Beispielen unten.<br>Weitere Informationen zu den [!DNL Target] Personalisierungsmodellen finden Sie unter [Algorithmus der zufälligen Gesamtstruktur](/help/main/c-activities/t-automated-personalization/algo-random-forest.md). Weitere Informationen zu den Attributen, die die Modelle zum Erstellen der automatisierten Segmente verwenden, finden Sie unter [Datenerfassung für die Personalization-Algorithmen von Target](/help/main/c-activities/t-automated-personalization/ap-data.md). |
| Mittiges Diagramm | Die mittleren Diagramme zeigen an, wie der Inhalt Ihrer Aktivität für das hervorgehobene automatisierte Segment ausgeführt wurde. Wenn Sie im linken Bereich auf ein anderes Segment klicken, wird das mittige Diagramm angepasst. |
| Tortendiagramme | Die Tortendiagramme oben im mittleren Bereich zeigen die Größe des automatisierten Segments sowie die Gesamtzahl der personalisierten Besuche in der Aktivität. Personalisierte Besuche umfassen nur Traffic, für den das Personalisierungsmodell [!DNL Target] das Angebot oder Erlebnis ausgewählt hat. Sie schließen Kontroll-Traffic, den Traffic, der vom allgemeinen Gewinnermodell bedient wird, und den zufälligen Traffic, der zum Fortsetzen des Trainings der Modelle verwendet wird, aus. Die Größe des Segments basiert nur auf personalisierten Besuchen.<br>![Tortendiagramm](/help/main/c-reports/assets/pie.png) |
| Zweiachsiges Balkendiagramm | Das zweiachsige Balkendiagramm enthält Besuchs- und Konversionsinformationen nach Angebot oder Erlebnis für das spezifische automatisierte Segment. |
| Pinkfarbener Balken | Der pinkfarbene Balken zeigt die Konversionsrate und verwendet die untere Achse des Diagramms. Fahren Sie mit dem Mauszeiger über den Balken, um weitere Informationen anzuzeigen. |
| Blauer Balken | Der blaue Balken zeigt die Anzahl der Besuche und verwendet die obere Achse des Diagramms. Fahren Sie mit dem Mauszeiger über den Balken, um weitere Informationen anzuzeigen. |
| Graue gestrichelte Linie | Die graue gepunktete Linie stellt die Konversionsrate für alle personalisierten Besuche in der Aktivität dar, und zwar für alle Angebote oder Erlebnisse und automatisierten Segmente. |

### Beispiel 1 für automatisierte Segmente

Dieses automatisierte Segment wird basierend auf einem Attribut definiert. Bei Besuchern in diesem automatisierten Segment trat die AP-Aktivität an einem Werktag außerhalb der Geschäftszeiten oder am Wochenende auf.

Beispiel für den Bericht zu ![automatisierten Segmenten](/help/main/c-reports/assets/automated_segment_example_1.png)

### Beispiel 2 für automatisierte Segmente

Dieses automatisierte Segment wird basierend auf zwei Attributen definiert. Besucher in diesem automatisierten Segment, bei denen diese AP-Aktivität auftrat, wiesen bei ihrem aktuellen Besuch weniger als drei Seitenaufrufe auf und befanden sich zwischen Breitengrad 42,57 und 47,29 (also ungefähr zwischen New Hampshire/Oregon und Washington/Maine für ein US-ansässiges Unternehmen).

Beispiel für den Bericht zu ![automatisierten Segmenten](/help/main/c-reports/assets/automated_segment_example_2.png)

## Häufig gestellte Fragen

Die folgenden Fragen beziehen sich auf den Bericht **[!UICONTROL Automatisierte Segmente]**. Die Fragen, die für beide **[!UICONTROL Personalization Insights]**-Berichte gelten, finden Sie unter [Häufig gestellte Fragen](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ Was ist ein automatisiertes Segment?

Ein automatisiertes Segment ist wie eine Zielgruppe, wird jedoch durch die Personalisierungsmodelle [!DNL Target] und nicht durch den Marketing-Experten definiert.

Ein automatisiertes Segment besteht aus bestimmten Werten (oder Wertbereichen) für spezifische Attribute. Siehe Beispiele in [Interpretieren des Berichts](#interpret-the-report). Automatisierte Segmente schließen sich nicht gegenseitig aus: Es gibt Überschneidungen zwischen ihnen.

Weitere Informationen zum Personalisierungsalgorithmus der zufälligen Gesamtstruktur, der die Grundlage für die [!DNL Target] Personalisierungsmodelle bildet, finden Sie unter [Algorithmus der zufälligen Gesamtstruktur](/help/main/c-activities/t-automated-personalization/algo-random-forest.md).

+++

+++ Was bestimmt die Reihenfolge der automatisierten Segmente?

Über eine Bewertung für jedes Segment, die auf seiner Größe und seiner Performance bezüglich des Inhalts in Ihrer Aktivität basiert. Die Kombination dieser Eingaben bestimmt die Reihenfolge der automatisierten Segmente, sodass größere Segmente mit größeren Unterschieden in der Reaktion auf die verschiedenen Inhalte näher am Anfang der Segmentliste angezeigt werden.

Die Reihenfolge der Attribute innerhalb einer Segmentkarte basiert auf keiner Logik. Die Reihenfolge der Karten basiert nur auf der oben beschriebenen Rangfolge.

+++

+++ Warum weisen alle Karten in einem Multi-Card-API-Erlebnis dieselbe Konversionsrate auf, wenn „Any Card Clicked“ verwendet wird?

In **[!UICONTROL Automated Personalization]** werden Optimierung und Reporting auf Erlebnisebene bewertet, nicht auf der Ebene einzelner Karten oder Komponenten. Die Erfolgsmetrik **[!UICONTROL Auf eine Karte geklickt]** zeichnet eine Konversion auf, wenn ein Besucher in einem Erlebnis auf mindestens eine Karte klickt.

Da der Klick dem Erlebnis als Ganzem zugeordnet wird, können alle Karten in diesem Erlebnis in Berichten dieselben Konversionszahlen und Konversionsraten anzeigen, einschließlich **[!UICONTROL automatisierter Segmente]**. Dieses Verhalten wird erwartet und spiegelt wider, wie **[!UICONTROL Automated Personalization]** Inhaltskombinationen anstelle von Einzelkarten optimiert.

+++

+++ Warum werden nur einige meiner Angebote oder Erlebnisse im Bericht „Automatisierte Segmente“ angezeigt?

AP- und AT-Aktivitäten erstellen ein Modell pro Angebot (bei AP) bzw. pro Erlebnis (bei AT). Mit diesen beiden Modellen stellen die Aktivitäten personalisierten Traffic bereit und schaffen Ihre **[!UICONTROL Personalization Insights]**. Wenn Sie nicht alle Ihre Angebote oder Erlebnisse in **[!UICONTROL Personalization Insights]** sehen, werden wahrscheinlich keine Modelle für diese spezifischen Angebote oder Erlebnisse erstellt. Um dies zu überprüfen, zeigen Sie den **[!UICONTROL Zusammenfassungsbericht]** Ihrer Aktivität an. Ein Uhrensymbol neben einem Angebot oder Erlebnis zeigt an, dass das zugehörige Modell noch nicht erstellt wurde.

+++

+++ Warum stimmt der gesamte Besucher-Traffic im Bericht „Automatisierte Segmente“ nicht mit meinem AP- oder AT-Zusammenfassungsbericht überein?

Die **[!UICONTROL Personalization Insights]**-Berichte enthalten nur Besucherinnen und Besucher, die einen Inhalt gesehen haben, der von den [!DNL Target] Personalisierungsmodellen ausgewählt wurde. Sie berücksichtigen weder den Kontroll-Traffic noch den Traffic, der vom allgemeinen Gewinnermodell bedient wird. Dieser Traffic wird als personalisierter Traffic bezeichnet.

Der zusammenfassende Leistungsbericht in AP und AT enthält Kontroll- bzw. Zieldatenverkehr. Gezielter Traffic beinhaltet Personalisierungs-Traffic, Traffic, der mithilfe des Gesamt-Gewinnermodells bereitgestellt wird, sowie zufällig ausgewählten Traffic, der zum Lernen eingesetzt wird.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}
