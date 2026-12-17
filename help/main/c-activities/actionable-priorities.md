---
keywords: Aktivitäten; umsetzbare Prioritäten; Signale; Mitarbeiter; gefährdet; entscheidungsbereit; Trend zum Gewinner; Testkandidaten; Bereinigung
description: Erfahren Sie, wie Sie in Adobe Target mithilfe von umsetzbaren Prioritäten die A/B-Tests, Standorte und Zielgruppen finden, die eine Entscheidung oder eine Aktion benötigen, und wie Sie diese mit einem Kollegen diagnostizieren können.
title: Umsetzbare Prioritäten
feature: Activities
role: User
level: Beginner
source-git-commit: 1380dfccf4f09fe66e5ff00072d43a6cc24cf69f
workflow-type: tm+mt
source-wordcount: '1803'
ht-degree: 0%
---
# Umsetzbare Prioritäten {#actionable-priorities}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie **[!UICONTROL umsetzbare Prioritäten]** verwenden können, um die Signale zu überprüfen, die [!DNL Adobe Target] über Ihre Live-Tests, Standorte und Zielgruppen aussendet, und wie Sie diese mit einem Kollegen diagnostizieren können.

>[!ENDSHADEBOX]

Die Funktion **[!UICONTROL Umsetzbare Prioritäten]** zentralisiert die Situationen in Ihrem [!DNL Target]-Konto, die eine Entscheidung oder Aktion erfordern, wodurch die Notwendigkeit entfällt, jede Aktivität einzeln zu überprüfen. Täglich analysiert [!DNL Target] die Daten Ihres Kontos und generiert ein Signal für jede erkannte Situation. Jedes Signal wird als Karte angezeigt, die die Situation beschreibt und den nächsten Schritt empfiehlt.

Um auf dieses Menü zuzugreifen, wählen Sie **[!UICONTROL Aktivitäten]** > **[!UICONTROL Umsetzbare Prioritäten]** aus.

![](assets/actionable-priorities-1.png)

## [!UICONTROL Erfordert Aufmerksamkeit]

Die Registerkarte **[!UICONTROL Erfordert Aufmerksamkeit]** hilft Ihnen, Ihre Live-Tests zu überwachen, ohne jeden Bericht zu überprüfen. Zwei Situationen kosten Konversionen oder Traffic. Wenn ein Test bereits über ein erfolgreichstes Erlebnis verfügt, aber weiterhin Traffic aufteilt, sehen Teile der Besucher weiterhin die Erlebnisse, die weniger konvertieren. Wenn ein Test zu wenig Traffic für die Anzahl seiner Erlebnisse erhält, erreicht er möglicherweise nie ein eindeutiges Ergebnis, und der Traffic, den er erhält, bringt kein Lernen mit sich. Auf dieser Registerkarte werden diese Tests identifiziert, sodass Sie das erfolgreichste Erlebnis bereitstellen, den Test anpassen oder seine Traffic-Zuordnung ändern können.

![](assets/actionable-priorities-2.png)

Jeder Live-Test wird anhand der folgenden Signale bewertet:

* [Entscheidungsbereit](#decision-ready) für einen Test, der ein erfolgreichstes Erlebnis bietet.
* [Trend zum Gewinner](#trending-to-winner) bei einem Test, dessen führende Erfahrung sich dem Konfidenzschwellenwert nähert.
* [Gefährdet](#at-risk) für einen Test, der wahrscheinlich kein eindeutiges Ergebnis liefert.

Jeder Test erhält höchstens eines dieser Signale.

Die Signale auf dieser Registerkarte gelten nur für die folgenden A/B-Tests:

* Manuelle A/B-Tests, die live sind, die vor mindestens 14 Tagen zum ersten Mal aktiviert wurden und die kein Enddatum oder Enddatum in der Zukunft haben.
* Tests, die die statistische Standardmethode [!DNL Target] verwenden. Tests, die Bayes&#39;sche Berichte verwenden, sind ausgeschlossen.
* Tests mit einer Konversions- oder Umsatzzielmetrik.
* Tests, die [[!DNL Analytics for Target] (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) als Berichtsquelle verwenden, werden anhand von [!DNL Analytics]-Daten ausgewertet.
* Tests, die [[!DNL Customer Journey Analytics]](../c-integrating-target-with-mac/cja/target-reporting-in-cja.md) als Berichtsquelle verwenden, werden anhand von [!DNL Customer Journey Analytics]-Daten ausgewertet.

Ein Erlebnis wird erst dann mit dem Kontrollerlebnis verglichen, wenn es mindestens 1.000 Besucher empfangen hat.

### [!UICONTROL Entscheidungsbereit]

![](assets/actionable-priorities-3.png)

Dieses Signal zeigt an, dass ein Test ein erfolgreichstes Erlebnis hat. Ein Challenger gilt als Gewinner, wenn er die folgenden Bedingungen erfüllt:

* Es übertrifft die Kontrolle bei der Zielmetrik um mindestens 1 %.
* Sie erreicht ein Konfidenzniveau von mindestens 95 %. Dieser Schwellenwert steigt mit der Anzahl der Erlebnisse im Vergleich, beispielsweise auf 97,5 % bei einem Test mit drei Erlebnissen.
* Ihr Konfidenzniveau blieb in den letzten beiden wöchentlichen Prüfungen bei oder über dem Schwellenwert.
* Der Test hat die Stichprobengröße eines ordnungsgemäß geplanten Tests erreicht.

Solange der Test weiterhin Traffic aufteilt, werden Besucher, die sich besser auf das erfolgreichste Erlebnis umstellen würden, zu anderen Erlebnissen weitergeleitet. Es wird empfohlen, das erfolgreichste Erlebnis auf dem gesamten Traffic bereitzustellen, um die Verbesserung zu gewährleisten. Wenn Sie stattdessen den Test beenden, sehen Ihre Besucher Ihre Standardinhalte, die sich möglicherweise vom Kontrollerlebnis unterscheiden.

Jede Karte zeigt die Konfidenz an, die das erfolgreichste Erlebnis und die empfohlene Aktion erreicht haben. Der Wert **[!UICONTROL Steigerung]** gibt an, wie viel besser das erfolgreichste Erlebnis als das Steuerelement funktioniert (in Prozent des Kontrollwerts).

Um den Rollout des erfolgreichsten Erlebnisses mit Kollegen vorzubereiten, wählen Sie **[!UICONTROL Rollout mit Kollegen planen]** auf der Karte aus.

In folgenden Fällen wird das Signal noch nicht generiert:

* Die Konfidenz überschreitet den Schwellenwert, der Test hat jedoch nicht den geplanten Stichprobenumfang erreicht.
* Die Konfidenz hat den Schwellenwert nur in der aktuellen Woche überschritten, und der Test hat Daten von mindestens zwei Wochen.
* Die Konfidenz ist unter den Schwellenwert zurückgegangen.

In diesen Fällen wird das Signal bei einem späteren täglichen Durchlauf erzeugt, sobald die Bedingung erfüllt ist.

### [!UICONTROL Gefährdet]

![](assets/actionable-priorities-4.png)

Dieses Signal zeigt an, dass ein Test mit seiner aktuellen Einrichtung wahrscheinlich kein eindeutiges Ergebnis liefert. Ein Test gilt in den folgenden Fällen als gefährdet:

* Das Steuerelement hat weniger als 1.000 Besucher.
* Keine Erfahrung hat eine Konfidenz von 80 % erreicht, und die Kontrolle hat noch keine Konversionen oder würde mehr als 90 Tage benötigen, um signifikant zu werden.

Für dieses Signal werden nur Tests mit einer Konversionszielmetrik ausgewertet.

Es wird empfohlen, die Traffic-Zuordnung des Tests zu erhöhen, Erlebnisse zu entfernen, sodass sich der Traffic auf weniger Erlebnisse konzentriert, wenn der Test drei oder mehr Erlebnisse umfasst, oder den Testumfang gemeinsam mit dem Testeigentümer zu überprüfen. Wenn der Test keine Besucher empfängt, überprüfen Sie, ob Ort, Zielgruppe und Zeitplan mit Ihrem Live-Traffic übereinstimmen.

Jede Karte zeigt den Namen der Aktivität, die seit der Signalerkennung verstrichene Zeit, den Grund, aus dem der Test gefährdet ist, und die empfohlene Aktion an. Um den Test mit [Mitarbeiter](/help/main/c-intro/coworker-skills.md) zu analysieren, wählen Sie auf der Karte **[!UICONTROL Mit Mitarbeiter]** diagnostizieren aus.

### [!UICONTROL Trend zum Gewinner]

![](assets/actionable-priorities-5.png)

Dieses Signal deutet darauf hin, dass ein Test zwar eine viel versprechende Führungserfahrung hat, sein Ergebnis jedoch noch nicht schlüssig ist. Ein Test gewinnt tendenziell, wenn er die folgenden Bedingungen erfüllt:

* Das führende Erlebnis übertrifft die Kontrolle um mindestens 1 %.
* Ihr Selbstvertrauen beträgt mindestens 80 %, liegt aber unter der Schwelle, die zur Ermittlung eines Gewinners erforderlich ist. Dieser Schwellenwert beträgt 95 % für einen Test mit zwei Erlebnissen und steigt mit der Anzahl der Erlebnisse.
* Das Konfidenzniveau blieb in den letzten vier Wochen innerhalb von 5 Prozentpunkten.
* Der Test hat noch nicht die erforderliche Anzahl von Besuchern erreicht, kann ihn jedoch innerhalb von 90 Tagen erreichen.

Es wird empfohlen, die Aktivität auf [[!UICONTROL Automatische Zuordnung]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) umzustellen. Dadurch wird mehr Traffic an das führende Erlebnis geleitet, während der Test abgeschlossen ist. Dieser Schalter erhöht die Konversionen während des restlichen Tests, liefert jedoch kein schnelleres Ergebnis. Führen Sie einen manuellen A/B-Test durch, wenn Sie alle Erlebnisse in eine Reihenfolge bringen oder ein statistisch signifikantes Ergebnis erzielen möchten.

Jede Karte zeigt den Namen der Aktivität, die seit der Signalerkennung verstrichene Zeit und das führende Erlebnis an, das noch nicht schlüssig ist. Sie können auch die aktuelle **[!UICONTROL Konfidenz]** des führenden Erlebnisses überprüfen. Um den Test mit einem Kollegen zu überprüfen, wählen Sie auf der Karte **[!UICONTROL Mit Kollegen überprüfen]** aus.

## [!UICONTROL Testkandidaten]

Die Registerkarte **[!UICONTROL Testkandidaten]** zeigt Möglichkeiten auf, mit dem Testen oder Personalisieren von Inhalten zu beginnen. Ausgenutzte Standorte, die keine Aktivität verwendet, und gebührenpflichtige Funktionen, die Ihr Konto nicht verwendet, stellen Traffic und Wert dar, die Ihr Optimierungsprogramm noch nicht erfasst. Auf dieser Registerkarte werden diese Opportunitys aufgelistet, sodass Sie entscheiden können, wo Sie Ihre nächste Aktivität erstellen möchten.

Die Registerkarte enthält die folgenden Signale:

* [Testkandidat](#test-candidate) für einen Standort, der erheblichen Traffic erhält, aber keine Aktivität verwendet.
* [Ungenutzte Personalisierung](#unused-personalization) für ein Konto, das Anspruch auf Personalisierungsfunktionen hat, diese jedoch nicht verwendet.

![](assets/actionable-priorities-6.png)

### [!UICONTROL Testkandidat]

Dieses Signal weist darauf hin, dass ein Standort signifikanten Traffic erhält, dieser jedoch von keiner Aktivität verwendet wird, weshalb dieser Traffic nie getestet wurde. Ein Speicherort wird aufgelistet, wenn er die folgenden Bedingungen erfüllt:

* Sie hat in den letzten 90 Tagen durchschnittlich mindestens 10.000 Anfragen pro Tag erhalten.
* Er empfängt weiterhin Traffic, mit mindestens einer Anfrage innerhalb der letzten 14 Tage.
* Es wird von keiner anderen Aktivität als beendeten oder archivierten Aktivitäten verwendet.

Die globale Mbox sowie Mboxes, deren Name Begriffe wie Flag, Funktion, Konfiguration, Tracking oder Parameter enthält, werden ausgeschlossen, da sie nicht zur Bereitstellung von Inhalten verwendet werden.

Es wird empfohlen, einen Test an diesem Speicherort zu erstellen. Ein Test an einem Standort, der bereits Traffic erhält, ist die kostengünstigste Methode, um zu erfahren, welche Inhalte am besten konvertiert werden können.

Jede Karte zeigt den Namen des Speicherorts, die seit der Erkennung des Signals verstrichene Zeit und die Anzahl der Anfragen an, die der Speicherort in den letzten 90 Tagen erhalten hat. Sie können den durchschnittlichen **[!UICONTROL Traffic]** des Standorts in Anfragen pro Tag überprüfen. Um einen Test mit einem Kollegen zu entwerfen, wählen Sie **[!UICONTROL Test mit einem Kollegen]** auf der Karte entwerfen.

### [!UICONTROL Nicht verwendete Personalisierung]

Dieses Signal zeigt an, dass Ihr Konto sowohl für [!DNL Automated Personalization] als auch für [!DNL Recommendations] berechtigt ist, aber keine anderen Aktivitäten als die gelöschten hat. Inaktive, beendete und archivierte Aktivitäten werden berücksichtigt, sodass eine einzelne [!DNL Recommendations]- oder [!DNL Automated Personalization]-Aktivität, die nicht gelöscht wurde, dieses Signal verhindert. Ihr Konto erhält maximal ein Signal dieses Typs.

Es wird empfohlen, eine Aktivität beider Typen zu erstellen, damit die in Ihrer Berechtigung enthaltenen Funktionen Ergebnisse produzieren.

Die Karte zeigt die seit der Erkennung des Signals verstrichene Zeit an und zeigt an, dass Ihr Konto die Personalisierungsfunktionen, auf die es Anspruch hat, nicht verwendet. Um die Personalisierungsoptionen mit dem Kollegen zu erkunden, wählen Sie **[!UICONTROL Mit dem Kollegen erkunden]** auf der Karte aus.

## [!UICONTROL Bereinigung]

Die Registerkarte **[!UICONTROL Bereinigung]** identifiziert die Elemente, die Sie entweder entfernen oder wiederverwenden können. Diese Elemente erfordern keine sofortigen Maßnahmen. Das Banner **[!UICONTROL Bereinigen]** oben auf der Registerkarte fasst die erkannten Elemente zusammen, und die Kachel unter dem Banner zeigt die Anzahl der nicht verwendeten Zielgruppen an.

![](assets/actionable-priorities-7.png)

In dieser Tabelle Ungenutzte Zielgruppen sind die [!DNL Target] Zielgruppen aufgeführt, die die folgenden Bedingungen erfüllen:

* Die Zielgruppe wurde vor mehr als 60 Tagen erstellt und zuletzt geändert.
* Keine Aktivität verwendet die Zielgruppe direkt oder innerhalb einer kombinierten Zielgruppe, es sei denn, es handelt sich um beendete oder archivierte Aktivitäten.

Zielgruppen, die nicht aus der Oberfläche [!DNL Target] gelöscht werden können, z. B. Zielgruppen aus [!DNL Adobe Experience Platform] oder [!DNL Audience Manager], werden ausgeschlossen. In der Liste werden die 20 Zielgruppen angezeigt, die am längsten unverändert geblieben sind, sodass möglicherweise zusätzliche nicht verwendete Zielgruppen vorhanden sind.

Für jede Zielgruppe werden in der Liste die folgenden Informationen angezeigt:

* **[!UICONTROL Erstellungsdatum]**
* **[!UICONTROL Datum der letzten Änderung]**
* **[!UICONTROL Tage seit der Änderung]**: Die Anzahl der Tage seit der letzten Änderung der Zielgruppe. Dieser Wert gibt nicht an, wann eine Aktivität zuletzt für die Zielgruppe verwendet wurde.

Durch das Entfernen nicht verwendeter Zielgruppen kann Ihre Zielgruppenbibliothek einfach navigiert werden. Alternativ können Sie eine Zielgruppe in einem neuen Test wiederverwenden. Select : Der Name einer Zielgruppe, um sie zu öffnen, und dann die [Zielgruppe](/help/main/c-target/c-audiences/audiences.md) in einer Aktivität wiederzuverwenden oder zu löschen. Überprüfen Sie jede Zielgruppe einzeln, bevor Sie sie löschen, und vermeiden Sie das Massenlöschen von Zielgruppen. Um die Liste mit einem Kollegen zu überprüfen, wählen Sie **[!UICONTROL Mit einem Kollegen überprüfen]**.

## Bitte beachten Sie

* Die Signale werden einmal täglich aktualisiert. Jeder Durchgang ersetzt die Signale des Vortages.

* Signale gelten für Ihr gesamtes Konto.

* Jeder Signaltyp zeigt maximal 20 Elemente an. Werden weitere Signale erkannt, werden folgende Punkte beibehalten:

  * **[!UICONTROL Entscheidungsbereit]**: Die Tests mit der höchsten Steigerung.
  * **[!UICONTROL Trend zum Gewinner]** und **[!UICONTROL Gefährdet]**: Die Tests mit dem höchsten täglichen Traffic pro Erlebnis.
  * **[!UICONTROL Testkandidat]**: Die Orte mit der höchsten Anzahl täglicher Anfragen.
  * **[!UICONTROL Nicht verwendete Zielgruppen]**: Die Zielgruppen, die am längsten unverändert geblieben sind.

* Wenn Ihr Zugriff auf bestimmte Arbeitsbereiche beschränkt ist, werden neben den Standort- und Kontosignalen nur die Signale aus diesen Arbeitsbereichen angezeigt.
