---
keywords: FAQ; häufig gestellte Fragen; Analytics für Target; a4T; Steigerung; Ad-hoc; Report Builder; Konfidenz
description: Hier finden Sie Antworten auf Fragen zur Steigerung und Konfidenz bei der Verwendung von Analytics für [!DNL Target] (A4T). A4T ermöglicht das Analytics-Reporting für [!DNL Target] Aktivitäten.
title: Steigerung und Konfidenz – Häufig gestellte Fragen zu A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 42fd179b-944a-4a0a-b299-85ea4a7ea244
TQID: 'https://experienceleague.adobe.com/QirHdzsM8SfNeGdQPEPM51KUqD5TDFUQmaB4th4-htY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 4%
---
# Steigerung und Konfidenz – Häufig gestellte Fragen zu A4T {#a4t-faq-lift-and-confidence}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie die Antworten auf häufig gestellte Fragen zu Steigerung und Konfidenz, wenn [!DNL Analytics] als Berichtsquelle für [!DNL Target] (A4T) verwendet wird.

>[!ENDSHADEBOX]

Diese Seite beantwortet häufig gestellte Fragen zur Steigerung und Konfidenz, wenn [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) verwendet wird.

+++ Offline-Berechnungen für A4T

Offline-Berechnungen können für A4T durchgeführt werden, sie erfordern jedoch einen Schritt mit Datenexporten in [!DNL Analytics]. Weitere Informationen finden Sie unter [Statistische Berechnungen in A/Bn-Tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Berechnen von Steigerung und Konfidenz

**Steigerung** ist die prozentuale Differenz zwischen den Ergebnissen der Kontrollseite und einer erfolgreichen Testvariante.

**Konfidenz** ist eine Wahrscheinlichkeit, ausgedrückt als Prozentsatz, die gleich `1 - p-value` ist, wobei `p-value` aus einem t-Test berechnet wird. Weitere Informationen finden Sie unter [Statistische Berechnungen in A/Bn-Tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Anstieg und Konfidenz für berechnete Metriken nicht verfügbar

Berechnete Metriken werden derzeit in Funktionen für Steigerung und Konfidenz nicht unterstützt. [!DNL Analytics] berechnet Metriken auf aggregierter Ebene und nicht auf Besucherebene. Insbesondere die Konfidenz ist eine Berechnung auf Besucherebene.

Nicht berechnete (Standard-)Ereignisse werden bei Steigerung und Konfidenz unterstützt. Sie werden zum Zähler in der Auftriebsfunktion. Der Zähler selbst kann keine Berechnung sein. Der Nenner ist die Normalisierungsmetrik (Impressions, Besuche oder Besucher). Einige Beispiele für Standardereignisse sind Bestellungen, Umsatz, Aktivitätskonversionen, benutzerdefinierte Ereignisse 1-1000 usw. Gängige Optimierungsmetriken wie Konversionsrate (Bestellungen/Besucher) und RPV (Umsatz/Besucher) werden für Steigerung und Konfidenz unterstützt.

Beispiele für nicht unterstützte Metriken oder Anwendungsfälle sind:

* Durchschnittlicher Bestellwert (Umsatz/Bestellung, pro Besucher). AOV wird nicht unterstützt, da der Zähler eine berechnete Metrik ist. Stattdessen wird empfohlen, die beiden beeinflussenden Metriken der AOV zu berücksichtigen: Umsatz pro Besucher und Konversionsrate.
* Berechnete Metriken, die die Summe der Standardereignisse darstellen. Beispielsweise können zehn verschiedene Lead-Formulare in zehn separaten Ereignissen verfolgt und dann hinzugefügt werden, um die Gesamtzahl der Lead-Übermittlungen zu erhalten. Eine empfohlene Methode zum Nachverfolgen dieser Ereignisse besteht darin, ein einzelnes Lead-Übermittlungsereignis in [!DNL Analytics] zu implementieren und dann eine eVar zu verwenden, um den Typ des Lead-Formulars zu erfassen. Diese Methode erfordert weniger Variablen und stellt sicher, dass die einzelne Lead-Übermittlungsmetrik in Steigerung- und Konfidenzfunktionen verwendet werden kann.

+++

+++ Konfidenzberechnungen in A4T

[!DNL Adobe Analytics] behandelt alle Metriken als nicht binär und berechnet daher Konfidenz und p-Werte auf eine Weise, die sich von der Verwendung binärer Metriken in einem regulären t-Test unterscheidet. Insbesondere ermöglichen die von A4T verwendeten Berechnungen jedem Benutzer ein kontinuierliches Metrikergebnis (nicht nur 1 oder 0 für jeden Benutzer), sodass die Varianz (oder damit die Standardabweichung) für jedes Erlebnis entsprechend berechnet werden muss. Extreme Bestellungen werden nicht berücksichtigt. Außerdem wird bei der Konfidenzberechnung keine Bonferroni-Korrektur für mehrere Angebote angewendet.

+++

+++ Steigerung und Konfidenz bei Ad Hoc Analysis und Report Builder

Anstieg und Konfidenz funktionieren nicht in Ad Hoc Analysis oder Report Builder und können für kontinuierliche Variablen nicht manuell berechnet werden. Es ist möglich, sie für binäre Metriken manuell zu berechnen.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
