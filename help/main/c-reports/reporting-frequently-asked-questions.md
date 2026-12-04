---
keywords: Fehlerbehebung;Metrik-Diskrepanzen;FAQ;Berichte;neuer Besucher;neue Besucher;wiederkehrender Besucher;wiederkehrende Besucher;wiederkehrender Besuch;neuer Besuch
description: Erkunden Sie eine Liste häufig gestellter Fragen und Antworten zur Berichterstellung zu Adobe [!DNL Target].
title: Wo finde ich Antworten auf Fragen zur Berichterstellung für [!DNL Target]?
feature: Reports
role: User
level: Intermediate
exl-id: 1a345a67-5050-4bd3-858d-99731d2c1dd3
TQID: 'https://experienceleague.adobe.com/Gy7-jh5QTTwq8xAkwkQKSkZ0rCnEef92NfnjeAQxnDM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1382'
ht-degree: 9%
---
# Häufig gestellte Fragen zum Reporting {#reporting-faq}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Antworten auf häufig gestellte Fragen zur Zählung von Besuchern und Besuchen durch [!DNL Adobe Target] und zu den in Berichten angezeigten Daten.

>[!ENDSHADEBOX]

Diese Seite beantwortet häufig gestellte Fragen zum Reporting in [!DNL Adobe Target]. Im ersten Abschnitt wird erläutert, wie die Metriken „Neue Besucher“ und „Wiederkehrende Besucher“ gezählt werden. Die folgenden Fragen beziehen sich auf fehlende, niedrigere oder uneinheitliche Berichtsdaten.

## Zählung von neuen und wiederkehrenden Besuchern {#methodology}

Der erste Besuch eines neuen Besuchers dauert so lange, wie der Besucher auf der Website aktiv ist. Wenn der Besucher 30 Minuten oder länger inaktiv ist, wird die Sitzung zurückgesetzt. Nach dem Zurücksetzen wird der Besucher beim nächsten Besuch oder wenn der Besucher nach 30 Minuten Inaktivität wieder aktiv wird, zu einem wiederkehrenden Besucher.

Wenn sich ein Besucher einen ganzen Tag lang alle 29 Minuten auf der Website bewegt, wird der Besucher für den gesamten Tag als neuer Besucher gezählt. Die Sitzung wird nie zurückgesetzt, da der Besucher nie den Schwellenwert von 30 Minuten überschreitet.

In den folgenden Abschnitten wird genauer erläutert, wie neue und wiederkehrende Besucher gezählt werden. Beispiele erläutern, warum die Summe dieser beiden Segmente nicht immer die Gesamtzahl der Besucher ergibt.

### Neue Besucher

Ein Besucher wird dem Segment „Neue Besucher“ hinzugefügt, wenn eine der folgenden Bedingungen zutrifft:

* Es ist das erste Mal, dass der Besucher die Website besucht.
* Der Besucher besucht die Website zum ersten Mal seit dem Löschen von Cookies.
* Der Besucher besucht die Website zum ersten Mal seit dem Ablauf der Lebensdauer des [Besucherprofils](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md).

### Zurückkehrende Besucher

Ein Besucher wird dem Segment „Wiederkehrende Besucher“ hinzugefügt, wenn der Besucher die Website bereits besucht hat, sie jedoch mindestens 30 Minuten lang verlassen hat und mit denselben Cookies zur Website zurückgekehrt ist. Solange ein Besucher innerhalb der Profillebensdauer zurückkehrt, ist der Besucher ein wiederkehrender Besucher.

Angenommen, Ihre Profillebensdauer ist auf 14 Tage festgelegt (Standard). Ein Besucher wird dem Segment „Wiederkehrende Besucher“ hinzugefügt, wenn die folgenden Bedingungen erfüllt sind:

* Der Besucher besucht die Website zum ersten Mal und wird als Neuer Besucher aufgezeichnet.
* Der Besucher verlässt die Website, kehrt jedoch sechs Tage später zurück.

Die Profillebensdauer ist auf 14 Tage festgelegt, sodass dieser Besucher zum Segment „Wiederkehrende Besucher“ gehört. Wenn der Besucher Cookies innerhalb dieses Zeitraums von sechs Tagen gelöscht hat, wird der Besucher in das Segment „Neue Besucher“ aufgenommen.

### Beispiele für Diskrepanzen zwischen Metrikzahlen

**Beispiel 1**: Wenn diese beiden Segmente auf eine Aktivität angewendet werden, ergeben das Segment „Neue Besucher“ und das Segment „Wiederkehrende Besucher“ nicht immer die Gesamtanzahl der Besucher. Betrachten Sie das folgende Beispiel, das auf den oben beschriebenen Bedingungen für neue und wiederkehrende Besucher basiert:

* Ein Besucher besucht die Website zum ersten Mal und wird als Neuer Besucher gezählt.
* Der Besucher kehrt zur Website zurück, nachdem die Bedingungen für wiederkehrende Besucher erfüllt sind, und wird als wiederkehrender Besucher gezählt.

Dieser Besucher wird in der Gesamtbesucherzahl der Aktivität als einzelner Besucher gezählt, obwohl der Besucher sowohl in den Segmenten „Neue Besucher“ als auch „Wiederkehrende Besucher“ gezählt wird.

**Beispiel 2**: Abweichungen bei der Zählung für neue Besucher und für wiederkehrende Besucher hängen auch davon ab, wie Sie die [Erfolgsmetriken](/help/main/c-activities/r-success-metrics/success-metrics.md) der Aktivität konfigurieren. Beispiel:

Mehrere neue Besucher besuchen Ihre Site und qualifizieren sich für eine Aktivität. Diese neuen Besucher werden im Segment „Neue Besucher“ gezählt, und alle zeichnen auch einen Besuch in dieser Aktivität auf.

Einige Besucher erreichen die Konversionsmetrik, die als **[!UICONTROL Anzahl erhöhen und Benutzer in Aktivität belassen]** konfiguriert wurde. Wenn einige dieser Besucher die Konversionsmetrik mehrmals erreichen, wird die Konversionsmetrik nicht erhöht. Mit dieser Einrichtung können einige Besucher jedoch die Konversionsmetrik erreichen und dann zurück zur Startseite navigieren, was sie erneut für die Aktivität qualifiziert und einen neuen Besuch aufzeichnet.

## Weitere Fragen

+++ Experience Targeting-(XT)-Berichte enthalten Metriken für Kontrollerlebnisse

XT-Aktivitäten sollten immer ein Kontrollerlebnis haben. Wenn Sie eine XT-Aktivität auf eine ähnliche Weise wie eine **[!UICONTROL A/B-Test]**-Aktivität verwenden, was ein relativ häufiges Szenario ist, sind die Daten zum Kontrollerlebnis nützlich. Sie können die Kontrollerlebnisdaten ignorieren, wenn sie in Ihren Berichten nicht nützlich sind.

+++

+++ Die Anzahl der Besuche ist in Target niedriger als in anderen Adobe Experience Cloud-Lösungen

Die von [!DNL Target] gemeldeten Metrikzahlen, z. B. Besuche, sind aus den folgenden Gründen immer niedriger als die in anderen [!DNL Experience Cloud]-Lösungen gemeldeten Zahlen:

* [!DNL Target] zählt nur die Besuche von Besuchern, die für die Aktivität qualifiziert sind. In anderen Lösungen werden Besuche für Besucher angezeigt, die die Seite aufrufen, unabhängig davon, durch welche Aktivität sie auf die Seite gelangt sind.
* Verschiedene Tätigkeiten konkurrieren möglicherweise um denselben Standort (schließen sich gegenseitig aus). Somit werden Besuchern auf einer Webseite verschiedene Inhalte angezeigt, was sich auf die in [!DNL Target] registrierten Metrikwerte auswirkt.

+++

+++ Für den Bericht zu einer Aktivität sind keine Daten verfügbar

Wenn der Inhalt einer Aktivität Besuchern erfolgreich bereitgestellt wurde, ihr Bericht jedoch keine Daten enthält, wird möglicherweise die folgende Fehlermeldung angezeigt: „Für die ausgewählten Berichtseinstellungen sind keine Daten verfügbar.“

Die Daten können aus den folgenden Gründen im Bericht einer Aktivität fehlen:

| Grund | Was zu überprüfen ist |
|--- |--- |
| Die richtige Umgebung ist in den Berichtseinstellungen nicht ausgewählt | Stellen Sie sicher, dass die richtige Umgebung ([Hostgruppe](/help/main/administrating-target/hosts.md)) in den Berichteinstellungen ausgewählt ist. Berichtsdaten sind möglicherweise nicht verfügbar, wenn eine Entwicklungsumgebung ausgewählt ist. Weitere Informationen zu Umgebungen finden Sie unter [Hosts](/help/main/administrating-target/hosts.md#hosts). |
| Dem Kontrollerlebnis ist kein Traffic zugeordnet | Stellen Sie sicher, dass Sie ein Erlebnis mit Traffic als Kontrollerlebnis verwenden. Weitere Informationen zum Aktualisieren einer **[!UICONTROL Automated Personalization]**-Aktivität und zum Ändern des Kontrollerlebnisses in ein Erlebnis, das Traffic erhält, finden Sie unter [Kontrollerlebnis auswählen](/help/main/c-activities/t-automated-personalization/experience-as-control.md). |

So korrigieren Sie eine der Ursachen in den Berichtseinstellungen:

1. Klicken Sie auf **[!UICONTROL Aktivitäten]**, wählen Sie die gewünschte Aktivität aus der Liste aus und klicken Sie auf die Registerkarte **[!UICONTROL Berichte]**.
1. Klicken Sie auf das Zahnradsymbol, um die Berichteinstellungen zu konfigurieren.

   ![Dialogfeld für A/B-Einstellungen](/help/main/c-reports/c-report-settings/assets/ab_settings_dialog.png)

1. Aktualisieren Sie die entsprechende Einstellung:

   * Wählen Sie aus der Dropdown-Liste **[!UICONTROL Kontrolle]** ein Erlebnis aus, das Traffic erhält.
   * Wählen Sie aus der Dropdownliste **[!UICONTROL Umgebung]** die Option **[!UICONTROL Produktion]** aus.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

+++

+++ Der Traffic, der zwischen Erlebnissen aufgeteilt wird, ist in einer A/B- oder MVT-Aktivität uneinheitlich

Beispielsweise ist die Traffic-Aufteilung auf 50/50 oder 25/25/25/25 festgelegt, aber die Verteilung zwischen den Erlebnissen in den Berichten ist sehr unterschiedlich. Es gibt mehrere erklärbare Gründe für eine uneinheitliche Besucherzahl in [!DNL Target]-Berichten:

* Beim ersten Start einer [!DNL Target]-Aktivität kann die Traffic-Verteilung aufgrund der Edge-Knotenarchitektur, die [!DNL Target] zur Optimierung der Erlebnisbereitstellung verwendet, ungleichmäßig sein. Es empfiehlt sich, der Aktivität etwas Zeit einzuräumen, um mehr Daten zu erfassen, und die Verteilung normalisiert sich. Weitere Informationen zur Architektur von [!DNL Adobe Target] und zu den Edge-Knoten finden Sie unter [Funktionsweise von Adobe Target](/help/main/c-intro/how-target-works.md).
* [!DNL Target] ist ein besucherbasiertes System, und die Traffic-Verteilung für einen A/B- oder MVT-Test wird auf Besucherebene zugewiesen. Wenn Sie sich in [!DNL Target] oder [!DNL Analytics] befinden und die Metrik **[!UICONTROL Besuche]** verwenden, kann die Traffic-Verteilung daher ungleichmäßig aussehen, da bestimmte Besucher möglicherweise mehrere Besuche haben. Besucher ist die Standardmetrik zur Normalisierung der Leistung einer Aktivität.
* Die Best Practice für A/B- und MVT-Tests besteht darin, den Traffic gleichmäßig zu verteilen. Eine Änderung der Traffic-Verteilung zwischen Erlebnissen während eines Tests (z. B. von 90/10 auf 50/50) kann zu unterschiedlichen Besucherzahlen in den Erlebnissen führen. Die Erfahrung mit geringerem Traffic wird möglicherweise nie „nachholen“.

Wenn Sie diese Best Practices befolgen und die Traffic-Aufteilung sich im Laufe der Zeit nicht normalisiert, überprüfen Sie Folgendes:

* Verwenden Sie die neueste at.js-Bibliothek? Weitere Informationen zur aktuellen Version und den zugehörigen Versionshinweisen finden Sie unter [at.js-Versionsdetails](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=de){target=_blank}.
* Ist es ein Umleitungstest? Ein falscher Zeitpunkt für die Tags, die auf der Seite ausgelöst werden, kann zu ungleichmäßigen Traffic-Unterteilungen führen, insbesondere wenn [!DNL Analytics] die Datenquelle einer [!DNL Target]-Aktivität ist. Weitere Informationen zur Behebung einer ungleichmäßigen Traffic-Verteilung bei einer Umleitungsaktivität mit Analytics for Target (A4T) finden Sie unter [Umleitungsangebote - A4T-FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reporting-frequently-asked-questions.md}}
