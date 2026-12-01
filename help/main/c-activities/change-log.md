---
keywords: Aktivitätsänderungsprotokoll;Änderungsprotokoll
description: Greifen Sie in Adobe [!DNL Target] auf das Änderungsprotokoll einer Aktivität zu, um aufzuzeichnen, wer Ihre Aktivitäten geändert hat und wann die Änderungen vorgenommen wurden.
title: Wie kann ich ein Änderungsprotokoll für Aktivitäten anzeigen?
feature: Activities
role: User, Developer
level: Beginner
exl-id: 72a901c1-4fba-4044-b72b-393cab56b936
TQID: 'https://experienceleague.adobe.com/YmadzVwbj4Hy1bk3Q7a0hp9oZ7-lSgl12ImQaEsiDwU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 10%
---
# Aktivitätsänderungsprotokoll {#change-log}

>[!BEGINSHADEBOX]

**Auf dieser Seite** Erfahren Sie, wie Sie die Aktionen anzeigen können, die an einer Aktivität, von wem und wann durchgeführt wurden.

>[!ENDSHADEBOX]

Im [!DNL Adobe Target] **[!UICONTROL Änderungsprotokoll]** werden die Aktionen aufgezeichnet, die für eine Aktivität durchgeführt wurden, einschließlich Änderungen, der Urheber der Änderungen und des Zeitpunkts ihrer Durchführung. Er gibt einen klaren Verlauf der Aktivität an und die Seite **[!UICONTROL Änderungsprotokoll]** wird für Echtzeit-Einblicke ausgefüllt.

So greifen Sie auf die **[!UICONTROL Änderungsprotokoll]** zu:

1. Klicken Sie **[!UICONTROL Aktivitäten]** und dann auf die Aktivität in der Liste.
1. Klicken Sie **[!UICONTROL der linken Leiste auf]**&#x200B;Änderungsprotokoll“.

   Auf der Seite werden die ausgeführte Aktion, das Datum der Aktion und der Benutzer aufgelistet, der sie ausgeführt hat, sobald eine Aktivität erstellt, aktualisiert, aktiviert oder deaktiviert wird. Änderungen an benutzerdefinierten Zielen und in der Aktivität verwendeten Angeboten werden ebenfalls aufgelistet.

   ![Menü „Protokoll ändern“](assets/change_logs.png)

1. Um die Aktionen in auf- oder absteigender Reihenfolge aufzulisten, klicken Sie auf die Spaltenüberschrift **[!UICONTROL Datum]**.

1. Aktualisieren Sie die Seite, um die Statusänderungen zu sehen.

## Target-Auditprotokoll-APIs

* [Revisionen: Auditprotokoll nach dem Namen des letzten Autors und einem Zeitstempel nach der Änderung abrufen](https://developer.adobe.com/target/administer/admin-api/#tag/Revisions){target=_blank}
* [Aktivitäts-Änderungsprotokoll auflisten](https://developer.adobe.com/target/administer/admin-api/#tag/Activities/operation/getChangelog){target=_blank}
