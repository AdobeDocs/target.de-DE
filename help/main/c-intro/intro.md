---
keywords: Target Standard; Recommendations; Target Premium; Automated Personalization; automatisches Targeting; Berechtigungen; Was ist Adobe Target?
description: Lernen Sie die Grundlagen von Adobe [!DNL Target] Standard und Adobe [!DNL Target] Premium kennen. [!DNL Target] Premium umfasst erweiterte Funktionen, die nicht im Standardprodukt verfügbar sind.
landing-page-description: Personalisieren Sie die Erlebnisse Ihrer Kunden, um den Umsatz Ihrer Websites und Mobile Sites sowie Mobile Apps, Social Media und anderer digitaler Kanäle zu maximieren.
short-description: Personalisieren Sie die Erlebnisse Ihrer Kunden, um den Umsatz Ihrer Websites und Mobile Sites sowie Mobile Apps, Social Media und anderer digitaler Kanäle zu maximieren.
title: Was ist Target?
feature: Overview
role: User, Leader
level: Beginner
exl-id: 0e729c71-618b-4ab8-93a3-d37e73ec2740
TQID: 'https://experienceleague.adobe.com/Mr8fwY1FNfJShSezC50YX1QeBagmuovUySsQUO8jPqo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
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
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1635'
ht-degree: 47%
---
# Einführung in [!DNL Target] {#intro-target}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, was [!DNL Adobe Target] ist, wie sich [!DNL Target Standard] und [!DNL Target Premium] unterscheiden und wo Sie das Welcome Kit und die Schulungsressourcen finden.

>[!ENDSHADEBOX]


>[!CONTEXTUALHELP]
>id="target_sample_size_ab_daily_traffic"
>title="Täglicher Traffic"
>abstract="Wie viele Benutzende pro Tag an Ihrem Experiment teilnehmen. Wenn Sie Ihren täglichen Traffic nicht kennen, wählen Sie oben „Traffic-Volumen“ aus und der Rechner wird es anhand Ihrer anderen Eingaben ermitteln."

>[!CONTEXTUALHELP]
>id="target_sample_size_setup"
>title="Einrichten des Tests"
>abstract="Diese Felder definieren Ihren A/B-Test, was erwartungsgemäß angezeigt werden soll und wie sehr Sie dem Ergebnis vertrauen sollten. Das mit der obigen Auswahl verbundene Feld wird automatisch ermittelt. Füllen Sie den Rest mit den erwarteten Werten aus."

>[!CONTEXTUALHELP]
>id="target_sample_size_number_experiences"
>title="Anzahl der Erlebnisse"
>abstract="Anzahl der Varianten in Ihrem Experiment, einschließlich der Kontrolle. Ein A/B-Test hat zwei Arme. Fünf Varianten plus eine Kontrolle ergibt 6. Mehr Arme erfordern proportional mehr Traffic, um die statistische Leistung aufrechtzuerhalten."

>[!CONTEXTUALHELP]
>id="target_sample_size_duration"
>title="Dauer des A/B-Tests"
>abstract="Wie viele Tage Ihr Experiment ausgeführt wird. Bei einer längeren Dauer steht dem Experiment mehr Zeit zum Sammeln von Daten zur Verfügung, wodurch Sie kleinere Auswirkungen zuverlässig erkennen können. Bei einer kürzeren Dauer sind größere Auswirkungen oder mehr täglicher Traffic erforderlich, um ein zuverlässiges Ergebnis zu erhalten."

>[!CONTEXTUALHELP]
>id="target_sample_size_minimum_detectable_effect"
>title="Minimale feststellbare Auswirkung"
>abstract="Die kleinste erkennenswerte Verbesserung, die minimale Änderung in Ihrer Metrik, auf die Sie reagieren würden. Dies ist die Größe des Anstiegs in Prozentpunkten, nicht die prozentuale Änderung im Verhältnis zur Baseline. Wenn Ihre Baseline beispielsweise 5 % beträgt und ein Anstieg um 1 Prozentpunkt von Bedeutung ist, geben Sie 1 ein."

>[!CONTEXTUALHELP]
>id="target_sample_size_expected_improvement"
>title="Erwartete Verbesserung"
>abstract="Die Verbesserung, zu der das Experiment führen soll."

>[!CONTEXTUALHELP]
>id="target_sample_size_variance"
>title="Variance"
>abstract="Wie verteilt die Werte Ihrer Metrik sind, nicht ihr Durchschnitt. Eine Metrik wie eine Klickrate (meistens 0 und 1 s) hat eine niedrige Varianz, eine Metrik wie der Umsatz pro Benutzerin bzw. Benutzer (einige wenige hohe Ausgaben, viele niedrige) kann eine viel höhere Varianz aufweisen. Wenn Sie sich nicht sicher sind, behalten Sie den Standardwert 1 bei."

>[!CONTEXTUALHELP]
>id="target_sample_size_confidence_level"
>title="Konfidenzniveau"
>abstract="Wie zuversichtlich Sie sein müssen, dass ein Ergebnis nicht bloß Zufall ist, bevor es als echt angesehen wird. Die Schwelle für statistische Signifikanz. Ein Konfidenzniveau von 95 % bedeutet, dass höchstens eine Wahrscheinlichkeit von 5 % besteht, dass ein falsch positives Ergebnis vorliegt. Höhere Werte verringern die Anzahl falsch positiver Ergebnisse, erfordern jedoch mehr Daten."

>[!CONTEXTUALHELP]
>id="target_sample_size_statistical_power"
>title="Teststärke"
>abstract="Die Wahrscheinlichkeit, eine tatsächlich existierende Auswirkung zu erkennen. Die Empfindlichkeit des Experiments. 80 % Leistung bedeutet, dass eine Wahrscheinlichkeit von 80 % besteht, eine echte Auswirkung zu erkennen. Eine höhere Leistung reduziert falsch negative Ergebnisse, erfordert jedoch mehr Traffic oder eine längere Laufzeit."

>[!CONTEXTUALHELP]
>id="target_sample_size_traffic_mode"
>title="Traffic-Modus"
>abstract="Wie Benutzende in Ihr Experiment eintreten. Fortlaufend: Benutzende treten während der Experimentdauer täglich ein. Der Traffic verlagert sich automatisch auf leistungsfähigere Varianten, sobald Ergebnisse generiert werden."

>[!CONTEXTUALHELP]
>id="target_sample_size_metric_type"
>title="Metriktyp"
>abstract="Welche Art von Metrik Sie messen. Prozentsatz: Verwenden Sie diese Option für binäre Ergebnisse wie Klicks oder Konversionen, bei denen jede Person etwas tut oder nicht tut. Zahl: Verwenden Sie diese Option für Metriken wie Umsatz oder Seitenansichten, bei denen der Wert von Person zu Person stark variieren kann."

>[!CONTEXTUALHELP]
>id="target_sample_size_auto_daily_traffic"
>title="Täglicher Traffic"
>abstract="Wie viele Benutzende pro Tag an Ihrem Experiment teilnehmen. Wird für fortlaufende Experimente verwendet, die mehrere Tage dauern, wobei sich der Traffic automatisch auf leistungsfähigere Varianten verlagert, sobald Ergebnisse generiert werden."

>[!CONTEXTUALHELP]
>id="target_sample_size_baseline_metric_rate"
>title="Baseline-Metrikrate"
>abstract="Ihre aktuelle Leistung vor Beginn des Experiments, Durchschnitt des Kontrollarms. Immer erforderlich. Geben Sie für Prozentmetriken einen Prozentsatz ein: Wenn 5 % der Besuchenden auf „Jetzt kaufen“ klicken, geben Sie 5 ein. Geben Sie für Zahlmetriken den unformatierten Dezimalwert ein."


[!DNL Adobe Target], Teil von [!DNL Adobe Experience Cloud], bietet Tools zum Personalisieren von Kundenerlebnissen über Web, mobile Sites, Apps, soziale Medien und andere digitale Kanäle hinweg. [!DNL Target] trägt zur Umsatzmaximierung bei und kann als [!DNL Target Standard] oder [!DNL Target Premium] lizenziert werden.

Im folgenden Diagramm sind die Funktionen der beiden Lizenzen zusammengefasst:

![Überblick über Adobe Target: die Funktionen von Target Standard und Target Premium](/help/main/c-intro/assets/target-overview.png)

## [!UICONTROL Target Standard] {#section_ACD5EFF17AAB4E979CBEFA0145CCD905}

[!DNL Target Standard] ist das Frontend zu [!DNL Adobe Target]. Dies ermöglicht die visuelle Erstellung und Verwaltung von A/B-Tests und regelbasierten Targeting-Aktivitäten. [!DNL Target] unterstützt das Einfügen von benutzerdefiniertem Code innerhalb und außerhalb des Workflows [**[!UICONTROL Visual Experience Composer]**](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC). [!DNL Target Standard] bietet eine vereinfachte Implementierungsstrategie für Ihre digitalen Eigenschaften mit einer einzigen Codezeile auf jeder Seite, die die gesamte Kommunikation zwischen Ihrer Site und [!DNL Target] verwaltet.

In [!DNL Target Standard] sind die Best Practices der Branche integriert, sodass sie sowohl für neue als auch erfahrene Benutzer geeignet sind. Mithilfe von [!DNL Adobe Experience Cloud] können Sie Daten und Ergebnisse freigeben und mit Team-Mitgliedern zusammenarbeiten.

## [!DNL Target Premium] {#premium}

[!BADGE Premium]{type=Positive}

[!DNL Target Premium] ist ein erweitertes Angebot, das eine Lizenz benötigt, um [!DNL Target Standard] Premium-Funktionen hinzuzufügen. Alle [!DNL Target Premium] Artikel in [!DNL Target] Handbüchern enthalten das Abzeichen **[!UICONTROL Premium]** oben auf jeder Seite oder inline in der Nähe des betroffenen Textes. Das Abzeichen **[!UICONTROL Premium]** kann angeklickt werden und enthält Links zu diesem Abschnitt.

[!DNL Target Premium] umfasst die folgenden Funktionen:

| Funktion | Details |
|--- |--- |
| [**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) (AP) | Verwendet fortschrittliche Algorithmen des maschinellen Lernens, um personalisierte Erlebnisse bereitzustellen und die Konversionsraten für digitale Interaktionen zu verbessern. AP zeichnet Besucheraktivitäten auf und erstellt Profile, um Inhalte auf ähnliche Besucher auszurichten. Es verfolgt die Reaktionen auf Inhalte für Einzelpersonen und die Population und verwendet Modellierung, um jeden Besucher basierend auf allem, was über ihn bekannt ist, automatisch anzusprechen. AP ist vollständig automatisiert und lernt kontinuierlich mit minimaler menschlicher Analyse. Es erstellt Modelle, die bestimmen, welche Produkte für einen Besucher wahrscheinlich interessant sind, und sammelt und speichert Informationen in Besucherprofilen. Mehrere Algorithmen stellen das beste Modell für Ihr System sicher. |
| [**[!UICONTROL Automatisches Targeting]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Nutzt fortschrittliche Machine-Learning-Algorithmen zur Identifizierung von marketingorientierten Erlebnissen mit hoher Leistung. Anschließend wird jedem Besucher das passendste Erlebnis geboten, das auf den individuellen Kundenprofilen und dem Verhalten früherer Besucher mit ähnlichen Profilen basiert. Das automatische Targeting ]**von**[!UICONTROL  hilft bei der Personalisierung von Inhalten und steigert die Konversionen. |
| [**[!UICONTROL Recommendations]**](/help/main/c-recommendations/recommendations.md) | Aktivitäten, die basierend auf früheren Benutzeraktivitäten automatisch Produkte oder Inhalte anzeigen, die für Ihre Kunden interessant sein könnten. **[!UICONTROL Recommendations]** helfen, Kunden zu relevanten Elementen zu führen, von denen sie andernfalls möglicherweise nichts gewusst hätten. Siehe [Empfehlungsbeispiele](#recommendations-examples). |
| [**[!UICONTROL Recommendations als Angebot]**](/help/main/c-recommendations/recommendations-as-an-offer.md) | Ermöglicht die Einbeziehung von Recommendations in **[!UICONTROL A/B-Tests]**, **[!UICONTROL Automatische Zuordnung]**, **[!UICONTROL Automatisches Targeting]** und **[!UICONTROL Erlebnis-Targeting]** (XT). Siehe [Empfehlungen als Angebot](#recommendations-as-an-offer). |
| [**[!UICONTROL Berechtigungen für Unternehmensbenutzer]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) | Ermöglicht es Ihnen, verschiedene Projekte zu erstellen und einem einzelnen Benutzer für jedes Projekt unterschiedliche Berechtigungen zuzuweisen. Siehe [Enterprise-Benutzerberechtigungen](#enterprise-user-permissions). |

### Recommendations-Beispiele {#recommendations-examples}

Eine Empfehlung bestimmt, wie ein Produkt einem Kunden vorgeschlagen wird, abhängig von den Aktivitäten dieses Kunden auf der Site. Die folgende Tabelle zeigt Beispiele:

| Ziel | Empfehlung |
|--- |--- |
| Regen Sie Personen, die einen Rucksack kaufen, dazu an, Wanderschuhe und Wanderstöcke zu kaufen. | Erstellen Sie mithilfe des „Kunden, die diesen Artikel gekauft haben, haben auch folgende Artikel gekauft“-Kriteriums eine Empfehlung, die Artikel anzeigt, welche oft zusammen gekauft werden. |
| Erhöhen Sie die Zeit, die Besucherinnen und Besucher auf Ihrer Medien-Site verbringen, indem Sie ihnen Videoinhalte empfehlen, die den aktuellen Inhalten ähneln. | Erstellen Sie mithilfe des „Personen, die dies angesehen haben, sahen auch“-Kriteriums eine Empfehlung, die andere Videos vorschlägt. |
| Empfehlen Sie Kunden, die sich Informationen über Sparpläne bei Ihrer Bank angesehen haben, Informationen zu IRA-Konten. | Erstellen Sie eine Empfehlung, die andere Produkte anzeigt, die Personen nach dem Anzeigen eines Produkts gekauft haben, ohne das erste Produkt in den Empfehlungen anzuzeigen, wobei die Kriterien „Personen, die dies angesehen haben, haben auch gekauft“ verwendet werden. |

### Empfehlungen als Angebot {#recommendations-as-an-offer}

[**[!UICONTROL Recommendations als Angebot]**](/help/main/c-recommendations/recommendations-as-an-offer.md) ermöglicht die Einbeziehung von Recommendations in **[!UICONTROL A/B-Test]**-, **[!UICONTROL Automatische Zuordnung]**-, **[!UICONTROL Automatisches Targeting]**- und **[!UICONTROL Erlebnis-Targeting]** (XT)-Aktivitäten. Es bietet die folgenden Funktionen:

* Testen und Targeting von Empfehlungen und Inhalt ohne Recommendations innerhalb derselben Aktivität.
* Experimentieren Sie mit der Platzierung von Recommendations auf der Seite, einschließlich der Reihenfolge mehrerer Recommendations.
* Pushen Sie den Traffic mithilfe der **[!UICONTROL automatischen Zuordnung]** automatisch an das Erlebnis mit den besten Empfehlungen.
* Dynamische Zuweisung von Besuchern zu benutzerspezifischen Recommendations-Erlebnissen basierend auf deren individuellen Profilen mithilfe von **[!UICONTROL automatischem Targeting]**.

### Enterprise-Benutzerberechtigungen {#enterprise-user-permissions}

Mit [**[!UICONTROL Enterprise-Benutzerberechtigungen]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) können Sie verschiedene Projekte erstellen (in [!DNL Adobe Admin Console for Enterprise] als „Produktprofile“ bezeichnet). Einem einzelnen Benutzer können Sie verschiedene Berechtigungen zuweisen, um die Zugriffsrechte dieses Benutzers für jedes Projekt zu definieren.

Diese Projekte können mit der Funktionsweise von Report Suites in [!DNL Adobe Analytics] verglichen werden. Jedes Projekt verfügt über bestimmte Benutzer mit bestimmten Rollen, die einer bestimmten Reihe Berechtigungen entsprechen. Dadurch können Sie die Anzeige-, Bearbeitungs-, Genehmigungs- und Veröffentlichungsrechte Ihrer Benutzer einschränken. Sie können Benutzer auch nach Region, Umgebung (dev/stage/prod), Kanal oder anderen benutzerspezifischen Kriterien einschränken.

## Beta-Funktionen {#beta}

[!BADGE Beta]{type=Informative}

Das [!DNL Adobe Target]-Team aktiviert für ausgewählte Kunden häufig neue Funktionen zu Test- und Feedback-Zwecken. Nach Abschluss des Testzeitraums werden diese Funktionen für alle Kundinnen und Kunden in zukünftigen [!DNL Target Standard/Premium] Versionen aktiviert und in den Versionshinweisen angekündigt.

Artikel in [!DNL Target] Handbüchern, die Beta-Funktionen beschreiben, enthalten das Beta-Badge oben auf jeder Seite oder inline in der Nähe des betroffenen Texts. Das Beta-Badge kann angeklickt werden und enthält einen Link zu diesem Abschnitt.

## Recommendations Classic {#section_9554068100054D2DBDB298CBE5A0E413}

>[!IMPORTANT]
>
>[!DNL Recommendations Classic] ist ein älteres Produkt, das nicht mehr für neue Kunden lizenziert wird. Für ein optimales [!DNL Recommendations]-Erlebnis sollten Sie ein Upgrade auf die [!DNL Recommendations] in [!DNL Adobe Target Premium] verfügbaren Aktivitäten durchführen, wie im Abschnitt [Target Premium](#premium) beschrieben.

[!DNL Recommendations Classic] zeigt basierend auf früheren Benutzeraktivitäten auf Ihrer Website automatisch Produkte oder Inhalte an, die für Ihre Kunden interessant sein könnten. Recommendations helfen, Kunden zu Artikeln zu führen, von denen sie andernfalls möglicherweise nichts gewusst hätten, was den auf Ihrer Website generierten Umsatz verbessert.

Weitere Informationen finden Sie in der [Dokumentation zu Recommendations Classic](/help/main/assets/adobe-recommendations-classic.pdf).

## Experience League: Das Adobe [!DNL Target] Welcome Kit {#kit}

Erstellen Sie Ihr Optimierungs- und Personalisierungsprogramm auf [!DNL Adobe Target] mit dem Welcome Kit. In diesem Welcome Kit sind die wichtigsten Informationen, Tools und Ressourcen zusammengestellt. Damit haben Sie Ihre erste [!DNL Target]-Aktivität im Handumdrehen vorbereitet und gestartet. Außerdem erhalten Sie Ideen für kurzfristige schnelle Erfolge und langfristige Optimierungsstrategien.

[Das Adobe Target Welcome Kit](/help/main/c-intro/target-welcome-kit.md)

## Schulungsvideo: Aktivitätstypen (9:03) ![Übersichts-Badge](/help/main/assets/overview.png)

Im folgenden Video wird erklärt, welche Aktivitätstypen in [!DNL Target Standard/Premium] verfügbar sind und wie der angeleitete dreistufige Workflow von [!DNL Target] dazu beiträgt, dass Sie Ihre Ziele für Ihre Site erreichen. Nachdem Sie das Video angesehen haben, können Sie:

* Beschreiben Sie die in [!DNL Adobe Target] enthaltenen Aktivitätstypen.
* Wählen Sie den entsprechenden Aktivitätstyp aus, um Ihre Ziele zu erreichen.
* Beschreiben Sie den angeleiteten dreistufigen Workflow, der für alle Aktivitätstypen gilt.

>[!VIDEO](https://video.tv.adobe.com/v/17386)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-intro.md}}
