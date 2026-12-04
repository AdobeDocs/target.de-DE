---
keywords: Übersicht und Referenz;Aktivitäten;Einführung
description: Lernen Sie die Grundlagen von Adobe Target kennen. In diesem Artikel werden Target, dessen Typen von Aktivitäten und andere Funktionen vorgestellt.
title: Wichtige Target-Konzepte
feature: Overview
role: User
level: Beginner
exl-id: c9555d79-d505-41ff-ba4b-ab94793f9efa
TQID: 'https://experienceleague.adobe.com/l4bZ9esCTiZNakTrNp89n5mAeFci5dp0HCLZYV-GleA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b077c1f1-7e5f-4dbf-a193-70e9fe784bb2
    internal-label: Analytics data
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: c2923fce-066f-4e68-bc28-ac56b57ccb5c
    internal-label: Custom segments
  - id: ca2e0bf6-f9f8-4b6b-a630-a3c4b1455817
    internal-label: Reusable audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1365'
ht-degree: 20%
---

# Wichtige Target-Konzepte {#target-key-concepts}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Lernen Sie die wichtigsten Konzepte von [!DNL Adobe Target] kennen: Aktivitäten, Standorte, Erlebnisse, Angebote und Audiences.

>[!ENDSHADEBOX]

Diese Konzepte sind die Bausteine jedes Tests und jeder Personalisierung in [!DNL Adobe Target]. Wenn Sie verstehen, was die einzelnen Aktivitäten beschreiben, können Sie Aktivitäten besser planen und sehen, wie sie zusammenarbeiten.

## Aktivitäten und Tests {#activities-and-tests}

Eine Aktivität legt die Erlebnisse fest, auf die ein Site-Besucher stoßen kann.

Beispielsweise können mit einer Aktivität zwei Landingpages getestet werden: eine, die Sommerschuhe für Frauen hervorhebt, und eine, die allgemeinere Sommerkleidung hervorhebt. Die Aktivität bestimmt die Bedingungen, die steuern, wann jede Seite angezeigt wird, und die Metriken, die bestimmen, welche Seite erfolgreicher ist. Die Aktivität beginnt und endet, wenn bestimmte Bedingungen erfüllt sind, z. B. ein bestimmtes Datum oder die Genehmigung der Aktivität und ihre spätere Deaktivierung.

Gehen Sie bei der Planung einer Aktivität sorgfältig vor. Bestimmen Sie, wann die Aktivität beginnt und wie lange sie dauert, listen Sie dann die Angebote auf und weisen Sie jeder Aktivität eine Zielgruppe zu.

### Aktivitätstypen {#activity-types}

[!DNL Target] umfasst mehrere Aktivitätstypen. In der folgenden Tabelle finden Sie einen Überblick über jeden Typ mit Links zu weiteren Informationen. Um Ihnen bei der Auswahl des besten Aktivitätstyps zu helfen, hat das [!DNL Target]-Team auch das [Handbuch für Adobe Target-Aktivitäten](/help/main/c-activities/target-activities-guide.md) erstellt.

| Aktivitätstyp | Beschreibung |
|---|---|
| [A/B-Test](/help/main/c-activities/t-test-ab/test-ab.md) | Vergleicht zwei oder mehr Versionen des Website-Inhalts, um festzustellen, welche Version die Konversionen während eines vorab festgelegten Testzeitraums am besten verbessert. |
| [Automatische Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Ermittelt einen Gewinner aus zwei oder mehr Erlebnissen und weist dem Gewinner automatisch mehr Traffic zu, um die Konversionen zu steigern, während der Test ausgeführt und gelernt wird. |
| [Automatisches Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | Nutzt fortschrittliche Machine Learning-Algorithmen zur Identifizierung eines maßgeschneiderten Erlebnisses aus mehreren leistungsstarken, von Marketingexperten definierten Erlebnissen. Automatisches Targeting (AT)-Aktivitäten bieten jedem Besucher basierend auf dem individuellen Kundenprofil und dem Verhalten vorheriger Besucher mit ähnlichen Profilen das passendste Erlebnis, um Inhalte zu personalisieren und Konversionen zu fördern. |
| [Verwenden von Analytics-Daten](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | Konfiguriert eine Aktivität zur Verwendung von [!DNL Adobe Analytics] als Berichtsquelle. Dieser Aktivitätstyp erfordert, dass das Konto [!DNL Adobe Experience Cloud] sowohl mit [!DNL Analytics] als auch mit [!DNL Target] verknüpft ist. |
| [Multivarianz-Test](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Multivariate Testing (MVT) vergleicht Angebotskombinationen in Seitenelementen, um zu bestimmen, welche Kombination für eine bestimmte Zielgruppe am besten funktioniert, und ermittelt, welches Element den größten Einfluss auf den Erfolg der Aktivität hat. |
| [Erlebnis-Targeting](/help/main/c-activities/t-experience-target/experience-target.md) | Beim Experience Targeting (XT) werden Inhalte für eine bestimmte Zielgruppe basierend auf einem Satz aus Regeln und Kriterien, die von den Werbungtreibenden definiert werden, bereitgestellt. |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | Automated Personalization (AP) kombiniert Angebote oder Nachrichten und ordnet den einzelnen Besuchern basierend auf dem jeweiligen Kundenprofil durch fortschrittliche Machine Learning-Algorithmen verschiedene Varianten zu, um die Inhalte zu personalisieren und Konversionen zu fördern. |
| [Recommendations](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png) | Bestimmt, wie einem Website-Besucher ein Produkt vorgeschlagen wird, abhängig von den Aktivitäten dieses Besuchers auf der Website.<br>Um beispielsweise Personen, die einen Rucksack erwerben, zu ermutigen, Wanderschuhe und Trekkingstöcke zu kaufen, kann eine Empfehlung Artikel anzeigen, die häufig zusammen gekauft werden, wobei der Algorithmus „Personen, die dies gekauft haben, haben auch diesen gekauft“ verwendet wird. Um Besucher zu ermutigen, mehr Zeit auf einer Medienwebsite zu verbringen, kann eine Empfehlung Videos ähnlich dem angesehenen vorschlagen, wobei der Algorithmus „Personen, die dies angesehen haben“ verwendet wird. |

>[!NOTE]
>
>Recommendations können jetzt in A/B-Tests (einschließlich Automatisierter Zuordnung und Automatischen Targetings) und Erlebnis-Targeting -Aktivitäten einbezogen werden. Siehe [Empfehlungen als Angebot](/help/main/c-recommendations/recommendations-as-an-offer.md). Diese Funktion erfordert eine [Target Premium-Lizenz](/help/main/c-intro/intro.md#premium).

## Positionen {#locations}

Primär ist ein Speicherort eine Seite auf einer Website. Ein Ort kann auch ein Ort in einer Mobile App, eine E-Mail oder ein anderer Ort sein, an dem eine Optimierung ausgeführt wird.

Orte sind grundlegend für Aktivitäten und Erlebnisse. Jeder Standort kann einen, beide oder keinen der folgenden Vorgänge ausführen:

* Anzeige und Austausch des Inhalts für Besucher
* Protokollierung des Besucherverhaltens

In [!DNL Target Standard] kann ein Speicherort ein beliebiges Element auf einer Seite sein, sofern jede zu verfolgende Seite eine einzige Codezeile im Abschnitt `<head>` enthält, die [!DNL Target] aktiviert. Diese Codezeile ruft die JavaScript-Bibliotheken auf, die zum Erfassen von Informationen und Bereitstellen zielgerichteter Erlebnisse für Besuchende erforderlich sind.

Die Kombination von Standorten mit Audiences bietet eine nahezu unendliche Anzahl von Optionen zur Zielgruppenbestimmung von Informationen. Beispielsweise kann ein Besucher, der noch nie auf der Website war, einen Rabattcoupon für neue Kunden sehen, während die Seite Angebote anzeigen kann, die für die Rückkehr von Kunden zu Besuchern optimiert sind, die bereits auf der Website waren.

Standorte können auch den Fortschritt eines Besuchers über eine Website verfolgen und feststellen, ob der Besucher eine bestimmte Erfolgsmetrik abgeschlossen hat, z. B. ob er einen Artikel zum Warenkorb hinzufügt oder einen Kauf abschließt.

## Erlebnisse und Seitendesigns {#experiences}

Ein Erlebnis, manchmal auch als Rezept bezeichnet, definiert den Inhalt, der auf einer Seite angezeigt wird, sowie andere Seitenelemente wie Links.

Ein Erlebnis bestimmt, welches Angebot an einem bestimmten Standort angezeigt wird, wenn die Targeting-Bedingungen zutreffen. Beispielsweise kann ein Erlebnis ein Angebot für den zweitägigen Versand oben auf der Seite an einen wiederkehrenden Besucher und einen Rabatt von 10 % am selben Ort für einen erstmaligen Besucher anzeigen.

Ein Erlebnis besteht aus den Angeboten, Bild-Assets oder anderen HTML-Elementen (z. B. Links), die auf der Seite angezeigt werden, um den Besucher zum gewünschten Ergebnis zu führen. [!DNL Target] kombiniert Standorte, Angebote und Erlebnisse, um zu bestimmen, welche Inhalte während eines bestimmten Tests auf einer Site angezeigt werden.

Ein Erlebnis kann auch ein anderer Seitenentwurf sein. Beispielsweise kann ein Erlebnis über eine Reihe von Links am oberen Seitenrand verfügen, während ein anderes Erlebnis über andere Links verfügt oder dieselben Links in einer anderen Reihenfolge. Mit einem Test kann auch festgestellt werden, ob ein Bild mehr Steigerung als ein anderes bietet oder ob die Wahrscheinlichkeit höher ist, dass auf eine Anzeige oben auf einer Seite oder an einer anderen Stelle geklickt wird.

[!DNL Target] optimiert die Erlebnisse für jeden Besucher über digitale Touchpoints hinweg und testet verschiedene Erlebnisse, um festzustellen, welches am erfolgreichsten ist. Durch eine sorgfältige Zielgruppenbestimmung der Erlebnisse wird sichergestellt, dass die Besucher der Website die relevantesten Angebote an den richtigen Stellen auf der Seite sehen, was die Chancen eines erfolgreichen Besuchs verbessert.

## Angebote {#offers}

Ein Angebot ist der Inhalt, der auf Web-Seiten während Kampagnen oder Aktivitäten angezeigt wird. Beim Testen von Web-Seiten wird der Erfolg jedes Erlebnisses an den jeweiligen Standorten mit unterschiedlichen Angeboten gemessen.

Ein Angebot kann verschiedene Inhaltsarten enthalten, wie zum Beispiel:

* Bild
* Text
* HTML
* Link
* Schaltfläche

Beispielsweise kann eine Web-Seite eines von zwei Angeboten anzeigen, je nachdem, ob der Besucher zuvor auf der Website war oder nicht.

## Zielgruppen {#audiences}

Audiences definieren die Zielgruppe für eine Aktivität und werden überall dort verwendet, wo die Zielgruppenbestimmung verfügbar ist. Sie optimieren zielgerichtete Inhalte für Aktivitätsteilnehmer, die bestimmte Kriterien erfüllen.

[!DNL Target]-Zielgruppen sind ein festgelegter Satz von Besucherkriterien. Angebote können auf bestimmte Zielgruppen (oder Segmente) ausgerichtet werden, und nur Besucher, die zu dieser Zielgruppe gehören, sehen das Erlebnis, das auf sie ausgerichtet ist. Eine Aktivität kann beispielsweise eine Audience adressieren, die aus Besuchern besteht, die einen bestimmten Browser oder ein bestimmtes Betriebssystem verwenden, aus Besuchern aus einer geografischen Region oder aus Personen, die über eine bestimmte Suchmaschine auf die Seite zugreifen.

Zielgruppen können zur Wiederverwendung in verschiedenen Aktivitäten gespeichert oder für eine spezifische Aktivität erstellt werden.

| Zielgruppentyp | Beschreibung |
|---|---|
| Wiederverwendbare Zielgruppen | Kann für jede Aktivität ausgewählt werden. Wird eine dieser Zielgruppen verändert, so wird sie für alle Aktivitäten verändert, die diese Zielgruppe verwenden. |
| Benutzerdefinierte Segmente | Wird auch als kampagnenspezifische Segmente bezeichnet. Spezifisch für eine Kampagne in Target Classic Wird als Teil der Kampagne erstellt und kann nicht in anderen Kampagnen wiederverwendet werden. |
| Freigegebene Zielgruppen | Kann für alle [!DNL Adobe Experience Cloud] Lösungen freigegeben werden. Beispiele finden Sie unter [Zielgruppen](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=de). |

Informationen dazu, wie das Besucherprofil Informationen über Besucher einer Website verfolgt, finden Sie unter [Besucherprofile](/help/main/c-target/c-visitor-profile/visitor-profile.md).

## Schulungsvideos {#training-videos}

Die folgenden Videos enthalten weitere Informationen zu den auf dieser Seite besprochenen Konzepten.

+++ Aktivitätstypen (9:03)

In diesem Video werden die in [!DNL Target Standard/Premium] verfügbaren Aktivitätstypen erläutert.

* Beschreiben der Aktivitätstypen in [!DNL Adobe Target]
* Auswählen des für Ihre Ziele geeigneten Aktivitätstyps
* Beschreibung des für alle Aktivitätstypen gültigen Arbeitsablaufs mit drei Schritten

>[!VIDEO](https://video.tv.adobe.com/v/29397?captions=ger)

+++

+++ Verwenden von Zielgruppen in Adobe Target (6:21)

In diesem Video wird erläutert, wie sich Zielgruppen in [!DNL Target Standard/Premium] einsetzen lassen.

* Erläuterung des Begriffs „Zielgruppe“
* Erläuterung der beiden Arten, auf die Zielgruppen zur Optimierung eingesetzt werden
* Auffinden von Zielgruppen in der Zielgruppenliste
* Zuordnung einer Aktivität zu einer Zielgruppe
* Verwenden von Zielgruppen für die passive Berichterstattung zu einer Aktivität

>[!VIDEO](https://video.tv.adobe.com/v/29395?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
