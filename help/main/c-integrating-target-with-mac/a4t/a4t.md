---
keywords: a4t;Analytics;Analytics for Target;Analytics-Berichtsquelle;Adobe Analytics als Berichtsquelle für Target;at.js;Adobe Experience Platform Web SDK;Platform Web SDK;Plattform-SDK
description: Verwenden Sie [!DNL Analytics] für [!DNL Target] (A4T), um Aktivitäten basierend auf [!DNL Analytics] Konversionsmetriken und Zielgruppensegmenten zu erstellen, und untersuchen Sie die Ergebnisse mithilfe von [!DNL Analytics] Berichten.
title: Was ist [!DNL Analytics] für [!DNL Target] (A4T)?
feature: Analytics for Target (A4T)
role: User, Admin
level: Beginner, Intermediate
exl-id: 5bb80b03-8209-4932-a838-0e11c5865133
TQID: 'https://experienceleague.adobe.com/KZaqBS6BDJwdXJ3x1ltBoRS6eeCr4POuSp9Bkhqt1-8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1129'
ht-degree: 75%
---
# Erste Schritte mit A4T

[!DNL Adobe Analytics for Target] (A4T) ist eine lösungsübergreifende Integration, die Ihnen das Erstellen von Aktivitäten ermöglicht, die auf Konversionsmetriken und Zielgruppensegmenten aus [!DNL Analytics] basieren. Mit der A4T-Integration können Sie Ihre Ergebnisse anhand von [!DNL Analytics]-Berichten überprüfen. Wenn Sie [!DNL Analytics] als Berichterstellungsquelle für eine Aktivität verwenden, basiert die gesamte Berichterstellung und Segmentierung für diese Aktivität auf der [!DNL Analytics]-Datenerfassung.

## Überblick {#section_92B66069210C40DBA937790E8CC596CF}

Die [!DNL Analytics for Target]-Integration zwischen [!DNL Analytics] und [!DNL Target] bietet leistungsstarke Analysen und Tools, die Ihnen helfen, Zeit zu sparen und Ihr Marketing-Programm zu optimieren.

Die Verwendung von [!DNL Analytics]-Daten in [!DNL Target] bietet drei grundlegende Vorteile:

* Marketing-Experten können zu jedem Zeitpunkt [!DNL Analytics]-Erfolgsmetriken oder Berichterstellungssegmente dynamisch auf [!DNL Target]-Aktivitätsberichte anwenden. Es ist nicht erforderlich, vor Ausführung der Aktivität alles zu spezifizieren.
* Da alle Daten aus einer einzigen Quelle stammen, sind keine Schwankungen zu erwarten, die bei der Erfassung von Daten in zwei separaten Systemen auftreten würden.
* Alle erforderlichen Daten werden durch Ihre bestehende [!DNL Analytics]-Implementierung erfasst. Es ist nicht notwendig, Mboxes auf Seiten zu implementieren, nur um Daten für Berichte zu erfassen.

Wenn Sie [!DNL Analytics] als Berichtsquelle für eine Aktivität verwenden, basiert die gesamte Berichterstellung und Segmentierung für diese Aktivität auf [!DNL Analytics].

Alle [!DNL Analytics] Metriken, einschließlich berechneter Metriken, sind in [!DNL Target] verfügbar und der Bericht [!UICONTROL Target-Aktivitäten] in [!DNL Analytics], mit einer Ausnahme. Die berechneten Metriken für [!UICONTROL Steigerung und Konfidenz] werden nicht unterstützt. Gleichermaßen können die in [!DNL Analytics] verfügbaren Segmente auf beide Lösungen angewendet werden. Sie können eine Metrik oder Zielgruppe auf einen [!DNL Target]-Bericht anwenden, nachdem eine Aktivität gestartet wurde oder sogar nachdem sie abgeschlossen ist.

Alle Metriken sind enthalten, einschließlich benutzerdefinierter oder berechneter Metriken, die in [!DNL Analytics] integriert sind.

Nach dem Classification-Zeitraum werden Daten ca. eine Stunde nach Erfassung auf der Site in diesen Berichten angezeigt. Sämtliche Metriken, Segmente und Werte in den Berichten stammen aus der Berichtssuite, die Sie bei der Einrichtung der Aktivität ausgewählt haben.

Wenn Sie über einen Einsatz von A4T nachdenken, sollten Sie die folgenden Punkte beachten:

* Zur Verwendung von [!DNL Analytics] als Berichtsquelle für [!DNL Target] müssen Sie und Ihr Unternehmen Zugriff auf [!DNL Analytics] und [!DNL Target] haben. [Wenden Sie sich an Ihren Kundenvertreter,](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB) wenn Sie eine der beiden Lösungen benötigen.
* Die Berichtsquelle wird für jede Aktivität festgelegt. [!DNL Target] erfasst weiterhin Daten für die Verwendung in Berichten, und [!DNL Target]-Daten sind nach wie vor verfügbar, falls Sie möchten, dass Aktivitäten auf von [!DNL Target] erfassten Daten basieren.
* Sie können eine der beiden Berichtsquellen verwenden. Sie können für eine einzelne Aktivität nicht Daten aus beiden Quellen erfassen.
* Wenn Sie A4T verwenden, sind alle Erfolgsmetriken, die für Ihre Aktivitäten zur Verfügung stehen, [!DNL Analytics]-Metriken. Ihre Zielmetrik kann jedoch auf einem Mbox-Abruf basieren, wenn Sie at.js verwenden. So können Sie zum Beispiel die nativen Clicktracking-Funktionen von Target bei A4T nutzen, anstatt Clicktracking-Code für [!DNL Analytics] zu implementieren.
* Wenn Sie in der [!DNL Target]-Benutzeroberfläche Berichte zu einer A4T-Aktivität anzeigen, werden Ihnen [!DNL Analytics]-Daten angezeigt. Wenn Sie beispielsweise die Metrik [!UICONTROL Besucher] in [!DNL Target] verwenden, verwenden Sie die Metrik [!DNL Analytics] [!UICONTROL Besucher] und nicht die Metrik [!DNL Target] [!UICONTROL Besucher], die jetzt [!UICONTROL Eintritte] heißt. Dieser Unterschied ist besonders wichtig für grundlegende Traffic-Metriken ([!UICONTROL Besucher], [!UICONTROL Besuche], [!UICONTROL Seitenansichten]) und Konversionsmetriken.
* Bereits vorhandene [!DNL Target]-Aktivitäten verwenden weiterhin die von [!DNL Target] erfassten Daten und sind von der Aktivierung von A4T nicht betroffen.
* Bei der Verwendung von A4T ist nur eine einzige Mbox-basierte Metrik zulässig.
* Bei einem Server-zu-Server-Aufruf von [!DNL Target] an [!DNL Analytics] werden Aktivitäts- und Erlebnisinformationen an [!DNL Analytics] gesendet. Durch diese Integration werden keine zusätzlichen Server-Aufrufe für [!DNL Target] oder [!DNL Analytics] getätigt.

  Manchmal schlagen die in [!DNL Target] durchgeführten Classifications in [!DNL Analytics] fehl und in [!DNL Analytics] werden für Aktivitäten keine Daten angezeigt. Weitere Informationen dazu finden Sie im Abschnitt [Fehlerbehebung bei der Analytics- und Target-Integration (A4T)](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md). Sie können auch die [Kundenunterstützung kontaktieren](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB), wenn Sie weitere Hilfe benötigen.

## Implementieren von A4T

Informationen zur Implementierung von A4T mit at.js und [!DNL Adobe Experience Platform Web SDK] finden Sie im Abschnitt [Analytics für  [!DNL Target] -Implementierung](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md).

## Unterstützte Aktivitätstypen {#section_F487896214BF4803AF78C552EF1669AA}

Die folgenden Abschnitte enthalten Informationen zu den unterstützten Aktivitätstypen bei der Verwendung von [!DNL Adobe Experience Platform Web SDK] oder at.js:

| Aktivitätstypen | Kompatibel mit A4T? | Anmerkungen (falls zutreffend) |
|--- |--- |--- |
| [A/B-Aktivität mit manueller Traffic-Aufteilung](/help/main/c-activities/t-test-ab/test-ab.md) | Ja |  |
| [A/B-Aktivität mit automatisierter Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Ja | Siehe [A4T-Unterstützung für automatische Zuordnungs- und automatische Targeting-Aktivitäten](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md) |
| [A/B-Aktivität mit automatischem Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Ja | A4T-Unterstützung für Aktivitäten des Typs „Automatisches Targeting“ ist jetzt sowohl für [!DNL Platform Web SDK] als auch für at.js verfügbar. |
| [Erlebnis-Targeting (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Ja |  |
| [Multivarianz-Tests (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Ja | Erfordert, dass die Mbox-basierte Zielmetrik den Bericht [!UICONTROL Elementbeitrag] abruft. Der Bericht [!UICONTROL Elementbeitrag] unterstützt derzeit keine [!DNL Analytics] Metriken. |
| [AP-Aktivität (Automated Personalization)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Nein |  |
| [Recommendations-Aktivität](/help/main/c-recommendations/recommendations.md) | Ja |  |
| [Jede Aktivität mit einem Umleitungsangebot](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md) | Ja |  |

Da noch nicht alle Aktivitätstypen A4T unterstützen, empfiehlt es sich, wichtige Konversions-Mboxes (wie die Mbox „`orderConfirmPage`“) beizubehalten oder zu implementieren.

## Beispiele für A4T-Berichte {#section_F0A43A1CB2F04E8282B909E4D7034361}

Um A4T-Berichte in [!DNL Target] anzuzeigen, klicken Sie auf **[!UICONTROL Aktivitäten]**, klicken Sie in der Liste auf die gewünschte Aktivität, die [!DNL Analytics] als Berichtsquelle verwendet, und klicken Sie dann auf die Registerkarte **[!UICONTROL Berichte]**.

>[!NOTE]
>
>Sie können die Dropdown-Liste [!UICONTROL Reporting-Source] oben auf der Seite [!UICONTROL Aktivitäten] verwenden, um nur Aktivitäten anzuzeigen, die A4T verwenden.

Sie können zwischen der [!UICONTROL Tabellenansicht] und der [!UICONTROL Diagrammansicht] des Berichts wechseln, indem Sie oben rechts im Bericht auf das entsprechende Symbol klicken.

Die folgende Abbildung zeigt die [!UICONTROL Diagrammansicht] eines A4T-Berichts mit der Dropdown-Liste [!UICONTROL Berichtsmetrik], in der die verfügbaren [!DNL Analytics] Zielmetriken angezeigt werden:

![a4t_report_graph1 Bild](assets/a4t_report_graph1.png)

Die folgende Abbildung zeigt die [!UICONTROL Diagrammansicht] eines A4T-Berichts mit der Dropdown-Liste [!UICONTROL Zielgruppe], in der die verfügbaren [!DNL Analytics] Zielgruppen angezeigt werden:

![a4t_report_graph2 Bild](assets/a4t_report_graph2.png)

Die folgende Abbildung zeigt die [!UICONTROL Tabellenansicht] eines A4T-Berichts:

![a4t_report_table Bild](assets/a4t_report_table.png)

Um den Bericht in [!DNL Analytics] statt in [!DNL Target] anzuzeigen, klicken Sie oben im Bericht auf **[!UICONTROL In Analytics anzeigen]**.

## Analytics und Target: Tutorial „Best Practices für Analysen“ {#section_3438E6E77A464424B717A4FD333B84B2}

Öffnen Sie das Tutorial [Analytics und Target: Best Practices für Analysen](https://spark.adobe.com/page/Lo3Spm4oBOvwF/) von [!DNL Adobe Experience League].

## Schulungsvideos:

In den folgenden Videos erhalten Sie weitere Informationen zu den in diesem Artikel behandelten Konzepten.

### Analytics für Adobe Target (A4T) (4:32) ![Übersichts-Badge](/help/main/assets/overview.png)

In diesem Video wird erläutert, wie sich [!DNL Analytics] als eine [!DNL Target]-Berichtsquelle einsetzen lässt, die die Analysen Ihres Marketing-Programms unterstützt.

* Erläuterung: Was ist A4T und wozu dient es?
* Erläuterung der Funktionsweise von A4T
* Verstehen der Voraussetzungen für die Verwendung von A4T

>[!VIDEO](https://video.tv.adobe.com/v/17384)

### Analytics-/Adobe Target-Integration (A4T) (40:33) ![Tutorial-Badge](/help/main/assets/tutorial.png)

Dieses Video ist eine Aufzeichnung von [Office Hours](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7), eine Initiative, die vom Team der Adobe-Kundenunterstützung geleitet wird.

* So richten Sie die Integration ein und überprüfen, ob sie funktioniert
* So funktioniert die Integration
* Erfahren Sie, welche Berichte Sie in Analytics am besten verwenden
* Antworten auf häufige Fragen zu A4T

[Analytics/Target-Integration (A4T) Office Hours](https://helpx.adobe.com/de/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* [Analytics für  [!DNL Target] -Implementierung](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md): Enthält Implementierungsinformationen für at.js und das Platform Web SDK.
>* [Umleitungsangebote – Häufig gestellte Fragen zu A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [Was ist das Adobe Experience Platform Web SDK?](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=de): Enthält allgemeine Informationen zum Platform Web SDK.
>* [Target-Übersicht](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html?lang=de): Enthält spezifische Informationen zu [!DNL Target] und [!DNL Platform Web SDK].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}
