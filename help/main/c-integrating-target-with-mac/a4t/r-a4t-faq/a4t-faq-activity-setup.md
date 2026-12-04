---
keywords: FAQ; häufig gestellte Fragen; Analytics für Target; a4T; Aktivitätseinrichtung
description: Hier finden Sie Antworten auf Fragen zur Aktivitätseinrichtung bei Verwendung von Analytics für [!DNL Target] (A4T). A4T ermöglicht das Analytics-Reporting für [!DNL Target] Aktivitäten.
title: Aktivitätseinstellungen – Häufig gestellte Fragen zu A4T
feature: Analytics for Target (A4T)
role: User, Admin
level: Intermediate
exl-id: 8a8cdbb9-89f6-4e4a-a53e-8f33adab4d61
TQID: 'https://experienceleague.adobe.com/y4pSMxqYoXPMyrkG7ZW9XuJP-R2iVaH2OqhcXn02Vs8'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 9%
---
# Aktivitätseinstellungen – Häufig gestellte Fragen zu A4T {#a4t-faq-activity-setup}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie die Antworten auf häufig gestellte Fragen zur Aktivitätseinrichtung, zur Berichtsquelle und zu den Zielmetriken, wenn [!DNL Analytics] als Berichtsquelle für [!DNL Target] (A4T) verwendet wird.

>[!ENDSHADEBOX]

Auf dieser Seite werden häufig gestellte Fragen zur Einrichtung von Aktivitäten und zur Verwendung von [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) beantwortet.

## Aktivitätstypen, Namen und Ziele

+++ Aktivitätstypen, die Analytics als Berichtsquelle unterstützen (A4T)

Eine vollständige Liste finden Sie unter „Unterstützte Aktivitätstypen“ in [Adobe Analytics als Berichtsquelle für Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t).

+++

+++ Derselbe Aktivitätsname für zwei Aktivitäten aus separaten Arbeitsbereichen

Verwenden Sie nicht denselben Aktivitätsnamen für zwei Aktivitäten aus separaten [Arbeitsbereichen](/help/main/administrating-target/c-user-management/property-channel/property-channel.md), die A4T-Berichte verwenden.

Dies wird zwar unterstützt, wenn [!DNL Target] die Berichtsquelle ist, die Verwendung desselben Aktivitätsnamens für zwei Aktivitäten wird jedoch nicht unterstützt, wenn **[!UICONTROL Analytics for Target]** die Berichtsquelle ist.

+++

+++ Erweiterte Einstellungen für Zielmetriken nicht zugänglich

Für Aktivitäten, die [!DNL Analytics] als Berichtsquelle (A4T) verwenden, verwendet die Zielmetrik die Einstellungen **[!UICONTROL Anzahl erhöhen und Benutzer in Aktivität behalten]** und **[!UICONTROL Bei jeder Impression]**. Diese Einstellungen sind *nicht* konfigurierbar.

Weitere Informationen finden Sie unter „Erweiterte Einstellungen für Zielmetriken nicht zugänglich“ in [Metrikdefinitionen - Häufig gestellte Fragen zu A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

## Berichtsquelle und -daten

+++ Analytics kann beim Erstellen einer Aktivität nicht als Berichtsquelle ausgewählt werden

Die **[!UICONTROL Reporting-Einstellungen]**-Optionen können in **[!UICONTROL Administration]** geändert werden.

1. Klicken Sie in [!DNL Target] auf **[!UICONTROL Administration]**.

1. Klicken Sie in der Dropdownliste **[!UICONTROL Für die Berichterstellung verwendete Experience Cloud-Lösung]** auf **[!UICONTROL Pro Aktivität auswählen]**.

   ![Bild pro Aktivität auswählen](assets/select-per-activity.png)

Die Dropdown-Liste **[!UICONTROL Reporting-Source]** wird dann im Bildschirm **[!UICONTROL Ziel und Einstellungen]** zum Erstellen und Bearbeiten von Aktivitäten aktiviert.

Um [!DNL Analytics] immer als Berichtsquelle zu verwenden, wählen Sie **[!UICONTROL Adobe Analytics]** aus der Dropdown-Liste in **[!UICONTROL Administration]** aus.

+++

+++ Keine Daten für eine Aktivität, die gerade erstellt wurde

Wenn eine Aktivität erstellt wird, sendet [!DNL Target] eine Klassifizierungsdatei an [!DNL Analytics]. Obwohl [!DNL Analytics] die Daten erfasst und verarbeitet, wird dies in den Berichten erst angezeigt, nachdem die Klassifizierungsdatei aktualisiert wurde. Dieser Vorgang kann 24 bis 72 Stunden dauern. Wenn die Daten nach 72 Stunden immer noch nicht angezeigt werden, [wenden Sie sich an die Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Wenn das Startdatum einer Aktivität bekannt ist, kann die Aktivität einige Tage zuvor erstellt werden. Die Klassifizierungen werden gesendet, wenn die Aktivität gespeichert wird. Dadurch werden Ihre Daten gleich beim Start in den Berichten angezeigt. Beachten Sie, dass es 45 bis 90 Minuten dauert, bis Daten in [!DNL Analytics] verarbeitet werden.

+++

## Automatisches Targeting und automatische Zuordnung

+++ Besucherinnen und Besucher wechseln in einer automatischen Targeting -Aktivität, die A4T verwendet, zwischen Targeting- und Kontrollerlebnissen

Im Folgenden wird davon ausgegangen, dass sich die visitorId für einen Besucher zwischen den Besuchen nicht ändert.

Wenn der Prozentsatz der Traffic-Zuordnung während der Aktivität angepasst wird, ist es möglich, dass ein Besucher zwischen Targeting- und Kontrollerlebnissen wechselt.

Wenn die Prozentsätze nicht während der Aktivität angepasst werden, wird ein Besucher, der das Steuerelement anfänglich sieht, immer an das Steuerelement gesendet. Besucher, die an zielgerichtete Erlebnisse gesendet werden, werden immer an zielgerichtete Erlebnisse gesendet.

* Nachdem der Besucher in den anvisierten „Bucket“ des Traffics aufgenommen wurde, kann er von Besuch zu Besuch zu einem anderen Erlebnis weitergeleitet werden, wenn die Modelle für maschinelles Lernen bestimmen, dass ein anderes Erlebnis für den neuen Besuch relevant ist.
* Nach der Zuweisung zum Kontroll-„Bucket“ des Traffics sieht ein Besucher immer dasselbe Erlebnis, da die Erlebniszuweisung auf einem deterministischen pseudo-zufälligen Hash der visitorId des Besuchers basiert.

+++

+++ Binomiale Analytics-Metrik mit einem Segment als Optimierungsziel in einer automatischen Zuordnungsaktivität

Eine [!DNL Analytics]-Metrik mit angewendetem Segment kann nicht als Optimierungsziel in einer **[!UICONTROL Aktivität zur automatischen Zuordnung]** verwendet werden. Definieren Sie als Problemumgehung ein benutzerspezifisches Ereignis, mit dem dasselbe Ziel erreicht wird, und verwenden Sie es als Zielmetrik für die Optimierung.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
