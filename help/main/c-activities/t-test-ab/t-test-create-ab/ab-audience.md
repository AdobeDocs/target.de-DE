---
keywords: Zielgruppe;Zielgruppe auswählen;Zielgruppe wählen;Auswahl
description: Definieren, welche Site-Besucher basierend auf Zielgruppenkriterien an Ihrer Adobe [!DNL Target]-Aktivität teilnehmen.
title: Wie kann ich eine Zielgruppe in einer [!DNL Target] A/B-Aktivität Select?
feature: A/B Tests
role: User
level: Intermediate
exl-id: 281ae227-c593-4b71-ad12-865430b332be
TQID: 'https://experienceleague.adobe.com/7W8BrRxk4mKlYlgGb-GSOuc0kRMRWBvSochz9STYrTs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '497'
ht-degree: 2%
---
# Zielgruppenauswahl {#select-audience}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Zielgruppe einer A/B-Aktivität auswählen, erstellen, kombinieren, anzeigen, bearbeiten und kopieren und den Prozentsatz der einzuschließenden Besucher festlegen.

>[!ENDSHADEBOX]

Die Zielgruppe bestimmt, welche qualifizierten Besucher in Ihre [!DNL Adobe Target]-Aktivität eingegeben werden.

Der Schritt **[!UICONTROL Zielgruppenbestimmung]** des dreiteiligen geleiteten Workflows beim [Erstellen einer Aktivität](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) zeigt ein Flussdiagramm an, das Sie durch die Schritte zum Zuweisen einer Zielgruppe und ihres Traffic-Prozentsatzes, zum Auswählen der Traffic-Zuordnungsmethode und zum Angeben der Traffic-Zuordnung für jedes Erlebnis in der Aktivität führt.

![Targeting-Schritt im A/B-Test](/help/main/c-activities/t-test-ab/t-test-create-ab/assets/ab_flow-new-ui.png)

Weitere Informationen zu allen Optionen im Flussdiagramm finden Sie unter [Erstellen einer A/B-Test-Aktivität](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md).

## Select - Eine Zielgruppe für die Aktivität

Die Zielgruppe steuert, wer Ihre Aktivität sieht. Nur Besucher, die mit der Zielgruppe übereinstimmen, können sie eingeben und Sie entscheiden, welcher Anteil an diesen Besuchern teilnimmt. Standardmäßig ist die Aktivität für alle Besuchenden vorgesehen.

1. Klicken Sie auf das Steuerelement **[!UICONTROL Alle Besucher]**, um eine andere Zielgruppe für die Aktivität auszuwählen.

   **[!UICONTROL Alle Besucher]** ist die Standardzielgruppe. Behalten Sie für einen A/B-Test ohne spezielle Zielgruppen-Zielgruppe die Standardeinstellung bei. Wenn Sie eine andere Zielgruppe auswählen, wird deren Name im Steuerelement ganz links angezeigt.

1. Klicken Sie auf das Symbol **[!UICONTROL Ersetzen]** (![Ersetzen-Symbol](/help/main/assets/icons/Retweet.svg) ).

   ![](../../assets/audience_activity.png)

1. Durchsuchen Sie im Dialogfeld **[!UICONTROL Zielgruppe hinzufügen]** die aus der **[!UICONTROL Zielgruppenbibliothek]** ausgewählten Zielgruppen, oder erstellen Sie eine Zielgruppe auf Basis einer Aktivität.

   Die **[!UICONTROL Zielgruppenbibliothek]** enthält Zielgruppen, die zuvor definiert wurden, einschließlich einiger allgemeiner Zielgruppen, die als Teil von [!DNL Target] vorkonfiguriert sind.

   ![](../../assets/audience_activity_2.png)

1. Klicken Sie auf das Symbol **[!UICONTROL Informationen]** ( ![Informationssymbol](/help/main/assets/icons/InfoOutline.svg) ) neben einer Zielgruppe, um Details zu dieser Zielgruppe anzuzeigen, einschließlich ihrer Quelle und Attribute.

   ![](../../assets/audience_activity_3.png)

   Sie können auch auf **[!UICONTROL Vollständige Details anzeigen]** klicken, um zusätzliche Details zur Audience anzuzeigen.

1. (Bedingt) Klicken Sie auf **[!UICONTROL Kombinieren von Zielgruppen]**, um eine Zielgruppe zu erstellen, die mehrere Zielgruppen kombiniert[&#128279;](/help/main/c-target/combining-multiple-audiences.md).

   +++ Schritte zum Erstellen einer neuen Zielgruppe

   Um eine neue Zielgruppe zu erstellen, die sich noch nicht in der **[!UICONTROL Zielgruppenbibliothek]** befindet, klicken Sie auf **[!UICONTROL Zielgruppe erstellen]**, definieren Sie die Zielgruppe und klicken Sie dann auf **[!UICONTROL Fertig]**.

   Während des Workflows [Zielgruppe erstellen](/help/main/c-target/c-audiences/create-audience.md) können Sie aus den folgenden Optionen auswählen:

   * **[!UICONTROL Zielgruppenbibliothek]**: Erstellen Sie eine On-Demand-Zielgruppe, die in der **[!UICONTROL Zielgruppenbibliothek]** gespeichert wird und bei anderen Aktivitäten wiederverwendet werden kann.
   * **[!UICONTROL Nur diese Aktivität]**: Erstellen Sie eine [aktivitätsspezifische Zielgruppe](/help/main/c-target/creating-activity-only-audience.md), die nicht in der **[!UICONTROL Zielgruppenbibliothek]** gespeichert ist und nur in der aktuellen Aktivität verwendet werden kann.

   +++

1. Sie können eine Zielgruppe bearbeiten oder kopieren, indem Sie auf das Symbol **[!UICONTROL Mehr Aktionen]** ( Symbol ![Mehr Aktionen](/help/main/assets/icons/More.svg) ) neben der gewünschten Zielgruppe klicken.

1. Klicken Sie nach Auswahl der Zielgruppe auf **[!UICONTROL Zielgruppe zuweisen]**.

1. Klicken Sie im rechten Bereich auf **[!UICONTROL Besucherprozentsatz]** und geben Sie dann den Prozentsatz der qualifizierten Besucher an, die in die Aktivität aufgenommen werden sollen.

1. Wenn Sie mit Ihrer Audience zufrieden sind, klicken Sie auf **[!UICONTROL Weiter]**, um zum dritten Schritt des dreistufigen geleiteten Workflows zu wechseln.

>[!NOTE]
>
>Zielgruppen werden automatisch im Hintergrund importiert, wenn Sie die Liste **[!UICONTROL Zielgruppe]** öffnen, und die importierten Zielgruppen sind älter als 10 Minuten.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-t-test-create-ab-ab-audience.md}}
