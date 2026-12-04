---
keywords: Benutzer hinzufügen;Projekt;Benutzergruppe;Eigenschaften;Arbeitsbereich;Eigenschaft verwalten;Eigenschaft;at_property;Rollen;Berechtigungen
description: Erfahren Sie, wie Sie Benutzende zu Adobe Target hinzufügen, Arbeitsbereiche, Benutzergruppen und Eigenschaften erstellen, die Implementierung aktualisieren und Rollen und Berechtigungen festlegen.
title: Konfigurieren von Unternehmensberechtigungen
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=de#premium newtab=true" tooltip="Hier finden Sie Informationen zum Lieferumfang von Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 6494fc86-d2d3-4382-9d2e-63be435ba935
TQID: https://experienceleague.adobe.com/hMnPeT5NMMeNPLRdTtgcikwXWxcEjuMtycy1RNBi0Q4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cd7b6938-5837-4ee0-9790-5840997133d9
    internal-label: User management
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 20%
---
# Konfigurieren von Unternehmensberechtigungen {#configure-enterprise-permissions}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Benutzer hinzufügen, Arbeitsbereiche, Benutzergruppen und Eigenschaften erstellen, die Implementierung mit dem Parameter `at_property` aktualisieren und Rollen und Berechtigungen für [!DNL Target Premium] angeben.

>[!ENDSHADEBOX]

Das Erstellen von Eigenschaften und das Zuweisen von Benutzerrollen und -berechtigungen umfasst Aufgaben in [!DNL Adobe Admin Console for Enterprise] und in der [!DNL Target]-Benutzeroberfläche. In der folgenden Tabelle sind diese Aufgaben in der Reihenfolge aufgeführt, in der sie ausgeführt werden. In den folgenden Abschnitten werden die einzelnen Aufgaben beschrieben.

>[!NOTE]
>
>Die Funktionalitäten für Eigenschaften und Berechtigungen sind als Bestandteil der Lösung [Target Premium](/help/main/c-intro/intro.md#premium) verfügbar. In [!DNL Target Standard] sind sie nur mit einer [!DNL Target Premium]-Lizenz verfügbar.

| Aufgabe | Durchgeführt in |
|---|---|
| [Schritt 1: Benutzer hinzufügen (optional)](#add-users) | [!DNL Adobe Admin Console for Enterprise] |
| [Schritt 2: Erstellen eines Arbeitsbereichs (Produktprofils)](#create-workspace) | [!DNL Adobe Admin Console for Enterprise] |
| [Schritt 3: Benutzergruppen erstellen (optional)](#create-user-groups) | [!DNL Adobe Admin Console for Enterprise] |
| [Schritt 4: Eigenschaften erstellen](#create-properties) | [!DNL Target]-Benutzeroberfläche |
| [Schritt 5: Aktualisieren Sie die Implementierung, um den `at_property`-Parameter aufzunehmen](#update-implementation). | [!DNL Target] UI-, at.js-Funktionen oder Tags in [!DNL Adobe Experience Platform] |
| [Schritt 6: Festlegen von Rollen und Berechtigungen](#specify-roles) | [!DNL Adobe Admin Console for Enterprise] |

## Zugriff auf die Admin Console {#access-console}

Die in [!DNL Adobe Admin Console for Enterprise] ausgeführten Aufgaben erfordern Zugriff auf die Konsole:

1. Verwenden Sie eine der folgenden Methoden:
   * Klicken Sie in [!DNL Adobe Target] auf **[!UICONTROL Administration]** > **[!UICONTROL Eigenschaften]** > **[!UICONTROL Eigenschaften Arbeitsbereichen zuweisen]**.
   * Navigieren Sie zu [https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/) und melden Sie sich mit der Adobe ID an, falls Sie dies noch nicht getan haben.
1. Wenn der Zugriff auf [!DNL Admin Console for Enterprise] für mehr als eine Organisation vorhanden ist, klicken Sie auf den Benutzeravatar in der rechten Ecke der oberen Navigationsleiste und wählen Sie dann die gewünschte Organisation aus.

## Schritt 1: Benutzer hinzufügen (optional) {#add-users}

Wenn die neue Funktion **[!UICONTROL Eigenschaften]** verwendet wird, muss die gesamte Benutzerverwaltung in [!DNL Adobe Admin Console for Enterprise] durchgeführt werden. Alle vorhandenen Benutzer in [!DNL Target] werden von [!DNL Target] zum [!DNL Admin Console for Enterprise] migriert.

1. [Klicken Sie in der Admin Console](#access-console) oben auf der Seite auf die Registerkarte **[!UICONTROL Benutzer]** > **[!UICONTROL Benutzer hinzufügen]**, um neue Benutzer zu erstellen oder bestehende Benutzer zu bearbeiten.
1. Befolgen Sie die Anweisungen in [Verwalten von Benutzern und Gruppen in Experience Cloud](https://helpx.adobe.com/de/enterprise/using/users.html).

## Schritt 2: Erstellen eines Arbeitsbereichs (Produktprofil) {#create-workspace}

Ein Arbeitsbereich (Produktprofil) ermöglicht es einer Organisation, eine bestimmte Gruppe von Benutzern einem bestimmten Satz von Eigenschaften zuzuweisen. Arbeitsbereiche ähneln auf vielerlei Weise den Report Suites in [!DNL Analytics].

Unternehmen können die Vorteile der Enterprise-Berechtigungsfunktion nutzen, indem sie neue Arbeitsbereiche innerhalb von [!DNL Admin Console] erstellen, diesen Arbeitsbereichen [!DNL Target] Eigenschaften zuweisen und Benutzende von der „Standard-Workspace&quot;-Konfiguration in diese neueren Arbeitsbereiche mit eingeschränktem Zugriff verschieben. Kunden können diese Arbeitsbereiche verwenden, um den Zugriff für verschiedene Teams nach Region, Geschäftseinheit, Site-Bereich oder einer anderen von ihnen gewählten Methode zu trennen. Benutzer können mehreren Arbeitsbereichen angehören und in den verschiedenen Arbeitsbereichen sogar unterschiedliche Rollen einnehmen.

1. Klicken Sie in [!DNL Admin Console] auf **[!UICONTROL Produkte]** und wählen Sie dann den Namen des gewünschten Produkts aus.

   ![Arbeitsbereich](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Erstellen Sie den gewünschten Arbeitsbereich (Produktprofil):

   * **Standardzugriff:** Sämtliche bestehenden Aktivitäten werden in einem einzigen Projekt mit der Bezeichnung „Standardzugriff“ zusammengeführt. Kunden sind von dieser Einstellung nicht betroffen. Sämtliche Benutzerrollen und Funktionen bleiben die gleichen und ändern sich nicht.

     Alle mit [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] und [!DNL Target Classic] erstellten Aktivitäten werden ebenfalls in den Arbeitsbereich „Standardzugriff“ übernommen. Projekte können derzeit nicht von „Standardzugriff“ in ein anderes Projekt verschoben werden.

   * **Neue Arbeitsbereiche (Produktprofile):** Um die neuen Berechtigungsfunktionen nutzen zu können, erstellen Sie neue Arbeitsbereiche innerhalb von [!DNL Admin Console for Enterprise] und weisen den Arbeitsbereichen [!DNL Target] Eigenschaften zu.

1. Befolgen Sie die Anweisungen in [Produktkonfigurationen erstellen und verwalten](https://helpx.adobe.com/de/enterprise/help/manage-products-and-configurations.html).

>[!NOTE]
>
>Weitere Informationen zum Konfigurieren von Arbeitsbereichen finden Sie in den Schulungsvideos am Ende dieses Artikels.

### Abrufen der Workspace-ID {#workspace-id}

Die Workspace-ID muss übergeben werden, um Enterprise-Berechtigungen in [Target-APIs](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=de){target=_blank} zu nutzen.

1. Klicken Sie in der [Adobe Admin Console](https://adminconsole.adobe.com) auf die Registerkarte **[!UICONTROL Produkte]** und klicken Sie dann im linken Menü auf das Produkt, um die Liste SPS (Workspace) anzuzeigen.
1. Klicken Sie auf die gewünschte SPS (Workspace) und suchen Sie dann die „Profile“-ID in der URL, wie unten dargestellt.

   ![workspaceID](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## Schritt 3: Benutzergruppen erstellen (optional) {#create-user-groups}

Es können Benutzergruppen wie Entwickler, Analysten, Marketing-Experten, Führungskräfte usw. erstellt und dann Berechtigungen für mehrere Adobe-Produkte und -Arbeitsbereiche zugewiesen werden. Die Zuweisung eines neuen Teammitglieds mit allen entsprechenden Berechtigungen für verschiedene Adobe-Produkte kann so einfach sein wie das Hinzufügen des Teammitglieds zu einer bestimmten Benutzergruppe.

1. Klicken Sie in der Admin Console oben auf der Seite auf die Registerkarte **[!UICONTROL Benutzer]** > **[!UICONTROL Benutzergruppen]**, um neue Benutzergruppen zu erstellen oder bestehende Gruppen zu bearbeiten.
1. Befolgen Sie die Anweisungen in [Benutzer und Gruppen einer Produktkonfiguration verwalten](https://helpx.adobe.com/de/enterprise/help/manage-products-and-configurations.html).

## Schritt 4: Erstellen Sie Eigenschaften {#create-properties}

Eigenschaften werden aktiviert, indem ein bestimmtes Name/Wert-Paar als Parameter bei jedem Aufruf ([!DNL Target]-Aufruf, API-Aufruf usw.) an [!DNL Target] hinzugefügt wird. Eigenschaften gehören zu bestimmten Kanälen (Web, Mobile, E-Mail und API/Sonstige).

1. Klicken Sie in [!DNL Target] auf **[!UICONTROL Administration]** > **[!UICONTROL Eigenschaften]**, um die Liste **[!UICONTROL Eigenschaften]** anzuzeigen.
1. Klicken Sie auf **Eigenschaft erstellen**, und füllen Sie dann die Felder aus:

   * **Eigenschaftsname (erforderlich):** Geben Sie einen beschreibenden Namen für die Eigenschaft an.
   * **Beschreibung:** Geben Sie eine optionale Beschreibung für die Eigenschaft an.
   * **Kanal:** Wählen Sie den gewünschten Kanal für die Eigenschaft aus: Web, mobile App, E-Mail oder Sonstige/API (beispielsweise für Set-Top-Box oder PlayStation-Konsole).

1. Klicken Sie auf **[!UICONTROL Kopieren]**, um den Code in die Zwischenablage zu kopieren. Der Code wird in [Schritt 5: Aktualisieren Sie die Implementierung so, dass sie den Parameter at_property](#update-implementation) enthält.
1. Klicken Sie auf **[!UICONTROL Speichern]**, wenn Sie fertig sind.

>[!NOTE]
>
>Weitere Informationen zum Erstellen von Eigenschaften finden Sie in den Schulungsvideos am Ende dieses Artikels.

## Schritt 5: Aktualisieren Sie die Implementierung, um den Parameter at_property aufzunehmen. {#update-implementation}

Um die Funktion für Benutzerberechtigungen [!DNL Target] verwenden zu können, muss der Parameter `at_property` zu jedem Aufruf hinzugefügt werden, der auf [!DNL Target] trifft ([!DNL Target]-Aufruf, API-Aufruf usw.).

Abrufen des `at_property`-Parameter-Codes:

1. Verwenden Sie den Implementierungs-Code, der in die Zwischenablage kopiert wurde, in [Schritt 4: Eigenschaften erstellen](#create-properties). Wenn dieser Code nicht verfügbar ist, rufen Sie ihn erneut ab:

   1. Klicken Sie in [!DNL Target] auf **[!UICONTROL Administration]** > **[!UICONTROL Eigenschaften]**, um die Liste **[!UICONTROL Eigenschaften]** anzuzeigen.
   1. Bewegen Sie den Mauszeiger über die Spalte **[!UICONTROL Zuletzt aktualisiert]**, damit die gewünschte Eigenschaft angezeigt wird, und klicken Sie auf das Symbol **[!UICONTROL Code]** ( ![Code-Symbol](/help/main/assets/icons/Code.svg) ).

      ![Eigenschaften-Hover-Code](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. Klicken Sie mit der rechten Maustaste auf den hervorgehobenen Implementierungs-Code, um ihn in die Zwischenablage zu kopieren.

1. Aktualisieren Sie die Implementierung [!DNL Target] mit dem Implementierungs-Code, der im vorherigen Schritt abgerufen wurde. Es gibt mehrere Möglichkeiten, die Implementierung [!DNL Target] zu aktualisieren. Für Webseiten können beispielsweise die folgenden Verfahren angewendet werden:

   * **Über einen „benutzerdefinierten Parameter“ in Tags innerhalb von [!DNL Adobe Experience Platform]:** Weitere Informationen finden Sie unter [Mbox-Parameter hinzufügen](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=de#add-mbox-params).
   * **Über die Funktion targetPageParamsAll():** Fügen Sie den folgenden Code in die `<head>` Tags über der at.js-Referenz ein.

     ```javascript
     <script>
      function targetPageParamsAll() {
       return {
        "at_property": "5f8bd98b-1456-a84c-2a96-11s9b8e2b112"
       };
      }
     </script>
     ```

     Weitere Informationen dazu, wie Sie dies mit at.js durchführen, finden Sie unter [targetPageParamsAll](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparamsall.html?lang=de){target=_blank}.

## Schritt 6: Festlegen von Rollen und Berechtigungen {#specify-roles}

1. Klicken Sie in der Admin Console auf **[!UICONTROL Produkte]** und wählen Sie dann den Namen des gewünschten Produkts aus.

   ![Arbeitsbereich](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Klicken Sie auf den Namen des gewünschten Profils (z. B. „Standard-Workspace„).

   ![Standardarbeitsbereich](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. Klicken Sie auf **[!UICONTROL Benutzer]**. Auf der Registerkarte **[!UICONTROL Benutzer]** werden alle Benutzer in diesem Arbeitsbereich angezeigt.

   ![Konfigurationsbenutzer](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. Wählen Sie das gewünschte Berechtigungsniveau (Genehmiger, Editor, Beobachter oder Veröffentlicher) aus, indem Sie in der Spalte **[!UICONTROL Produktrolle]** das entsprechende Dropdown-Menü nutzen. Eine Beschreibung der einzelnen Rollen finden Sie unter [Begriffe und Definitionen](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

Weitere Informationen finden Sie unter [Verwalten von Produktberechtigungen und Rollen in der Admin Console](https://helpx.adobe.com/de/enterprise/help/manage-permissions-and-roles.html).

## Schulungsvideos {#training-videos}

In den folgenden Videos erhalten Sie weitere Informationen zu den in diesem Artikel behandelten Konzepten.

>[!NOTE]
>
>Die Menüoberfläche [!DNL Target] **[!UICONTROL Administration]** (früher **[!UICONTROL Setup]**) wurde neu gestaltet, um eine verbesserte Leistung zu erzielen, die Wartungszeit bei der Veröffentlichung neuer Funktionen zu reduzieren und das Benutzererlebnis im gesamten Produkt zu verbessern. Die Informationen in den folgenden Videos sind im Allgemeinen korrekt, aber die Optionen können sich an etwas anderen Stellen befinden. Aktualisierte Videos werden bald veröffentlicht.

+++ Konfigurieren von Adobe Target-Arbeitsbereichen (6:55)

In diesem Video wird das Erstellen von Arbeitsbereichen erläutert:

* Zugreifen auf die Adobe Admin Console über die Adobe Target-Schnittstelle (3 Methoden)
* Konfigurieren eines Arbeitsbereichs in der Adobe Admin Console:
  * Hinzufügen von Benutzern zu Arbeitsbereichen
  * Hinzufügen von Eigenschaften zu Arbeitsbereichen
* Grundlegende Informationen zu Standardarbeitsbereichen

>[!VIDEO](https://video.tv.adobe.com/v/19463/)

+++

+++ Erstellen von Eigenschaften in Adobe Target (3:05)

In diesem Video werden die folgenden Themen behandelt:

* Erstellen einer Eigenschaft auf der [!DNL Adobe Target]-Benutzeroberfläche
* Generieren eines Eigenschafts-Tokens, das in die Eigenschaftsimplementierung aufgenommen werden soll
* Die drei Implementierungsmethoden:
  * Web
  * Mobile App
  * E-Mail, Set-Top-Box oder API-Aufrufe

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}
