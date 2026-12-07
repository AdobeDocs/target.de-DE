---
keywords: Zielgruppe; Tendenz; Profilattribut; Vergleichen; Vergleich; Zielgruppe erstellen; Erstellen einer Zielgruppe
description: Erfahren Sie, wie Sie eine Zielgruppe definieren, um zwei Profilattribute zu vergleichen.
title: Kann ich zwei Profilattribute zur Verwendung in Zielgruppen vergleichen?
feature: Audiences
role: User
level: Intermediate
exl-id: 033e90f1-5a05-4fce-a520-68826860a908
TQID: https://experienceleague.adobe.com/ri17ME4xHa-HoBjcwOg4fnG7QwIoy2r9Pa3-tB-ECJ8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 25%
---
# Erstellen einer Zielgruppe zum Profilattributvergleich {#profile-attribute-comparison-audience}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Zielgruppe definieren, die die Werte zweier Profilattribute dynamisch vergleicht.

>[!ENDSHADEBOX]

Definieren Sie eine Zielgruppe in [!DNL Adobe Target], um zwei Profilattribute zu vergleichen, entweder für die [Zielgruppenbibliothek](/help/main/c-target/c-audiences/audiences.md) oder als [Zielgruppe, die nur für Aktivitäten verwendet wird](/help/main/c-target/creating-activity-only-audience.md). Operatoren wie „größer als“, „kleiner als“ oder „gleich“ zum dynamischen Vergleichen der Werte zweier verschiedener Profilattribute.

>[!NOTE]
>
>Diese Funktion ist nur für die Kategorie [**[!UICONTROL Besucherprofil]**](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md#visitor-profile) verfügbar.

## Verwendung eines Profilattributvergleichs {#when-to-use}

Wenn eine der Regeln einer Zielgruppe die Kategorie **[!UICONTROL Besucherprofil]** verwendet, kann die Regel auf einem bestimmten Wert eines Besucherprofilattributs basieren oder den Wert dieses Attributs mit einem anderen Besucherprofilattribut vergleichen.

Ein Möbelunternehmen hat beispielsweise zwei Kundentendenzwerte in [!DNL Target] hochgeladen:

* Wahrscheinlichkeit, in den nächsten 90 Tagen Esszimmermöbel zu kaufen
* Wahrscheinlichkeit, in den nächsten 90 Tagen Wohnzimmermöbel zu kaufen

Eine Zielgruppe kann definiert werden als die Neigung, Esszimmermöbel zu kaufen, die größer ist als die Neigung, Wohnzimmermöbel zu kaufen. [!DNL Target] vergleicht dann dynamisch die Tendenz-Scores des Esszimmers und des Wohnzimmers eines bestimmten Besuchers, um festzustellen, ob dieser Besucher für diese Zielgruppe geeignet ist.

Weitere Informationen finden Sie unter [Methoden für die Datenübernahme in Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=de){target=_blank}.

## Erstellen einer Zielgruppe zum Profilattributvergleich {#create}

Erstellen Sie die Zielgruppe, um zwei Attribute des Besucherprofils dynamisch zu vergleichen, damit sich Besucher anhand der Beziehung ihrer eigenen Werte zueinander qualifizieren.

1. Klicken Sie auf **[!UICONTROL Zielgruppen]** > **[!UICONTROL Zielgruppe erstellen]**.
1. Benennen Sie die Zielgruppe und fügen Sie eine optionale Beschreibung hinzu.
1. Ziehen Sie **[!UICONTROL Besucherprofil]** per Drag-and-Drop in den Audience Builder-Bereich.
1. Wählen Sie aus der Dropdown-Liste **[!UICONTROL Besucherprofil]** ein Attribut aus.

   ![Propensity Score 1](assets/propensity_score_1.png)

1. Wählen Sie das Auswerteprogramm.

   ![Propensity Score 2](assets/propensity_score_2.png)

1. Wählen Sie in der Dropdownliste **[!UICONTROL Vergleichstyp auswählen]** die Option **[!UICONTROL Attribut]** aus:

   Beim Vergleichstyp „statischer Wert“ wird das Besucherprofilattribut mit bestimmten Werten verglichen.

   ![Propensity Score 3](assets/propensity_score_3.png)

   >[!NOTE]
   >
   >Die standardmäßigen Besucherprofilkategorien, z. B. „Neuer Besucher“ oder „Wiederkehrender Besucher“, unterstützen nur die Option „Statischer Wert“. Die dynamischen Vergleichsoptionen sind nur für Standardkategorien verfügbar. Andere Beispiele, in denen die dynamischen Vergleichsoptionen nicht verfügbar sind, umfassen „Erste Seite der Sitzung“, „Nicht in anderen Tests“, „Nicht die erste Seite der Sitzung“ und „Kategorieaffinität“.

1. Wählen Sie das zusätzliche Attribut aus, das mit dem ursprünglichen Attribut verglichen werden soll.

   ![propensity_score_4 Bild](assets/propensity_score_4.png)

1. Klicken Sie auf **[!UICONTROL Fertig]**.

## Schulungsvideo {#training-video}

+++ Profilattribute vergleichen

Sehen Sie sich das folgende Video an, um weitere Informationen und ein Szenario zu erhalten, in dem diese Funktion verwendet werden kann:

>[!VIDEO](https://video.tv.adobe.com/v/328066?captions=ger)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-creating-a-profile-attribute-comparison-audience.md}}
