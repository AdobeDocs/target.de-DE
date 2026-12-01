---
keywords: Analytics als Berichtsquelle;a4t;A4T;Anforderungen
description: Erfahren Sie, wie Sie die erforderlichen Benutzerkontenanforderungen konfigurieren, um eine Adobe Analytics-basierte Aktivität in Adobe [!DNL Target] mit Analytics für [!DNL Target] (A4T) zu erstellen.
title: Anforderungen hinsichtlich Benutzerberechtigungen
feature: Analytics for Target (A4T)
role: Admin
level: Intermediate
solution: Target,Analytics
exl-id: f56fc525-92da-4814-86c1-18b3a2765f37
TQID: 'https://experienceleague.adobe.com/SGNIoARqe3yN4WvKF4JPIp0t0JCMiSgj--zrjt-ZXJQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 6%
---
# Anforderungen hinsichtlich Benutzerberechtigungen {#a4t-permissions}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie mehr über die Anforderungen an Benutzerkonten zum Erstellen einer [!DNL Adobe Analytics]-basierten Aktivität in [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

Für das Erstellen einer [!DNL Analytics]-basierten Aktivität in [!DNL Target] sind sowohl ein [!DNL Analytics]-Benutzerkonto als auch ein [!DNL Target]-Benutzerkonto erforderlich. Beide Konten müssen konfiguriert werden, bevor eine Report Suite ausgewählt werden kann, wenn eine [!DNL Analytics]-Aktivität definiert ist. In der folgenden Tabelle sind die Anforderungen zusammengefasst und in den folgenden Abschnitten wird beschrieben, wie sie erfüllt werden.

| Produkt | Anforderung |
|---|---|
| [!DNL Adobe Experience Cloud] | Die Benutzerkonten [!DNL Analytics] und [!DNL Target] sind mit der Adobe ID verknüpft und die Benutzerin bzw. der Benutzer ist Mitglied in einer oder mehreren [!DNL Experience Cloud] Gruppen, die Zugriff auf [!DNL Analytics] und [!DNL Target] haben. |
| [!DNL Adobe Analytics] | Der Benutzer hat Zugriff auf die Report Suite und der Gruppe [!DNL Web Services Access] wird Zugriff gewährt. |
| [!DNL Adobe Target] | Es sind keine zusätzlichen Berechtigungen erforderlich. |

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

Die folgenden Aufgaben verknüpfen die Benutzerkonten und richten ihre Gruppenmitgliedschaft ein. Schließen Sie sie in der [!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com) ab.

### Lösungskonten mit der Adobe ID verknüpfen

Die Benutzerkonten [!DNL Analytics] und [!DNL Target] müssen mit der Adobe ID verknüpft sein.

Weitere Informationen finden Sie unter [Organisationen und Kontoverknüpfung](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=de).

### Zugehörigkeit zu einer Experience Cloud-Gruppe

Der Benutzer muss Mitglied in mindestens einer [!DNL Experience Cloud] Gruppe sein, die Zugriff auf [!DNL Analytics] und [!DNL Target] hat.

Weitere Informationen finden Sie unter [Verwalten von Experience Cloud-Benutzern und -Produkten](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/admin-getting-started.html?lang=de).

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

Um A4T auf einer bestimmten Report Suite verwenden zu können, muss der Benutzer Zugriff auf diese Report Suite haben, und der Zugriff muss der Gruppe [!DNL Web Services Access] gewährt werden. Mit den folgenden Schritten wird der Zugriff auf die Report Suite überprüft und der Gruppenzugriff konfiguriert.

1. Klicken Sie in der **[!UICONTROL Admin Console]** auf ein **[!DNL Analytics]**-Produktprofil und dann auf die Registerkarte **[!UICONTROL Berechtigungen]**. Auf der Registerkarte werden die Report Suites aufgelistet, auf die das Profil Zugriff hat.

1. Stellen Sie sicher, dass die in [!DNL Target] zu verwendende Report Suite eine der Report Suites ist, die im Produktprofil des Benutzers aufgeführt sind.

   Die folgende Abbildung zeigt ein Produktprofil, das Zugriff auf alle Report Suites hat:

   ![Registerkarte &quot;Admin Console-Berechtigung“](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. Konfigurieren Sie den Zugriff auf die Gruppe **[!UICONTROL Web Services Access]**. Dieser Zugriff ist erforderlich, um [!DNL Analytics] als Berichtsquelle für [!DNL Target] zu verwenden.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}
