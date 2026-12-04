---
keywords: Automatisches Targeting;Targeting;Traffic-Zuordnung;häufig gestellte Fragen;FAQ;Fehlerbehebung;Fehlerbehebung
description: Erfahren Sie, wie eine Aktivität vom Typ [!UICONTROL Automatisches Targeting] jedem Besucher das passendste Erlebnis bereitstellt, basierend auf Kundenprofilen und dem Verhalten ähnlicher Besucher.
title: Was ist eine Aktivität vom Typ [!UICONTROL Automatisches Targeting]?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Auto-Target
role: User
level: Intermediate
exl-id: 59ca30dc-45a0-4129-b832-84e1132d3b69
TQID: 'https://experienceleague.adobe.com/uKmfIlOcT-tZgOjuvERXuif-Y5-2Jw3prtPbuBjv1is'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2072'
ht-degree: 12%
---
# Erste Schritte mit [!UICONTROL automatischem Targeting] {#auto-target-overview}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie eine **[!UICONTROL Aktivität vom Typ Automatisches Targeting]** jedem Besucher das passendste Erlebnis bereitstellt, wie sie funktioniert, wie die Traffic-Zuordnung ausgewählt wird und wie sie mit **[!UICONTROL Automated Personalization]** verglichen wird.

>[!ENDSHADEBOX]

**[!UICONTROL Aktivitäten mit automatischem Targeting]** in [!DNL Adobe Target] verwenden fortschrittliche Machine Learning-Algorithmen zur Auswahl eines maßgeschneiderten Erlebnisses aus mehreren leistungsstarken, von Marketingexperten definierten Erlebnissen, um Inhalte zu personalisieren und Konversionen zu fördern. Das automatische Targeting von **[!UICONTROL 1&rbrace; stellt jedem Besucher das passendste Erlebnis bereit, basierend auf dem individuellen Kundenprofil und dem Verhalten früherer Besucher mit ähnlichen Profilen.]**

>[!NOTE]
>
>* **[!UICONTROL Automatisches Targeting]** ist als Teil der [!DNL Target Premium]-Lösung verfügbar. Diese Funktion ist in [!DNL Target Standard] nicht ohne eine [!DNL Target Premium]-Lizenz verfügbar. Weitere Informationen zu den erweiterten Funktionen dieser Lizenz finden Sie unter [Target Premium](/help/main/c-intro/intro.md).
>
>* **[!UICONTROL Analytics for Target]** (A4T) unterstützt **[!UICONTROL automatische Targeting]**-Aktivitäten. Weitere Informationen finden Sie unter [A4T-Unterstützung für Aktivitäten der automatischen Zuordnung und des automatischen Targetings](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

Wenn Sie [eine A/B-Aktivität](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) mit dem angeleiteten dreistufigen Workflow erstellen, wählen Sie auf der Seite **[!UICONTROL Targeting]** (Schritt 2) die Option **[!UICONTROL Automatisches Targeting für personalisierte Erlebnisse]**. Die Schritte finden Sie unter [Erstellen einer automatischen Targeting-Aktivität](/help/main/c-activities/auto-target/create-auto-target.md).

![Einstellungen für die Traffic-Zuordnungsmethode](/help/main/c-activities/automated-traffic-allocation/assets/auto-target.png)

Mit dieser Option innerhalb des A/B-Aktivitätsflusses können Sie maschinelles Lernen verwenden, um Inhalte basierend auf einer Reihe von Erlebnissen, die von Marketing-Experten definiert werden, mit einem Klick zu personalisieren. Das automatische Targeting von **[!UICONTROL 1&rbrace; ermöglicht im Vergleich zu herkömmlichen A/B-Tests oder**&#x200B;[!UICONTROL &#x200B; automatisierter Zuordnung &#x200B;]&#x200B;**maximale Optimierung. Dabei wird bestimmt, welches Erlebnis für jeden Besucher angezeigt werden soll.]** Im Gegensatz zu einer A/B-Aktivität, bei der das Ziel darin besteht, einen einzelnen Gewinner zu finden, bestimmt **[!UICONTROL Automatisches Targeting]** automatisch das beste Erlebnis für einen bestimmten Besucher. Das beste Erlebnis basiert auf dem Besucherprofil und anderen kontextuellen Informationen.

Ähnlich wie **[!UICONTROL Automated Personalization]** verwendet **[!UICONTROL Automatisches Targeting]** einen [Random-Forest-Algorithmus](/help/main/c-activities/t-automated-personalization/algo-random-forest.md), eine führende Datenwissenschafts-Ensemble-Methode, um das beste Erlebnis zu ermitteln, das einem Besucher angezeigt werden soll. **[!UICONTROL Automatisches Targeting]** kann sich an Änderungen im Besucherverhalten anpassen, sodass es dauerhaft ausgeführt werden kann, um eine Steigerung zu ermöglichen. Diese Methode wird auch als „Always-on“-Modus bezeichnet.

Im Gegensatz zu einer A/B-Aktivität, bei der die Erlebniszuordnung für einen bestimmten Besucher beibehalten wird, optimiert **[!UICONTROL automatisches Targeting]** das angegebene Geschäftsziel bei jedem Besuch. Wie in **[!UICONTROL Automated Personalization]** reserviert **[!UICONTROL Automatisches Targeting]** einen Teil des Aktivitäts-Traffics standardmäßig als Kontrollgruppe, um die Steigerung zu messen. Für Besucher in der Kontrollgruppe wird ein zufälliges Erlebnis in der Aktivität bereitgestellt.

## Zu beachten {#considerations}

Beachten Sie die folgenden Punkte, wenn Sie **[!UICONTROL Automatisches Targeting]** verwenden:

* Achten Sie auf die Aktivitäts-Form. Die Leistung hängt mehr von der Anzahl der Standorte × Angebote als von der Anzahl der unbearbeiteten Erlebnisse ab. Große kartesische Kombinationen können das Laden und Bearbeiten im **[!UICONTROL Visual Experience Composer]** verlangsamen, sogar unter den dokumentierten Erfahrungsgrenzen.

  Als Best Practice gilt, **[!UICONTROL automatische Targeting]**- und **[!UICONTROL Automated Personalization]**-Aktivitäten an 4-6 Standorten mit 4-6 Angeboten pro Standort durchzuführen. Größere Konfigurationen werden nicht empfohlen. Diese Aktivitäten werden direkt im Schritt **[!UICONTROL Erlebnisse]** erstellt, sodass die Benutzeroberfläche von [!DNL Target] möglicherweise Inline-Warnungen anzeigt oder das Speichern blockiert, wenn die Konfiguration unterstützte Schwellenwerte überschreitet.

* Sie können eine bestimmte Aktivität nicht vom **[!UICONTROL automatischen Targeting]** zum **[!UICONTROL Automated Personalization]** oder umgekehrt wechseln.
* Nachdem eine Aktivität als Entwurf gespeichert wurde, können Sie nicht von der **[!UICONTROL manuellen]** Traffic-Zuordnung (traditioneller **[!UICONTROL A/B-Test]**) zu **[!UICONTROL automatischem Targeting]** oder umgekehrt wechseln.
* Es wird ein Modell erstellt, um die Leistung der personalisierten Strategie im Vergleich zum zufällig bereitgestellten Traffic und dem Versand des gesamten Traffics an das insgesamt erfolgreichste Erlebnis zu ermitteln. Dieses Modell berücksichtigt nur Treffer und Konversionen in der Standardumgebung.

  Für jede Modellierungsgruppe (AP) oder jedes Erlebnis (AT) wird ein zweiter Modellsatz erstellt. Für jedes dieser Modelle werden Treffer und Konversionen in allen Umgebungen berücksichtigt.

  Anfragen werden unabhängig von der Umgebung mit demselben Modell bereitgestellt. Die Pluralität des Traffics sollte jedoch aus der Standardumgebung stammen, um sicherzustellen, dass das identifizierte erfolgreichste Erlebnis mit dem Verhalten in der realen Welt übereinstimmt.

* Verwenden Sie mindestens zwei Erlebnisse.

## Terminologie {#section_A309B7E0B258467789A5CACDC1D923F3}

Die folgenden Begriffe sind bei der Diskussion von **[!UICONTROL automatischem Targeting]** hilfreich:

| Begriff | Definition |
|---|---|
| [Mehrarmiger Bandit](https://en.wikipedia.org/wiki/Multi-armed_bandit){target=_blank} | Die Methode „Multi-Armed Bandit“ stellt ein Gleichgewicht zwischen forschendem Lernen (Exploration) und der Verwertung der Lernergebnisse (Exploitation) her. |
| [Random Forest](/help/main/c-activities/t-automated-personalization/algo-random-forest.md) | Random Forest ist ein führender Ansatz beim maschinellen Lernen. In datenwissenschaftlicher Hinsicht handelt es sich um eine Ensemble-Klassifizierungs- oder Regressionsmethode, bei der viele Entscheidungsbäume auf der Grundlage von Besucher- und Besuchsattributen erstellt werden. In [!DNL Target] wird die zufällige Gesamtstruktur verwendet, um zu bestimmen, welches Erlebnis für jeden einzelnen Besucher die höchste Konversionswahrscheinlichkeit (oder den höchsten Umsatz pro Besuch) hat. |
| [Thompson-Stichprobenverfahren](https://en.wikipedia.org/wiki/Thompson_sampling){target=_blank} | Das Ziel des Thompson-Stichprobenverfahrens besteht darin, festzustellen, welches Erlebnis insgesamt am besten ist (nicht personalisiert), und gleichzeitig die „Kosten“ für das Auffinden dieses Erlebnisses zu minimieren. Beim Thompson-Stichprobenverfahren wird immer ein Gewinner ausgewählt, auch wenn es keinen statistischen Unterschied zwischen zwei Erlebnissen gibt. |

## Funktionsweise von [!UICONTROL automatischem Targeting] {#section_77240E2DEB7D4CD89F52BE0A85E20136}

Auf den folgenden Seiten werden die Daten und Algorithmen beschrieben, die dem **[!UICONTROL automatischen Targeting]** und **[!UICONTROL Automated Personalization]** zugrunde liegen:

| Thema | Details |
|--- |--- |
| [Random Forest-Algorithmus](/help/main/c-activities/t-automated-personalization/algo-random-forest.md) | Der wichtigste Personalisierungsalgorithmus von [!DNL Target], der sowohl in **[!UICONTROL automatischem Targeting]** als auch in **[!UICONTROL Automated Personalization]** verwendet wird, ist „Zufallsstruktur“. Ensemble-Methoden wie Random Forest verwenden mehrere Lernalgorithmen, um eine bessere prädiktive Leistung zu erzielen, als sie mit einem der einzelnen Lernalgorithmen erzielt werden könnte. Der Algorithmus der zufälligen Gesamtstruktur in den Aktivitäten **[!UICONTROL Automated Personalization]** und **[!UICONTROL Automatisches Targeting]** ist eine Klassifizierungs- oder Regressionsmethode, die durch die Erstellung einer Vielzahl von Entscheidungsbäumen zur Trainingszeit ausgeführt wird. |
| [Daten für [!DNL Target] Personalization-Algorithmen werden hochgeladen](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md) | Es gibt mehrere Möglichkeiten, Daten für die Modelle **[!UICONTROL Automatisches Targeting]** und **[!UICONTROL Automated Personalization]** einzugeben. |
| [Datenerfassung für [!DNL Target] Personalization-Algorithmen](/help/main/c-activities/t-automated-personalization/ap-data.md) | Die Personalisierungsalgorithmen von [!DNL Target] erfassen automatisch verschiedene Daten. |

## Bestimmen der Traffic-Zuordnung {#section_AB3656F71D2D4C67A55A24B38092958F}

Je nach Ziel Ihrer Aktivität können Sie eine andere Traffic-Zuordnung zwischen Kontrolle und personalisierten Erlebnissen wählen. Es empfiehlt sich, dieses Ziel festzulegen, bevor Sie Ihre Aktivität aktivieren.

In der Dropdownliste **[!UICONTROL Zuordnung anpassen]** können Sie aus den folgenden Optionen auswählen:

* **[!UICONTROL Personalization-Algorithmus auswerten (50/50)]**
* **[!UICONTROL Maximieren des Personalization-Traffics (90/10)]**
* **[!UICONTROL Zuordnung anpassen]**

![Dropdown-Liste für das Zuordnungsziel](/help/main/c-activities/assets/split-new-ui.png)

In der folgenden Tabelle werden die drei Optionen erläutert:

| Aktivitätsziel | Vorgeschlagene Traffic-Zuordnung | Kompromisse |
|--- |--- |--- |
| **[!UICONTROL Personalisierungsalgorithmus auswerten (50/50)]**: Wenn Sie den Algorithmus testen möchten, sollten Sie eine 50/50-Prozentaufteilung der Besucher zwischen dem Kontroll- und dem Zielalgorithmus verwenden. Durch diese Aufteilung erhalten Sie die genaueste Schätzung der Steigerung. Wird zur Verwendung mit „zufälligen Erlebnissen“ als Kontrolle vorgeschlagen. | Aufteilung: 50 % Kontrolle / 50 % personalisiertes Erlebnis | <ul><li>Maximiert die Genauigkeit der Steigerung zwischen Kontrolle und personalisiert</li><li>Relativ weniger Besucher haben ein personalisiertes Erlebnis</li></ul> |
| **[!UICONTROL Maximieren des Personalization-Traffics (90/10)]**: Wenn Sie eine „Always on“-Aktivität erstellen möchten, geben Sie 10 % der Besucher die Kontrolle darüber, ob genügend Daten vorhanden sind, damit die Algorithmen im Laufe der Zeit weiterlernen können. Der Nachteil hier ist, dass Sie im Gegenzug für die Personalisierung eines größeren Teils Ihres Traffics weniger Präzision in der genauen Steigerung haben. Unabhängig von Ihrem Ziel ist dies die empfohlene Traffic-Aufteilung, wenn ein bestimmtes Erlebnis als Kontrolle verwendet wird. | Empfohlene Aufteilung: 10–30 % Kontrolle / 70–90 % personalisiertes Erlebnis | <ul><li>Maximiert die Anzahl der Besucher, die über ein personalisiertes Erlebnis verfügen</li><li>Maximiert die Steigerung</li><li>Weniger Genauigkeit in Bezug darauf, wofür die Steigerung für die Aktivität dient</li></ul> |
| **[!UICONTROL Zuordnung anpassen]** | Teilen Sie den Prozentsatz nach Bedarf manuell auf. | <ul><li>Es kann sein, dass Sie nicht die gewünschten Ergebnisse erzielen. Wenn Sie unsicher sind, sollten Sie jeweils die Vorschläge der vorangegangenen Optionen befolgen.</li></ul> |

Um den **[!UICONTROL Kontrollprozentsatz]** anzupassen, klicken Sie auf **[!UICONTROL Erlebnisse]** im Bereich **[!UICONTROL Traffic-Zuordnung]** und passen Sie dann die Prozentsätze nach Bedarf an. Sie dürfen die Kontrollgruppe nicht auf weniger als 10 % reduzieren.

Sie können [ein bestimmtes Erlebnis zur Verwendung als Kontrolle auswählen](/help/main/c-activities/t-automated-personalization/experience-as-control.md), oder Sie können die Option **[!UICONTROL Zufälliges Erlebnis]** verwenden.

## [!UICONTROL Automatisches Targeting] und [!UICONTROL Automated Personalization] vergleichen {#compare-at-ap}

**[!UICONTROL Automatisches Targeting]** und **[!UICONTROL Automated Personalization]** verwenden denselben Algorithmus und dieselben Daten, unterscheiden sich aber in der Erstellung der Erlebnisse und dem benötigten Traffic durch die Modelle.

### Was die beiden Aktivitätstypen gemeinsam haben {#section_2A601F482F9A44E38D4B694668711319}

* **Optimierung für jeden Besuch.** Der Algorithmus sagt die Neigung eines Besuchers zur Konversion (oder den geschätzten Umsatz aus der Konversion) voraus, um das beste Erlebnis zu erzielen. Ein Besucher hat am Ende einer vorhandenen Sitzung Anspruch auf ein neues Erlebnis. Die Ausnahme bildet ein Besucher in der Kontrollgruppe, der das Erlebnis beim ersten Besuch beibehält. Innerhalb einer Sitzung ändert sich die Prognose nicht, um die visuelle Konsistenz zu wahren.
* **Anpassung an Änderungen im Besucherverhalten.** Der mehrarmige Bandit „gibt“ immer einen kleinen Teil des Traffics aus, um während des gesamten Lebens der Aktivität weiter zu lernen und eine Übernutzung der zuvor erlernten Trends zu verhindern. Die zugrunde liegenden Modelle werden alle 24 Stunden mit den neuesten Daten zum Besucherverhalten neu erstellt. Wenn der Algorithmus keine Gewinnererlebnisse für Einzelpersonen ermitteln kann, wechselt er automatisch zur Anzeige des insgesamt besten Erlebnisses, das mithilfe des [Thompson-Stichprobenverfahrens](https://en.wikipedia.org/wiki/Thompson_sampling) ermittelt wurde, während er weiterhin nach personalisierten Gewinnern sucht.
* **Eine einzelne Zielmetrik.** Der Algorithmus wird kontinuierlich für eine Metrik optimiert, die konversionsbasiert oder umsatzbasiert sein kann (genauer gesagt, **[!UICONTROL Umsatz pro Besuch]**).
* **Automatische Datenerfassung.** [!DNL Target] erfasst automatisch Informationen über Besucher, um die Personalisierungsmodelle zu erstellen. Weitere Informationen zu den verwendeten Parametern finden Sie unter [Datenerfassung in Automated Personalization](/help/main/c-activities/t-automated-personalization/ap-data.md).
* **Freigegebene Zielgruppen.** [!DNL Target] verwendet automatisch alle [!DNL Adobe Experience Cloud] freigegebenen Zielgruppen, um die Personalisierungsmodelle zu erstellen. Sie müssen keine spezifischen Aktionen ausführen, um dem Modell Zielgruppen hinzuzufügen. Weitere Informationen zum Verwenden von [!DNL Experience Cloud Audiences] mit [!DNL Target] finden Sie unter [Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md).
* **Benutzerdefinierte Daten.** Marketing-Experten können Offline-Daten, Tendenzwerte oder andere benutzerdefinierte Daten hochladen, um Personalisierungsmodelle zu erstellen. Weitere Informationen zum [Hochladen von Daten für automatisches Targeting und Automated Personalization](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md).

### Unterschiede zwischen den beiden Aktivitätstypen {#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB}

Erwägen Sie **[!UICONTROL Automatisches Targeting]** anstelle von **[!UICONTROL Automated Personalization]**, wenn Sie das gesamte Erlebnis definieren, den vollständigen Satz von **[!UICONTROL Funktionen von Visual Experience Composer]** (VEC) verwenden oder strukturelle Änderungen an Ihrer Seite vornehmen möchten.

| | **[!UICONTROL Automatisches Targeting]** | **[!UICONTROL Automatisierte Personalisierung]** |
|---|---|---|
| **Erlebnisdefinition** | Sie definieren das gesamte Erlebnis, das mehrere Änderungen enthalten kann. | Einzelne Angebote werden automatisch zu einem Erlebnis kombiniert. |
| **[!UICONTROL Funktionen von Visual Experience Composer]** | Das **[!UICONTROL automatische Targeting]** ist in den A/B-Aktivitäts-Workflow eingebettet und profitiert daher von dem ausgereifteren und vollwertigeren VEC. Sie können auch [QA-Links](/help/main/c-activities/c-activity-qa/activity-qa.md) verwenden. | Der Editor für benutzerspezifischen Code, mehrere Erlebniszielgruppen und andere Funktionen werden nicht unterstützt. |
| **Strukturelle Änderungen an der Seite** | Besser geeignet. Sie können beispielsweise Elemente auf Ihrer Startseite neu anordnen. | Weniger geeignet. |
| **Anzahl der Erlebnisse** | In der Regel weniger, da ein Erlebnis mehrere Änderungen enthalten kann. | Normalerweise mehr, da die Erlebnisse alle Kombinationen von Angeboten und Standorten sind. |
| **Traffic zum Erstellen der Modelle erforderlich** | Häufig weniger insgesamt. | Häufig mehr insgesamt. |

Der zum Erstellen der Modelle erforderliche Traffic *pro Erlebnis* ist für beide Aktivitätstypen gleich. **[!UICONTROL Automatisches Targeting]** erfordert häufig weniger Traffic insgesamt, da es normalerweise über weniger Erlebnisse verfügt.

Eine **[!UICONTROL Automated Personalization]**-Aktivität mit zwei Angeboten pro Standort und zwei Standorten weist beispielsweise insgesamt vier (2 × 2 = 4) Erlebnisse in der Aktivität auf (ohne Ausschlüsse). In **[!UICONTROL Automatisches Targeting]** können Sie Erlebnis 1 so einrichten, dass Angebot 1 an Standort 1 und Angebot 2 an Standort 2 einbezogen wird, und Erlebnis 2 so, dass Angebot 2 an Standort 1 und Angebot 1 an Standort 2 einbezogen werden. Das automatische Targeting von **[!UICONTROL 1&rbrace; ermöglicht mehrere Änderungen in einem Erlebnis, sodass Sie die Gesamtzahl der Erlebnisse in Ihrer Aktivität reduzieren können.]**

### Traffic-Anforderungen für [!UICONTROL Automatisches Targeting] {#traffic-requirements}

Die folgenden Faustregeln helfen, die Traffic-Anforderungen zu verstehen:

* **Wenn [!UICONTROL Konversion] Ihre Erfolgsmetrik ist:** 1.000 Besuche und mindestens 50 Konversionen pro Tag und Erlebnis. Darüber hinaus muss die Aktivität mindestens 7.000 Besuche und 350 Konversionen aufweisen.
* **Wenn [!UICONTROL Umsatz pro Besuch] Ihre Erfolgsmetrik ist:** 1.000 Besuche und mindestens 50 Konversionen pro Tag und Erlebnis. Darüber hinaus muss die Aktivität mindestens 1.000 Konversionen pro Erlebnis aufweisen. **[!UICONTROL Umsatz pro Besuch]** erfordert in der Regel mehr Daten zum Erstellen von Modellen, da die Varianz beim Umsatz pro Besuch normalerweise höher als bei der Konversionsrate ist.

Das automatische Targeting für **[!UICONTROL 1 bietet außerdem ein umfassendes Framework für Online-Tests.]** Der mehrarmige Bandit ist Teil eines größeren Online-Test-Frameworks, das es [!DNL Adobe] Datenwissenschaftlern und Forschern ermöglicht, die Vorteile ihrer kontinuierlichen Verbesserungen unter realen Bedingungen zu verstehen. In Zukunft wird es dieser Testlauf [!DNL Adobe] ermöglichen, seine Plattform für maschinelles Lernen für datenversierte Clients zu öffnen, sodass sie ihre eigenen Modelle einbringen können, um die [!DNL Target] Modelle zu ergänzen.

Weitere Informationen zu Berichten finden Sie unter [Berichterstellung und automatisches Targeting](/help/main/c-activities/auto-target/reporting-and-auto-target.md).

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-auto-target-auto-target-to-optimize.md}}
