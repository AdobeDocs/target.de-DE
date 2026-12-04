---
keywords: FAQ; häufig gestellte Fragen; Analytics für Target; a4T; Weiterleitung; Weiterleitungsangebot; adobe-mc-sdid; adobe_mc_ref
description: Hier finden Sie Antworten auf Fragen zur Verwendung von Umleitungsangeboten bei der Verwendung von Analytics für [!DNL Target] (A4T). A4T ermöglicht das Analytics-Reporting für [!DNL Target] Aktivitäten.
title: Umleitungsangebote – Häufig gestellte Fragen zu A4T
feature: Analytics for Target (A4T)
role: Developer, User
level: Intermediate, Experienced
exl-id: 4706057f-bd8b-4562-94e0-be22b2e19297
TQID: 'https://experienceleague.adobe.com/hB-Umhf7zuD0T13ArxfxId2JA1SAi7siLBdPQklWLmA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1316'
ht-degree: 14%
---
# Umleitungsangebote – Häufig gestellte Fragen zu A4T {#a4t-faq-redirect-offers}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie die Antworten auf häufig gestellte Fragen zur Verwendung von Umleitungsangeboten in Aktivitäten, die [!DNL Analytics] als Berichtsquelle (A4T) verwenden, einschließlich der Anforderungen, der Umleitungs-URL-Parameter und der Datendiskrepanzen.

>[!ENDSHADEBOX]

Diese Seite beantwortet häufig gestellte Fragen zur Verwendung von Umleitungsangeboten, wenn [!DNL Adobe Analytics] als Berichtsquelle für [!DNL Adobe Target] (A4T) verwendet wird.

## Support und Anforderungen

+++ Unterstützung für Umleitungsangebote in A4T

[!DNL Analytics for Adobe Target] (A4T) unterstützt [Umleitungsangebote](/help/main/c-experiences/c-manage-content/offer-redirect.md#task_33C80CD722564303B687948261484F94) mit den folgenden Implementierungen.

| Implementierung | Support |
|---|---|
| [!DNL at.js] | Ja. Die Implementierung muss die unter „Mindestanforderungen für Umleitungsangebote mit A4T“ aufgeführten Mindestanforderungen erfüllen, um Umleitungsangebote in Aktivitäten zu verwenden, die [!DNL Analytics] als Berichtsquelle verwenden. |
| [!DNL Adobe Experience Platform Web SDK] | Ja. A4T über [!DNL Platform Web SDK] unterstützt Umleitungsangebote. |

+++

+++ Mindestanforderungen für Umleitungsangebote mit A4T

Die Implementierung muss folgende Mindestanforderungen erfüllen:

* [!DNL Experience Cloud Visitor ID Service]: [!DNL visitorAPI.js] Version 2.3.0 oder höher.
* [!DNL Adobe Analytics]: [!DNL appMeasurement.js] Version 2.1.
* [!DNL Adobe Target]: [!DNL at.js] Version 1.6.2 oder höher.

Die drei Bibliotheken müssen sowohl auf der Seite mit dem Weiterleitungsangebot als auch auf der Seite, auf die der Besucher umgeleitet wird, enthalten sein.

+++

+++ Unterstützung für Visual Experience Composer und den formularbasierten Experience Composer

Ja, sowohl der [[!UICONTROL Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) als auch der [[!UICONTROL formularbasierte Experience Composer]](/help/main/c-experiences/form-experience-composer.md) werden von [!DNL at.js] und von [!DNL Platform Web SDK] unterstützt, solange die integrierten Umleitungsangebote verwendet werden.

Wenn benutzerdefinierter Code für die Umleitung verwendet wird, müssen die beiden neuen Parameter, die mit Umleitungs-URLs verknüpft sind (`adobe_mc_sdid` und `adobe_mc_ref`, erläutert in [Umleitungs-URL-Parameter](#redirect-url-parameters)), ausgefüllt werden.

+++

+++ Benutzerdefinierte oder HTML-Umleitungsangebote

Nein, ein integriertes Umleitungsangebot muss für Aktivitäten verwendet werden, die [!DNL Analytics] als Berichtsquelle (A4T) verwenden. Dies gilt für [!DNL at.js] und für [!DNL Platform Web SDK]. Aus Sicht von [!DNL Target] sind HTML-Angebote undurchsichtig: [!DNL Target] kann nicht wissen, dass ein bestimmter Teil von HTML JavaScript enthält, das eine Umleitung instanziiert.

+++

## URL-Parameter umleiten {#redirect-url-parameters}

+++ Neue Abfragezeichenfolgen-Parameter zu den Umleitungs-URLs hinzugefügt

Die folgenden Abfrage String-Parameter sind Umleitungsangeboten zugeordnet:

| Parameter | Beschreibung |
|--- |--- |
| `adobe_mc_sdid` | Der Parameter `adobe_mc_sdid` übergibt die Supplemental Data ID (SDID) und die Experience Cloud-Organisations-ID von der Standardseite an die neue Seite. Diese IDs ermöglichen es A4T, die [!DNL Target]-Anfrage auf der Standardseite mit der [!DNL Analytics]-Anfrage auf der neuen Seite zusammenzufügen.<br>Das erwartete Format für die SDID-Übergabe in der URL (für Hybrid-Apps oder von einer App an die Website oder von einer Website an eine andere) ist `ex. adobe_mc_sdid=SDID=123\|MCORGID=123456789@AdobeOrg\|TS=1498569322` |
| `adobe_mc_ref` | Der Parameter `adobe_mc_ref` gibt die verweisende URL der Standardseite an die neue Seite weiter. Bei Verwendung mit AppMeasurement.js Version 2.1 (oder höher) verwendet [!DNL Analytics] diesen Parameterwert als verweisende URL auf der neuen Seite. |

Diese Parameter werden automatisch zu den Umleitungs-URLs hinzugefügt, wenn die integrierten Umleitungsangebote in VEC und der Form-Based Experience Composer verwendet werden und der Besucher-ID-Dienst auf der Seite implementiert ist. Wenn benutzerdefinierter Umleitungs-Code im VEC oder im formularbasierten Composer verwendet wird, müssen diese Parameter mit dem benutzerdefinierten Code übergeben werden.

+++

+++ Warum die verweisende URL an die neue Seite übergeben werden muss

Angenommen, ein Besucher klickt auf einen Link auf [!DNL `www.google.com`] zur Homepage einer Website (`www.mysite.com/index.html`), auf der eine Umleitungsaktivität live ist, und wird dann zu einer neuen Seite (`www.mysite.com/index2.html`) umgeleitet.

Zuvor meldete die [!DNL Analytics]-Anfrage auf der neuen Seite eine verweisende URL von [!DNL `www.mysite.com/index.html`] statt [!DNL `www.google.com`]. Dies führte zu ungenauen Berichten in [!DNL Analytics] im Zusammenhang mit den verweisenden URLs (beispielsweise Marketingkanalberichte). In den Berichten war nicht mehr vorhanden, dass der Besuch von [!DNL `www.google.com`] kam.

Bei [!DNL at.js] Version 0.9.6 (oder höher) und [!DNL AppMeasurement.js] 2.1 (oder höher) meldet die [!DNL Analytics]-Anfrage auf der neuen Seite eine verweisende URL von [!DNL `www.google.com`].

+++

+++ Webserver, die die Parameter aus den URLs entfernen

Arbeiten Sie mit dem IT-Team zusammen, um die Parameter `adobe_mc_sdid` und `adobe_mc_ref` zu ändern.

+++

+++ Umleitungsaktivität ohne A4T und ohne die zusätzlichen Parameter

Verwenden Sie eine benutzerdefinierte Weiterleitung, wenn Folgendes zutrifft:

* A4T wird nicht mit der Umleitungsaktivität verwendet.
* Der Besucher-ID-Dienst ist implementiert.
* Die Parameter dürfen den URLs nicht automatisch hinzugefügt werden.

Als Best Practice kann der Parameter `adobe_mc_ref` jedoch in der URL beibehalten werden, um die Referrer-Informationen korrekt an [!DNL Analytics] zu melden.

+++

+++ Doppelte URL-Kodierung der Parameter adobe_mc_ref und adobe_mc_sdid

Wenn A4T- und Umleitungsangebote verwendet werden, hängt [!DNL Target] die Parameter `adobe_mc_ref` und `adobe_mc_sdid` an die URL an. Diese Werte sind bereits URL-kodiert. Meistens funktioniert alles wie erwartet. Einige Kunden verfügen jedoch möglicherweise über Load-Balancer oder Webserver, die versuchen, die Abfragezeichenfolgen-Parameter ein weiteres Mal zu codieren.

Bei dieser doppelten Codierung kann die Besucher-API den SDID-Wert nicht extrahieren, wenn sie versucht, den `adobe_mc_sdid`-Wert zu decodieren, und sie generiert eine neue SDID. Dieser Prozess führt dazu, dass falsche SDID-Werte an [!DNL Target] und [!DNL Analytics] gesendet werden, und zu einer ungleichen Aufspaltung für Umleitungen in [!DNL Analytics] Berichten.

[!DNL Adobe] empfiehlt, mit dem IT-Team zu sprechen, um sicherzustellen, dass `adobe_mc_ref` und `adobe_mc_sdid` auf die Zulassungsliste gesetzt werden, damit diese Werte nicht umgewandelt werden.

+++

## Datendiskrepanzen und -zählungen

+++ Datendiskrepanzen zwischen A4T und Analytics

Es werden einige Datendiskrepanzen erwartet. Weitere Informationen finden Sie unter [Erwartete Datenabweichungen zwischen Target und Analytics bei Verwendung und Nichtverwendung von A4T](/help/main/c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md).

+++

+++ Minimieren von Diskrepanzen bei der Traffic-Verteilung mit Umleitungsangeboten in A4T-Aktivitäten

Eine begrenzte Anzahl von Kunden hat einen höheren Grad an Varianzen in der Traffic-Verteilung gemeldet, wenn Umleitungsangebote in Aktivitäten verwendet werden, die mit **[!UICONTROL Analytics for Target]** (A4T) konfiguriert sind.

Beachten Sie Folgendes:

* Eine falsche Reihenfolge von [!DNL Target]- und [!DNL Analytics]-Aufrufen kann für höhere Varianzgrade verantwortlich sein.

  Der [!DNL Target]-Aufruf muss dem [!DNL Analytics]-Aufruf auf der Quellseite (wo die Umleitung erfolgt) und auf der Zielseite (wo die Umleitung endet) vorangehen.

* Stellen Sie sicher, dass Umleitungsangebote in A4T-Umleitungsaktivitäten verwendet werden.
* Wenn mehrere [!DNL Target] Ortsanfragen auf der Quellseite vorhanden sind (auf der die Umleitung erfolgt), empfiehlt [!DNL Adobe], die Umleitungsaktivität für die erste [!DNL Target] Ortsanfrage auszuführen.

  Das Ausführen der Umleitungsaktivität für die erste [!DNL Target] Ortsanfrage verringert die Wahrscheinlichkeit, dass Aktivitätsqualifikationen für andere [!DNL Target] Ortsanfragen auftreten und im Bericht gezählt werden. Besucherinnen und Besucher, die umgeleitet werden, müssen in den Berichten über andere Aktivitäten nicht gezählt werden, da sie die Erlebnisse nicht sehen.

+++

+++ Seitenansichten werden auf der Originalseite und auf der Umleitungsseite gezählt

Wenn at.js Version 1.6.3 oder höher verwendet wird, ist das Zählen der Seitenansichten auf beiden Seiten kein Problem. Diese Race-Bedingung betrifft nur Kunden, die frühere Versionen verwenden. Das [!DNL Target]-Team verwaltet zwei Versionen von at.js: die aktuelle Version und die zweitneueste Version. Aktualisieren Sie at.js nach Bedarf, um sicherzustellen, dass eine [unterstützte Version](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=de){target=_blank} ausgeführt wird.

Bei einer früheren, nicht unterstützten Version von at.js kann eine Racebedingung auftreten, die dazu führt, dass der [!DNL Analytics]-Aufruf ausgelöst wird, bevor die Umleitung auf der ersten Seite ausgeführt wird. Dies kann dazu führen, dass Seitenansichten auf der Originalseite und auf der Umleitungsseite alle gezählt werden. Dies führt zu einer zusätzlichen Seitenansicht auf der ersten Seite, wenn der Besucher diese erste Seite nie wirklich „gesehen“ hat.

Die folgenden Verfahren werden empfohlen:

* Verwenden Sie den Form-Based Experience Composer, um eine Umleitungsaktivität zu erstellen und die Geschwindigkeit der Seitenumleitung zu erhöhen, da der Code an der Stelle auf der Seite ausgeführt wird.
* Erstellen Sie für jedes Erlebnis ein Umleitungsangebot, selbst für das Standarderlebnis, bei dem die Umleitung zur Originalseite zurückkehren würde. Durch die Erstellung eines Umleitungsangebots für jedes Erlebnis wird sichergestellt, dass Erlebnisse aller Art einbezogen werden, wenn eine falsche Zählung auftritt. Reporting und Analyse sind weiterhin für den Test gültig.

Ein Grund für die Verwendung von Umleitungsangeboten für alle Erlebnisse in der Aktivität, einschließlich des standardmäßigen (Kontroll-)Erlebnisses, besteht darin, für alle Erlebnisse dieselben Bedingungen zu verwenden. Wenn das Standarderlebnis beispielsweise kein Umleitungsangebot enthält, aber die anderen Erlebnisse Umleitungsangebote haben, stellt die Geschwindigkeit des Erlebnisses ohne Umleitungsangebot einen Vorteil dar.

Umleitungsangebote werden nur für temporäre Szenarien empfohlen, z. B. Tests. Umleitungsangebote werden nicht für permanente Szenarien wie die Personalisierung empfohlen. Nachdem der „Gewinner“ ermittelt wurde, entfernen Sie die Umleitung, um die Seitenladeleistung zu verbessern.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-redirect-offers.md}}
