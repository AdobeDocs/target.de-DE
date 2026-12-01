---
keywords: MVT; Multivarianz-Test; Best Practices für Multivarianz-Test; Best Practices für MVT; MVT-Kombinationen; MVT-Berichte
description: Erfahren Sie, wie Sie die Leistung verbessern, Probleme vermeiden und bekannte Probleme korrigieren, die beim Erstellen und Ausführen von [!UICONTROL multivariaten Test]-Aktivitäten in [!DNL Adobe Target] auftreten könnten.
title: Was sind die Best Practices für eine Aktivität vom Typ [!UICONTROL Multivariater Test]?
feature: Multivariate Tests
role: User
level: Intermediate
exl-id: bcd15517-1b5f-4425-9404-1d7dd0689e28
TQID: 'https://experienceleague.adobe.com/nQEf5GZ8-zVZakygPtMAYWk-xoJPdcycFbzCNKTqJ-k'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: b934e7cf-c07f-5a64-924b-3c9da8413e3d
    internal-label: Multivariate Tests
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '868'
ht-degree: 30%
---
# [!UICONTROL Best Practices für Multivarianz-Tests] {#mvt-best-practices}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine **[!UICONTROL Aktivität des Multivarianz-Tests]** planen, erstellen, analysieren und verfolgen können, um zuverlässige Ergebnisse zu erhalten.

>[!ENDSHADEBOX]

Mit den folgenden Tipps können Sie die Leistung verbessern, Probleme vermeiden und bekannte Probleme korrigieren, die beim Erstellen und Ausführen von **[!UICONTROL Aktivitäten mit Multivarianz-Tests]** (MVT) in [!DNL Adobe Target] auftreten könnten.

## Planung {#plan}

* **Verwenden Sie mindestens drei Elemente im Test.**

  Wenn die Anzahl der Elemente niedriger ist, führen Sie eine Reihe von A/B-Tests durch. Weitere Informationen finden Sie unter [Verwendung von Multivarianz-Test vs. A/B](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md#when-to-use-mvt).

* **Beachten Sie den Traffic, den Sie normalerweise erhalten, einschließlich der Anzahl der Impressionen und Konversionen.**

  MVT erfordert ausreichend Traffic, um nützliche Ergebnisse zu generieren. Diese Informationen helfen, die Wahrscheinlichkeit zu reduzieren, einen Test mit Anforderungen zu entwerfen, die den Traffic Ihrer Site überschreiten.

* **Achten Sie auf die Stellen auf Ihrer Seite, an denen mit hoher Wahrscheinlichkeit signifikante Ergebnisse erzielt werden.**

  Ein Banner oder ein Hero-Bild führt wahrscheinlich zu mehr Konversionen als eine Änderung in der Fußzeile. Wenn Sie weniger einflussreiche Orte mit in Ihren Test aufnehmen, erhöhen sich dadurch lediglich das Traffic-Aufkommen und die erforderliche Zeit zum Test der markanteren Orte auf der Seite.

* **Die Elemente müssen voneinander unabhängig bleiben.**

  Testen Sie z. B. Ihr Layout und Ihren Inhalt nicht im selben Test.

* **Überprüfen Sie den HTML-Code auf die Seiten, die Sie testen möchten.**

  Stellen Sie sicher, dass die HTML-Elemente auf Ihrer Site keine doppelten DOM-IDs haben. Doppelte IDs können dazu führen, dass derselbe Inhalt an mehr als einen Ort geliefert wird.

* **Vorbereiten von Seitenvarianten im Voraus.**

  Machen Sie sich mit den unterschiedlichen Inhalten für jedes Angebot vertraut und erstellen Sie Bilder, Text und HTML-Angebote, die Sie wahrscheinlich im Multivarianz-Test verwenden werden.

* **Planen Sie zusätzliche Zeit für die QS ein.**

  Die Anzahl der Erlebnisse steigt, sodass die Qualitätssicherung länger dauert.

## Erstellen {#create}

* **Binden Sie nicht mehr Kombinationen ein, als für den Test erforderlich sind.**

  Jede getestete Kombination erhöht das Traffic-Aufkommen und die erforderliche Zeit zur Erreichung annehmbarer Ergebnisse erheblich. Wenn Sie zum Beispiel über drei Orte mit je drei Angeboten verfügen, entspricht dies 27 möglichen Kombinationen (3 x 3 x 3). Drei Orte, von denen zwei Orte drei mögliche Angebote und ein Ort zwei Angebote enthalten, entsprechen 18 Optionen (3 x 3 x 2). Mit jedem zusätzlichen Ort und Angebot steigt die Anzahl erheblich.

* **Standorte und Angebote benennen.**

  Sie können jeden Ort und jedes Angebot in Ihrem Test umbenennen, sodass die Namen mehr Sinn ergeben. Die Anzahl der Angebote an jedem Ort erscheint im Orts-Header. Nützliche Namen helfen Ihnen, Ihre Angebote bei der Prüfung von Berichten zu identifizieren.

* **Nutzen Sie die Vorschaufunktionen, um unerwünschte Inhaltskombinationen zu vermeiden.**

  Prüfen Sie vor der Live-Schaltung alle Erlebnisse, die durch Ihren Test generiert wurden. Achten Sie darauf, dass keine Kombinationen mit widersprüchlichen Angaben (z. B. 20 % Rabatt und 19 $ Rabatt im selben Erlebnis) oder inkompatiblen Designs wie Hintergrund und Schriftart derselben Farbe vorhanden sind.

* **Verwenden Sie die [Traffic-Schätzung](/help/main/c-activities/c-multivariate-testing/t-create-multivariate-test/traffic-estimator.md#traffic-estimator), um sicherzustellen, dass Ihr Test für die Menge an Traffic ausgelegt ist, die Ihre Seite erhält.**

  Stellen Sie sicher, dass Ihre Testkonfiguration über die **[!UICONTROL Traffic-Schätzung]** eine grüne Anzeige erhält, damit Sie die gewünschten Ergebnisse erhalten.

* **Machen Sie die Alternativen der einzelnen Elemente deutlich unterschiedlich.**

  Obwohl dies nicht erforderlich ist, empfiehlt es sich, für jedes Element dieselbe Anzahl von Alternativen zu verwenden.

## Analyse {#analyze}

* **Nutzen Sie regelmäßig den [Location Contribution-Bericht](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md)**, um die Leistung der einzelnen Standorte und Angebote zu überwachen.

* **Stützen Sie Ihre Entscheidungen im [Erlebnisleistungsbericht](/help/main/c-reports/multivariate-test-reports/experience-performance-report.md) auf die angezeigten Daten, indem Sie die [!UICONTROL besten 5]- und [!UICONTROL schlechtesten 5]-Filter verwenden.**

  Der Filter **[!UICONTROL Alle]** erschwert das Extrahieren der gewünschten Informationen, da nicht alle Erlebnisse im Diagramm angezeigt werden können. Verwenden Sie den Filter **[!UICONTROL Alle]**, wenn Sie ein bestimmtes Erlebnis betrachten möchten, das nicht unter den besten oder schlechtesten fünf liegt.

## Folgemaßnahmen {#follow-up}

* Obwohl Sie mit [!DNL Target] eine Live-Aktivität bearbeiten können, kann das **Bearbeiten einer laufenden Aktivität den Test zurücksetzen.** In Berichten werden einige der Änderungen möglicherweise nicht erkannt. Änderungen an HTML-Angeboten können nur in der Angebotsbibliothek vorgenommen werden.

  Zu den spezifischen Aktionen zum Zurücksetzen von Erlebnisnamen und Berichten gehören:

  * Hinzufügen eines neuen Orts.
  * Löschen eines Orts.
  * Hinzufügen neuer Angebote oder Löschen von Angeboten aus einem vorhandenen Speicherort
  * Bearbeiten von Rich-Text-Angeboten
  * Bearbeiten von Angeboten mit Hintergrundfarbe

* **Wenn die Report Suite beim Bearbeiten einer Aktivität, die [!DNL Analytics]-basierte Metriken verwendet, nicht geladen wird (ein Spinner wird angezeigt),** Metriken in [!DNL Target] Metriken wechseln und dann erneut zu den [!DNL Analytics]-basierten Metriken wechseln. Die Berichtssuite sollte jetzt geladen werden.

* **Führen Sie einen MVT-Test mit einem oder mehreren A/B-Tests durch**, um den bestmöglichen Inhalt für die gewünschten Ergebnisse zu ermitteln. Sobald Sie ermittelt haben, welche Orte und Inhalte Sie am besten bei der Erreichung Ihrer Ziele unterstützen, können Sie einen A/B-Test ausführen, um die Ergebnisse weiter zu verfeinern. Wenn Sie beispielsweise wissen, welche Orte am wichtigsten sind, testen Sie zwei bestimmte Bilder gegeneinander oder vergleichen Sie den Wortlaut oder die Farben einer call to action.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-multivariate-testing-best-practices.md}}
