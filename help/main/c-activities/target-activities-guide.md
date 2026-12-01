---
keywords: Anleitung für Aktivitäten;Aktivitäten;Aktivität;Aktivitätstypen;Aktivitätsaktionen
description: Laden Sie eine interaktive PDF-Datei herunter, in der die verschiedenen Aktivitätstypen in [!DNL Adobe Target] beschrieben werden.
title: Welche Aktivitätstypen sind in [!DNL Target] verfügbar?
feature: Activities
role: User
level: Beginner
exl-id: fa62592d-230a-4388-94bb-d9bc3bdfe973
TQID: 'https://experienceleague.adobe.com/-q-l6teGnZIZWbS7MR9-yCoBKnEbc156-YybqoYZ0a0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1573'
ht-degree: 61%
---
# Aktivitätstypen in [!DNL Target] {#activity-types-guide}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** vergleichen Sie die [!DNL Target] Aktivitätstypen: Was jeder von ihnen tut, warum und wann er verwendet wird, welcher Marketing-Experte die richtige Wahl ist, der statistische Ansatz und seine Vorteile und Überlegungen.

>[!ENDSHADEBOX]

Laden Sie eine interaktive PDF-Datei herunter, in der die verschiedenen Aktivitätstypen in [!DNL Adobe Target] beschrieben werden.

>[!NOTE]
>
>Um zu erfahren, wie Sie optimale Ergebnisse erreichen und diese freigeben können, laden Sie die interaktive [Anleitung für Adobe Target-Aktivitäten](/help/main/assets/activities_guide_82817.pdf) (PDF) herunter.
>
>Dieser Artikel enthält keine Informationen zu [**[!UICONTROL Recommendations &#x200B;]**-Aktivitäten](/help/main/c-recommendations/recommendations.md). Sie können jedoch Empfehlungen in die Aktivitäten&#x200B;**[!UICONTROL &#x200B; A/B-Test &#x200B;]**,**[!UICONTROL &#x200B; Automatische Zuordnung &#x200B;]**,**[!UICONTROL &#x200B; Automatisches Targeting &#x200B;]**&#x200B;und&#x200B;**[!UICONTROL &#x200B; Erlebnis-Targeting &#x200B;]**(XT) einbeziehen. Weitere Informationen finden Sie unter [Empfehlungen als Angebot](/help/main/c-recommendations/recommendations-as-an-offer.md). Diese Funktion erfordert, dass Sie über eine [Target Premium-Lizenz](/help/main/c-intro/intro.md#premium) verfügen.

## Welche Funktion hat sie? {#section_4ECAACC68723402EB3649033190E1BBC}

| Aktivitätstyp | Details |
|--- |--- |
| Manueller **[!UICONTROL A/B-Test]**<P>![Symbol](/help/main/c-activities/assets/icon_ab.png) | Vergleicht zwei oder mehr Erlebnisse, um zu prüfen, welches Erlebnis über einen zuvor definierten Testzeitraum Konversionen am meisten verbessert.<P>Weitere Informationen finden Sie unter [A/B-Test](/help/main/c-activities/t-test-ab/test-ab.md). |
| **[!UICONTROL Automatische Zuordnung]**<P>![Symbol „Automatische Zuordnung“](/help/main/c-activities/assets/icon_auto_allocate.png) | Identifiziert einen Gewinner unter zwei oder mehr Erlebnissen und leitet den Traffic dann an das gewinnende Erlebnis weiter. Die Konversionen steigern sich, während der Test ausgeführt wird und hinzulernt.<P>Weitere Informationen finden Sie unter [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md). |
| **[!UICONTROL Automatisches Targeting]**<P>![Symbol „Automatisches Targeting“](/help/main/c-activities/assets/icon_auto_target.png) | Verwendet das erweiterte maschinelle Lernen zum Personalisieren von Inhalt und Fördern von Konversionen, indem mehrere von Marketing-Fachleuten definierte Erlebnisse mit hoher Leistung identifiziert werden und das passendste Erlebnis für Benutzende bereitgestellt wird. Dies basiert auf den individuellen Kundenprofilen und dem Verhalten ähnlicher vorheriger Besuchenden.<P>Weitere Informationen finden Sie unter [Automatisches Targeting für personalisierte Erfahrungen](/help/main/c-activities/auto-target/auto-target-to-optimize.md). |
| **[!UICONTROL Automated Personalization]** (AP)<P>![Symbol „Automatische Personalisierung“](/help/main/c-activities/assets/icon_ap.png) | Verwendet das erweiterte maschinelle Lernen zum Personalisieren von Inhalt und Fördern von Konversionen, indem spezielle Angebote oder Nachrichten kombiniert und anschließend basierend auf den individuellen Kundenprofilen verschiedene Angebotsvarianzen zugeordnet werden.<P>Weitere Informationen finden Sie unter [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md). |
| **[!UICONTROL Multivariate Tests]** (MVT)<P>![Symbol „Multivariate Tests“](/help/main/c-activities/assets/icon_mvt.png) | Vergleicht Kombinationen aus Angeboten für Elemente auf einer Seite, um zu bestimmen, welche Kombination für eine spezielle Zielgruppe die besten Ergebnisse erzielt. Identifiziert zudem das Element der Seite, durch das für Konversionen über einen zuvor definierten Zeitraum die besten Verbesserungen erzielt werden.<P>Weitere Informationen finden Sie unter [Multivarianz-Test](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md). |
| **[!UICONTROL Experience Targeting]** (XT)<P>![Symbol „Experience Targeting“](/help/main/c-activities/assets/icon_xt.png) | Stellt Inhalte für eine spezielle Zielgruppe basierend auf einem Satz aus von Marketing-Fachleuten definierten Regeln und Kriterien bereit.<P>Weitere Informationen finden Sie unter [Erlebnis-Targeting](/help/main/c-activities/t-experience-target/experience-target.md). |

## Warum verwenden Sie diesen Aktivitätstyp? {#section_46A70DD7CE3448749E635DDF5EAFC131}

| Aktivitätstyp | Grund |
|--- |--- |
| Manueller **[!UICONTROL A/B-Test]** | Ein stark gesteuertes Experiment mit Traffic-Messungen, die nach Prozentsätzen statt nach einer Regel aufgeteilt sind. Es ermöglicht Ihnen das Analysieren der Testdaten, das Sammeln von Erkenntnissen zu Ihrer Zielgruppe und das Bestimmen des Erlebnisses mit der besten Leistung. |
| **[!UICONTROL Automatische Zuordnung]** | Eine Methode zum Identifizieren eines Gewinnererlebnisses und zum Anpassen der Traffic-Zuordnung, sodass das gewinnende Erlebnis schnellstmöglich für Besuchende bereitgestellt werden kann. Dadurch wird eine schnellere und höhere Konversionswahrscheinlichkeit erzielt. |
| **[!UICONTROL Automatisches Targeting]** | Eine Methode zum Identifizieren der Gewinner unter mehreren Erlebnissen und zum anschließenden Bereitstellen des am besten geeigneten Erlebnisses für spezifische Besucher. Das Targeting wird im Laufe der Zeit im Zuge der sich verändernden Besucherinteressen angepasst, weil der Algorithmus die Neigung eines Besuchers zur Konversion für ein bestimmtes Erlebnis in einer bestimmten Zeit vorhersagt. |
| **[!UICONTROL Automated Personalization]** (AP) | Eine Methode zum Personalisieren eines Angebotssatzes (erstellt oder vordefiniert, in Elementen auf einer einzelnen oder auf mehreren Seiten) und Bereitstellen von Angebotskombinationen, mit denen Besuchende am besten angelockt werden. |
| **[!UICONTROL Multivariate Testing]** (MVT) | Eine Möglichkeit, mehrere Angebote in mehreren Elementen anzuzeigen und dann die resultierenden einzigartigen Erlebnisse gleichzeitig mit einem bestimmten Ziel zu testen. So kann ermittelt werden, welche Variante des Elements am erfolgreichsten ist. Eine MVT-Aktivität kann auch zeigen, welche Elemente die größten positiven oder negativen Auswirkungen auf die Interaktion einer Besucherin bzw. eines Besuchers haben. |
| **[!UICONTROL Experience Targeting]** (XT) | Eine Methode für das Targeting spezieller Inhalte für eine spezielle Zielgruppe basierend auf einem Satz mit definierten Zuordnungsregeln. |

## Welche Art von Marketing-Experten sollte die einzelnen Aktivitätstypen verwenden? {#section_A843D663D3E543FFB1A594266B560395}

| Aktivitätstyp | Vermarkter |
|--- |--- |
| Manueller **[!UICONTROL A/B-Test]** | Kennt sich mit Statistiken aus.<P>Hat die Zeit, das Ende des Testzeitraums abzuwarten, um die Ergebnisse zu analysieren. |
| **[!UICONTROL Automatische Zuordnung]** | Hat ein kurzes Zeitfenster.<P>Muss das beste Erlebnis ermitteln und schnell bereitstellen.<P>Möchte in der Lage sein, während der Testausführung einen Blick auf die Ergebnisse zu werfen. |
| **[!UICONTROL Automatisches Targeting]** | Hat verschiedene qualifizierte Erlebnisse.<P>Möchte speziellen Besuchenden zur optimalen Zeit Erlebnisse basierend auf ihren dynamischen und sich ändernden Profilen zuordnen. |
| **[!UICONTROL Automated Personalization]** (AP) | Hat ein oder mehrere Angebote.<P>möchte Angebotskombinationen erstellen, die für bestimmte Besucher über verschiedene einzigartige Profile und Verhaltensweisen hinweg optimale personalisierte Erlebnisse bieten. |
| **[!UICONTROL Multivariate Testing]** (MVT) | Kennt sich mit Statistiken aus.<P>Hat ein oder mehrere Angebote.<P>Möchte Konversions-Trends bezüglich der Interaktionen mit Seitenelementen analysieren. |
| **[!UICONTROL Experience Targeting]** (XT) | Muss für eine spezifische Zielgruppe ein bestimmtes Erlebnis oder einen bestimmten Inhalt bereitstellen. |

## Statistische Details {#section_22CF2D07DB054505AB5EC702B99A5BB0}

| Aktivitätstyp | Details |
|--- |--- |
| Manueller **[!UICONTROL A/B-Test]** | Der Test vergleicht alle Challenger-Erlebnisse mit einem Kontrollerlebnis und weist dann allen Erlebnissen einen Rang zu. Dabei wird sowohl ein erfolgreichstes als auch ein Verlierererlebnis im Vergleich zum Kontrollerlebnis bestimmt. |
| **[!UICONTROL Automatische Zuordnung]** | Der Test erzeugt direkt eine statistische Garantie für einen echten Gewinner und leitet dann mithilfe des erfolgreichsten Erlebnisses mehr Traffic zu den Zielgruppen mit höherer Konversionswahrscheinlichkeit. |
| **[!UICONTROL Automatisches Targeting]** | Der Optimierungsmechanismus identifiziert die relevante Zielgruppe für jedes Erlebnis, indem er Steigerungen und Rückgänge im Zeitverlauf anzeigt, und bevor er bestimmt, welches Erlebnis für welche Besuchenden bereitgestellt werden soll. Der Optimierungsmechanismus wird durch Konversionen, Segmente, Parameter und Profilskripte informiert. An dieser Stelle wird der zu verwendende Algorithmus ausgewählt, um eine höhere Steigerungs- und Konversionsrate zu generieren. |
| **[!UICONTROL Automated Personalization]** (AP) | Der Optimierungsmechanismus passt fortlaufend an, welche Erlebnisse für welche Besucher bereitgestellt werden. Dies basiert auf dem Verhalten neuer Besuchenden und dem bisherigen Verhalten ähnlicher Besuchenden, wobei die Leistung eines Angebots anhand gleichzeitiger Kontrollgruppen gemessen wird. |
| **[!UICONTROL Multivariate Testing]** (MVT) | Der Test hilft bei der Bestimmung des relativen Einflusses, den spezielle Elemente auf die Konversion haben. |
| **[!UICONTROL Experience Targeting]** (XT) | Die Methode definiert Regeln für das Targeting eines speziellen Erlebnisses oder eines speziellen Inhalts für eine spezifische Zielgruppe. Kundinnen und Kunden können auf Erlebnisebene Aktualisierungen vornehmen. |

## Vorteile und Überlegungen {#section_56C46ABEF7B945DDA0C1E6D714377123}

| Aktivitätstyp | Vorteile | Zu beachten |
|--- |--- |--- |
| Manueller **[!UICONTROL A/B-Test]** | A/B-Tests helfen Ihnen dabei, ein umfassendes Verständnis davon zu erhalten, wie jedes Erlebnis funktioniert und welches darüber hinaus die besten Ergebnisse erzielt. | Wenn Sie in einem **[!UICONTROL A/B-Test]** die Testergebnisse betrachten, bevor die Stichprobengröße erreicht ist, riskieren Sie, sich auf ungenaue Ergebnisse zu verlassen (Sie können nicht früher hineinlinsen!).<P>Im Gegensatz zur automatischen **[!UICONTROL Zuordnung]** bleibt die Traffic-Verteilung in A/B-Tests unverändert, selbst wenn erkannt wird, dass einige Erlebnisse andere übertreffen.<P>Informationen zu Best Practices für **[!UICONTROL A/B-Test]**-Aktivitäten finden Sie unter [Wie lange sollten A/B-Tests ausgeführt werden](/help/main/c-activities/t-test-ab/sample-size-determination.md) und [Zehn häufige Fehler bei A/B-Tests und wie können diese vermieden werden](/help/main/c-activities/t-test-ab/common-ab-testing-pitfalls.md). |
| **[!UICONTROL Automatische Zuordnung]** | Die **[!UICONTROL automatische Zuordnung]** reduziert die Kosten für einen typischen A/B-Test, da sie eine höhere Gesamtkonversionsrate aufweist als ein manueller A/B-Test. Die Konversionsrate ist höher, da durch **[!UICONTROL Automatische Zuordnung]** mehr Traffic an das Erlebnis mit der besten Leistung geleitet wird. Das bedeutet, dass Sie den Vorteil des erfolgreichsten Erlebnisses vor dem Ende des Testzeitraums erkennen können (Sie können vorab hineinlinsen!). | **[!UICONTROL Automatische Zuordnung]** ermittelt den Gewinner, unterscheidet jedoch nicht zwischen den Verlierern. Wenn Sie wissen müssen, welche Leistung mit den einzelnen Erlebnissen erzielt wurde, ist der A/B-Test vorzuziehen.<P>Die Funktion **[!UICONTROL Automatische Zuordnung]** funktioniert nur mit einer erweiterten Metrikeinstellung, nämlich „Anzahl inkrementieren und Benutzer in Aktivität halten“. Wenn wiederholte Konversionen nicht gezählt werden sollen, sollten Sie den A/B-Test verwenden. |
| **[!UICONTROL Automatisches Targeting]** | Mit **[!UICONTROL automatischem Targeting]** wird maschinelles Lernen auf alle Arten von Erlebnissen angewendet, einschließlich mehrseitiger Erlebnisse. Eine Aktivität vom Typ **[!UICONTROL Automatisches Targeting]** ermöglicht es Ihnen auch, den Wert von **[!UICONTROL Automated Personalization]** zu erreichen, während Sie den vertrauten A/B-Test-Workflow verwenden. | Wenn Sie mit **[!UICONTROL automatischem Targeting]** den Inhalt Ihrer Angebote häufig oder häufig ändern möchten, benötigt der Algorithmus nach jeder Änderung ausreichend Zeit, um die gewonnenen Erkenntnisse zu nutzen und diesen Inhalt den richtigen Besuchern bereitzustellen. |
| **[!UICONTROL Automated Personalization]** (AP) | Mit **[!UICONTROL Automated Personalization]** können Sie alle Ihre Angebote an einem Ort erfassen, und der Algorithmus bestimmt die beste Angebotskombination. Die Angabe oder Erstellung individueller Erlebnisse ist nicht erforderlich. **[!UICONTROL Automated Personalization]** verwendet dieselben Machine-Learning-Algorithmen wie **[!UICONTROL Automatisches Targeting]**. | Wenn Sie mehrere Angebote kombinieren, kommt es zu einer kombinatorischen Explosion, für die wiederum viel Traffic erforderlich ist. Der **[!UICONTROL Automated Personalization]**-Algorithmus berücksichtigt viele Faktoren und erfordert daher den meisten Traffic.<P>**[!UICONTROL Automated Personalization]** kann keine Berichte in [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) verwenden. |
| **[!UICONTROL Multivariate Testing]** (MVT) | Mit **[!UICONTROL Multivariate Testing]** können Sie mehrere Elemente gleichzeitig testen. | Ein **[!UICONTROL Multivarianz-Test]** ist zeitaufwendig, und aufgrund mehrerer involvierter Variablen liefert er nicht unbedingt mit Sicherheit ein erfolgreichstes Erlebnis.<P>Den zum Abschließen des Tests benötigten Traffic zu erreichen, ist oftmals eine große Herausforderung. Alle **[!UICONTROL Multivarianz-Test]**-Experimente sind voll faktoriell, sodass zu viele sich ändernde Elemente gleichzeitig schnell zu vielen möglichen Kombinationen addieren können, die getestet werden müssen.<P>Selbst bei einer Website mit ziemlich hohem Traffic-Aufkommen kann es schwierig werden, einen Test mit mehr als 25 Kombinationen innerhalb einer vernünftigen Zeit abzuschließen. |
| **[!UICONTROL Experience Targeting]** (XT) | Mit **[!UICONTROL Erlebnis-Targeting]** können Sie schnell auf Einblicke reagieren, die aus Aktivitätsergebnissen abgeleitet werden.<P>Wenn Sie beispielsweise einen A/B-Test durchgeführt haben, bei dem der Challenger die Kontrolle nicht übertroffen hat, die Ergebnisse jedoch zeigen, dass ein bestimmtes Segment von Besuchern mit dem Challenger viermal mehr konvertiert hat als mit dem Steuerelement, können Sie **[!UICONTROL Erlebnis-Targeting]** verwenden, um das Challenger-Erlebnis auf dieses bestimmte Segment zu lenken. | Beim **[!UICONTROL Erlebnis-Targeting]** können Sie die prozentuale Aufspaltung eines Erlebnisses auf mehrere Zielgruppen nicht steuern. |

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-target-activities-guide.md}}
