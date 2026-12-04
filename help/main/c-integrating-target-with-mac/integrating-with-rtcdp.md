---
keywords: Real-time Customer Data Platform;rtcdp;Personalisierung;AEP-Zielgruppen;Adobe Experience Platform-Zielgruppen;Profilattribute
description: Erfahren Sie, wie Sie mit der Integration von [!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP) umfassendere Kundendaten und eine wirkungsvollere Personalisierung bereitstellen können.
title: Integration mit Real-Time Customer Data Platform
feature: Integrations
role: User, Admin, Developer
level: Intermediate
exl-id: 1c066b62-91a2-4b8c-807a-3cc56fca7778
TQID: https://experienceleague.adobe.com/0Zw98ulFxHFH-PdV8tmocpOXYCKR2ciKtqFKwD44iiM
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
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1141'
ht-degree: 40%
---
# Integrieren mit [!DNL Real-Time Customer Data Platform] {#rtcdp-integration}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie die Integration von [!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP) umfassendere Kundendaten und eine wirkungsvollere Personalisierung bietet, einschließlich Implementierungsszenarien, Segmentauswertungszeit, Profilattribute und Videos.

>[!ENDSHADEBOX]

## Überblick {#overview}

Die auf [!DNL Adobe Experience Platform] aufbauende [!DNL Real-Time Customer Data Platform] (RTCDP) hilft Unternehmen, bekannte und anonyme Daten aus mehreren Unternehmensquellen zusammenzuführen. RTCDP ermöglicht die Erstellung von Kundenprofilen, mit denen in Echtzeit personalisierte Kundenerlebnisse auf allen Kanälen und Geräten bereitgestellt werden können.

Weitere Informationen zu RTCDP finden Sie unter [Übersicht über Real-Time Customer Data Platform](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=de){target=_blank}.

>[!NOTE]
>
>Diese Seite konzentriert sich auf die Integration von [!DNL Target] mit RTCDP. Seit August 2026 ist das zugrunde liegende **[!UICONTROL Adobe Target]**-Ziel im Experience Platform-Zielkatalog auch für Organisationen mit [!DNL Adobe Journey Optimizer] verfügbar, die nicht über Real-Time CDP verfügen. Weitere Informationen dazu, welche Funktionen für jeden Berechtigungstyp verfügbar sind, finden Sie unter [Berechtigung](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=de#entitlement){target=_blank}.

Zu den wichtigsten Funktionen gehören:

* Direkte [!DNL Target]-Integration mit Real-Time CDP/[!DNL Adobe Experience Platform] am Edge (beseitigt die Abhängigkeit von [!DNL Audience Core services] – AAM)
* **[!UICONTROL Target-Edge-Zielkarte]** mit Governance und Richtliniendurchsetzung
* Real-Time CDP-Segmente und freigegebene Profilattribute

## Implementierungsszenarien {#implementation-scenarios}

Die folgende Tabelle zeigt, welcher Anwendungsfall für Personalisierung (nächste Sitzung oder dieselbe Seite) für jede Kombination von Lösungen und Implementierungsmethoden verfügbar ist.

| Implementierung | „Lösungen“ | Anwendungsfall aktiviert |
| --- | --- | --- |
| **[!UICONTROL at.js]** | [!DNL Adobe Audience Manager] (AAM) und [!DNL Target] | Personalisierung der nächsten Sitzung |
| **[!UICONTROL at.js]** | [!DNL RTCDP] (Premium oder Ultimate) und [!DNL Target] | Personalisierung der nächsten Sitzung |
| **[!UICONTROL at.js]** | [!DNL RTCDP] (beliebige SKU), [!DNL AAM] und [!DNL Target] | Personalisierung der nächsten Sitzung |
| [!DNL Adobe Experience Platform Web SDK] oder [!DNL Experience Platform Server-Side API] | [!DNL RTCDP] (beliebige SKU) und [!DNL Target] | <ul><li>Personalisierung der nächsten Sitzung</li><li>Personalisierung derselben Seite über Edge</li><li>Governance bei Freigabe von Segmenten erzwungen</li></ul> |
| [!DNL Adobe Experience Platform Web SDK] oder [!DNL Experience Platform Server-Side API] | [!DNL RTCDP] (beliebige SKU), [!DNL AAM] und [!DNL Target] | <ul><li>Personalisierung der nächsten Sitzung<ul><li>[!DNL AAM] Segmente</li><li>Drittanbietersegmente über [!DNL AAM]</li></ul></li><li>Personalisierung derselben Seite über Edge<ul><li>[!DNL RTCDP] Segmente</li><li>Governance bei Freigabe von Segmenten erzwungen</li></ul></li></ul> |
| Mischung aus **[!UICONTROL at.js]** und [!DNL Platform Web SDK] | [!DNL RTCDP] (beliebige SKU) und [!DNL Target] | <ul><li>Personalisierung der nächsten Sitzung<ul><li>Für alle Seiten mit **[!UICONTROL at.js]**</li></ul></li><li>Personalisierung derselben Seite<ul><li>Für alle Seiten mit [!DNL Platform Web SDK]</li></ul></li></ul> |
| Mischung aus **[!UICONTROL at.js]** und [!DNL Platform Web SDK] | [!DNL RTCDP] (beliebige SKU), [!DNL AAM] und [!DNL Target] | <ul><li>Personalisierung der nächsten Sitzung<ul><li>Für alle Seiten mit **[!UICONTROL at.js]**</li><li>[!DNL AAM] Segmente</li><li>Drittanbietersegmente über [!DNL AAM]</li></ul></li></ul> |

## Segmentbewertungszeit {#segment-evaluation-time}

Die folgende Tabelle zeigt die Segmentbewertungszeit für Ereignisse aus verschiedenen Implementierungsszenarien:

| Szenario | Edge-Segment (Millisekundenbewertung) | Streaming-Segment (Minutenbewertung) | Batch-Segmentbewertung |
| --- | --- | --- | --- |
| Ereignisse/Daten aus [!DNL Adobe Experience Platform] SDKs | Ja | Ja | K. A. |
| Ereignisse von **[!UICONTROL at.js]** | Nein | Ja | K. A. |
| Ereignisse aus [!DNL Target Mobile] SDKs | Nein | Ja | K. A. |
| Ereignisse aus Batch-Upload | Nein | Nein | Ja |
| Ereignisse aus Offline-Daten (Stream) | Nein | Ja | Ja |

## Verwenden von Zielgruppen aus [!DNL Adobe Experience Platform] {#aep}

Die Verwendung von [Zielgruppen](/help/main/c-target/c-audiences/audiences.md), die in [!DNL Adobe Experience Platform] erstellt wurden, liefert umfassendere Kundendaten, die zu einer wirkungsvolleren Personalisierung führen.

Durch Verbinden von [!DNL Target] und [!DNL Real-Time Customer Data Platform] können Kundinnen und Kunden ihre Web-Personalisierung anreichern. Durch diese Integration werden neue Segmente freigeschaltet, auf die für [!DNL Target] möglicherweise nicht zugegriffen werden konnte, um die Echtzeit-Personalisierung in Millisekunden auf der ersten Seite des Web-Besuchs eines Kunden bzw. einer Kundin zu ermöglichen. Durch die Verwendung von in [!DNL Adobe Experience Platform] erstellten Zielgruppen und Profilattributen werden die verfügbaren Datenpunkte erweitert, was eine umfassendere Personalisierung ermöglicht.

Diese Integration erschließt wichtige Anwendungsfälle mit Real-Time CDP:

* Personalisierung für gleiche Seite / nächsten Treffer
* Personalisierung für erstmalige / unbekannte Benutzende

## Freigeben von Real-Time CDP-Profilattributen für [!DNL Target] {#rtcdp-profile-attributes}

Real-Time CDP-Profilattribute können für [!DNL Target] freigegeben werden, um sie in HTML- und [JSON-Angeboten](/help/main/c-experiences/c-manage-content/create-json-offer.md) zu verwenden.

### Einschränkungen und Überlegungen zu Funktionen {#limitations}

Beachten Sie Folgendes:

* Attribute innerhalb eines Angebots müssen aus derselben **[!UICONTROL Experience Platform]**-Sandbox stammen. Anders ausgedrückt: Ein Angebot darf keine Attribute aus verschiedenen **[!UICONTROL Experience Platform]**-Sandboxes enthalten.
* Attribute innerhalb eines Angebots können aus verschiedenen Quellen stammen, nämlich aus dem Profil [!DNL Target] und dem Profil **[!UICONTROL Experience Platform]**. Mit anderen Worten: Attribute können unabhängig davon kombiniert werden, ob sie aus [!DNL Target] oder dem Profil **[!UICONTROL Experience Platform]** stammen.
* Wenn ein Angebot definiert ist, können Standardwerte für **[!UICONTROL Real-Time CDP-Profilattribute]** zugewiesen werden, falls das Attribut keinen expliziten Wert hat. Wenn beispielsweise eine Einverständnis- oder Governance-Richtlinie das im Personalisierungsdienst verwendete Attribut blockiert, kann stattdessen der Standardwert verwendet werden.
* [!DNL Target] unterstützt nur den Datentyp „Zeichenfolge“ für [!DNL Adobe Experience Platform] Profilattribute, die in Angeboten verwendet werden sollen. Attribute vom Typ „Zuordnung“ und „Array“ werden noch nicht unterstützt.

### JSON-Beispielanwendungsfall {#json-sample}

Ein Online-Marketing-Experte möchte, dass AEP/Unified Profile Attributwerte für [!DNL Target] freigibt, um Personalisierung in Echtzeit zu bieten. Durch die Verwendung von **[!UICONTROL Real-Time CDP-Profilattributen]** kann der Wert des Attributs **[!UICONTROL Experience Platform]** in einem [!DNL Target]-Angebot mithilfe von Token-Ersetzung angezeigt werden. Beispielsweise verwendet die Personalisierung entsprechend der Lieblingsfarbe eines Kunden `${aep.profile.favoriteColor}`, und die Treuestufe und der Treuepunktwert verwenden die Token `${aep.loyalty.tier}` und `${aep.loyalty.points}`.

Ein JSON-Angebot, das AEP-/Unified Profile-Attribute mit [!DNL Target] teilt, wird wie folgt erstellt:

1. Beim [Erstellen eines JSON-Angebots](/help/main/c-experiences/c-manage-content/create-json-offer.md) wählen Sie aus der Liste **[!UICONTROL Profil-Sandbox-Namen auswählen]** die gewünschte Sandbox aus.

1. Wählen Sie in der Liste **[!UICONTROL Profilattribut auswählen]** die gewünschten Attribute aus.

1. (Optional) Wählen Sie aus der Liste **[!UICONTROL Standardwert einfügen]** die gewünschten Werte aus.

1. Klicken Sie auf **[!UICONTROL Hinzufügen]**.

## Weitere Informationen {#more-information}

Weitere Informationen finden Sie in den folgenden Themen:

* [Ziele - Versionshinweise](https://experienceleague.adobe.com/docs/experience-platform/release-notes/latest.html?lang=de#destinations){target=_blank}
* [Konfigurieren von Personalisierungszielen für die Personalisierung der gleichen und der nächsten Seite](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=de){target=_blank}
* [Adobe Target-Verbindung](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=de){target=_blank}
* [Attribute zuordnen](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-profile-request-destinations.html?lang=de#map-attributes){target=_blank}
* [Aktivieren von Zielgruppen für Edge-Personalisierungsziele](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-edge-personalization-destinations.html?lang=de){target=_blank}
* [Personalisierung der gleichen und der nächsten Seite über die  [!DNL Adobe Target] - und benutzerdefinierten Personalization-Ziele](https://experienceleague.adobe.com/docs/experience-platform/destinations/destinations-faq.html?lang=de#same-next-page-personalization?lang=de){target=_blank}

## Videos und Blogposts {#videos-blogs}

Die folgenden Videos und Blogposts enthalten weitere Informationen zur verbesserten Personalisierung mit [!DNL Target] und RTCDP.

+++ Video: Personalisierung für den nächsten Treffer mit Real-Time CDP und [!DNL Adobe Target]

In diesem Video wird gezeigt, wie beim nächsten Treffer mit [!DNL Real-Time Customer Data Platform] und [!DNL Adobe Target] personalisiert werden kann. Das Ziel [!DNL Adobe Target] in [!DNL Real-Time CDP] ermöglicht die Verwendung von [!DNL Experience Platform] Segmenten in [!DNL Adobe Target] für die Personalisierung derselben Seite und die Personalisierung der nächsten Seite mit Governance- und Datenschutzunterstützung.

Weitere Informationen finden Sie unter [Personalisierung für den nächsten Treffer mit Real-Time CDP und Adobe Target](https://experienceleague.adobe.com/docs/platform-learn/tutorials/experience-cloud/next-hit-personalization.html?lang=de){target=_blank}.

>[!VIDEO](https://video.tv.adobe.com/v/343070?captions=ger&quality=12&learn=on)

+++

+++ Video: Konfigurieren des [!DNL Adobe Target]-Ziels in [!DNL Real-Time Customer Data Platform]

In diesem Video wird gezeigt, wie Sie das Ziel [!DNL Adobe Target] in [!DNL Real-Time Customer Data Platform] konfigurieren können, um mit dem Senden von Segmenten und Profilattributen von [!DNL Real-Time CDP] an [!DNL Target] zu beginnen.

>[!VIDEO](https://video.tv.adobe.com/v/3449802/?captions=ger&learn=on)

+++

+++ Video: Aktivieren von Segmenten und Profilattributen

In diesem Video wird gezeigt, wie Segmente und Profilattribute von [!DNL Adobe Real-Time Customer Data Platform] bis [!DNL Adobe Target] aktiviert werden, um in Echtzeit personalisierte Inhalte in Websites, Mobile Apps und anderen digitalen Eigenschaften anzuzeigen.

>[!VIDEO](https://video.tv.adobe.com/v/3447364/?captions=ger&learn=on)

+++

+++ Video: Verwenden von [!DNL Real-Time CDP]-Segmenten in [!DNL Target]

In diesem Video wird gezeigt, wie [!DNL Real-Time Customer Data Platform] Segmente in [!DNL Adobe Target] verwendet werden, um personalisierte Erlebnisse auf Websites und in Mobile Apps bereitzustellen.

>[!VIDEO](https://video.tv.adobe.com/v/3446836/?captions=ger&learn=on)

+++

+++ Video: Verwenden von [!DNL Real-Time CDP]-Profilattribute in [!DNL Adobe Target]

In diesem Video wird gezeigt, wie [!DNL Adobe Real-Time Customer Data Platform] Profilattribute in [!DNL Adobe Target] verwendet werden, um personalisierte Erlebnisse auf Websites und in Mobile Apps bereitzustellen.

>[!VIDEO](https://video.tv.adobe.com/v/3451902/?captions=ger&learn=on)

+++

+++ [!DNL Adobe Target]-Blog und -Video: Verbesserte Personalisierung derselben Seite

[[!DNL Adobe] kündigt den Enhanced Personalization für dieselbe Seite mit  [!DNL Adobe Target]  und  [!DNL Real-time Customer Data Platform] an](https://blog.adobe.com/en/publish/2021/10/05/adobe-announces-same-page-enhanced-personalization-with-adobe-target-real-time-customer-data-platform){target=_blank}

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-integrating-with-rtcdp.md}}
