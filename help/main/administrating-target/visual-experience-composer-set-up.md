---
keywords: Visual Experience Composer;VEC;Standard-URL;Enhanced Experience Composer;EEC;gemischte Inhalte;Erlebnis-Snapshots;mobiler Viewport;CSS;CSS-Selektoren
description: Erfahren Sie, wie Sie den Adobe [!DNL Target] Visual Experience Composer (VEC) konfigurieren, indem Sie seine allgemeinen Einstellungen, die Konfiguration mobiler Viewports und CSS-Selektoren angeben.
title: Konfigurieren von Visual Experience Composer (VEC)
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: cf6c9ece-6745-477e-81ac-a3e9a9fddb09
TQID: https://experienceleague.adobe.com/E1ck4-aG4txqaFLs3t3-8bN-BQIoY8stRASTRJfhZMY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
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
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '751'
ht-degree: 9%
---
# Konfigurieren von Visual Experience Composer (VEC) {#vec-set-up}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die kontoweiten Standardeinstellungen von **[!UICONTROL Visual Experience Composer]** festlegen: die allgemeinen Einstellungen, die mobilen Viewports und die CSS-Selektoren.

>[!ENDSHADEBOX]

Verwenden Sie die Registerkarte **[!UICONTROL Visual Experience Composer]** unter **[!UICONTROL Administration]**, um kontenweite Standardeinstellungen für den [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC) festzulegen. Diese Einstellungen gelten immer dann, wenn Autoren Erlebnisse in Visual Experience Composer erstellen oder in der Vorschau anzeigen.

Um die Konfigurationsseite zu öffnen, klicken Sie auf **[!UICONTROL Administration]** > **[!UICONTROL Visual Experience Composer]**.

>[!NOTE]
>
>Die Einstellungen auf dieser Seite gelten für das gesamte Konto [!DNL Target].

## Allgemeine Parameter {#general-settings}

Konfigurieren Sie im Abschnitt **[!UICONTROL Allgemeine Einstellungen]** die beim Öffnen des VEC verwendeten Standardeinstellungen.

![Abschnitt „Allgemeine Einstellungen“](/help/main/administrating-target/assets/general-settings.png)

Die folgenden Einstellungen sind verfügbar:

* **Standard-URL:** Die Standardseite, z. B. die Startseite, auf der der **[!UICONTROL Visual Experience Composer]** geöffnet wird, wenn ein Erlebnis für eine neue Aktivität eingerichtet wird. Wenn keine Standard-URL festgelegt ist, muss bei der Erstellung für jede Aktivität eine URL eingegeben werden.
* **Enhanced Experience Composer aktivieren:** Ermöglicht die Bearbeitung auf iFrame-Busting-Sites und Sites mit gemischtem Inhalt. Einige Sites sind möglicherweise nicht mit der erweiterten Version kompatibel. Deaktivieren Sie diese Option, um zum ursprünglichen **[!UICONTROL Visual Experience Composer]** zurückzukehren. Die Aktivitätenbereitstellung auf Sites wird durch diese Auswahl nicht beeinträchtigt. **[!UICONTROL Enhanced Experience Composer]** wird in [!DNL Safari] nicht unterstützt. Weitere Informationen finden Sie unter [Fehlerbehebung beim Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md). Der **[!UICONTROL Enhanced Experience Composer]** kann auch auf Aktivitätsebene aktiviert werden. Siehe [Erfahren Sie, wie Sie Enhanced Experience Composer auf Aktivitätsebene aktivieren](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md).
* **Gemischten Inhalt laden:** Aktiviert gemischte Inhalte beim Öffnen einer Website mit dem **[!UICONTROL Enhanced Experience Composer]** (EEC). Durch Aktivierung dieser Option wird der zusätzliche Mehraufwand beim Laden statischer Ressourcen über [!DNL Target] Proxy-Server vermieden. Diese Option ist beispielsweise in folgenden Fällen hilfreich:
  * Die CSP-Kopfzeilen (Content Security Policy) der Site ermöglichen das Laden von gemischtem Inhalt ohne Proxy-Server, wenn der EEC aktiviert ist.
  * Die Ladezeit einer HTTP-Website in AEM wurde verlängert, da das Laden von JavaScript, Bildern usw. über den Proxy länger dauert.
* **Erlebnis-Momentaufnahmen im Aktivitätsflussdiagramm generieren:** Generiert Miniaturansichten der Erlebnisse im Aktivitäts-Workflow-Diagramm. Die Deaktivierung von Momentaufnahmen kann bei einigen Benutzern zu einer Beschleunigung der Performance führen.

## Konfigurieren von mobilen Viewports {#mobile-viewport-configuration}

>[!NOTE]
>
>Die Einstellungen für die Konfiguration von **[!UICONTROL mobilen Viewports]** sind eine [Target Premium](/help/main/c-intro/intro.md#premium)-Funktion.

Fügen Sie Geräte hinzu, die bei der Vorschau von Erlebnissen verwendet werden sollen. Jedem Gerät ist dabei eine Zielgruppe zugeordnet.

Abschnitt zur Konfiguration von ![mobilen Viewports](/help/main/administrating-target/assets/mobile-viewport-configuration.png)

Gehen Sie wie folgt vor, um einen mobilen Viewport hinzuzufügen:

1. Klicken Sie auf **[!UICONTROL Hinzufügen]**.
1. Geben Sie einen beschreibenden Namen für den mobilen Viewport an, geben Sie die Breite und Höhe an und wählen Sie das gewünschte Betriebssystem aus.
1. Klicken Sie auf **[!UICONTROL Speichern]**.

Vorschau- und Zielgruppendetails finden Sie unter [Erfahren Sie, wie Sie mobile Viewports für responsive Erlebnisse verwenden](/help/main/c-experiences/c-visual-experience-composer/mobile-viewports.md).

## CSS-Selektoren {#css}

Geben Sie an, wie [!DNL Target] CSS-Selektoren generiert.

![Abschnitt zu CSS-Selektoren](/help/main/administrating-target/assets/css-selectors.png)

Diese Optionen helfen [!DNL Target], die Struktur der Site zu verstehen, um bessere CSS-Selektoren für die Inhaltsbereitstellung zu generieren. Standardmäßig erstellt [!DNL Target] die Selektoren auf Basis der Element-IDs auf der Seite. Wenn die Site nur wenige IDs verwendet oder IDs auf derselben Seite dupliziert, ist die Verwendung von -Klassen möglicherweise eine bessere Option.

Es können eine oder beide der folgenden Optionen ausgewählt werden:

* **Element-IDs verwenden:** Deaktivieren Sie diese Option, wenn dieselbe ID für mehrere Elemente verwendet wird oder wenn sich die Element-ID beim Laden der Seite ändern könnte.
* **Elementklassen verwenden:** Standardmäßig verwendet [!DNL Target] nur Elementkennungen. Wenn die Seite jedoch so konzipiert ist, dass sie Klassen zur Identifizierung von Elementen verwendet, z. B. eine mit [!DNL Adobe Experience Manager] erstellte Seite, wählen Sie auch **[!UICONTROL Elementklassen verwenden]** aus. Die Selektorgenauigkeit ist im Allgemeinen am höchsten bei der Verwendung von IDs, niedriger bei der Verwendung von Klassen und am niedrigsten, wenn keine der Optionen ausgewählt ist. Testen Sie die Seite in VEC, um sicherzustellen, dass die Selektoren korrekt sind.

  Die Einstellung kann pro Aktivität überschrieben werden, indem Sie auf das Zahnradsymbol **[!UICONTROL Einstellungen]** klicken und **[!UICONTROL CSS-Selektoren]** auswählen. Dies ist nützlich, wenn Sites im selben Konto anders konfiguriert sind. Überschreibungen pro Aktivität sind in **[!UICONTROL Automated Personalization]**- oder **[!UICONTROL Multivariate Testing]**-Aktivitäten nicht verfügbar. Informationen zum Selektorverhalten und zur Fehlerbehebung finden Sie unter [Element-Selektoren, die im Visual Experience Composer verwendet werden](/help/main/c-experiences/c-visual-experience-composer/vec-selectors.md).

## Schulungsvideo {#training-video}

+++ Kontovoreinstellungen (7:33)

Die Menüoberfläche [!DNL Target] **[!UICONTROL Administration]** (früher **[!UICONTROL Setup]**) wurde neu gestaltet, um eine verbesserte Leistung zu erzielen, die Wartungszeit bei der Veröffentlichung neuer Funktionen zu reduzieren und das Benutzererlebnis im gesamten Produkt zu verbessern. Die Informationen im folgenden Video sind im Allgemeinen korrekt, aber die Optionen können sich an etwas anderen Stellen befinden. Aktualisierte Videos werden bald veröffentlicht.

In diesem Video werden die in [!DNL Target Standard] verfügbaren Kontoeinstellungen beschrieben.

>[!VIDEO](https://video.tv.adobe.com/v/3507632?captions=ger)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-visual-experience-composer-set-up.md}}
