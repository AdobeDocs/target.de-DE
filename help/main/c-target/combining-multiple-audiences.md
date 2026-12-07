---
keywords: Zielgruppe; Zielgruppenregeln; Kombinieren von Zielgruppen; Ausschluss; Ausschluss hinzufügen; Ausschließen; Kombinieren von Zielgruppen; Ad-hoc-Zielgruppe; Adhoc-Zielgruppe
description: Erfahren Sie, wie Sie mehrere Zielgruppen (einschließlich Adobe Experience Cloud-Zielgruppen und [!DNL Target] Zielgruppen) dynamisch kombinieren können, um Ad-hoc-Zielgruppen zu erstellen.
title: Kann ich mehrere Zielgruppen kombinieren, um eine neue Zielgruppe zu erstellen?
feature: Audiences
role: User
level: Intermediate
exl-id: 1d9bff9c-f63b-4e15-9809-71b046158b71
TQID: https://experienceleague.adobe.com/Y46Mlx-YgD1-N5U9tC4stYJeS0SfOpTJ87TAhTrSPQc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '927'
ht-degree: 11%
---
# Kombinieren mehrerer Zielgruppen {#combine-audiences}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mehrere Zielgruppen spontan kombinieren können, um eine Ad-hoc-Zielgruppe zu erstellen, und wo Sie die Kombination in einer Aktivität beginnen können.

>[!ENDSHADEBOX]

Kombinieren Sie mehrere Zielgruppen (einschließlich [!DNL Adobe Experience Cloud], [!DNL Adobe Experience Platform] und [!DNL Target] Zielgruppen) spontan, um Ad-hoc-Zielgruppen zu erstellen. Es können auch Ausschlussregeln erstellt werden, und Zielgruppen können aus einer Regel ausgeschlossen werden.

>[!NOTE]
>
>Die Quelle [!DNL Adobe Experience Platform] steht allen [!DNL Target] Kunden zur Verfügung, die die [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=en){target=_blank} verwenden. Zielgruppen, die in [!DNL Adobe Experience Platform] verfügbar sind, können unverändert verwendet oder mit vorhandenen Zielgruppen kombiniert werden, wie auf dieser Seite erläutert.
>
>Weitere Informationen finden Sie unter [Verwenden von Zielgruppen aus Adobe Experience Platform](/help/main/c-target/c-audiences/audiences.md#aep).

Beispielsweise können eine Zielgruppe „Neue Besucher“ und eine Zielgruppe &quot;Chrome-Benutzer“ für eine bestimmte Aktivität kombiniert werden, um neue Besucher mithilfe von Chrome-Browsern anzusprechen. Anstatt eine dritte Zielgruppe zu erstellen und in der **[!UICONTROL Zielgruppen]**-Bibliothek zu speichern, können die beiden Zielgruppen bei der Erstellung einer Aktivität oder beim Bearbeiten einer vorhandenen Aktivität kombiniert werden.

Ein weiteres Beispiel: Alle Kundinnen und Kunden von Treueprogrammen können angesprochen werden, indem eine bestimmte Zielgruppe von [!DNL Audience Manager] mit Treuestatus eingeschlossen und mit einer Zielgruppe von [!DNL Target] kombiniert wird, die aus Personen besteht, die sich während der aktuellen Sitzung für das Treueprogramm angemeldet haben. Die Kombination dieser beiden Zielgruppen ist einfacher als die Erstellung einer dritten, permanenten Zielgruppe.

Mit AND- und OR-Operatoren können bis zu 20 Zielgruppen kombiniert werden. Kombinierte Zielgruppen können an verschiedenen Stellen der [!DNL Target]-Benutzeroberfläche erstellt und verwendet werden.

## Kombinieren von Zielgruppen {#combine}

Kombinieren Sie Zielgruppen auf der Seite **[!UICONTROL Zielgruppe hinzufügen]**, um eine Ad-hoc-Zielgruppe zu erstellen, die nicht in der Bibliothek **[!UICONTROL Zielgruppen]** gespeichert ist. Die Orte, von denen aus diese Seite geöffnet wird, finden Sie unter [Öffnen der Seite „Zielgruppe hinzufügen“](#open-add-audience).

1. Klicken Sie auf der Seite **[!UICONTROL Zielgruppe hinzufügen]** oben rechts auf **[!UICONTROL Mehrere Zielgruppen kombinieren]**.

   ![Schrittergebnis](assets/combine_multiple_audiences2.png)

1. Die zu kombinierenden **[!UICONTROL Zielgruppen]** per Drag-and-Drop verschieben.

   ![Schrittergebnis](assets/combine_multiple_audiences1.png)

1. Geben Sie einen beschreibenden Namen für die kombinierte Zielgruppe ein und klicken Sie dann auf **[!UICONTROL Fertig]**.

### Hinzufügen einer Zielgruppe zu einem Abschnitt {#add-to-section}

Verwenden Sie die Drag-and-Drop-Funktion zum Hinzufügen von Audiences innerhalb eines vorhandenen Abschnitts als Baustein der Ebene 2.

Um beispielsweise Safari-Benutzer in die kombinierte Zielgruppe des vorherigen Beispiels aufzunehmen, suchen Sie nach der Zielgruppe „Safari-Browser“ und ziehen Sie sie in das Feld „Firefox-Browser“ auf der rechten Seite, wie im folgenden Beispiel gezeigt:

![Kombinieren_mehrerer_Zielgruppen3 Bild](assets/combine_multiple_audiences3.png)

Der Operator zwischen den beiden Zielgruppen vom Typ Browser lautet „AND“. Select erstellt in der Dropdownliste **[!UICONTROL Und]** für neue Besucher mit Firefox oder Safari eine neue kombinierte Zielgruppe und ändert sie in „ODER“. Achten Sie darauf, dass Ihre Regeln nicht alle Mitglieder der Zielgruppe ausschließen. So ist es beispielsweise nicht möglich, dass ein Besucher eine Seite mit Safari und gleichzeitig mit Firefox besucht.

>[!NOTE]
>
>Der Operator (UND/ODER) muss beim Kombinieren von Zielgruppen unverändert bleiben. Operatoren können nicht gemischt werden.

### Hinzufügen eines Ausschlusses zu einer Regel {#add-exclusion}

Um einen Ausschluss zu einer Regel hinzuzufügen, klicken Sie auf **[!UICONTROL Ausschließen]**.

![Kombinieren_mehrerer_Zielgruppen3a Bild](assets/combine_multiple_audiences3a.png)

Zielgruppe per Drag-and-Drop ablegen. Ziehen Sie beispielsweise die Zielgruppe Markt: Vereinigte Staaten in das Feld, um US-Besucher von neuen Besuchern auszuschließen.

Diese kombinierte Zielgruppe umfasst alle neuen Besucher der Website (mit Ausnahme der Besucher aus San Francisco), die Safari oder Firefox verwenden.

### Ausschließen einer Zielgruppe aus einer Regel {#exclude-audience}

Um eine Zielgruppe aus einer Regel auszuschließen, klicken Sie auf **[!UICONTROL Ausschluss]** > **[!UICONTROL Diese Zielgruppe ausschließen]**.

Eine kombinierte Zielgruppe kann beispielsweise alle neuen Besucher der Website enthalten, mit Ausnahme der Besucher, die Firefox verwenden. Der Ausschluss von Besuchern mit Firefox ist einfacher und schneller als die Erstellung einer kombinierten Zielgruppe, die explizit mehrere Browser (Safari, Chrome und Internet Explorer), aber nicht Firefox enthält.

## Öffnen der Seite [!UICONTROL Zielgruppe hinzufügen] {#open-add-audience}

Die Seite **[!UICONTROL Zielgruppe hinzufügen]** wird an mehreren Stellen in einer Aktivität geöffnet. Fahren Sie nach dem Öffnen mit [Kombinieren von Zielgruppen](#combine) fort.

### Beim Erstellen einer Aktivität {#open-creating}

Eine kombinierte Ad-hoc-Zielgruppe kann während des dreistufigen Workflows auf der Seite **[!UICONTROL Zielgruppenbestimmung]** der Aktivität erstellt werden.

1. Beim Erstellen einer [Aktivität](/help/main/c-activities/activities.md) klicken Sie auf der Seite **[!UICONTROL Zielgruppenbestimmung]** auf die drei vertikalen Ellipsen und dann auf **[!UICONTROL Zielgruppe ersetzen]**.

   ![Schrittergebnis](assets/edit_audience.png)

### Zur Verwendung beim Metrik-Targeting {#open-metric}

Auf der Seite **[!UICONTROL Ziele und Einstellungen]** der Aktivität kann eine kombinierte Ad-hoc-Zielgruppe erstellt werden, die beim Metrik-Targeting verwendet werden kann. Mit den folgenden Schritten wird ein Targeting basierend auf der Konversion unter Verwendung einer kombinierten Zielgruppe erstellt.

1. Wählen Sie beim Bearbeiten oder Erstellen einer [Aktivität](/help/main/c-activities/activities.md) auf der Seite **[!UICONTROL Ziele und Einstellungen]** für die Erfolgsmetrik **[!UICONTROL Konversion]** und dann **[!UICONTROL Eine Mbox anzeigen]** als Aktion aus.

1. Wählen Sie die gewünschte Mbox aus dem Feld **[!UICONTROL Mbox suchen]** aus.

   ![Kombinieren_mehrerer_Zielgruppen4 Bild](assets/combine_multiple_audiences4.png)

1. Klicken Sie auf das Zahnradsymbol und anschließend auf **[!UICONTROL Zielgruppen-Targeting hinzufügen]**.

1. Klicken Sie auf den Link **[!UICONTROL Zielgruppe/Zielgruppenbedingung hinzufügen]**, um das Dialogfeld **[!UICONTROL Zielgruppe hinzufügen]** anzuzeigen.

   ![Kombinieren_mehrerer_Zielgruppen5 Bild](assets/combine_multiple_audiences5.png)

### Zur Verwendung in Berichten {#open-reporting}

Auf der Seite **[!UICONTROL Ziele und Einstellungen]** der Aktivität kann eine kombinierte Ad-hoc-Zielgruppe erstellt werden, die im Reporting verwendet werden soll.

1. Beim Bearbeiten oder Erstellen einer [Aktivität](/help/main/c-activities/activities.md) klicken Sie auf der Seite **[!UICONTROL Ziele und Einstellungen]** auf das Symbol **[!UICONTROL Zielgruppe hinzufügen]**, um die Seite **[!UICONTROL Zielgruppe hinzufügen]** anzuzeigen.

   ![Kombinieren_mehrerer_Zielgruppen6 Bild](assets/combine_multiple_audiences6.png)

### Beim Bearbeiten einer Aktivität {#open-editing}

Beim Bearbeiten einer vorhandenen Aktivität kann eine kombinierte Ad-hoc-Zielgruppe erstellt werden.

1. Öffnen Sie die Aktivität zur Bearbeitung auf eine der folgenden Arten:

   * Fahren Sie auf der Seite **[!UICONTROL Aktivitäten]** mit dem Mauszeiger über die gewünschte Aktivität und klicken Sie anschließend auf das **[!UICONTROL Bearbeitungssymbol]**.
   * Klicken Sie auf die gewünschte Aktivität, um sie zu öffnen, und klicken Sie anschließend auf **[!UICONTROL Aktivität bearbeiten]**.

1. Klicken Sie auf **[!UICONTROL Konfigurieren]** > **[!UICONTROL Zielgruppen]** > **[!UICONTROL Mehrere Zielgruppen]**.

   ![Konfigurieren > Zielgruppen > Mehrere Zielgruppen](assets/combine_multiple_audiences7.png)

1. Klicken Sie auf das Symbol Mehr Optionen (drei vertikale Auslassungszeichen) neben der aktuellen Zielgruppe der Aktivität und dann auf **[!UICONTROL Zielgruppe ändern]**.

   ![Zielgruppe ändern](assets/combine_multiple_audiences8.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}
