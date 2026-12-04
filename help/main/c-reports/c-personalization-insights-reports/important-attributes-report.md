---
keywords: Targeting; AP-Berichte; Automatisierte Personalisierung-Berichte; Auto-Target; Auto Target; Auto-Target-Bericht; Auto Target-Bericht; Personalisierung; Insights; FAQ; häufig gestellte Fragen; wichtige Attribute
description: Erfahren Sie, wie Sie den Bericht [!UICONTROL Wichtige Attribute] verwenden, der die wichtigsten Attribute zeigt, die das Personalisierungsmodell beeinflusst haben, und ihre relative Bedeutung.
title: Was ist der Bericht „Wichtige Attribute“?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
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
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 7%
---
# Bericht zu [!UICONTROL wichtigen Attributen] {#important-attributes-report}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie den Bericht **[!UICONTROL Wichtige Attribute]** aufrufen und interpretieren können, der die Attribute zeigt, die das Personalisierungsmodell einer AP- oder AT-Aktivität am meisten beeinflusst haben.

>[!ENDSHADEBOX]

Der Bericht **[!UICONTROL Wichtige Attribute]** ist einer der beiden **[!UICONTROL Personalization Insights]**-Berichte, die Benutzern von **[!UICONTROL Automated Personalization]** (AP)- und **[!UICONTROL automatischen Targeting]** (AT)-Aktivitäten zur Verfügung stehen. In verschiedenen Aktivitäten sind verschiedene Attribute mehr oder weniger wichtig dafür, wie das Modell sich für die Personalisierung entscheidet. Dieser Bericht zeigt die wichtigsten Attribute, die das Modell beeinflusst haben, und ihre relative Bedeutung.

Die Anforderungen, die eine Aktivität erfüllen muss, um den Bericht anzuzeigen, finden Sie unter [Überlegungen](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Zugriff auf den Bericht {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

Um auf den Bericht zuzugreifen, führen Sie die Schritte in [Zugriff auf die Berichte](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) aus und klicken Sie dann auf das Symbol **[!UICONTROL Wichtige Attribute]** (![Symbol für wichtige Attribute](/help/main/assets/icons/ViewList.svg) ). Der Bericht ist frühestens 15 Tage nach Aktivierung der Aktivität verfügbar.

![Symbol für wichtige Attribute](../assets/attributes_report.png)

Die verfügbaren Datumsbereiche sind 15 Tage, 30 Tage und 60 Tage. Wenn Sie den Bericht im CSV-Format herunterladen, enthält der Download die vollständige Liste der 100 wichtigsten Attribute, während der Bericht in der Benutzeroberfläche nur die 10 wichtigsten enthält. Wenn ein gesuchtes Attribut nicht im Bericht enthalten ist, bedeutet dies nicht, dass das Attribut die Aktivität nicht beeinflusst hat. Das bedeutet nur, dass das Attribut nicht zur Liste der 100 wichtigsten Attribute geführt hat.

## Interpretieren des Berichts

Folgende Tabelle enthält Informationen dazu, wie der Bericht zu interpretieren ist, und beschreibt seine Bestandteile:

| Element | Details |
|--- |--- |
| Balkendiagramm | Das mehrfarbige Balkendiagramm oben im Bildschirm ermöglicht es Ihnen, die relativen Wichtigkeitswerte zu visualisieren. Jede Farbe wird dem Punkt neben dem entsprechenden Attribut in der Tabelle zugeordnet. Sie können auch den Mauszeiger über eine bestimmte Farbe im Balkendiagramm bewegen, um das Attribut anzuzeigen, das sie darstellt. Die Wichtigkeits-Scores für die 100 wichtigsten Attribute summieren sich zu 100 %. Weitere Informationen zum Hinzufügen von Attributen, die die Personalisierungsmodelle [!DNL Target] verwenden können, finden Sie unter [Daten für die Target-Personalization-Algorithmen hochladen](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md). |
| Diagramm „Modell-Attribut-Ranking“ | Das Diagramm **Modellattribut-Rangfolge** enthält die 10 wichtigsten Attribute, die für die Entscheidung des Personalisierungsmodells [!DNL Target], welche Inhalte jedem Besucher angezeigt werden sollen, am wichtigsten waren. Der Wichtigkeits-Score zeigt, wie wichtig ein bestimmtes Attribut für die Personalisierungsmodelle in dieser Aktivität war, im Verhältnis zu den 100 wichtigsten Attributen. |

## Häufig gestellte Fragen {#section_740910A52FA646B4AC9452F98C2F5719}

Die folgenden Fragen beziehen sich auf den Bericht **[!UICONTROL Wichtige Attribute]**. Die Fragen, die für beide **[!UICONTROL Personalization Insights]**-Berichte gelten, finden Sie unter [Häufig gestellte Fragen](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ Was ist der Wert für die Wichtigkeit des Attributs im Bericht „Wichtige Attribute“?

Der Wichtigkeitswert im **Wichtigkeits-Ranking für Attribute** des Berichts zeigt an, welche Variablen der Algorithmus als am wichtigsten erachtete, als er bestimmte, wie alle Besucher in die identifizierten Segmente aufgeteilt wurden. Jedem der 100 Attribute, die vom Modell am häufigsten verwendet werden, wird eine prozentuale Bewertung zugewiesen.

+++

+++ Kann ich ein Attribut entfernen, das das Modell für das Training nicht verwenden soll?

Ja. Mit der **[!UICONTROL Models-API]**, auch als Blockierungsliste-API bezeichnet, können Benutzende die Liste der Attribute (auch als Funktionen bezeichnet) anzeigen und verwalten, die in Modellen für maschinelles Lernen für die Aktivitäten **[!UICONTROL Automated Personalization]** (AP) und **[!UICONTROL Automatisches Targeting]** (AT) verwendet werden. Um ein oder mehrere Attribute von der Verwendung durch die Modelle auszuschließen, verwenden Sie die Models-API , um diese Attribute zur -Blockierungsliste hinzuzufügen.

Detaillierte Informationen finden Sie unter Übersicht über die [Models-API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=de){target=_blank}. Informationen zur Verwendung der API zum Blockieren von Attributen finden Sie unter [Models-API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=de){target=_blank}.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}
