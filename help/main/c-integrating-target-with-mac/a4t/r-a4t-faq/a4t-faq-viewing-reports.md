---
keywords: FAQ; häufig gestellte Fragen; Analytics für Target; a4T; Bericht; Berichte; Berichte anzeigen; Berichterstellung; Zählmethodik; Impressionen; Besucher; Besuche; Standardmetrik; Aktivitätskonversionen; unspezifisch
description: Hier finden Sie Antworten auf Fragen, die häufig zum Anzeigen von Berichten gestellt werden, wenn Sie Analytics für [!DNL Target] (A4T) verwenden. Mit A4T können Sie Analytics-Berichte für [!DNL Target] Aktivitäten verwenden.
title: Hier finden Sie Antworten auf Fragen zur Anzeige von Berichten mit A4T?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '2716'
ht-degree: 26%
---
# Anzeigen von Berichten – Häufig gestellte Fragen zu A4T

Dieses Thema enthält Antworten auf Fragen, die häufig zum Anzeigen von Berichten gestellt werden, wenn [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) verwendet wird.

## Kann ich meine [!DNL Target]-Aktivitätsdaten in [!DNL Analysis Workspace] anzeigen? {#workspace}

+++Antwort
Sie können [!DNL Analysis Workspace] verwenden, um Ihre [!DNL Target] Aktivitäten und Erlebnisse zu analysieren. Im Bedienfeld [Analytics for Target](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=de) können Sie Steigerung und Konfidenz für bis zu drei Erfolgsmetriken anzeigen. Mithilfe von Tabellen und Visualisierungen können Sie auch tiefer gehen.

Detaillierte Informationen und Beispiele finden Sie im Tutorial zu [Analytics und Target: Best Practices für Analysen](https://spark.adobe.com/page/Lo3Spm4oBOvwF/), bereitgestellt von [!UICONTROL Adobe Experience League].

+++

## Wo können Segmente in [!DNL Analysis Workspace] angewendet werden? {#segmentation}

+++Antwort
Segmente werden am häufigsten am oberen Rand eines Bedienfelds in der Segment-Ablagefläche verwendet. Das Segment wird auf alle Tabellen und Visualisierungen im Bedienfeld angewendet. Diese Technik ist am nützlichsten, um festzustellen, wie sich der Test auf eine Untergruppe von Personen auswirkt (wie hat beispielsweise dieser Test bei Personen in Großbritannien funktioniert).

Ein Segment kann auch direkt in der Freiformtabelle überlagert werden. Beachten Sie jedoch, dass Sie es über die gesamte Tabelle hinweg überlagern müssen, um die Berechnungen für Steigerung und Konfidenz im A4T-Bedienfeld beizubehalten. Segmente auf Spaltenebene werden derzeit nicht im Bedienfeld unterstützt.

+++

## Welches Attribution IQ-Modell wird in [!DNL Analysis Workspace] verwendet?

+++Antwort
Bei Verwendung von [!DNL Target] Aktivitätsimpressionen und Konversionen in [!DNL Analysis Workspace] ist das Attribution IQ-Modell „Same Touch“ das Standardmodell, das auf die Metriken angewendet wird, um eine genaue Zählung sicherzustellen. Dieses Modell funktioniert in 99 % der Fälle gut. Sie können diese Standardzuordnung jedoch in Attribution IQ überschreiben.

+++

## Warum werden nicht verwandte Erlebnisse zurückgegeben, wenn ich ein Treffersegment für eine bestimmte [!DNL Target]-Aktivität anwende? {#activity-segmentation}

+++Antwort
Die [!DNL Target]-Variable, die an [!DNL Analytics] gesendet wird, läuft standardmäßig automatisch nach 90 Tagen ab. (Hinweis: Dieser Gültigkeitszeitraum kann bei Bedarf von der Kundenunterstützung angepasst werden.) Wenn Besuchende durch dieses Gültigkeitsfenster auf der Website navigieren, sind sie Teil vieler [!DNL Target] Aktivitäten, die alle in der Dimension erfasst werden.

Wenn Sie ein Segment für eine Aktivität erstellen, damit sie in einem Treffer vorhanden ist, erhalten Sie alle Erlebnisse, die Teil dieser Aktivität sind *plus* alle anderen Erlebnisse, die in diesem Treffer persistent sind.

+++

## Warum kann ich beim Konfigurieren meiner [!UICONTROL Zielmetriken] nicht auf die [!UICONTROL erweiterten Einstellungen] zugreifen?

+++Antwort
Für Aktivitäten, die [!DNL Analytics] als Berichtsquelle (A4T) verwenden, verwendet die Zielmetrik die Einstellungen &quot;[!UICONTROL Anzahl erhöhen und Benutzer in Aktivität behalten]&quot; und &quot;[!UICONTROL Bei jeder Impression]&quot;. Diese Einstellungen sind *nicht* konfigurierbar.

Weitere Informationen finden Sie unter „Warum kann ich bei der Konfiguration meiner Zielmetriken nicht auf die erweiterten Einstellungen zugreifen?“. in [Metrikdefinitionen - Häufig gestellte Fragen zu A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

## Sollte ich Besucher, Besuche oder Aktivitätsimpressionen als Normalisierungsmetrik verwenden (d. h. Zählmethodik)? {#metrics}

+++Antwort
Es gibt mehrere Optionen zum Normalisieren von Metriken in A4T-Berichten. Diese Metrik, auch als Zählmethodik bezeichnet, wird zum Nenner der Aufstiegsberechnung. Sie wirkt sich auch darauf aus, wie die Daten aggregiert werden, bevor die Konfidenzberechnung angewendet wird.

* ***Unique Visitors*** werden einmal inkrementiert, wenn sich ein Benutzer zum ersten Mal für eine Aktivität qualifiziert.
* ***Besuche*** werden für jede Sitzung inkrementiert, sobald ein Benutzer (Unique Visitor) in eine Aktivität eintritt, auch wenn die Aktivität bei nachfolgenden Besuchen nicht angezeigt wird.
* ***Aktivitätsimpressionen*** erhöhen sich bei jeder Bereitstellung von Aktivitätsinhalten. (Gemessen durch [!DNL Target]).

Wenn ein Besucher eine Seite anzeigt, die eine Aktivität enthält, wird eine Variable für diesen Besucher festgelegt, die den Namen der Aktivität enthält. Informationen zu den verschiedenen Zählmethoden finden Sie in den unten aufgeführten ausführlichen Szenarien.

Beachten Sie Folgendes:

* Trigger mit den obigen Metriken, wenn ein Benutzer für eine Aktivität qualifiziert ist und Inhalte von [!DNL Target] zurückgegeben werden. Das bedeutet nicht zwingend, dass der Benutzer das Angebot gesehen hat. Wenn ein Aktivitätserlebnis sich unterhalb des angezeigten Bildschirmbereichs befindet und der Benutzer nicht nach unten scrollt, wurde das Angebot zwar von [!DNL Target] bereitgestellt, aber nicht vom Benutzer gesehen.
* [!UICONTROL Aktivitätsimpressionen] (gemessen durch [!DNL Target]) und [!UICONTROL Instanzen] (gemessen durch [!DNL Analytics]) sind gleich, es sei denn, es gibt mehrere Mbox-Aufrufe auf derselben Seite in derselben Aktivität. Hierdurch werden mehrere [!UICONTROL Aktivitätsimpressionen] gezählt, aber nur eine [!UICONTROL Instanz].

Weitere Informationen finden Sie unter [Einrichten von A4T-Berichten in Analysis Workspace für automatische Targeting-Aktivitäten](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=de) in *Adobe Target-Tutorials*.

+++

## Warum sind „Aktivitätsimpressionen“ und „Aktivitätskonversionen“ in [!DNL Analysis Workspace] höher als [!UICONTROL Reports &amp; Analytics]? {#sametouch}

+++Antwort
[!DNL Reports & Analytics] wendet auf „Aktivitätsimpressionen“ und „Aktivitätskonversionen“ ein Attributionsmodell für denselben Kontakt an, während [!DNL Analysis Workspace] die Rohmetriken anzeigt, die aufgrund der Persistenz der Dimension [!DNL Target] überhöht erscheinen können.

Um genaue [!UICONTROL Aktivitätsimpressionen] und [!UICONTROL Aktivitätskonversionen] in [!DNL Analysis Workspace] auszuwerten, stellen Sie sicher, dass auf beide Metriken [!UICONTROL Attributionsmodelle mit gleichem Touch] angewendet wurden. Modelle können angewendet werden, indem Sie auf das Zahnrad für die Spalteneinstellungen klicken, [!UICONTROL Nicht standardmäßige Attributionsmodelle] aktivieren und dann [!UICONTROL Gleiche Berührung] auswählen. Weitere Informationen zur Attribution finden Sie in der Übersicht über [Attribute IQ](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/attribution.html?lang=de) im *Handbuch der Analytics-Tools*.

+++

## Was bedeutet „Aktivitätskonversionen“, wenn der Marketer während der Aktivitätseinrichtung eine [!DNL Analytics]-Metrik auswählt? {#section_F3EBACF85AF846E9B366A549AAB64356}

+++Antwort
„Aktivitätskonversionen“ sind leer, wenn eine [!DNL Analytics]-Metrik als Konversionsmetrik für die Aktivität ausgewählt wurde.

+++

## Warum wird in den [!DNL Analytics] Berichten „nicht angegeben“ angezeigt? Was bedeutet das? {#unspecified}

+++Antwort
In anderen Berichten bedeutet „Nicht angegeben“, dass Daten eine bestimmte Classification nicht erfüllt haben. Dies sollte jedoch in A4T nie passieren. Wenn Sie „Unspecified“ sehen, wurde der Klassifizierungs-Service noch nicht ausgeführt. Es dauert normalerweise zwischen 24 und 72 Stunden, bis Aktivitätsdaten in den Berichten angezeigt werden. Obwohl die Aktivitäten erst zu diesem Zeitpunkt in diesem Bericht angezeigt werden, werden alle mit diesen Aktivitäten verknüpften Besucherdaten erfasst und nach Abschluss der Klassifizierung angezeigt.

Nach dem Classification-Zeitraum werden Daten ca. eine Stunde nach Erfassung auf der Site in diesen Berichten angezeigt. Sämtliche Metriken, Segmente und Werte in den Berichten stammen aus der Berichtssuite, die Sie bei der Einrichtung der Aktivität ausgewählt haben.

Falls für diese Aktivität eine Klassifizierung durchgeführt wurde und im Bericht weiterhin eine Zeile „Unspezifiziert“ angezeigt wird, stellen Sie sicher, dass der Bericht keine Nicht-[!DNL Target]-Metrik zur Anzeige der Daten verwendet. Sofern der Bericht keine [!DNL Target]-spezifische Metrik verwendet, enthält diese Zeile „Unspecified“ Ereignisse für Aufrufe, die nicht mit [!DNL Target] verknüpft sind. Diese Zeile enthält keine [!DNL Target]-zugehörigen Informationen (z. B. Besucher/Besuche/Impressionen).

+++

## Warum werden [!DNL Target] Metriken an [!DNL Analytics] gesendet, selbst nachdem die Aktivität deaktiviert wurde? {#section_38AA8380A4D54A18972F1EF3E73E22EF}

+++Antwort
Die [!DNL Target]-Variable, die an [!DNL Analytics] gesendet wird, läuft standardmäßig automatisch nach 90 Tagen ab. Dieser Gültigkeitszeitraum kann bei Bedarf von der Kundenunterstützung angepasst werden. Diese Einstellung ist für alle Aktivitäten global, sollte jedoch nicht für einen Fall angepasst werden.

Möglicherweise werden [!DNL Target] Variablen nach Ablauf des Zeitraums an [!DNL Analytics] gesendet, da der Ablauf 90 Tage beträgt, jedoch nur, wenn dieser Benutzer nie eine andere A4T-aktivierte [!DNL Target]-Aktivität sieht. Wenn ein Benutzer am 45. Tag zur Site zurückkehrt und eine andere Aktivität ansieht, wird der gesamte Zähler für den A4T-eVar-Wert wieder auf 90 Tage zurückgesetzt. Das heißt, dass die erste Kampagne jetzt ab dem 1. Tag für 45 + 90 = 135 Tage fortbesteht. Wenn der Benutzer immer wieder zurückkehrt, kann es sein, dass Sie den Punkt erreichen, an dem Metriken aus wesentlich älteren Aktivitäten in Ihren Berichten an [!DNL Analytics] gesendet werden. Wenn Benutzer Cookies löschen und nicht zur Website zurückkehren, sinken die Zahlen in dieser Aktivität, Sie können sie jedoch weiterhin sehen.

Das bedeutet, dass bei -Aktivitäten weiterhin Seitenansichten, Besuche usw. für bis zu 90 Tage nach dem Ende der Aktivität für Besuchende angezeigt werden, die während ihrer Aktivität Teil der Aktivität wurden. Sollten Sie jedoch einen Blick auf die Metrik [!UICONTROL Aktivitätsimpressionen] werfen, sollten nach Ablauf der Aktivität keine weiteren Impressionen erfasst werden.

Dies ist ein normales und erwartetes Verhalten. Die A4T-Variable funktioniert wie alle anderen eVars. Der Wert wird so lange dem Benutzer zugeordnet bis die Ablaufzeit erreicht ist (90 Tage). Wenn eine Aktivität also nur zwei Wochen lang aktiv ist, wird der Wert mindestens über die nächsten 90 Tage mit dem Benutzer verknüpft.

Die Best Practice ist, Berichte für eine solche Aktivität nur für den Zeitraum anzuzeigen, in dem die Aktivität aktiv war. Die Datumsangaben sollten standardmäßig korrekt festgelegt werden, wenn Sie die Aktivität in [!DNL Analytics] anzeigen. Sofern Sie das Datum nicht manuell verlängert haben, sollte dies aus Sicht des Reportings kein Problem darstellen.

Nehmen wir als Beispiel an, dass die A4T-Variable nach 90 Tagen abläuft und der Test vom 1. Januar bis zum 15. Januar aktiv ist.

Am 1. Januar besucht der Benutzer die Seite, sieht einmal die Aktivität XYZ und hat danach fünf weitere Seitenansichten. In den nächsten zwei Wochen kehrt der Benutzer nicht zur Seite zurück. Die Daten für diesen Benutzer sehen dann wie folgt aus:

| Aktivitätsname | Instanzen (Impressionen) | Seitenansichten | Besuche | Unique Visitors |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 5 | 1 | 1 |

Der/die Benutzende kehrt am 1. Februar zurück, zeigt fünf weitere Seiten an und erhält keine Target-Aktivitäten mehr, und die ursprüngliche Aktivität ist nicht mehr aktiv. Auch wenn die Aktivität nicht mehr aktiv ist, wird der Benutzer wegen der eVar-Persistenz jedoch weiterhin verfolgt. Die Daten sehen anschließend wie folgt aus:

| Aktivitätsname | Instanzen (Impressionen) | Seitenansichten | Besuche | Unique Visitors |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 10 | 2 | 1 |

Der Benutzer kehrt am 1. März zurück und sieht die neue Aktivität ABC. Er sieht außerdem fünf Seiten. Da die Aktivität XYZ dem Benutzer noch durch Persistenz folgt und dieser Benutzer dann ABC gesetzt hat, werden im Reporting zwei Zeileneinträge angezeigt:

| Aktivitätsname | Instanzen (Impressionen) | Seitenansichten | Besuche | Unique Visitors |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 15 | 3 | 1 |
| ABC | 1 | 5 | 1 | 1 |

Der Benutzer kehrt am 1. April zurück, betrachtet fünf weitere Seiten und tätigt einen Kauf. Der 90-tägige Ablauf dieses ersten eVar-Werts wird am 1. April zurückgesetzt, dies wird also in Berichten angezeigt. Und allen Target-Aktivitäten, die der Benutzer sieht, wird die Konversion gutgeschrieben, die Gesamtzahl der Konversionen wird jedoch dedupliziert:

| Aktivitätsname | Instanzen (Impressionen) | Seitenansichten | Besuche | Unique Visitors | Bestellungen |
|--- |--- |--- |--- |--- |--- |
| XYZ | 1 | 20 | 4 | 1 | 1 |
| ABC | 1 | 10 | 2 | 1 | 1 |
| Gesamt | 2 | 20 | 3 | 1 | 1 |

Da beide Erlebnisse vor der Konversion gesehen wurden, erhalten beide „Anerkennung“ für die Bestellung. Im System gab es jedoch nur eine Bestellung, was die Summe zeigt. Da für die Berichterstellung von [!DNL Target] keine [!DNL Target]-Aktivität gegen eine andere Aktivität platziert wird, um festzustellen, welche Aktivität erfolgreicher ist, ist es nicht wichtig, dass alle Aktivitäten, die der Benutzer gesehen hat, gutgeschrieben wurden. Sie vergleichen die Ergebnisse zweier Elemente innerhalb einer Aktivität. Es ist für einen Benutzer nicht möglich, unterschiedliche Erlebnisse in derselben Aktivität zu sehen, sodass Sie sich keine Sorgen über eine Kreuzkontamination des Bestellguthabens machen müssen.

Weitere Informationen finden Sie unter [Konversionsvariablen (eVar](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/conversion-var-admin.html?lang=de)) im *Analytics-Administratorhandbuch*.

+++

## Warum sehe ich nach der Deaktivierung meiner Aktivität weiterhin zusätzliche Impressionen? {#deactivated}

+++Antwort
Eine Quelle von Impressionen für den Bericht einer A4T-Aktivität nach der Deaktivierung kann Traffic im QA-Modus sein. Target protokolliert normalerweise keine Ereignisse für eine deaktivierte Aktivität, aber Analytics hat keine Möglichkeit herauszufinden, ob Impressionen aus dem QA-Modus stammen. Wenn der Target-Aktivitätsbericht von Analytics abgerufen wird, werden diese Impressionen angezeigt. Dies funktioniert wie vorgesehen, da Kunden eine Möglichkeit benötigen, A4T-Berichte zu überprüfen, selbst wenn die Aktivität im QA-Modus nicht aktiv ist.

+++

## Warum berechnen [!DNL Analytics] und [!UICONTROL Analytics for Adobe Target] (A4T) die Zahlen für die Metrik [!UICONTROL Unique Visitors] unterschiedlich? {#section_0C3B648AB54041F9A2AA839D51791883}

+++Antwort
Wenn Sie einen A/B-Test ausführen, bei dem mithilfe des t-Tests[&#128279;](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} von Welch (die Konfidenzmetrik) ein Gewinner eines Tests ausgewählt wird, wird davon ausgegangen, dass es einen festen Zeitrahmen gibt. Der Test ist nur dann statistisch gültig, wenn Sie diese feste Stichprobengröße betrachten.

Die Metrik [!UICONTROL Unique Visitors] unterscheidet sich in [!DNL Analytics] und [!DNL Target] nur dann, wenn Sie einen kürzeren Zeitraum als den tatsächlichen Test betrachten. Wenn Sie Ihre Stichprobengröße nicht erreicht haben, ist der Test nicht so zuverlässig. Weitere Informationen finden Sie unter [How Not to Run an A/B-Test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) auf der [Website von Evan Miller](https://www.evanmiller.org/index.html).

Die Metrik [!UICONTROL Unique Visitors] zeigt die Anzahl der Personen an, die dem Test unterzogen wurden und die Website während des angegebenen Zeitraums besucht haben. Diese Personen sind Teil des Tests und sollten gezählt werden. Wenn Sie nur die Anzahl der Personen sehen wollen, die innerhalb einer einzigen Woche betroffen waren, können Sie ein Segment der Besucher erstellen, die eine Aktivitätsimpression hatten, und dieses auf den Bericht anwenden.

Sie können die Zeit verkürzen, die die Variable [!DNL Target] in einer Sitzung verbleibt. Dies ist jedoch problematisch bei Tests, bei denen das Konversionsereignis nicht mit der gleichen Wahrscheinlichkeit innerhalb derselben Sitzung eintritt.

+++

## Warum wird derselbe Besucher in [!DNL Analytics] manchmal für mehrere Erlebnisse gezählt? {#section_1397E972D31C4207A142E4D2D6D794A2}

+++Antwort
In der folgenden Liste werden die Gründe erläutert, warum ein und derselbe Besucher in [!DNL Analytics] in mehreren Erlebnissen gezählt werden kann:

* Das Profil [!DNL Target] ist abgelaufen, aber das Cookie [!DNL Analytics] ist noch vorhanden. In diesem Fall bewertet [!DNL Target] den Benutzer neu, aber [!DNL Analytics] betrachtet den Besucher als dieselbe Person.
* Wenn der Besucher `mbox3rdPartyId` verwendet und der anonyme Besucher mit dem ID-Profil des Drittanbieters zusammengeführt wird, kann [!DNL Target] den Besucher in ein anderes Erlebnis versetzen, das der Drittanbieter-ID entspricht. Weitere Informationen finden Sie unter [Echtzeit-Profilsynchronisierung für mbox3rdPartyID](/help/main/c-target/c-visitor-profile/3rd-party-id.md#concept_BF4113593F614987B1D3E359AE1C5732).
* [!DNL Analytics] verfolgt möglicherweise andere Geräte, da derselbe Besucher diese Geräte auf andere Weise verfolgt als [!DNL Target]: Die Einrichtung der Drittanbieter-ID in [!DNL Target] unterscheidet sich von der in Analytics.

+++

## Unterstützt A4T Virtual Report Suites? {#virtual}

+++Antwort
Obwohl Virtual Report Suites nicht in der Liste [!UICONTROL Report Suite] enthalten sind, haben alle A4T-Daten, die für eine Report Suite freigegeben wurden und mit einer Virtual Report Suite in [!DNL Analytics] verknüpft sind, Zugriff auf diese Daten. Beachten Sie, dass eine aus einer Virtual Report Suite erstellte Zielgruppe nicht für [!DNL Target] freigegeben werden kann.

+++

## Kann ich den Prozentsatz der Traffic-Zuordnung in einer Aktivität ändern, die nach der Aktivierung der Aktivität A4T verwendet?

+++Antwort
Das Ändern des Prozentsatzes der Traffic-Zuordnung in einer Aktivität nach der Aktivierung kann zu inkonsistenten Berichten in [!DNL Analytics] führen, da sich die Änderung nur auf neue Besucher auswirkt. Wiederkehrende Besucher sind nicht betroffen.

Am besten sollten Sie die vorhandene Aktivität stoppen und dann eine neue Aktivität erstellen, anstatt den Prozentsatz nach der Aktivierung zu ändern. Das Reporting für die neue Aktivität beginnt mit neuen Besuchern, und die Daten von wiederkehrenden Besuchern führen nicht zu inkonsistenten Berichten.

+++

## Wie werden Besuche in [!DNL Analytics] gezählt und Konversionsgutschriften in einer [!UICONTROL automatischen Targeting]-Aktivität zugewiesen, die A4T verwendet?

+++Antwort
Wenn sich ein Besucher für eine A4T-Aktivität qualifiziert, Inhalte anzeigt oder konvertiert, sendet [!DNL Target] Ereignisdaten an [!DNL Analytics]. Mit diesen Ereignisdaten können [!DNL Analytics] Konversionsereignisse und andere Clickstream-Ereignisse auf der Seite den entsprechenden [!DNL Target] Aktivitäten und Erlebnissen zuordnen.

Hier einige Punkte, die Sie beim Anzeigen von [!DNL Analytics] Berichten beachten sollten:

* Als Best Practice gilt, dass Ihr Reporting-Fenster ab dem Startdatum der Aktivität beginnen sollte.
* Wenn eine Konversion außerhalb des Berichtsfensters stattfindet, ist die Konversion in [!DNL Analytics] nicht sichtbar.
* Im „Targeting“-Teil des Traffics für [!UICONTROL Aktivitäten vom Typ Automatisches Targeting] werden Besuchenden möglicherweise von Sitzung zu Sitzung unterschiedliche Erlebnisse angezeigt. Wenn sich beispielsweise ihr Profil oder Kontext geändert hat und die Algorithmen für maschinelles Lernen von [!DNL Target] beschließen, dass sie mit höherer Wahrscheinlichkeit in ein neues Erlebnis konvertieren. Wenn Besucher von Erlebnis zu Erlebnis wechseln, erhöht sich die Besuchsanzahl für jedes angezeigte Erlebnis. Dies unterscheidet sich von regulären A/B-Test-Aktivitäten, bei denen Erlebnisse besuchsübergreifend für einen Besucher haften bleiben.
* Wenn ein Besucher über Besuche hinweg mehrere Erlebnisse sieht, wird jede Konversion immer dem letzten Erlebnis zugeordnet, das der Besucher gesehen hat. Wie bereits erwähnt, erhöht sich die Besuchsanzahl für jedes Erlebnis, das der Besucher gesehen hat. Dadurch können die Konversionsraten pro Erlebnis beim Anzeigen von Erlebnissen unter der Dimension &quot;[!UICONTROL Zielgruppe]&quot; in [!DNL Adobe Analytics] Berichten künstlich gesenkt werden.

+++

## Wie kann ich Aktivitätsimpressionen bei Verwendung von [!UICONTROL Analytics for Target] (A4T) in [!DNL Analysis Workspace] nachverfolgen? {#activity-impressions}

+++Antwort

Anzeigen der Aktivitätsimpressionen in [!DNL Analysis Workspace]:

1. Klicken Sie in der Benutzeroberfläche von [!DNL Target] auf **[!UICONTROL In Analytics anzeigen]**.
1. Fügen Sie die Spalte **[!UICONTROL Aktivitätsimpressionen]** zum Bericht [[!DNL Analytics Workspace]](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/home.html?lang=de){target=_blank} hinzu.
1. Klicken Sie in der Spalte **[!UICONTROL Aktivitätsimpressionen]** auf das Symbol [!UICONTROL Zahnrad].
1. Klicken Sie auf **[!UICONTROL Nicht-standardmäßiges Attributionsmodell verwenden]**.
1. Wählen Sie **[!UICONTROL Gleiches Kontaktmodell]** > **[!UICONTROL Anwenden]**.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-viewing-reports.md}}
