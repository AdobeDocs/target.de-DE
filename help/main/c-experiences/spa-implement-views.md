---
keywords: VEC;triggerView;Ansichten;at.js 2.x;React;Einzelseiten-Apps
description: Erfahren Sie, wie Sie at.js 2.x installieren und triggerView() für die Ansichten einer Einzelseitenanwendung aufrufen, damit die Marketer sie im VEC von Adobe [!DNL Target] verwenden können.
title: Implementieren von Ansichten für den SPA VEC
feature: Visual Experience Composer (VEC)
role: Developer
level: Experienced
exl-id: 2eadb51c-4532-44af-8489-af74e9c8d130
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
source-wordcount: '604'
ht-degree: 4%
---
# Implementieren von Ansichten für den SPA VEC {#implement-views}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie at.js 2.x installieren und `triggerView()` in den Ansichten einer Einzelseitenanwendung aufrufen, damit Marketing-Experten sie im [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC) verwenden können.

>[!ENDSHADEBOX]

Der VEC erkennt nur die Ansichten, die im Code der SPA definiert sind. Dieses einmalige Entwicklersetup stellt die Ansichten Marketing-Experten zur Verfügung, die sie dann zur Durchführung von A/B- und XT-Tests im VEC verwenden.

## Installieren von at.js 2.x

at.js 2.x wurde mit Blick auf SPAs entwickelt. Frühere Versionen von at.js unterstützen keine Ansichten und den VEC für SPAs.

Laden Sie at.js 2.x aus der [!DNL Target]-Oberfläche in **[!UICONTROL Administration]** > **[!UICONTROL Implementierung]** herunter.

![Dialogfeld „Implementierungsdetails“](/help/main/c-experiences/assets/imp-200.png)

at.js 2.x kann auch über Tags in [Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch.html?lang=de){target=_blank} bereitgestellt werden. Die Erweiterung [!DNL Adobe Target] für Tags ist jedoch derzeit nicht aktuell oder wird nicht unterstützt.

## TriggerView() für jede Ansicht aufrufen {#trigger-view}

Nachdem die Ansichten der SPA, die einen A/B- oder XT-Test ausführen, definiert wurden, rufen Sie für jede Ansicht die Funktion [triggerView()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-triggerview-atjs-2.html?lang=de){target=_blank} von at.js 2.x auf, wobei der Name der Ansicht als Parameter übergeben wird. Dieser Aufruf ermöglicht es Marketing-Experten, Tests für diese Ansichten in Visual Experience Composer zu entwerfen und durchzuführen.

Wenn `triggerView()` nicht für eine Ansicht aufgerufen wird, erkennt der VEC diese Ansicht nicht, sodass Marketing-Experten sie nicht in einem A/B- oder XT-Test verwenden können.

**`adobe.target.triggerView(viewName, options)`**

Die Funktion akzeptiert zwei Parameter:

* `viewName` (Zeichenfolge, erforderlich): Jede Zeichenfolge, die die Ansicht darstellt. Dieser Name wird im Bedienfeld **[!UICONTROL Änderungen]** des VEC angezeigt, in dem Marketer Aktionen erstellen und ihre A/B- und XT-Aktivitäten ausführen. Der Name muss die folgenden Regeln erfüllen:

  * Er hat keine abschließenden Leerzeichen und ist nicht leer.
  * Er ist für alle Seiten eindeutig.
  * Sie beginnt oder endet nicht mit `/` (siehe Warnung unten).
  * Dieselbe Ansicht wird mit der Option `{page: true}` nicht mehrmals hintereinander ausgelöst.

* `options` (Objekt, optional): enthält die folgende Option:

  * `page` (Boolesch, optional): Steuert, ob der Aufruf als Impression zählt. In der folgenden Tabelle sind die Werte aufgeführt.

>[!WARNING]
>
>Der Ansichtsname wird im Allgemeinen aus dem URL-Pfad extrahiert, und „Home“ und &quot;`/home`&quot; sind unterschiedliche Ansichtsnamen.

| `page` Wert | Ergebnis |
|---|---|
| **TRUE** (Standard) | Benachrichtigungen werden an die Edge-Server gesendet, um die Impressionsanzahl zu erhöhen. |
| **FALSE** | Benachrichtigungen werden nicht gesendet, um die Impressionsanzahl zu erhöhen. Verwenden Sie diesen Wert, um nur eine Komponente einer Seite mit einem Angebot erneut zu rendern. |

In den folgenden Beispielen wird `triggerView()` in React für die hypothetische E-Commerce-SPA aufgerufen.

+++ Startseite

Um A/B-Tests auf der gesamten Startseite durchzuführen, kann die Ansicht den Namen „Startseite“ erhalten, der aus der URL extrahiert wird.

![Startseite in React](/help/main/c-experiences/assets/react1.png)

```javascript
function targetView() {
  var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

  viewName = viewName || 'home'; // view name cannot be empty

  // Sanitize viewName to get rid of any trailing symbols derived from URL
  if (viewName.startsWith('#') || viewName.startsWith('/')) {
    viewName = viewName.substr(1);
  }

  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

// react router v4
const history = syncHistoryWithStore(createBrowserHistory(), store);
history.listen(targetView);

// react router v3
<Router history={hashHistory} onUpdate={targetView} >
```

+++

+++ Produktseite

Um die zweite Zeile der Produkt-Site zu personalisieren, z. B. indem die Farbe des Preisschilds in Rot geändert wird, nachdem ein Besucher auf **[!UICONTROL Mehr laden]** geklickt hat, wird die Ansicht ausgelöst, wenn auf diese Schaltfläche geklickt wird.

![Produkt-Site in React](/help/main/c-experiences/assets/react4.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Products extends Component {
  render() {
    return (
      <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
    );
  }

  handleLoadMoreClicked() {
    var page = this.state.page + 1; // assuming page number is derived from component's state
    this.setState({page: page});
    targetView('PRODUCTS-PAGE-' + page);
  }
}
```

+++

+++ Checkout

Um Inhalte je nach der ausgewählten Versandvoreinstellung zu personalisieren, wird für jede Voreinstellung eine Ansicht erstellt: „Normaler Versand“, wenn **[!UICONTROL Normaler Versand]** ausgewählt ist, und „Express-Versand“, wenn **[!UICONTROL Express-Versand]** ausgewählt ist.

![Checkout in React](/help/main/c-experiences/assets/react6.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Checkout extends Component {
  render() {
    return (
      <div onChange={this.onDeliveryPreferenceChanged}>
        <label>
          <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
          <span> Normal Delivery (7-10 business days)</span>
        </label>

        <label>
          <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
          <span> Express Delivery* (2-3 business days)</span>
        </label>
      </div>
    );
  }
  onDeliveryPreferenceChanged(evt) {
    var selectedPreferenceValue = evt.target.value;
    targetView(selectedPreferenceValue);
  }
}
```

+++

Nachdem die Ansichten implementiert wurden, können Marketing-Fachleute Aktivitäten für sie erstellen. Weitere Informationen finden Sie unter [Erstellen von Aktivitäten in VEC](/help/main/c-experiences/spa-visual-experience-composer.md#create-spa-activities).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-implement-views.md}}
