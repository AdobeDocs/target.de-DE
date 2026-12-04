---
keywords: MVT; Multivariater Tests; Location Contribution-Bericht
description: Erfahren Sie, wie Sie den Standortbeitragsbericht für [!DNL Target] [!UICONTROL Erlebnis-Targeting]-Aktivitäten von Adobe verwenden, die die Leistung der einzelnen Elemente und Angebote anzeigen.
title: Wie verwende ich den Bericht [!UICONTROL Standortbeitrag] für [!UICONTROL Multivarianz-Test]-Aktivitäten?
feature: Reports
role: User
level: Intermediate
exl-id: 2fb7d2b3-d981-44fd-9bb2-021903605a09
TQID: 'https://experienceleague.adobe.com/oS9GtjO8wG2bcAWQWj3IWtwAgtfGHnHMYwPd-8u0zjc'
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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 10%
---
# [!UICONTROL Standortbeitrag]-Bericht (MVT) {#location-contribution-report}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie den **[!UICONTROL Location Contribution]**-Bericht eines Multivarianz-Tests lesen können, einschließlich der Elementtabelle und der Angebotstabelle.

>[!ENDSHADEBOX]

Der Bericht **[!UICONTROL Standortbeitrag]** zeigt die Leistung der einzelnen Elemente und Angebote einer Multivarianz-Test(MVT)-Aktivität an. Oben im Bericht werden die Metrik, das Start- und Enddatum und die im Bericht verwendete Zielgruppe angezeigt. Sie können jeden dieser Faktoren ändern.

Um den Bericht anzuzeigen, klicken Sie auf das Symbol **[!UICONTROL Standortbeitrag]** ( ![Standortbeitragssymbol](/help/main/assets/icons/LocationContribution.svg) ) auf der Registerkarte **[!UICONTROL Berichte]** der Aktivität. Die anderen Ansichten und Berichte finden Sie unter [Anzeigen eines Berichts](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

## Zu beachten

Beachten Sie bei der Arbeit mit dem Bericht **[!UICONTROL Standortbeitrag]** die folgenden Informationen:

* Die Zielgruppen- und Metrikauswahl sind nur verfügbar, wenn [!DNL Analytics] als Berichtsquelle (A4T) verwendet wird.
* Die Daten für den Bericht werden aus dem Backend [!DNL Target] abgerufen, auch wenn die Aktivität für die Verwendung von **[!UICONTROL Analytics als Berichtsquelle]** (A4T) konfiguriert ist.
* Die Daten für den Bericht werden für die „Produktionsumgebung“ abgerufen, auch wenn auf Kontoebene [!DNL Target] eine andere Standardumgebung definiert ist.

## Berichtstabellen

Der Bericht **[!UICONTROL Standortbeitrag]** enthält zwei Tabellen.

### Elementtabelle

Die erste Tabelle zeigt den relativen Einfluss jedes einzelnen Elements an. Es zeigt an, welche der Elemente, denen Sie Angebote hinzugefügt haben, zu den meisten Konversionen führen.

![Location Contribution-Bericht mit Einflussdiagramm und Elementtabelle](/help/main/c-reports/assets/locationcontributiontop.png)

### Angebotstabelle

Die zweite Tabelle liefert einen Bericht auf Angebotsebene. Es zeigt die Konversionsrate, die Steigerung und die Konfidenz jedes Angebots in jedem Element an. Anhand dieser Tabelle können Sie ermitteln, welche Angebote am erfolgreichsten sind. In der zweiten Spalte werden die Werte der ausgewählten Metrik (Konversionsrate, RPV, AOV, Bestellungen oder Interaktionsmetriken) für das Angebot und eine Standardisierung angezeigt.

![Location Contribution-Bericht mit der Tabelle mit Angeboten](/help/main/c-reports/assets/locationcontributionbottom.png)

## Schulungsvideo: Erstellen eines Multivarianz-Tests

In diesem Video wird gezeigt, wie Sie mit dem angeleiteten dreistufigen Workflow [!DNL Target] einen Multivarianz-Test erstellen. Der Bericht **[!UICONTROL Standortbeitrag]** wird ab 8:45 Uhr beschrieben.

>[!VIDEO](https://video.tv.adobe.com/v/30168?captions=ger)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
