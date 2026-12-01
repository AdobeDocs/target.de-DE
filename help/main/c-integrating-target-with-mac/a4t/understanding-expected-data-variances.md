---
keywords: Datenabweichungen; Analytics; Unterschiede; Varianz; a4t; Analytics für Target; Analytics als Berichtsquelle; Diskrepanzen; Diskrepanz
description: Erfahren Sie mehr über die erwarteten Datenabweichungen zwischen Adobe [!DNL Target] und Analytics, wenn Sie Analytics nicht für [!DNL Target] (A4T) verwenden. Dadurch wird die Datenabweichung vollständig beseitigt.
title: Erwartete Datenabweichungen zwischen Target und Analytics
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 9e63f309-8ec1-4ed5-a1f9-6c3098a7b8f6
TQID: 'https://experienceleague.adobe.com/ElzOVANCbFvKaQX5D9-gyhWTjAA1rRU1BZZj-tkpdQg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '722'
ht-degree: 15%
---
# Erwartete Datenabweichungen zwischen [!DNL Target] und [!DNL Analytics] {#expected-data-variances}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie mehr über die Datenvarianzen, die zwischen [!DNL Adobe Target] und [!DNL Adobe Analytics] erwartet werden, wenn [!DNL Analytics] verwendet wird und nicht als Berichtsquelle (A4T) verwendet wird.

>[!ENDSHADEBOX]

Datenabweichungen zwischen [!DNL Target] und [!DNL Analytics] sind zu erwarten, wenn Analytics *nicht* als Berichtsquelle verwendet wird. A4T reduziert Datenabweichungen erheblich.

## Erwartete Datenabweichung bei Verwendung von A4T {#expected-using-a4t}

Bei A4T verwenden sowohl [!DNL Analytics] als auch [!DNL Target] Berichte zu Aktivitäten ausschließlich [!DNL Analytics]-Daten, sodass zwischen den Lösungen in [!DNL Target] Aktivitätsberichten nur geringe Abweichungen bestehen. Unter bestimmten Umständen vergleichen Kundinnen und Kunden jedoch [!DNL Target]-Daten mit [!DNL Analytics]-Daten außerhalb des Bereichs der A4T-Integration und haben daher die in diesem Abschnitt beschriebenen Varianzprobleme.

A4T ermöglicht die Möglichkeit, dass ein [!DNL Target]-Treffer (Seitenanfang) auftritt, jedoch kein [!DNL Analytics]-Treffer (Seitenende). Beispielsweise lädt ein Besucher die Seite, schließt jedoch den Browser, bevor der Aufruf [!DNL Analytics] ausgelöst wird. In diesen Fällen schließt A4T den Treffer [!DNL Target] aus den Daten aus. Wenn zugelassen wird, dass [!DNL Target] Treffer (wieder oben auf der Seite) als [!DNL Analytics] Treffer gezählt werden, wenn kein tatsächlicher [!DNL Analytics]-Aufruf erfolgt, entstehen Inkonsistenzen mit dem Datensatz in [!DNL Analytics] (Besucherinflation usw.).

Wenn in [!DNL Target] ein Umleitungstest eingerichtet wurde, um den Traffic 50/50 (oder 25/25/25/25 usw.) zu teilen, ist das Benutzerverhalten möglicherweise nicht gleichmäßig verteilt. Eine ungleiche Aufteilung bedeutet, dass eine Benutzergruppe einen [!DNL Analytics]-Aufruf auf der Landingpage nicht häufiger ausführen konnte als die anderen Gruppen. Dieser Fehler beim Ausführen des [!DNL Analytics]-Aufrufs für eine Gruppe hat dazu geführt, dass der Treffer [!DNL Target] für diesen Benutzer ausgeschlossen wurde, wodurch die Ungleichheit entstanden ist.

Adobe hofft, dieses Problem in Zukunft lösen zu können, wenn Adobe-Teams auf A4T in der Adobe Experience Platform hinarbeiten. Adobe-Teams bestimmen, wie diese verschiedenen Ereignisse, die zu unterschiedlichen Zeiten auf der Seite auftreten, verarbeitet werden sollen.

## Erwartete Datenabweichung bei Nichtverwendung von A4T {#expected-not-using-a4t}

Wenn [!DNL Analytics] nicht als Berichtsquelle verwendet wird, hängt die erwartete Varianz davon ab, wie die beiden Systeme zählen.

| Variance | Beschreibung |
|---|---|
| 15-20% | Normal, auch mit ähnlichen Datensätzen. |
| 35-50% | Möglich mit Systemen, die unterschiedlich zählen. |
| Höher | Manchmal können die Abweichungen sogar noch größer sein. |

Auch wenn sich die Daten selbst deutlich unterscheiden, stimmen die Trends in der Regel überein. Solange die Unterschiede und Trends konsistent bleiben, bleiben die Daten gültig und nützlich. Sind Unterschiede und Trends inkonsistent, könnte das auf falsche Einstellungen hindeuten. Wenden Sie sich in diesem Fall an den Kundenbetreuer, um Unterstützung zu erhalten.

[!DNL Analytics] verwendet ein auf Besuchen und Transaktionen basierendes System, wohingegen besucherbasierte Metriken verwendet. [!DNL Target] Wenn ein Besucher eine Seite öffnet, wird dies in [!DNL Analytics] als Besuch gezählt, aber [!DNL Target] zählt den Besuch erst, wenn die in der Aktivität festgelegten Bedingungen erfüllt sind.

Berichte in [!DNL Target] zeigen die Leistung basierend auf der bei der Definition der Aktivität ausgewählten Konversions-Mbox. Diese Konversions-Mbox-Daten werden jedoch nicht an [!DNL Analytics] gesendet, die ihre eigenen Konversionsvariablen hat, wie von der Tagging-Implementierung von [!DNL Analytics] definiert. Wenn identische Daten erwartet werden (z. B. wenn die Bestellbestätigungsseite einer retailer sowohl eine Konversions-Mbox als auch ein [!DNL Analytics] Kaufereignis enthält), können die Daten aufgrund der Platzierung dieser Tags unterschiedlich sein. Im Allgemeinen sind die Trends in den Berichten der beiden Produkte ähnlich.

Erwartete Datenabweichungen können sowohl technischer als auch geschäftlicher Natur sein.

### Beispiele für technische Abweichungen {#section_C3B50ED2E2F9416FAC91437CF1A87369}

Datenabweichungen können durch folgende technische Unterschiede entstehen:

* [!DNL Target] Besucherinnen und Besucher müssen Cookies und JavaScript zulassen.
* Cookies von Erstanbietern und Drittanbietern werden unterschiedlich verarbeitet. Daher stimmen die Daten von diesen Cookie-Typen nicht überein.
* Relative Position von Tags auf Seiten und „Leckage“, die durch Besuchende verursacht werden, die die Seite verlassen, bevor sie vollständig geladen ist.
* Überlegungen zur Zeitzone.
* Unterschiede, in denen Geräte gezählt werden können.

### Beispiele für geschäftliche Abweichungen {#section_2E1EB5E15BB64A1A80E4CDB1A5062AEE}

Datenabweichungen können durch die folgenden geschäftlichen Unterschiede entstehen:

* Unterschiede zwischen Besucher- und Besuchsmetriken.
* Beim Targeting von Aktivitäten sind einige Besucher ausgeschlossen.
* Eine einzelne Mbox auf mehreren Seiten, wobei Besucher auf jeder dieser Seiten gezählt werden.
* Aktivitätsprioritäten können einige Besucher einschließen und andere auf einer Seite ausschließen.
* Besucherinnen und Besucher, die einmal konvertiert haben, können erneut gezählt werden, wenn sie die Aktivität erneut aufrufen.
* [!DNL Analytics] zählt alle Konversionen für alle Besuche und Besucher, aber [!DNL Target] zählt Konversionen nur für die Besuche und Besucher, die in der Aktivität enthalten sind.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-understanding-expected-data-variances.md}}
