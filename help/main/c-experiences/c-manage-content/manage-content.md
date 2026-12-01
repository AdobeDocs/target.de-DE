---
keywords: Inhalt;Assets;Inhalt verwalten;Angebote;Assets verwalten;Auswahlmodus aufrufen;Auswahlmodus
description: Erfahren Sie, wie Sie Code- und Bildangebote in der [!UICONTROL Angebote]-Bibliothek von [!DNL Adobe Target] verwalten.
title: Erste Schritte mit Angeboten
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
TQID: 'https://experienceleague.adobe.com/A8ZLHW-FrWHGPJR7P-mhl2pO6SPoDc--LWpFEjtQzBY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 5%
---
# Erste Schritte mit Angeboten {#manage-offers}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Code- und Bildangebote in der [!UICONTROL Angebote]-Bibliothek von [!DNL Adobe Target] verwalten: Angebote durchsuchen, filtern und suchen und Schnellaktionen für sie durchführen.

>[!ENDSHADEBOX]

Um die Bibliothek [!UICONTROL Angebote] anzuzeigen, klicken Sie auf die Registerkarte **[!UICONTROL Angebote]** oben in der [!DNL Target]-Benutzeroberfläche.

![Angebotsseite](assets/offers-page-new.png)

Die [!UICONTROL Angebote]-Bibliothek enthält die Angebote, die über [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) und APIs eingerichtet werden. In [!DNL Target Classic] oder anderen Lösungen erstellte Angebote lassen sich in [!DNL Target Standard/Premium] bearbeiten. Angebote, die über die [!DNL Adobe Target]-API oder den [!DNL Adobe Target] MCP-Server erstellt wurden, können auch in der [!DNL Target]-Benutzeroberfläche bearbeitet werden.

Die Bibliothek bietet einen Überblick über alle Code- und Bildangebote mit den folgenden Elementen, die im Screenshot nummeriert sind:

1. **Linke Navigationsleiste**: Wechselt zwischen der Anzeige von [!UICONTROL Code-Angeboten] und [!UICONTROL Bildangeboten].
1. **[!UICONTROL Symbol &#x200B;]Ordner anzeigen/[!UICONTROL Ordner ausblenden]** ( ![Symbol zum Anzeigen/Ausblenden von Filtern](/help/main/assets/icons/RailLeft.svg) ): Schaltet die Anzeige der Ordnerstruktur der Angebote ein oder aus. Weitere Informationen finden Sie unter [Erstellen von &#x200B;](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. **[!UICONTROL Symbol „Filter anzeigen]** ( ![Symbol „Filter anzeigen](/help/main/assets/icons/Filter.svg) ): Filtert Angebote nach [!UICONTROL Typ], [!UICONTROL Source] und [!UICONTROL AEM-Typ]. Weitere Informationen finden Sie unter [Filtern der Angebotsbibliothek](#filters).
1. **Suchfelder**: Die Felder **[!UICONTROL Suchen in]** finden schnell ein Angebot oder reduzieren die Anzahl der in der Bibliothek angezeigten Angebote. Die Suche deckt [!UICONTROL Angebotsname], [!UICONTROL AEM-Pfade] und [!UICONTROL AEM-Tags] ab. Suchoptionen sind sitzungspersistent.
1. **[!UICONTROL Ordner erstellen]**: Erstellt Ordner zum Speichern von Code-Angeboten, Bildangeboten und anderen Ordnern, wodurch eine Unterordnerstruktur erstellt wird. Weitere Informationen finden Sie unter [Erstellen von &#x200B;](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. **[!UICONTROL Angebot erstellen]**: Erstellt ein Angebot. Weitere Informationen zu den einzelnen Angebotstypen finden Sie unter:

   * HTML-Angebot
   * [JSON-Angebot](/help/main/c-experiences/c-manage-content/create-json-offer.md)
   * [Umleitungsangebot](/help/main/c-experiences/c-manage-content/offer-redirect.md)
   * [Remoteangebot](/help/main/c-experiences/c-manage-content/about-remote-offers.md)

1. **Kontrollkästchen für Massenvorgänge** ( ![Symbol für Massenvorgänge](/help/main/assets/icons/Rectangle.svg) ): Wählen Sie alle Angebote oder bestimmte Angebote aus, um Massenvorgänge für sie durchzuführen. Die verfügbaren Aktionen hängen von den Berechtigungen und vom Angebotsstatus ab. Weitere Informationen finden Sie unter [Ausführen von Schnellaktionen](#quick-actions).
1. **[!UICONTROL Name]**: Der Name jedes Angebots. Klicken Sie auf die Tabellenkopfzeile, um die Liste alphabetisch nach Namen in auf- oder absteigender Reihenfolge zu sortieren. Neben jedem Namen befinden sich zwei Symbole:

   * Das **[!UICONTROL Schnellinfo]**-Symbol ( ![Schnellinfo-Symbol](/help/main/assets/icons/InfoOutline.svg) ) zeigt weitere Informationen zum Angebot in einer Popup-Karte an.
   * Das Symbol **[!UICONTROL Mehr Aktionen]** ( Symbol ![Mehr Aktionen](/help/main/assets/icons/MoreSmallList.svg) ) öffnet ein Menü mit Schnellaktionen: [!UICONTROL Bearbeiten], [!UICONTROL Kopieren], [!UICONTROL Löschen] und [!UICONTROL Verschieben], je nach Berechtigungen und Angebotsstatus.

   Weitere Informationen finden Sie unter [Ausführen von Schnellaktionen](#quick-actions).

1. **[!UICONTROL type]**: Der Angebotstyp: [!UICONTROL HTML-], [[!UICONTROL Umleitungsangebote]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Remote-Angebote]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) und [[!UICONTROL JSON-Angebote]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
1. **[!UICONTROL Source:]** Ort, an dem das Angebot erstellt wurde: [!DNL Adobe Target], [!DNL Adobe Target Classic] oder [!DNL Adobe Experience Manager].
1. **[!UICONTROL Zuletzt aktualisiert]**: Datum und Uhrzeit der letzten Änderung des Angebots sowie die Person, die es erstellt hat. Klicken Sie auf die Tabellenkopfzeile, um die Liste in auf- oder absteigender Reihenfolge nach Datum zu sortieren.

## Filtern der Angebotsbibliothek {#filters}

Das **[!UICONTROL Filter anzeigen]**-Symbol ( ![Filtersymbol auf der Seite Angebote anzeigen](/help/main/assets/icons/Filter.svg) ) filtert Angebote nach den folgenden Kategorien:

* **[!UICONTROL type]**: [!UICONTROL HTML-], [[!UICONTROL Umleitungsangebot]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Remote-Angebot]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) und [[!UICONTROL JSON-Angebot]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
* **[!UICONTROL Source]**: [!DNL Adobe Target], [!DNL Adobe Target Classic] und [!DNL Adobe Experience Manager].
* **AEM-**: [Inhaltsfragmente](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md) und [Experience Fragments](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md). Weitere Informationen zu den Fragmenttypen finden Sie in der Übersicht über [AEM Experience Fragments und Inhaltsfragmente](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).

Filter sind sitzungspersistent.

## Ausführen von Schnellaktionen {#quick-actions}

Schnellaktionen sind über die Symbole neben den einzelnen Angeboten verfügbar.

### Schnellinfo {#section_6B059DD121434E6292CAB393507D010E}

Das **[!UICONTROL Quick Info]**-Symbol ( ![Quick Info-Symbol](/help/main/assets/icons/InfoOutline.svg) ) neben einem Angebotsnamen zeigt die Definition des Angebots in einer Popup-Karte an, ohne das Angebot zu öffnen. Die Karte enthält die folgenden Informationen. Die verfügbaren Optionen hängen vom Angebotstyp ab ([!UICONTROL HTML-Angebot], [[!UICONTROL JSON-]](/help/main/c-experiences/c-manage-content/create-json-offer.md), [[!UICONTROL Umleitungsangebot]](/help/main/c-experiences/c-manage-content/offer-redirect.md) oder [[!UICONTROL Remote-Angebot]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)):

* [!UICONTROL Name]
* [!UICONTROL Angebots-ID]
* [!UICONTROL Typ]
* [!UICONTROL Zuletzt geändert]

Der Link [!UICONTROL Vollständige Details anzeigen] der Karte zeigt die Attribute eines Code-Angebots und die Aktivitäten an, die auf das Angebot verweisen, einschließlich der [!UICONTROL Live-] und [!UICONTROL Inaktive &#x200B;]. Mithilfe dieser Informationen wird verhindert, dass andere Aktivitäten bei der Bearbeitung eines Angebots beeinträchtigt werden. Dies gilt nicht für Bildangebote.

### Mehr Aktionen

Die für [!UICONTROL Code-Angebote] und für [!UICONTROL Bildangebote] verfügbaren Aktionen unterscheiden sich geringfügig.

#### [!UICONTROL Angebot codieren] Optionen

Das Symbol **[!UICONTROL Mehr Aktionen]** ( ![Symbol Mehr Aktionen](/help/main/assets/icons/MoreSmallList.svg) ) neben einem Angebotsnamen öffnet ein Menü mit Schnellaktionen. Die folgenden Aktionen sind je nach Berechtigungen und Angebotsstatus verfügbar:

* [!UICONTROL Bearbeiten]
* [!UICONTROL Kopieren]
* [!UICONTROL Löschen]
* [!UICONTROL Verschieben]: Um ein oder mehrere Elemente in einen Ordner zu verschieben, klicken Sie **[!UICONTROL Verschieben]** neben dem Element auf den Ordner und dann auf **[!UICONTROL Verschieben]**.

Die Berechtigungen bestimmen, welche Optionen angezeigt werden. Beispielsweise verfügt ein Benutzer mit [!UICONTROL Beobachter]-Berechtigungen nicht über die Rechte zur Verwendung der Option [!UICONTROL Kopieren].

Ausführliche Informationen zu den für Angebote und Ordner verfügbaren Aufgaben finden Sie unter [Arbeiten mit Inhalten in der Bibliothek](/help/main/c-experiences/c-manage-content/assets-working.md).

#### [!UICONTROL Bildangebot] Optionen

Bewegen [!UICONTROL &#x200B; auf der Registerkarte &#x200B;]Bildangebote“ den Mauszeiger über das Bildangebot oder den Ordner und klicken Sie dann auf das Symbol der Aufgabe. Die folgenden Optionen sind verfügbar:

* [!UICONTROL Auswählen]
* [!UICONTROL Herunterladen].
* [!UICONTROL Eigenschaften anzeigen]
* [!UICONTROL Weitere Aktionen]
* [!UICONTROL Bearbeiten]
* [!UICONTROL Anmerken]
* [!UICONTROL Kopieren]

Ausführliche Informationen zu den für Angebote und Ordner verfügbaren Aufgaben finden Sie unter [Arbeiten mit Inhalten in der Bibliothek](/help/main/c-experiences/c-manage-content/assets-working.md).

>[!NOTE]
>
>Bildangebote sind nicht Teil des Modells [Enterprise-](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)&quot;.
