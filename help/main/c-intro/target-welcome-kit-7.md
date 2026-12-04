---
keywords: Welcome Kit; Target Welcome Kit; Intro; Einführung; Erste Schritte
description: Beginnen Sie mit einer ersten Aktivität in Adobe [!DNL Target], um einen ROI aus der Investition zu erzielen.
title: 'Kapitel 7: Erstellen und Ausführen Ihrer ersten [!DNL Target]-Aktivität'
feature: Overview
role: User
level: Beginner
exl-id: 4d07b088-a577-4c82-b35f-18d0be8428d8
TQID: 'https://experienceleague.adobe.com/q9wWzcT6SV-CjcPBnxGmf4Nqwh8hIFBclxBo5O8nQ-M'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1596'
ht-degree: 13%
---

# Kapitel 7: Erstellen und Ausführen Ihrer ersten [!DNL Target]-Aktivität {#welcome-kit-7}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Route auswählen, eine Idee generieren und eine erste [!DNL Target]-Aktivität mit dem Aktivitätsplaner planen, bevor Sie sie erstellen und starten.

>[!ENDSHADEBOX]

Eine erste [!DNL Target]-Aktivität für eine Website, eine mobile Site oder eine mobile App muss nicht übermäßig komplex sein, kann aber einen schnellen ROI bieten und das Potenzial des Testens und Personalisierens mit [!DNL Target] aufzeigen. Je nach Organisation und Fokus gibt es drei Routen für die erste Aktivität.

Entscheidend für eine erste Aktivität ist die Festlegung einer Baseline für die Geschäftsmetrik zur Verbesserung von Aktivitäten wie Umsatz, Clickthroughs, Formularübermittlungen oder abgeschlossenen Registrierungen. Bei einem A/B-Test kann das aktuelle Erlebnis oder Angebot häufig als „Kontrolle“ verwendet werden, an der die Wirkung einer Variante dieses Erlebnisses oder Angebots gemessen wird. Bei den meisten Personalisierungsaktivitäten wird die Leistung des aktuellen Erlebnisses idealerweise vor dem Start einer personalisierten Version bestimmt. Auf diese Weise lässt sich die Wirkung der Personalisierung messen.

## Route für die erste Aktivität wählen

### Route 1: A/B-Test zur Messung des gesamten Besucher-Traffics

Eine grundlegende [A/B-Testaktivität](/help/main/c-activities/t-test-ab/test-ab.md) testet eine Varianz eines Angebots oder Erlebnisses mit einer oder mehreren anderen Varianzen, um festzustellen, welche dieser Varianzen Besucher bevorzugen. Wenn nur die erfolgreichste Variante benötigt wird, kann KI durch die Auswahl von [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) im zweiten Schritt des A/B-Testsetups schnellere Ergebnisse erzielen.

Beispiel: Ein Medienunternehmen testet Varianzen seiner aktuellen Version eines Geschenk-Abo-Angebots auf der Homepage seiner Website bzw. mobilen Site, um festzustellen, welche Varianz mehr Besucher veranlasst, das Geschenk-Abo zu erwerben. Bei der automatischen Zuordnung verlagert die Aktivität während der Testausführung mehr Traffic auf die erfolgreichste Variante. Andernfalls wird das erfolgreichste Erlebnis nach Abschluss des Tests manuell live geschaltet.

### Route 2: Personalisierung für eine bestimmte Zielgruppe

Eine [Erlebnis-Targeting](/help/main/c-activities/t-experience-target/experience-target.md) (XT)-Aktivität richtet sich an eine bestimmte Zielgruppe, von der bekannt ist, dass sie für ein Angebot oder Erlebnis wertvoll ist, von dem bekannt ist, dass sie bei ihr Anklang findet.

Beispiel: Eine Fluggesellschaft möchte ihre Platin-Mitglieder mit einem speziellen Angebot belohnen und sie stärker an sich binden und bietet ihnen beim nächsten Kauf eines Flugtickets die doppelte Punktzahl.

### Route 3: Anwendung von KI und Automatisierung zur skalierten Personalisierung auf einzelne Besucher

Eine KI-gesteuerte Aktivität kann jedem Besucher das beste Erlebnis aus mehreren Varianten bieten, indem im zweiten Schritt des A/B-Testsetups die Option [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) ausgewählt wird. Die Verwendung von automatischem Targeting ist für eine erste Aktivität nützlich, wenn nicht bekannt ist, welches Erlebnis bei verschiedenen Besuchern Anklang findet. Mit automatischem Targeting bewertet und bewertet maschinelles Lernen prädiktive Attribute in Echtzeit und bestimmt, welche Attribute der Besucher für die Entscheidung über das bereitzustellende Erlebnis am wichtigsten sind.

Beispiel: Ein Telekommunikationsunternehmen, das verschiedene Telefonmarken und -modelle vertreibt, aktiviert automatisches Targeting, um mithilfe von Automatisierung und Machine Learning zu ermitteln, welches von vier Erlebnissen oder Angeboten auf seiner Homepage bzw. auf dem Startbildschirm seiner mobilen App am meisten Anklang bei seinen vielfältigen Besuchern findet.

## Entwickeln einer Aktivitätsidee

Ein einfacher Test zur Änderung der Schaltflächenfarbe oder Kopie ist möglich, aber ein Test, der zeigt, wie [!DNL Target] die wichtigen Geschäftsmetriken verschieben kann, ist wertvoller. Idealerweise lenkt die Aktivität auch die Aufmerksamkeit der Führungskräfte in der C-Suite und der Führungskräfte in den Geschäftsbereichen auf sich.

Im Folgenden finden Sie einige Möglichkeiten, um Aktivitätsideen zu entwickeln, die einfach zu implementieren sind, aber eine große geschäftliche Auswirkung haben können:

* **Verwenden Sie, was bereits bekannt ist.** Die Kunden sind vielleicht schon sehr gut bekannt und haben ein Gespür dafür, was bei ihnen auf Anklang stößt. Nutzen Sie Ihr Wissen für die Entwicklung personalisierter Erlebnisse.
* **Analyselösung verwenden.** Suchen Sie nach den Stellen auf der Site, an denen Kunden einen Kaufvorgang abgebrochen oder eine Seite verlassen haben. Überprüfen Sie die Seiten und stellen Sie eine Hypothese dazu auf, was dazu führen könnte, dass sie beendet werden, bevor Sie die gewünschte Aktion ausführen.
* **Beobachtung verwenden.** Sehen Sie sich die wichtigsten Seiten der Website an und hören Sie in puncto notwendiger Verbesserungen auf Bauchgefühl. Eine Produktdetailseite ist möglicherweise zu überfüllt und wortreich, vereinfachen Sie sie also. Eine Kaufschaltfläche ist möglicherweise schwer zu finden. Verschieben Sie sie daher an eine auffälligere Position.
* **Sehen Sie sich die Mitbewerber an.** Ein schneller Blick auf die Websites von Mitbewerbern zeigt Ihnen womöglich Designs, Angebote, Kopien und andere Elemente, die für Geschäftsergebnisse äußerst effektiv sind. Überlegen Sie, wie Sie diese Ansätze auf der Website ausprobieren können.
* **Kunden-Feedback verwenden.** Kunden haben möglicherweise im Rahmen einer Online-Umfrage oder bei Kundendienstanrufen Verbesserungen an ihrem Erlebnis vorgeschlagen. Identifizieren Sie einen wirklichen, vielfach erwähnten Schmerzpunkt und entwickeln Sie ein Erlebnis, das diesen beseitigt.

Eine vorgeschlagene Testidee sollte erklärbar sein, idealerweise mit Daten, und zwar im Hinblick darauf, warum sie das Kundenerlebnis und die für das Unternehmen wichtigen Metriken verbessern kann.

## Planen der Aktivität mit dem Aktivitätsplaner

Der [Adobe Target-Aktivitätsplaner](/help/main/assets/activity-planner.pdf) ist als eigenständige PDF enthalten, die gespeichert und immer wieder verwendet werden kann. Klicken Sie auf den Link, um die PDF-Datei anzuzeigen, und klicken Sie mit der rechten Maustaste, um sie herunterzuladen. Jeder Bereich des Planers muss ausgefüllt werden, um eine effektive Aktivität auszuführen. Verwenden Sie den Planer, wenn Sie Ideen für Test- und Personalisierungsaktivitäten mit anderen austauschen.

![Adobe Target-Aktivitätsplaner](/help/main/c-intro/assets/activity-planner.png)

Die folgende Liste beschreibt die Denkart, die in jeden Bereich des Planers geht:

* **Was kann verbessert werden?**

  Select : Der Kanal oder Touchpoint zur Verbesserung. Tragen Sie die URL des Elements im Planer ein oder beschreiben Sie das Element. Fügen Sie in diesem Fall die URL der Web-Seite hinzu, für die eine Testvarianz oder ein personalisiertes Erlebnis geplant ist.

* **Wie lautet Ihre Hypothese?**

  Erklären Sie das Problem mit dem aktuellen Web-Seiten-Erlebnis klar und deutlich, einschließlich der Daten oder Quellen, die zur Identifizierung des Problems verwendet werden. Erläutern Sie, was geändert werden soll und warum die Änderung das Kundenerlebnis verbessern soll. Beschreiben Sie abschließend das erwartete Ergebnis und den Geschäftswert (in Form von Erfolgsmetriken), den das neue Erlebnis bieten soll.

* **Welche Art von Aktivität ist erforderlich?**

  Select aktiviert das Kontrollkästchen des auszuführenden Aktivitätstyps. [Target-Aktivitätstypen](/help/main/c-activities/target-activities-guide.md) und [Kapitel 2: Target auf einen Blick](/help/main/c-intro/target-welcome-kit-2.md) beschreiben die verschiedenen verfügbaren Aktivitätstypen.

* **Wer ist die Zielgruppe?**

  In einen A/B-Test mit einem Kontrollerlebnis und einer Variante kann beispielsweise die gesamte Besucherpopulation einbezogen werden. Standardmäßig leitet [!DNL Target] 50 Prozent des Traffics dem Kontrollerlebnis und 50 Prozent der Varianz zu. Beschreiben Sie bei der Personalisierung die Zielgruppe(n), für die die Personalisierung durchgeführt werden soll(en). Beachten Sie bei der Verwendung von KI, dass KI für den einzelnen Benutzer personalisiert wird. Die Hypothese sollte angeben, warum eine bestimmte Zielgruppe für eine Aktivität ausgewählt wird, sofern eine ausgewählt wird.

* **Was sind die primären und sekundären Metriken zur Messung der Wirkung der Aktivität?**

  Beschreiben Sie die Geschäftsmetriken, die den Erfolg der Aktivität anzeigen, z. B. gestiegener Umsatz pro Besucher (RPV), Konversionsrate oder durchschnittlicher Bestellwert (AOV). Je stärker die Auswirkungen mit dem Geschäftsergebnis verknüpft sind, desto besser. Daher ist es ideal, die Auswirkungen mit dem Umsatz zu verknüpfen.

  Die sekundären Metriken verfolgen denselben Ansatz. Select : Eine Metrik, mit der die Auswirkungen der Aktivität auf das Unternehmen gemessen werden können.

* **Welche Ressourcen und Teams müssen einbezogen werden?**

  Wenn für die Aktivität die Unterstützung eines Designers, eines Web-Entwicklers oder eines Datenanalytikers erforderlich ist, dokumentieren Sie dies hier. Beschreiben Sie dabei, was im Rahmen der Aktivität getan werden muss.

* **Wie lange muss dieser Test ausgeführt werden, um einen signifikanten Wert zu erreichen, wenn ein Test ausgeführt wird?**

  Um aus dem Test einen statistisch signifikanten Schluss ziehen zu können, ist eine gewisse Besucherzahl in der Testpopulation erforderlich. Mit nur zwei Teilnehmern wäre beispielsweise das Vertrauen in die Ergebnisse gering.

  [!DNL Target] stützt sich bei der Bestimmung, ob die Ergebnisse eines Tests statistisch gültig sind, auf statistische Prinzipien. Der [!DNL Adobe Target] [Rechner für den Stichprobenumfang](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) hilft dabei, die Dauer eines Tests auf Grundlage der in den Ergebnissen erforderlichen Konfidenz zu bestimmen. Klicken Sie auf den Link **[!UICONTROL Weitere Informationen]** in diesem Feld des Planers, um den Rechner zu öffnen.

* **Wie wichtig ist diese Aktivität?**

  Keine Organisation verfügt über unbegrenzte Ressourcen, um alle nur denkbaren Test- und Personalisierungsaktivitäten tatsächlich zu verwirklichen. Verwenden Sie diesen Bereich, um eine Zahl zuzuweisen, z. B. zwischen 1 und 5, oder eine Bezeichnung wie „niedrig“, „mittel“ oder „hoch“, die die relative Bedeutung der Aktivität für das Unternehmen widerspiegelt. In vielen Fällen wird eine Aktivität priorisiert, indem der Aufwand, der Zeitaufwand und die Kosten für die Einrichtung der Aktivität im Vergleich zu dem Nutzen, den sie möglicherweise bringt, berücksichtigt werden.

* **Wie sehen die Ergebnisse aus?**

  Dokumentieren Sie nach Abschluss der Aktivität die Ergebnisse, indem Sie sie an die ursprüngliche Hypothese, alle wichtigen Zielgruppen der Aktivität und die oben genannten primären und sekundären Erfolgsmetriken binden. [Kapitel 8: Kommunikation Ihrer Aktivitätsergebnisse](/help/main/c-intro/target-welcome-kit-8.md) beschreibt, wie diese Ergebnisse kommuniziert werden.

* **Was muss in der Aktivität verfeinert werden? Was sind die nächsten Schritte?**

  Aktivitätsergebnisse liefern oft Einblicke in die nächsten Aktionen. Wenn eine Erlebnisvariante sehr erfolgreich war, könnte es sich lohnen, sie in die Website zu codieren. Es könnte Möglichkeiten geben, diesen Erfolg auf andere ähnliche Seiten anzuwenden. Die Ergebnisse können auch auf weitere Arbeiten hinweisen, die zur Verbesserung des Kundenerlebnisses auf der Seite erforderlich sind. Verwenden Sie diesen Bereich, um die wichtigsten Erkenntnisse aus der Aktivität und die darauf basierenden Maßnahmen zu dokumentieren.

## Target öffnen und die Aktivität erstellen und starten

Erstellen Sie nach Abschluss des Aktivitätsplaners die Aktivität in [!DNL Target]. In [!DNL Target] kann eine Web-Seite im [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md#vec-overview) geändert werden. Eine schrittweise Anleitung finden Sie unter [Erstellen einer A/B-Test-Aktivität](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md#create-ab-activity).

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-7.md}}
