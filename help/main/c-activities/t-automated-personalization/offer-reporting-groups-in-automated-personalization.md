---
keywords: Automated Personalization;Angebot;Reporting;Gruppe;Berichtsgruppe;Zuordnung
description: Erfahren Sie, wie Sie in [!DNL Adobe Target] [!UICONTROL Automated Personalization]-Aktivitäten Berichtsgruppen für Angebote verwenden.
title: Kann ich Berichtsgruppen für Angebote in [!UICONTROL Automated Personalization]-Aktivitäten verwenden?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Reports
role: User
level: Intermediate, Experienced
exl-id: 9058a6c5-c651-480f-9b23-d0782a13b042
TQID: 'https://experienceleague.adobe.com/VW3zVGXb3IuQMDaRyidbkjsbUrojvwFsvwP3yRVeHp4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '926'
ht-degree: 3%
---
# Berichtsgruppen für Angebote in [!UICONTROL Automated Personalization] {#offer-reporting-groups}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Berichtsgruppen für Angebote in **[!UICONTROL Automated Personalization]**-Aktivitäten funktionieren, wie Sie sie einrichten und wie Sie sie in Berichten anzeigen können.

>[!ENDSHADEBOX]

Mit Berichtsgruppen können Sie die Angebote einer [!DNL Adobe Target] [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md) (AP)-Aktivität in Gruppen organisieren. Berichtsgruppen erfüllen zwei grundlegende Funktionen:

* Über sie können Sie Angebote gruppiert in AP-Aktivitätsberichten anzeigen.
* Sie spielen eine wichtige Rolle bei der Funktionsweise der [!DNL Target] Personalisierungsmodelle.

Wenn Sie Berichtsgruppen verwenden, erstellt [!DNL Target] ein Personalisierungsmodell für jede Berichtsgruppe, wobei die Daten aus allen Angeboten in dieser Gruppe verwendet werden. Ohne Berichtsgruppen erstellt [!DNL Target] ein Personalisierungsmodell für jedes Angebot in Ihrer AP-Aktivität.

Berichtsgruppen reduzieren auch die Datenanforderungen für die Verwendung von **[!UICONTROL Automated Personalization]**, wenn Ihre Aktivitätseinrichtung nicht über genügend Daten verfügt, um ein Personalisierungsmodell pro Angebot zu erstellen. Sie helfen beim „Kaltstart“-Problem mit neuen Angeboten, die mit ähnlichen Angeboten gruppiert sind, sodass jedes Modell über mehr Daten verfügt, die trainiert werden können.

Dieser Ansatz funktioniert gut, wenn Besucher auf alle Angebote in einer Gruppe auf dieselbe Weise reagieren, sodass Gruppenangebote mit ähnlichen Konversionsraten angezeigt werden. Unterteilen Sie niemals alle Angebote in eine einzige Berichtsgruppe und gruppieren Sie keine Angebote mit unterschiedlichen Konversionsraten, da beide Optionen die Effektivität der [!DNL Target] Personalisierungsmodelle verringern können.

>[!NOTE]
>
>Wenn ein Angebot aus einer Berichtsgruppe entfernt oder in einer Berichtsgruppe ersetzt wird, wird der historische Traffic, der zu diesem Angebot geführt hat, auch aus der Gruppe gelöscht, sodass gelöschte Angebote nicht zu den Daten beitragen, die die Personalisierungsmodelle von [!DNL Target] zum Lernen verwenden.


## Zu beachten

### Berichtsgruppen für Live-Aktivitäten verwenden

Berichtsgruppen beeinflussen, wie [!DNL Target] seine Modelle erstellt. Daher empfiehlt [!DNL Adobe], Berichtsgruppen nur dann zu verwenden, wenn Sie Angebote ersetzen oder hinzufügen möchten, während eine Aktivität live ist. Wenn ein neues Angebot in eine Live-Aktivität eingeführt wird, kann [!DNL Target] durch Einfügung des neuen Angebots in eine Gruppe mit vorhandenen ähnlichen Angeboten die bereits für die anderen Angebote in der Gruppe erfassten Daten verwenden, um mehr über das neue Angebot zu erfahren.

### Wie Daten für Angebote und Standorte aufgezeichnet werden

AP-Aktivitäten verfügen über Kombinationen aus Standort und Angebot (Modellvariablen). Wenn [!DNL Target] Daten in Berichten aufzeichnet, werden diese Kombinationen berücksichtigt, sodass klar ist, aus welchem Ereignis (Anzeige, Klick usw.) das Angebot stammt.

Eine Aktivität kann beispielsweise über mehrere Standorte und Angebote verfügen, die sich überschneiden können. Wenn ein Besucher mehr als eines dieser Angebote an verschiedenen Orten sieht, zeichnet [!DNL Target] nur Daten für diese Angebote auf. Wenn derselbe Besucher später auf ein Angebot klickt, zeichnet [!DNL Target] nur ein Ereignis aus dieser Kombination auf (nicht für alle Kombinationen).

Wenn der Klick von einem anderen Ort stammt, der in einer Metrik vorhanden ist, aber kein Angebot anzeigt, wird das Ereignis unter der Aktivität protokolliert, jedoch nicht für eine Kombination aus Angebot und Ort. Daher wird dieses Angebot nicht in der Berichtsgruppe für Angebote angezeigt. Dieses Verhalten tritt auf, weil der Klick möglicherweise aus einer anderen Mbox als der stammt, die das Angebot bereitgestellt hat. In diesem Fall ist die Metrik mit der Aktivität verknüpft, aber nicht mit dem Angebot.

## Einrichten von Berichtsgruppen

Durch die Zuweisung von Angeboten zu Berichtsgruppen wird festgelegt, wie [!DNL Target] seine Personalisierungsmodelle erstellt und wie die Angebote in den Aktivitätsberichten angezeigt werden. Die Gruppen können eingerichtet werden, während Sie die Aktivität erstellen, oder auch später, wenn Sie einer Live-Aktivität neue Angebote hinzufügen.

1. Klicken Sie auf der Seite **[!UICONTROL Erlebnisse]** einer AP-Aktivität auf das Symbol **[!UICONTROL Inhalt verwalten]** (![Symbol „Inhalt verwalten“](/help/main/assets/icons/Experience.svg) ).

1. Klicken Sie auf die Registerkarte **[!UICONTROL Angebote]** oben im Dialogfeld **[!UICONTROL Inhalt verwalten]**.

   ![Symbol konfigurieren](../assets/ap-offers-2.png)

1. (Bedingt) Wählen Sie die Angebote aus, die einer Berichtsgruppe hinzugefügt werden sollen.

   * Um ein einzelnes Angebot hinzuzufügen, klicken Sie auf das Symbol **[!UICONTROL Weitere Aktionen]** (![Symbol für weitere Aktionen](/help/main/assets/icons/MoreSmall.svg) ) für das Angebot und dann auf **[!UICONTROL Berichtsgruppe]**.
   * Um mehrere Angebote gleichzeitig hinzuzufügen, aktivieren Sie die Kontrollkästchen für die Angebote und klicken dann unten im Dialogfeld auf **[!UICONTROL Berichtsgruppe]**.

1. Weisen Sie die ausgewählten Angebote einer Reporting-Gruppe zu.

   * Um die Angebote einer bestehenden Berichtsgruppe zuzuweisen, wählen Sie **[!UICONTROL Bestehend]**, wählen Sie die Berichtsgruppe aus der Dropdown-Liste aus und klicken Sie dann auf **[!UICONTROL Bestätigen]**.
   * Um eine Berichtsgruppe für die Angebote zu erstellen, wählen Sie **[!UICONTROL Neu]**, benennen Sie die neue Berichtsgruppe und klicken Sie dann auf **[!UICONTROL Bestätigen]**.

Um die Liste der Angebote einzugrenzen, filtern Sie sie mit der Liste **[!UICONTROL Standort]** nach Standort oder mit der Liste **[!UICONTROL Berichtsgruppe]** nach Berichtsgruppe. Die Liste **[!UICONTROL Berichtsgruppe]** bietet auch die Option **[!UICONTROL Nicht zugewiesene Angebote]**, die die Angebote anzeigt, die noch zu keiner Berichtsgruppe gehören, sodass Sie sie einer Berichtsgruppe zuweisen können.

Informationen zur Zielgruppenbestimmung eines Angebots für bestimmte Zielgruppen finden Sie unter [Target-**[!UICONTROL Automated Personalization]**-Angebote](/help/main/c-activities/t-automated-personalization/ap-target-offers.md#set-up-targeting-rules).

## Anzeigen von Angeboten in einer Berichtsgruppe

Der Bericht **[!UICONTROL Angebotsebene]** zeigt die Leistung der Angebote einer Aktivität, gruppiert nach Berichtsgruppe, sodass Sie die Gruppen und die einzelnen Angebote vergleichen können.

1. Klicken Sie auf **[!UICONTROL Aktivitäten]**, dann auf die **[!UICONTROL Automated Personalization]**-Aktivität in der Liste und anschließend auf die Registerkarte **[!UICONTROL Berichte]**, um den Bericht [Angebotsebene](/help/main/c-reports/personalization-reports/reports-ap.md) anzuzeigen.

   Wenn Sie viele Aktivitäten haben, klicken Sie auf das Symbol **[!UICONTROL Filter anzeigen]** (funnel) und aktivieren Sie dann das Kontrollkästchen **[!UICONTROL Automated Personalization]**, um nur **[!UICONTROL Automated Personalization]**-Aktivitäten anzuzeigen.

1. Klicken Sie auf **[!UICONTROL Steuerung]** oder **[!UICONTROL Zielgruppe]** in der Tabelle, um die nicht gruppierten Angebote und die Angebote innerhalb der Berichtsgruppen anzuzeigen.

   ![Angebotsgruppen: Kontrolle und Zielgruppe](/help/main/c-reports/assets/offer-groups.png)

Informationen zur Verwendung von **[!UICONTROL Automated Personalization]**-Berichten (einschließlich des **[!UICONTROL Berichts zur Angebotsebene]**) finden Sie unter [Zusammenfassungsberichte zur Automated Personalization](/help/main/c-reports/personalization-reports/reports-ap.md).

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-offer-reporting-groups-in-automated-personalization.md}}
