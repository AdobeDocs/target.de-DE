---
keywords: Besucherprofil; Target-Besucherprofil
description: Erfahren Sie, wie Sie in [!DNL Adobe Target] Zielgruppen erstellen, um Besuchende anzusprechen, die bestimmte Profilparameter erfüllen, z. B. neue oder wiederkehrende Besuchende, Kategorieaffinität und mehr.
title: Besucherprofil
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: aca45b80-660d-4b8e-a0d7-84627b8fd77b
TQID: https://experienceleague.adobe.com/lGNJLzHHa7aBUY3ZzJUU-9I8aPNsZgye1zmnN2mGHc4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '285'
ht-degree: 16%
---
# Besucherprofil {#visitor-profile}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Zielgruppen erstellen, die Besuchende ansprechen, die bestimmte Profilparameter erfüllen.

>[!ENDSHADEBOX]

Die Kategorie [!UICONTROL Besucherprofil] des Audience Builders in [!DNL Adobe Target] richtet sich an Besucher, die bestimmte Profilparameter erfüllen, z. B. neue oder wiederkehrende Besucher, Kategorieaffinität und mehr. Die Parameter des Besucherprofils werden über die Mbox (Profil) übergeben.

1. Klicken Sie in der [!DNL Target]-Benutzeroberfläche auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Zielgruppe erstellen]**.

1. Benennen Sie die Zielgruppe und fügen Sie eine optionale Beschreibung hinzu.

1. Ziehen Sie **[!UICONTROL Besucherprofil]** per Drag-and-Drop in den Audience Builder-Bereich.

   ![Besucherprofilkategorie in Audience Builder](assets/target_visitor_profile.png)

1. Klicken Sie auf **[!UICONTROL Select]** und wählen Sie dann eine der folgenden Optionen aus. Neue oder wiederkehrende Besucher können als Zielgruppe ausgewählt werden oder alle Benutzenden können einbezogen werden.

   * **[!UICONTROL Neuer Besucher]**
   * **[!UICONTROL Wiederkehrender Besucher]**
   * **[!UICONTROL In anderen Tests]**
   * **[!UICONTROL Nicht in anderen Tests]**
   * **[!UICONTROL Erste Seite der Sitzung]**
   * **[!UICONTROL Nicht die erste Seite der Sitzung]**
   * **[!UICONTROL Kategorieaffinität]**

   Für jeden Mbox-Aufruf mit neuem `mboxPC`-Wert wird ein Besucherprofil im lokalen Edge-Speicher erstellt. Nach 30 Minuten Inaktivität wird das Profil in der Datenbank [!DNL Target] gespeichert und kann von anderen Edges aus aufgerufen werden.

   Wenn sich ein Site-Besucher während der Sitzung anmeldet und eine `3rdpartyId` erhält, sind alle zuvor geladenen Profilattribute, die mit der `3rdPartyId` verknüpft sind, sofort verfügbar.

   Benutzerdefinierte Profilparameter und `user.` Parameter können ebenfalls als Ziel ausgewählt werden. Wählen Sie den Parameter für die Zielgruppenbestimmung der Aktivität aus. Wenn der gewünschte Parameter nicht angezeigt wird, wurde der Parameter nicht von einer Mbox ausgelöst.

   ![Besucherprofilkategorie in Audience Builder](assets/target_visitor_profile_2.png)

1. (Optional) Richten Sie zusätzliche Regeln für die Zielgruppe ein.
1. Klicken Sie auf **[!UICONTROL Fertig]**.

## Schulungsvideo {#training-video}

+++ Erstellen von Zielgruppen

Dieses Video enthält Informationen zur Verwendung von Zielgruppenkategorien:

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-visitor-profile.md}}
