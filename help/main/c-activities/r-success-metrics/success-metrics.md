---
keywords: Targeting;Erfolg;Konversionsmetrik;Seitenbewertungsmetrik;Seitenansichtsmetrik;Umsatzmetriken;Zeit vor Ort-Metrik;geschätzter Wert;erweiterte Einstellungen;Erfolgsmetriken;erweiterte Einstellungen;Abhängigkeit;Abhängig;Anzahl inkrementieren und Benutzer in Aktivität halten;Anzahl inkrementieren, Benutzer freigeben und erneuten Eintritt erlauben;Anzahl inkrementieren, Benutzer freigeben und Erneuten Eintritt sperren
description: Erfahren Sie mehr über Erfolgsmetriken, mit denen Sie den Erfolg einer Aktivität ermitteln können. Zu den Erfolgsmetriken gehören Konversionen, Umsatz, Seitenansichten, benutzerdefinierte Punktzahl und Zeit vor Ort.
title: Was sind Erfolgsmetriken?
feature: Success Metrics
role: User
level: Beginner, Intermediate
exl-id: 38d5314d-4950-4106-a058-0d221faf5a24
TQID: 'https://experienceleague.adobe.com/utsuikYtBrKHv0bbdIu1KmlFyjXMgoC-2yaOP3-QJr8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1507'
ht-degree: 16%
---
# [!UICONTROL Erfolgsmetriken] {#success-metrics}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie mehr über die Erfolgsmetriken, die in [!DNL Adobe Target] verfügbar sind (Konversion, Umsatz und Interaktion), wie Sie benutzerdefinierte Metriken erstellen und wie die erweiterten Einstellungen die Art und Weise ändern, wie eine Metrik gezählt wird.

>[!ENDSHADEBOX]

Erfolgsmetriken in [!DNL Adobe Target] sind wichtige Indikatoren, mit denen die Leistung Ihrer Aktivitäten gemessen werden kann. Diese Metriken erfassen wichtige Geschäftsergebnisse wie Konversionen, Umsatz pro Besucher und Kundeninteraktion, sodass Sie die Auswirkungen bestimmter Erlebnisse oder Angebote bewerten können.

Sie können beispielsweise verfolgen, ob eine neue Promotion den Umsatz pro Besucher steigert oder zu mehr Artikeln führt, die zum Warenkorb hinzugefügt werden. Erfolgsmetriken helfen auch dabei, Probleme in Benutzerflüssen wie Registrierungs-, Checkout- oder Kaufprozessen zu identifizieren und liefern gleichzeitig Einblicke in das gesamte Besucherverhalten.

* [Verfügbare Erfolgsmetriken](#overview): Konversion, Umsatz und Interaktion
* [Benutzerdefinierte Erfolgsmetriken](#custom-metrics)
* [Erweiterte Einstellungen](#section_7CE95A2FA8F5438E936C365A6D43BC5B): Abhängigkeiten, was passiert nach einem Ziel und wie die Anzahl erhöht wird

## Verfügbare Erfolgsmetriken {#overview}

In [!DNL Target] sind Erfolgsmetriken mit empfohlenen Einstellungen vorkonfiguriert, um genaue Berichte und ein effektives Tracking sicherzustellen.

Standardmäßig verwenden Konversionsereignisse die Einstellung **[!UICONTROL Anzahl erhöhen und Benutzer in Aktivität belassen].** Diese Einstellung bedeutet, dass jeder Besucher nur einmal als Konversion gezählt wird. Es werden keine wiederholten Konversionen gezählt. Diese Besucher sehen während ihrer gesamten Sitzung weiterhin den Aktivitätsinhalt.

Bei Umsatzmetriken, die dieselbe Einstellung verwenden, protokolliert nur die erste Bestellung eines Besuchers Bestelldetails. Nachfolgende Bestellungen erhöhen zwar die Konversionsanzahl, tragen aber nicht zu umsatzbasierten Metriken wie **[!UICONTROL Umsatz pro Besucher (RPV)]**, **[!UICONTROL Durchschnittlicher Bestellwert (AOV)]** oder [!DNL Total Sales] bei. Diese zusätzlichen Bestellungen sind auch aus dem Bericht **[!UICONTROL Bestelldetails]** ausgeschlossen.

>[!NOTE]
>
>Für Aktivitäten, die [Analytics als Berichtsquelle](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) verwenden, verwendet die Zielmetrik immer die Einstellungen &quot;**[!UICONTROL Anzahl erhöhen und Benutzer in Aktivität behalten]**&quot; und &quot;**[!UICONTROL Bei jeder Impression]**&quot;. Diese Einstellungen sind *nicht* konfigurierbar.

Die folgenden Erfolgsmetriken können im Abschnitt **[!UICONTROL Berichterstellungseinstellungen]** auf der Seite **[!UICONTROL Aktivitätseinstellungen]** unter dem Schritt **[!UICONTROL Ziele und Einstellungen]** konfiguriert werden.

| Erfolgsmetrik | Messungsansatz | Definition |
|--- |--- |--- |
| **[!UICONTROL Konversion]** | Konversionsbasiert | Eine Konversion liegt vor, wenn ein Besucher eine von Ihnen definierte Aktion auf Ihrer Site ausführt, z. B. <ul><li>Seite angezeigt</li><li>Mbox angezeigt</li><li>Klicks auf ein Element</li></ul>Eine Konversion kann einmal pro Besucher oder jedes Mal gezählt werden, wenn ein Besucher eine Konversion abschließt. |
| **[!UICONTROL Umsatz]** | Konversionsbasiert | Durch den Besuch generierter Umsatz. Sie können nur eine einzige Umsatzmetrik auswählen, die auf einer angezeigten Mbox basiert. Die Umsatzansicht (RPV, AOV, Gesamtumsatz oder Bestellungen) wird im Abschnitt **[!UICONTROL Berichte]** und nicht während der Aktivitätseinrichtung ausgewählt. Siehe [Wechseln zwischen Ansichten für Umsatzberichte](#revenue-views). |
| **[!UICONTROL Interaktion]** | Interaktionsbasiert | Interaktion, die durch den Besuch generiert wurde. Sie können aus den folgenden Interaktionsmetriken auswählen:<ul><li>**[!UICONTROL Seitenansichten]**: Jeder eindeutige Besuch wird als Konversion gezählt.</li><li>**[!UICONTROL Benutzerdefinierte Punktzahl]**: Aggregierte Punktzahl basierend auf dem Wert, der den auf der Website besuchten Seiten zugewiesen wurde, und zwar ab dem Punkt, an dem der Besucher die erste Anzeige [!DNL Target]-Anfrage der Aktivität zum ersten Mal sieht. Siehe [Erfassungsergebnis](/help/main/c-activities/r-success-metrics/capture-score.md).</li><li>**[!DNL Time on Site]**: Zeit, die mit dem Besuch verbracht wurde (in Sekunden) ab dem Punkt, an dem der Besucher die erste Anzeige-[!DNL Target]-Anfrage der Aktivität sieht, um die letzte Seite mit einer Anfrage in der Sitzung zu laden.</li></ul> |

Bei interaktionsbasierten Metriken (im Gegensatz zu konversionsbasierten und umsatzbasierten Metriken) müssen sich Besucher bei jedem Besuch erneut für die Aktivität qualifizieren, um die Anzahl für diese Sitzung zu erhöhen. Die zugehörige Metrik steigt nach erneuter Qualifikation und endet mit dem Ende der jeweiligen Besuchersitzung. Sitzungen enden nach einer Inaktivität von 30 Minuten. Daher werden die Ergebnisse beim Testen nicht sofort angezeigt. Alle Ergebnisse dieser Sitzung sind jedoch innerhalb weniger Minuten nach dem Ende der Sitzung verfügbar.

## Benutzerdefinierte Erfolgsmetriken {#custom-metrics}

Sie können auch benutzerdefinierte Erfolgsmetriken erstellen. Wählen Sie nach Auswahl der Erfolgsmetrik die Aktion, die von einem Besucher unternommen wurde, um das Ziel zu erreichen. Wählen Sie beispielsweise eine **[!UICONTROL Konversions]**-Metrik aus, legen Sie sie so fest, dass sie einmal pro Besucher gezählt wird, und legen Sie dann fest, ob der Erfolg erzielt wird, wenn ein Besucher eine bestimmte Seite (oder eine Reihe von Seiten) aufruft, eine bestimmte [!DNL Target]-Anfrage aufruft oder auf einen bestimmten Link klickt. Die Schritte finden Sie unter [Festlegen von Metriken](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-set-metrics.md).

Wenn diese Option aktiviert ist, liefert das Feld **[!UICONTROL Geschätzter Wert einer Konversion]** einen Wert für Ihr Ziel, aber nicht für andere Metriken:

* Der Wert ermöglicht es [!DNL Target], eine geschätzte Steigerung des Umsatzes zu berechnen.
* Das Feld ist optional. Der inkrementelle Umsatz für eine andere Metrik als Umsatz kann jedoch ohne dieses Feld nicht berechnet werden.
* Das Feld ist für die Metriken **[!UICONTROL Seitenbewertung]** nicht verfügbar.
* Für alle Umsatzmetriken (**[!UICONTROL Umsatz pro Besucher]**, **[!UICONTROL Durchschnittlicher Bestellwert]**, **[!UICONTROL Gesamtumsatz]** und **[!UICONTROL Bestellungen]**) verwendet die Schätzung **[!UICONTROL Umsatz pro Besucher]**. Der Datentyp ist eine Währung.

Weitere Informationen finden Sie unter [Schätzen der Umsatzsteigerung](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md).

Die Erfolgsmetriken, die Sie für Ihre Aktivität auswählen, sind in den Berichtseinstellungen verfügbar, wenn Sie einen Bericht für die Aktivität anzeigen. Einige Metriken, z. B. **[!UICONTROL Benutzerdefinierte Punktzahl]** und **[!UICONTROL Umsatz pro Besucher]**, erfordern eine benutzerdefinierte Implementierung, die Informationen wie Bestellsummen und Auftrags-IDs weitergibt.

### Wechseln zwischen Ansichten für Umsatzberichte {#revenue-views}

Umsatzberichte werden standardmäßig in der Ansicht **[!UICONTROL Umsatz pro Besuch (Revenue per Visit, RPV)]** geöffnet, sodass während der Einrichtung der Aktivität keine Auswahl erforderlich ist. Sie können jederzeit zu einer anderen Ansicht wechseln, während Sie die Ergebnisse überprüfen.

So wechseln Sie zwischen Ansichten für Umsatzberichte:

1. Öffnen Sie Ihre **[!UICONTROL Aktivität]** und navigieren Sie zum Abschnitt **[!UICONTROL Berichte]**.

1. Klicken Sie auf ![](assets/Smock_Gears_18_N.png) und wählen Sie die erforderliche Metrikansicht aus:

   * **[!UICONTROL Umsatz pro Besucher (RPV)]**
   * **[!UICONTROL Durchschnittlicher Bestellwert (AOV)]**
   * **[!UICONTROL Gesamtumsatz]**
   * **[!UICONTROL Bestellrate]**

   ![](assets/change-view.png)

**[!UICONTROL Umsatz pro Besuch (RPV)]** bleibt die angezeigte Ansicht, es sei denn, es wird eine andere Option ausgewählt. Diese Auswahl betrifft nur die im Bericht angezeigte Metrik und hat keinen Einfluss auf die Versandmetriken.

## Erweiterte Einstellungen {#section_7CE95A2FA8F5438E936C365A6D43BC5B}

Mit den erweiterten Einstellungen können Sie verwalten, wie Sie Erfolg messen. Zu den Optionen gehören das Hinzufügen von Abhängigkeiten, die Auswahl, ob der Benutzer in der Aktivität bleiben oder entfernt werden soll, und die Auswahl, ob die Metrik einmal pro Eintritt oder bei jeder Impression gezählt werden soll.

Um auf die **[!UICONTROL erweiterten Einstellungen]** zuzugreifen, klicken Sie auf das Symbol **[!UICONTROL Weitere Aktionen]** (![Symbol für weitere Aktionen](/help/main/assets/icons/MoreSmallListVert.svg) ) und dann auf **[!UICONTROL Erweiterte Einstellungen]**.

![Menü „Erweiterte Einstellungen“](/help/main/c-activities/r-success-metrics/assets/advanced-settings-refresh.png)

>[!NOTE]
>
>Wenn Sie [!DNL Adobe Analytics] als Ihre Berichterstellungsquelle verwenden, werden die Einstellungen vom [!DNL Analytics]-Server verwaltet. Die Option **[!UICONTROL Erweiterte Einstellungen]** ist nicht verfügbar. Weitere Informationen finden Sie unter [Adobe Analytics als Berichtsquelle für Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

Weitere Informationen zu den Optionen &quot;**[!UICONTROL Was passiert, wenn ein Benutzer auf dieses Ziel trifft]**&quot; und &quot;**[!UICONTROL Wie wird die Anzahl erhöht]**&quot;, finden Sie unter [Was passiert, wenn ein Benutzer auf diese Zielmetrik trifft?](#what-happens).

### Abhängigkeit hinzufügen {#add-dependency}

Sie können die erweiterten Einstellungen verwenden, um abhängige Erfolgsmetriken zu erstellen, wobei eine Metrik nur inkrementiert wird, wenn ein Besucher zuerst eine andere Metrik erreicht. So kann eine Testkonversion zum Beispiel nur dann gültig sein, wenn ein Besucher das Angebot anklickt oder auf eine bestimmte Seite gelangt, bevor die Konversion erfolgt.

Die Abhängigkeitsfunktion wird *nicht* unterstützt für Folgendes:

* **[!UICONTROL Recommendations]**-Aktivitäten. Diese Funktionalität wird für alle anderen Aktivitätstypen unterstützt.
* Wenn Sie [Analytics als Berichtsquelle](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) verwenden.
* Metriktyp „Angezeigte Seite“.
* Metriktyp „Elementklick“ für Visual Experience Composer (VEC)-Aktivitäten.
* Eine Erfolgsmetrik, deren erweiterte Option **[!UICONTROL Wie wird die Anzahl erhöht]**, wird auf „Jede Impression“ oder „Jede Impression (ohne Aktualisierungen)“ gesetzt, wenn eine andere Metrik davon abhängt.

  Wenn eine Erfolgsmetrik so eingestellt ist, dass sie bei jeder Impression erhöht wird, zählt [!DNL Target] den Besucher jedes Mal neu, wenn er diese Erfolgsmetrik besucht. [!DNL Target] setzt dann die Erfolgsmetrik „Mitgliedschaft“ auf 0 zurück, damit sie wieder auf die nächste Impression zählen kann. Wenn also eine andere Metrik erfordert, dass diese Metrik zuerst gesehen werden muss, erkennt [!DNL Target] nie, dass der Benutzer die erste Metrik gesehen hat.

Abhängige Erfolgsmetriken werden in den folgenden Fällen nicht konvertiert:

* Im Fall einer gegenseitigen Abhängigkeit, bei der Metrik1 von Metrik2 und Metrik2 von Metrik1 abhängt, kann keine der beiden Metriken umgewandelt werden.
* **[!UICONTROL Automated Personalization]**-Aktivitäten geben Benutzer frei und starten die Aktivität neu, wenn die Konversionsmetriken erreicht sind, sodass keine von der Konversionsmetrik abhängigen Metriken konvertiert werden.

### Was passiert, wenn ein Benutzer auf diese Zielmetrik trifft? {#what-happens}

Verwenden Sie die erweiterten Einstellungen, um festzulegen, was geschehen soll, wenn ein Benutzer die Sollmetrik erreicht. In der folgenden Tabelle sind die verfügbaren Optionen aufgeführt:

| Ein Benutzer findet diese Sollmetrik vor | Optionen |
|--- |--- |
| **[!UICONTROL Anzahl erhöhen und Benutzer in Aktivität belassen]** | Angeben, wie die Anzahl erhöht wird:<ul><li>Einmal pro Teilnehmer (Standard)</li><li>Bei jeder Anzeige, einschließlich Seitenaktualisierungen</li><li>Bei jeder Anzeige</li></ul> |
| **[!UICONTROL Anzahl erhöhen, Benutzer freigeben und erneuten Eintritt erlauben]** | Wählen Sie das Erlebnis aus, das der Besucher sieht, wenn er erneut die Aktivität aufruft:<ul><li>Gleiches Erlebnis (Standard)</li><li>Ein zufällig ausgewähltes Erlebnis</li><li>Ein noch nicht gesehenes Erlebnis</li></ul> |
| **[!UICONTROL Anzahl erhöhen, Benutzer freigeben und von erneutem Eintritt ausschließen]** | Festlegen, was der Benutzer anstelle des Aktivitätsinhalts sieht:<ul><li>Gleiches Erlebnis, ohne Tracking (Standard)</li><li>Den Standardinhalt oder den Inhalt einer anderen Aktivität</li></ul> |

>[!NOTE]
>
>Wenn Sie eine Metrik für eine der **[!UICONTROL Optionen zum Inkrementieren der Anzahl]** (oben erwähnt) konfigurieren, wird die Metrikanzahl nur einmal pro Teilnehmer auf Besucherebene korrekt inkrementiert. Die Metrikanzahl erhöht sich einmal pro Besuch für jede neue Sitzung auf Besuchsebene.

### Wie wird die Anzahl erhöht? {#count-increment}

Wählen Sie das gewünschte Verhalten aus:

* Einmal pro Teilnehmer
* Bei jeder Impression (ohne Seitenaktualisierungen)
* Bei jeder Anzeige

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-r-success-metrics-success-metrics.md}}
