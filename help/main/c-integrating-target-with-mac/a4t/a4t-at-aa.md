---
keywords: a4t;A4T;Analytics als Berichtsquelle für Target;Analytics for Target
description: Erfahren Sie, wie Sie [!UICONTROL Aktivitäten mit automatisierter Zuordnung] und [!UICONTROL automatischen Targeting] in [!DNL Target] erstellen, die [!DNL Analytics] als Berichtsquelle (A4T) verwenden.
title: A4T-Unterstützung für [!UICONTROL Aktivitäten mit automatisierter Zuordnung] und [!UICONTROL automatischem Targeting]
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 4%
---
# A4T-Unterstützung für [!UICONTROL Aktivitäten mit automatisierter Zuordnung] und [!UICONTROL automatischem Targeting] {#a4t-auto-allocate-auto-target}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie **[!UICONTROL Aktivitäten mit automatischer Zuordnung]** und **[!UICONTROL automatischem Targeting]** einrichten, die [!DNL Analytics] als Berichtsquelle (A4T) verwenden, welche Zielmetriken unterstützt werden und welche Einschränkungen gelten.

>[!ENDSHADEBOX]

Die [!DNL Adobe Target]-zu-[!DNL Adobe Analytics]-Integration, bekannt als [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), unterstützt **[!UICONTROL Aktivitäten der automatischen Zuordnung]** und **[!UICONTROL des automatischen Targetings]**. Die A4T-Integration ermöglicht Folgendes:

* Die Multi-Armed-Bandit-Funktion [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) sorgt für Traffic bei den erfolgreichsten Erlebnissen.
* Der Machine-Learning-Algorithmus der [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md)-Ensemble wählt für jeden Besucher das beste Erlebnis aus. Beim automatischen Targeting **[!UICONTROL wählt]** das beste Erlebnis basierend auf dem Profil, dem Verhalten und dem Kontext jedes Benutzers aus, wobei eine [!DNL Adobe Analytics]-Zielmetrik und die Reporting- und Analysefunktionen von [!DNL Adobe Analytics] verwendet werden.

## Bevor Sie beginnen {#before-you-begin}

A4T muss für die Verwendung mit A/B-Test- und Erlebnis-Targeting-Aktivitäten [&#x200B; implementiert sein.](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md) Wenn `analyticsLogging = client_side` verwendet wird, muss der Wert `sessionId` auch an [!DNL Analytics] übergeben werden. Weitere Informationen finden Sie unter [Berichterstellung von Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=de){target=_blank}.

## Einrichten der Aktivität {#set-up-activity}

Mit den folgenden Schritten wird eine **[!UICONTROL automatische Zuordnungs]**- oder **[!UICONTROL automatische Targeting]**-Aktivität erstellt, die [!DNL Analytics] als Berichtsquelle verwendet.

1. Klicken Sie beim [Erstellen einer **[!UICONTROL A/B-Test]**-Aktivität](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) auf der Seite **[!UICONTROL Targeting]** auf das Steuerelement **[!UICONTROL Traffic-Zuordnung]** und wählen Sie dann im rechten Bereich **[!UICONTROL Automatische Zuordnung zu bestem Erlebnis]** oder **[!UICONTROL Automatisches Targeting für personalisierte Erlebnisse]**.

   ![Einstellungen für die Traffic-Zuordnungsmethode](/help/main/c-activities/assets/auto-target.png)

   Weitere Informationen zu den Methoden finden Sie in der [[!UICONTROL Übersicht über die automatische Zuordnung]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) und in der [Übersicht über das automatische Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md). Eine schrittweise Anleitung finden Sie unter [Erstellen einer automatischen Zuordnungsaktivität](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md) und [Erstellen einer automatischen Targeting-Aktivität](/help/main/c-activities/auto-target/create-auto-target.md).

1. Wählen Sie auf der Seite **[!UICONTROL Ziele und Einstellungen]** **[!UICONTROL Adobe Analytics]** für die **[!UICONTROL Reporting-Source]** aus und wählen Sie dann das Unternehmen und die Report Suite aus, die dem Optimierungsziel entsprechen.

   ![Abschnitt „Reporting-Source&quot; auf der Seite „Ziele und Einstellungen“](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. Geben Sie den Tracking-Server und die Sandbox an.

1. Wählen Sie eine **[!UICONTROL Primäre Zielmetrik]** aus. Für die Metriktypen siehe [Unterstützte Zielmetriken](#supported).

   * Um [!DNL Adobe Target] zum Angeben des Optimierungsziels zu verwenden, wählen Sie **[!UICONTROL Konversion]**.
   * Um eine [!DNL Analytics]-Metrik als Optimierungsziel zu verwenden, wählen Sie **[!UICONTROL Analytics-Metrik verwenden]** und wählen Sie dann eine Metrik aus [!DNL Analytics]. Es kann eine vordefinierte [!DNL Analytics]-Konversionsmetrik oder ein benutzerdefiniertes [!DNL Analytics]-Ereignis verwendet werden.

1. Speichern und aktivieren Sie die Aktivität.

   **[!UICONTROL Die automatische Zuordnung]** verwendet die ausgewählte Metrik, um die Aktivität zu optimieren und Besucher zu dem Erlebnis zu führen, das die Zielmetrik maximiert. Das **[!UICONTROL automatische Targeting]** verwendet die ausgewählte Metrik, um die Aktivität zu optimieren und Besucher zu einem personalisierten Best Experience zu führen.

1. Verwenden Sie die Registerkarte **[!UICONTROL Berichte]**, um die Berichte zur Aktivität nach den ausgewählten [!DNL Adobe Analytics] Metriken anzuzeigen. Klicken Sie auf **[!UICONTROL In Analytics anzeigen]**, um die Daten weiter zu analysieren und die Berichtsdaten zu segmentieren.

## Unterstützte Zielmetriken {#supported}

**[!UICONTROL A4T]** für **[!UICONTROL Automatische Zuordnung]** und **[!UICONTROL Automatisches Targeting]** ermöglicht einen der folgenden Metriktypen als primäre Zielmetrik für die Optimierung:

* [!DNL Adobe Target] Konversionsmetriken
* [!DNL Adobe Analytics] Konversionsmetriken
* [!DNL Adobe Analytics] benutzerdefinierte Ereignisse

>[!NOTE]
>
>Nachdem **[!UICONTROL Analytics-Metrik verwenden]** ausgewählt wurde, wählen Sie **[!UICONTROL Konversionsrate bei Unique Visitors maximieren]**, um die verfügbaren [!DNL Adobe Analytics] Konversionsmetriken anzuzeigen, und **[!UICONTROL Metrikwert pro Besucher maximieren]**, um [!DNL Adobe Analytics] benutzerdefinierte Ereignisse zu untersuchen.

[!DNL Target] ermöglicht Metriken, die auf binomialen Ereignissen oder kontinuierlichen Ereignissen basieren, wenn **[!UICONTROL A4T]** für **[!UICONTROL Aktivitäten der automatischen Zuordnung]** und **[!UICONTROL des automatischen Targetings]** verwendet wird.

| Metriktyp | Beschreibung | Beispiele |
|---|---|---|
| Auf binomialen Ereignissen basierende Metriken | Ein binomiales Ereignis tritt entweder nicht auf oder nicht. Diese Ereignisse werden auch als Bernoulli, binäre oder diskrete Ereignisse bezeichnet. | Ein Klick, eine Konversion, eine Bestellung |
| Metriken basierend auf kontinuierlichen Ereignissen | Diese Metriken werden auch als nicht-binomische oder nicht-Bernoulli-Metriken bezeichnet. | Umsatz, Anzahl der bestellten Produkte, Sitzungsdauer, Anzahl der Seitenansichten in der Sitzung |

### Nicht unterstützte Metriken {#unsupported-metrics}

>[!IMPORTANT]
>
>Ab der Version [!DNL Adobe Target Standard/Premium] 22.15.1 (8. und 9. März 2023) unterstützt [!DNL Target] weiterhin vorhandene Aktivitäten mit den Metriken, die jetzt nicht mehr unterstützt werden (aufgeführt in den folgenden Tabellen). Nach dem 9. September 2023 werden diese Metriken in vorhandenen Aktivitäten nicht mehr unterstützt und alle Aktivitäten, die nicht unterstützte Metriken verwenden, werden eingestellt, um die Migration vorhandener Aktivitäten auf das neue Verhalten zu erzwingen.

+++ Auswirkungen auf [!UICONTROL Aktivitäten mit automatisierter Zuordnung]

| Name der Metrik | Nicht mehr unterstützt in: |
| --- | --- |
| **[!UICONTROL averagePageDepth]** | Konversionsrate, Kennzahlenwert maximieren |
| **[!UICONTROL AverageTimeSpentOnSite]** | Konversionsrate, Kennzahlenwert maximieren |
| **[!UICONTROL bouncerate]** | Konversionsrate, Kennzahlenwert maximieren |
| **[!UICONTROL Bounces]** | Konversionsrate, Kennzahlenwert maximieren |
| **[!UICONTROL Einträge]** | Konversionsrate, Kennzahlenwert maximieren |
| **[!UICONTROL Austritte]** | Konversionsrate, Kennzahlenwert maximieren |
| **[!UICONTROL Seitenansichten]** | Kennzahlwert maximieren |
| **[!UICONTROL wird neu geladen]** | Kennzahlwert maximieren |
| **[!UICONTROL Besucher]** | Konversionsrate, Kennzahlenwert maximieren |
| **[!UICONTROL Besuche]** | Kennzahlwert maximieren |

+++

+++ Auswirkungen auf [!UICONTROL Aktivitäten mit automatischem Targeting]

| Name der Metrik | Nicht mehr unterstützt in: |
| --- | --- |
| **[!UICONTROL cartRemovals]** | Kennzahlwert maximieren |
| **[!UICONTROL Seitenansichten]** | Kennzahlwert maximieren |
| **[!UICONTROL Besucher]** | Konversionsrate, Kennzahlenwert maximieren |
| **[!UICONTROL Besuche]** | Kennzahlwert maximieren |

+++

## Einschränkungen und Hinweise {#limitations}

Für die **[!UICONTROL Aktivitäten mit automatisierter Zuordnung]** und **[!UICONTROL Aktivitäten mit automatischem Targeting]** gelten einige Einschränkungen und Hinweise. Weitere Einschränkungen und Hinweise gelten für den einen oder den anderen Aktivitätstyp.

### Automatische Zuordnung und automatisches Targeting {#both}

* Wenn [!DNL Adobe Analytics] die Berichtsquelle für **[!UICONTROL Automatische Zuordnung]** oder **[!UICONTROL Automatisches Targeting]** ist, sollten Berichte immer in [!DNL Analytics] angezeigt werden.
* Die Berichtsquelle kann nach der Aktivierung einer Aktivität nicht von [!DNL Analytics] in [!DNL Target] oder umgekehrt geändert werden.
* Berechnete Metriken werden nicht als primäre Zielmetriken unterstützt, das beabsichtigte Ergebnis kann jedoch häufig erzielt werden, indem stattdessen ein benutzerspezifisches Ereignis als primäre Zielmetrik ausgewählt wird. Um beispielsweise für eine Metrik wie „Formularabschlüsse pro Besucher“ zu optimieren, wählen Sie ein benutzerspezifisches Ereignis aus, das „Formularabschlüsse“ als primäre Zielmetrik entspricht. [!DNL Target] normalisiert Konversionsmetriken automatisch pro Besuch, um eine ungleichmäßige Traffic-Verteilung zu berücksichtigen, sodass keine berechnete Metrik erforderlich ist, um eine Normalisierung durchzuführen.

### Automatische Zuordnung {#aa}

+++ Trainingshäufigkeit

**[!UICONTROL Modelle mit automatisierter Zuordnung]** werden wie gewohnt stündlich trainiert.

+++

+++ Attributionsmodelle

[!DNL Target] verwendet das standardmäßige Attributionsmodell [!DNL Adobe Analytics] für **[!UICONTROL Aktivitäten mit automatisierter Zuordnung]**, die A4T verwenden.

+++

+++ Confidence

Die Konfidenzformel, die **[!UICONTROL Aktivitäten mit automatischer Zuordnung]** verwenden, unterscheidet sich von der Formel, die standardmäßig im Bedienfeld [!DNL Adobe Analytics] **[!UICONTROL A4T]** angezeigt wird. [Wie hier beschrieben](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), verwendet **[!UICONTROL die automatische Zuordnung]** konservativere Konfidenzintervalle als reguläre **[!UICONTROL A/B-Test]**-Aktivitäten. Diese konservativen Konfidenzniveaus kompensieren wiederholte Auswertungen (Peeks) der Daten. Daher zeigt der Standardbericht in [!DNL Adobe Analytics] engere Konfidenzintervalle als die Intervalle an, die der Algorithmus der **[!UICONTROL automatischen Zuordnung]** verwendet. Das Erlebnis, das die Algorithmen bevorzugen, kann dennoch aus dem Erlebnis bestimmt werden, das mehr Unique Visitors empfängt.

+++

+++ Status des Gewinners

Derzeit sind die Abzeichen [„Noch kein Gewinner“ und „Gewinner“](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) im Bedienfeld **[!UICONTROL A4T]** in [!DNL Analysis Workspace] nicht verfügbar. Diese Abzeichen sind auch nicht verfügbar, wenn derselbe Bericht in [!DNL Target] angezeigt wird. Ein Gewinner-Abzeichen „Stern“, das in einem [!DNL Target]-Bericht für eine **[!UICONTROL Aktivität mit automatisierter Zuordnung]** angezeigt wird, die A4T verwendet, sollte ignoriert werden. Dieses Badge spiegelt regelmäßige Konfidenzberechnungen wider, nicht die Berechnungen, die **[!UICONTROL Automatische Zuordnung]** verwendet.

+++

### Automatisches Targeting {#at}

+++ Trainingshäufigkeit und Datenverzögerung

**[!UICONTROL Modelle mit automatischem Targeting]** werden wie gewohnt alle 24 Stunden trainiert. Konversionsereignisdaten aus [!DNL Analytics] werden jedoch um weitere sechs bis 24 Stunden verzögert. Daher verfolgt die Verteilung des Traffics durch [!DNL Target] die neuesten Ereignisse, die in [!DNL Analytics] erfasst wurden. Diese Verzögerung hat den größten Effekt in den ersten 48 Stunden nach der Aktivierung einer Aktivität. Nach fünf Tagen spiegelt die Leistung der Aktivität das Konversionsverhalten von [!DNL Analytics] genauer wider.

Erwägen Sie die Verwendung von **[!UICONTROL automatisierter Zuordnung]** anstelle von **[!UICONTROL automatischem Targeting]** für kurzzeitige Aktivitäten, bei denen der meiste Traffic innerhalb der ersten fünf Tage der Aktivität auftritt.

+++

+++ Sitzungslänge

Wenn [!DNL Analytics] die Datenquelle für eine **[!UICONTROL Aktivität vom Typ Automatisches Targeting]** ist, enden Sitzungen nach Ablauf von sechs Stunden. Konversionen, die nach sechs Stunden auftreten, werden nicht gezählt.

Weitere Informationen finden Sie unter [Attributionsmodelle und Lookback-Fenster](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html?lang=de).

+++

## Tutorials {#tutorials}

[!DNL Adobe Analytics] **[!UICONTROL Analysis Workspace]** bietet umfangreiche Analysefunktionen. Es sind jedoch einige Änderungen am standardmäßigen Bedienfeld von **[!UICONTROL Analytics for Target]** erforderlich, um die **[!UICONTROL Aktivitäten der automatischen Zuordnung]** und des automatischen Targetings **[!UICONTROL korrekt zu interpretieren.]** Die Änderungen sind aufgrund der Unterschiede zwischen Experimentieraktivitäten (manuelle A/B- und **[!UICONTROL automatische Zuordnungs]**) und Personalisierungsaktivitäten (**[!UICONTROL automatisches Targeting]**) erforderlich. Jedes der folgenden Tutorials führt Sie durch die empfohlenen Änderungen zur Analyse der Aktivitäten in [!DNL Analysis Workspace].

| Aktivitätstyp | Tutorial |
|---|---|
| **[!UICONTROL Automatische Zuordnung]** | [Einrichten von A4T-Berichten in Analysis Workspace für Aktivitäten des Typs „Automatische Zuordnung“](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html?lang=de){target=_blank} |
| **[!UICONTROL Automatisches Targeting]** | [Einrichten von A4T-Berichten in Analysis Workspace für automatische Targeting-Aktivitäten](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=de){target=_blank} |

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}
