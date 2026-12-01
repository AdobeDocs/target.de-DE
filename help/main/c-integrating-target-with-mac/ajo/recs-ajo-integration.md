---
keywords: AJO;Adobe Journey Optimizer;Adobe Journey Optimizer-Target-Integration;Recommendations;Target-Recommendations;Integration
description: '[!DNL Adobe Target Recommendations] mit [!DNL Adobe Journey Optimizer] integrieren.'
title: Integration von Target Recommendations und Adobe Journey Optimizer
feature: Integrations
role: User
level: Intermediate
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#beta newtab=true" tooltip="Was sind Beta-Funktionen in [!DNL Adobe Target]?"
hide: true
hidefromtoc: true
exl-id: 81bbbd51-47fc-4e23-a1cb-7c18fea1c159
TQID: https://experienceleague.adobe.com/JA--Ll80bDZwn9WtGqIb-z3YxyJLOvOYPzuhZeKA17w
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 3%
---
# [!DNL Adobe Target Recommendations] und [!DNL Adobe Journey Optimizer] integrieren {#recs-ajo-integration}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie [!DNL Adobe Target Recommendations] mit [!DNL Adobe Journey Optimizer] integriert wird, einschließlich der Anforderungen und Beispielanwendungsfälle.

>[!ENDSHADEBOX]

Auf dieser Seite finden Sie Anwendungsfälle und Anleitungen für die Integration von [!DNL Adobe Target Recommendations] mit [!DNL Adobe Journey Optimizer], um vernetzte, kontextuelle und personalisierte Kundenerlebnisse bereitzustellen.

Die Integration fördert mehr Konversionen und zeigt die Wirkung von E-Mail-Nachrichten mit personalisierten Empfehlungen.

## Voraussetzungen {#requirements}

Die folgenden Anforderungen gelten für die Integration von [!DNL Target Recommendations] und [!DNL Adobe Journey Optimizer].

| Anforderung | Details |
|---|---|
| [!DNL Adobe Target] | [[!DNL Adobe Target Premium]](/help/main/c-intro/intro.md#premium) mit der [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank} implementiert. Diese Funktion ist nicht mit einer [!DNL Target Standard]-Lizenz verfügbar oder wenn [!DNL Target] mit at.js oder anderen [!DNL Target] SDKs implementiert ist. |
| [!DNL Adobe Journey Optimizer] | [[!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/ajo-home){target=_blank}. |

## Beispiele für Anwendungsfälle {#sample-use-cases}

Die folgenden Anwendungsfälle sind nur einige der möglichen Anwendungsfälle für die Integration von [!DNL Target Recommendations] mit [!DNL Adobe Journey Optimizer].

### Personalisierte E-Mail nach Warenkorbabbruch

[!DNL Adobe Journey Optimizer] sendet nach Warenkorbabbruch eine personalisierte E-Mail. Dieser Anwendungsfall basiert darauf, dass ein Kunde eine Website besucht, Artikel in den Warenkorb legt und dann die Website verlässt, ohne den Kaufvorgang abzuschließen.

Nach einem bestimmten Zeitraum, vielleicht einige Stunden oder einen Tag, wird eine benutzerdefinierte Aktion in [!DNL Journey Optimizer] an [!DNL Target Recommendations] aufgerufen, um den Inhalt des Transaktionsabbruchs mithilfe eines [Warenkorb-basierten Recommendations](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)-Algorithmus zu ermitteln. [!DNL Journey Optimizer] sendet diesem Besucher dann eine personalisierte E-Mail, um ihn daran zu erinnern, dass der Kaufvorgang nicht abgeschlossen wurde, sowie Bilder und Links zu den abgebrochenen Artikeln.

Ein Besucher besucht beispielsweise die Website eines Bekleidungsunternehmens und legt zwei Wintermäntel und ein Sweatshirt in den Warenkorb. Der Besucher wird dann abgelenkt und verlässt die Website oder ist sich über die Käufe nicht sicher und schließt den Browser oder die App.

### Massen-E-Mail nach Site-Besuchen, um Besucher daran zu erinnern, welche Elemente angezeigt wurden

[!DNL Adobe Journey Optimizer] sendet nach Site-Besuchen eine Massen-E-Mail, um Besucher daran zu erinnern, welche Elemente angezeigt wurden. Dieser Anwendungsfall basiert darauf, dass Besuchende eine Website besuchen, verschiedene Artikel anzeigen und dann die Website oder App verlassen, ohne Artikel in den Warenkorb zu legen.

Nach einem bestimmten Zeitraum ruft eine benutzerdefinierte Aktion in [!DNL Journey Optimizer] [!DNL Target Recommendations] auf, um mithilfe der [!DNL Adobe Experience Cloud Identifier] (ECID) jedes Besuchers, des [!DNL Target]-Profils des Besuchers und eines [&#x200B; benutzerbasierten &#x200B;](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)-Algorithmus zu bestimmen, welche Elemente jeder Besucher angezeigt hat. [!DNL Adobe Journey Optimizer] sendet dann jedem Mitglied der qualifizierten Zielgruppe eine personalisierte E-Mail mit Bildern und Links zu den Elementen, die der Besucher angezeigt hat, um den Besucher zu veranlassen, zurückzukehren und einen Kauf zu tätigen.

In diesem Szenario werden die **[!UICONTROL Experience Cloud-Besucher-ID]** (ECID) und der Inhalt des [!DNL Target]-Profils jedes Besuchers verwendet, um die Empfehlung basierend auf dem kürzlich angezeigten Algorithmus zu generieren.

Ein Besucher besucht beispielsweise eine Einzelhandels-Website und sieht sich mehrere Uhren an. Das Profil [!DNL Target] dieses Besuchers wird mit einer Liste der angezeigten Überwachungen aktualisiert. Unter Verwendung der ECID und des Profils [!DNL Target] des Besuchers sendet [!DNL Target] die Empfehlung an [!DNL Journey Optimizer]. [!DNL Journey Optimizer] sendet dann eine E-Mail mit Bildern und Links zu den Uhren, die dieser Besucher angezeigt hat, unter Verwendung des Algorithmus für die zuletzt angezeigte Anzeige. Ein anderer Besucher erhält eine personalisierte E-Mail mit Bildern und Links zu den Elementen, die dieser Besucher angesehen hat. Jede E-Mail-Nachricht wird für jeden Besucher personalisiert.

### Massen-E-Mail an qualifizierte Besucher nach Site-Besuchen, um beliebte Elemente vorzuschlagen

[!DNL Adobe Journey Optimizer] sendet nach Site-Besuchen eine Massen-E-Mail an qualifizierte Besucher, um beliebte Elemente vorzuschlagen. Dieser Anwendungsfall basiert darauf, dass ein Besucher eine Website besucht, aber keine bestimmten Elemente anzeigt. Die E-Mail wird stapelweise an alle Besucher gesendet, die sich für eine bestimmte Zielgruppe qualifizieren.

Ein Besucher sieht beispielsweise keine bestimmten Uhren. Vielleicht hat der Besucher einfach auf die Website geklickt und Kategorieseiten oder Blogeinträge angesehen. Daher hat das Profil [!DNL Target] keine spezifischen Informationen zu den kürzlich angezeigten Elementen. In diesem Fall verwendet [!DNL Target Recommendations] eine [Reserve-Empfehlung](/help/main/c-recommendations/c-algorithms/backup-recs.md), damit [!DNL Journey Optimizer] eine E-Mail mit Bildern und Links zu beliebten Elementen auf der Website senden kann, um den Besucher zur Rückkehr zu bewegen und möglicherweise einen Kauf zu tätigen.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-recs-ajo-integration.md}}
