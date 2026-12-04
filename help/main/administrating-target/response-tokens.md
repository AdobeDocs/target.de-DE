---
keywords: Antwort-Token;Token;Plug-ins;Plug-ins;at.js;Antwort;Platform Web SDK;Google Analytics
description: Erfahren Sie, wie Sie in Adobe [!DNL Target] Antwort-Token verwenden, um spezifische Informationen zum Debugging und zur Integration mit Tools von Drittanbietern auszugeben.
title: Antwort-Token
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: d0c1e914-3172-466d-9721-fe0690abd30b
TQID: https://experienceleague.adobe.com/Fm2VW0HmAPjf0ZCDawI-s1nPl3c-wjU-evhq-tSAKqA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1693'
ht-degree: 9%
---
# Antwort-Token {#response-tokens}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Antwort-Token [!DNL Target]-Informationen an die Seite ausgeben, wie Sie sie aktivieren und ihre Werte lesen, wie Sie die Daten an Google Analytics senden und wie Sie Fehler beheben.

>[!ENDSHADEBOX]

Antwort-Token geben automatisch für [!DNL Adobe Target] spezifische Informationen an die Web-Seite einer Marke aus. Diese Informationen können Details zur Aktivität, zum Angebot, zum Erlebnis, zum Benutzerprofil, zu geografischen Informationen und mehr enthalten. Diese Details enthalten zusätzliche Antwortdaten, die für interne Tools oder Tools von Drittanbietern freigegeben oder zum Debugging verwendet werden können.

Mit Antwort-Token können Sie auswählen, welche Variablen (in Schlüssel-Wert-Paaren) im Rahmen einer [!DNL Target]-Antwort gesendet werden sollen. Eine Variable wird mit einem Switch aktiviert und dann mit [!DNL Target] Antworten gesendet, wo sie in Netzwerkaufrufen validiert werden kann. Antwort-Token funktionieren auch im Modus **[!UICONTROL Vorschau]**.

Ein wichtiger Unterschied zwischen Plug-ins und Antwort-Token besteht darin, dass Plug-ins JavaScript an die Seite senden, die beim Versand ausgeführt wird, während Antwort-Token ein -Objekt bereitstellen, das dann gelesen und mit Ereignis-Listenern bearbeitet werden kann. Der Ansatz mit Antwort-Token ist sicherer und ermöglicht eine einfachere Entwicklung und Wartung von Drittanbieter-Integrationen.

{{permissions-update}}

## Voraussetzungen {#requirements}

Antwort-Token sind in [!DNL Platform Web SDK] Version 2.6.0 oder neuer und in at.js Version 1.1 oder neuer verfügbar.

| Target SDK | Vorgeschlagene Aktionen |
|---|---|
| [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=de){target=_blank} | Verwenden Sie [!DNL Platform Web SDK] Version 2.6.0 oder höher. Informationen zum Herunterladen der neuesten Version finden Sie unter [SDK installieren](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=de){target=_blank}. Informationen zu neuen Funktionen in den einzelnen Versionen finden Sie in den [Versionshinweisen](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=de). |
| [at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=de){target=_blank} | Verwenden Sie at.js Version 1.1 oder höher. Informationen zum Herunterladen der neuesten Version finden Sie unter [Herunterladen von at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-without-a-tag-manager.html?lang=de){target=_blank}. Informationen zu neuen Funktionen in den einzelnen Versionen finden Sie in den [at.js-Versionsdetails](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=de){target=_blank}.<br>Kunden, die at.js verwenden, wird empfohlen, Antwort-Token zu verwenden und von Plug-ins wegzugehen. Einige Plug-ins, die sich auf interne Methoden stützen, die in mbox.js (inzwischen nicht mehr unterstützt), aber nicht in at.js vorhanden waren, werden bereitgestellt, schlagen jedoch fehl. |

## Antwort-Token verwenden {#using-response-tokens}

Ein Antwort-Token wird mit den [!DNL Target] Antworten erst gesendet, nachdem es aktiviert wurde, damit sein Wert in Netzwerkaufrufen validiert und von internen Tools oder Drittanbieter-Tools verwendet werden kann.

1. Stellen Sie sicher, dass die Anforderungen erfüllt sind: [!DNL Platform Web SDK] Version 2.6.0 (oder höher) oder at.js Version 1.1 (oder höher).

1. Klicken Sie in [!DNL Target] auf **[!UICONTROL Administration]** > **[!UICONTROL Antwort-Token]**.

   s![Abschnitt „Allgemeine Einstellungen“](assets/response_token_create.png)

1. Aktivieren Sie die gewünschten Antwort-Token, z. B. `activity.id` und `offer.id`.

   Die folgenden Parameter sind standardmäßig verfügbar:

   <table>
   <thead><tr><th>Typ</th><th>Parameter</th><th>Hinweise</th></tr></thead>
   <tbody>
   <tr><td rowspan="9">Integrierte Profile</td><td><code>profile.activeActivities</code></td><td>Gibt ein Array der <code>activityIds</code> zurück, für die der Besucher qualifiziert ist. Die Inkrementierung erfolgt im Zuge der Benutzerqualifizierung. Beispiel: Auf einer Seite mit zwei [!DNL Target] Anfragen, die zwei verschiedene Aktivitäten liefern, umfasst die zweite Anfrage beide Aktivitäten.</td></tr>
   <tr><td><code>profile.isFirstSession</code></td><td>Gibt „true“ oder „false“ zurück.</td></tr>
   <tr><td><code>profile.isNewSession</code></td><td>Gibt „true“ oder „false“ zurück.</td></tr>
   <tr><td><code>profile.daysSinceLastVisit</code></td><td>Gibt die Anzahl der Tage seit dem letzten Besuch des Besuchers zurück.</td></tr>
   <tr><td><code>profile.tntId</code></td><td>Gibt die tntID des Besuchers zurück.</td></tr>
   <tr><td><code>profile.marketingCloudVisitorId</code></td><td>Gibt die Experience Cloud-Besucher-ID des Besuchers zurück.</td></tr>
   <tr><td><code>profile.thirdPartyId</code></td><td>Gibt die Drittanbieter-ID des Besuchers zurück.</td></tr>
   <tr><td><code>profile.categoryAffinity</code></td><td>Gibt die Lieblingskategorie des Besuchers zurück.</td></tr>
   <tr><td><code>profile.categoryAffinities</code></td><td>Gibt ein Array der fünf wichtigsten Kategorien des Besuchers als Zeichenfolgen zurück.</td></tr>
   <tr><td>Aktivität</td><td><code>activity.name</code><br><code>activity.id</code><br><code>experience.name</code><br><code>experience.id</code><br><code>offer.name</code><br><code>offer.id</code></td><td>Details der aktuellen Aktivität.<br>Beachten Sie, dass die Werte für Angebotsparameter auf Erlebnisebene ausgewertet werden.</td></tr>
   <tr><td>Geo</td><td><code>geo.country</code><br><code>geo.countryCode</code><br><code>geo.state</code><br><code>geo.city</code><br><code>geo.zip</code><br><code>geo.dma</code><br><code>geo.domainName</code><br><code>geo.ispName</code><br><code>geo.connectionSpeed</code><br><code>geo.mobileCarrier</code></td><td>Weitere Informationen zur Verwendung von Geo-Targeting in Aktivitäten finden Sie unter <a href="/help/main/c-target/c-audiences/c-target-rules/geo.md">Geo</a>.</td></tr>
   <tr><td rowspan="2">Traffic-Zuordnungsmethode<br>(Gilt nur für <b>[!UICONTROL Automatisches Targeting]</b>- und <b>[!UICONTROL Automated Personalization]</b>-Aktivitäten.)</td><td><code>experience.trafficAllocationId</code></td><td>Gibt 0 zurück, wenn ein Besucher ein Erlebnis aus Kontroll-Traffic erhalten hat, und 1, wenn ein Besucher ein Erlebnis aus der Targeting-Traffic-Verteilung erhalten hat.</td></tr>
   <tr><td><code>experience.trafficAllocationType</code></td><td>Gibt „Kontrolle“ oder „Targeting“ zurück.</td></tr>
   </tbody>
   </table>

   Benutzerprofil- und Kundenattribute werden ebenfalls in der Liste angezeigt.

   >[!NOTE]
   >
   >Parameter mit Sonderzeichen werden in der Liste nicht angezeigt. Es werden nur alphanumerische Zeichen und Unterstriche unterstützt.

1. Fügen Sie bei Bedarf einen Profilparameter hinzu, der nicht über eine [!DNL Target]-Anfrage weitergeleitet wurde und daher nicht in die Benutzeroberfläche von [!DNL Target] geladen wurde, um ihn als Antwort-Token zu verwenden. Klicken Sie auf **[!UICONTROL Antwort-Token hinzufügen]**, geben Sie den Token-Namen ein und klicken Sie dann auf **[!UICONTROL Aktivieren]**.
1. Erstellen Sie eine Aktivität.

## Überwachen von Antworten und Lesen von Antwort-Token {#listen}

Der Prozess zum Überwachen von [!DNL Target] Antworten und Lesen von Antwort-Token unterscheidet sich, je nachdem, ob die Implementierung [!DNL Platform Web SDK] oder at.js verwendet.

### ![Adobe Experience Platform Web SDK-Badge](/help/main/assets/platform.png) [!DNL Platform Web SDK] unter Verwendung der Handle-Objektklasse {#platform-web-sdk}

Verwenden Sie die Handle-Objektklasse mit einem Metadatenobjekt und einem Datenobjekt, um auf [!DNL Target] Antworten zu warten und die Antwort-Token zu lesen.

Im folgenden Antwortbeispiel wird ein benutzerdefinierter Ereignishandler [!DNL Platform Web SDK] direkt zur HTML-Seite hinzugefügt. In der folgenden Tabelle werden die im Code verwendeten Objekte erläutert.

| Objekt | Informationen |
|---|---|
| Typ - Personalization.decision | Ob die Entscheidung vom [!DNL Target]- oder Offer Decisioning-Anbieter getroffen wurde. |
| Entscheidungsanbieter - TGT | TGT-[!DNL Target]. [!DNL Target] stellt die Metadaten und Werte des Antwort-Tokens für die Seite bereit. |
| Meta | Metadaten, die an die Seite übergeben werden. |
| Daten | Werte der an die Seite übergebenen Metadaten. |

```html
<html>

<head>
 ...
 <script src="alloy.js"></script>
 <script>
  {
   "requestId": "4d0a7cfd-952c-408c-b3b8-438edc38250a",
   "handle": [{
    "type": "personalization:decisions",
    "payload": [{
     "id": "....",
     "scope": "__view__",
     "scopeDetails": {
      "decisionProvider": "TGT",
      "activity": {
       "id": "..."
      },
      "experience": {
       "id": "...."
      }
     },
     "items": [{
      "id": "123",
      "schema": "https://ns.adobe.com/personalization/dom-action",
      "meta": {
       "activity.id": "...",
       "activity.name": "...",
       "profile.foo": "...",
       "profile.bar": "..."
      },
      "data": {
       "id": "123",
       "type": "setHtml",
       "selector": "#foo",
       "prehidingSelector": "#foo",
       "content": "<div>Hello world</div>"
      }
     }]
    }]
   }]
  }
  });
 </script>
</head>

<body>
 ...
</body>

</html>
```

### ![at.js-Badge](/help/main/assets/atjs.png) at.js mit benutzerdefinierten Ereignissen {#atjs-custom-events}

Verwenden Sie [benutzerdefinierte Ereignisse von at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/atjs-custom-events.html?lang=de){target=_blank}, um auf die [!DNL Target]-Antwort zu warten und die Antwort-Token zu lesen.

Mit dem folgenden Code-Beispiel wird direkt ein benutzerdefinierter [!DNL at.js]-Eventhandler auf der HTML-Seite hinzugefügt:

```html
<html> 
  <head> 
    .... 
    <script src="at.js"></script> 
    <script> 
      document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) { 
        console.log("Request succeeded", e.detail); 
      }); 
    </script> 
  <head> 
  <body> 
  ... 
  </body> 
</html>
```

## Häufig gestellte Fragen zu Antwort-Token {#response-token-faqs}

+++ Welche Rolle ist erforderlich, um Antwort-Token zu aktivieren oder zu deaktivieren?

Antwort-Token können nur von Benutzern mit der Rolle [!DNL Target] **[!UICONTROL Administrator]** aktiviert oder deaktiviert werden.

+++

+++ Was passiert, wenn ich [!DNL Platform Web SDK] 2.6.0 (oder früher) ausführe?

Es gibt keinen Zugriff auf Antwort-Token.

+++

+++ Was passiert, wenn ich at.js 1.0 (oder früher) verwende?

Die Antwort-Token sind sichtbar, aber at.js kann sie nicht verwenden.

+++

+++ Können sowohl [!DNL Target Classic] Plug-ins als auch Antwort-Token gleichzeitig aktiv sein?

Plug-ins und Antwort-Token sind parallel verfügbar. Plug-ins werden jedoch in Zukunft nicht mehr unterstützt.

+++

+++ Werden Antwort-Token über alle [!DNL Target] Antworten oder nur über [!DNL Target] Antworten bereitgestellt, die eine Aktivität liefern?

Antwort-Token werden nur über [!DNL Target] Antworten bereitgestellt, die eine Aktivität bereitstellen.

+++

+++ Mein [!DNL Target Classic]-Plug-in enthielt JavaScript. Wie repliziere ich seine Funktionalität mithilfe von Antwort-Token?

Bei der Migration zu Antwort-Token muss dieser JavaScript-Typ in der Code-Basis oder in der Tag-Management-Lösung beibehalten werden. Der Code kann mit [!DNL Platform Web SDK] oder [!DNL at.js] benutzerdefinierten Ereignissen ausgelöst werden, wobei die Werte des Antwort-Tokens an die JavaScript-Funktionen übergeben werden.

+++

+++ Warum wird mein Profil- oder Kundenattribut-Parameter nicht in der Liste der Antwort-Token angezeigt?

[!DNL Target] aktualisiert Parameter normalerweise alle 15 Minuten. Die Aktualisierung hängt von der Benutzeraktion ab. Die Daten werden nur aktualisiert, wenn die Seite mit den Antwort-Token angezeigt wird. Wenn die Parameter nicht in der Liste der Antwort-Token angezeigt werden, hat [!DNL Target] die Daten noch nicht aktualisiert.

Ein Parameter wird auch dann nicht in der Liste angezeigt, wenn er andere Zeichen als alphanumerische Zeichen und Unterstriche enthält. Momentan werden nur alphanumerische Zeichen und Unterstriche unterstützt.

+++

+++ Liefert das Antwort-Token weiterhin Inhalte, wenn es ein gelöschtes Profilskript oder einen Profilparameter verwendet?

Antwort-Token extrahieren Informationen aus Benutzerprofilen und stellen diese Informationen dann bereit. Durch Löschen eines Profilskripts oder Parameters werden die Informationen nicht aus den Benutzerprofilen entfernt, die noch immer über die dem Profilskript entsprechenden Daten verfügen. Das Antwort-Token stellt den Inhalt weiterhin bereit. Für Benutzende, die diese Informationen nicht in ihrem Profil gespeichert haben, oder für neue Besucher wird das Token nicht bereitgestellt, da die Daten nicht in ihren Profilen vorhanden sind.

[!DNL Target] schaltet das Token nicht automatisch aus. Wenn ein Profilskript gelöscht wird und das Token nicht mehr bereitgestellt werden soll, schalten Sie das Token aus.

+++

+++ Ich habe mein Profilskript umbenannt. Warum ist das Token, das dieses Skript verwendet, noch unter dem alten Namen aktiv?

Wie in der vorherigen Antwort erläutert, bearbeiten Antwort-Token die für Benutzer gespeicherten Profilinformationen. Selbst wenn ein Profilskript umbenannt wird, wird bei Benutzern, die die Website besucht haben, der alte Profilskriptwert in ihren Profilen gespeichert, und das Token nimmt diesen alten Wert weiterhin auf. Um Inhalte für den neuen Namen bereitzustellen, schalten Sie das vorherige Token aus und dann das neue Token ein.

+++

+++ Wann werden Attribute, die sich geändert haben, aus der Liste entfernt?

[!DNL Target] aktualisiert die Attribute in regelmäßigen Abständen. Alle Attribute, die nicht aktiviert sind, werden bei der nächsten Aktualisierung entfernt. Ein Attribut, das aktiviert wurde und seitdem entfernt wurde, verbleibt jedoch in der Attributliste, bis es deaktiviert wird. Beispielsweise bleibt ein Profilskript, das als Token verwendet und dann entfernt wurde, in der Liste, bis das Token deaktiviert wird. [!DNL Target] entfernt nur die deaktivierten Attribute aus der Liste, wenn sie gelöscht oder umbenannt werden.

+++

## Senden von Daten an Google Analytics {#google-analytics}

In den folgenden Abschnitten wird beschrieben, wie Sie [!DNL Target]-Daten an Google Analytics 4 senden. Daten, die über Antwort-Token gesendet werden, können auch an andere Drittanbieter-Integrationen gesendet werden.

### ![AEP-Badge](/help/main/assets/platform.png) Senden von Daten an Google Analytics über Platform Web SDK {#ga-platform-web-sdk}

Daten können über [!DNL Platform Web SDK] Version 2.6.0 (oder höher) an Google Analytics gesendet werden, indem der folgende Code zur HTML-Seite hinzugefügt wird.

>[!NOTE]
>
>Stellen Sie sicher, dass sich das Schlüssel-Wert-Paar des Antwort-Tokens unter dem Objekt `alloy("sendEvent"` befindet.

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>
<script type="text/javascript">
    alloy("sendEvent", {
 
 
    })
    .then(({ renderedPropositions, nonRenderedPropositions }) => {
        // concatenate all the propositions
        const propositions = [...renderedPropositions, ...nonRenderedPropositions];
        // extractResponseTokens() extract the meta from item -> meta
        const tokens = extractResponseTokens(propositions);
        const activityNames = [];
        const experienceNames = [];
        const uniqueTokens = distinct(tokens);
    
    
        uniqueTokens.forEach(token => {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });
 
        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });
</script>
```

### ![at.js-Badge](/help/main/assets/atjs.png) Senden von Daten an Google Analytics über at.js {#ga-atjs}

Daten können über at.js an Google Analytics gesendet werden, indem der HTML-Seite der folgende Code hinzugefügt wird:

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>

<script type="text/javascript">
    document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) {
        var tokens = e.detail.responseTokens;

        if (isEmpty(tokens)) {
            return;
        }

        var activityNames = [];
        var experienceNames = [];
        var uniqueTokens = distinct(tokens);

        uniqueTokens.forEach(function(token) {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });

        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });

    function isEmpty(val) {
        return (val === undefined || val == null || val.length <= 0) ? true : false;
    }

    function key(obj) {
        return Object.keys(obj)
        .map(function(k) { return k + "" + obj[k]; })
        .join("");
    }

    function distinct(arr) {
        var result = arr.reduce(function(acc, e) {
            acc[key(e)] = e;
            return acc;
        }, {});

        return Object.keys(result)
        .map(function(k) { return result[k]; });
    }
</script>
```

## Debugging {#debugging}

Antwort-Token können mit Google Analytics debuggt werden, indem der Code in [Senden von Daten an Google Analytics über at.js](#ga-atjs) verwendet wird.

Die Entsprechung des ttMeta-Plug-ins für Debugging-Zwecke kann erstellt werden, indem der folgende Code zur HTML-Seite hinzugefügt wird:

```javascript
<script type="text/javascript" > 
  document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function (e) { 
    window.ttMETA= typeof(window.ttMETA)!="undefined" ? window.ttMETA : []; 
 
    var tokens=e.detail.responseTokens; 
 
    if (isEmpty(tokens)) { 
      return; 
    } 
     
    var uniqueTokens = distinct(tokens); 
 
    uniqueTokens.forEach(function(token) { 
      window.ttMETA.push({ 
        'CampaignName': token["activity.name"], 
        'CampaignId' : token["activity.id"], 
        'RecipeName': token["experience.name"], 
        'RecipeId': token["experience.id"], 
        'OfferId': token["offer.id"], 
        'OfferName': token["offer.name"], 
        'MboxName': e.detail.mbox}); 
      console.log(ttMETA); 
    }); 
  }); 
 
  function isEmpty(val){ 
    return (val === undefined || val == null || val.length <= 0) ? true : false; 
  } 
 
  function key(obj) { 
     return Object.keys(obj) 
    .map(function(k) { return k + "" + obj[k]; }) 
    .join(""); 
  } 
 
  function distinct(arr) { 
    var result = arr.reduce(function(acc, e) { 
      acc[key(e)] = e; 
      return acc; 
    }, {}); 
   
    return Object.keys(result) 
    .map(function(k) { return result[k]; }); 
  } 
</script>
```

## Schulungsvideo {#training-video}

+++ Antwort-Token und benutzerdefinierte at.js-Ereignisse

Im folgenden Video wird erläutert, wie Sie mit Antwort-Token und benutzerdefinierten at.js-Ereignissen Profilinformationen von [!DNL Target] an Drittanbietersysteme weitergeben können.

Die Menüoberfläche [!DNL Target] **[!UICONTROL Administration]** (früher **[!UICONTROL Setup]**) wurde neu gestaltet, um eine verbesserte Leistung zu erzielen, die Wartungszeit bei der Veröffentlichung neuer Funktionen zu reduzieren und das Benutzererlebnis im gesamten Produkt zu verbessern. Die Informationen im Video sind korrekt, aber die Optionen befinden sich an etwas anderen Stellen. Im Video wird `option.name` und `option.id` erwähnt, die durch `offer.name` bzw. `offer.id` ersetzt wurden.

>[!VIDEO](https://video.tv.adobe.com/v/33825?captions=ger)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-response-tokens.md}}
