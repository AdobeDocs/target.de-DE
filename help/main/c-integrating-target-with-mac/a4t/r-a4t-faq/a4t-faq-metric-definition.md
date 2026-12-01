---
keywords: FAQ; häufig gestellte Fragen; Analytics für Target; a4T; Metrik; Metrikdefinitionen
description: Hier finden Sie Antworten auf Fragen zu Metrikdefinitionen und zur Verwendung von Analytics für [!DNL Target] (A4T). A4T ermöglicht das Analytics-Reporting für [!DNL Target] Aktivitäten.
title: Metrikdefinitionen – Häufig gestellte Fragen zu A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 97442622-ba6d-46f8-bfac-72638875d889
TQID: 'https://experienceleague.adobe.com/CLUm25T-5PCOzdXVL94kCgvqM-OL3dZzWXkG1qmN8IE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 10%
---
# Metrikdefinitionen – Häufig gestellte Fragen zu A4T {#a4t-faq-metric-definition}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie die Antworten auf häufig gestellte Fragen zu Metrikdefinitionen, wenn [!DNL Analytics] als Berichtsquelle für [!DNL Target] (A4T) verwendet wird.

>[!ENDSHADEBOX]

Diese Seite beantwortet häufig gestellte Fragen zu Metrikdefinitionen, wenn [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) verwendet wird.

+++ Ablauf der Mitgliedschaft in der Aktivität

Die Standardgültigkeit für die Aktivität ist 90 Tage nach der letzten Interaktion eines Besuchers mit der Aktivität. Die Aktionen eines Besuchers werden bis dahin in der Aktivität gezählt, auch wenn der Besucher die Aktivität nicht erneut sieht. Diese Einstellung kann bei Bedarf von der Kundenunterstützung angepasst werden. Diese Einstellung gilt für alle Aktivitäten, daher sollte sie nicht nur für einen Fall angepasst werden.

+++

+++ Erweiterte Einstellungen für Zielmetriken nicht zugänglich

Die **[!UICONTROL erweiterten Einstellungen]** sind nicht für Aktivitäten verfügbar, die [!DNL Analytics] als Berichtsquelle (A4T) verwenden.

Für Aktivitäten, die A4T verwenden, verwendet die Zielmetrik immer die Einstellungen **[!UICONTROL Anzahl erhöhen und Benutzer in Aktivität behalten]** und **[!UICONTROL Bei jeder Impression]**. Diese Einstellungen sind *nicht* konfigurierbar.

Für Nicht-A4T-Aktivitäten verwalten die [erweiterten Einstellungsoptionen](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B), wie der Erfolg gemessen wird. Zu den Optionen gehören das Hinzufügen von Abhängigkeiten, die Auswahl, ob der Benutzer in der Aktivität bleiben oder entfernt werden soll, und die Auswahl, ob die Metrik einmal pro Eintritt oder bei jeder Impression gezählt werden soll. Die Optionen für die **[!UICONTROL erweiterten Einstellungen]** sind in einer Nicht-A4T-Aktivität verfügbar, indem Sie auf die vertikalen Auslassungszeichen > **[!UICONTROL Erweiterte Einstellungen]** klicken, wie unten dargestellt:

![Erweiterte Einstellungen](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

+++ Berechnete Metriken und die SiteCatalyst:Event-Mbox

Berechnete Metriken erstellen benutzerdefinierte Metriken, die aus Segmenten oder mathematischen Berechnungen abgeleitet werden. In der Vergangenheit wurde die `SiteCatalyst:Event`-Mbox verwendet, wobei `evar27=shoes` und das Ereignis `purchase` ist. Jetzt wird ein Segment mit `evar27=shoes` erstellt und dann eine berechnete Metrik, wobei das Ereignis `purchase` ist, mit angewendetem Segment. Diese Metriken können jederzeit erstellt werden, auch nachdem die Aktivität gestartet wurde. Sie können dann für jeden Bericht in [!DNL Analytics] verwendet werden.

+++

+++ Attribution von Konversionen auf mehrere Kampagnen

Ja, A4T schreibt Konversionen mehreren Kampagnen zu, wenn die Einstellung „Vollständige Zuordnung“ verwendet wird.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}
