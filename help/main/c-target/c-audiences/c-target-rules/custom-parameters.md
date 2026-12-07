---
keywords: benutzerdefinierte Parameter; Targeting von benutzerdefinierten Parametern; Targeting von Seitenparametern; Targeting von Mbox-Parametern
description: Erfahren Sie, wie Sie benutzerdefinierte Parameter zur Verwendung in Zielgruppen an [!DNL Adobe Target] übergeben.
title: Kann ich Besuchende auf der Grundlage benutzerdefinierter Parameter ansprechen?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f0669888-6b9e-4738-9ed4-0418ea56fffa
TQID: https://experienceleague.adobe.com/IiMsTLXIYWfd8vXInIfyQtFZ4RDNTe28bPfvqFgi77U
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
source-wordcount: '572'
ht-degree: 11%
---
# Benutzerdefinierte Parameter {#custom-parameters}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Zielgruppe erstellen, die auf an [!DNL Adobe Target] übergebenen benutzerdefinierten Parametern basiert, und was bei der Zielgruppenbestimmung zu beachten ist.

>[!ENDSHADEBOX]

Benutzerdefinierte Parameter sind Mbox-Parameter in [!DNL Adobe Target]. Alle Mbox-Parameter, die an Mboxes übergeben oder mit der Funktion `targetPageParams` übergeben werden, werden in der Kategorie **[!UICONTROL Benutzerdefiniert]** angezeigt, um sie in Zielgruppen zu verwenden. Weitere Informationen finden Sie unter [Parameter an eine globale Mbox übergeben](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=de){target=_blank}.

Beim Erstellen einer benutzerdefinierten Zielgruppe auf der Grundlage eines Mbox-Parameters fordert `mboxParameter` nicht mehr zu `mboxName` auf. Der Mbox-Name ist jetzt optional. Diese Änderung ermöglicht die Verwendung von Parametern aus mehreren Mboxes oder die Referenzierung eines Parameters, der noch nicht am Edge aufgezeichnet wurde.

## Erstellen einer Zielgruppe basierend auf einem benutzerdefinierten Parameter {#create}

Erstellen Sie die Zielgruppe, um Besuchende auf der Grundlage des Werts eines mbox-Parameters anzusprechen, unabhängig davon, welche mbox ihn weitergibt.

1. Klicken Sie in der [!DNL Target]-Benutzeroberfläche auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Zielgruppe erstellen]**.

1. Benennen Sie die Zielgruppe und fügen Sie eine optionale Beschreibung hinzu.

1. Ziehen Sie **[!UICONTROL Custom]** per Drag-and-Drop in den Fensterbereich Audience Builder und wählen Sie dann den gewünschten Parameter auf eine der folgenden Arten aus:

   * Geben Sie in Select einen Parameternamen aus der Liste ein, beginnen Sie mit der Eingabe der ersten Zeichen des Parameternamen oder geben Sie den vollständigen Parameternamen ein.
   * Wenn der Mbox-Name bekannt ist, aber nicht der Parametername, verwenden Sie die Dropdown-Liste **[!UICONTROL Filtern nach]**, um nach einer bekannten Mbox zu filtern, die den gewünschten Parameter übergibt.

   Bei beiden Auswahlmethoden gibt es keine Verknüpfung zwischen der Mbox und dem Parameter . Die Zielgruppe funktioniert basierend auf dem Parameter in allen Mboxes, die diesen Parameter übergeben. Wenn eine vorhandene Zielgruppe bearbeitet wird, werden die Filterkriterien mit dem Mbox-Namen angezeigt, der bei der Erstellung angegeben wurde.

   >[!NOTE]
   >
   >Die aus der Dropdownliste **[!UICONTROL Filtern nach]** ausgewählte Mbox wird bei der Erstellung einer Aktivität nicht gespeichert. Diese Option filtert nur die Parameter basierend auf der ausgewählten mBox.

1. Wählen Sie einen Auswerter:

   * Zum Vergleichen von Werten: Enthält (Groß-/Kleinschreibung nicht beachten), Enthält nicht (Groß-/Kleinschreibung nicht beachten), Gleich, Ist nicht gleich, Ist größer als, Ist größer oder gleich, Ist kleiner als, Ist kleiner oder gleich, Beginnen mit, Endet mit.
   * Um zu überprüfen, ob ein Parameter oder sein Wert vorhanden ist: Parameter ist vorhanden, Parameter ist nicht vorhanden, Parameterwert ist vorhanden, Parameterwert ist nicht vorhanden, Parameter oder Wert ist nicht vorhanden.

   ![Benutzerdefinierte Parameter-Zielgruppe](assets/custom.png)

1. Geben Sie jeden Wert in einer neuen Zeile ein.

1. (Optional) Richten Sie zusätzliche Regeln für die Zielgruppe ein.

1. Klicken Sie auf **[!UICONTROL Fertig]**.

## Karte zur Zielgruppendefinition {#definition-card}

Auf der Popup-Karte [&#128279;](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780) mit Details zur Definition der Zielgruppe wird der Parametername im Abschnitt **[!UICONTROL Regeln]** angezeigt. Auf die Mbox, die zum Filtern verwendet wird, wird nicht verwiesen.

>[!NOTE]
>
>Bei benutzerdefinierten Zielgruppen, die vor der Version [!DNL Target] 18.5.1 (22. Mai 2018) erstellt wurden, werden Mbox-Namen nicht in der Definitions-Popup-Karte der Zielgruppe angezeigt. Speichern Sie die benutzerdefinierte Zielgruppe erneut, um den Mbox-Namen auf der Karte anzuzeigen.

## Zu beachten {#considerations}

* Zielgruppen und Aktivitäten werden für eine spezifische Mbox ausgewertet. Wenn beispielsweise die globale Mbox einen bestimmten Parameter übergibt, die regionale Mbox jedoch nicht, ist die Aktivität oder Zielgruppe, die auf diesen Parameter abzielt, für die regionale Mbox nicht qualifiziert.
* Das Targeting wird nicht für interne Mbox-Parameter wie mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId und mboxVersion ausgewertet.

## Schulungsvideo {#training-video}

+++ Erstellen von Zielgruppen

Dieses Video enthält Informationen zur Verwendung von Zielgruppenkategorien:

* Erstellen von Zielgruppen
* Festlegen von Zielgruppenkategorien

>[!VIDEO](https://video.tv.adobe.com/v/3507777?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}
