---
keywords: Benutzer hinzufügen;Benutzer verwalten;Benutzerberechtigungen
description: Erfahren Sie, wie Sie mit [!DNL Adobe Admin Console] Benutzer und deren Berechtigungen und Rechte in [!DNL Adobe Target Standard] verwalten können.
title: Verwalten von Benutzenden
feature: Administration & Configuration
role: Admin
level: Beginner, Intermediate
exl-id: 535c28c7-179d-4edc-b140-880b9dfe1d59
TQID: https://experienceleague.adobe.com/DdNQ81TpmyIRuPkmy4OIOq43CXwaMtm-uH2HtPjdx10
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 19%
---
# Verwalten von Benutzenden {#manage-users}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie festlegen, welche Anweisungen zur Benutzerverwaltung für die Organisation gelten, und wie Sie in der [!DNL Adobe Admin Console] Benutzer hinzufügen, Benutzergruppen erstellen und Rollen und Berechtigungen für [!DNL Target Standard] zuweisen.

>[!ENDSHADEBOX]

In der [!DNL Adobe Admin Console] werden Benutzer hinzugefügt und ihre Berechtigungen verwaltet. Die Anweisungen hängen von der Lizenz der Organisation ab: [!DNL Target Standard] verwaltet Benutzer, während [!DNL Target Premium] die **[!UICONTROL Eigenschaften]** und **[!UICONTROL Berechtigungen]** des Unternehmens verwaltet.

{{permissions-update}}

>[!NOTE]
>
>Die Funktionen **[!UICONTROL Eigenschaften]** und **[!UICONTROL Berechtigungen]** sind als Teil der [!DNL Target Premium]-Lösung verfügbar. In [!DNL Target Standard] sind sie nur mit einer [!DNL Target Premium]-Lizenz verfügbar. Weitere Informationen zu den erweiterten [!DNL Target] Premium-Funktionen finden Sie unter [Target Premium](/help/main/c-intro/intro.md#premium).

## Welche Anweisungen gelten {#license}

Um festzustellen, ob das Unternehmen über eine Standard- oder Premium-Lizenz verfügt, klicken Sie auf den Link **[!UICONTROL Administration]** oben in der Benutzeroberfläche von [!DNL Target]:

| Lizenz | Registerkarten in der [!DNL Target]-Benutzeroberfläche | Anleitung |
|---|---|---|
| [!DNL Target Standard] | Die Registerkarte **[!UICONTROL Benutzer]** wird angezeigt (**[!UICONTROL Administration]** > **[!UICONTROL Benutzer]**). Die Registerkarte **[!UICONTROL Eigenschaften]** wird nicht angezeigt (**[!UICONTROL Administration]** > **[!UICONTROL Eigenschaften]**). | Befolgen Sie die Anweisungen in den folgenden Abschnitten dieser Seite, um Benutzer hinzuzufügen und Berechtigungen in der [!DNL Adobe Admin Console] zuzuweisen. |
| [!DNL Target Premium] | Die Registerkarte **[!UICONTROL Eigenschaften]** wird angezeigt (**[!UICONTROL Administration]** > **[!UICONTROL Eigenschaften]**). Die Registerkarte **[!UICONTROL Benutzer]** wird nicht angezeigt (**[!UICONTROL Administration]** > **[!UICONTROL Benutzer]**). | Befolgen Sie die Anweisungen in [Berechtigungen für Unternehmensbenutzer](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) und [Konfigurieren von Unternehmensberechtigungen](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md), um in der [!DNL Adobe Admin Console] Benutzer hinzuzufügen und Berechtigungen zuzuweisen. |

Die folgende Abbildung zeigt die Seite **[!UICONTROL Administration]** für ein [!DNL Target Premium]-Konto:

![Registerkarte Administration](/help/main/administrating-target/assets/premium.png)

## Benutzer in [!DNL Target Standard] {#standard-users}

Die Benutzer und Berechtigungen eines [!DNL Target Standard]-Kontos werden in [!DNL Adobe Admin Console] verwaltet. In der Benutzeroberfläche von [!DNL Target] werden die aktuellen Benutzenden aufgelistet, Benutzende werden jedoch in der Admin Console hinzugefügt und verwaltet.

Detaillierte Informationen zur Verwaltung von Benutzern und Berechtigungen finden Sie unter [Produkte und Profile verwalten](https://helpx.adobe.com/de/enterprise/using/manage-products-and-profiles.html).

Für die ersten Schritte mit [!DNL Adobe Target] werden IDs (mit der Endung Adobe.com) im Konto [!DNL Adobe Experience Cloud] vorab ausgefüllt. Diese IDs sind für Mitglieder von [!DNL Adobe] Teams gedacht, damit sie beim neuen Konto und bei der Verwendung von [!DNL Adobe Target] helfen können. Um Hilfe zu erhalten, wenden Sie sich wie gewohnt an die Adobe-Teams.

Standardmäßig haben alle [!DNL Target] Benutzer die Berechtigung **[!UICONTROL Beobachter]**.

Admin-Benutzer sind in der Liste **[!UICONTROL Benutzer]** aufgeführt. Um eine Zugriffsebene zu ändern, kontaktieren Sie einen Systemadministrator.

## Benutzerinformationen in [!DNL Target] anzeigen {#view-users}

In der Benutzeroberfläche von [!DNL Target] werden die aktuellen Benutzenden aufgelistet, einschließlich ihrer Rollen pro Arbeitsbereich und E-Mail-Adressen. Um die Seite **[!UICONTROL Benutzer]** anzuzeigen, klicken Sie auf **[!UICONTROL Administration]** > **[!UICONTROL Benutzer]**.

>[!NOTE]
>
>Um bestehende Benutzer zu verwalten oder neue Benutzer hinzuzufügen, verwenden Sie die **[!UICONTROL Adobe Admin Console]** wie in den folgenden Abschnitten beschrieben.

## Zugreifen auf die [!DNL Adobe Admin Console] {#access}

Die Aufgaben, die Benutzer verwalten, werden in der [!DNL Adobe Admin Console] ausgeführt. So greifen Sie auf die Konsole zu:

1. Verwenden Sie eine der folgenden Methoden:
   * Klicken Sie in [!DNL Target] auf **[!UICONTROL Administration]** > **[!UICONTROL Benutzer]** > **[!UICONTROL Benutzerverwaltung]**.
   * Navigieren Sie zu [https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/) und melden Sie sich mit der Adobe ID an, falls Sie dies noch nicht getan haben.
1. Wenn der Zugriff auf [!DNL Admin Console for Enterprise] für mehr als eine Organisation vorhanden ist, klicken Sie auf den Benutzeravatar in der rechten Ecke der oberen Navigationsleiste und wählen Sie dann die gewünschte Organisation aus.

## Hinzufügen von Benutzern {#add-users}

Die gesamte Benutzerverwaltung muss in der [!DNL Adobe Admin Console for Enterprise] erfolgen. Alle vorhandenen Benutzer in [!DNL Target] werden von [!DNL Target] zum [!DNL Admin Console for Enterprise] migriert.

1. [Klicken Sie in der Admin Console](#access) auf **[!UICONTROL Benutzer]** > **[!UICONTROL Benutzer]**, um neue Benutzer zu erstellen oder bestehende Benutzer zu bearbeiten.
1. Befolgen Sie die Anweisungen in [Verwalten von Benutzern und Gruppen in Experience Cloud](https://helpx.adobe.com/de/enterprise/using/users.html).

## Erstellen von Benutzergruppen {#user-groups}

Es können Benutzergruppen wie Entwickler, Analysten, Marketing-Experten, Führungskräfte usw. erstellt und dann Berechtigungen für mehrere [!DNL Adobe] Produkte und Arbeitsbereiche zugewiesen werden. Die Zuweisung eines neuen Team-Mitglieds mit allen entsprechenden Berechtigungen für verschiedene [!DNL Adobe] Produkte kann so einfach sein wie das Hinzufügen des Team-Mitglieds zu einer bestimmten Benutzergruppe.

1. [Klicken Sie in der Admin Console](#access) auf **[!UICONTROL Benutzer]** > **[!UICONTROL Benutzergruppen]**, um neue Benutzergruppen zu erstellen oder bestehende Gruppen zu bearbeiten.
1. Befolgen Sie die Anweisungen in [Verwalten von Benutzern und Gruppen in Experience Cloud](https://helpx.adobe.com/de/enterprise/using/users.html).

## Festlegen von Rollen und Berechtigungen {#roles-permissions}

Benutzerrollen können in [!DNL Target] nur von Systemadministratoren festgelegt werden. Ein **[!UICONTROL Standard]**-Genehmiger kann einen Beobachter beispielsweise nicht in einen Genehmiger ändern, ohne zusätzlich über [!DNL Experience Cloud] Administratorrechte zu verfügen.

Systemadministratoren müssen Benutzer zum System hinzufügen. Benutzer werden nicht automatisch hinzugefügt. Sie werden per E-Mail über [!DNL Experience Cloud] eingeladen und müssen ihre E-Mail-Adressen bestätigen, damit ihre Konten registriert werden.

>[!NOTE]
>
>Um Aktivitäten in [!DNL Target] anzeigen zu können, müssen Benutzer einem Arbeitsbereich direkt zugewiesen sein, der mindestens über die Rolle **[!UICONTROL Beobachter]** verfügt. Die Zuweisung über Benutzergruppen allein ist unzureichend. Es wird allgemein empfohlen, Benutzern Zugriff auf den Standardarbeitsbereich zu gewähren.

1. [Klicken Sie in der Admin Console](#access) auf **[!UICONTROL Produkte]** und wählen Sie dann den Namen des gewünschten Produkts aus.
1. Klicken Sie auf den gewünschten Arbeitsbereich (z. B. Standardarbeitsbereich).

   Auf der Registerkarte **[!UICONTROL Benutzer]** werden alle Benutzer in diesem Arbeitsbereich angezeigt.

1. Select erstellt die gewünschte Berechtigungsrolle (**[!UICONTROL Genehmigende Person]**, **[!UICONTROL Bearbeiter]**, **[!UICONTROL Beobachter]** oder **[!UICONTROL Verleger]**) über die Dropdown-Liste für jede Benutzerin und jeden Benutzer in der Spalte **[!UICONTROL Produktrolle]**.

   | Rolle | Beschreibung |
   |---|---|
   | **[!UICONTROL Genehmigende Person]** | Kann Aktivitäten erstellen, bearbeiten, aktivieren oder stoppen. |
   | **[!UICONTROL Bearbeiter]** | Kann Aktivitäten erstellen und bearbeiten, bevor sie live sind, kann aber nicht den Start einer Aktivität genehmigen. |
   | **[!UICONTROL Beobachter]** | Kann Aktivitäten anzeigen, aber nicht erstellen oder bearbeiten. |
   | **[!UICONTROL Herausgeber]** | Ähnlich wie die Rolle **[!UICONTROL Beobachter]** (kann Aktivitäten anzeigen, aber nicht erstellen oder bearbeiten). Die Rolle **[!UICONTROL Publisher]** verfügt jedoch zusätzlich über die Berechtigung zum Aktivieren von Aktivitäten. |

Weitere Informationen finden Sie unter [Verwalten von Produktberechtigungen und Rollen in der Admin Console](https://helpx.adobe.com/de/enterprise/help/manage-permissions-and-roles.html).

## Fehlerbehebung bei der Benutzerverwaltung {#troubleshoot-user-management}

In diesem Abschnitt wird ein Problem beschrieben, das beim Verwalten von Benutzern in [!DNL Target] auftreten kann und warum es auftritt.

* **Ein eingeladener Benutzer wird nicht in der Benutzerliste angezeigt.**

  Ein Benutzer, der zu [!DNL Target] eingeladen wurde, wird erst in der Liste **[!UICONTROL Benutzer]** (**[!UICONTROL Administration]** > **[!UICONTROL Benutzer]**) angezeigt, wenn er sich mit seinem [!DNL Adobe Experience Cloud]-Konto anmeldet und sich anschließend bei [!DNL Target Standard] oder [!DNL Target Premium] anmeldet.

## Schulungsvideo {#training-video}

+++ Konfigurieren von Adobe Target-Arbeitsbereichen

Die folgenden Themen werden behandelt:

* Auf die Adobe Admin Console über die Adobe Target-Schnittstelle (3 Methoden) zugreifen
* Konfigurieren eines Arbeitsbereichs in der Adobe Admin Console:
  * Hinzufügen von Benutzern zu Arbeitsbereichen
  * Hinzufügen von Eigenschaften zu Arbeitsbereichen
* Grundlegende Informationen zu Standardarbeitsbereichen

Die Menüoberfläche [!DNL Target] **[!UICONTROL Administration]** (früher **[!UICONTROL Setup]**) wurde neu gestaltet, um eine verbesserte Leistung zu erzielen, die Wartungszeit bei der Veröffentlichung neuer Funktionen zu reduzieren und das Benutzererlebnis im gesamten Produkt zu verbessern. Die Informationen im folgenden Video sind im Allgemeinen korrekt, aber die Optionen können sich an etwas anderen Stellen befinden. Aktualisierte Videos werden bald veröffentlicht.

>[!VIDEO](https://video.tv.adobe.com/v/19463/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}
