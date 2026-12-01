---
keywords: Welcome Kit; Target Welcome Kit; Intro; Einführung; Erste Schritte
description: Beginnen wir nun mit Ihrer ersten Aktivität in Adobe [!DNL Target], damit Sie schon bald einen ROI aus Ihrer Investition erzielen können.
title: Ich möchte meine erste Aktivität in Target erstellen. Wo beginne ich?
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
source-git-commit: 9cae5f17730b26a3c4f080bb63bbd4a25e4624e0
workflow-type: tm+mt
source-wordcount: '1754'
ht-degree: 69%
---
# Kapitel 7: Erstellen und Ausführen Ihrer ersten [!DNL Target]-Aktivität

Sie möchten nun mit Ihrer ersten Aktivität in [!DNL Target] beginnen? Exzellent. Am besten nehmen wir uns eine Aktivität für Ihre Website, Ihre mobile Site oder Ihre mobile App vor, die nicht übermäßig komplex ist, Ihnen aber einen schnellen ROI bietet und Sie das Potenzial des Testens und Personalisierens mit [!DNL Target] ahnen lässt. Je nach Organisation und geschäftlichem Schwerpunkt könnten Sie mit Ihrer ersten Aktivität drei verschiedene Routen einschlagen.

Entscheidend für Ihre erste Aktivität ist jedoch die Festlegung einer Baseline für die Geschäftsmetrik, die Sie verbessern möchten - Umsatz, Clickthroughs, Formularübermittlungen, abgeschlossene Registrierungen usw. Bei einem A/B-Test können Sie das aktuelle Erlebnis oder Angebot häufig als „Kontrolle“ verwenden und die Wirkung einer Varianz dieses Erlebnisses oder Angebots daran messen. Bei den meisten Personalisierungsaktivitäten werden Sie jedoch im Idealfall die Leistung des aktuellen Erlebnisses bestimmen, bevor Sie eine personalisierte Version davon starten. Nur so können Sie die Wirksamkeit der Personalisierung messen.

## Route 1: A/B-Test zur Messung des gesamten Besucher-Traffics

Sie können eine grundlegende [A/B-Testaktivität](/help/main/c-activities/t-test-ab/test-ab.md) einrichten, mit der Sie eine Varianz eines Angebots oder Erlebnisses mit einer oder mehreren anderen Varianzen vergleichen, um festzustellen, welche dieser Varianzen Ihre Besucher bevorzugen. Wenn Sie nur nach der erfolgreichsten Variante suchen, können Sie im zweiten Schritt des A/B-Testsetups auf [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) klicken, um schnellere Ergebnisse zu erzielen.

Beispiel: Ein Medienunternehmen testet Varianzen seiner aktuellen Version eines Geschenk-Abo-Angebots auf der Homepage seiner Website bzw. mobilen Site, um festzustellen, welche Varianz mehr Besucher veranlasst, das Geschenk-Abo zu erwerben. Bei Auswahl der Option „Automatische Zuordnung“ verlagert die Aktivität während der Testausführung mehr Traffic auf die erfolgreichste Varianz. Andernfalls müssen Sie die erfolgreichste Varianz nach Abschluss des Tests manuell live schalten.

## Route 2: Personalisierung für eine bestimmte Zielgruppe

Sie können eine [Erlebnis-Targeting](/help/main/c-activities/t-experience-target/experience-target.md) (XT)-Aktivität einrichten, die auf eine bestimmte Zielgruppe ausgerichtet ist, von der Sie wissen, dass sie für Sie wertvoll ist. Diese Aktivität beinhaltet ein Angebot oder Erlebnis, von dem Sie meinen, dass es Anklang bei dieser Zielgruppe findet.

Beispiel: Eine Fluggesellschaft möchte ihre Platin-Mitglieder mit einem speziellen Angebot belohnen und sie stärker an sich binden und bietet ihnen beim nächsten Kauf eines Flugtickets die doppelte Punktzahl.

## Route 3: Maßstabsgerechte Personalisierung für einzelne Besucher durch KI und Automatisierung

Mit einer KI-gesteuerten Aktivität können Sie jedem Besucher das beste Erlebnis aus mehreren Varianzen bereitstellen. Dazu wählen Sie im zweiten Schritt des A/B-Testsetup-Workflows die Option [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) aus. Die Verwendung von automatischem Targeting kann bei Ihrer ersten Aktivität äußerst nützlich sein, wenn Sie nicht wissen, welches Erlebnis bei verschiedenen Besuchern Anklang findet. Bei automatischem Targeting überlassen Sie Machine-Learning-Algorithmen die Bewertung prädiktiver Attribute in Echtzeit. Machine Learning stellt also fest, welche Attribute Ihrer Besucher für die Ermittlung des bereitzustellenden Erlebnisses am wichtigsten sind.

Beispiel: Ein Telekommunikationsunternehmen, das verschiedene Telefonmarken und -modelle vertreibt, aktiviert automatisches Targeting, um mithilfe von Automatisierung und Machine Learning zu ermitteln, welches von vier Erlebnissen oder Angeboten auf seiner Homepage bzw. auf dem Startbildschirm seiner mobilen App am meisten Anklang bei seinen vielfältigen Besuchern findet.

## Entwickeln einer Aktivitätsidee

Nun gut: Sie könnten nun einfach testen, welche Wirkung die Änderung Ihrer Schaltflächenfarbe hat. Was halten Sie aber davon, etwas zu testen und zu personalisieren, das wirkliches Potenzial hat zu zeigen, welche Macht [!DNL Target] hat, die Nadeln der Geschäftsmetriken, die für Ihr Unternehmen wirklich bedeutend sind, nach oben zu treiben? Etwas, das die Augenbrauen Ihrer Führungskräfte und Geschäftsleiter in der Vorstandsetage tatsächlich nach oben zieht.

In dieser Liste geben wir Ihnen einige Tipps für die Entwicklung einer Aktivitätsidee, die einfach umzusetzen ist, aber eine große Wirkung auf die Geschäftsmetriken haben kann:

* **Nutzen Sie, was Sie kennen.** Vielleicht kennen Sie Ihre Kunden gut und haben bereits eine Vorstellung davon, was bei ihnen auf Anklang stößt. Nutzen Sie Ihr Wissen für die Entwicklung personalisierter Erlebnisse.
* **Analyselösung verwenden.** Suchen Sie nach den Stellen auf Ihrer Site, an denen Kunden einen Kaufvorgang abgebrochen oder eine Seite verlassen haben. Überprüfen Sie diese Seiten und stellen Sie eine Hypothese dazu auf, weshalb Ihre Kunden diese Seiten vor der Durchführung der gewünschten Aktion verlassen haben.
* **Nutzen Sie Ihre eigene Urteilskraft.** Sehen Sie sich die wichtigsten Seiten Ihrer Website an und hören Sie in puncto notwendiger Verbesserungen auf Ihr Bauchgefühl. Vielleicht ist eine Produktdetailseite zu überfüllt und wortreich, vereinfachen Sie sie. Vielleicht ist die Kauf-Schaltfläche nur schwer zu finden. Verschieben Sie sie an eine augenfälligere Stelle.
* **Sehen Sie sich die Mitbewerber an.** Ein schneller Blick auf die Websites Ihrer Konkurrenten zeigt Ihnen womöglich bereits Designs, Angebote, Kopien und andere Elemente, die Sie als hoch wirksam in puncto Geschäftsergebnisse überzeugen. Überlegen Sie, wie Sie diese Ansätze auf Ihrer Website umsetzen könnten.
* **Greifen Sie das Feedback Ihrer Kunden auf.** Vielleicht wissen Sie aus Kundenumfragen oder Auswertungen von Kundendienstanrufen bereits, wo Ihre Kunden Spielraum für eine Verbesserung ihres Erlebnisses sehen. Identifizieren Sie einen wirklichen, vielfach erwähnten Schmerzpunkt und entwickeln Sie ein Erlebnis, das diesen beseitigt.

Vergessen Sie nicht, dass Sie bei der Vorstellung Ihrer Testidee in der Lage sein sollten zu erklären – idealerweise unterstützt durch Daten –, weshalb die von Ihnen vorgeschlagene Testidee Ihrer Meinung nach das Kundenerlebnis und die für Ihr Unternehmen wichtigen Metriken verbessern kann.

## Planen Ihrer Aktivität mit dem Aktivitätsplaner

Wir haben den [Adobe Target-Aktivitätsplaner](/help/main/assets/activity-planner.pdf) als eigenständige PDF einbezogen, die Sie speichern und immer wieder verwenden können. Klicken Sie auf den Link, um die PDF-Datei anzuzeigen. Klicken Sie mit der rechten Maustaste, um die Datei herunterzuladen.

Für die Planung einer effektiven Aktivität sollten Sie alle Bereiche des Planers ausfüllen. Nutzen Sie dieses Tool, während Sie gemeinsam mit Ihren Kollegen über Ihre Test- und Personalisierungsaktivitäten diskutieren.

![Adobe Target-Aktivitätsplaner](/help/main/c-intro/assets/activity-planner.png)

Die folgenden Gedanken sollten in jeden Bereich des Planers einfließen:

### Was kann verbessert werden?

Legen Sie fest, welchen Kanal oder Touchpoint Sie verbessern möchten. Tragen Sie die URL des Elements im Planer ein oder beschreiben Sie das Element. In diesem Fall fügen Sie die URL der Web-Seite hinzu, für die Sie eine Testvariante oder ein personalisiertes Erlebnis erstellen möchten.

### Wie lautet Ihre Hypothese?

Beschreiben Sie das Problem des aktuellen Website-Erlebnisses genau – mit Angabe der Daten oder Quellen, durch die Sie auf dieses Problem aufmerksam wurden. Beschreiben Sie, was Sie ändern möchten und weshalb Sie meinen, dass sich das Kundenerlebnis dadurch verbessert. Beschreiben Sie abschließend das erwartete Ergebnis. Formulieren Sie dabei auch den Geschäftswert (in Erfolgsmetriken), den Sie meinen, mit diesem neuen Erlebnis erzielen zu können.

### Welche Art von Aktivität benötigen wir?

Wählen Sie den beabsichtigten Aktivitätstyp aus. Informationen zu den verfügbaren Aktivitätstypen finden Sie im Thema [Target-Aktivitätstypen](/help/main/c-activities/target-activities-guide.md) sowie im Kapitel [Adobe Target auf einen Blick](/help/main/c-intro/target-welcome-kit-2.md).

### An welche Zielgruppe richtet sich die Aktivität?

In einen A/B-Test mit einem Kontrollerlebnis und einer Varianz könnten Sie beispielsweise die gesamte Besucher-Population einbeziehen. Standardmäßig leitet [!DNL Target] 50 Prozent des Traffics dem Kontrollerlebnis und 50 Prozent der Varianz zu. Bei einer Personalisierung können Sie jedoch die Zielgruppe(n) beschreiben, an die sich die Personalisierung richtet. Wenn Sie KI nutzen möchten, können Sie einfach anmerken, dass Sie KI für die Personalisierung für einzelne Besucher verwenden werden. In Ihrer Hypothese sollten Sie unbedingt auch angeben, weshalb Sie für eine Aktivität eine bestimmte Zielgruppe auswählen (sofern Sie eine auswählen).

### Anhand welcher primären Metrik soll die Wirkung der Aktivität gemessen werden?

Beschreiben Sie die Geschäftsmetrik(en), die Sie als Indikator für den Erfolg Ihrer Aktivität verwenden möchten. Beispielsweise die Steigerung des Umsatzes pro Besucher (RPV), die Steigerung der Konversionsrate oder die Steigerung des durchschnittlichen Bestellwerts (AOV). Je besser sich die Wirkung auf das Geschäftsergebnis abstimmen lässt, desto besser. Wenn Sie also die Wirkung auf den Umsatz abstimmen können, ist das ideal.

### Und wie lautet die sekundäre Metrik?

Hier gilt das Gleiche wie für die primäre Metrik. Wählen Sie eine Metrik aus, mit der Sie die Auswirkung der Aktivität auf das Unternehmen messen möchten.

### Welche Ressourcen oder Teams müssen einbezogen werden?

Wenn Sie für Ihre Aktivität die Unterstützung eines Designers, eines Web-Entwicklers oder eines Datenanalytikers benötigen, dokumentieren Sie dies hier. Beschreiben Sie auch deren Aufgaben im Rahmen der Aktivität.

### Wenn ein Test ausgeführt wird: Wie lange sollte dieser ausgeführt werden, um zu einem signifikanten Ergebnis zu führen?

Um aus dem Test einen statistisch signifikanten Schluss ziehen zu können, muss in die Testpopulation eine gewisse Anzahl an Besuchern einfließen. Überlegen Sie: Können Sie dem Ergebnis trauen, wenn nur zwei Personen an dem Test teilnehmen?

[!DNL Target] stützt sich bei der Bestimmung, ob ein Test statistisch relevant ist, auf statistische Prinzipien. Der [!DNL Adobe Target] [Rechner für den Stichprobenumfang](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) hilft Ihnen, die Dauer einer Testausführung auf Grundlage der benötigten Konfidenz in die Ergebnisse zu bestimmen. Klicken Sie auf den Link [!UICONTROL Weitere Informationen] in diesem Feld, um den Rechner zu öffnen.

### Wie wichtig ist diese Aktivität?

Keine Organisation verfügt über unbegrenzte Ressourcen, um alle nur denkbaren Test- und Personalisierungsaktivitäten tatsächlich zu verwirklichen. Vergeben Sie in diesem Bereich eine Zahl, z. B. zwischen 1 und 5, oder eine andere Art von Bewertung für die relative Bedeutung dieser Aktivität für das Unternehmen, z. B. „niedrig“, „mittel“ oder „hoch“. Bei der Priorisierung einer Aktivität empfiehlt es sich, den Aufwand, die Zeit und die Kosten für die Einrichtung der Aktivität dem Nutzen der Aktivität für das Unternehmen gegenüberzustellen.

### Was sind die Ergebnisse?

Nach Abschluss der Aktivität müssen Sie die Ergebnisse dokumentieren. Stellen Sie sicher, dass Sie eine Verbindung zwischen den Ergebnissen und der ursprünglichen Hypothese, allen wichtigen Zielgruppen der Aktivität und der oben genannten primären und sekundären Erfolgsmetrik herstellen, die Sie für die Bewertung des Aktivitätsergebnisses verwenden wollten. Im nächsten Kapitel sprechen wir über die Kommunikation dieser Ergebnisse im Unternehmen.

### Wie kann die Aktivität verbessert werden? Was sind die nächsten Schritte?

Die Ergebnisse einer Aktivität liefern oft Einblicke in Aktionen, die als Nächstes notwendig sind. Wenn eine Erlebnisvarianz sehr erfolgreich war, sollten Sie diese auf Ihrer Website hart codieren. Möglicherweise sehen Sie auch Möglichkeiten, diesen Erfolg auf ähnliche Seiten zu übertragen. Vielleicht deuten die Ergebnisse aber auch darauf hin, dass am Kundenerlebnis dieser Seite noch sehr viel mehr optimiert werden muss. Verwenden Sie diesen Bereich, um wichtige Erkenntnisse aus der Aktivität zu dokumentieren und zu dokumentieren, was Sie auf der Grundlage dieser Erkenntnisse tun werden.

## Öffnen von [!DNL Target] und Erstellen und Starten Ihrer Aktivität

Sie haben den Aktivitätsplaner ausgefüllt. Jetzt ist es an der Zeit, mit der Lösung zu beginnen und Ihre Aktivität zu erstellen. Mit [!DNL Target] können Sie Ihre Web-Seite im [!UICONTROL Visual Experience Composer] ganz einfach ändern.

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-7.md}}
