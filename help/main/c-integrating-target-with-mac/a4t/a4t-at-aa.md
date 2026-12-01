---
keywords: a4t;A4T;Analytics als Berichtsquelle für Target;Analytics for Target
description: Erfahren Sie, wie Sie [!UICONTROL Aktivitäten mit automatisierter Zuordnung] und [!UICONTROL automatischen Targeting] in [!DNL Target] erstellen, die [!DNL Analytics] als Berichtsquelle (A4T) verwenden.
title: Unterstützt A4T [!UICONTROL Aktivitäten mit automatisierter Zuordnung] und [!UICONTROL automatischem Targeting]?
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 3302f26d-c445-4779-8435-be142d5cea8c
TQID: 'https://experienceleague.adobe.com/VVbjMp7jYDyslZ8ubn8ntPufLK8nKGI9k3ZGh1DLWWs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1511'
ht-degree: 6%
---
# A4T-Unterstützung für [!UICONTROL Aktivitäten mit automatisierter Zuordnung] und [!UICONTROL automatischem Targeting]

Die [!DNL Adobe Target]-zu-[!DNL Adobe Analytics]-Integration, bekannt als [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), unterstützt [!UICONTROL Aktivitäten der automatischen Zuordnung] und [!UICONTROL des automatischen Targetings].

Die A4T-Integration bietet folgende Möglichkeiten:

* Verwenden Sie die Multi-Armed-Bandit-Funktion [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), um Traffic zu den erfolgreichsten Erlebnissen zu leiten.
* Verwenden Sie den Machine-Learning-Algorithmus der [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md)-Ensemble-Funktionalität, um das beste Erlebnis für jeden Besucher auszuwählen. [!UICONTROL Automatisches Targeting] wählt das beste Erlebnis basierend auf dem Profil, dem Verhalten und dem Kontext jedes Benutzers aus und verwendet dabei eine [!DNL Adobe Analytics]-Zielmetrik und die umfangreichen Reporting- und Analysefunktionen von [!DNL Adobe Analytics].

Stellen Sie sicher, dass Sie [&#x200B; A4T für die Verwendung mit A/B-Test- und Erlebnis-Targeting-Aktivitäten implementiert haben](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). Wenn Sie `analyticsLogging = client_side` verwenden, müssen Sie auch den Wert `sessionId` an [!DNL Analytics] übergeben. Weitere Informationen finden Sie unter [Berichterstellung von Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=de){target=_blank} im *Adobe Target-Entwicklerhandbuch*.

Erster Schritt:

1. Beim [Erstellen einer [!UICONTROL A/B-Test]-Aktivität](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) klicken Sie auf der Seite **[!UICONTROL Targeting]** auf das Steuerelement **[!UICONTROL Traffic-Zuordnung]** und wählen Sie dann im rechten Bereich die gewünschte Traffic-Zuordnungsmethode aus.

   ![Einstellungen für die Traffic-Zuordnungsmethode](/help/main/c-activities/assets/auto-target.png)

   Die folgenden Traffic-Zuordnungsmethoden sind verfügbar:

   * **[!UICONTROL Manuell (Standard)]**: Geben Sie den Prozentsatz der Teilnehmer an, die jedes Erlebnis sehen sollen. Sie können den Prozentsatz gleichmäßig auf alle Erlebnisse aufteilen oder für jedes Erlebnis einen höheren oder niedrigeren Prozentsatz festlegen. Die gesamte Anzahl aller Erlebnisse muss 100 % betragen.

   * **[!UICONTROL Automatische Zuordnung zum besten Erlebnis]**: Die meisten Aktivitätsteilnehmer werden automatisch zu Erlebnissen mit höherer Leistung weitergeleitet. Einige Besucher werden allen Erlebnissen zugeordnet, um die Erforschung von Erlebnissen beizubehalten und Änderungen an Leistungstrends zu erkennen. Weitere Informationen finden Sie unter [[!UICONTROL Automatische Zuordnung] - Überblick](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview).

   * **[!UICONTROL Automatisches Targeting für personalisierte Erlebnisse]**: [!DNL Target] nutzt fortschrittliche Machine Learning-Algorithmen zur Personalisierung von Inhalten und Förderung von Konversionen, indem mehrere leistungsstarke, von Marketingexperten definierte Erlebnisse identifiziert werden und Besuchern dann auf der Grundlage ihrer individuellen Kundenprofile und des bisherigen Verhaltens ähnlicher Besucher das jeweils passendste Erlebnis bereitgestellt wird. Weitere Informationen finden Sie unter [Automatisches Targeting - Übersicht](/help/main/c-activities/auto-target/auto-target-to-optimize.md).

   Weitere Informationen und schrittweise Anweisungen finden Sie unter [Erstellen einer automatischen Zuordnungsaktivität](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md) und [Erstellen einer automatischen Targeting-Aktivität](/help/main/c-activities/auto-target/create-auto-target.md).

1. Wählen Sie **[!UICONTROL Adobe Analytics]** für Ihre **[!UICONTROL Reporting-Source]** auf der Seite **[!UICONTROL Ziele und Einstellungen]** das Unternehmen und die Report Suite aus, die Ihrem gewünschten Optimierungsziel entsprechen.

   ![Abschnitt „Reporting-Source&quot; auf der Seite „Ziele und Einstellungen“](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. Geben Sie den Tracking-Server und die Sandbox an.

1. Wählen Sie eine [!UICONTROL Primäre Zielmetrik] aus.

   * Um [!DNL Adobe Target] zum Angeben des Optimierungsziels zu verwenden, wählen Sie **[!UICONTROL Konversion]** aus.
   * Wählen Sie **[!UICONTROL Analytics-Metrik verwenden]** und wählen Sie dann eine Metrik aus [!DNL Analytics] als Optimierungsziel aus. Sie können eine vorkonfigurierte [!DNL Analytics]-Konversionsmetrik oder ein benutzerdefiniertes [!DNL Analytics]-Ereignis verwenden.

   Weitere Informationen finden Sie unten unter [Unterstützte Zielmetriken](#supported).

1. Speichern und aktivieren Sie Ihre Aktivität.

   [!UICONTROL Die automatische Zuordnung] verwendet die ausgewählte Metrik, um die Aktivität zu optimieren, wodurch Besucher zu dem Erlebnis gelangen, das Ihre Zielmetrik maximiert.

   Oder

   [!UICONTROL Automatisches Targeting] verwendet Ihre ausgewählte Metrik, um die Aktivität zu optimieren und Besucher zu einem personalisierten Best Experience zu führen.

1. Verwenden Sie die Registerkarte **[!UICONTROL Berichte]**, um die Berichte Ihrer Aktivität nach Auswahl der [!DNL Adobe Analytics] Metriken anzuzeigen. Klicken Sie auf **[!UICONTROL In Analytics anzeigen]**, um sich einen tiefen Einblick zu verschaffen und Ihre Berichtsdaten weiter zu segmentieren.

## Unterstützte Zielmetriken {#supported}

Mit [!UICONTROL A4T] für [!UICONTROL Automatische Zuordnung] und [!UICONTROL Automatisches Targeting] können Sie einen der folgenden Metriktypen als primäre Zielmetrik für die Optimierung auswählen:

* [!DNL Adobe Target] Konversionsmetriken
* [!DNL Adobe Analytics] Konversionsmetriken
* [!DNL Adobe Analytics] benutzerdefinierte Ereignisse

>[!NOTE]
>
>Nach Auswahl von [!UICONTROL Analytics-Metrik verwenden], wählen Sie [!UICONTROL Konversionsrate bei Unique Visitors maximieren], um verfügbare [!DNL Adobe Analytics] Konversionsmetriken anzuzeigen, und [!UICONTROL Metrikwert pro Besucher maximieren], um [!DNL Adobe Analytics] benutzerdefinierte Ereignisse zu untersuchen.

Mit [!DNL Target] können Sie Metriken auswählen, die auf binomialen Ereignissen basieren, oder Metriken, die auf kontinuierlichen Ereignissen basieren, wenn Sie [!UICONTROL A4T] für die Aktivitäten [!UICONTROL Automatische Zuordnung] und [!UICONTROL Automatisches Targeting] verwenden.

* **Metriken, die auf binomialen Ereignissen basieren**: Ein binomiales Ereignis tritt entweder nicht auf oder nicht. Binomiale Ereignisse umfassen einen Klick, eine Konversion, eine Reihenfolge usw. Diese Arten von Ereignissen werden manchmal auch als Bernoulli-, binäre oder diskrete Ereignisse bezeichnet.

* **Metriken basierend auf kontinuierlichen Ereignissen**. Zu den kontinuierlichen Metriken gehören Umsatz, Anzahl der bestellten Produkte, Sitzungsdauer, Anzahl der Seitenansichten in einer Sitzung usw. Diese Arten von Ereignissen werden manchmal auch als nicht-binomische oder nicht-Bernoulli-Metriken bezeichnet.

>[!IMPORTANT]
>
>Ab der Version [!DNL Adobe Target Standard/Premium] 22.15.1 (8. und 9. März 2023) unterstützt [!DNL Target] weiterhin vorhandene Aktivitäten mit den Metriken, die jetzt nicht mehr unterstützt werden (aufgeführt in den folgenden Tabellen). Nach dem 9. September 2023 werden diese Metriken jedoch nicht mehr in vorhandenen Aktivitäten unterstützt und alle Aktivitäten, die nicht unterstützte Metriken verwenden, werden eingestellt, um die Migration vorhandener Aktivitäten auf das neue Verhalten zu erzwingen.

### Auswirkungen auf [!UICONTROL Aktivitäten mit automatisierter Zuordnung]

| Name der Metrik | Nicht mehr unterstützt in: |
| --- | --- |
| [!UICONTROL averagePageDepth] | Konversionsrate, Kennzahlenwert maximieren |
| [!UICONTROL AverageTimeSpentOnSite] | Konversionsrate, Kennzahlenwert maximieren |
| [!UICONTROL bouncerate] | Konversionsrate, Kennzahlenwert maximieren |
| [!UICONTROL Bounces] | Konversionsrate, Kennzahlenwert maximieren |
| [!UICONTROL Einträge] | Konversionsrate, Kennzahlenwert maximieren |
| [!UICONTROL Austritte] | Konversionsrate, Kennzahlenwert maximieren |
| [!UICONTROL Seitenansichten] | Kennzahlwert maximieren |
| [!UICONTROL wird neu geladen] | Kennzahlwert maximieren |
| [!UICONTROL Besucher] | Konversionsrate, Kennzahlenwert maximieren |
| [!UICONTROL Besuche] | Kennzahlwert maximieren |

### Auswirkungen auf [!UICONTROL Aktivitäten mit automatischem Targeting]

| Name der Metrik | Nicht mehr unterstützt in: |
| --- | --- |
| [!UICONTROL cartRemovals] | Kennzahlwert maximieren |
| [!UICONTROL Seitenansichten] | Kennzahlwert maximieren |
| [!UICONTROL Besucher] | Konversionsrate, Kennzahlenwert maximieren |
| [!UICONTROL Besuche] | Kennzahlwert maximieren |

## Einschränkungen und Hinweise

Für die [!UICONTROL Aktivitäten mit automatisierter Zuordnung] und [!UICONTROL Aktivitäten mit automatischem Targeting] gelten einige Einschränkungen und Hinweise. Weitere Einschränkungen und Hinweise gelten für den einen oder den anderen Aktivitätstyp.

### Automatische Zuordnung und automatisches Targeting {#both}

* Bei Verwendung von [!DNL Adobe Analytics] als Berichtsquelle für [!UICONTROL Automatische Zuordnung] oder [!UICONTROL Automatisches Targeting] sollten Berichte immer in [!DNL Analytics] angezeigt werden.
* Die Berichtsquelle kann nach der Aktivierung einer Aktivität nicht von [!DNL Analytics] in [!DNL Target] oder umgekehrt geändert werden.
* Obwohl berechnete Metriken nicht als primäre Zielmetriken unterstützt werden, ist es oft möglich, das gewünschte Ergebnis zu erzielen, indem Sie stattdessen ein benutzerdefiniertes Ereignis als primäre Zielmetrik auswählen. Wenn Sie beispielsweise für eine Metrik wie „Formularabschlüsse pro Besucher“ optimieren möchten, wählen Sie ein benutzerspezifisches Ereignis aus, das „Formularabschlüsse“ als primäre Zielmetrik entspricht. [!DNL Target] normalisiert Konversionsmetriken automatisch pro Besuch, um eine ungleiche Traffic-Verteilung zu berücksichtigen. Daher ist es nicht erforderlich, eine berechnete Metrik zu verwenden, um eine Normalisierung durchzuführen.

### Automatische Zuordnung {#aa}

* **Trainingshäufigkeit**: [!UICONTROL Modelle mit automatisierter Zuordnung] werden weiterhin wie gewohnt stündlich trainiert.
* **Attributionsmodelle**: [!DNL Target] verwendet das standardmäßige Attributionsmodell [!DNL Adobe Analytics] für [!UICONTROL &#x200B; Aktivitäten mit automatisierter Zuordnung], die A4T verwenden.
* **Konfidenz**: Die von [!UICONTROL Aktivitäten mit automatisierter Zuordnung] verwendete Konfidenzformel unterscheidet sich von der Formel, die standardmäßig im Bedienfeld [!DNL Adobe Analytics] [!UICONTROL A4T] angezeigt wird. [Wie hier beschrieben](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), verwendet [!UICONTROL die automatische Zuordnung] konservativere Konfidenzintervalle als reguläre [!UICONTROL A/B-Test]-Aktivitäten. Diese konservativen Konfidenzniveaus kompensieren wiederholte Auswertungen (Peeks) an den Daten. Daher weist der Standardbericht in [!DNL Adobe Analytics] engere Konfidenzintervalle auf als die Intervalle, die vom Algorithmus der [!UICONTROL automatischen Zuordnung] verwendet werden. Sie können jedoch anhand der Algorithmen bestimmen, welches Erlebnis durch welche Erlebnisse begünstigt wird, an die mehr Unique Visitors gesendet werden.
* **Status des Gewinners**: Derzeit sind die Abzeichen [„Noch kein Gewinner“ und „Gewinner“](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) im Bedienfeld [!UICONTROL A4T] in [!DNL Analysis Workspace] nicht verfügbar. Diese Abzeichen sind auch dann nicht verfügbar, wenn derselbe Bericht in [!DNL Target] angezeigt wird. Ein Gewinner-Abzeichen „Stern“, das in einem [!DNL Target]-Bericht für eine [!UICONTROL Aktivität zur automatischen Zuordnung] mit A4T angezeigt wird, sollte ignoriert werden. Dieses Badge spiegelt regelmäßige Konfidenzberechnungen wider und nicht die Berechnungen, die von [!UICONTROL automatischer Zuordnung] verwendet werden.

### Automatisches Targeting {#at}

* [!UICONTROL Modelle mit automatischem Targeting] werden wie gewohnt alle 24 Stunden trainiert. Konversionsereignisdaten aus [!DNL Analytics] werden jedoch um weitere sechs bis 24 Stunden verzögert. Diese Verzögerung bedeutet, dass die Verteilung des Traffics durch [!DNL Target] den neuesten in [!DNL Analytics] aufgezeichneten Ereignissen folgt. Diese Verzögerung hat den größten Effekt in den ersten 48 Stunden nach der Aktivierung einer Aktivität. Die Leistung der Aktivität entspricht genauer dem [!DNL Analytics]-Konversionsverhalten nach fünf Tagen.

  Erwägen Sie die Verwendung von [!UICONTROL automatisierter Zuordnung] anstelle von [!UICONTROL automatischem Targeting] für kurzzeitige Aktivitäten, bei denen der meiste Traffic innerhalb der ersten fünf Tage des Lebens der Aktivität auftritt.

* Bei Verwendung von [!DNL Analytics] als Datenquelle für eine [!UICONTROL Aktivität vom Typ Automatisches Targeting] enden Sitzungen nach Ablauf von sechs Stunden. Konversionen, die nach sechs Stunden auftreten, werden nicht gezählt.

Weitere Informationen finden Sie unter [Attributionsmodelle und Lookback-Fenster](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html?lang=de) im *Handbuch der Analytics-Tools*.

## Tutorials

Obwohl in [!DNL Adobe Analytics] [!UICONTROL Analysis Workspace] umfangreiche Analysefunktionen verfügbar sind, sind einige Änderungen am standardmäßigen Bedienfeld von [!UICONTROL Analytics for Target] erforderlich, um [!UICONTROL Aktivitäten mit automatisierter Zuordnung] und [!UICONTROL automatischem Targeting] korrekt zu interpretieren. Diese Änderungen sind aufgrund von Unterschieden zwischen Experimentieraktivitäten (manuelle A/B- und [!UICONTROL automatische Zuordnungs]) und Personalisierungsaktivitäten ([!UICONTROL automatisches Targeting]) erforderlich.

### Einrichten von A4T-Berichten in [!DNL Analysis Workspace] für [!UICONTROL Aktivitäten mit automatisierter Zuordnung]

Dieses Tutorial führt Sie durch die empfohlenen Änderungen zur Analyse von [!UICONTROL Aktivitäten mit automatisierter Zuordnung] in [!DNL Analysis Workspace].

Weitere Informationen finden Sie unter [Einrichten von A4T-Berichten in Analysis Workspace für Aktivitäten des Typs „Automatische Zuordnung“](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html?lang=de){target=_blank} in den *Adobe Target-Tutorials*.

### Einrichten von A4T-Berichten in [!DNL Analysis Workspace] für [!UICONTROL Aktivitäten mit automatischem Targeting]

Dieses Tutorial führt Sie durch die empfohlenen Änderungen zur Analyse von [!UICONTROL automatischen Targeting]-Aktivitäten in [!DNL Analysis Workspace].

Weitere Informationen finden Sie unter [Einrichten von A4T-Berichten in Analysis Workspace für automatische Targeting-Aktivitäten](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=de){target=_blank} in *Adobe Target-Tutorials*.


{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}
