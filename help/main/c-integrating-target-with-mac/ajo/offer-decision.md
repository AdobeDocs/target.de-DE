---
keywords: Visual Experience Composer-Optionen; Experience Composer-Optionen; Erlebnisoptionen; Angebotsentscheidung; Offer Decisioning; AJO; Journey Optimizer
description: Erfahren Sie, wie Sie einer Aktivität eine in [!DNL Adobe Journey Optimizer] erstellte Angebotsentscheidung hinzufügen.
title: Verwenden von Angebotsentscheidungen
feature: Integrations
role: User
level: Intermediate
exl-id: cec46d5c-bb5e-4cc9-8785-370f158d3f8e
badge: label="Legacy" type="Informative"
TQID: https://experienceleague.adobe.com/xEae4As4rNbPv-an3Iu8PCMzxftSAmN4iu0PEq6VDFQ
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1008'
ht-degree: 2%
---
# Verwenden von Angebotsentscheidungen {#offer-decision}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine in [!DNL Adobe Journey Optimizer] erstellte Angebotsentscheidung zu einer [!DNL Target]-Aktivität hinzufügen, einschließlich der Anforderungen, Beispielanwendungsfälle und Einschränkungen.

>[!ENDSHADEBOX]

[!DNL Adobe Target] mit [!DNL Adobe Journey Optimizer] Angebotsentscheidungen bestimmt das nächstbeste Angebot für Besucher im Web und auf Mobilgeräten und stellt es bereit.

In [!DNL Adobe Journey Optimizer] erstellte Angebotsentscheidungen können [!DNL Target] Aktivitäten (manueller **[!UICONTROL A/B-Test]** oder **[!UICONTROL Erlebnis-Targeting]**) entweder mit dem **[!UICONTROL Visual Experience Composer]** (VEC) oder dem **[!UICONTROL formularbasierten Composer]** hinzugefügt werden, um personalisierte Angebote für Besucher auf den von [!DNL Target] unterstützten eingehenden Kanälen zu testen und bereitzustellen.

Weitere Informationen zu [!DNL Adobe Journey Optimizer] und Angebotsentscheidungen finden Sie unter [Erste Schritte mit Journey Optimizer](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html?lang=de) und [Informationen zum Entscheidungs-Management](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html?lang=de).

## Voraussetzungen {#requirements}

Die folgenden Anforderungen gelten für die Verwendung von Angebotsentscheidungen in [!DNL Target].

| Anforderung | Details |
|---|---|
| Implementierung | [!DNL Adobe Target Standard] oder [!DNL Adobe Target Premium] mit der [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=de){target=_blank} implementiert. Die Funktion ist nicht verfügbar, wenn [!DNL Target] mit at.js oder anderen [!DNL Target] SDKs implementiert ist. |
| [!DNL Adobe Journey Optimizer] | [!DNL Adobe Journey Optimizer Ultimate] (AJO + Offer Decisioning) oder [!DNL Adobe Experience Platform] und das Add-on **[!UICONTROL Offer Decisioning]** Application Service. |
| Aktivitätstypen | Die Integration mit [!DNL Target]/[!DNL Adobe Journey Optimizer] unterstützt nur [manuelle **[!UICONTROL A/B-Test]**](/help/main/c-activities/t-test-ab/test-ab.md#types)- und [**[!UICONTROL Erlebnis-Targeting]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT)-Aktivitäten. Die Funktion ist nicht für andere Aktivitätstypen verfügbar. |

## Beispiele für Anwendungsfälle {#sample-use-cases}

Die folgenden Beispiele zeigen, wie die Integration [!DNL Target]/[!DNL Adobe Journey Optimizer] verwendet werden kann, um Angebotsentscheidungen in [!DNL Target] Aktivitäten bereitzustellen.

### Sportartikelwerbung

Ein Marketing-Experte für eine Sportliga möchte Inhalte auf der Homepage (sowohl auf dem Desktop als auch auf der mobilen Website) personalisieren. Der Inhalt wird anhand mehrerer Dimensionen personalisiert. Außerdem wird ein Angebot für den Einkauf von Franchise-Artikeln präsentiert. Die Abmessungen sind:

* Das Lieblingsteam des Besuchers
* Kürzliche Sportler- oder Spieleraktivitäten (z. B. Teambewegungen, Vertragsaktualisierungen oder Verletzungen)

Beispielsweise wird ein personalisiertes Erlebnis für jede der folgenden Regionen bereitgestellt: Dortmund, Frankfurt und Bochum sowie für Benutzer, die implizite und explizite Fans dieser Teams sind. Als Metriken betrachtet der Marketing-Experte Besuche und Klicks auf die Merchandise-Site.

Der Marketing-Experte entwirft eine **[!UICONTROL A/B-Test]**-Aktivität (50/50-Aufteilung) zwischen dem Standarderlebnis und dem personalisierten Erlebnis (einschließlich einer Angebotsentscheidung mit Angeboten für jede Region und jedes Team). Diese Aktivität bestimmt die Konversion und die Steigerung des personalisierten Erlebnisses im Vergleich zur Kontrolle.

### Spiel-Streaming-Plattformen

Ein Marketing-Experte für ein Gaming-Unternehmen möchte Desktop- und mobilen Anwendern aus verschiedenen Ländern ein personalisiertes Angebot für eine Game-Streaming-Plattform bereitstellen: Deutschland, Frankreich, Mexiko und Brasilien. Wenn ein Besucher von einem dieser Länder aus auf den Desktop oder die mobile Website zugreift, wird ein Angebot für Spiel-Streaming in der Landessprache und mit einem entsprechenden Preis in der Landeswährung bereitgestellt.

In [!DNL Adobe Journey Optimizer] kann für jede der Zielregionen ein personalisiertes Homepage-Hero-Angebot sowie ein Fallback-Angebot mit einem standardmäßigen Homepage-Hero erstellt werden. Anschließend kann eine Angebotsentscheidung erstellt werden, die diese Angebote und ihre Eignungsregeln enthält. Anschließend kann in [!DNL Target] eine [!DNL Experience Targeting] (XT)-Aktivität erstellt werden, und diese Angebotsentscheidung kann in den Desktop oder die mobile Website eingefügt werden, um den Besuchern das personalisierte Erlebnis zu bieten.

## Erstellen eines Erlebnisses, das eine Angebotsentscheidung verwendet {#create-experience}

Um personalisierte Angebote zu testen und bereitzustellen, fügen Sie einem Erlebnis einer [!DNL Target]-Aktivität eine Angebotsentscheidung hinzu.

1. Klicken Sie beim Bearbeiten oder Erstellen eines manuellen **[!UICONTROL A/B-Tests]** oder **[!UICONTROL Erlebnis-Targeting]** (XT) in **[!UICONTROL Visual Experience Composer]** (VEC) auf ein Seitenelement, um das Menü [Optionen](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) anzuzeigen.

   ![Optionsmenü im Visual Experience Composer](assets/options-menu1.png)

   >[!NOTE]
   >
   >Ein Erlebnis, das **[!UICONTROL Angebotsentscheidungen]** verwendet, kann auch im [**[!UICONTROL formularbasierten Experience Composer]**](/help/main/c-experiences/form-experience-composer.md) erstellt werden.

1. Klicken Sie auf **[!UICONTROL Inhalt ersetzen]** und anschließend auf **[!UICONTROL Angebotsentscheidung]**.

   Die Option **[!UICONTROL Angebotsentscheidung]** ist nur beim Bearbeiten oder Erstellen [manueller **[!UICONTROL A/B-Test]**](/help/main/c-activities/t-test-ab/test-ab.md#types)- oder [**[!UICONTROL Experience Targeting]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT)-Aktivitäten verfügbar. Diese Option steht für andere Aktivitätstypen nicht zur Verfügung. Die verfügbaren Optionen im Menü variieren je nach ausgewähltem Element.

   ![Optionsmenü im Visual Experience Composer](assets/options-menu.png)

1. Wählen Sie in der Leiste **[!UICONTROL Angebotsentscheidung hinzufügen]** auf der rechten Seite des VEC die gewünschte Sandbox aus und klicken Sie dann auf **[!UICONTROL Angebotsentscheidung auswählen]**.

   Eine [Sandbox](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html?lang=de){target=_blank} in [!DNL Adobe Experience Platform] unterteilt eine Instanz in virtuelle Umgebungen. Beispielsweise können eine Produktionsumgebung und eine Staging-Umgebung vorhanden sein. Eine [Platzierung](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html?lang=de){target=_blank} in [!DNL Adobe Journey Optimizer] hilft sicherzustellen, dass der richtige Angebotsinhalt am richtigen Ort angezeigt wird.

   ![Sandbox- und Platzierungs-Dropdown-Listen im Dialogfeld Angebotsentscheidung hinzufügen](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. Wählen Sie die gewünschte Platzierung und Angebotsentscheidung aus und klicken Sie dann auf **[!UICONTROL Hinzufügen]**.

   ![Dialogfeld für Angebotsentscheidung auswählen](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

1. Die Website wird im VEC angezeigt, wo die neu erstellte Angebotsentscheidung in der Leiste **[!UICONTROL Änderungen]** angezeigt wird. Ein Angebot unter **[!UICONTROL Angebotsvorschau]** am Ende der **[!UICONTROL Leiste Angebotsentscheidung]** kann angeklickt werden, um die Angebotsentscheidung zu prüfen.

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![Angebotsvorschau](assets/offer-preview2.png)

1. Schließen Sie die Erstellung der Aktivität ab, indem Sie die Schritte **[!UICONTROL Zielgruppenbestimmung]** und **[!UICONTROL Ziele und Einstellungen]** des dreiteiligen geleiteten Workflows abschließen.

   >[!IMPORTANT]
   >
   >Um sicherzustellen, dass die Aktivität [!DNL Target] personalisiert ist, stellen Sie sicher, dass das Start- und Enddatum der aktuellen Aktivität mit dem Start- und Enddatum der Angebotsentscheidung in [!DNL Adobe Journey Optimizer] übereinstimmen. Wenn das Start- und Enddatum [!DNL Target] außerhalb des Datumsbereichs der Angebotsentscheidung liegt, wird den Besuchern der Standardinhalt [!DNL Target] angezeigt.

## Hinweise und Einschränkungen {#limitations}

Beachten Sie bei Angebotsentscheidungen die folgenden Informationen:

* [[!UICONTROL Analytics als Berichtsquelle]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) kann nicht verwendet werden, wenn Angebotsentscheidungen in einer Aktivität verwendet werden. Wählen Sie [!DNL Target] als Berichtsquelle auf der Seite **[!UICONTROL Ziele und Einstellungen]** während der Aktivitätseinrichtung, wenn in der Aktivität Angebotsentscheidungen verwendet werden.
* Angebote mit dem Inhaltstyp text/html unterstützen nicht die Bereitstellung von deliveryURL-Inhalten. Die deliveryURL wird nur durch den [formularbasierten Experience Composer](/help/main/c-experiences/form-experience-composer.md) unterstützt, wobei der Client für das explizite Abrufen und Erstellen des Inhalts verantwortlich ist.
* Die Berichterstellung von [!DNL Target] bietet keine Berichterstellung auf Angebotsentscheidungsebene.
* Die Visualisierung von [QA-Links](/help/main/c-activities/c-activity-qa/activity-qa.md) für [!DNL Target] Erlebnisse, die Angebotsentscheidungen enthalten, wirkt sich auf die in [!DNL Adobe Journey Optimizer] festgelegte Frequenzlimitierung für diese Angebotsentscheidungen aus.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
