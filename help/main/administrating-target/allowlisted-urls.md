---
keywords: Zulassungsliste;Remote-Angebot;Administration;URL-Muster;Validierung;Aktivitäten;Angebote;Platzhalter;Regex
description: Erfahren Sie im Abschnitt Adobe Target-Administration , wie Sie auf die Zulassungsliste gesetzt URLs für Remote-Angebote anzeigen, suchen, hinzufügen und löschen können, einschließlich des Validierungsverhaltens und des Kontobereichs.
title: Geteilte URLs
feature: Administration & Configuration
topic: Implementation
role: Admin
level: Intermediate
solution: Target
product: Target
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
# Geteilte URLs {#allowlisted-urls}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die URL-Muster für Remote-Angebote anzeigen, suchen, hinzufügen und löschen können.

>[!ENDSHADEBOX]

Auf die Zulassungsliste gesetzt URLs definieren die vertrauenswürdigen URL-Muster, in denen ein Unternehmen [!DNL Adobe Target] Erlebnisse erstellen und ausführen kann, einschließlich der Verwendung von Remote- oder Umleitungsangeboten. Die Liste funktioniert parallel zur [Host-Verwaltung](/help/main/administrating-target/hosts.md) und zu [Umgebungen](/help/main/administrating-target/environments.md), gilt aber speziell für die zulässigen Muster für Remote-Angebots-URLs und zugehörige Validierungen.

Um die URLs zu verwalten, klicken Sie auf **[!UICONTROL Administration]** > **[!UICONTROL auf die Zulassungsliste gesetzt URLs]**.

![Seite mit URL-Liste, Suchfeld und URL-Steuerelement hinzufügen](../administrating-target/assets/allowlist-1.png)

## Verwalten von URLs {#add-url}

In der Haupttabelle werden die einzelnen Muster in einer Spalte aufgelistet. Unterstützte Einträge können exakte URLs, Platzhalterpfade oder andere Musterformate enthalten, die das Unternehmen für Remote-Erlebnisse akzeptiert.

Hinzufügen einer URL:

1. Klicken Sie auf **[!UICONTROL URL hinzufügen]**.

   ![](../administrating-target/assets/allowlist-2.png)

1. Geben Sie im Dialogfeld die URL oder das Muster ein, die bzw. das die Organisation zulassen muss.

   ![](../administrating-target/assets/allowlist-3.png)

1. Speichern Sie die Änderungen.

   Nachdem das Muster auf die Zulassungsliste gesetzt wurde, können Benutzende vorbehaltlich der anderen [!DNL Target]-Regeln Aktivitäten und Angebote erstellen oder ausführen, die auf dieser URL basieren.

Um die Liste zu durchsuchen, verwenden Sie das Feld **[!UICONTROL Such-URLs]**, um die Tabelle zu filtern.

Um eine URL zu löschen, suchen Sie die Zeile für das nicht mehr benötigte Muster und klicken Sie auf das Symbol ![Löschen](../administrating-target/assets/do-not-localize/Smock_Delete_18_N.svg).

![](../administrating-target/assets/allowlist-4.png)
