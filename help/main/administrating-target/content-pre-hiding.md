---
keywords: Flimmern,pre-hide,Prehiding,Personalisierung,Implementierung,Anti-Flimmern,VEC,Visual Experience Composer
description: Erfahren Sie, wie durch das Vorab-Ausblenden von Inhalten das Flackern reduziert wird, indem nur die Regionen ausgeblendet werden, die sich durch die aktive Adobe Target-Personalisierung ändern, indem eine Einstellung auf Kontoebene, eine einfache Seitenbibliothek und Steuerelemente für die einzelnen Aktivitäten verwendet werden.
title: Vorab-Ausblenden von Inhalten für personalisierte Erlebnisse
feature: Administration & Configuration
role: Admin
level: Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '640'
ht-degree: 0%
---
# Vorab-Ausblenden von Inhalten für personalisierte Erlebnisse {#content-pre-hiding}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie das Vorab-Ausblenden von Inhalten das Flackern reduziert und wie Sie es für ein Konto und für einzelne Aktivitäten aktivieren.

>[!ENDSHADEBOX]

Wenn ein Besucher eine Seite lädt, kann der Standardinhalt kurz angezeigt und dann durch personalisierte Inhalte aus [!DNL Adobe Target] ersetzt werden. Dieser sichtbare Schalter wird oft als **Flackern** bezeichnet und ist ein häufiges Erlebnisproblem bei Personalisierungsprogrammen.

Beim Vorab-Ausblenden von Inhalten wird das Flackern verwaltet, indem nur die Teile der Seite ausgeblendet werden, die durch die Aktivitäten beim Laden der Seite personalisiert werden, sodass Kunden weniger Flackern und weniger leere Bildschirmzeit sehen.

## Funktionsweise des Vorab-Ausblendens von Inhalten

Das Vorab-Ausblenden von Inhalten funktioniert vom Kontostandard über die Seitenimplementierung und die Optionen für die einzelnen Aktivitäten:

1. Das Vorab-Ausblenden von Inhalten ist für das Konto aktiviert, um den globalen Standard festzulegen. Er ist standardmäßig deaktiviert. Weitere Informationen finden Sie unter [Vorab-Ausblenden von Inhalten für das Konto aktivieren](#content-pre-hiding-enable-account).
1. Die Bibliothek zum Vorab-Ausblenden von Inhalten wird den `<head>` aller Seiten hinzugefügt, auf denen Personalisierungsaktivitäten ausgeführt werden.
1. [!DNL Target] erstellt einen Regelsatz aus Live-**[!UICONTROL Visual Experience Composer]**- und **[!UICONTROL Enhanced Experience Composer]**-Aktivitäten. Der Regelsatz listet die Selektoren und Regionen auf, die sich im Versand ändern können. **[!UICONTROL Formularbasierte Composer]**-Aktivitäten, benutzerdefinierter Code und Umleitungserlebnisse werden nicht unterstützt.
1. Die -Bibliothek ruft diesen Regelsatz aus dem Adobe-CDN ab und blendet die übereinstimmenden Elemente nur dann vorab aus, wenn der personalisierte Inhalt noch geladen wird.
1. In **[!UICONTROL Zielen und Einstellungen]** kann das Vorab-Ausblenden von **[!UICONTROL Inhalten]** für einzelne Aktivitäten deaktiviert werden, jedoch nur, wenn es auf Kontoebene aktiviert ist. Weitere Informationen finden Sie unter [Vorab-Ausblenden von Inhalten für eine Aktivität aktivieren](#content-pre-hiding-activity).

## Aktivieren der Vorab-Ausblendung von Inhalten für das Konto {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>Nur ein **Administrator** kann das Vorab-Ausblenden von Inhalten für die Instanz aktivieren.

Das Vorab-Ausblenden von Inhalten ist für die Instanz deaktiviert, bis sie aktiviert ist. Verwenden Sie **[!UICONTROL Administration]** > **[!UICONTROL Implementierung]**, um die Funktion zu aktivieren, die Standardwerte festzulegen und auf den Download für das Implementierungs-Team zuzugreifen.

1. Klicken Sie in [!DNL Target] auf **[!UICONTROL Administration]** > **[!UICONTROL Implementierung]**.
1. Aktivieren Sie im Menü **[!UICONTROL Vorab-Ausblenden von Inhalten]** die Option zum Vorab-Ausblenden von Inhalten.

   ![](assets/content-pre-hiding-1.png)

1. Aktualisieren Sie bei Bedarf die Zeitüberschreitung **[!UICONTROL vor dem Ausblenden]** in Sekunden.
1. Klicken Sie auf **[!UICONTROL Speichern]**, um die Flimmerverwaltungseinstellungen auf die Instanz anzuwenden.
1. Klicken Sie auf **[!UICONTROL Herunterladen]** und fügen Sie dann die Datei der Seite `<head>` hinzu, sodass sie vor [!DNL at.js] oder [!DNL Web SDK] geladen wird. Vollständige Implementierungsanweisungen finden Sie unter [SDK zum Vorab-Ausblenden von Inhalten](https://experienceleague.adobe.com/de/docs/target-dev/developer/client-side/prehide-sdk).

   ![](assets/content-pre-hiding-2.png)

Die -Instanz verwendet jetzt die Einstellungen für das Vorab-Ausblenden und das Timeout gespeicherter Inhalte als Standard für die Aktivitäten, die sich anmelden.

## Aktivieren der Vorab-Ausblendung von Inhalten für eine Aktivität {#content-pre-hiding-activity}

Wenn das Vorab-Ausblenden für die Instanz aktiviert ist, kann jede Aktivität sich in **[!UICONTROL Zielen und Einstellungen]** an- oder abmelden. Die Aktivitäten, für die das Vorab-Ausblenden aktiviert ist, werden live in das Zielverhalten einbezogen. [!DNL Target] erstellt dann aus den im **[!UICONTROL Visual Experience Composer]** (VEC) erstellten Live-Aktivitäten einen schlanken Regelsatz und beschreibt die Selektoren und Bereiche, in denen sich die Bereitstellung ändern kann.

Beim Erstellen oder Bearbeiten einer Aktivität:

1. Öffnen Sie die Aktivität, um die Option zum Vorab-Ausblenden für zu aktivieren.
1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Aktivität bearbeiten]** und wählen Sie **[!UICONTROL Ziele und Einstellungen bearbeiten]**.

   ![](assets/content-pre-hiding-3.png)

1. Schalten Sie im Menü **[!UICONTROL Vorab-Ausblenden von Inhalten]** die Option **[!UICONTROL Vorab-Ausblenden von Inhalten aktivieren]** ein, um die Aktivität für die Vorab-Ausblendung zu aktivieren oder zu deaktivieren.

   ![](assets/content-pre-hiding-4.png)

1. Klicken Sie auf **[!UICONTROL Speichern &amp; Schließen]**.

Nachdem die Aktivität gespeichert wurde und Aktivitäten live geschaltet oder deaktiviert werden, wird der Regelsatz aktualisiert, sodass das Vorab-Ausblenden mit dem tatsächlichen Versand abgestimmt bleibt, ohne dass der Seiten-Code bei jedem Launch bearbeitet wird. Auf der Besucherseite ruft die Bibliothek bei jedem Laden der Seite den Regelsatz aus dem Adobe-CDN ab und blendet die übereinstimmenden Elemente nur bei Bedarf vorab aus, bis personalisierte Inhalte bereit sind.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
