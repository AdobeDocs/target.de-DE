---
keywords: Berichte; statistische Methodik; statistische Berechnungen; Statistiken; Mittel; Konversionsrate; Umsatz pro Besucher; RPV; Konfidenzintervall; Steigerung; Welch-T-Test; Offline-Berechnungen
description: Erfahren Sie mehr über die statistischen Berechnungen, die bei manuellen [!UICONTROL A/B-Test]-Aktivitäten in [!DNL Adobe Target] verwendet werden.
title: Wie erhalte ich Informationen über die statistischen Berechnungen, die in [!UICONTROL A/B-Test]-Aktivitäten verwendet werden?
feature: Reports
role: User
level: Experienced
exl-id: 5f7377b9-0567-4b6f-8968-4696b2088d0a
TQID: 'https://experienceleague.adobe.com/LEFFg6KjhxYM0jMRGOPcHwLzZ07SOBh-Faf3JK3Pfn4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '1506'
ht-degree: 1%
---
# Statistische Berechnungen in A/Bn-Tests

In diesem Artikel werden die detaillierten statistischen Berechnungen dokumentiert, die bei manuellen A/Bn-Tests in [!DNL Adobe Target] verwendet werden. Definitionen sind für die Entscheidungsmetriken **[!UICONTROL Konversionsrate]**, **[!UICONTROL Konfidenzintervall der Konversionsrate]**, **[!UICONTROL Steigerung]**, **[!UICONTROL Konfidenzintervall für Steigerung]**, **[!UICONTROL Konfidenz]** und **[!UICONTROL BayesAn]** verfügbar.

Eine **[!UICONTROL A/B-Test]**-Aktivität (manuell) unterstützt zwei statistische Methoden, die pro Aktivität in [Zielen und Einstellungen](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology) ausgewählt werden:

* [Welchs t-Test](#welchs-t-test): eine frequentistische Methodik, die einen **[!UICONTROL Konfidenzprozentsatz]** und ein Konfidenzintervall meldet, basierend auf einem Hypothesentest mit festem Stichprobenumfang. Wird für Aktivitäten mit einem **[!UICONTROL primären Umsatzziel]** oder **[!UICONTROL Interaktionsziel]** verwendet.

* [BayesIan](#bayesian-statistics): meldet Ergebnisse als Wahrscheinlichkeiten, wie z. B. **[!UICONTROL Chance auf Beat-Kontrolle]** und glaubwürdige Intervalle, berechnet aus der vollständigen A-posteriori-Verteilung der Zielmetriken jedes Erlebnisses. Diese Einstellung ist nur für Aktivitäten verfügbar, deren primäre Zielmetrik **[!UICONTROL Konversion]** ist.

## Welch-T-Test

### Durchschnittliche Leistung

Im folgenden Abschnitt werden die in der folgenden Abbildung verwendeten Berechnungen erläutert.

![Target-Bericht, der die [!UICONTROL Konversionsrate], [!UICONTROL Durchschnittliche Steigerung und Konfidenzintervall] und [!UICONTROL Konfidenz] einer A/B-Test-Aktivität ausgibt.](/help/main/c-reports/statistical-methodology/img/target_report.png)

#### Konversionsrate und Umsatz pro Besucher (RPV)-Kampagnen

Die folgende Abbildung zeigt **[!UICONTROL Konversionsrate]**, **[!UICONTROL Konfidenzintervall der Konversionsrate]** und die Anzahl der **[!UICONTROL Konversionen]** in einem [!DNL Target]-Bericht. Die erste Zeile zeigt beispielsweise, dass für Erlebnis A: die **[!UICONTROL Konversionsrate]** bei 25,81 % liegt, wobei ein **[!UICONTROL Konfidenzintervall]** von ±7,7 % beträgt und 32 Konversionen aufgezeichnet wurden. Da 124 Besucher das Erlebnis gesehen haben, entspricht dies 32/124 = 25,81 %.

<p style="text-align:center;"><img width="25%" src="img/conv_rate.png"></p>

Die Konversionsrate oder der **Mittelwert**, *μ<sub></sub>* für jedes Erlebnis ** in einem Experiment wird als Verhältnis der Summe der Metrik zur Anzahl der Einheiten definiert, die dieser Metrik zugewiesen sind: *N<sub></sub>*:

<p style="text-align:center;"><img width="125px" src="img/mean_definition.png"></p>

Hier,

* *Y<sub></sub>* ist der Wert der Metrik für jede Einheit *i*, die einem bestimmten Erlebnis ** zugewiesen wurde.

* Die Summe über Einheiten *i* hängt von der gewählten Zählmethodik ab.

  * Wenn **[!UICONTROL Besucher]** als Zählmethodik verwendet wird, ist jede Einheit ein Unique Visitor, der als eindeutiger Teilnehmer an der Aktivität für die Lebensdauer der Aktivität definiert ist.
  * Wenn **[!UICONTROL Besuche]** als Zählmethodik verwendet wird, ist jede Einheit ein eindeutiger Besuch, der als eindeutiger Teilnehmer eines Erlebnisses während einer [!DNL Target]-Sitzung (mit einem eindeutigen `sessionId`) definiert ist. Wenn sich die `sessionId` ändert oder der Besucher den Konversionsschritt erreicht, wird ein neuer Besuch gezählt.
  * Wenn **[!UICONTROL Aktivitätsimpressionen]** als Zählmethodik verwendet wird, ist jede Einheit eine eindeutige Impression, die jedes Mal definiert wird, wenn ein Besucher eine Seite der Aktivität lädt.

### [!UICONTROL Konfidenzintervall des Mittelwerts]/[!UICONTROL Konversionsrate]

Das Konfidenzintervall der Konversionsrate wird intuitiv definiert als Bereich möglicher Konversionsraten, der mit den zugrunde liegenden Daten konsistent ist.

Beim Ausführen von Experimenten ist die Konversionsrate für ein bestimmtes Erlebnis eine *Schätzung* der „echten“ Konversionsrate. Um die Unsicherheit in dieser Schätzung zu quantifizieren, verwendet [!DNL Target] ein Konfidenzintervall. [!DNL Target] meldet immer ein Konfidenzintervall von 95 %, was bedeutet, dass am Ende 95 % der berechneten Konfidenzintervalle die tatsächliche Konversionsrate des Erlebnisses enthalten.

Neben dem derzeit führenden oder erfolgreichsten Erlebnis wird auch eine Zahl für „Konfidenz“ angezeigt. Dieser Wert wird nur gemeldet, bis die **[!UICONTROL Konfidenz]** des führenden Erlebnisses mindestens 60 % erreicht. Wenn zwei Erlebnisse in der Aktivität vorhanden sind, stellt diese Zahl das Konfidenzniveau dar, bei dem das Erlebnis eine bessere Leistung zeigt als das andere Erlebnis. Wenn mehr als zwei Erlebnisse in der Aktivität vorhanden sind, stellt diese Zahl das Konfidenzniveau dar, bei dem die Leistung des Erlebnisses besser ist als bei dem definierten Kontrollerlebnis. Wenn das Kontrollerlebnis gewinnt, wird keine „Konfidenzzahl“ gemeldet.

Als Wertebereich wird ein 95-%-Konfidenzintervall der Konversionsrate *μ<sub></sub>* definiert:

<p style="text-align:center;"><img width="30%" src="img/confidence_interval.png"></p>

wobei der Standardfehler für den Mittelwert wie folgt definiert ist

<p style="text-align:center;"><img width="75px" src="img/se_conv_continuous.png"></p>

Wird eine unvoreingenommene Schätzung der Stichprobenstandardabweichung verwendet:

<p style="text-align:center;"><img width="200px" src="img/stdev_definition.png"></p>

Handelt es sich bei der Kampagne um eine Kampagne mit Konversionsrate (d. h. die Konversionsmetrik ist binär), wird der Standardfehler wie folgt reduziert:

<p style="text-align:center;"><img width="150px" src="img/se_conv.png"></p>

### Steigerung

Die folgende Abbildung zeigt **[!UICONTROL Steigerung]** und **[!UICONTROL Konfidenzintervall der Steigerung]** in einem [!DNL Target]-Bericht. Die Zahl stellt den Durchschnitt des Bereichs der Steigerungsgrenzen dar, und der Pfeil gibt an, ob die Steigerung positiv oder negativ ist. Der Pfeil wird grau angezeigt, bis die Konfidenz um 95 % überschritten ist. Nachdem die Konfidenz den Schwellenwert überschritten hat, wird der Pfeil basierend auf einer positiven oder negativen Steigerung grün oder rot angezeigt.

<p style="text-align:center;"><img width="35%" src="img/lift.png"></p>

Die Steigerung zwischen einem Erlebnis ** und dem Kontrollerlebnis *<sub>0</sub>* entspricht dem relativen „Delta“ der Konversionsraten, definiert als

<p style="text-align:center;"><img width="15%" src="img/lift_definition.png"></p>

wobei die einzelnen Umrechnungskurse wie oben definiert sind. Einfacher ausgedrückt:

```
Lift(Experience N) = (Performance_Experience_N - Performance_Control)/ Performance_Control
```

Wenn die Konversionsrate des Kontrollerlebnisses *<sub>0</sub>* 0 beträgt, gibt es keine Steigerung.

### [!DNL Confidence Interval of Lift]

Das Boxplot-Diagramm in der Spalte **[!UICONTROL Durchschnittlicher Anstieg und Konfidenzintervall]** stellt den Durchschnittswert und das **[!UICONTROL Konfidenzintervall von Anstieg]** von 95 % dar. Das Boxplot-Diagramm ist grau, wenn es eine Überschneidung des Konfidenzintervalls eines bestimmten Nicht-Kontrollerlebnisses mit dem Konfidenzintervall des Kontrollerlebnisses gibt. Das Boxplot-Diagramm ist grün oder rot, wenn der Bereich des Konfidenzintervalls eines bestimmten Erlebnisses über oder unter dem Konfidenzintervall des Kontrollerlebnisses liegt.

Der Standardfehler der Steigerung zwischen einem Erlebnis ** und dem Kontrollerlebnis *<sub>0</sub>* ist definiert als:

<p style="text-align:center;"><img width="35%" src="img/se_lift.png" alt="metrischer Mittelwert"></p>

Dann beträgt das 95-%-Konfidenzintervall der Steigerung:

<p style="text-align:center;"><img width="40%" src="img/lift_CI.png"></p>

Diese Berechnung verwendet die „Delta“-Methode und wird [&#x200B; in diesem Dokument &#x200B;](/help/main/assets/confidence_interval_lift.pdf) ausführlicher beschrieben.

### [!UICONTROL Konfidenz]

Die letzte Spalte zeigt die Konfidenz in einem [!DNL Target]-Bericht. Die Konfidenz eines Erlebnisses ist eine Wahrscheinlichkeit (als Prozentsatz bezeichnet), ein Ergebnis zu erhalten, das so extrem ist wie das beobachtete, wenn die Nullhypothese wahr ist. Im Hinblick auf p-Werte ist die angezeigte Konfidenz *1 - p-Wert*. Eine höhere Konfidenz bedeutet intuitiv, dass die Wahrscheinlichkeit, dass das Kontrollerlebnis und das Nicht-Kontrollerlebnis gleiche Konversionsraten haben, geringer ist.

In [!DNL Target] wird ein zweiseitiger T-Test **von** Welch zwischen dem Testerlebnis und dem Kontrollerlebnis durchgeführt, um zu testen, ob die Mittel der Test- und Kontrollerlebnisse identisch sind. Da wir vor der Durchführung des Experiments normalerweise nicht wissen, ob die Stichprobengrößen und Varianzen zweier Gruppen identisch sind, und [!DNL Target] auch die Übertragung ungleicher Prozentsätze des Traffics an jedes Erlebnis ermöglicht, gehen wir nicht davon aus, dass die Varianz für jedes Erlebnis gleich ist. So wird Welchs t-Test anstelle des Student-t-Tests gewählt.

Um Welchs t-Test durchzuführen, beginnen wir zunächst mit der Berechnung der t-Statistik und der Freiheitsgrade, dann führen wir einen zweiseitigen t-Test durch, um den p-Wert zu erzeugen. Schließlich berechnen wir die Konfidenz auf der Basis des p-Werts.

Die *t*-Statistik ist definiert als die Differenz der Mittelwerte zweier unabhängiger Zufallsvariablen, ** und *<sub>0</sub>*, dividiert durch den Standardfehler der Differenz:

<p style="text-align:center;"><img width="100px" src="img/t_value.png"></p>

Wobei *μ<sub>v</sub>* und *μ<sub>v0</sub>* die Mittel von ** bzw. *<sub>0</sub>* sind und der Standardfehler der Differenz zwischen *μ<sub>v</sub>* und *μ<sub>v0</sub>* gegeben ist durch:

<p style="text-align:center;"><img width="150px" src="img/standard_error_diff.png"></p>

Dabei sind *<sup>2</sup><sub>v</sub>* und *<sup>2</sup><sub>v<sub>0</sub></sub>* die Varianzen zweier Erlebnisse ** bzw. *<sub>0</sub>* und *N<sub>v</sub>* und *N<sub>v<sub>0</sub></sub>* Stichprobengrößen von *n* bzw. *</sub>*.<sub>

Für Welchs t-Test wird der Freiheitsgrad wie folgt berechnet:

<p style="text-align:center;"><img width="180px" src="img/degree_of_freedom.png"></p>

Und der Freiheitsgrad für ** und *<sub>0</sub>* ist definiert als:

<p style="text-align:center;"><img width="100px" src="img/df_v.png"></p>

<p style="text-align:center;"><img width="100px" src="img/df_v0.png"></p>

Anschließend kann der p-Wert aus dem Bereich in den Schwänzen der *t*-Verteilung berechnet werden:

<p style="text-align:center;"><img width="20%" src="img/p_value.png"></p>

Schließlich wird die in [!DNL Target] gemeldete Konfidenz wie folgt definiert:

<p style="text-align:center;"><img width="20%" src="img/confidence.png"></p>

## Bayes&#39;sche Statistik

Anstatt einen p-Wert aus einer annähernden Verteilung zu berechnen, drückt der Bericht einer **[!UICONTROL Bayes&#39;schen]** Aktivität Ergebnisse als Wahrscheinlichkeiten aus, die aus der vollständigen A-posteriori-Verteilung der Zielmetriken jedes Erlebnisses berechnet werden. Dadurch kann ein **[!UICONTROL Bayes&#39;scher]**-Bericht kontinuierlich überwacht werden, da es keine statistische Strafe für die Überprüfung von Ergebnissen gibt, bevor eine feste Stichprobengröße erreicht wird, und er kann bei kleineren Stichproben schneller konvergieren als der t-Test von **[!UICONTROL Welch]**.

Mit der **[!UICONTROL Bayes-Methode]** können Marketing-Experten auch eine Hypothese einspeisen, die auf ihren früheren Experimenten und Ergebnissen für die Kontrollvariante basiert.

Die Methode **[!UICONTROL BayesAn]** ist nur für Aktivitäten verfügbar, deren primäre Zielmetrik **[!UICONTROL Konversion]** ist. Aktivitäten mit einem **[!UICONTROL Umsatz]** oder **[!UICONTROL Engagement]** primären Ziel verwenden immer den T-Test von **[!UICONTROL Welch]**. Weitere Informationen zur Auswahl einer Methode finden Sie unter [Ziele und Einstellungen](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology).

### Durchschnittliche Steigerung und glaubwürdiges Intervall

<p style="text-align:center;"><img width="35%" src="img/bayesian_1.png"></p>

Die durchschnittliche Steigerung und das glaubwürdige Intervall messen zusammen die Leistungsverbesserung und ihre Unsicherheit in einer **[!UICONTROL Bayes&#39;schen]** Aktivität. Die durchschnittliche Steigerung ist die mittlere prozentuale Änderung zwischen einer Behandlung und der Kontrolle, während das glaubwürdige Intervall den Bereich definiert, in den die tatsächliche Steigerung mit einer bestimmten Wahrscheinlichkeit fällt.

### [!UICONTROL Chance, die Kontrolle zu schlagen]

<p style="text-align:center;"><img width="35%" src="img/bayesian_2.png"></p>

**[!UICONTROL Chance auf Beat-Kontrolle]** ist die Wahrscheinlichkeit, dass die Zielmetrik eines Erlebnisses das Erlebnis **[!UICONTROL Kontrolle]** übertrifft, z. B. „Chance B von 92 % schlägt A“. Dies ist die primäre Entscheidungsmetrik für eine **[!UICONTROL Bayes&#39;sche]**-Aktivität: Ein Challenger-Erlebnis ist ein Kandidat, um **[!UICONTROL Kontrolle]** zu ersetzen, wenn seine **[!UICONTROL Chance, die Kontrolle]** zu schlagen, den Entscheidungsschwellenwert der Aktivität erreicht.

<!--
### [!UICONTROL Probability to be Best]

[!UICONTROL Probability to be Best] is the probability that an experience is the single best of all experiences in the activity. Use this decision metric to pick which winner to ship in a test with more than one challenger experience.
-->

## Durchführen von Berechnungen offline

Der [heruntergeladene CSV-Bericht](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) enthält nur Rohdaten und keine berechneten Metriken wie Umsatz pro Besucher, Steigerung oder Konfidenz, die für A/B-Tests verwendet werden.

Um diese statistischen Größen zu berechnen, laden Sie die Excel-Datei [!DNL Target] [Konfidenzrechner abschließen](/help/main/assets/complete_confidence_calculator.xlsx) herunter, um den Wert der Aktivität einzugeben.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-statistical-methodology-statistical-calculations.md}}
