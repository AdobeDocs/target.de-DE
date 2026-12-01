---
keywords: dynamische Daten;Assets;Daten;Angebote;personalisierte Angebote;persönliche Angebote;Token ersetzen
description: Erfahren Sie, wie Sie Besucher- und Aktivitätsinformationen in Angeboten mit dynamischen Werten anzeigen, die [!DNL Adobe Target] Server-seitig ersetzt.
title: Übergeben dynamischer Daten in Angebote
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: b8f9c6eb-1000-41a2-aa3f-bc42c1ef5669
TQID: 'https://experienceleague.adobe.com/SzzxgYAYlWviRCrG-LhAixFJbgHEN73shrt7jZOmp4Y'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '587'
ht-degree: 12%
---
# Übergeben dynamischer Daten in Angebote {#pass-dynamic-data}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Besucher- und Aktivitätsinformationen in Angeboten mit dynamischen Werten anzeigen können, die [!DNL Adobe Target] Server-seitig ersetzt.

>[!ENDSHADEBOX]

In Angeboten können Besucherinformationen angezeigt werden, die im Profil [!DNL Adobe Target] gespeichert sind. Aktivitätsinformationen wie der Name der Aktivität oder des Erlebnisses können auf die gleiche Weise verwendet werden. Ein einzelnes Angebot gibt dann personalisierte Inhalte zurück, die auf den Interessen, dem früheren Verhalten und dem Gesamtprofil jedes Besuchers basieren.

Voreinstellungen, Verhalten und Status eines Besuchers können im Profil gespeichert werden, sodass die Nachricht bei den nächsten Besuchen wiederholt werden kann. Dynamische Angebote können auch skaliert werden: Ein einzelnes Angebot innerhalb einer Aktivität zeigt personalisierte Nachrichten für alle Besucher an. Wenn sich die Absicht eines Besuchers ändert, spiegelt der Inhalt der Website diese Änderungen automatisch wider.

## Business Cases

* Fördern Sie ein Angebot mit Rabatt, um das zuletzt gekaufte Produkt „erneut aufzufüllen“ oder „nachzufüllen“. Anstelle eines separaten Angebots für jedes Element im Katalog liest ein Angebot mit dynamischem Text das „zuletzt gekaufte Produkt“ aus dem Profil und zeigt einen Link im Angebot an.
* Ein Besucher kommt auf der Landingpage mit `keyword=world cup` an. Das Angebot zeigt die Bezeichnung *Weltmeisterschaft*.
* Personalisieren Sie ein Recommendations-Label mit Informationen wie (1) dem letzten Artikel, der zum Warenkorb des Besuchers hinzugefügt wurde (Nike Air Max 1000s), (2) der Farbpräferenz des Besuchers (schwarz) und (3) der bevorzugten Nicht-Schuh-Kategorie des Besuchers (Hoodies). Beispiel: „Ergänzen Sie Ihre ‚Nike Air Max 1000s‘ mit diesen coolen ‚schwarzen‘ Hoodies!“

## Beispiel

Bei at.js 2.x wird der Profilparameter in der Seitenladeanforderung mit [targetPageParams()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html?lang=de) übergeben:

```javascript
targetPageParams = function() {
  return {
    "profile.keyword": "World Cup"
  };
};
```

Das Angebot verwendet dann den Parameter :

* HTML-Angebotscode: `Get your ${profile.keyword} information here!`
* Text für den Besucher angezeigt: Holen Sie sich Ihre WM-Informationen hier!

## Verfügbare Werte für Token-Ersatz {#token-values}

Die folgenden Werte können durch ihren Inhalt in einem Angebot ersetzt werden:

| Wert | Beispiele |
|--- |--- |
| In-Mbox-Profilparameter | `${profile.age}` |
| Skript-Profilparameter | `${user.lifetimeSpend}` |
| mbox-Parameter | `${mbox.favoriteColor}` |
| Kampagneninformationen | `${campaign.name}`, `${campaign.recipe.name}`, `${campaign.id}`, `${campaign.recipe.id}`, und `${campaign.recipe.trafficType}` |
| Unique Visitor ID | `${user.pcId}` |
| Eindeutige Sitzungs-ID | `${user.sessionId}` |
| Erste Sitzung des Besuchers (true oder false) | `${user.isFirstSession}` |
| Vergangenes Verhalten | `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}` |

Zu Debugging-Zwecken können Informationen wie `${campaign.name}`, `${campaign.id}`, `${campaign.recipe.name}`, `${campaign.recipe.id}`, `${offer.name}` und `${offer.id}` in der Konsole protokolliert werden.

Informationen zu [!DNL Recommendations] Designs finden Sie in den zusätzlichen Beispielen in [Designübersicht](/help/main/c-recommendations/c-design-overview/design-overview.md).

## Implementierung

Profilparameter, die an eine Mbox übergeben werden, verwenden die folgende Syntax:

```text
${profile.parameter}
```

In einem Profilskript erstellte Profilparameter verwenden die folgende Syntax:

```text
${user.parameter}
```

In einem [!DNL Recommendations]-Design wird ein dynamisches Attribut nur mit einem umgekehrten Schrägstrich ( \ ) vor dem Dollarzeichen ( $ ) korrekt dargestellt:

```text
\${user.endpoint.lastViewedEntity}
```

Diese Variablen werden auf der Serverseite durch ihren Wert ersetzt, sodass die Anzeige keine Anführungszeichen oder andere JavaScript erfordert.

Werte, die Angeboten bereitgestellt werden, können auch einen Standardwert mit der folgenden Syntax aufweisen:

```text
${user.testAttribute default="All Items!"}
```

Wenn `testAttribute` nicht vorhanden oder leer ist, „Alle Elemente!“ wird ausgeschrieben. Wenn ein leerer Attributwert gültig ist und anstelle des Standardwerts ausgeschrieben werden muss, verwenden Sie:

```text
${user.testAttribute default="All Items!" show_blank="true"}
```

Angezeigte Werte können auch maskiert oder maskiert werden. Beispielsweise kann ein Wert mit einem Apostroph mit Escape-Zeichen versehen werden, damit der JavaScript auf der Seite nicht beschädigt wird: Angebote werden in JavaScript geschrieben, sodass ein einzelnes Apostroph mit einem Zitat verwechselt werden kann. Beispiel:

```text
${user.encodedValue encode="unescape"}
```

```text
${user.unencodedValue encode="escape"}
```

Die im Inhalt eines Angebots verwendeten Angebotsparameter (`offer.name`, `offer.id`) werden auf Erlebnisebene ausgewertet. Wenn das Angebot eines von mehreren Angeboten ist, die für ein Erlebnis festgelegt wurden, übernimmt der Parameter den Wert des zuletzt hinzugefügten Angebots.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
