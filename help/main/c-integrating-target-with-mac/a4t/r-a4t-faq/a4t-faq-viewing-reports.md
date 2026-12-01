---
keywords: FAQ; häufig gestellte Fragen; Analytics für Target; a4T; Bericht; Berichte; Berichte anzeigen; Berichterstellung; Zählmethodik; Impressionen; Besucher; Besuche; Standardmetrik; Aktivitätskonversionen; unspezifisch
description: Hier finden Sie Antworten auf Fragen, die häufig zum Anzeigen von Berichten gestellt werden, wenn Sie Analytics für [!DNL Target] (A4T) verwenden. A4T ermöglicht das Analytics-Reporting für [!DNL Target] Aktivitäten.
title: Anzeigen von Berichten – Häufig gestellte Fragen zu A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: a02eeb34-3975-424b-a046-e51f10ae1823
TQID: 'https://experienceleague.adobe.com/H1hpX9csogL5grp85Zn1HZleM9GF85W5LU-y-k9MSyc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '2641'
ht-degree: 14%
---
# Anzeigen von Berichten – Häufig gestellte Fragen zu A4T {#a4t-faq-viewing-reports}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie die Antworten auf häufig gestellte Fragen zur Anzeige von Berichten, wenn [!DNL Analytics] als Berichtsquelle für [!DNL Target] (A4T) verwendet wird, einschließlich [!DNL Analysis Workspace], Zählung und Attribution, Persistenz und [!UICONTROL automatischen Targeting]-Aktivitäten.

>[!ENDSHADEBOX]

Diese Seite beantwortet häufig gestellte Fragen zum Anzeigen von Berichten, wenn [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) verwendet wird.

## Analysis Workspace und Segmente

+++ Anzeigen der Target-Aktivitätsdaten in Analysis Workspace

Mit [!DNL Analysis Workspace] können [!DNL Target] Aktivitäten und Erlebnisse analysiert werden. Das Bedienfeld [Analytics for Target](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=de) zeigt Steigerung und Konfidenz für bis zu drei Erfolgsmetriken an. Tabellen und Visualisierungen können zur weiteren Analyse der Daten verwendet werden.

Detaillierte Informationen und Beispiele finden Sie im Tutorial zu [Analytics und Target: Best Practices für Analysen](https://express.adobe.com/page/Lo3Spm4oBOvwF/), bereitgestellt von [!UICONTROL Adobe Experience League].

+++

+++ Anwenden von Segmenten in Analysis Workspace

Segmente werden am häufigsten oben in einem Bedienfeld in der Segment-Ablagefläche verwendet. Das Segment wird auf alle Tabellen und Visualisierungen im Bedienfeld angewendet. Diese Technik ist am nützlichsten, um festzustellen, wie sich der Test auf eine Untergruppe von Personen auswirkt (z. B. wie der Test bei Personen in Großbritannien durchgeführt wird).

Ein Segment kann auch direkt in der Freiformtabelle übereinander gelegt werden. Um die Steigerungs- und Konfidenzberechnungen im A4T-Bedienfeld beizubehalten, muss das Segment über die gesamte Tabelle hinweg überlagert werden. Segmente auf Spaltenebene werden derzeit nicht im Bedienfeld unterstützt.

+++

+++ In Analysis Workspace verwendetes Attribution IQ-Modell

Wenn [!DNL Target] Aktivitätsimpressionen und -konversionen in [!DNL Analysis Workspace] verwendet werden, ist das Attribution IQ-Modell „Same Touch“ das Standardmodell, das auf die Metriken angewendet wird, um eine genaue Zählung sicherzustellen. Dieses Modell funktioniert in 99 % der Fälle gut. Diese Standardzuordnung kann jedoch in Attribution IQ überschrieben werden.

+++

+++ Nicht verwandte Erlebnisse, die zurückgegeben werden, wenn ein Treffersegment auf eine Target-Aktivität angewendet wird

Die [!DNL Target]-Variable, die an [!DNL Analytics] gesendet wird, läuft standardmäßig automatisch nach 90 Tagen ab. Dieser Gültigkeitszeitraum kann bei Bedarf von der Kundenunterstützung angepasst werden. Wenn Besuchende durch dieses Gültigkeitsfenster auf der Website navigieren, sind sie Teil vieler [!DNL Target] Aktivitäten, die alle in der Dimension erfasst werden.

Wenn ein Segment angewendet wird, damit eine Aktivität in einem Treffer vorhanden ist, werden alle Erlebnisse zurückgegeben, die Teil dieser Aktivität sind, *plus* alle anderen Erlebnisse, die in diesem Treffer bestehen bleiben.

+++

+++ Tracking von Aktivitätsimpressionen in Analysis Workspace

Aktivitätsimpressionen werden in [!DNL Analysis Workspace] genau gezählt, wenn dasselbe Touch-Attributionsmodell angewendet wird.

1. Klicken Sie in der Benutzeroberfläche von [!DNL Target] auf **[!UICONTROL In Analytics anzeigen]**.

1. Fügen Sie die Spalte **[!UICONTROL Aktivitätsimpressionen]** zum Bericht [[!DNL Analytics Workspace]](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/home.html?lang=de){target=_blank} hinzu.

1. Klicken Sie in der Spalte **[!UICONTROL Aktivitätsimpressionen]** auf das Symbol **[!UICONTROL Zahnrad]**.

1. Klicken Sie auf **[!UICONTROL Nicht-standardmäßiges Attributionsmodell verwenden]**.

1. Wählen Sie **[!UICONTROL Gleiches Kontaktmodell]** > **[!UICONTROL Anwenden]**.

+++

## Zählung und Attribution

+++ Normalisierungsmetrik (Zählmethodik): Besucher, Besuche oder Aktivitätsimpressionen

Es gibt mehrere Optionen zum Normalisieren von Metriken in A4T-Berichten. Diese Metrik, auch als Zählmethodik bezeichnet, wird zum Nenner der Aufstiegsberechnung. Sie wirkt sich auch darauf aus, wie die Daten aggregiert werden, bevor die Konfidenzberechnung angewendet wird.

* ***Unique Visitors*** werden einmal inkrementiert, wenn sich ein Benutzer zum ersten Mal für eine Aktivität qualifiziert.
* ***Besuche*** werden für jede Sitzung inkrementiert, sobald ein Benutzer (Unique Visitor) in eine Aktivität eintritt, auch wenn die Aktivität bei nachfolgenden Besuchen nicht angezeigt wird.
* ***Aktivitätsimpressionen*** erhöhen sich bei jeder Bereitstellung von Aktivitätsinhalten. (Gemessen durch [!DNL Target].)

Wenn ein Besucher eine Seite anzeigt, die eine Aktivität enthält, wird eine Variable für diesen Besucher festgelegt, die den Namen der Aktivität enthält.

Beachten Sie Folgendes:

* Trigger mit den vorherigen Metriken, wenn sich ein Benutzer für eine Aktivität qualifiziert und Inhalte von [!DNL Target] zurückgegeben werden. Das bedeutet nicht zwingend, dass der Benutzer das Angebot gesehen hat. Wenn sich ein Aktivitätserlebnis unterhalb des Falzes befindet und der/die Benutzende die Seite nicht nach unten scrollt, wurde das Angebot von [!DNL Target] bereitgestellt, der/die Benutzende konnte es jedoch nicht sehen.
* **[!UICONTROL Aktivitätsimpressionen]** (gemessen durch [!DNL Target]) und **[!UICONTROL Instanzen]** (gemessen durch [!DNL Analytics]) sind gleich, es sei denn, es gibt mehrere Mbox-Aufrufe auf derselben Seite in derselben Aktivität. Dadurch werden mehrere Aktivitätsimpressionen gezählt, jedoch nur eine einzige Instanz.

Weitere Informationen finden Sie unter [Einrichten von A4T-Berichten in Analysis Workspace für automatische Targeting-Aktivitäten](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=de) in *Adobe Target-Tutorials*.

+++

+++ Aktivitätsimpressionen und Aktivitätskonversionen sind in Analysis Workspace höher als in Reports &amp; Analytics

[!DNL Reports & Analytics] wendet auf „Aktivitätsimpressionen“ und „Aktivitätskonversionen“ ein Attributionsmodell für denselben Kontakt an, während [!DNL Analysis Workspace] die Rohmetriken anzeigt, die aufgrund der Persistenz der Dimension [!DNL Target] überhöht erscheinen können.

Um genaue **[!UICONTROL Aktivitätsimpressionen]** und **[!UICONTROL Aktivitätskonversionen]** in [!DNL Analysis Workspace] auszuwerten, stellen Sie sicher, dass auf beide Metriken das Attributionsmodell **[!UICONTROL Gleicher Kontakt]** angewendet wurde. Modelle können angewendet werden, indem Sie auf das Zahnrad für die Spalteneinstellungen klicken, **[!UICONTROL Nicht standardmäßige Attributionsmodelle]** aktivieren und dann **[!UICONTROL Gleiche Berührung]** auswählen. Weitere Informationen zur Attribution finden Sie unter [Übersicht über Attribution IQ](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/attribution.html?lang=de) im *Handbuch der Analytics-Tools*.

+++

+++ Bedeutung von „Aktivitätskonversionen“ bei Auswahl einer Analytics-Metrik während der Einrichtung der Aktivität

„Aktivitätskonversionen“ sind leer, wenn eine [!DNL Analytics]-Metrik als Konversionsmetrik für die Aktivität ausgewählt wurde.

+++

+++ Verschiedene Unique Visitors -Zahlen in Analytics und A4T

Wenn ein A/B-Test ausgeführt wird, bei dem mithilfe des t-Tests[&#128279;](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} von Welch (die Konfidenzmetrik) ein Gewinner des Tests ausgewählt wird, wird davon ausgegangen, dass es einen festen Zeitrahmen gibt. Der Test ist nur dann statistisch gültig, wenn dieser feste Stichprobenumfang beobachtet wird.

Die Metrik **[!UICONTROL Unique Visitors]** unterscheidet sich in [!DNL Analytics] und [!DNL Target] nur dann, wenn ein Zeitraum angezeigt wird, der kürzer ist als der tatsächliche Test. Wenn die Stichprobengröße nicht erreicht wurde, ist der Test nicht so zuverlässig. Weitere Informationen finden Sie unter [Wie führe ich keinen A/B-Test durch](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) auf der [Website von Evan Miller](https://www.evanmiller.org/index.html).

Die Metrik **[!UICONTROL Unique Visitors]** zeigt die Anzahl der Personen an, die dem Test ausgesetzt waren und die Website während des angegebenen Zeitraums besucht haben. Diese Personen sind Teil des Tests und sollten gezählt werden. Um nur die Anzahl der Personen anzuzeigen, die während einer einzelnen Woche exponiert waren, erstellen Sie ein Segment von Besuchern, die einen Aktivitätsimpression hatten, und wenden Sie es auf den Bericht an.

Die Dauer, die die Variable [!DNL Target] beibehalten wird, kann auf eine Sitzung verkürzt werden. Dies ist jedoch problematisch bei Tests, bei denen das Konversionsereignis nicht mit der gleichen Wahrscheinlichkeit innerhalb derselben Sitzung eintritt.

+++

+++ Derselbe Besucher wird in mehreren Erlebnissen in Analytics gezählt

Ein und derselbe Besucher kann in [!DNL Analytics] aus folgenden Gründen in mehreren Erlebnissen gezählt werden:

* Das Profil [!DNL Target] ist abgelaufen, aber das Cookie [!DNL Analytics] ist noch vorhanden. In diesem Fall bewertet [!DNL Target] den Benutzer neu, aber [!DNL Analytics] betrachtet den Besucher als dieselbe Person.
* Wenn der Besucher `mbox3rdPartyId` verwendet und der anonyme Besucher mit dem ID-Profil des Drittanbieters zusammengeführt wird, kann [!DNL Target] den Besucher in ein anderes Erlebnis versetzen, das der Drittanbieter-ID entspricht. Weitere Informationen finden Sie unter [Echtzeit-Profilsynchronisierung für mbox3rdPartyID](/help/main/c-target/c-visitor-profile/3rd-party-id.md#concept_BF4113593F614987B1D3E359AE1C5732).
* [!DNL Analytics] kann verschiedene Geräte verfolgen, da derselbe Besucher diese Geräte auf andere Weise verfolgt als [!DNL Target]: Die Einrichtung der Drittanbieter-ID in [!DNL Target] unterscheidet sich von der in [!DNL Analytics].

+++

## Nicht spezifizierte Daten und Persistenz

+++ „Nicht angegeben“ in den Analytics-Berichten

In anderen Berichten bedeutet „unspecified“, dass Daten keine Classification-Regel erfüllten, in A4T sollte dies jedoch nie passieren. Wenn „Unspecified“ angezeigt wird, wurde der Klassifizierungs-Service noch nicht ausgeführt. Es dauert in der Regel zwischen 24 und 72 Stunden, bis Aktivitätsdaten in den Berichten angezeigt werden. Obwohl die Aktivitäten erst zu diesem Zeitpunkt in diesem Bericht angezeigt werden, werden alle mit diesen Aktivitäten verknüpften Besucherdaten erfasst und angezeigt, wenn die Klassifizierung abgeschlossen ist.

Nach dem Classification-Zeitraum werden Daten ca. eine Stunde nach Erfassung auf der Site in diesen Berichten angezeigt. Alle Metriken, Segmente und Werte in den Berichten stammen aus der Report Suite, die beim Einrichten der Aktivität ausgewählt wurde.

Wenn die Aktivität klassifiziert wurde und eine Zeile „Unspecified“ im Bericht weiterhin angezeigt wird, stellen Sie sicher, dass der Bericht keine Nicht-[!DNL Target]-Metrik zum Anzeigen der Daten verwendet. Sofern der Bericht keine [!DNL Target]-spezifische Metrik verwendet, enthält diese Zeile „Unspecified“ Ereignisse für Aufrufe, die nicht mit [!DNL Target] verknüpft sind. Diese Zeile enthält keine [!DNL Target]-zugehörigen Informationen (z. B. Besucher, Besuche oder Impressionen).

+++

+++ Zielmetriken werden an Analytics gesendet, nachdem die Aktivität deaktiviert wurde

Die [!DNL Target]-Variable, die an [!DNL Analytics] gesendet wird, läuft standardmäßig automatisch nach 90 Tagen ab. Dieser Gültigkeitszeitraum kann bei Bedarf von der Kundenunterstützung angepasst werden. Diese Einstellung gilt für alle Aktivitäten, daher sollte sie nicht nur für einen Fall angepasst werden.

[!DNL Target] Variablen können nach Ablauf des Zeitraums an [!DNL Analytics] gesendet werden, da der Ablauf 90 Tage beträgt, jedoch nur, wenn dieser Benutzer nie eine andere A4T-aktivierte [!DNL Target]-Aktivität sieht. Wenn ein Benutzer am 45. Tag zur Site zurückkehrt und eine andere Aktivität ansieht, wird der gesamte Zähler für den A4T-eVar-Wert wieder auf 90 Tage zurückgesetzt. Das bedeutet, dass die erste Kampagne ab Tag 1 jetzt bis zu 45 + 90 = 135 Tage bestehen bleiben kann. Wenn der/die Benutzende immer wieder zurückkehrt, können Metriken aus viel älteren Aktivitäten im Reporting angezeigt werden. Wenn Benutzer Cookies löschen und nicht zur Website zurückkehren, sinken die Zahlen in dieser Aktivität, sie können jedoch weiterhin angezeigt werden.

Das bedeutet, dass bei -Aktivitäten bis zu 90 Tage nach dem Ende der Aktivität weiterhin Seitenansichten, Besuche usw. für Besuchende angezeigt werden, die Teil der Aktivität wurden, während sie aktiv war. Die Metrik **[!UICONTROL Aktivitätsimpressionen]** sollte jedoch nach dem Ende der Aktivität keine Impressionen anzeigen.

Dies ist ein normales und erwartetes Verhalten. Die A4T-Variable funktioniert wie jede andere eVar: Der Wert wird mit dem Benutzer verknüpft, bis der Ablaufzeitraum (90 Tage) erreicht ist. Wenn eine Aktivität also nur zwei Wochen lang aktiv ist, wird der Wert mindestens über die nächsten 90 Tage mit dem Benutzer verknüpft.

Es empfiehlt sich, Berichte für diese Aktivität nur für den Zeitraum anzuzeigen, in dem sie aktiv war. Die Datumsangaben werden standardmäßig korrekt festgelegt, wenn die Aktivität in [!DNL Analytics] angezeigt wird. Sofern das Datum nicht manuell verlängert wurde, sollte dies aus Sicht des Reportings kein Problem darstellen.

Nehmen wir als Beispiel an, dass die A4T-Variable nach 90 Tagen abläuft und der Test vom 1. Januar bis zum 15. Januar aktiv ist.

Am 1. Januar besucht der Benutzer die Seite, sieht einmal die Aktivität XYZ und hat danach fünf weitere Seitenansichten. In den nächsten zwei Wochen kehrt der Benutzer nicht zur Seite zurück. Die Daten für diesen Benutzer sehen wie folgt aus:

| Aktivitätsname | Instanzen (Impressionen) | Seitenansichten | Besuche | Unique Visitors |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 5 | 1 | 1 |

Der/die Benutzende kehrt am 1. Februar zurück, zeigt fünf weitere Seiten an und führt nicht zu weiteren [!DNL Target] Aktivitäten, und die ursprüngliche Aktivität ist nicht mehr aktiv. Auch wenn die Aktivität nicht mehr aktiv ist, wird der Benutzer wegen der eVar-Persistenz jedoch weiterhin verfolgt. Die Daten sehen anschließend wie folgt aus:

| Aktivitätsname | Instanzen (Impressionen) | Seitenansichten | Besuche | Unique Visitors |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 10 | 2 | 1 |

Der Benutzer kehrt am 1. März zurück und sieht die neue Aktivität ABC. Er sieht außerdem fünf Seiten. Aktivität XYZ folgt dem Benutzer noch durch die Persistenz, und dieser Benutzer hat dann ABC festgelegt, sodass zwei Zeilenelemente im Bericht angezeigt werden:

| Aktivitätsname | Instanzen (Impressionen) | Seitenansichten | Besuche | Unique Visitors |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 15 | 3 | 1 |
| ABC | 1 | 5 | 1 | 1 |

Der Benutzer kehrt am 1. April zurück, betrachtet fünf weitere Seiten und tätigt einen Kauf. Der 90-tägige Ablauf dieses ersten eVar-Werts wird am 1. April zurückgesetzt, was sich in den Berichten widerspiegelt. Alle [!DNL Target] Aktivitäten, die der/die Benutzende sieht, erhalten die Gutschrift für die Konversion, aber die Gesamtzahl der Konversionen wird dedupliziert:

| Aktivitätsname | Instanzen (Impressionen) | Seitenansichten | Besuche | Unique Visitors | Bestellungen |
|--- |--- |--- |--- |--- |--- |
| XYZ | 1 | 20 | 4 | 1 | 1 |
| ABC | 1 | 10 | 2 | 1 | 1 |
| Gesamt | 2 | 20 | 3 | 1 | 1 |

Beide Erlebnisse wurden vor der Konversion gesehen, sodass sie beide für die Bestellung „angerechnet“ werden. Allerdings fand nur eine Bestellung im System statt, und die Summe spiegelt dies wider. Bei der Berichterstellung für [!DNL Target] wird eine [!DNL Target]-Aktivität nicht mit einer anderen Aktivität abgeglichen, um festzustellen, welche Aktivität erfolgreicher ist. Daher ist es nicht wichtig, dass alle Aktivitäten, die der Benutzer gesehen hat, gutgeschrieben wurden. Die Ergebnisse von zwei Elementen innerhalb der einzelnen Aktivität werden verglichen. Es ist für einen Benutzer nicht möglich, unterschiedliche Erlebnisse in derselben Aktivität zu sehen, daher ist eine Kreuzkontamination des Bestellguthabens kein Problem.

Weitere Informationen finden Sie unter [Konversionsvariablen (eVar)](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/conversion-var-admin.html?lang=de) im *Analytics-Administratorhandbuch*.

+++

+++ Weitere Impressionen nach Deaktivierung der Aktivität

Eine Impressionsquelle im Bericht zu einer A4T-Aktivität nach der Deaktivierung kann Traffic im QA-Modus sein. [!DNL Target] protokolliert normalerweise keine Ereignisse für eine deaktivierte Aktivität, aber [!DNL Analytics] kann nicht wissen, ob Impressionen aus dem QA-Modus stammen. Wenn der Aktivitätsbericht [!DNL Target] von [!DNL Analytics] abgerufen wird, werden diese Impressionen angezeigt. Dies funktioniert wie vorgesehen, da Kundinnen und Kunden eine Möglichkeit benötigen, A4T-Berichte mit dem QA-Modus zu überprüfen, selbst wenn die Aktivität nicht aktiv ist.

+++

## Aktivitätseinstellungen und Report Suites

+++ Erweiterte Einstellungen für Zielmetriken nicht zugänglich

Für Aktivitäten, die [!DNL Analytics] als Berichtsquelle (A4T) verwenden, verwendet die Zielmetrik die Einstellungen **[!UICONTROL Anzahl erhöhen und Benutzer in Aktivität behalten]** und **[!UICONTROL Bei jeder Impression]**. Diese Einstellungen sind *nicht* konfigurierbar.

Weitere Informationen finden Sie unter „Erweiterte Einstellungen für Zielmetriken nicht zugänglich“ in [Metrikdefinitionen - Häufig gestellte Fragen zu A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

+++ Virtual Report Suites

Obwohl Virtual Report Suites nicht in der Liste **[!UICONTROL Report Suite]** enthalten sind, haben alle A4T-Daten, die für eine Report Suite freigegeben wurden und mit einer Virtual Report Suite in [!DNL Analytics] verknüpft sind, Zugriff auf diese Daten. Beachten Sie, dass eine aus einer Virtual Report Suite erstellte Zielgruppe nicht für [!DNL Target] freigegeben werden kann.

+++

+++ Ändern des Traffic-Zuordnungsprozentsatzes nach Aktivierung der Aktivität

Das Ändern des Prozentsatzes der Traffic-Zuordnung in einer Aktivität nach der Aktivierung kann zu inkonsistenten Berichten in [!DNL Analytics] führen, da sich die Änderung nur auf neue Besucher auswirkt. Wiederkehrende Besucher sind nicht betroffen.

Es empfiehlt sich, die vorhandene Aktivität zu beenden und dann eine neue Aktivität zu erstellen, anstatt den Prozentsatz nach der Aktivierung zu ändern. Das Reporting für die neue Aktivität beginnt mit neuen Besuchern, und die Daten der wiederkehrenden Besucher führen nicht zu inkonsistenten Berichten.

+++

## Automatisches Targeting

+++ Zählen von Besuchen und Zuweisen von Konversionsgutschriften in einer automatischen Targeting-Aktivität, die A4T verwendet

Wenn sich ein Besucher für eine A4T-Aktivität qualifiziert, Inhalte darin anzeigt oder in einer solchen konvertiert, sendet [!DNL Target] Ereignisdaten an [!DNL Analytics]. Mit diesen Ereignisdaten können [!DNL Analytics] Konversionsereignisse und andere Clickstream-Ereignisse, die auf der Seite auftreten, den entsprechenden [!DNL Target] Aktivitäten und Erlebnissen zuordnen.

Beachten Sie beim Anzeigen von [!DNL Analytics] Berichten die folgenden Punkte:

* Als Best Practice sollte das Reporting-Fenster im Allgemeinen am Startdatum der Aktivität beginnen.
* Wenn eine Konversion außerhalb des Berichtsfensters stattfindet, ist die Konversion in [!DNL Analytics] nicht sichtbar.
* Im „Targeting“-Teil des Traffics für [!UICONTROL Aktivitäten vom Typ Automatisches Targeting] werden Besuchenden möglicherweise von Sitzung zu Sitzung unterschiedliche Erlebnisse angezeigt. Beispielsweise könnte sich das Profil oder der Kontext eines Besuchers geändert haben, und die Algorithmen für maschinelles Lernen von [!DNL Target] entscheiden, dass der Besucher mit höherer Wahrscheinlichkeit eine Konversion in ein neues Erlebnis durchführen wird. Wenn Besucher von Erlebnis zu Erlebnis wechseln, erhöht sich die Besuchsanzahl für jedes angezeigte Erlebnis. Dies unterscheidet sich von regulären A/B-Testaktivitäten, bei denen die Erlebnisse besuchsübergreifend für einen Besucher haften bleiben.
* Wenn ein Besucher über Besuche hinweg mehrere Erlebnisse sieht, wird jede Konversion immer dem letzten Erlebnis zugeordnet, das der Besucher gesehen hat. Wie bereits erwähnt, erhöht sich die Besuchsanzahl für jedes Erlebnis, das der Besucher gesehen hat. Dadurch können die Konversionsraten pro Erlebnis beim Anzeigen von Erlebnissen unter der Dimension **[!UICONTROL Zielgruppe]** in [!DNL Adobe Analytics] Berichten künstlich gesenkt werden.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-viewing-reports.md}}
