---
keywords: spa vec;getOffers;applyOffers;A4T;Seitenbereitstellung;Ansichten
description: Erfahren Sie, wie Sie Ansichten mit aktuellen Profildaten abrufen, A4T verwenden und Seitenbereitstellungseinstellungen für den Adobe [!DNL Target] SPA VEC konfigurieren.
title: Erweiterte Themen für SPA VEC
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: df418dc5-f41a-4094-b463-18e1a050c898
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 2%
---
# Erweiterte Themen für SPA VEC {#spa-advanced-topics}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Ansichten mit aktuellen Profildaten abrufen, Analytics for Target (A4T) verwenden und die Seitenbereitstellungseinstellungen für den SPA-VEC konfigurieren.

>[!ENDSHADEBOX]

## Abrufen von Ansichten mit aktuellen Profildaten {#getoffers-applyoffers}

Bei at.js 2.x werden alle Ansichten und Aktionen beim Laden der Site zwischengespeichert, sodass nachfolgende Benutzeraktionen keine Trigger-Server-Aufrufe zum Abrufen von Angeboten ausführen. Um Ansichten abzurufen, die von den aktuellsten Profildaten abhängen und welche nachfolgenden Benutzeraktionen sich möglicherweise geändert haben, rufen Sie `getOffers()` und `applyOffers()` mit den neuesten Zielgruppen- oder Profildaten auf.

+++ Beispiel: eine Telekommunikations-SPA

Beispielsweise verfügt ein Telekommunikationsunternehmen über eine SPA, die at.js 2.x verwendet und die folgenden Ziele verfolgt:

* Für einen abgemeldeten oder anonymen Benutzer sollten Sie die neueste Firmenwerbung anzeigen, z. B. ein Hero-Angebot „Erster Monat kostenlos“ für `http://www.telecom.com/home`.
* Für einen angemeldeten Benutzer sollten Sie Benutzern, deren Verträge demnächst anstehen, ein Sonderangebot für ein Upgrade anzeigen, z. B. „Sie haben Anspruch auf ein kostenloses Telefon!“ auf `http://www.telecom.com/loggedIn/home` anzeigen.

Die Entwickler benennen die Ansichten und rufen `triggerView()` wie folgt auf:

* Für `http://www.telecom.com/home` lautet der Ansichtsname „Abgemeldet - Home“ und `triggerView("Logged Out Home")` wird aufgerufen.
* Für `http://www.telecom.com/loggedIn/home` lautet der Ansichtsname „Angemeldet auf der Startseite“ und `triggerView("Logged In Home")` wird bei einer Routenänderung aufgerufen.

Marketing-Experten führen die folgenden A/B-Aktivitäten in VEC aus:

* Eine A/B-Aktivität mit dem Angebot „Erster Monat frei“ für Zielgruppen mit dem Parameter &quot;`loggedIn= false`&quot;, angezeigt auf `http://www.telecom.com/home`, wobei der Anzeigename auf der Startseite abgemeldet ist.
* Eine A/B-Aktivität mit der Bezeichnung „Sie haben Anspruch auf ein kostenloses Telefon!“ Angebot für Zielgruppen mit dem Parameter &quot;`loggedIn=true`&quot;, angezeigt auf `http://www.telecom.com/loggedIn/home`, wobei der Name der Ansicht „Angemeldet“ lautet.

Betrachten Sie den folgenden Benutzerfluss:

1. Ein anonymer abgemeldeter Benutzer landet auf der Seite.
1. Bei at.js 2.x wird der Parameter &quot;`loggedIn = false`&quot; beim Laden der Seite übergeben, um alle Ansichten der aktiven Aktivitäten abzurufen, die für diesen Parameter qualifiziert sind.
1. at.js 2.x ruft die abgemeldete Startansicht und die Aktion ab, die das Angebot „Erster Monat frei“ anzeigt, und speichert sie im Cache.
1. Wenn `triggerView("Logged Out Home")` aufgerufen wird, wird das Angebot „Erster Monat frei“ aus dem Cache abgerufen und ohne Server-Aufruf angezeigt.
1. Der Benutzer klickt auf **Anmelden** und gibt Anmeldeinformationen an.
1. Die Website ist eine SPA, sodass keine vollständige Seitenladung auftritt. Der Benutzer wird an `http://www.telecom.com/loggedIn/home` weitergeleitet.

Das Problem tritt an dieser Stelle auf. Der Code, der `triggerView("Logged In Home")` aufruft, wird bei einer Routenänderung platziert. Dadurch wird at.js 2.x angewiesen, die Ansicht und Aktionen aus dem Cache abzurufen. Die einzige Ansicht im Cache ist jedoch Abgemeldet Home. Die Startansicht der angemeldeten Benutzer muss aufgerufen werden, um anzuzeigen, dass „Sie Anspruch auf ein kostenloses Telefon haben!“ Angebot. Darüber hinaus werden alle nachfolgenden Aktionen aus einer angemeldeten Perspektive ausgeführt, sodass sie auch zu personalisierten Angeboten für angemeldete Benutzer führen müssen.

Die Funktionen `getOffers()` und `applyOffers()` von at.js 2.x beheben dieses Problem:

```javascript
adobe.target.getOffers({
  request: {
  prefetch: {
    "views": [
      {
        "parameters": {
          "loggedIn": true
        },
      }
    ]
  },
});
```

Antwort von `getOffers()` an `applyOffers()` übergeben. Alle Ansichten und Aktionen, die mit „loggedIn = true“ verknüpft sind, aktualisieren dann den at.js-Cache. Mit anderen Worten: at.js 2.x ruft bedarfsgesteuert Ansichten, Aktionen und Angebote mit den aktuellsten Zielgruppendaten ab.

+++

## Analytics for Target (A4T) {#spa-a4t}

at.js 2.x unterstützt A4T für SPAs über die Funktion `triggerView()`, sofern Adobe Analytics und der Besucher-ID-Service von Experience Cloud implementiert sind. Das folgende Diagramm zeigt den Fluss, und die Tabelle beschreibt die einzelnen Schritte.

![Zielfluss](/help/main/c-experiences/assets/atjs-spa-flow.png)

| Schritt | Beschreibung |
| --- | --- |
| 1 | `triggerView()` wird in der SPA aufgerufen, um eine Ansicht zu rendern und die Aktionen anzuwenden, die die mit der Ansicht verknüpften visuellen Elemente ändern. |
| 2 | Zielgerichtete Inhalte für die Ansicht werden aus dem Cache gelesen. |
| 3 | Zielgerichtete Inhalte werden so schnell wie möglich angezeigt, ohne dass der Standardinhalt flackert. |
| 4 | Eine Benachrichtigungsanfrage wird an den Target Profile Store gesendet, um den Besucher in der Aktivitäts- und Inkrementmetrik zu zählen. |
| 5 | Analytics-Daten werden an die Datenerfassungs-Server gesendet. |
| 6 | Zieldaten werden über die SDID mit Analytics-Daten abgeglichen und in den Analytics-Reporting-Speicher verarbeitet. Analytics-Daten können dann sowohl in Analytics als auch in Target über A4T-Berichte angezeigt werden. |

>[!NOTE]
>
>Um zu vermeiden, dass bei jeder Auslösung einer Ansicht eine Benachrichtigung zur Impressionszählung an Adobe Analytics gesendet wird, übergeben Sie `{page: false}` an die Funktion `triggerView()`. Diese Option verhindert überhöhte Impressionszahlen, wenn eine Ansicht mehrmals für eine Komponente ausgelöst wird, die ständig neu gerendert wird. Beispiel:
>
>`adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`

## Seitenbereitstellungseinstellungen für den SPA VEC {#page-delivery-settings}

Die Einstellungen für den **[!UICONTROL Seitenversand]** konfigurieren die Regeln, die bestimmen, wann eine [!DNL Target]-Aktivität für eine Zielgruppe geeignet ist und ausgeführt wird. Um sie im dreistufigen Workflow zur Erstellung von Aktivitäten des VEC zu öffnen, gehen Sie zum Schritt **[!UICONTROL Erlebnisse]** und klicken Sie dann auf **[!UICONTROL Konfigurieren]** (Zahnradsymbol) > **[!UICONTROL Seitenbereitstellung]**.

![Dialogfeld „Seitenbereitstellung“](/help/main/c-experiences/assets/page-delivery.png)

Mit den oben gezeigten Einstellungen für den **[!UICONTROL Seitenversand]** ist eine [!DNL Target]-Aktivität qualifiziert und wird ausgeführt, wenn ein Besucher direkt auf `https://www.adobe.com/de` *oder* auf einer URL landet, die `https://www.adobe.com/de/products` enthält. Diese Konfiguration funktioniert für jedes mehrseitige Programm, bei dem jede Interaktion mit der Seite ein erneutes Laden der Seite aufruft, da at.js dann die Aktivitäten abruft, die für die URL qualifiziert sind, zu der der Benutzer navigiert.

SPAs funktionieren anders, daher müssen die Einstellungen für die **[!UICONTROL Seitenbereitstellung]** so konfiguriert sein, dass alle Aktionen auf die in der SPA VEC-Aktivität definierten Ansichten angewendet werden können.

### Anwendungsbeispiel

In diesem Beispiel wurden die folgenden Änderungen vorgenommen:

![Bedienfeld für SPA-VEC-Änderungen](/help/main/c-experiences/assets/page-delivery-example.png)

* Die Hintergrundfarbe wurde in der Startansicht unter der URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/` geändert.
* Die Schaltflächenfarbe wurde in der Produktansicht geändert, die sich unter der URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products` befindet.

Nehmen wir den Fall, dass die Einstellungen für die **[!UICONTROL Seitenbereitstellung]** nur `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/` in einer SPA mit at.js 2.*x* enthalten.

![Dialogfeld „Seitenbereitstellung“](/help/main/c-experiences/assets/spa-page-delivery.png)

Die folgende Abbildung zeigt den Target-Fluss für eine Seitenladeanforderung in at.js 2.*x*.

![Target-Ablauf: Seitenladeanfrage in at.js 2.0](/help/main/c-experiences/assets/page-load-request.png)

+++ Benutzer-Journey 1

* Ein Benutzer navigiert direkt zu `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* at.js 2.*x* fragt Edge ab, ob für diese URL eine Aktivität ausgeführt werden muss.
* In Schritt 6 gibt die [!DNL Target]-Edge die Aktionen für die Startseiten- und Produktansichten zurück, sodass sie im Browser zwischengespeichert werden.

**Ergebnis**: Der/die Benutzende sieht in der Startansicht die grüne Hintergrundfarbe. Wenn der/die Benutzende dann zu `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products` navigiert, wird die blaue Hintergrundfarbe der Schaltfläche angezeigt, da die Aktion im Browser unter der Produktansicht zwischengespeichert wird.

Beim Navigieren zur Seite „Produkte“ wurde kein Trigger beim Laden der Seite festgestellt.

+++

+++ Benutzer-Journey 2

* Ein Benutzer navigiert direkt zu `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.
* at.js 2.*x* fragt Edge ab, ob für diese URL eine Aktivität ausgeführt werden muss.
* Für diese URL ist keine Aktivität qualifiziert.
* Es sind keine Aktivitäten qualifiziert, sodass keine Aktionen und Ansichten für at.js 2.*x* im Trigger zwischengespeichert werden.

**Ergebnis**: Selbst wenn `triggerView()` für die Produktansicht definiert ist und eine Aktion für die Produktansicht im SPA-VEC durchgeführt wurde, wird die erwartete Aktion nicht angezeigt. Keine Regel in den Einstellungen für den **[!UICONTROL Seitenversand]** enthält `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

+++

### Best Practice

Benutzende können auf einer beliebigen URL einer SPA landen und zu einer beliebigen anderen Seite navigieren, wodurch die Verwaltung der Benutzer-Journey erschwert wird. Geben Sie eine **[!UICONTROL Seitenbereitstellungs]**-Regel an, die die Basis-URL enthält, sodass die Regel die gesamte SPA abdeckt. Anschließend müssen nicht alle Journey und Pfade berücksichtigt werden, über die ein(e) Benutzende(r) eine Seite erreicht, auf der eine A/B-Test - oder Experience Targeting (XT)-Aktivität ausgeführt wird.

Um beispielsweise das Problem des vorherigen Beispiels zu beheben, geben Sie die Basis-URL in den Einstellungen für den **[!UICONTROL Seitenversand]** an.

![Dialogfeld „Seitenbereitstellung“](/help/main/c-experiences/assets/conclusion.png)

Mit dieser Regel werden die Aktionen immer dann angewendet, wenn ein Besucher auf der SPA landet und dann zur Startseiten- oder Produktansicht navigiert.

Jedes Mal, wenn eine Aktion zu einer Ansicht im SPA VEC hinzugefügt wird, wird der Benutzer durch eine Popup-Meldung daran erinnert, die **[!UICONTROL Regeln für den Seitenversand]** zu berücksichtigen. Die Meldung wird angezeigt, wenn die erste Aktion für jede neue Aktivität zu einer Ansicht hinzugefügt wird. Sie hilft sicherzustellen, dass alle in der Organisation lernen, wie diese Regeln korrekt angewendet werden.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-advanced-topics.md}}
