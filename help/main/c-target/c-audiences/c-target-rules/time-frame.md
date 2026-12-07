---
keywords: Zeitraum; Startdatum; Enddatum; Start-/Enddatum; Zeitrahmen; Zielzeitplan; Wochenaufteilung; Tagesaufteilung; Aufteilung
description: Erfahren Sie, wie Sie mit Start- und Enddaten und -zeiten Benutzerinnen und Benutzer ansprechen können, die Ihre Site während eines bestimmten Zeitraums besuchen.
title: Kann ich Besucherinnen und Besucher ansprechen, die meine Website zu bestimmten Zeiten besuchen?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 814d545d-baee-4f8b-a2ed-ed68fceaeb7f
TQID: https://experienceleague.adobe.com/EilEXJtLuzmytW8OmhGbhOTfsVxx4WuTKfT6zgmFYdc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '520'
ht-degree: 9%
---
# [!UICONTROL Zeitrahmen] {#time-frame}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Besucherinnen und Besucher ansprechen können, die in einem bestimmten Zeitraum auf eine Website zugreifen, und wie Sie wiederkehrende Muster mit der Wochen- und Tagesaufteilung festlegen.

>[!ENDSHADEBOX]

Die Kategorie [!UICONTROL Zeitrahmen] des Audience Builders fügt Start- und Enddaten und -zeiten in [!DNL Adobe Target] hinzu, um Benutzende anzusprechen, die eine Site während eines bestimmten Zeitrahmens besuchen. Die Optionen für die Wochen- und Tagesaufteilung erstellen wiederkehrende Muster für die Zielgruppenbestimmung.

## Erstellen einer Zielgruppe für einen Zeitrahmen {#create}

Erstellen Sie die Zielgruppe, um Inhalte nur während eines bestimmten Zeitraums oder an bestimmten Wochentagen und Tageszeiten anzuzeigen.

1. Klicken Sie in der [!DNL Target]-Benutzeroberfläche auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Zielgruppe erstellen]**.

1. Benennen Sie die Zielgruppe und fügen Sie eine optionale Beschreibung hinzu.

1. Ziehen Sie **[!UICONTROL Zeitrahmen]** per Drag-and-Drop in den Fensterbereich des Audience Builders.

   ![target_timeframe_dialog-Bild](assets/target_timeframe_dialog.png)

1. Geben Sie die Datums- und Uhrzeitangaben für **[!UICONTROL Start]** und **[!UICONTROL Ende]** für die Zielgruppe an.

   Lassen Sie das Startdatum leer, um die Zielgruppenbestimmung gemäß dem Zeitplan der Aktivität zu starten. Lassen Sie das Enddatum leer, um die Zielgruppenbestimmung bis zum Enddatum und zur Endzeit der Aktivität fortzusetzen.

   Anfangs- und Enddatum können auch leer gelassen werden. Diese Funktion ermöglicht es, dieselbe Zielgruppe in mehreren Aktivitäten zu verwenden (ohne eine Kopie der Zielgruppe zu erstellen), während das Start- und Enddatum auf der Aktivitätsebene gesteuert werden.

   >[!NOTE]
   >
   >Beachten Sie Folgendes:
   >
   >* Die Zeitzone für das Start- und Enddatum wird als GMT +/- NN:NN angezeigt, wobei NN:NN der Offset vom GMT ist und die Zeitzone auf Kontoebene anstelle der Zeitzone des Besuchers widerspiegelt. Beispielsweise wird die Zeitzone Kaliforniens als GMT -08:00 angezeigt.
   >
   >* [!DNL Target] Zeitzielgruppen berücksichtigen keine Änderungen der Sommerzeit. Zielgruppen müssen manuell neu gespeichert werden, um DST-Änderungen zu berücksichtigen.

1. (Bedingt) Klicken Sie auf **[!UICONTROL Häufigkeit festlegen]**, um wiederkehrende Muster festzulegen, einschließlich Wochentagen und Zeiten.

   ![Wochen- und Tagesaufteilung](assets/week_and_day_parting.png)

   Die **[!UICONTROL Häufigkeit]**-Optionen können beispielsweise verwendet werden, um Besuchern eine Option „Jetzt chatten“ nur während der Tage und Stunden anzuzeigen, an denen ein Callcenter besetzt ist.

   Wählen Sie einen oder mehrere Wochentage aus und legen Sie dann die Start- und Endzeiten fest. Klicken Sie auf **[!UICONTROL Häufigkeit hinzufügen]**, um zusätzliche Muster anzugeben.

   >[!NOTE]
   >
   >Die Zeitzone für den **[!UICONTROL Wochentag- und -unterschied]** wird als GMT +/- NN:NN angezeigt, wobei NN:NN der Versatz zum GMT ist und die Zeitzone auf Kontoebene und nicht die Zeitzone des Besuchers widerspiegelt. Beispielsweise wird die Zeitzone Kaliforniens für Pacific Daylight Time als GMT -07:00 angezeigt.

1. (Optional) Richten Sie zusätzliche Regeln für die Zielgruppe ein.

   Schritt 5 kann für jede Regel wiederholt werden.

1. Klicken Sie auf **[!UICONTROL Fertig]**.

## Beispiel {#example}

Mithilfe der [kombinierten Ad-hoc-Zielgruppen-Funktion](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) können Personen mit geringen Ausgaben in den drei Tagen bis zum Black Friday mit bestimmten Inhalten und nach dem Black Friday mit anderen Inhalten angesprochen werden.

## Schulungsvideo {#training-video}

+++ Erstellen von Zielgruppen

Dieses Video enthält Informationen zur Verwendung von Zielgruppenkategorien:

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}
