---
keywords: Recommendations; Recommendations-Aktivität; Kriterien; Algorithmus
description: Erfahren Sie, wie Sie die Kriterien (Regeln, die bestimmen, welche Produkte oder Inhalte empfohlen werden sollen) auswählen, die in Ihrer Adobe [!DNL Target] Recommendations-Aktivität verwendet werden sollen.
title: Wie wähle ich Kriterien für eine Recommendations-Aktivität aus?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Recommendations
role: User
level: Intermediate
exl-id: 119227ec-88c3-4de9-b2cf-f7d5fa2e98f6
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 62%
---
# Kriterienauswahl

Wählen Sie die [Kriterien](/help/main/c-recommendations/c-algorithms/algorithms.md) aus, die Sie in Ihrer [!DNL Adobe Target Recommendations]-Aktivität verwenden möchten. Kriterien sind Regeln, die auf Basis vorab ermittelter Verhaltensweisen von Besuchern festlegen, welche Produkte empfohlen werden.

Sie können mehrere Empfehlungstypen untereinander testen, indem Sie mehr als ein Kriterium verwenden.

Wenn Sie mehrere Kriterien auswählen, wird der Traffic gleichmäßig zwischen den ausgewählten Kriterien ausgewählt. Wenn Sie zum Beispiel zwei Kriterien auswählen und Ihre Aktivität zur Anzeige von Standardinhalt für 20 % der Aktivitätsteilnehmer konzipiert ist, sehen 40 % der Aktivitätsteilnehmer die Empfehlungen, die durch jedes der Kriterien kontrolliert werden. Es gibt keine Option zur Änderung der Prozentsätze für die einzelnen Kriterien.

* Um nach einem vorhandenen Kriterium zu suchen (zum Beispiel wenn viele Kriterienkarten angezeigt werden), geben Sie Text in das Suchfeld ein, bis das gewünschte Kriterium erscheint, wählen Sie dieses aus und klicken Sie auf **[!UICONTROL Fertig]**.

  Einige Kriterien werden durch [!DNL Recommendations] bereitgestellt. Sie und Ihr Team können auch eigene Kriterien erstellen.

* Um neue Kriterien zu erstellen, klicken Sie auf **[!UICONTROL Kriterien erstellen]** > **[!UICONTROL Kriterien erstellen]** und geben Sie dann die Informationen für die neuen Kriterien ein. Weitere Informationen zum Erstellen neuer Kriterien finden Sie unter [Neue Kriterien erstellen](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#create-criteria).

**So wählen Sie Kriterien aus:**

1. Beim [Erstellen einer neuen Empfehlung](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity) suchen und wählen Sie im Dialogfeld **[!UICONTROL Kriterien auswählen]** ein oder mehrere Kriterien aus.

   Sie können den Filter **[!UICONTROL Industrietyp]**, den Filter **[!UICONTROL Seitentyp]** und das Kontrollkästchen **[!UICONTROL Kompatibel]** verwenden, um die Kriterienliste zu filtern. Diese Optionen helfen Ihnen bei der Suche nach den gewünschten Kriterien.

   * **Branchentyp:** Der Branchentyp wird verwendet, um bei der Kategorisierung Ihrer Kriterien in [!DNL Recommendations] zu helfen. Um die Standardeinstellung für die vertikale Branche zu ändern, klicken Sie auf **[!UICONTROL Recommendations]** > **[!UICONTROL Einstellungen]** und wählen Sie Ihre gewünschte Standardeinstellung für die vertikale Branche **[!UICONTROL aus]**.
   * **Seitentyp:** Der Seitentyp hilft ihnen, Ihre Empfehlungen zu kategorisieren. Es gibt auch integrierte Kriterien, die für jeden Seitentyp gewählt werden können.
   * **Kompatibel:** Zeigt nur diejenigen Kriterien, bei denen die ausgewählte Seite die erforderlichen Daten übermittelt. Nicht jedes Kriterium wird auf jeder Seite korrekt ausgeführt. Die Seite oder Mbox muss die `entity.id` oder die `entity.categoryId` für das aktuelle Element/die aktuellen Kategorieempfehlungen übermitteln, um kompatibel zu sein. Allgemein ist es am besten, lediglich kompatible Kriterien anzuzeigen. Wenn Sie jedoch möchten, dass inkompatible Kriterien für die Aktivität verfügbar sind, heben Sie die Auswahl für die Option **[!UICONTROL Kompatibel]** auf. Diese Option kann in Ihren Einstellungen deaktiviert oder aktiviert werden: **[!UICONTROL Recommendations]** > **[!UICONTROL Einstellungen]**.

1. Klicken Sie auf **[!UICONTROL Weiter]**, um das Dialogfeld [Design auswählen](/help/main/c-recommendations/c-design-overview/design-overview.md) anzuzeigen.

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-t-create-recs-activity-algo-select-rec.md}}
