---
keywords: Umgebung;Fehlerbehebung;Best Practices;ubox;umleitungen;umleiten;Whitelist;Blacklist;Blockierungsliste
description: Erfahren Sie, wie Sie Umgebungen in Adobe [!DNL Target] verwenden, um die Sites und Vorproduktionsumgebungen zu organisieren und so die Verwaltung und das getrennte Reporting zu erleichtern.
title: Umgebungen
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 820a116a-15f9-4ba0-94f3-8e35aa0f90da
TQID: 'https://experienceleague.adobe.com/ve3zhtylLWwRv890FaptsA9shmINkioM6-Yrq-nmmm0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '712'
ht-degree: 9%
---
# Umgebungen {#environments}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Umgebungen hinzufügen, umbenennen und löschen, die Standardumgebung für das Reporting festlegen und Recommendations-Sammlungen und -Ausschlüsse nach Umgebung filtern.

>[!ENDSHADEBOX]

Organisieren Sie die Sites und die Vorproduktionsumgebungen für einfaches Management und separates Reporting.

Zwecks einfacher Verwaltung werden Hosts in Umgebungen zusammengefasst. Beispielsweise können Dutzende von Hosts in zwei oder drei Umgebungen gruppiert werden. Voreingestellte Umgebungen sind **[!UICONTROL Produktion]**, **[!UICONTROL Staging]** und **[!UICONTROL Entwicklung]**. Neue Umgebungen können hinzugefügt und die vorhandenen Umgebungen können umbenannt werden.

Eine Umgebung, die Standardumgebung, hat den Vornamen **[!UICONTROL Produktion]**. Diese Standardumgebung kann auch dann nicht gelöscht werden, wenn sie umbenannt wurde. [!DNL Target] geht davon aus, dass hier die endgültigen, genehmigten Aktivitäten und Tests bereitgestellt werden.

Wenn eine [!DNL Target]-Anfrage von einer neuen Website oder Domain empfangen wird, wird die Domain immer in der **[!UICONTROL Produktionsumgebung]** angezeigt. Die Einstellungen der **[!UICONTROL Produktionsumgebung]** können nicht geändert werden, sodass unbekannte oder neue Websites garantiert nur aktive und fertige Inhalte sehen. Das Host-Management stellt außerdem die Qualität neuer Aktivitäten und Inhalte in der Test-, Staging- und Entwicklungsumgebung sicher, bevor die Aktivitäten aktiviert werden.

{{permissions-update}}

Um Umgebungen zu verwalten, klicken Sie auf **[!UICONTROL Administration]** > **[!UICONTROL Umgebungen]**.

## Umgebungen verwalten {#manage-environments}

>[!NOTE]
>
>Die **[!UICONTROL Produktionsumgebung]** kann nicht gelöscht, aber umbenannt werden.

Die Gruppe der neuen Umgebungen hostet über die voreingestellten **[!UICONTROL Produktions-]**, **[!UICONTROL Staging-]** und **[!UICONTROL Entwicklungs-]**-Umgebungen hinaus, um die Verwaltung und das Reporting zu vereinfachen. Umgebungen können auch umbenannt oder gelöscht werden, wenn sie nicht mehr benötigt werden.

Hinzufügen einer Umgebung:

1. Klicken Sie in der Liste **[!UICONTROL Umgebungen]** auf **[!UICONTROL Umgebung hinzufügen]**.

   ![](assets/env_create_1.png)

1. Geben Sie einen beschreibenden Namen für die Umgebung an.

1. Legen Sie den aktiven Modus für die Umgebung fest: **[!UICONTROL Aktive Aktivitäten]** oder **[!UICONTROL aktive und inaktive Aktivitäten]**.

   Wenn **[!UICONTROL Aktive und inaktive Aktivitäten]** angegeben sind, zeigen die Hosts aus dieser Umgebung auch inaktive Aktivitäten an.

   ![](assets/env_create_2.png)

1. Klicken Sie auf **[!UICONTROL Speichern]**.

1. Um Ihre erstellte **[!UICONTROL Umgebung]** zu verwalten, klicken Sie auf das Symbol **[!UICONTROL Bearbeiten]**.

   ![](assets/env_create_3.png)

1. Um eine Umgebung zu löschen, wenn sie nicht mehr benötigt wird, klicken Sie auf das Symbol **[!UICONTROL Löschen]**.

1. Klicken Sie auf **[!UICONTROL Löschen]**, um den Löschvorgang zu bestätigen.

## Festlegen der Standardumgebung für das Reporting {#default-environment}

Es kann eine Umgebung als Standard für alle Aktivitätsberichte ausgewählt werden. Wenn **[!UICONTROL Produktion]** der Standard ist, werden dort automatisch alle unbekannten Hosts hinzugefügt und die Berichtsdaten von diesen Hosts werden in die standardmäßige Berichtsansicht aufgenommen. Durch die Erstellung einer „sauberen“ Umgebung wird stattdessen sichergestellt, dass nur die wichtigsten Sites und Domains enthalten sind.

Um die Standardumgebung für das Reporting festzulegen, klicken Sie in der Liste **[!UICONTROL Umgebungen]** auf das Sternsymbol.

![](assets/env_create_4.png)

>[!NOTE]
>
>[!DNL Recommendations]-Benutzer müssen ihre Verhaltens- und Produktdatenbank neu erstellen, wenn Hosts die Hostgruppen wechseln.
>
>Wenn in einem  [!DNL Adobe Experience Platform] Datenstrom[&#128279;](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=en#target){target=_blank} eine Standardumgebung angegeben wird, überschreibt diese Einstellung die Einstellung in [!DNL Target].

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."} Recommendations: Filtern von Sammlungen und Ausschlüssen nach Umgebung (Hostgruppe) {#recs-environment}

{{premium-note}}

Der Inhalt von Recommendations-Sammlungen und -Ausschlüssen kann für eine ausgewählte Umgebung (Hostgruppe) in der Vorschau angezeigt werden. Eine Umgebung kann verwendet werden, um die verfügbaren Elemente im Katalog für verschiedene Verwendungszwecke zu trennen, z. B. für die **[!UICONTROL Entwicklungs-]** und **[!UICONTROL Produktions-]**-Umgebungen, verschiedene Marken oder verschiedene Regionen.

Standardmäßig basieren die Vorschauergebnisse in Katalogsuche, Sammlungen und Ausschlüssen auf der Standard-Hostgruppe. Mithilfe des Filters **[!UICONTROL Umgebung]** kann eine andere Hostgruppe ausgewählt werden, um eine Vorschau der Ergebnisse anzuzeigen. Nachdem Sie die ausgewählte Umgebung geändert haben, klicken Sie auf **[!UICONTROL Suchen]**, um die zurückgegebenen Ergebnisse zu aktualisieren.

Standardmäßig sind neu hinzugefügte Elemente in allen Hostgruppen verfügbar, es sei denn, beim Erstellen oder Aktualisieren des Elements wird eine Umgebungs-ID angegeben.

>[!NOTE]
>
>Die gesendeten Empfehlungen hängen von der in der Anfrage angegebenen Hostgruppen- oder Umgebungs-ID ab.

Wenn Produkte nicht sichtbar sind, stellen Sie sicher, dass die richtige Hostgruppe verwendet wird. Wenn beispielsweise eine Empfehlung für die Verwendung einer Staging-Umgebung eingerichtet und die Hostgruppe auf Staging eingestellt ist, müssen die Sammlungen möglicherweise in der Staging-Umgebung neu erstellt werden, damit die Produkte angezeigt werden. Um zu sehen, welche Produkte in jeder Umgebung verfügbar sind, verwenden Sie für jede Umgebung die Katalogsuche.

Der Filter **[!UICONTROL Umgebung]** ist an den folgenden Stellen in der Benutzeroberfläche von [!DNL Target] verfügbar:

* Katalogsuche (**[!UICONTROL Recommendations]** > **[!UICONTROL Katalogsuche]**)
* Dialogfeld „Sammlung erstellen“ (**[!UICONTROL Recommendations]** > **[!UICONTROL Sammlungen]** > **[!UICONTROL Neu erstellen]**)
* Dialogfeld „Sammlung aktualisieren“ (**[!UICONTROL Recommendations]** > **[!UICONTROL Sammlungen]** > **[!UICONTROL Bearbeiten]**)
* Dialogfeld „Ausschluss erstellen“ (**[!UICONTROL Recommendations]** > **[!UICONTROL Ausschlüsse]** > **[!UICONTROL Neu erstellen]**)
* Dialogfeld „Ausschluss aktualisieren“ (**[!UICONTROL Recommendations]** > **[!UICONTROL Ausschlüsse]** > **[!UICONTROL Bearbeiten]**)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
