---
keywords: JSON-Angebot;JSON-Angebot erstellen
description: Erfahren Sie, wie Sie JSON-Angebote in [!DNL Adobe Target] erstellen und wie Sie deren Inhalt auf einer Seite oder in einem Programm abrufen können.
title: Erstellen von JSON-Angeboten
feature: Experiences and Offers
role: User, Developer
level: Experienced
exl-id: 793665a4-4cd6-458f-8225-ba23e503a115
TQID: 'https://experienceleague.adobe.com/BI7N44iK4Ce2xOiz1vgh4O9efGZFAvK83RsL1368ItU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 3%
---
# Erstellen von JSON-Angeboten {#create-json-offers}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie JSON-Angebote in [!DNL Adobe Target] erstellen und ihren Inhalt auf einer Seite oder in einem Programm abrufen können.

>[!ENDSHADEBOX]

JSON-Angebote werden in der **[!UICONTROL Angebotsbibliothek]** von [!DNL Adobe Target] zur Verwendung im **[!UICONTROL formularbasierten Experience Composer]** erstellt. In formularbasierten Aktivitäten unterstützen sie Anwendungsfälle, in denen [!DNL Target] decisioning ein Angebot im JSON-Format senden muss, um es in einem SPA-Framework oder in Server-seitigen Integrationen zu verwenden.

## JSON-Überlegungen

Die folgenden Informationen gelten für JSON-Angebote:

* JSON-Angebote sind derzeit nur für die Aktivitäten **[!UICONTROL A/B-Test]**, **[!UICONTROL Automated Personalization]** (AP) und **[!UICONTROL Erlebnis-Targeting]** (XT) verfügbar.
* JSON-Angebote können nur in [formularbasierten Aktivitäten](/help/main/c-experiences/form-experience-composer.md) verwendet werden.
* JSON-Angebote können direkt mit den [Server-seitigen APIs und den mobilen Node.js-, Java-, .NET- und Python-SDKs](https://experienceleague.adobe.com/de/docs/target-dev/developer/server-side/server-side-overview){target=_blank} abgerufen werden.
* Im Browser können JSON-Angebote nur mit at.js 1.2.3 oder höher über [getOffer()](https://experienceleague.adobe.com/de/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank} abgerufen werden, indem die Aktionen für die Aktion `setJson` gefiltert werden.
* JSON-Angebote werden als native JSON-Objekte und nicht als Zeichenfolgen ausgeliefert. Verbraucher dieser Objekte müssen sie nicht mehr als Zeichenfolgen behandeln und in JSON-Objekte konvertieren.
* Im Gegensatz zu anderen Angeboten, z. B. HTML-Angeboten, werden JSON-Angebote nicht automatisch angewendet, da sie nicht visuell sind. Entwickler müssen Code schreiben, der das Angebot explizit mit [getOffer()](https://experienceleague.adobe.com/de/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank} abruft.

## Erstellen eines JSON-Angebots {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

Ein JSON-Angebot enthält den JSON-Inhalt, den [!DNL Target] decisioning an ein SPA-Framework oder eine Server-seitige Integration sendet.

1. Klicken Sie auf **[!UICONTROL Angebote]** > **[!UICONTROL Angebote codieren]**.

1. Klicken Sie auf **[!UICONTROL Angebot erstellen]** > **[!UICONTROL JSON-Angebot]**.

   ![Dialogfeld „Umleitungsangebot ändern“ mit einem ausgewählten Umleitungsangebot und der Schaltfläche Hinzufügen](assets/json_offer.png)

1. Geben Sie einen Namen für das Angebot ein.

1. (Bedingt) Wählen Sie für ein [[!DNL Target Premium] Konto](/help/main/c-intro/intro.md#premium) den [Arbeitsbereich](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms) aus.
1. (Bedingt) Select verwendet die Profilattribute.

   Real-Time CDP-Profilattribute können für [!DNL Target] freigegeben werden, um sie in HTML- und JSON-Angeboten zu verwenden. Siehe [Freigeben von Real-Time CDP-Profilattributen für [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes).

1. Geben Sie den JSON-Code in das Feld **[!UICONTROL Code]** ein oder fügen Sie ihn ein.

   ![Dialogfeld „JSON-Angebot erstellen“ mit den Feldern „Name“ und &quot;Workspace&quot;, der Liste der Profilattribute mit den Ordnern &quot;Adobe Experience Platform&quot; und &quot;Adobe Target&quot; und dem Feld „Code“](/help/main/c-experiences/c-manage-content/assets/json-example.png)

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

Um nur JSON-Angebote in der Bibliothek **[!UICONTROL Angebote]** anzuzeigen, klicken Sie auf das Symbol **[!UICONTROL Filter anzeigen]** (![Symbol „Filter anzeigen“](/help/main/assets/icons/Filter.svg) ) und aktivieren Sie dann das Kontrollkästchen **[!UICONTROL JSON-Angebote]**.

## Struktur des Aktions-Arrays {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

JSON-Angebote werden nur in Aktivitäten unterstützt, die mit dem [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) erstellt wurden. Derzeit können JSON-Angebote nur über direkte API- oder SDK-Aufrufe verwendet werden.

Die an den Erfolgs-Callback übergebenen Aktionen sind ein Array von Objekten. Beispielsweise kann ein einzelnes JSON-Angebot den folgenden Inhalt haben:

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

Das Aktionen-Array hat dann die folgende Struktur:

```javascript
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

Um das JSON-Angebot zu extrahieren, iterieren Sie durch die Aktionen, suchen Sie die Aktion mit der Aktion `setJson` und iterieren Sie dann durch das Inhalts-Array.

## Beispiel: Zugriff auf ein Attribut {#section_85B07907B51A43239C8E3498EF58B1E5}

In diesem Beispiel wird das folgende JSON-Angebot auf einer Web-Seite bereitgestellt:

```json
{ 
    "_id": "5a65d24d8fafc966921e9169", 
    "index": 0, 
    "guid": "7c006504-c6f7-468d-a46f-f72531ea454c", 
    "isActive": true, 
    "balance": "$2,075.06", 
    "picture": "https://placehold.it/32x32", 
    "tags": [ 
      "esse", 
      "commodo", 
      "excepteur"
    ], 
    "friends": [ 
      { 
        "id": 0, 
        "name": "Carla Lyons" 
      }, 
      { 
        "id": 1, 
        "name": "Ollie Mooney" 
      } 
    ], 
    "greeting": "Hello, Stephenson Fernandez! You have 4 unread messages.", 
    "favoriteFruit": "strawberry" 
} 
  
```

Der folgende Code greift auf das Attribut `greeting` zu:

```javascript
adobe.target.getOffer({   
  "mbox": "name_of_mbox", 
  "params": {}, 
  "success": function(offer) {           
        console.log(offer[0].content[0].greeting); 
  },   
  "error": function(status, error) {           
      console.log('Error', status, error); 
  } 
});
```

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
