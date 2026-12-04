---
keywords: Targeting; AP-Berichte; Automatisierte Personalisierung-Berichte; auto-target; auto target; Auto-Target-Bericht; Auto Target-Bericht; Personalisierung; Insights; automatisierte Segmente; FAQ; häufig gestellte Fragen; wichtige Attribute
description: Erfahren Sie, wie Sie die spezialisierten Berichte für Aktivitäten von Automated Personalization (AP) und Automatisches Targeting (AT) verwenden - automatisierte Segmente und wichtige Attribute.
title: Wie verwende ich die Personalization Insights-Berichte?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 89295d95-f179-4277-ae63-453350e1bba8
TQID: 'https://experienceleague.adobe.com/qDaIhyfV-m3oHJArqg8TKMAe-k5QwjEUjGzhZrPSTEI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 19%
---

# Erste Schritte mit [!UICONTROL Personalization Insights]-Berichten {#get-started-personalization-insights}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, was die **[!UICONTROL Personalization Insights]**-Berichte zeigen, wann sie verfügbar sind, wie auf sie zugegriffen werden kann und wie die angezeigten Attribute interpretiert werden.

>[!ENDSHADEBOX]

Für Benutzer von **[!UICONTROL Aktivitäten des Typs Automated Personalization]** (AP) und **[!UICONTROL Automatisches Targeting]** (AT) stehen zwei Sonderberichte zur Verfügung: der Bericht [**[!UICONTROL Automatisierte Segmente &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) und der Bericht [**[!UICONTROL Wichtige Attribute]**](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Zusammen bieten sie weitere Informationen dazu, wie die [!DNL Target] Personalisierungsmodelle hinter Ihren AP- und AT-Aktivitäten den Besucher-Traffic personalisieren. Der [Algorithmus der zufälligen Gesamtstruktur](/help/main/c-activities/t-automated-personalization/algo-random-forest.md) bildet die Grundlage für diese Modelle.

Zwei **[!UICONTROL Personalization Insights]**-Berichte sind verfügbar:

| Bericht | Details |
|--- |--- |
| **[!UICONTROL Automatisierte Segmente]** | Verschiedene Besucher reagieren unterschiedlich auf die Angebote und Erlebnisse in Ihrer AP- oder AT-Aktivität. Dieser Bericht zeigt, wie verschiedene von den Personalisierungsmodellen [!DNL Target] definierte automatisierte Segmente auf die Angebote und Erlebnisse in der Aktivität reagiert haben. |
| **[!UICONTROL Wichtige Attribute]** | In unterschiedlichen Aktivitäten sind Attribute mal mehr, mal weniger wichtig für die Personalisierungsentscheidung des Modells. Dieser Bericht stellt die wichtigsten Attribute, die das Modell beeinflusst haben, und ihre relative Bedeutung dar. |

In den Berichten wird erläutert, wie die Personalisierungsmodelle von [!DNL Target] entschieden haben, welche Besucherin bzw. welchen Besucher an welchen Inhalt zu senden. Aus diesem Grund spiegeln sie nur ein Untersegment des gesamten Traffics wider, der von Ihrer AP- oder AT-Aktivität bereitgestellt wird: der Traffic, der das Personalisierungsmodell verwendet hat. In den Berichten wird weder der Kontroll-Traffic noch der Traffic berücksichtigt, der vom allgemeinen Gewinnermodell bereitgestellt wird.

## Zu beachten

Beachten Sie bei der Verwendung von **[!UICONTROL Personalization Insights]**-Berichten Folgendes:

* AP- und AT-Aktivitäten sind als Teil der [[!DNL Target Premium] Lösung](/help/main/c-intro/intro.md#premium) verfügbar. Sie sind nicht mit [!DNL Target Standard]ohne[!DNL Target Premium] Lizenz enthalten.

* **[!UICONTROL Personalization Insights]**-Berichte sind nur für AP- und AT-Aktivitäten verfügbar, die wie folgt konfiguriert sind:

  * [!DNL Target] Berichte > **[!UICONTROL Konversion]**

    Beispiel:

    ![Target-Reporting > Konversion](/help/main/c-reports/assets/conversion.png)

  * [!DNL Analytics] Berichte > [!DNL Conversion]

    Beispiel:

    ![Analytics-Reporting > Konversion](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * [!DNL Analytics] Berichte > **[!UICONTROL Analytics-Metrik verwenden]** > **[!UICONTROL Konversionsrate für Besuche maximieren]**

    Beispiel:

    ![Analytics-Metrik verwenden > Konversionsrate für Besuche maximieren](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* Auch Aktivitäten, deren Optimierungsziel von Konversion zu Umsatz geändert wurde, nachdem die Aktivität bereits live war, werden nicht unterstützt.

* **[!UICONTROL Personalization Insights]**-Berichte sind nur verfügbar, wenn das **[!UICONTROL Primäre Ziel]** aus der Dropdown-Liste **[!UICONTROL Berichtsmetrik]** ausgewählt wurde.

* **[!UICONTROL Personalization Insights]**-Berichte werden nur in der [Standardumgebung](/help/main/administrating-target/hosts.md) unterstützt.

* **[!UICONTROL Personalization Insights]**-Berichte werden nur für Aktivitäten generiert, die sich im Status **[!UICONTROL Live]** befinden und seit mindestens 15 Tagen aktiviert sind und Traffic empfangen.

## Zu den Berichten {#access-the-reports}

Beide Berichte sind 15 Tage nach Aktivierung der Aktivität auf der Registerkarte **[!UICONTROL Berichte]** der Aktivität verfügbar.

1. Klicken Sie auf **[!UICONTROL Aktivitäten]** und dann auf die gewünschte [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview)- oder [automatische Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md)-Aktivität in der Liste.

   Informationen zum Filtern einer langen Liste von Aktivitäten finden Sie unter [Anzeigen eines Berichts](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

1. Klicken Sie auf **[!UICONTROL Berichte]**.

   ![Target-Reporting > Konversion](/help/main/c-reports/assets/personalize_report.png)

1. Der Bericht [Automated Personalization-Zusammenfassung](/help/main/c-reports/personalization-reports/reports-ap.md) oder [Automatische Targeting-Zusammenfassung](/help/main/c-reports/personalization-reports/auto-target-summary-report.md) wird angezeigt, der Informationen zur Leistung Ihrer Aktivitäten enthält, dargestellt durch das erste Bildschirmsymbol. Die beiden zusätzlichen Symbole stellen die beiden **[!UICONTROL Personalization Insights]**-Berichte dar: **[!UICONTROL Automatisierte Segmente]** (![Bericht zu automatisierten Segmenten](/help/main/assets/icons/AutomatedSegment.svg) ) und **[!UICONTROL Wichtige Attribute]** (![Symbol für wichtige Attribute](/help/main/assets/icons/ViewList.svg) ). Das automatische Targeting von **&#x200B;**&#x200B;verfügt über ein zusätzliches Diagrammsymbol für die grafische Ansicht des **[!UICONTROL Zusammenfassungsberichts]**.

   >[!IMPORTANT]
   >
   >Die **[!UICONTROL Personalization Insights]**-Berichte sind frühestens 15 Tage nach Aktivierung Ihrer Aktivität verfügbar. Während dieses anfänglichen Zeitraums können Sie nicht auf die Berichte zugreifen oder auf deren Symbole klicken. Nach Ablauf von 15 Tagen sind die Berichte verfügbar, vorausgesetzt, es gibt ausreichend personalisierten Traffic in Ihrer Aktivität.

   ![Target-Reporting > Konversion](/help/main/c-reports/assets/personalize_report_2.png)

1. Nachdem Sie die Aktivität 15 Tage lang aktiviert haben, klicken Sie auf das Symbol des Berichts, den Sie anzeigen möchten.

1. Wählen Sie den gewünschten Datumsbereich aus.

   Im Gegensatz zum **[!UICONTROL Zusammenfassungsbericht]** (Leistungsberichte) sind **[!UICONTROL Personalization Insights]** nur für feste Datumsbereiche verfügbar, auf die Sie über die Dropdown-Liste **[!UICONTROL Vorgegebener Datumsbereich]** zugreifen können. Diese festen Datumsbereiche ermöglichen es **[!UICONTROL Personalization Insights]**, ausreichend Daten anzusammeln, um zu verhindern, dass Insights aus kurzfristigen Mustern in Ihrer Aktivität abgeleitet werden.

   Für Ihren Datumsbereich können zwei Einstellungen ausgewählt werden: das **Enddatum** und die **Dauer**. Das Datum **Start** ist ausgegraut, da es sich automatisch entsprechend Ihrer Auswahl für das Enddatum und die Dauer ändert.

1. Überprüfen Sie die Berichtsdaten.

1. (Optional) Klicken Sie auf das Symbol **[!UICONTROL Herunterladen]** ( ![Herunterladen-Symbol](/help/main/assets/icons/Download.svg) ), um [den Bericht im CSV-Format](/help/main/c-reports/c-report-settings/report-settings.md#report-toolbar) zur Analyse in Excel und anderen Tools herunterzuladen.

   Der Bericht in der Benutzeroberfläche enthält ausgewählte Informationen, während der CSV-Download zusätzliche Details enthält. Die Details der einzelnen Berichte werden auf einer eigenen Seite beschrieben.

## Interpretieren von Attributen in [!UICONTROL Personalization Insights] {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

In **[!UICONTROL Personalization Insights]**-Berichten werden zwei Attributtypen dargestellt, die in Ihren AP- oder AT-Modellen verwendet werden:

* **Automatisch von Target erfasste Attribute:** [!DNL Target] verwendet einen Basisdatensatz, um seine Personalisierungsalgorithmen in AP- und AT-Aktivitäten zu erstellen, die in **[!UICONTROL Personalization Insights]** berücksichtigt werden. Unter [Datenerfassung für die Personalization-Algorithmen von Target](/help/main/c-activities/t-automated-personalization/ap-data.md) finden Sie Datentypen, Beispielattribute und ihre **[!UICONTROL Personalization Insights]**-Namenskonvention. Obwohl diese Attribute berücksichtigt werden, verwenden die Modelle einer einzelnen Aktivität möglicherweise nicht alle im endgültigen Modell.
* **An Target übergebene Attribute:** Siehe [Hochladen von Daten für die Target-Personalization-Algorithmen](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md).

[!DNL Target] bietet viele Möglichkeiten, zusätzliche Daten zu übergeben, um den Basisdatensatz anzureichern, der zum Erstellen der Personalisierungsalgorithmen in AP- und AT-Aktivitäten verwendet wird:

| Datentyp | Beschreibung | Datentyp-Namenskonvention |
|--- |--- |--- |
| Profilattribute, einschließlich Profilskripten, Profilupdate-API und Seitenprofilattributen | Alle Informationen, die Sie in das Benutzerprofil [!DNL Target] aufnehmen möchten.<br>Diese Informationen können aus Profilskripten, aus mit der Profilaktualisierungs-API hochgeladenen Informationen oder aus In-Mbox-Profilparametern stammen, denen „profile“ vorangestellt ist. | `Custom - Profile - [parameter name]` |
| Seitenparameter (auch „mbox-Parameter“ genannt) | Name-Wert-Paare, die direkt über den Seiten-Code übergeben und nicht zur späteren Verwendung im Profil des Besuchers gespeichert werden. | `Custom - Mbox Parameter - [parameter name]` |
| Kundenattribute | Mithilfe von Kundenattributen können Sie Besucherprofildaten per FTP in die Experience Cloud hochladen. Nach dem Hochladen können Sie die Daten in [!DNL Adobe Analytics] und [!DNL Adobe Target] verwenden. | `Custom - Customer Attributes - [parameter name]` |
| Freigegebene Zielgruppen ([!DNL Adobe Audience Manager] oder [!DNL Adobe Analytics]) | Zielgruppen, die über [!DNL Adobe Audience Manager] oder [!DNL Adobe Analytics] erstellt und für [!DNL Target] freigegeben wurden. | `Custom - Experience Cloud Segment - [segment name]` |
| Freigegebene Zielgruppen ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | Zielgruppen, die über [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] erstellt und über Ziele für [!DNL Target] freigegeben wurden. | `Custom - Adobe Experience Platform Segment - [segment name]` |
| Freigegebene Attribute ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | Attribute, die über [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] erstellt und über Ziele für [!DNL Target] freigegeben wurden. Diese Funktion befindet sich derzeit in Beta. | `Custom - Adobe Experience Platform Attribute - [attribute name]` |
| Berichte zu Zielgruppen/Segmenten während der Aktivität | Zielgruppen, die während der Einrichtung in „Ziele und Metriken“ in Ihrer AP- oder AT-Aktivität definiert wurden. | `Custom - Reporting Segment - [segment name]` |

## Häufig gestellte Fragen

Die folgenden Fragen gelten für beide **[!UICONTROL Personalization Insights]**-Berichte.

+++ Warum sind die Personalization Insights-Berichte noch nicht für meine Aktivität verfügbar?

Es gibt verschiedene Gründe, warum die **[!UICONTROL Personalization Insights]**-Berichte für Ihre Aktivität möglicherweise noch nicht verfügbar sind:

* Seit der Aktivierung der Aktivität sind weniger als 15 Tage vergangen.
* Ihre Aktivität bietet nicht ausreichend Traffic im angegebenen Zeitraum. Nach Ablauf von 15 Tagen sind die Berichte verfügbar, wenn in Ihrer Aktivität [ausreichend personalisierter Traffic](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB) vorhanden ist, um die Personalisierungsmodelle zu erstellen.
* Ihre Aktivität verfügt über ein Ziel zur Umsatzoptimierung. Zum jetzigen Zeitpunkt ist **[!UICONTROL Personalization Insights]** nur für Aktivitäten mit Zielen zur Konversionsoptimierung verfügbar. Adobe wird in einer zukünftigen Version Unterstützung für Aktivitäten zum Ziel der Umsatzoptimierung hinzufügen.

+++

+++ Was ist ein Attribut?

Ein Attribut sind Informationen über einen Besucher oder dessen spezifischen Besuch, die die Personalisierungsalgorithmen verwenden, um zu erfahren, wie Traffic personalisiert wird. Ein Attribut kann beispielsweise der Browser-Typ, der Ort oder die Tageszeit des Besuchs sein.

Weitere Informationen zu den Attributen, die [!DNL Target] in seinen Personalisierungsmodellen nutzt, finden Sie unter [Datenerfassung für die Personalisierungsalgorithmen von Target](/help/main/c-activities/t-automated-personalization/ap-data.md). Weitere Informationen zum Hochladen neuer Attribute in [!DNL Target] zur Verwendung in seinen Personalisierungsmodellen finden Sie unter [Methoden für die Datenübernahme in Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=de){target=_blank}.

+++

+++ Sind die Informationen in den Berichten mit denen im CSV-Download identisch?

Nein. Der UI-Bericht enthält ausgewählte Informationen. Der CSV-Download enthält zusätzliche Details. Der Download von **[!UICONTROL automatisierten Segmenten]** enthält zusätzliche automatisierte Segmente, die über die in der Benutzeroberfläche enthaltenen Top-Segmente hinausgehen, sowie Informationen zur Leistung dieser Segmente im Vergleich zu Ihren Angeboten oder Erlebnissen. Der Download des Berichts **[!UICONTROL Wichtige Attribute]** enthält die 100 wichtigsten Besucherattribute und ihre relative Bedeutung, während die Benutzeroberfläche nur die 10 wichtigsten Besucherattribute enthält.

+++

+++ Kann ich Personalization Insights für einen benutzerdefinierten Datumsbereich sehen?

Nein. Das Reporting zu **[!UICONTROL Personalization Insights]** (sowohl **[!UICONTROL automatisierte Segmente]** als auch **[!UICONTROL wichtige Attribute]**) ist nur für feste Datumsbereiche verfügbar. Diese festen Datumsbereiche ermöglichen es **[!UICONTROL Personalization Insights]**, ausreichend Daten anzusammeln, um zu verhindern, dass Insights aus kurzfristigen Mustern in Ihrer Aktivität abgeleitet werden. Sie können diese Dauer für ein beliebiges Enddatum auswählen, bei dem die Aktivität genügend Daten enthält, um die Dauer zu erfüllen.

+++

+++ Wie wird Personalization Insights erstellt?

**[!UICONTROL Personalization Insights wird mithilfe der patentierten Adobe-Technik namens MAGIX (Model Agnostic Globally Interpretable Explanations) erstellt.]** Weitere Informationen zu MAGIX finden Sie im veröffentlichten Bericht des Adobe-Forschungsteams auf der Website [arXiv.org](https://arxiv.org/abs/1706.07160).

+++

+++ Warum erhalten Angebote oder Erlebnisse mit einer niedrigeren Konversionsrate mehr Traffic für ein bestimmtes automatisiertes Segment?

Es gibt mehrere mögliche Gründe, warum Sie innerhalb eines automatisierten Segments möglicherweise mehr Besuche bei einem Angebot oder Erlebnis mit niedrigerer Konversionsrate sehen:

* Eine kleine Anzahl von Ansichten für einige oder alle Angebote oder Erlebnisse für ein bestimmtes automatisiertes Segment.
* Aktivitäten mit geringerem Volumen, in denen für bestimmte Angebote oder Erlebnisse keine Modelle erstellt wurden.
* Aktivitäten mit geringerem Volumen, bei denen Modelle für einige Angebote oder Erlebnisse früher erstellt wurden als andere. Angenommen, ein zusätzliches Modell wurde an Tag 22 erstellt und Sie sehen Daten von Tag 10 bis Tag 24.
* Targeting-Regeln für ein bestimmtes Angebot, die einschränken, welche Besucherinnen und Besucher sehen können, welche Angebote oder Erlebnisse es gibt.
* In den Insight-Berichten gibt es keine Konfidenzintervalle. Wenn die Konversionsraten jedoch nahe genug sind, kann das Modell Traffic bereitstellen, sodass es im Punktbetrag höher ist, aber es handelt sich nicht um statistisch verschiedene Zahlen.

Jede Person wird auf der Grundlage ihres Gesamtprofils bedient. Die **[!UICONTROL Personalization Insights]**-Berichte verallgemeinern dieses Verhalten jedoch, um es für Menschen verständlicher zu machen. Daher schließen sich Segmente nicht gegenseitig aus. Dies kann dazu führen, dass einzelne Segmente dieses Verhaltens aufweisen, da dieselbe Person in mehreren Segmenten auftreten kann.

+++

+++ Wie kann ich die Informationen in Personalization Insights verwenden?

* Erkunden Sie neue Zielgruppen, um sie anzusprechen: Wenn Sie ein bestimmtes automatisiertes Segment sehen, das eine gute Leistung erbringt, sollten Sie eine Zielgruppe erstellen, damit Sie dieses Segment in anderen Berichten wiederverwenden können.
* Testen Sie Ihre Hypothesen darüber, welche Art von Besuchern auf welche Ihrer Erlebnisse reagieren.
* Leiten Sie insight davon ab, welche Inhalte für welche Besuchertypen funktioniert haben: Welche Angebote waren für die Steigerung der Besucherzahlen verantwortlich?
* Ermitteln Sie Gründe für Inhalte mit schlechter Performance.
* Finden Sie heraus, welche Attribute am wichtigsten für das Lernen des Modells waren.
* Ermitteln Sie, welche Attribute in den Personalisierungsmodellen eingesetzt werden und wie wichtig sie sind.
* Identifizieren Sie Möglichkeiten für zusätzliche Datenpunkte, die Sie an [!DNL Target] übergeben können, um Ihre Personalisierung weiter zu informieren.

+++

+++ Wie lange bleiben Daten für die Modelle Automated Personalization (AP) und Automatisches Targeting erhalten?

Die **[!UICONTROL Modelle für Automated Personalization]** (AP) und **[!UICONTROL Automatisches Targeting]** werden für die letzten 45 Tage des Benutzerverhaltens (Benutzerprofile, Impression-Ereignisse und Konversionsereignisse) für die Aktivität trainiert.

Die AP- und AT-Modelle bewahren das Benutzerverhalten, Trainingsdatensätze und Modellentscheidungsdaten 90 Tage lang auf, um **[!UICONTROL Insights]**-Berichte zu erstellen. Nach 90 Tagen werden Trainingsdatensätze und Modellentscheidungen verworfen. AP- und AT-Modelle behalten außerdem aggregierte Erlebnis- und Impression- und Konversionsdaten auf Angebotsebene für Berichtszwecke für zwei Jahre bei. Diese Daten sind nur Daten auf Aggregatebene und enthalten keine Profildaten auf individueller Ebene.

+++

## Schulungsvideo: Verwenden der Personalization Insights-Berichte ![Tutorial-Badge](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/328354?captions=ger)

Weitere Informationen finden Sie unter [Verwenden der Personalization Insights-Berichte in Adobe Target](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html).

## Adobe-Blogs

* Teil 1: [Die Magie der KI-gesteuerten Personalization entdecken](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* Teil 2: [Einen Blick hinter den Vorhang der KI für Personalization in Adobe Target](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* Teil 3: [MAGIX - die Lösung für das Black-Box-Problem von KI-gesteuertem Personalization](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}
