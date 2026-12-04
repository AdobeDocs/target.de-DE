---
keywords: Administration;Genehmiger-Rolle;Genehmiger
description: Führen Sie die ersten Aufgaben aus, die Adobe Target-Administratoren nach Erhalt der per E-Mail an Adobe Experience Cloud gesendeten Einladung ausführen sollten.
title: Erste Schritte für Administratoren
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: b60236da-20ae-4bab-b261-6a33d2f70e23
TQID: 'https://experienceleague.adobe.com/GfadY-knTwzXCB-n1AZ9u3PtoAyJokn1OXu3elRhgXk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 4%
---
# Erste Schritte für Administratoren {#start-target}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, welche ersten Aufgaben ein [!DNL Target]-Administrator nach Erhalt der Einladung für [!DNL Adobe Experience Cloud] abschließt.

>[!ENDSHADEBOX]

Die ersten Aufgaben bestehen darin, eingeladen zu werden, die Einladung anzunehmen, das [!DNL Target]-Konto zu verknüpfen und die Rolle **[!UICONTROL Genehmigende Person]** zuzuweisen. Richten Sie nach diesen Aufgaben die Benutzer für [!DNL Target Standard] oder [!DNL Target Premium] ein, wie unter [Benutzer verwalten](/help/main/administrating-target/c-user-management/c-user-management/user-management.md) beschrieben.

Informationen zum Konfigurieren der Kontostandardeinstellungen finden Sie unter [Erste Schritte bei der Verwaltung von Target](/help/main/administrating-target/administrating-target.md). Hilfe bei der Suche nach **[!UICONTROL Administration]** in der Benutzeroberfläche finden Sie unter [Grundlegendes zur  [!DNL Target] Benutzeroberfläche](/help/main/c-intro/understand-the-target-ui.md).

## Einladung zu [!DNL Target] {#get-invited}

Ein Systemadministrator in [!DNL Adobe Admin Console] muss den Administrator als Benutzer in [!DNL Target] hinzufügen, indem er sie einlädt, ihm beizutreten. Der Systemadministrator sollte sie auch einem oder mehreren rollenspezifischen Produktprofilen (Benutzergruppen) hinzufügen. Beide Aufgaben werden in der [Adobe Admin Console](https://adminconsole.adobe.com) ausgeführt.

Eine schrittweise Anleitung finden Sie unter [Verwalten von Benutzern und Produktprofilen](https://helpx.adobe.com/de/enterprise/using/users.html) in der Dokumentation zu Adobe Enterprise.

Nachdem der Systemadministrator diese Schritte ausgeführt hat, wird eine Einladungs-E-Mail gesendet.

## Annehmen der Einladung {#accept-invitation}

Nachdem die Einladung zum Beitritt zu [!DNL Adobe Experience Cloud] eingeht, akzeptieren Sie sie, melden Sie sich an und akzeptieren Sie den **[!UICONTROL Endbenutzer-Lizenzvertrag]** (EULA).

Gehen Sie wie folgt vor, um die Einladung anzunehmen und [!DNL Target] mit dem Konto [!DNL Experience Cloud] zu verknüpfen:

1. Nehmen Sie die Einladung in [!DNL Adobe Experience Cloud] an.
1. Wenn Sie dazu aufgefordert werden, erstellen Sie eine Adobe ID, falls noch keine vorhanden ist, oder melden Sie sich mit der bestehenden Adobe ID an.
1. Akzeptieren Sie die **[!UICONTROL Nutzungsbedingungen]**.
1. Überprüfen Sie die Zusammenfassung der bisher abgeschlossenen Schritte und klicken Sie dann auf **[!UICONTROL Weiter zu Experience Cloud]**.
1. Melden Sie sich bei [!DNL Adobe Experience Cloud] an und klicken Sie auf **[!UICONTROL Konto verknüpfen]**.

   >[!NOTE]
   >
   >Wenn das Konto nicht verknüpft ist, kann auf [!DNL Target] nicht zugegriffen werden.

   Alle **[!UICONTROL Experience Cloud]**-Produkte werden auf der Verknüpfungsseite angezeigt. Klicken Sie auf **[!UICONTROL Ziel verknüpfen]**, und geben Sie dann den [!DNL Target] Benutzernamen und das Kennwort ein.
1. Klicken Sie auf **[!UICONTROL Weiter zu Experience Cloud]**.

   Zu diesem Zeitpunkt gibt es möglicherweise noch keine Produktprofile mit Berechtigungen zum Verknüpfen. Der Systemadministrator kann diese in der [!DNL Adobe Admin Console] zuweisen.
1. Sehen Sie sich optional das Video an, in dem das [!DNL Adobe Experience Cloud] vorgestellt wird.
1. Um die Berechtigungen zu aktualisieren und das Produkt zu öffnen, melden Sie sich von [!DNL Adobe Experience Cloud] ab und dann wieder an.

Die nächste Aufgabe besteht darin, [&#x200B; die Rolle des Genehmigers zuzuweisen](#assign-approver).

## Genehmigende Person zuweisen {#assign-approver}

Nachdem Sie die Einladung angenommen und sich angemeldet haben, bestätigen Sie, dass [!DNL Target] im Konto [!DNL Experience Cloud] angezeigt wird, und weisen Sie dann die Rolle **[!UICONTROL Genehmiger]** für [!DNL Target] zu.

Die Anleitung hängt von der Lizenz der Organisation ab:

* Für eine [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905)-Lizenz siehe [Erfahren Sie, wie Sie Rollen und Berechtigungen angeben](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions).
* Eine [Target Premium](/help/main/c-intro/intro.md#premium)-Lizenz finden Sie unter [Schritt 6: Festlegen von Rollen und Berechtigungen](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#specify-roles).



{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-start-target.md}}
