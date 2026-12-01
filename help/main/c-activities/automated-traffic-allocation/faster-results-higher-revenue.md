---
keywords: Automatisierte Traffic-Zuordnung;Targeting;Automatische Zuordnung;Automatische Zuordnung
description: Erfahren Sie, wie eine [!UICONTROL Aktivität zur automatischen Zuordnung] in [!DNL Adobe Target] einen Gewinner aus zwei oder mehr Erlebnissen identifiziert und dem Gewinner automatisch mehr Traffic zuweist.
title: Können [!UICONTROL Aktivitäten mit automatisierter Zuordnung] schnellere Ergebnisse und höhere Umsätze erzielen?
feature: Auto-Allocate
role: User
level: Beginner
exl-id: 104ad88f-044b-4c2f-bdaf-f023fd1787a5
TQID: 'https://experienceleague.adobe.com/aSxZ0Zp3cm0x-fVBXHWW4OiXd3Riz-tuhBiw0f8m4lk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '580'
ht-degree: 0%
---
# Wie [!UICONTROL Automatische Zuordnung] einen manuellen Test übertrifft {#faster-results-higher-revenue}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, warum eine Aktivität vom Typ **[!UICONTROL Automatische Zuordnung]** schnellere Ergebnisse und höhere Umsätze als ein manueller A/B-Test liefern kann, wie sie funktioniert und wann die manuelle Traffic-Zuordnung die bessere Wahl bleibt.

>[!ENDSHADEBOX]

Bei einer manuellen A/B-Aktivität gehen Konversionen verloren, da das erfolgreichste Erlebnis erst dann für die gesamte Zielgruppe verfügbar ist, wenn die Aktivität abgeschlossen ist. Ihre Traffic-Verteilung bleibt fest, selbst wenn Sie erkennen, dass einige Erlebnisse andere übertreffen, und die Aktivität muss ihren gesamten Verlauf nehmen, bevor Sie auf einen Gewinner reagieren können.

## Automatisches Zuweisen von Traffic {#auto-allocating-traffic}

**[!UICONTROL Die automatische Zuordnung]** ist die beste Option, wenn Sie das erfolgreichste Erlebnis öfter und früher in der Aktivität bereitstellen und gleichzeitig die Einrichtungs- und Berechnungskosten für die Auswahl von Stichprobengrößen, Konfidenzniveaus und anderen statistischen Konzepten entfernen oder reduzieren möchten.

## Wie funktioniert die [!UICONTROL automatische Zuordnung]? {#how-it-works}

**[!UICONTROL Automatische Zuordnung]** verwendet das Prinzip des mehrarmigen Banditen. Ein einarmiger Bandit ist ein umgangssprachlicher Begriff für einen Spielautomaten. Stellen Sie sich die automatische Zuordnung des Traffics als eine Reihe von Spielautomaten vor, in diesem Fall Testvarianten, deren Griffe zuerst gleich gezogen werden. Im Laufe der Zeit zahlen sich eine oder mehrere Maschinen oder Testvarianten möglicherweise mehr aus als andere. Wenn diese Situation eintritt, fängt ein Spieler natürlich an, die Griffe der Maschinen, die gewinnen häufiger zu ziehen. In Bezug auf die Traffic-Zuordnung stellt [!DNL Target] mehr Besuchern das Erlebnis bzw. die Erlebnisse bereit, die mehr gewinnen.

Die folgende Abbildung zeigt eine zweiwöchige A/B-Aktivität. Mit **[!UICONTROL automatisierter Zuordnung]** leitet [!DNL Target] zu Beginn des Tests einen größeren Teil des Traffics an den Gewinner um, während das erfolgreichste Erlebnis entsteht.

![Abbildung mit automatischer Zuordnung](/help/main/c-activities/automated-traffic-allocation/assets/Auto-Allocate-test.png)

## Wie liefert [!UICONTROL Automatische Zuordnung] schnellere Ergebnisse? {#faster-results}

Mehr Besucher sehen die Varianten, die am besten abschneiden. Wenn eine einzelne Variante nach vorne fährt, werden noch mehr Besucher auf das erfolgreichste Erlebnis umgeleitet, während der Test noch läuft. Diese Methode ist besonders hilfreich, wenn die A/B-Aktivität während eines Kerngeschäfts ausgeführt wird, z. B. während eines Urlaubs, eines Produktstarts oder eines Weltereignisses.

## Wie kann die [!UICONTROL automatische Zuordnung] zu einem höheren Umsatz führen? {#higher-revenue}

**[!UICONTROL Durch die automatische Zuordnung]** wird der Gewinner schneller gefunden als bei einer manuellen A/B-Aufteilung, sodass Sie diesen Gewinner sofort nutzen können, um Umsätze zu erzielen, die bei einem herkömmlichen oder manuellen Ansatz verloren gegangen wären. **[!UICONTROL Durch die automatische Zuordnung]** wird mehr Traffic an das Erlebnis mit der höchsten Konversionsrate geleitet, sodass Ihr Umsatz während der Ausführung und des Lernens der Aktivität gesteigert werden kann.

Im folgenden Beispiel erzielte **[!UICONTROL Automatische Zuordnung]** während des Tests mehr Umsatz, indem mehr Traffic (40 %) auf Experience D verschoben wurde, das die höchste Konversionsrate aufwies.

![Die automatische Zuordnung bietet eine höhere Umsatzabbildung](/help/main/c-activities/automated-traffic-allocation/assets/five-experiences.png)

## In welchen Fällen sollte ich bei der manuellen Traffic-Zuordnung bleiben? {#manual-allocation}

Ein manueller A/B-Test ist die am besten geeignete Option, wenn Sie die Reihenfolge ändern müssen, in der jedes Erlebnis im Verhältnis zu den anderen durchgeführt wird. **[!UICONTROL Automatische Zuordnung]** findet und nutzt die besten Köpfe, garantiert jedoch nicht die Unterscheidung zwischen Erlebnissen mit schlechterer Leistung. Verwenden Sie die manuelle Traffic-Zuordnung , um vollständig zu steuern, wie viel Ihres Besucher-Traffics die einzelnen Testvarianten sieht, und um die statistischen Schwellenwerte anzupassen, die für Ihr Unternehmen relevant sind.

## Erste Schritte {#get-started}

Sind Sie bereit, Ihre erste **[!UICONTROL automatische Zuordnungsaktivität]** zu starten? Siehe [Erstellen einer automatischen Zuordnungsaktivität](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md) und die [Übersicht über die automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md).

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-automated-traffic-allocation-faster-results-higher-revenue.md}}
