---
keywords: a4t;Analytics;Analytics for Target;Analytics-Berichtsquelle;Adobe Analytics als Berichtsquelle für Target;at.js;Adobe Experience Platform Web SDK;Platform Web SDK;Plattform-SDK
description: Verwenden Sie [!DNL Analytics] für [!DNL Target] (A4T), um Aktivitäten basierend auf [!DNL Analytics] Konversionsmetriken und Zielgruppensegmenten zu erstellen, und untersuchen Sie die Ergebnisse mithilfe von [!DNL Analytics] Berichten.
title: Erste Schritte mit A4T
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1113'
ht-degree: 17%
---
# Erste Schritte mit A4T {#get-started-a4t}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, was [!DNL Analytics for Target] (A4T) ist, was sie in die Aktivitätsberichterstattung einbringt, welche Aktivitätstypen sie unterstützen und wie A4T-Berichte in [!DNL Target] angezeigt werden.

>[!ENDSHADEBOX]

[!DNL Adobe Analytics for Target] (A4T) ist eine lösungsübergreifende Integration, die es [!DNL Target] Aktivitäten ermöglicht, sich auf [!DNL Analytics] Konversionsmetriken und Zielgruppensegmente zu verlassen, und die die Überprüfung der Ergebnisse in [!DNL Analytics] Berichten ermöglicht. Wenn [!DNL Analytics] die Berichtsquelle einer Aktivität ist, hängen das Reporting und die Segmentierung dieser Aktivität vollständig von der Datenerfassung von [!DNL Analytics] ab.

## Überblick {#section_92B66069210C40DBA937790E8CC596CF}

Die [!DNL Analytics for Target]-Integration zwischen [!DNL Analytics] und [!DNL Target] bietet Analyse- und zeitsparende Tools für ein Optimierungsprogramm.

Die Verwendung von [!DNL Analytics]-Daten in [!DNL Target] bietet drei grundlegende Vorteile:

* Marketing-Experten können [!DNL Analytics] Erfolgsmetriken oder Berichterstellungssegmente jederzeit auf [!DNL Target] Aktivitätsberichte anwenden. Daher muss nicht alles angegeben werden, bevor die Aktivität ausgeführt wird.
* Eine einzige Datenquelle entfernt die Varianz, die auftritt, wenn Daten in zwei separaten Systemen erfasst werden.
* Die vorhandene Implementierung [!DNL Analytics] erfasst alle erforderlichen Daten, sodass Mboxes nicht nur auf Seiten implementiert werden müssen, um Daten für Berichte zu erfassen.

Alle [!DNL Analytics] Metriken, einschließlich benutzerdefinierter und berechneter Metriken, sind in [!DNL Target] und im Bericht **[!UICONTROL Target-Aktivitäten]** in [!DNL Analytics] verfügbar. Die einzige Ausnahme sind die berechneten Metriken für **[!UICONTROL Steigerung und Konfidenz]**, die nicht unterstützt werden. Jedes in [!DNL Analytics] verfügbare Segment kann auch in beiden Lösungen angewendet werden. Eine Metrik oder eine Zielgruppe kann auf den Bericht in [!DNL Target] angewendet werden, nachdem die Aktivität gestartet wurde oder sogar nachdem sie abgeschlossen ist.

Nach Ablauf des Classification-Zeitraums werden Daten etwa eine Stunde nach Erfassung auf der Website in diesen Berichten angezeigt. Alle Metriken, Segmente und Werte in den Berichten stammen aus der Report Suite, die beim Einrichten der Aktivität ausgewählt wurde.

Die Implementierung von A4T mit at.js und [!DNL Adobe Experience Platform Web SDK] wird in [Analytics für [!DNL Target] Implementierung](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md) beschrieben.

## Zu beachten {#a4t-considerations}

Überprüfen Sie die folgenden Punkte, bevor Sie A4T als Berichtsquelle einer -Aktivität verwenden:

* Die Verwendung von [!DNL Analytics] als Berichtsquelle für [!DNL Target] erfordert, dass sowohl der Benutzer als auch das Unternehmen Zugriff auf [!DNL Analytics] und [!DNL Target] haben. Um eine dieser Lösungen zu erhalten, [wenden Sie sich an den Kundenbetreuer](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).
* Die Berichtsquelle wird für jede Aktivität festgelegt. [!DNL Target] erfasst weiterhin Daten für das Reporting, sodass [!DNL Target] Daten verfügbar bleiben, wenn eine Aktivität auf Daten basiert, die von [!DNL Target] erfasst wurden.
* Jede Aktivität verwendet eine einzige Berichtsquelle. Daten können nicht für dieselbe Aktivität aus beiden Quellen erfasst werden.
* Bei A4T sind alle Erfolgsmetriken, die für eine Aktivität verfügbar sind, [!DNL Analytics] Metriken. Bei at.js kann die Zielmetrik jedoch auf einem Mbox-Aufruf basieren. Beispielsweise können die nativen Clicktracking-Funktionen von [!DNL Target] mit A4T verwendet werden, sodass kein [!DNL Analytics]-Clicktracking-Code implementiert werden muss.
* In der Benutzeroberfläche von [!DNL Target] zeigt das Reporting für eine A4T-Aktivität [!DNL Analytics] Daten an. Die Metrik **[!UICONTROL Besucher]** ist beispielsweise die Metrik [!DNL Analytics] **[!UICONTROL Besucher]**, nicht die Metrik [!DNL Target] **[!UICONTROL Besucher]**, die jetzt **[!UICONTROL Eintritte]** heißt. Dieser Unterschied ist am signifikantesten für die grundlegenden Traffic-Metriken (**[!UICONTROL Besucher]**, **[!UICONTROL Besuche]**, **[!UICONTROL Seitenansichten]**) und für Konversionsmetriken.
* Vorhandene [!DNL Target]-Aktivitäten verwenden weiterhin die [!DNL Target]-Datenerfassung, und die Aktivierung von A4T hat keine Auswirkungen auf sie.
* Eine Aktivität kann nur eine einzige Mbox-basierte Metrik mit A4T verwenden.
* Bei einem Server-zu-Server-Aufruf von [!DNL Target] an [!DNL Analytics] werden die Aktivitäts- und Erlebnisinformationen an [!DNL Analytics] gesendet. Die Integration fügt keine Server-Aufrufe für [!DNL Target] oder [!DNL Analytics] hinzu.

  In einigen Situationen schlägt die Klassifizierung von [!DNL Target] in [!DNL Analytics] fehl, sodass Aktivitäten keine Daten in [!DNL Analytics] anzeigen. Informationen zur Fehlerbehebung finden Sie unter [Fehlerbehebung bei der Analytics- und Target-Integration (A4T)](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md). Für weitere Unterstützung, [wenden Sie sich an die Kundenunterstützung](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).

## Unterstützte Aktivitätstypen {#section_F487896214BF4803AF78C552EF1669AA}

In der folgenden Tabelle sind die Aktivitätstypen aufgeführt, die A4T mit [!DNL Adobe Experience Platform Web SDK] oder „at.js“ unterstützen:

| Aktivitätstyp | A4T-kompatibel | Hinweise |
|--- |--- |--- |
| [A/B-Aktivität mit manueller Traffic-Aufteilung](/help/main/c-activities/t-test-ab/test-ab.md) | Ja |  |
| [A/B-Aktivität mit automatisierter Zuordnung](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Ja | Siehe [A4T-Unterstützung für automatische Zuordnungs- und automatische Targeting-Aktivitäten](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md) |
| [A/B-Aktivität mit automatischem Targeting](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Ja | A4T-Unterstützung für automatische Targeting-Aktivitäten ist sowohl für [!DNL Platform Web SDK] als auch für at.js verfügbar. |
| [Erlebnis-Targeting (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Ja |  |
| [Multivarianz-Tests (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Ja | Der Bericht **[!UICONTROL Elementbeitrag]** erfordert eine mbox-basierte Zielmetrik. Der Bericht **[!UICONTROL Elementbeitrag]** unterstützt derzeit keine [!DNL Analytics] Metriken. |
| [AP-Aktivität (Automated Personalization)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Nein |  |
| [Recommendations-Aktivität](/help/main/c-recommendations/recommendations.md) | Ja |  |
| [Jede Aktivität mit einem Umleitungsangebot](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md) | Ja |  |

Nicht alle Aktivitätstypen unterstützen A4T noch. Behalten Sie also die wichtigen Konversions-Mboxes bei oder implementieren Sie sie, z. B. die `orderConfirmPage`-Mbox.

## Beispiele für A4T-Berichte {#section_F0A43A1CB2F04E8282B909E4D7034361}

A4T-Berichte sind in [!DNL Target] verfügbar und können auch in [!DNL Analytics] geöffnet werden.

Um A4T-Berichte in [!DNL Target] anzuzeigen, klicken Sie auf **[!UICONTROL Aktivitäten]**, dann auf eine Aktivität, die [!DNL Analytics] als Berichtsquelle verwendet, und anschließend auf die Registerkarte **[!UICONTROL Berichte]**.

>[!NOTE]
>
>In der Dropdown-Liste **[!UICONTROL Reporting-Source]** oben auf der Seite **[!UICONTROL Aktivitäten]** werden nur die Aktivitäten angezeigt, die A4T verwenden.

Um zwischen der **[!UICONTROL Tabellenansicht]** und der **[!UICONTROL Diagrammansicht]** des Berichts zu wechseln, klicken Sie auf das entsprechende Symbol oben rechts im Bericht.

Die folgende Abbildung zeigt die **[!UICONTROL Diagrammansicht]** eines A4T-Berichts, wobei in der Dropdown-Liste **[!UICONTROL Berichtsmetrik]** die verfügbaren [!DNL Analytics] Zielmetriken angezeigt werden:

![Diagrammansicht eines A4T-Berichts mit geöffneter Dropdown-Liste Berichtsmetrik in der Liste der Analytics-Zielmetriken](assets/a4t_report_graph2.png)

Die folgende Abbildung zeigt die **[!UICONTROL Tabellenansicht]** eines A4T-Berichts:

![Tabellenansicht eines A4T-Berichts mit den Spalten „Unique Visitors“, „Konversionsrate“, „Steigerung“ und „Konfidenz“ für jedes Erlebnis](assets/a4t_report_graph1.png)

Um den Bericht in [!DNL Analytics] statt in [!DNL Target] anzuzeigen, klicken Sie oben im Bericht auf **[!UICONTROL In Analytics anzeigen]**.

## Tutorial zu Best Practices für Analysen {#section_3438E6E77A464424B717A4FD333B84B2}

Das von [!DNL Adobe Experience League] bereitgestellte Tutorial [Analytics und Target: Best Practices für Analysen](https://express.adobe.com/page/Lo3Spm4oBOvwF/) behandelt die Analyse von A4T-Daten.

## Schulungsvideos

Die folgenden Videos enthalten weitere Informationen zu den Konzepten auf dieser Seite.

### Analytics für Adobe Target (A4T) (4:32) ![Übersichts-Badge](/help/main/assets/overview.png)

In diesem Video wird erläutert, wie [!DNL Analytics] als Berichtsquelle in [!DNL Target] verwendet wird, um die Analyse des Optimierungsprogramms zu fördern. Sie umfasst:

* Was ist A4T und warum wird es verwendet?
* Funktionsweise von A4T
* Die Voraussetzungen von A4T

>[!VIDEO](https://video.tv.adobe.com/v/17384)

### Analytics-/Adobe Target-Integration (A4T) (40:33) ![Tutorial-Badge](/help/main/assets/tutorial.png)

Dieses Video ist eine Aufzeichnung von &quot;[Office Hours](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7)&quot;, einer Initiative, die vom Team der Adobe-Kundenunterstützung geleitet wird. Sie umfasst:

* Einrichten der Integration und Überprüfen ihrer Funktionsweise
* So funktioniert die Integration
* Die idealen Berichte für Analytics
* Antworten auf häufige Fragen zu A4T

[Analytics/Target-Integration (A4T) Office Hours](https://helpx.adobe.com/de/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* [Analytics für  [!DNL Target] -Implementierung](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md): Enthält Implementierungsinformationen für at.js und das Platform Web SDK.
>* [Umleitungsangebote – Häufig gestellte Fragen zu A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [Was ist das Adobe Experience Platform Web SDK?](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=de): Enthält allgemeine Informationen zum Platform Web SDK.
>* [Target-Übersicht](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html?lang=de): Enthält spezifische Informationen zu [!DNL Target] und [!DNL Platform Web SDK].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}
